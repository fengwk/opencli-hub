# 部署与运维

本文档面向 `opencli-hub 1.0.0` 的部署维护者。它补充根 README 的快速入口，定义签名密钥、持久数据、升级迁移、备份恢复和故障排查的操作边界。

## 1. 部署前检查

1. 使用 `linux/amd64` Docker 主机。镜像固定的 Google Chrome Debian 包不提供其他目标架构。
2. Docker Engine 必须启用 BuildKit；Docker Compose 必须支持 `build.secrets`。
3. 为 Hub 分配至少 `2gb` shared memory，并验证宿主 seccomp 策略允许 `seccomp=unconfined`。Compose 文件已经声明这两个条件，不要删除。
4. Gateway/反向代理必须提供 TLS、认证、授权、限流，并允许 `/api/instances/{id}/vnc` WebSocket Upgrade 和二进制帧透传。
5. 为 `/data/opencli-hub`、`/var/lib/opencli` 及数据库（PostgreSQL/MySQL）备份准备受限、加密的存储位置；SQLite 备份即 data volume 快照。
6. 实例级空闲回收要求 daemon 与每个 Browser Bridge profile 都广告 `adapter-tab-reclaim-v1`。成对固定已正式发布并核验的 CLI `2.0.2-fengwk.7` / extension `1.0.39`；升级时必须复用原 CRX signing key；缺少能力的旧版本会明确拒绝实例启动，不降级到旧策略。

Hub 容器和 Chrome 以 UID/GID `1000:1000` 运行。若改用 bind mount，宿主目录必须允许该用户读写。

若 TLS 在 Gateway/反向代理终止而 Gateway 通过内部 HTTP 访问 Hub，必须将浏览器的精确 Origin 注入
`OPENCLI_HUB_VNC_ALLOWED_ORIGINS`，例如：

```text
OPENCLI_HUB_VNC_ALLOWED_ORIGINS=https://opencli-hub.example.com
```

多个 Origin 使用逗号分隔。仅允许 `scheme://host[:port]` 形式的精确 Origin；不要使用 `*`。
该配置仅放开 Hub VNC WebSocket 的 Origin 校验，不替代 Gateway 的认证、授权、限流和审计。

## 2. CRX signing key

Browser Bridge 的 CRX 由构建期的 RSA key 签名。Chrome extension identity 由该 key 的公钥导出，因此它是部署身份的一部分，不是临时构建输入。

### 生成和保存

```bash
umask 077
mkdir -p .secrets
openssl genpkey -algorithm RSA \
  -pkeyopt rsa_keygen_bits:2048 \
  -out .secrets/opencli-extension-signing-key.pem
chmod 600 .secrets/opencli-extension-signing-key.pem
```

默认路径 `.secrets/opencli-extension-signing-key.pem` 同时被 `.gitignore` 和 `.dockerignore` 排除。受管密钥服务、CI secret 文件或只读挂载也可使用：

```bash
export OPENCLI_HUB_EXTENSION_SIGNING_KEY_FILE=/secure/path/opencli-extension-signing-key.pem
docker compose -f compose.yml build
```

Dockerfile 将其作为 BuildKit secret `opencli_extension_signing_key` 挂载到单个 CRX 打包步骤。构建产物只保留 CRX、update manifest、build metadata 和 managed Chrome policy；私钥不应出现在 Git、Docker context、image history、image filesystem、运行时 volume 或日志中。

### 轮换

不要为普通升级重新生成 key。换 key 会改变 extension identity，已有 Chrome Profile 需要重新安装 Browser Bridge，可能改变 context discovery 的结果。必要轮换时：

1. 停止 Hub，验证数据库、Hub data/home volumes 的备份。
2. 在数据副本中用新 key 构建镜像，只启动一个 Instance。
3. 验证 managed extension 安装、网站登录态、`GET /api/instances/{id}` 的 contextId、VNC 和一条只读命令。
4. Hub 仅在观察到唯一的新 contextId 时自动重绑定；遇到 context 冲突或歧义时停止，分析 Profile/extension 状态或恢复备份。
5. 单 Instance 验收后才分批处理其他 Instance。

已经泄露或曾提交到版本库的 key 不得用于 release。

### GitHub 自动构建并发布镜像

推送 `main` 分支会触发 `.github/workflows/docker-publish.yml`，按数据库矩阵
`postgresql` / `mysql` / `sqlite` 分别构建 `linux/amd64` 镜像并推送以下 Docker Hub tag：

```text
<namespace>/opencli-hub:postgresql      （另有 :latest 与 :docker 别名）
<namespace>/opencli-hub:mysql
<namespace>/opencli-hub:sqlite
<namespace>/opencli-hub:sha-<db>-<short-commit>   # 每个变体各自的短 SHA tag
```

其中 `latest` 与 `docker` 仅对 PostgreSQL（默认变体）发布；`sha-<db>-<short>` 为每个变体各自的
短 SHA tag（如 `sha-mysql-abc1234`）。拉取镜像时按变体使用对应 tag，例如
`<namespace>/opencli-hub:mysql`。`OPENCLI_HUB_DATABASE` build-arg 决定变体，运行时没有 profile 切换。

仓库需要配置：

| 类型 | 名称 | 说明 |
|---|---|---|
| Secret | `DOCKERHUB_USERNAME` | Docker Hub 用户名；兼容旧名称 `DOCKER_USERNAME`。 |
| Secret | `DOCKERHUB_TOKEN` | Docker Hub access token；兼容旧名称 `DOCKER_PASSWORD`。 |
| Secret | `OPENCLI_HUB_EXTENSION_SIGNING_KEY` | 完整 RSA PEM；必须使用受保护且长期稳定、未泄露的 key。 |
| Variable | `DOCKERHUB_NAMESPACE` | 可选镜像命名空间；缺省使用 Docker Hub 用户名。 |

workflow 也支持手工触发。签名 key 通过 BuildKit secret
`opencli_extension_signing_key` 直接提供给 Docker build，不写入 checkout、build context
或镜像。构建会绕过 `opencli-assets` stage 的缓存，确保 key 轮换后重新生成 CRX；其他
stage 仍使用 GitHub Actions cache。

## 3. 三种数据库变体

数据库变体在构建期选择（Maven profile `postgresql` / `mysql` / `sqlite`，Docker build-arg `OPENCLI_HUB_DATABASE`），
JAR 名为 `opencli-hub-web-1.0.0-{postgresql|mysql|sqlite}.jar`，运行时**没有** profile 切换。
每个变体每次启动都会通过 Spring SQL initialization 幂等执行当前变体的 `schema-database.sql`
（schema-only，无 data SQL；system settings 单例由应用首次读取时懒初始化）。

### 3.1 PostgreSQL（默认）

```bash
export OPENCLI_HUB_POSTGRESQL_PASSWORD="$(openssl rand -hex 32)"
docker compose -f compose.yml up --build -d
curl --fail --show-error http://127.0.0.1:8080/actuator/health
docker compose -f compose.yml ps
```

`compose.yml` 固定 `postgres:16`；PostgreSQL 官方 entrypoint 在新 volume 首次启动时创建 `opencli_hub`
数据库和应用账号。环境变量 `OPENCLI_HUB_POSTGRESQL_HOST/PORT/DATABASE/USERNAME/PASSWORD`，其中密码必填。

### 3.2 MySQL 8.4 LTS

```bash
export MYSQL_ROOT_PASSWORD="$(openssl rand -hex 32)"
export OPENCLI_HUB_MYSQL_PASSWORD="$(openssl rand -hex 32)"
docker compose -f compose.mysql.yml up --build -d
curl --fail --show-error http://127.0.0.1:8080/actuator/health
docker compose -f compose.mysql.yml ps
```

`compose.mysql.yml` 固定 `mysql:8.4` LTS。fresh schema 的 DDL 仍使用 MySQL 5.7 兼容语法
（普通升序 B-tree 索引、`utf8mb4`、`timestamp(3)`），同一个 `schema-database.sql` 在 5.7 与 8.4 上都能建表；
但官方 compose 只针对 8.4 LTS，MySQL 5.7 仅是 legacy 库的兼容目标。接入已有/托管 MySQL 时 Hub 不创建数据库，
由维护者先建空库（`utf8mb4` / `utf8mb4_general_ci`）。环境变量 `OPENCLI_HUB_MYSQL_HOST/PORT/DATABASE/USERNAME/PASSWORD`，
密码必填。

### 3.3 SQLite（单进程单机）

```bash
docker compose -f compose.sqlite.yml up --build -d
curl --fail --show-error http://127.0.0.1:8080/actuator/health
docker compose -f compose.sqlite.yml ps
```

SQLite 变体使用内嵌 sqlite-jdbc，运行约束：

- **单 Hub 进程**：只有一个 Hub 进程打开数据库文件；
- JDBC URL 固定 `journal_mode=WAL` 与 `busy_timeout=5000`，Hikari 池钉死单连接（`maximum-pool-size: 1`），
  读写串行化；
- 数据库文件默认 `${OPENCLI_HUB_DATA_DIR}/database/opencli-hub.db`，可用 `OPENCLI_HUB_SQLITE_PATH` 覆盖；
- 两个 named volume：`opencli-hub-sqlite-data`（数据库、日志、资源和 Instance Profile）与
  `opencli-hub-sqlite-home`（OpenCLI home/data，显式命名避免 Dockerfile `VOLUME` 生成匿名卷）。

容器默认只将 Hub HTTP 发布到 `127.0.0.1:8080`。外部可见性由 Gateway 提供；VNC TCP 不应额外发布。

## 4. H2 退役说明（legacy）

H2 已从生产退出，**仅保留为测试数据库**（Maven `test` scope）；仓库不再提供 `compose.h2.yml`、
`local-h2`、`docker-h2` 生产指令，也没有自动 in-place 转换工具。旧 H2 使用者迁移到受支持数据库
（推荐 PostgreSQL）时：先在旧版本上停止 Hub 并备份（H2 文件 + 资源/Profile/home 卷），按旧文档导出
业务数据，再在目标库新装当前版本并导入，最后校验登录态、VNC、历史 Execution 与资源。不要期望新版本
读取旧 H2 文件。

## 5. 备份与恢复

停止 Hub 后再取得可恢复快照，避免数据库、资源、Profile 与 OpenCLI home 相互不一致。

### PostgreSQL

备份三个 named volume：

```text
opencli-hub-postgresql-data
opencli-hub-postgresql-hub-data
opencli-hub-postgresql-home
```

并创建可恢复的逻辑数据库备份，例如在维护窗口：

```bash
pg_dump --host "$OPENCLI_HUB_POSTGRESQL_HOST" --username "$OPENCLI_HUB_POSTGRESQL_USERNAME" \
  --dbname opencli_hub > opencli_hub.sql
```

### MySQL

同时备份：

```text
opencli-hub-mysql-data
opencli-hub-mysql-hub-data
opencli-hub-mysql-home
```

并创建可恢复的逻辑数据库备份，例如在维护窗口：

```bash
mysqldump --host "$OPENCLI_HUB_MYSQL_HOST" --user "$OPENCLI_HUB_MYSQL_USERNAME" \
  --password --single-transaction --routines --events opencli_hub > opencli_hub.sql
```

### SQLite

SQLite 变体只有两个 named volume（数据库在 data volume 内）：

```text
opencli-hub-sqlite-data
opencli-hub-sqlite-home
```

先停止 Hub，再复制 data volume（或先用 `sqlite3 .backup` 生成一致快照）；不要在线拷贝 db 文件，
也不要让第二个进程打开同一数据库文件。

对备份执行校验并定期在隔离环境演练恢复。MySQL DDL 隐式提交；发生迁移问题时，回滚方法是停止 Hub 并恢复迁移前备份，不是手写反向 DDL。

## 6. 升级和迁移

### 6.1 同一 schema 的镜像升级

1. 记录现有镜像 digest 和运行配置。
2. 等待或停止所有 Execution，停止 Hub。
3. 备份数据与数据库，保留当前 signing key。
4. 用相同 key 构建新镜像，启动相同 volume。
5. 检查 health、Instance Runtime、VNC、历史 Execution、资源和登录态。

### 6.2 OpenCLI CLI / extension artifact lock

Hub 镜像默认从 `scripts/docker/opencli-artifact.lock.env` 读取 OpenCLI CLI 与 Browser Bridge
extension 固定版本。`Dockerfile`、Compose、`scripts/docker/build-local.sh` 和 GitHub
workflow 共用该文件，因此官方 baseline 与已发布 fork Release 的切换都应优先编辑这一处。

最终镜像设置 `OPENCLI_DISABLE_UPDATE_CHECK=1`，关闭 OpenCLI 运行时 updater 提示与联网版本检查。
无论官方 baseline 还是 fork CLI，升级路径都是改 lock 后重建镜像，而不是容器内自动更新。

当前仓库已完成 OpenCLI 2 输出契约兼容，默认钉住已发布并验证的 fork Release：

```text
package=@jackwener/opencli
CLI version=2.0.2-fengwk.7
extension version=1.0.39
source revision=fengwk/OpenCLI@ea5796d6981310fd4df7efefbeeb3b50826dc0f2
```

OpenCLI 2 输出契约兼容性说明：
- **目录元数据**：Catalog 加载使用 `opencli list --manifest -f json`，全量无分页导出当前 registry 含 plugins 的完整参数元数据；同时兼容旧版 raw 数组 fixture，严格解包 `ok: true` 数组并拒绝普通分页 summary（避免仅返回前 25 项与缺失 args）。
- **命令输出与错误**：命令执行 `--format json` 输出 `{ok:true, data:[payload]}`，Hub 自动解包顶层 `data` 并写回 stdout 以对齐历史业务 payload API，不递归解包；当执行失败或返回错误封套 `{ok:false, error:{code, message, ...}}` 时，Hub 提取错误码与错误信息且保留退出码非 0 已有的错误信息，原始 stdout 保持不变作为错误诊断。
- **插件列表**：`opencli plugin list -f json` 输出 `{ok:true, data:[...]}` 自动解包，同时兼容旧版 raw 数组与官方空列表提示文本。

升级或切换 fork 时：

1. **成对升级**：CLI 与 extension 必须来自同一 OpenCLI Release；不要只更新 CLI 或只更新 extension。
2. **校验和强制**：CLI tarball 与 extension zip 都必须写入准确的 SHA256。`install-opencli.sh` /
   `install-extension.sh` 会在安装前校验；URL 模式缺少或错误 SHA 会直接失败。
3. **不要把未发布资产写入默认 lock**：本地试验可用 build-arg；提交到仓库的默认 lock 只能指向
   已公开发布的 npm tarball / GitHub Release 资产。
4. 构建后确认镜像内 `/opt/opencli/artifact-build-info.json` 反映解析结果；smoke 会比较
   `opencli --version` 与该文件中的 `cli.version`。

当前 fork Release（tag `fork-v2.0.2-fengwk.7`，CLI `2.0.2-fengwk.7` + extension `1.0.39`）：

```bash
# scripts/docker/opencli-artifact.lock.env
OPENCLI_PACKAGE=@jackwener/opencli
OPENCLI_VERSION=2.0.2-fengwk.7
OPENCLI_CLI_URL=https://github.com/fengwk/OpenCLI/releases/download/fork-v2.0.2-fengwk.7/jackwener-opencli-2.0.2-fengwk.7.tgz
OPENCLI_CLI_SHA256=f414d143993852c16d8c4be18f8cfa684b24897781e76a5b894d94890d460cec
OPENCLI_SOURCE_REVISION=fengwk/OpenCLI@ea5796d6981310fd4df7efefbeeb3b50826dc0f2
EXTENSION_VERSION=1.0.39
OPENCLI_EXTENSION_URL=https://github.com/fengwk/OpenCLI/releases/download/fork-v2.0.2-fengwk.7/opencli-extension-v1.0.39.zip
OPENCLI_EXTENSION_SHA256=f9d4330885818539177df946044d09fa8dbb38d9f41383ac7733eaa865bff8c0
```

`douyin search` 是 CLI 内置命令：`2.0.2-fengwk.5` 让导航与结果等待共用 `--timeout`（默认 120 秒），交付此修复需要升级 Hub 镜像，只更新独立插件不会生效。该次 CLI 修复保持 Bridge `1.0.39`，与前一 Release 的扩展文件内容一致。

`2.0.2-fengwk.7` 保留 `.5`/`.6` 的全部修复（`douyin search` 统一超时、普通祖先遮挡层点击修复），并新增按次动态插件加载能力（`--plugin` / `OPENCLI_PLUGINS`）。本轮 Bridge 仍为 `1.0.39`；CLI 与 extension URL/SHA256 均使用 `.7` 同一 Release 的实际资产，继续复用生产 CRX signing key。

镜像升级不会更新已有的插件卷。确认 CLI/extension 满足上述正式配套版本后，通过
[`/plugins` 的插件维护流程](plugins.md) 执行“更新已安装”，将五个 `my-opencli` 插件同步至已发布的
[`v0.1.72`](https://github.com/fengwk/my-opencli/releases/tag/v0.1.72)。该版本将 ChatGPT 多图输出迁移为 Chrome 原生文件下载，并保留此前各插件修复；
先确认容器内 `opencli --version` 至少为 `2.0.2-fengwk.6`（当前默认 pin 为 `2.0.2-fengwk.7`）。旧 `.5` 宿主必须先更新镜像；已满足宿主版本时无需为插件更新再次重建镜像。
维护前确认没有执行中/排队任务，更新成功后核对 `/api/plugins/installed` 的真实版本与命令目录；
空 `desiredPlugins` 的“安装默认集合”可能跳过已装插件，单独刷新 Catalog 也不会升级代码。

Gemini 新版 `processSession` WebChannel 适配仍延期；本次正式 Bridge `1.0.39` 只修复 idle 标签恢复，
不包含实验性 WebChannel 适配，也不把插件版本号同步当作 Gemini 新协议已验证。

可选 build-arg 仅覆盖**单次构建**，不改变仓库默认 pin：

| Build arg | 覆盖内容 |
|---|---|
| `OPENCLI_PACKAGE` | npm package 名 |
| `OPENCLI_VERSION` | CLI 期望版本（安装后 `opencli --version` 必须精确匹配） |
| `OPENCLI_CLI_URL` | CLI tarball URL；与 SHA 必须成对覆盖，不可只改一侧 |
| `OPENCLI_CLI_SHA256` | CLI tarball SHA256；与 URL 必须成对覆盖 |
| `OPENCLI_SOURCE_REVISION` | 写入 `artifact-build-info.json` 的来源修订 |
| `EXTENSION_VERSION` | extension 版本；CRX 打包也使用解析后的值 |
| `OPENCLI_EXTENSION_URL` | extension zip URL；与 SHA 必须成对覆盖 |
| `OPENCLI_EXTENSION_SHA256` | extension zip SHA256；与 URL 必须成对覆盖 |

静态校验：

```bash
scripts/docker/validate-opencli-artifact-lock.sh
scripts/docker/test-install-opencli.sh
scripts/docker/test-install-chrome-policy.sh
```

镜像构建生成的 `/etc/opt/chrome/policies/managed/opencli-hub-extension.json` 同时承载 Bridge 强制安装和 URL 导航策略：`URLBlocklist` 默认阻止任意 scheme，`URLAllowlist` 仅放行 `http(s)`、`about`、`data`、`blob`、`filesystem`、`ws(s)` 等浏览器自动化所需协议，不开放 `file:`、`mailto:` 或自定义外部协议。该策略位于容器镜像内，作用于该容器启动的所有 Hub Chrome Profile，不修改宿主 Chrome；Chrome 147+ 的通配符不覆盖内部 `chrome://` / `chrome-extension://` 页面，Bridge 扩展页面不受影响。URLBlocklist 限制的是 URL/导航加载，不是完整网络过滤，不能替代 Gateway、代理和容器出站控制。

#### 6.2.1 旧 Profile 的扩展更新与能力就绪

镜像内 `/opt/opencli/extension/manifest.json` 的版本表示构建资产版本，不保证已有
Profile 正在运行该版本。Chrome 可以先启动 Profile 内的旧 Browser Bridge，再通过
managed policy 和 loopback CRX 服务异步更新。Hub 使用现有
`opencli.hub.browser.startup-timeout-millis`（默认 `60000` ms）等待目标 profile 广告
`adapter-tab-reclaim-v1`；期间保持 Chrome 存活、Instance 处于 STARTING，不接收任务。
只有能力握手就绪才进入 RUNNING；永久不支持仍在超时后明确拒绝，并显示最后观察到的扩展版本和能力列表。

出现能力错误时，先只读对照镜像资产与 daemon 握手（替换容器名）：

```bash
docker exec <hub-container> sh -c '
  opencli --version
  jq "{sourceRevision,cliVersion:.cli.version,extensionVersion:.extension.version}" \
    /opt/opencli/artifact-build-info.json
  jq "{extensionId,extensionVersion,crxSha256}" /opt/opencli/crx/build-info.json
  curl --fail --silent --show-error -H "X-OpenCLI: 1" http://127.0.0.1:19825/status \
    | jq "{daemonVersion,capabilities,profiles:[.profiles[]? |
        {contextId,extensionVersion,capabilities}]}"
'
```

最后一项的 `profiles[].extensionVersion` 来自实际加载扩展的 hello，与镜像资产版本
应分开判断。启动失败的 Chrome 已退出时 `profiles` 可能为空，不能据此认定升级完成；
结合实例 Chrome 日志、CRX 服务和 managed policy 继续排查。保留原 signing key、Profile、
Cookie 与登录数据；不要删除 Profile、手改 capability 或关闭安全门禁，不要反复重启共享 daemon。

### 6.3 数据库升级与迁移

#### 6.3.1 三库标准升级顺序

跨版本的数据库结构升级必须在维护停机窗口执行，严格遵循以下顺序：

1. **停服务**：等待或停止正在运行的 Execution，停止所有 Hub 进程/容器，避免迁移期间发生并发读写。
2. **备份**：按 §5 备份数据库（PostgreSQL/MySQL 逻辑导出，SQLite 数据卷快照）以及 Hub 存储与 Profile 卷。
3. **执行迁移**：针对当前使用的数据库变体执行对应的迁移脚本（见下方各数据库章节），并检查输出确认迁移成功。
4. **升级应用**：部署包含新版本的 Hub 镜像或 JAR 包（必须使用相同的 CRX signing key，保留现有 Profile 身份）。
5. **启动并验证**：启动 Hub，调用 `GET /actuator/health` 与 `GET /api/instances` 确认状态正常，查看实例 `maxConcurrency` 字段，并执行只读命令验证端到端功能。

#### 6.3.2 并发度（maxConcurrency）与排队（maxPending）配置说明

- **配置范围与默认值**：
  - `maxConcurrency`：合法范围 `1..4`，默认值 `1`。所有数据库升级脚本均将现有历史 Instance 行设置为 `1`，确保升级后保持原有的单并发/串行行为，不产生非预期的并发冲击。
  - `maxPending`：合法范围现为 `0..50`（新建默认 `5`；旧 Instance 保留既有设定值），现有旧库的 `max_pending` 列无需重建。
  - Compose 可通过 `OPENCLI_HUB_DEFAULT_MAX_CONCURRENCY` 覆盖创建请求未提供 `maxConcurrency` 时的默认值；建议生产保持 `1`，仅对明确选定的 Instance 在管理页单独灰度调高。
- **maxPending=0 语义**：`maxPending = 0` 表示该 Instance 不启用排队缓冲。当该 Instance 正在执行的任务数达到 `maxConcurrency` 时，新提交的请求将无法排队，立即被拒绝并返回 HTTP 429 (`INSTANCE_QUEUE_FULL`)。
- **总承载容量**：每个 Instance 的最大承载任务数为 `maxConcurrency + maxPending`。
- **自动负载分配**：Hub 以每个 Instance 已接受但尚未终态的任务总数
  `acceptedNotTerminalCount` 作为路由负载，覆盖执行中、排队中以及 Dispatcher
  接收到线程池指标可见前的交接窗口；优先选择该总数最小的 Instance，不按
  `maxConcurrency` 归一化。负载相同时再比较 `priority`，最后按 Instance ID 稳定打破平局。
- **并发调度与独占规则**：
  - 浏览器命令（`browser=true`）且 `siteSession=EPHEMERAL` 时按 `PARALLEL_SAFE` 执行，最多并行 `maxConcurrency` 个；不再依据 `access`、`defaultWindowMode`、受管输出规则或命令白名单分类；
  - `siteSession=PERSISTENT`、非浏览器命令、命令元数据无法解析或 `siteSession=null` 时 fail-safe 为 `EXCLUSIVE`，与同 Instance 的其他任务互斥。
- **同一 Site 跨实例并行启动错峰（Parallel Start Stagger）**：
  - 对于满足并行条件的 `PARALLEL_SAFE` 任务，Hub 在启动 OpenCLI 进程前通过 `HubExecutionStartStagger` 按命令规范化 `site` 进行全局跨实例启动错峰：
    - 首条同 site 任务立即启动；
    - 生命周期重叠的同 site 后续任务经由 FIFO 公平门控排队，相邻实际启动时间间隔取自 `[minMillis, maxMillis]` 随机区间（默认 `3000..5000` ms）；
    - 若前置任务出现超睡（oversleep），后续任务严格相对于前置任务的**实际启动时间**维持最小错峰间隔；
    - 错峰等待消耗执行 deadline，若无法在 deadline 前启动则以 `QUEUE_WAIT_TIMEOUT` 终止且不调用 OpenCLI；
    - `EXCLUSIVE` 独占任务及不同 site 任务完全旁路错峰；
    - 可通过环境变量 `OPENCLI_HUB_PARALLEL_START_STAGGER_MIN_MILLIS` 与 `OPENCLI_HUB_PARALLEL_START_STAGGER_MAX_MILLIS` 配置；两者均设为 `0` 时禁用错峰。
- **实例连续空闲回收超时（warmTabTtlSeconds）**：
  - 合法范围 `[-1, 2147483647]`，默认值 `1800`（秒，即 30 分钟）；
  - `-1` 不自动回收；`0` 在实例空闲后的下一次巡检回收；正数要求无执行中或待处理任务，连续空闲达到指定秒数；
  - 每次接收任务以及真实执行结束都会重置计时，排队、取消后仍在退出的任务也不能被当作空闲；实例持续有工作时，个别空闲 tab 可以保留更久；
  - 统一回收 OpenCLI 自有 adapter 页面，包括临时、常驻、keep-tab 与换 tab 遗留页面；用户手动打开、借用或移到用户窗口的页面不关闭；
  - 保留 Chrome、Profile、Cookie/登录数据和一个空白占位。这里的任务结束是 Hub CLI 任务生命周期结束，不是即梦等站点服务器异步生成结束；
  - 只有 Hub 决定自动回收时机；旧 `--warm-tab-ttl` 参数和逐 tab warm alarm 策略已移除，无配置切换或回退双轨。已有 `warmTabTtlSeconds` 字段与数据直接沿用新语义，无额外数据库迁移；
  - 扩展启动时迁移旧 warm alarm 与可验证的自有租约，随后只使用自有 tab ID 登记。旧版本已经丢失租约且没有 warm alarm 的历史孤儿页无法安全辨认，升级时应在任务停止后人工清理；不能仅凭窗口位置推断所有权，否则会误关用户页；
  - 每秒巡检、逐实例维护，失败下次重试。维护期间提交与生命周期操作互斥；HTTP 超时 7 秒，扩展操作截止时间 5 秒。缺少 `adapter-tab-reclaim-v1` 时需成对升级 CLI/extension，不应反复重启 daemon。
- **Canary 灰度与运维建议**：
  - 在多 Instance 生产环境中，建议采用 Canary 灰度策略：先选取 1 个非核心 Instance 将 `maxConcurrency` 从 `1` 调至 `2`，观察 Chrome 稳定性、内存占用与业务返回质量，确认稳定后再逐步推广。
- **Chrome / shm / 渲染进程稳定性边界**：
  - 增加并发 Tab 会提高 Chrome renderer、CPU、内存和 `/dev/shm` 共享内存压力；具体进程数量由 Chrome 的站点隔离与进程复用策略决定；
  - 容器必须维持 `shm_size: 2gb` 配置；
  - 运维需持续监控宿主内存、CPU 负载、Chrome renderer 崩溃（Crash）与 context 断开重连事件；若高负载下频繁发生 Tab 崩溃或 context 掉线，应将 `maxConcurrency` 降回较低值（例如 1 或 2）。

#### 6.3.3 PostgreSQL 迁移

PostgreSQL 变体在停机备份后执行：

```bash
psql -h "$OPENCLI_HUB_POSTGRESQL_HOST" -U "$OPENCLI_HUB_POSTGRESQL_USERNAME" -d opencli_hub \
  -f scripts/migrate-postgresql-instance-concurrency.sql
psql -h "$OPENCLI_HUB_POSTGRESQL_HOST" -U "$OPENCLI_HUB_POSTGRESQL_USERNAME" -d opencli_hub \
  -f scripts/migrate-postgresql-instance-warm-tab-ttl.sql
```

`migrate-postgresql-instance-concurrency.sql` 在事务块中幂等执行 `ALTER TABLE hub_instance ADD COLUMN IF NOT EXISTS max_concurrency int NOT NULL DEFAULT 1;`，附带 `information_schema` 校验输出，可安全重复执行。

`migrate-postgresql-instance-warm-tab-ttl.sql` 在事务块中幂等执行 `ALTER TABLE hub_instance ADD COLUMN IF NOT EXISTS warm_tab_ttl_seconds int NOT NULL DEFAULT 1800;`，同样具备校验输出与幂等性。

#### 6.3.4 MySQL 既有 schema 迁移

对于旧版本 MySQL 数据库，必须在停机窗口按此顺序执行（脚本兼容 MySQL 5.7 与 8.4）：

1. `scripts/migrate-mysql-uuid-ids.sql`
2. `scripts/migrate-mysql-browser-proxy-settings.sql`
3. `scripts/migrate-mysql-execution-indexes.sql`
4. `scripts/migrate-mysql-instance-priority.sql`
5. `scripts/migrate-mysql-execution-queued-at-immutable.sql`
6. `scripts/migrate-mysql-instance-state-changed-at-immutable.sql`
7. `scripts/migrate-mysql-instance-concurrency.sql`
8. `scripts/migrate-mysql-instance-warm-tab-ttl.sql`

每个脚本都有 `information_schema` 校验输出。完整字段、索引和回滚说明在各自的迁移文档中；不要跳过备份，也不要将 MySQL 8 volume 直接降级挂载到 5.7。

`migrate-mysql-instance-priority.sql` 为既有 `hub_instance` 增加 `priority int not null default 0`（自动路由负载相同时更高优先）。新库由当前变体的 `schema-database.sql` 建表即可；既有库必须在部署含该字段的 Hub 镜像前执行此脚本。

`migrate-mysql-execution-queued-at-immutable.sql` 去掉 `hub_execution.queued_at` 的 `ON UPDATE CURRENT_TIMESTAMP`，并使用稳定的 `gmt_create` 回填已被状态更新改写的历史入队时间。脚本结束时 `queued_at_rows_still_drifted` 应为 `0`。

`migrate-mysql-instance-state-changed-at-immutable.sql` 去掉 `hub_instance.state_changed_at` 的 `ON UPDATE CURRENT_TIMESTAMP`（`modify column state_changed_at timestamp(3) not null default current_timestamp(3)`）。与 `queued_at` 不同：`state_changed_at` 没有幸存列能还原被 `ON UPDATE` 覆盖的历史状态变更时间（`gmt_create` 是插入时间，`gmt_modified` 是最近一次任意更新），因此脚本**不伪造历史时间、不做回填**——既有已漂移值不可恢复，只保证此后的状态变更写入正确。脚本结束时信息 schema 中该列 `extra` 不应再包含 `on update CURRENT_TIMESTAMP`。

`migrate-mysql-instance-concurrency.sql` 为既有 `hub_instance` 增加 `max_concurrency int not null default 1`（合法范围 1..4，默认 1）。历史行保持 `1`，原有单并发串行行为不受影响。

`migrate-mysql-instance-warm-tab-ttl.sql` 为既有 `hub_instance` 增加 `warm_tab_ttl_seconds int not null default 1800`（合法范围 `[-1, 2147483647]`，默认 1800）。历史行保持 `1800`。

#### 6.3.5 SQLite 迁移

SQLite 变体在停止 Hub 进程并备份数据卷后执行 shell 脚本：

```bash
# 传入 SQLite 数据库文件路径（支持含空格路径）
scripts/migrate-sqlite-instance-concurrency.sh /path/to/opencli-hub.db
scripts/migrate-sqlite-instance-warm-tab-ttl.sh /path/to/opencli-hub.db
# 或通过环境变量指定
OPENCLI_HUB_SQLITE_PATH=/path/to/opencli-hub.db scripts/migrate-sqlite-instance-concurrency.sh
OPENCLI_HUB_SQLITE_PATH=/path/to/opencli-hub.db scripts/migrate-sqlite-instance-warm-tab-ttl.sh
```

脚本安全检测 `hub_instance` 表中是否存在对应列，执行 `ALTER TABLE hub_instance ADD COLUMN ...`，失败即退出，且可安全重复执行（幂等）。

## 7. 日常检查

```bash
curl --fail --show-error http://127.0.0.1:8080/actuator/health
curl --fail --show-error http://127.0.0.1:8080/api/instances
curl --fail --show-error 'http://127.0.0.1:8080/api/logs/system?lines=200'
```

检查以下状态：

- `health` 为 `UP`；
- Instance `state`、`lastErrorMessage`、`maxConcurrency`、`maxPending`、`runtime.activeCount`、`runtime.pendingCount` 合理；
- `GET /api/instances/{id}/vnc/status` 的 `vncAvailable` 与实际状态一致；
- CRX loopback server 仅容器内部可用；
- 日志、资源、Profile 和数据库备份按保留策略执行。

### 7.1 插件维护

Hub 可通过管理页 `/plugins` 或 `/api/plugins/*` 配置插件源，并调用官方：

```bash
opencli plugin install|update|list
```

要点：

- 插件文件落在 `/var/lib/opencli/.opencli/`，随 opencli 数据卷持久化；
- 同步成功后会自动刷新 Command Catalog；也可 `POST /api/plugins/reload-catalog`；
- 同步可能耗时数分钟（clone/npm/transpile），Gateway timeout 需覆盖；
- 新增/编辑 source 只保存配置；只有运维人员手动触发 source 操作才会运行官方 CLI；
- 删除插件源配置默认**不会** uninstall 已安装插件。

细节见 [OpenCLI 插件维护](plugins.md)。

## 8. 故障处理

| 问题 | 处理顺序 |
|---|---|
| BuildKit 报 secret 缺失 | 检查 key 路径、权限和非空状态；不要用环境变量字符串或提交文件代替 secret。 |
| 数据库变体 Hub 未启动 | PostgreSQL/MySQL：先检查 DB service health、密码变量、JDBC host/database；SQLite：检查 `OPENCLI_HUB_DATA_DIR` 磁盘、WAL 文件权限和**单进程**约束；再看 Hub console log。 |
| Chrome 启动失败 | 查看 Instance 的 CHROME/XVFB/OPENBOX/X11VNC 日志；确认 shm/seccomp、UID 1000 volume 权限和 Chrome binary。 |
| Browser Bridge 不连接 | 检查 managed policy、CRX server、Chrome log；不要添加被 Chrome 拒绝的 unpacked extension flags。 |
| VNC WebSocket 失败 | 查询 VNC status；确认 Gateway 转发 Upgrade；不要映射 x11vnc TCP 端口到外部。 |
| CUSTOM proxy 无法访问 | 从容器网络检查 DNS/路由；确认 URI 无凭据且有端口；bridge 下宿主 loopback 不可直接使用。 |
| 执行长时间等待 | 检查 Instance 排队数、Gateway timeout 和 command timeout；execute 是 202 异步契约，客户端必须轮询，不要用自动重试写命令代替业务幂等。 |
| 插件 sync 失败 | 查看源 `lastError`、容器网络/git 可达性、`opencli plugin list` 与 `/var/lib/opencli/.opencli` 权限。 |
| 插件已装但命令不可见 | 调用 `POST /api/plugins/reload-catalog`；确认命令为 public 且 Instance websites 已启用对应 site。 |

## 9. 发布验证

发布候选至少执行：

```bash
export JAVA_HOME=/path/to/jdk-17
env JAVA_HOME="$JAVA_HOME" mvn -B -ntp clean test
(cd frontend && npm ci && npm test && npm run lint && npm run build)
# 三个数据库变体构建 + JDBC driver 隔离校验（CI verify.yml 的 java job 等价检查）
env JAVA_HOME="$JAVA_HOME" mvn -B -ntp -Ppostgresql clean package
env JAVA_HOME="$JAVA_HOME" mvn -B -ntp -Pmysql clean package
env JAVA_HOME="$JAVA_HOME" mvn -B -ntp -Psqlite clean package
# 三套 Compose 静态校验（密码占位）
OPENCLI_HUB_POSTGRESQL_PASSWORD=dummy docker compose -f compose.yml config
OPENCLI_HUB_MYSQL_PASSWORD=dummy MYSQL_ROOT_PASSWORD=dummy docker compose -f compose.mysql.yml config
docker compose -f compose.sqlite.yml config
find scripts -type f -name '*.sh' -print0 | xargs -0 -n1 bash -n
scripts/docker/validate-opencli-artifact-lock.sh
scripts/docker/test-install-opencli.sh
git diff --check
```

准备好 signing key 后，再运行 `scripts/docker/smoke-sqlite.sh`。它验证镜像、health、Hub API、OpenCLI 版本（对照
`/opt/opencli/artifact-build-info.json`）和 CRX loopback health；不会创建 Instance 或覆盖 Chrome 登录态 E2E。
PostgreSQL/MySQL 变体由 CI 的矩阵构建与三套 Compose 校验覆盖。
