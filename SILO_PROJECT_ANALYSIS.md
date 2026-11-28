# SILO 项目分析报告

## 分析基准

本报告基于当前工作区源码，而不是仅依据 README：

- 当前提交：`4ed0ad6a8`，工作区干净。
- Go 版本：`go1.27.4 windows/amd64`。
- README 所述最新正式版本：`SILO 20261112`。
- 已实际运行并通过：
  - `go test ./internal/auth`
  - `go test ./internal/dsync`
  - `go test ./internal/config/...`
  - `go test ./cmd -run '^TestNewObjectLayer$' -count=1`
- 未运行完整 `cmd` 测试套件、多节点集群、Kubernetes、故障注入或性能测试。

因此，下文对实现机制的描述是**源码确认事实**；对生产容量、SLA、性能及真实部署效果的判断，会明确标注为“推测”或“需要进一步验证”。

---

# 一、项目定位

## 1.1 它是什么

SILO 是一个由 PGSTY 维护的 **S3 兼容对象存储服务器**，源自 MinIO 社区版代码，但已经形成独立的产品和交付体系。

[README.md](file:///H:/go/git/silo/README.md) 和 [README_ZH.md](file:///H:/go/git/silo/README_ZH.md) 明确了它的核心定位：

> 改名的是产品与交付物，不是协议与你的数据。

具体表现为：

- 二进制、服务、镜像、软件包和 Helm Chart 使用 `silo` 名称。
- 保留 S3 API、`MINIO_*` 环境变量、`minio_*` 指标、`x-minio-*` 请求头、`/minio/*` 路由和 `.minio.sys` 存储格式。
- Go 模块仍为 `github.com/minio/minio`，以减少兼容性破坏。
- 正式支持的是 PGSTY 组合：`silo + silo-console + mcli + silo-pkg`。
- 与未修改的上游 MinIO/MC 仅保持“尽最大努力”的兼容，不把上游作为正式发布验收目标。

所以，SILO 不只是“给 MinIO 改名字”，而是：

1. 延续社区版服务器；
2. 维护安全修复和发布工程；
3. 提供完整控制台；
4. 保持既有协议、数据和运维接口可迁移；
5. 建立 PGSTY 自己协调的组件版本线。

## 1.2 解决什么问题

它解决的核心问题是：

> 如何在普通服务器或 Kubernetes 上，用一组本地磁盘构建高可用、可扩展、S3 兼容的对象存储服务。

Pigsty 的一个明确生产用途是承载 PostgreSQL 备份，但代码实现的是通用对象存储，不只服务于备份。

## 1.3 核心功能

从实际路由和源码可以确认以下能力：

| 功能域 | 已实现能力 |
|---|---|
| S3 对象 API | Bucket/Object 创建、读取、写入、删除、列表、Copy、Range、条件请求 |
| 分片上传 | Initiate、UploadPart、ListParts、Complete、Abort |
| 数据保护 | Reed-Solomon 纠删码、Bitrot 校验、读写仲裁、后台修复 |
| 版本与保留 | 版本控制、Delete Marker、Object Lock、Legal Hold、Retention |
| 身份与权限 | 内置 IAM、STS、LDAP、OIDC、身份插件、授权插件、桶策略 |
| 加密 | SSE-S3、SSE-KMS、SSE-C、Bucket 默认加密、KMS/KES 集成 |
| 跨站点复制 | Bucket Replication、Existing Object Resync、MRF 失败恢复 |
| 站点复制 | IAM、桶配置及部分服务账号状态的跨站点协调 |
| 生命周期 | 过期、非当前版本清理、Delete Marker 清理、向远程层 Transition、Restore |
| 批处理 | Batch Replicate、Batch KeyRotate、Batch Expire |
| 通知与扩展 | Webhook、Kafka、NATS、MQTT、AMQP、Redis、数据库、Elasticsearch、Lambda |
| 查询与归档扩展 | S3 Select、Snowball/ZIP 自动解包 |
| 运维接口 | Admin API、健康检查、Prometheus 指标、Trace、Heal、Decommission/Rebalance |
| 其他接入 | 可选 FTP/SFTP、内嵌 Web Console |

## 1.4 适用场景

适合：

- 自建 S3 兼容存储；
- 备份、归档、日志、镜像和静态资源存储；
- 需要版本控制和 Object Lock 的数据；
- 多节点、多磁盘纠删码部署；
- 跨机房或跨站点复制；
- 希望沿用 MinIO SDK、S3 客户端或既有 `.minio.sys` 数据的团队；
- PostgreSQL 备份仓库等基础设施场景。

不适合或不应当作：

- 关系型数据库；
- 完整备份产品本身；
- 多云统一命名空间；
- 无容量规划的无限存储；
- 对未修改上游 MinIO 有硬性兼容承诺的环境。

---

# 二、技术栈

## 2.1 语言与运行时

| 项目 | 当前配置 |
|---|---|
| 主语言 | Go |
| Go 最低/构建版本 | `go 1.27.4`，见 [go.mod](file:///H:/go/git/silo/go.mod) |
| 模块路径 | `github.com/minio/minio` |
| 正式构建 | `CGO_ENABLED=0`、`-trimpath`、`-tags kqueue` |
| 发布平台 | Linux、macOS、Windows；amd64、arm64 |
| 镜像架构 | Linux amd64/arm64 |
| 许可证 | AGPL-3.0-or-later |

`CGO_ENABLED=0` 使正式二进制基本自包含；Race 测试则改用 `CGO_ENABLED=1`。

## 2.2 关键依赖

### 存储与数据路径

- `github.com/klauspost/reedsolomon v1.14.2`：纠删码编码、解码和修复。
- `github.com/minio/highwayhash v1.0.4`：Bitrot 校验。
- `github.com/klauspost/compress`、`pgzip`、`lz4`：压缩和流处理。
- `github.com/secure-io/sio-go`、`aead.dev/mtls`：加密和相关安全能力。
- `github.com/minio/kms-go/kes`、`kms`：KMS/KES 交互。
- `github.com/pgsty/silo-pkg/v3 v3.16.1`：维护版共享包，正式源码优先直接导入。

### HTTP、CLI 与通信

- `github.com/minio/cli`：命令行。
- `github.com/minio/mux`：HTTP 路由。
- `github.com/gobwas/ws`：节点间 Grid WebSocket 通信。
- `github.com/coreos/go-systemd/v22`：systemd 通知。
- `go.etcd.io/etcd/client/v3 v3.7.4`：可选的 IAM 外部存储。
- `github.com/prometheus/client_golang`：指标。

### 身份与授权

- `github.com/go-ldap/ldap/v3`
- `github.com/coreos/go-oidc/v3`
- `github.com/golang-jwt/jwt/v4`
- OIDC、LDAP、mTLS、HTTP AuthN/AuthZ Plugin

### 外部事件集成

依赖中还包括 Kafka、NATS、MQTT、RabbitMQ、Redis、MySQL、PostgreSQL、Elasticsearch 等客户端。它们表示**可配置集成能力**，不代表默认部署必须运行这些服务。

## 2.3 PGSTY 组件替换关系

[go.mod](file:///H:/go/git/silo/go.mod) 使用 `replace` 将历史模块路径切换到 PGSTY 维护版本：

- `github.com/minio/console`
  - 替换为 `github.com/pgsty/silo-console`
- `github.com/minio/mc`
  - 替换为 `github.com/pgsty/mc`
- 维护源码直接使用 `github.com/pgsty/silo-pkg/v3`
- `github.com/minio/minio-go/v7` 是明确保留的上游 SDK 依赖

这是“协议兼容”与“产品自主维护”之间的折中：保留历史 import path，但实际构建使用 PGSTY 组件。

## 2.4 外部组件清单

| 类型 | 组件 | 用途 | 是否默认必需 |
|---|---|---|---|
| 身份 | LDAP | 外部用户和组 | 否 |
| 身份 | OIDC Provider | STS/Web Identity | 否 |
| 密钥 | KMS/KES | 服务端加密密钥管理 | 否 |
| IAM 存储 | etcd | 分布式 IAM 持久化 | 否，可用对象存储后端 |
| 通知 | Kafka/NATS/MQTT/AMQP/Redis/Webhook 等 | 桶事件 | 否 |
| 远程层 | S3、兼容 MinIO 的服务、Azure Blob、GCS | ILM Transition | 否 |
| 复制 | 远端 S3 兼容站点 | Bucket Replication | 否 |
| 客户端 | mcli、S3 SDK | 运维和访问 | 客户端需要，服务端不一定 |
| 控制台 | silo-console | Web UI | 内嵌依赖，可关闭 |

---

# 三、代码结构与模块关系

## 3.1 顶层职责

| 目录/文件 | 职责 |
|---|---|
| [main.go](file:///H:/go/git/silo/main.go) | 极薄入口，初始化 `internal/init` 后调用 `cmd.Main` |
| `cmd/` | 服务端主体：CLI、启动、HTTP、IAM、对象层、纠删码、修复、复制、生命周期、批处理 |
| `internal/config/` | 各子系统配置模型、默认值、环境变量、动态配置 |
| `internal/bucket/` | 生命周期、复制、版本控制、CORS、桶加密等较独立的领域逻辑 |
| `internal/auth/` | 凭据模型、Access Key/Secret Key 处理 |
| `internal/crypto/` | 对象加密、SSE-C、SSE-KMS、SSE-S3 |
| `internal/grid/` | 节点间双向 WebSocket RPC 和流式通信 |
| `internal/dsync/`、`internal/lsync/` | 分布式和本地读写锁 |
| `internal/logger/` | 请求上下文、审计、日志目标 |
| `internal/event/`、`internal/pubsub/` | 事件模型和发布订阅 |
| `internal/s3select/` | S3 Select 的 CSV/JSON/Parquet 处理 |
| `buildscripts/` | 构建、交叉编译、测试、发布、包管理、兼容性守卫 |
| `.github/workflows/` | CI、发布、镜像、Helm、漏洞检查 |
| `helm/silo/` | Kubernetes Chart |
| `dockerscripts/` | 容器入口和镜像辅助脚本 |
| `docs/` | 主要保留上游参考资料、示例和测试夹具 |
| `silo.service`、`silo.env` | systemd 和兼容环境配置 |

## 3.2 核心模块关系

```mermaid
flowchart TB
    Client["S3 客户端 / mcli / SDK"]
    Console["内嵌 Console"]
    Admin["Admin API / mcli"]

    Client --> Edge["HTTP Server<br/>TLS / CORS / Trace / Limit"]
    Console --> Edge
    Admin --> Edge

    Edge --> Router["mux Router<br/>S3 / Admin / STS / KMS / Health"]
    Router --> Auth["签名认证 + IAM / Bucket Policy / Plugin"]
    Auth --> Handlers["S3 Handlers<br/>Bucket / Object / Multipart / Select"]

    Handlers --> Obj["ObjectLayer 接口"]
    Obj --> Pools["erasureServerPools<br/>多池路由 / 容量 / 跨池一致性"]
    Pools --> Sets["erasureSets<br/>对象名哈希到纠删码集"]
    Sets --> Erasure["erasureObjects<br/>PUT / GET / xl.meta / Healing"]
    Erasure --> Storage["StorageAPI<br/>本地磁盘或远程存储 RPC"]

    Storage --> Local["xlStorage<br/>本地文件系统"]
    Storage --> Remote["storageRESTServer<br/>Grid RPC"]

    Config["ConfigSys / BucketMetadataSys / IAMSys"]
    Config --> Obj

    Scanner["Data Scanner"]
    Scanner --> Heal["Healing / Bitrot / 清理"]
    Scanner --> Repl["Bucket Replication / MRF"]
    Scanner --> ILM["Lifecycle Expiry / Transition"]
    Scanner --> Batch["Batch Job Pool"]

    Repl --> RemoteS3["远端 S3 站点"]
    ILM --> Tier["S3 / Azure / GCS 远程层"]
```

### 重要架构判断

这是一个**模块化单体**，不是由多个独立微服务组成的系统：

- 一个 `silo` 进程同时承担 API、元数据、存储、IAM 和后台任务。
- `cmd` 是超大 Go package，大量子系统通过 `globalXxx` 协作。
- `ObjectLayer` 是存储抽象，但生产入口当前只创建 `erasureServerPools`。
- 文件系统单盘后端仍存在于测试和兼容代码中，但不能据此认为生产服务器存在独立的 FS 后端选择。

[server-main.go](file:///H:/go/git/silo/cmd/server-main.go) 的 `newObjectLayer` 直接返回：

```text
newErasureServerPools(ctx, endpointServerPools)
```

---

# 四、系统架构与启动流程

## 4.1 核心组件

### 1. API 边缘层

[configureServerHandler](file:///H:/go/git/silo/cmd/routers.go) 构造最终 HTTP Handler，注册：

- 分布式 Storage/Peer/Bootstrap/Lock/Grid 路由；
- Admin API；
- Health Check；
- Metrics；
- STS；
- KMS；
- S3 API。

全局中间件包括请求 ID、Trace、认证头与日期检查、请求大小限制、请求合法性、上传转发和桶转发。

路由使用 `SkipClean(true)` 和 `UseEncodedPath()`，避免自动规范化路径破坏对象名语义。

### 2. 控制与身份层

- `IAMSys`：用户、组、策略、STS、服务账号。
- `PolicySys`：桶策略。
- `BucketMetadataSys`：桶级配置。
- `ConfigSys`：服务器配置。
- `NotificationSys`：节点间配置变更通知。

### 3. 对象存储层

层次为：

```text
erasureServerPools
  └── erasureSets
        └── erasureObjects
              └── StorageAPI
```

- Pool：可独立扩缩容、退役和重平衡的存储池。
- Set：一个纠删码组。
- Object：数据与元数据实际读写、仲裁和修复。
- StorageAPI：本地磁盘或远程节点磁盘的统一接口。

对象通过哈希选择 Set。现代格式使用 `SIPMOD` 或 `SIPMOD+PARITY`，见 [hashKey](file:///H:/go/git/silo/cmd/erasure-sets.go)。

### 4. 节点间协调层

- `internal/grid`：单连接双向 RPC，支持普通调用和流式调用。
- `internal/dsync`：分布式读写锁。
- `storageRESTServer`：把远端磁盘包装为 `StorageAPI`。
- 节点请求使用基于 root secret 的 JWT，并检查时间偏差，默认允许 15 分钟。

## 4.2 启动流程

```mermaid
flowchart TD
    A["main.go"] --> B["cmd.Main / CLI"]
    B --> C["serverMain"]
    C --> D["加载环境变量<br/>解析端点与磁盘布局"]
    D --> E["Bitrot / Erasure / Compression 自检"]
    E --> F["KMS 配置与 root 凭据"]
    F --> G["初始化全局子系统"]
    G --> H["初始化 Grid 与分布式 Lock Grid"]
    H --> I["注册路由并启动 HTTP 监听"]
    I --> J["newObjectLayer<br/>创建纠删码池与集合"]
    J --> K["等待 HealthyRead<br/>读仲裁成功"]
    K --> L["初始化服务器配置"]
    L --> M["后台初始化 IAM / Console / FTP / SFTP"]
    M --> N["后台初始化 Scanner / Replication / ILM"]
    N --> O["加载桶元数据 / Site Replication"]
    O --> P["启动 Batch Job Pool"]
    P --> Q["打印启动信息<br/>SdNotifyReady"]
```

关键细节：

1. **HTTP 监听早于对象层完成初始化**。此时监听存在不代表服务已经 ready；对象 API 可能返回未初始化错误。
2. `waitForQuorum` 会等待 `HealthyRead`，除非调试模式跳过。
3. 可选 `MINIO_SYNC_BOOT=on` 会冻结部分 API，直到桶通知子系统初始化完成。
4. IAM、Console、Scanner、复制、生命周期和批处理大量在后台 goroutine 中启动。
5. 健康检查区分：
   - `live`：进程能服务请求；
   - `ready`：额外检查配置的 KMS/etcd；
   - `cluster`：所有 Set 的写仲裁；
   - `cluster-read`：所有 Set 的读仲裁。

## 4.3 磁盘上的数据布局

概念布局如下：

```text
<drive>/
├── .minio.sys/
│   ├── config/                 服务器配置
│   ├── buckets/<bucket>/
│   │   └── .metadata.bin       桶元数据
│   ├── iam/                    内置 IAM 数据
│   ├── tmp/                    临时对象和修复数据
│   ├── multipart/              分片上传
│   └── ...                     复制、批处理、层配置等
└── <bucket>/<object>/
    ├── xl.meta                 对象元数据与版本信息
    └── <DataDir>/
        └── part.1              纠删码数据分片
```

需要注意：

- 小对象可能内联在 `xl.meta` 中，不一定有独立 `part.1`。
- 多版本对象的版本信息集中保存在 `xl.meta`。
- V3 格式的分片上传采用较扁平的目录结构。
- `.minio.sys` 是内部元数据桶，不是可选的外置数据库。

---

# 五、关键实现机制

## 5.1 API 路由与请求处理

S3 路由同时支持：

- Path Style：`/<bucket>/<object>`
- Virtual Host Style：`<bucket>.<domain>/<object>`

路由根据 Method、Header、Query 和路径选择 Handler。例如：

- `PUT /bucket/key` → `PutObjectHandler`
- `PUT /bucket/key?partNumber=...&uploadId=...` → `PutObjectPartHandler`
- `POST /bucket/key?uploads` → `NewMultipartUploadHandler`
- `GET /bucket?list-type=2` → `ListObjectsV2Handler`
- `POST /bucket?delete` → `DeleteMultipleObjectsHandler`
- `POST /bucket/key?select&select-type=2` → `SelectObjectContentHandler`

路由源码见 [api-router.go](file:///H:/go/git/silo/cmd/api-router.go)。

## 5.2 认证与授权

### 认证

整体支持：

- Signature V2；
- Signature V4；
- Presigned URL；
- AWS chunked streaming signature；
- STS 临时凭据；
- 服务账号。

全局 `setAuthMiddleware` 主要负责认证类型、日期和时间偏差检查；具体 Handler 再完成完整验签、资源解析和授权。

核心流程是：

```text
请求
 → 识别认证类型
 → 验证签名与时间
 → 从 root / IAM / STS 查找凭据
 → 写入请求上下文 Cred、Owner、Claims
 → 按 Action + Bucket + Object + Version + Conditions 授权
```

[authenticateRequest](file:///H:/go/git/silo/cmd/auth-handler.go) 和 [authorizeRequestWithTags](file:///H:/go/git/silo/cmd/auth-handler.go) 是主要入口。

### 授权

授权分两条路径：

- 匿名请求：只检查 Bucket Policy。
- 已认证请求：检查 IAM 用户/组策略、STS Session Policy、服务账号继承策略。

[IAMSys.IsAllowed](file:///H:/go/git/silo/cmd/iam.go) 的行为：

1. 配置了 AuthZ Plugin 时，交给插件；
2. 本地 owner 直接允许；
3. STS 用户执行 STS 专用检查；
4. 服务账号按父用户及自身策略检查；
5. 普通用户合并用户和组策略；
6. 无策略或策略不存在时拒绝。

Admin API 还使用 `validateAdminReq` 做动作级权限检查，例如 Heal、Rebalance、Batch、IAM 管理等都要求对应 Admin Action。

### 外部身份与插件

- LDAP：用户和组来源。
- OIDC：STS/Web Identity。
- mTLS：客户端证书身份。
- AuthN Plugin：HTTP(S) 认证钩子。
- AuthZ Plugin/OPA：HTTP(S) 授权决策。

插件配置见：

- [identity/plugin/config.go](file:///H:/go/git/silo/internal/config/identity/plugin/config.go)
- [policy/plugin/config.go](file:///H:/go/git/silo/internal/config/policy/plugin/config.go)

## 5.3 元数据管理

元数据分为三类。

### 对象元数据：`xl.meta`

保存：

- 对象大小和实际大小；
- ETag、Content-Type、用户元数据；
- 版本 ID、删除标记、是否最新版本；
- 每个 part 的大小、校验和和位置；
- 数据/校验块数量；
- 磁盘分布顺序；
- 加密、压缩、复制、Object Lock、Transition 状态。

读取时并行读取多个磁盘的 `xl.meta`，然后按 ModTime、ETag、版本和元数据哈希寻找 quorum，而不是信任单盘。

关键函数：

- `readAllFileInfo`
- `getObjectFileInfo`
- `findFileInfoInQuorum`
- `pickValidFileInfo`

### 桶元数据：`.metadata.bin`

`BucketMetadata` 集中保存：

- Policy；
- Notification；
- Lifecycle；
- Object Lock；
- Versioning；
- Encryption；
- Tagging；
- Quota；
- Replication；
- Bucket Targets；
- CORS。

它通过 `.minio.sys/buckets/<bucket>/.metadata.bin` 持久化，并在内存中缓存。更新使用 `metadata.lock` 串行化读—改—写，保存后通知其他节点刷新。

相关实现：

- [bucket-metadata.go](file:///H:/go/git/silo/cmd/bucket-metadata.go)
- [bucket-metadata-sys.go](file:///H:/go/git/silo/cmd/bucket-metadata-sys.go)

### IAM 与服务器配置

- 无 etcd 时，IAM 持久化在对象存储后端。
- 配置 etcd 后，使用 `IAMEtcdStore`。
- 服务器配置同样通过 `ConfigSys` 和对象层持久化。
- Bucket Metadata、IAM 和配置最终都依赖对象层的 quorum 与修复能力。

## 5.4 对象写入

[PutObjectHandler](file:///H:/go/git/silo/cmd/object-handlers.go) 到 `erasureObjects.putObject` 的主流程如下：

```mermaid
flowchart TD
    A["PUT 请求"] --> B["路径 / Header / Content-Length / 校验和验证"]
    B --> C["PutObject 权限与标签条件授权"]
    C --> D["流式验签"]
    D --> E["配额 / Object Lock / 条件写检查"]
    E --> F["可选压缩"]
    F --> G["可选加密"]
    G --> H["Pool 选择与对象命名空间锁"]
    H --> I["按对象哈希选择 Erasure Set"]
    I --> J["写入临时 DataDir 的 part.N"]
    J --> K["生成 Bitrot 校验与每盘 FileInfo"]
    K --> L["达到写 quorum"]
    L --> M["加锁并 rename 临时数据"]
    M --> N["写 xl.meta 元数据 quorum"]
    N --> O["清理旧 DataDir / 登记缺失修复"]
    O --> P["返回 ETag / VersionID"]
    P --> Q["发送事件 / 调度复制 / 调度 Transition"]
```

关键点：

- 数据先写临时目录，再 rename 到正式位置，降低半成品被读取的概率。
- 每个磁盘的 `xl.meta` 内容可能不同，因为 Erasure Index 和校验信息按盘设置。
- 写 quorum 不足会失败，但部分盘可能已有数据，后续由修复或清理机制处理。
- 多 Pool 部署会在 Pool 层协调当前权威副本、条件写和 Object Lock。
- 写成功后，缺失盘会进入 MRF 修复队列。

## 5.5 对象读取

[GetObjectNInfo](file:///H:/go/git/silo/cmd/erasure-object.go) 的流程：

1. 获取对象命名空间读锁。
2. 并行读取各盘 `xl.meta`。
3. 通过 quorum 选出权威 `FileInfo`。
4. 按 Erasure Distribution 重排磁盘。
5. 为每盘建立带 Bitrot 校验的 Reader。
6. 调用 Reed-Solomon `Decode` 重建对象流。
7. 处理 Range 和 part 偏移。
8. 按需解密、解压。
9. 非内联对象的读锁通常保持到 Reader 关闭。

因此，S3 Range Read 并不只是简单的文件 seek，还涉及：

- 逻辑偏移到 part 偏移的转换；
- 数据分片偏移转换；
- 跨盘解码；
- 校验失败时的磁盘替换；
- 加密/压缩对象的范围语义。

## 5.6 纠删码与仲裁

设：

- \(N\)：Set 磁盘数；
- \(P\)：校验盘数；
- \(D=N-P\)：数据盘数。

默认读 quorum 为 \(D\)。写 quorum 通常也是 \(D\)；当 \(D=P\) 时增加到 \(D+1\)，避免双方各半数形成分歧。

例如，仅用于解释：

- 8 盘 4 校验：\(D=4\)，通常可重建最多 4 个丢失分片，写需 5 盘成功。
- 4 盘 2 校验：\(D=2\)，通常可重建最多 2 个丢失分片，写需 3 盘成功。

这意味着：

> “允许损坏的盘数”不等于“任何情况下都能读写”。元数据 quorum、仲裁一致性和具体错误类型同样重要。

`putObject` 在可用性优化模式下还可能针对离线盘增加校验块数量。

## 5.7 Healing 与修复

[erasure-healing.go](file:///H:/go/git/silo/cmd/erasure-healing.go) 的 `healObject` 会：

1. 加对象锁；
2. 读取所有盘的元数据；
3. 确定元数据 quorum 和权威版本；
4. 检查各 part 是否存在、是否损坏；
5. 标记需要修复的磁盘；
6. 从健康盘建立 Bitrot Reader；
7. 使用 `erasure.Heal` 重建缺失或损坏分片；
8. 先写临时位置，再提交到正式位置；
9. 修复 `xl.meta` 和版本差异；
10. 超过可恢复能力时拒绝修复，避免制造更多不一致。

修复入口包括：

- 新盘加入后的自动修复；
- Data Scanner 周期检查；
- 读写过程中发现缺失元数据时入 MRF；
- Admin API 手动 Heal；
- Bucket、Prefix、Object 多级 Healing。

## 5.8 复制

Bucket Replication 的数据路径是：

```text
PUT 成功
 → 在对象元数据中写入 Pending 状态
 → scheduleReplication
 → 根据决策同步执行或进入 ReplicationPool
 → 按规则过滤目标 ARN
 → 对每个目标并发执行
 → 流式读取源对象并写入远端
 → 回写源对象复制状态
 → 失败进入 MRF
 → MRF 有限重试
 → Scanner 周期补偿
```

关键实现：

- `ReplicationPool`：普通、大对象、失败任务三类 worker。
- `replicateObject`：目标过滤、并发复制、状态回写。
- `replicateAll`：已有对象修复、元数据优先、远端缺失时完整复制。
- `queueReplicationHeal`：Scanner 补偿。
- MRF：持久化失败任务，避免只依赖内存队列。

需要区分：

- **Bucket Replication**：对象数据跨桶/跨站点复制。
- **Site Replication**：IAM、桶配置和服务账号等控制面协调。

## 5.9 生命周期与远程层

生命周期由两个路径触发：

1. **即时路径**：PUT、Copy、CompleteMultipart 后，对符合 Immediate Transition 的对象入队。
2. **扫描路径**：Data Scanner 周期评估过期、非当前版本、Delete Marker 和 Transition。

执行层分为：

- `expiryState`：过期和远程对象清理 worker；
- `transitionState`：Transition worker；
- `globalTierConfigMgr`：远程层配置与驱动缓存。

默认 ILM 配置为：

- Transition Workers：100；
- Expiration Workers：100。

队列满时不会无限阻塞，而是记录 missed task，依赖后续扫描补偿。

远程层通过 `WarmBackend` 抽象，支持：

- S3；
- MinIO 兼容端点；
- Azure；
- GCS。

Transition 后本地保留对象元数据和指向远程对象的引用，读取时从远程层取回。恢复对象则通过 Restore 流程重新落地到本地纠删码存储。

## 5.10 批处理

批处理不是 S3 Multi-Delete，而是 Admin Batch Job：

- `replicate`：批量复制；
- `keyrotate`：批量密钥轮换；
- `expire`：批量过期。

[StartBatchJob](file:///H:/go/git/silo/cmd/batch-handlers.go) 的流程：

1. 校验 Admin 请求；
2. 读取最大 4 MiB 的 YAML；
3. 捕获提交者身份；
4. 对任务涉及的桶和动作做授权；
5. 验证任务配置；
6. 生成 Job ID；
7. 持久化任务清单；
8. 加入 `BatchJobPool`；
9. Worker 执行并周期性持久化报告；
10. 支持取消、重启恢复、重试和过期报告清理。

启动时每节点创建 100 个 manifest worker，任务队列容量为 10000；队列满时任务可以保持为 paused，而不是立即丢弃。

## 5.11 其他重要机制

- **Multipart**：part 独立纠删码写入，Complete 时合成最终对象元数据。
- **Versioning/Delete Marker**：版本和删除标记保存在 `xl.meta`，删除逻辑会考虑当前版本、指定版本和 Object Lock。
- **Encryption**：PUT 路径可先压缩再加密；GET 通过 `NewGetObjectReader` 处理范围、解密和解压。
- **S3 Select**：独立 `internal/s3select` 实现 CSV、JSON、Parquet 查询。
- **Notification/Lambda**：对象事件通过发布订阅系统分发给配置目标。
- **FTP/SFTP**：作为可选接入层复用同一存储和身份体系。

---

# 六、工程实践

## 6.1 构建关系

[Makefile](file:///H:/go/git/silo/Makefile) 的主要目标：

| 目标 | 作用 |
|---|---|
| `make build` | 检查依赖、构建调试信息、生成正式 `silo` |
| `make test` | 先运行 verifiers 和 build，再执行全量 Go 测试 |
| `make verifiers` | lint、生成文件检查、品牌兼容守卫 |
| `make check-gen` | `go generate`、`go mod tidy`、CREDITS 和生成文件差异检查 |
| `make test-race` | Race 构建和测试 |
| `make crosscompile` | 检查六个正式 OS/架构组合 |
| `make docker` | 构建经典容器镜像 |
| `make docker-distroless` | 构建 distroless 镜像 |
| `make install` | 安装到 `$GOPATH/bin` |

正式构建注入了 Version、ReleaseTag、CommitID 等 ldflags，见 [gen-ldflags.go](file:///H:/go/git/silo/buildscripts/gen-ldflags.go)。

Makefile 大量调用 `env bash`。在 Windows 原生 PowerShell 下，完整 Make 流程需要 WSL 或兼容 Bash 环境；直接 `go build -o silo .` 则更简单。

## 6.2 配置与运行

常见启动方式：

```text
silo server /data --address :9000 --console-address :9001
```

关键配置入口：

- `MINIO_ROOT_USER`、`MINIO_ROOT_PASSWORD`；
- `MINIO_CONFIG`：YAML 配置；
- `MINIO_VOLUMES`、`MINIO_ARGS`：兼容部署参数；
- `MINIO_CONFIG_ENV_FILE`：容器环境文件，优先级较高；
- `-S`/`MINIO_CERTS_DIR`：证书目录；
- `MINIO_BROWSER`：控制台开关；
- 各 `MINIO_*` 子系统环境变量。

systemd 服务仍读取：

- `/etc/default/minio`
- `/etc/default/silo`

这是有意的迁移兼容设计，见 [silo.service](file:///H:/go/git/silo/silo.service)。

## 6.3 测试策略

测试分四层：

1. **领域包单测**  
   `internal/auth`、`internal/bucket/lifecycle`、`internal/dsync`、`internal/grid` 等。

2. **对象层和 API 测试**  
   `cmd` 中使用临时磁盘、`httptest`、签名请求和故障注入，覆盖单盘、纠删码、多 Pool、条件写、删除、版本和修复。

3. **Race 与一致性专项**  
   CI 对 S3 Select、多池删除、Object Lock、生命周期、Multipart、锁取消、复制标签等做 race 测试。

4. **集成脚本**  
   `docs/` 和 `buildscripts/` 中的多站点复制、IAM、Healing、Decommission、升级和容器测试。

`consistency_strict` 构建标签提供更强的诊断，但 [CONTRIBUTING.md](file:///H:/go/git/silo/CONTRIBUTING.md) 明确说明它不属于正常维护合同，不能用来声称已经实现分布式 fencing。

## 6.4 Docker

### 经典镜像

[Dockerfile.goreleaser](file:///H:/go/git/silo/Dockerfile.goreleaser)：

- UBI Micro 运行底座；
- 包含 `silo`、`mcli`、静态 `curl`；
- `mcli` 同时提供 `mc` 别名；
- 下载 mcli 时检查固定 SHA-256；
- 入口脚本最终 `exec` 到 `silo`，保证信号到达 PID 1；
- 支持 legacy 首个参数 `minio` 转换为 `silo`。

### Distroless

[Dockerfile.distroless](file:///H:/go/git/silo/Dockerfile.distroless)：

- 只包含服务端二进制及必要证书/许可证；
- 无 shell、无 mcli、无 curl；
- 使用二进制自身 `silo healthcheck ready`；
- `/data` 明确为 0777，以兼容无入口脚本的 rootless 场景。

## 6.5 Helm

[Chart.yaml](file:///H:/go/git/silo/helm/silo/Chart.yaml) 当前：

- Chart 版本：`7.1.0`
- App 版本：`RELEASE.2026-11-12T00-00-00Z`

[values.yaml](file:///H:/go/git/silo/helm/silo/values.yaml) 默认：

- `mode: distributed`
- `replicas: 16`
- `drivesPerNode: 1`
- `pools: 1`
- `persistence.enabled: true`

分布式模板生成 Headless Service 和 StatefulSet，并以稳定 Pod DNS 名称构造 Silo 端点。Chart 还包含：

- Secret；
- PVC；
- Ingress；
- NetworkPolicy；
- ServiceMonitor；
- PDB；
- 安装后创建桶、用户、策略和服务账号的 Job。

Helm 发布使用独立 `chart-.*` tag，与服务器 `RELEASE.*` tag 解耦。

## 6.6 CI/CD 与发布关系

```mermaid
flowchart LR
    PR["Pull Request"] --> GoCI["go.yml<br/>格式 / Build / Vet / Lint / Test / Race"]
    PR --> ReleaseTest["test-release.yml<br/>快照构建 / 包 / 镜像 / Helm 守卫"]

    Tag["RELEASE.* Tag"] --> Release["release.yml<br/>Draft + 二进制 + SBOM + 签名 + 包"]
    Release --> Draft["未发布 Draft Release"]
    Draft --> Sign["维护者 GPG 签署 RPM"]
    Sign --> Finalize["finalize-release.yml<br/>重算 SBOM / 校验和 / Attestation"]
    Finalize --> Publish["人工发布 Release"]
    Publish --> Docker["docker-release.yml<br/>从已发布制品构建镜像"]
    Docker --> Registry["Docker Hub 多架构镜像"]

    ChartTag["chart-.* Tag"] --> Helm["release-helm.yml"]
    Helm --> GHCR["GHCR Helm OCI Chart"]
```

发布工程的重点不是“能打包”，而是**制品身份和供应链一致性**：

- Release 必须从干净 tag 构建；
- 检查 tag 是否为主分支尖端且 CI 通过；
- 检查 silo-pkg、Console、mcli 的协调版本；
- GoReleaser 生成六平台二进制；
- Syft 生成 SPDX SBOM；
- Cosign 生成 keyless 签名；
- GitHub Attestation 生成构建证明；
- nFPM 生成 RPM/DEB/APK；
- RPM 签名后重新生成受影响制品材料；
- Docker 发布使用已发布二进制的校验和与 attestation，而不是重新猜测性构建。

---

# 七、开发与扩展

## 7.1 代码惯例

- 遵循现有 Go 风格和 `gofmt`。
- 保留既有版权和许可证头。
- 新文件使用 AGPL-3.0-or-later。
- 提交必须 DCO sign-off：`git commit -s`。
- 大量结构体使用 MessagePack 生成代码，修改后需运行 `go generate`。
- 枚举字符串由 `stringer` 生成。
- 修改兼容标识后需检查 `rebrand-guard` 基线。
- 公共产品文档主要在伴生文档站维护，不在本仓库重建文档站。

## 7.2 扩展点

| 扩展需求 | 主要扩展点 |
|---|---|
| 新 S3 API | `api-router.go`、Handler、`api-errors.go`、权限 Action、测试 |
| 新 Admin API | `admin-router.go`、Admin Handler、Admin Action |
| 新认证方式 | `internal/config/identity/*`、AuthN Plugin、STS Handler |
| 新授权方式 | AuthZ Plugin、`IAMSys.IsAllowed` |
| 新存储后端 | `ObjectLayer`、`StorageAPI`；但生产启动和大量类型断言需同步修改 |
| 新远程层 | `WarmBackend`、`TierConfigMgr` |
| 新事件目标 | `internal/config/notify`、Event Target |
| 新 Lambda 目标 | Lambda Target 配置和执行器 |
| 新后台任务 | 全局状态、`initAllSubsystems`、`server-main.go` 后台启动、指标与配置 |
| 新元数据字段 | Metadata 结构、序列化版本、`*_gen.go`、兼容迁移和测试 |

## 7.3 新增功能时通常需要修改的模块

一个新 S3 功能通常涉及：

1. `cmd/api-router.go`：注册路由。
2. `cmd/*-handlers.go`：参数、签名、权限和业务处理。
3. `cmd/object-api-interface.go`：若需新存储原语。
4. `cmd/erasure-*.go`：实际持久化、仲裁和修复。
5. `internal/bucket/*`：可独立领域规则。
6. `internal/config/*`：新增配置子系统。
7. `cmd/api-errors.go`：S3 错误映射。
8. `cmd/globals.go`、`server-main.go`：后台生命周期。
9. `*_test.go` 和集成脚本。
10. `rebrand-guard`、CREDITS、生成文件。

---

# 八、风险与限制

## 8.1 高影响风险

### 1. 单盘或零校验配置没有数据冗余

**已确认。** 启动时如果 `StandardSCParity == 0` 且不是单盘 XL 模式，会明确警告“可能导致数据丢失”。

存储类配置允许最小 parity 为 0。Quick Start 也只挂载一个 `/data`，适合演示，不适合作为生产 HA 配置。

**建议：** 生产部署使用独立磁盘、非零校验和独立备份；纠删码不能替代备份。

### 2. 复制和生命周期是最终一致机制

**已确认。** 复制失败进入 MRF，重试受限后由 Scanner 补偿；生命周期队列满时记录 missed task，也依赖扫描补偿。

因此不能据此宣称：

- 零 RPO；
- 强同步跨站点复制；
- 精确时刻删除；
- 目标站点故障时永不积压。

**建议：** 监控复制延迟、MRF 深度、失败计数、ILM missed task 和 Scanner 周期。

### 3. 混合版本升级存在明确边界

**已确认。** 多池删除代码注释指出，某些旧版本节点与新版本节点混跑时，无法相互排除删除、复制和写入，相关 Pool 不应混跑版本。

README 也要求把每次发布当作下游升级，保留回滚路径。

**建议：** 升级前阅读版本说明，避免在一致性敏感 Pool 中随意混跑；回滚前确认磁盘格式和元数据兼容性。

### 4. 默认凭据和 HTTP 配置可能暴露服务

**已确认。** 未配置有效 root 凭据时会回退到默认凭据，但只打印警告；Quick Start 默认使用 HTTP。

**建议：** 强制使用唯一长凭据、TLS、网络访问控制，并限制 Console/Admin 暴露面。

## 8.2 架构与维护风险

### 5. `cmd` 单包和全局状态复杂

**已确认。** `cmd` 包含大量服务，`globalIAMSys`、`globalObjectAPI`、`globalReplicationPool` 等全局状态广泛存在；测试需要 `resetTestGlobals`。

这有利于共享上下文和保持上游结构，但会增加：

- 初始化顺序耦合；
- 并发正确性验证难度；
- 单元测试隔离成本；
- 新功能理解成本。

### 6. 生产后端与纠删码实现强耦合

`ObjectLayer` 有接口，但 `newObjectLayer` 固定返回 `erasureServerPools`，部分功能还直接做 `*erasureServerPools` 类型断言。

**影响：** 新增非纠删码生产后端不是仅实现一个接口即可。

### 7. 历史格式和兼容依赖长期存在

**已确认。** 代码保留：

- V1/V2/V3 格式迁移；
- CRCMOD 遗留分布；
- `.minio.sys`；
- 历史模块路径；
- 大量 `MINIO_*` 名称；
- 上游测试和兼容代码。

这降低迁移成本，但也增加分支数量和回归面。

### 8. 依赖协调成本高

Console、mcli、silo-pkg 和 Server 必须协调发布。[release-dependency-guard](file:///H:/go/git/silo/buildscripts/release-dependency-guard/main.go) 已对此设门禁，但组件升级仍需跨仓库配合。

## 8.3 已知待改进项

源码中有明确 FIXME/TODO，例如：

- Site Replication 添加站点时，未检查 peer 上的全局 IAM 策略和 LDAP 服务账号冲突，见 [site-replication.go](file:///H:/go/git/silo/cmd/site-replication.go)。
- GCS 远程层暂不支持远端 Version ID，相关 `Put` 是 no-op，见 [warm-backend-gcs.go](file:///H:/go/git/silo/cmd/warm-backend-gcs.go)。
- 流式签名尾标头可能需要重写和排序，见 [streaming-signature-v4.go](file:///H:/go/git/silo/cmd/streaming-signature-v4.go)。
- 节点二进制校验采用每节点 goroutine，大规模节点下可能占用节点间带宽，见 [notification.go](file:///H:/go/git/silo/cmd/notification.go)。
- `GetObject` 测试适配层仍待移除，见 [object-api-interface.go](file:///H:/go/git/silo/cmd/object-api-interface.go)。

这些是代码承认的技术债，但不等于对应功能整体不可用。

## 8.4 运维配置风险

- [silo.service](file:///H:/go/git/silo/silo.service) 设置：
  - `OOMScoreAdjust=-1000`
  - `MemoryAccounting=no`
  - `TimeoutSec=infinity`
  - `TasksMax=infinity`
  
  这会降低进程被 OOM Kill 的概率，但主机内存压力下可能把风险转移给其他服务。

- Distroless `/data` 为 0777，是明确的 rootless 兼容折中。
- 大量 CI Action 使用版本 tag，而不是全部固定 commit；关键发布安装步骤已有固定，但供应链风险未完全消除。
- 外部 AuthZ/AuthN Plugin 会成为请求路径依赖，需要独立评估超时、可用性和 fail-closed 行为。

## 8.5 需要进一步验证的事项

以下是本报告无法仅凭静态源码确认的：

- 实际生产容量、吞吐、P99 延迟和恢复时间；
- 特定磁盘、文件系统和 Kubernetes CSI 的表现；
- 真实 LDAP/OIDC/KMS/etcd 部署的故障行为；
- 跨地域复制延迟和数据丢失窗口；
- 大规模 Scanner、MRF 和版本堆积下的资源占用；
- 当前 HEAD 与已发布 `20261112` 制品之间的全部差异；
- 伴生 Console、mcli、silo-pkg 仓库的当前实现状态。

---

# 九、推荐源码阅读顺序

## 第一阶段：建立整体模型

1. [README.md](file:///H:/go/git/silo/README.md)
2. [README_ZH.md](file:///H:/go/git/silo/README_ZH.md)
3. [AGENTS.md](file:///H:/go/git/silo/AGENTS.md)
4. [go.mod](file:///H:/go/git/silo/go.mod)
5. [Makefile](file:///H:/go/git/silo/Makefile)
6. [main.go](file:///H:/go/git/silo/main.go)
7. [cmd/main.go](file:///H:/go/git/silo/cmd/main.go)

目标：理解产品边界、兼容策略、构建方式和 CLI 入口。

## 第二阶段：理解启动与请求入口

8. [cmd/server-main.go](file:///H:/go/git/silo/cmd/server-main.go)
9. [cmd/globals.go](file:///H:/go/git/silo/cmd/globals.go)
10. [cmd/routers.go](file:///H:/go/git/silo/cmd/routers.go)
11. [cmd/api-router.go](file:///H:/go/git/silo/cmd/api-router.go)

目标：掌握初始化顺序、全局子系统、中间件和路由结构。

## 第三阶段：理解认证授权

12. [cmd/auth-handler.go](file:///H:/go/git/silo/cmd/auth-handler.go)
13. [cmd/signature-v4-utils.go](file:///H:/go/git/silo/cmd/signature-v4-utils.go)
14. [cmd/iam.go](file:///H:/go/git/silo/cmd/iam.go)
15. [cmd/iam-object-store.go](file:///H:/go/git/silo/cmd/iam-object-store.go)
16. [cmd/bucket-policy.go](file:///H:/go/git/silo/cmd/bucket-policy.go)

目标：区分 Authentication 和 Authorization，理解 STS、服务账号和外部身份。

## 第四阶段：理解对象层与元数据

17. [cmd/object-api-interface.go](file:///H:/go/git/silo/cmd/object-api-interface.go)
18. [cmd/erasure-server-pool.go](file:///H:/go/git/silo/cmd/erasure-server-pool.go)
19. [cmd/erasure-sets.go](file:///H:/go/git/silo/cmd/erasure-sets.go)
20. [cmd/erasure.go](file:///H:/go/git/silo/cmd/erasure.go)
21. [cmd/erasure-metadata.go](file:///H:/go/git/silo/cmd/erasure-metadata.go)
22. [cmd/bucket-metadata.go](file:///H:/go/git/silo/cmd/bucket-metadata.go)
23. [cmd/bucket-metadata-sys.go](file:///H:/go/git/silo/cmd/bucket-metadata-sys.go)

目标：掌握 Pool/Set/Object、`xl.meta`、桶元数据和 quorum。

## 第五阶段：理解核心数据流

24. [cmd/object-handlers.go](file:///H:/go/git/silo/cmd/object-handlers.go)
25. [cmd/erasure-object.go](file:///H:/go/git/silo/cmd/erasure-object.go)
26. [cmd/erasure-healing.go](file:///H:/go/git/silo/cmd/erasure-healing.go)
27. [cmd/data-scanner.go](file:///H:/go/git/silo/cmd/data-scanner.go)
28. [cmd/storage-rest-server.go](file:///H:/go/git/silo/cmd/storage-rest-server.go)
29. [internal/grid/grid.go](file:///H:/go/git/silo/internal/grid/grid.go)
30. [internal/dsync/locker.go](file:///H:/go/git/silo/internal/dsync/locker.go)

目标：完整理解 PUT/GET、纠删码、修复、远程盘和分布式锁。

## 第六阶段：理解后台业务

31. [cmd/bucket-replication.go](file:///H:/go/git/silo/cmd/bucket-replication.go)
32. [cmd/bucket-lifecycle.go](file:///H:/go/git/silo/cmd/bucket-lifecycle.go)
33. [cmd/tier.go](file:///H:/go/git/silo/cmd/tier.go)
34. [cmd/batch-handlers.go](file:///H:/go/git/silo/cmd/batch-handlers.go)
35. [cmd/site-replication.go](file:///H:/go/git/silo/cmd/site-replication.go)

目标：理解最终一致、任务持久化、远程层和控制面复制。

## 第七阶段：理解交付与运维

36. [.github/workflows/go.yml](file:///H:/go/git/silo/.github/workflows/go.yml)
37. [.github/workflows/release.yml](file:///H:/go/git/silo/.github/workflows/release.yml)
38. [.github/goreleaser.yml](file:///H:/go/git/silo/.github/goreleaser.yml)
39. [Dockerfile.goreleaser](file:///H:/go/git/silo/Dockerfile.goreleaser)
40. [helm/silo/values.yaml](file:///H:/go/git/silo/helm/silo/values.yaml)
41. [helm/silo/templates/statefulset.yaml](file:///H:/go/git/silo/helm/silo/templates/statefulset.yaml)
42. [CONTRIBUTING.md](file:///H:/go/git/silo/CONTRIBUTING.md)

---

# 十、总体结论

SILO 的本质是一个**保留 MinIO 协议和磁盘格式的独立维护型分布式对象存储服务器**。

它的架构可以概括为：

- **入口简单**：一个二进制、一个 CLI、一个 HTTP 服务。
- **控制面集中**：IAM、桶元数据、配置、Admin API 和后台调度都在同一进程。
- **数据面扎实**：对象切分、纠删码、Bitrot、元数据 quorum 和 Healing 形成完整闭环。
- **扩展能力强**：复制、远程层、通知、Lambda、S3 Select、批处理等均为真实实现。
- **交付工程成熟**：构建、测试、签名、SBOM、Attestation、软件包、镜像和 Helm 已形成协调体系。
- **主要复杂度来自一致性**：多 Pool、多版本、Object Lock、复制、修复和混合版本升级，而不是普通 CRUD。

理解这个项目最有效的主线是：

> 从 `serverMain` 进入，沿 `ObjectLayer → erasureServerPools → erasureSets → erasureObjects → StorageAPI` 理解数据如何落盘；再反向阅读 Scanner、Replication、ILM 和 Batch，理解系统如何在请求路径之外维持一致性、耐久性和运维能力。
