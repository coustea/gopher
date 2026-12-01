# GopherForge

### Go Hands-on Engineering Lab

**从零手写实现，用代码理解技术原理。**

GopherForge 是一个长期维护的 Go 编程实践仓库，目标是通过从零实现真实的软件组件和系统，逐步提升 Go 语言编程能力、系统设计能力、并发编程能力和工程实践能力。

这里不以阅读代码和复制教程为主要学习方式，而是通过需求分析、方案设计、独立编码、测试验证和持续优化，真正理解每一个系统的内部运行机制。

> Don't Just Use It. Build It.

---

## 1. 项目目标

本仓库围绕 Go 语言构建一套循序渐进的实践路线，覆盖以下领域：

- **Go Language**：语言特性、标准库、接口、泛型、错误处理。
- **Data Structures**：缓存、跳表、布隆过滤器、索引结构。
- **Concurrency**：Goroutine、Channel、Worker Pool、任务调度。
- **Network Programming**：TCP、HTTP、WebSocket、RPC、反向代理。
- **Storage Engine**：KV、WAL、B+Tree、LSM Tree、数据库。
- **Distributed Systems**：一致性哈希、消息队列、Raft、分布式 KV。
- **System Programming**：Shell、进程管理、容器运行时。
- **Compiler & Interpreter**：词法分析、语法分析、解释器、虚拟机、编译器。

最终希望能够做到：

1. 不依赖现成框架，独立实现常见的 Go 工程组件。
2. 熟悉 Go 标准库，能够根据需求选择合适的工具。
3. 理解 Goroutine、Channel、锁和调度的实际使用场景。
4. 掌握网络通信、数据持久化和分布式系统的基本原理。
5. 具备独立分析问题、设计架构和编写测试的能力。
6. 能够将实验项目进一步完善为具有工程价值的开源项目。

---

## 2. 学习路线

整个仓库分为七个阶段，共计 42 个项目。

| 阶段 | 学习方向 | 项目数量 |
|---|---|---:|
| Stage 01 | Go 基础与工具开发 | 6 |
| Stage 02 | 数据结构与算法实践 | 5 |
| Stage 03 | 并发编程与任务调度 | 6 |
| Stage 04 | 网络编程与服务框架 | 7 |
| Stage 05 | 存储引擎与数据库 | 6 |
| Stage 06 | 分布式系统 | 6 |
| Stage 07 | 系统编程与编译原理 | 6 |
| **Total** | **完整实践路线** | **42** |

---

# Stage 01：Go 基础与工具开发

目标：熟悉 Go 语言、标准库、文件 IO、数据解析、错误处理和项目组织。

### 01. TaskBox — 命令行任务管理器

目录：`01-task-cli`

实现一个命令行 Todo 工具。

功能：
- 添加、删除、修改任务。
- 查询任务列表。
- 任务状态管理。
- JSON 文件持久化。
- 支持命令行参数。
- 支持任务优先级和截止时间。

技术重点：
- flag、os、io、encoding/json。
- Struct、Method、Interface。
- 文件读写和错误处理。
- CLI 程序设计。

### 02. LogLens — 日志分析器

目录：`02-log-analyzer`

实现一个可以处理大型日志文件的分析工具。

功能：
- 读取并解析日志。
- 统计 INFO、WARN、ERROR 数量。
- 按时间范围过滤日志。
- 统计指定关键词出现次数。
- 支持多个日志文件。
- 导出统计结果。

技术重点：
- bufio.Scanner、Reader。
- 字符串处理。
- 流式文件读取。
- 大文件内存控制。
- 基准测试。

### 03. DedupGo — 文件去重工具

目录：`03-file-deduplicator`

实现一个文件重复检测工具。

功能：
- 扫描指定目录。
- 计算文件 Hash。
- 查找重复文件。
- 输出重复文件清单。
- 支持并发扫描。
- 支持按文件大小过滤。

技术重点：
- filepath、io、crypto。
- 文件系统操作。
- Hash 算法。
- Goroutine、Channel。
- 并发任务管理。

### 04. Confy — 配置文件解析器

目录：`04-config-parser`

自己实现一个简单的配置文件解析器。

功能：
- 支持 Key-Value。
- 支持 Section。
- 支持注释。
- 支持字符串、数字、布尔值。
- 支持配置校验。
- 支持配置文件写入。

技术重点：
- 字符串解析。
- 词法处理。
- Map 和 Struct。
- 错误定位。
- 配置管理。

### 05. JParse — JSON 解析器

目录：`05-json-parser`

从零实现一个简化版 JSON Parser。

功能：
- 解析 Object。
- 解析 Array。
- 解析 String。
- 解析 Number。
- 解析 Boolean。
- 解析 Null。
- 检测非法 JSON。

技术重点：
- Lexer。
- Recursive Descent Parser。
- 递归。
- AST / Value Tree。
- 状态机。
- 单元测试和 Fuzz Testing。

要求：核心解析逻辑不能直接依赖 encoding/json 完成。

### 06. LinkScope — HTML 链接提取器

目录：`06-html-link-extractor`

实现一个 HTML 链接提取工具。

功能：
- 读取 HTML 文件。
- 解析 a 标签。
- 提取 href。
- 提取页面标题。
- 处理相对 URL。
- 过滤重复链接。

技术重点：
- HTML Tokenization。
- 字符串解析。
- URL 处理。
- io.Reader。
- 文本解析。

---

# Stage 02：数据结构与算法实践

目标：掌握常用数据结构的内部实现，理解时间复杂度、空间复杂度和并发安全。

### 07. CacheBox — LRU 缓存

目录：`07-lru-cache`

实现一个 LRU Cache。

功能：
- Get / Set。
- 自动淘汰最近最少使用的数据。
- 支持容量限制。
- 支持删除元素。
- 支持并发安全。

技术重点：
- Map。
- 双向链表。
- O(1) 查询与更新。
- sync.Mutex。
- 数据结构组合。

### 08. TimeCache — TTL 缓存

目录：`08-ttl-cache`

实现一个支持过期时间的缓存系统。

功能：
- 设置缓存过期时间。
- 查询缓存。
- 自动清理过期数据。
- 支持单个 Key 过期。
- 支持并发访问。

技术重点：
- 时间管理。
- Heap。
- Mutex。
- 定时任务。
- 惰性删除与主动清理。

### 09. SkipGo — 跳表

目录：`09-skip-list`

实现一个 Skip List。

功能：
- Insert。
- Search。
- Delete。
- Range Query。
- 支持有序数据存储。

技术重点：
- 多层链表。
- 随机层级。
- 时间复杂度分析。
- 指针操作。
- 数据结构测试。

### 10. BloomGo — 布隆过滤器

目录：`10-bloom-filter`

实现一个 Bloom Filter。

功能：
- 添加元素。
- 判断元素是否可能存在。
- 支持容量配置。
- 支持误判率配置。
- 支持序列化。

技术重点：
- Bitset。
- Hash Function。
- 位运算。
- 空间复杂度。
- False Positive。

### 11. SeekGo — 简易搜索引擎

目录：`11-mini-search-engine`

实现一个简易的全文搜索系统。

功能：
- 文档索引。
- 文本分词。
- 倒排索引。
- 关键词搜索。
- AND / OR 查询。
- 简单相关度排序。

技术重点：
- Inverted Index。
- Map、Set。
- 文本处理。
- 排序算法。
- 搜索与索引。

---

# Stage 03：并发编程与任务调度

目标：深入理解 Go 并发模型，掌握 Goroutine 生命周期、Channel 通信、同步原语、任务调度和资源控制。

### 12. PoolForge — Worker Pool

目录：`12-worker-pool`

实现一个工程级 Worker Pool。

功能：
- 固定数量 Worker。
- 任务提交。
- 有界任务队列。
- 任务结果返回。
- Context 取消。
- 任务超时。
- Panic 恢复。
- 优雅关闭。
- Worker 健康状态。

技术重点：
- Goroutine。
- Channel。
- Select。
- Context。
- WaitGroup。
- Mutex。
- Atomic。
- 并发安全。

### 13. PulseBus — 事件总线

目录：`13-event-bus`

实现一个简单的 Event Bus。

功能：
- 事件发布。
- 事件订阅。
- 多个订阅者。
- 按 Topic 分发。
- 取消订阅。
- 并发发布。
- 同步与异步消费。

技术重点：
- Pub/Sub。
- Channel。
- Interface。
- 并发安全。
- 事件分发。

### 14. FlowPipe — 并发流水线

目录：`14-fan-in-fan-out`

实现一个并发 Pipeline。

功能：
- 多个生产者。
- 多个消费者。
- Fan-in。
- Fan-out。
- 多阶段任务处理。
- 错误传递。
- 背压控制。
- Context 取消。

技术重点：
- Pipeline。
- Channel。
- Select。
- Goroutine 编排。
- 并发任务组合。

### 15. RateGuard — 限流器

目录：`15-rate-limiter`

实现一个并发安全的限流组件。

功能：
- Token Bucket。
- Fixed Window。
- Sliding Window。
- Leaky Bucket。
- 并发请求限制。
- 动态调整限流参数。

技术重点：
- 时间窗口。
- Token Bucket。
- Atomic。
- Mutex。
- 并发控制。

### 16. DelayQ — 延迟任务队列

目录：`16-delayed-task-queue`

实现一个支持延迟执行的任务队列。

功能：
- 添加延迟任务。
- 按执行时间排序。
- 到期任务自动执行。
- 任务取消。
- 失败重试。
- 最大重试次数。
- 任务超时。

技术重点：
- Priority Queue。
- Heap。
- Timer。
- Goroutine。
- Context。

### 17. SpiderGo — 并发爬虫

目录：`17-concurrent-crawler`

实现一个支持并发抓取的网站爬虫。

功能：
- URL 抓取。
- 页面链接提取。
- URL 去重。
- 最大抓取深度。
- 并发抓取。
- 请求频率控制。
- 超时和失败重试。

技术重点：
- net/http。
- Worker Pool。
- URL Parsing。
- 并发任务调度。
- 去重与缓存。

---

# Stage 04：网络编程与服务框架

目标：掌握 TCP、HTTP、WebSocket 和 RPC 的工作机制，具备从底层实现网络服务的能力。

### 18. EchoNet — TCP Echo Server

目录：`18-tcp-echo-server`

从零实现一个 TCP Echo Server。

功能：
- TCP 监听。
- 接收客户端连接。
- 双向数据通信。
- 多客户端支持。
- 连接超时。
- 优雅关闭。

技术重点：
- net.Listener。
- net.Conn。
- TCP。
- 网络 IO。
- 连接生命周期。

### 19. ChatNet — TCP 聊天服务器

目录：`19-tcp-chat-server`

实现一个多客户端聊天服务器。

功能：
- 多客户端连接。
- 用户加入和离开。
- 消息广播。
- 私聊。
- 房间管理。
- 心跳检测。
- 断线清理。

技术重点：
- TCP 长连接。
- 消息协议。
- Channel。
- 并发连接管理。
- 广播机制。

### 20. TinyHTTP — 简易 HTTP Server

目录：`20-mini-http-server`

自己实现一个简化版 HTTP Server。

功能：
- TCP 监听。
- HTTP 请求解析。
- HTTP 响应构建。
- 路由分发。
- Middleware。
- Query 参数。
- 请求超时。

技术重点：
- HTTP/1.1。
- TCP。
- 请求与响应协议。
- 路由设计。
- 中间件机制。

要求：核心 HTTP 请求处理流程自行实现，不直接使用 net/http.Server 代替。

### 21. GoProxy — 反向代理服务器

目录：`21-reverse-proxy`

实现一个简易 Reverse Proxy。

功能：
- 接收客户端请求。
- 转发到后端服务。
- 请求头处理。
- 响应转发。
- 多后端支持。
- 超时控制。
- 错误处理。

技术重点：
- HTTP。
- Reverse Proxy。
- Transport。
- 连接复用。
- 请求转发。

### 22. SocketChat — WebSocket 聊天系统

目录：`22-websocket-chat`

实现一个 WebSocket 聊天服务。

功能：
- WebSocket 握手。
- 长连接。
- 多用户通信。
- 房间管理。
- 消息广播。
- Ping / Pong。
- 断线重连。

技术重点：
- HTTP Upgrade。
- WebSocket Frame。
- TCP。
- 心跳机制。
- 长连接管理。

### 23. GoRPC — RPC 框架

目录：`23-rpc-framework`

自己实现一个简易 RPC Framework。

功能：
- 服务注册。
- 方法注册。
- RPC 请求发送。
- RPC 响应返回。
- 参数序列化。
- 请求 ID。
- 超时控制。
- 并发调用。
- 错误处理。

技术重点：
- TCP。
- JSON / Gob。
- 编解码。
- 反射。
- 请求路由。
- RPC 调用流程。

### 24. BalanceGo — 负载均衡器

目录：`24-load-balancer`

实现一个简易负载均衡系统。

功能：
- 多后端管理。
- Round Robin。
- Weighted Round Robin。
- Least Connections。
- 健康检查。
- 故障节点剔除。
- 故障恢复。

技术重点：
- 负载均衡算法。
- 并发安全。
- 健康检查。
- HTTP 转发。
- 服务可用性。

---

# Stage 05：存储引擎与数据库

目标：理解数据持久化、索引结构、日志恢复和数据库内部实现。

### 25. TinyKV — 持久化 KV 存储

目录：`25-persistent-kv`

实现一个简单的 Key-Value 数据库。

功能：
- Put。
- Get。
- Delete。
- 数据持久化。
- 重启恢复。
- 数据索引。

技术重点：
- 文件 IO。
- Map。
- 序列化。
- 数据持久化。
- 存储接口。

### 26. WalStore — Write Ahead Log

目录：`26-wal-storage`

实现一个 WAL 日志存储组件。

功能：
- 日志追加。
- 日志读取。
- 日志重放。
- 崩溃恢复。
- 日志截断。
- Checkpoint。

技术重点：
- Write Ahead Log。
- Append Only。
- 文件同步。
- 崩溃恢复。
- 数据一致性。

### 27. BTreeGo — B+Tree

目录：`27-bplus-tree`

从零实现 B+Tree。

功能：
- 插入。
- 查询。
- 删除。
- 范围查询。
- 节点分裂。
- 节点合并。

技术重点：
- 树结构。
- 索引。
- 磁盘页设计。
- 节点分裂与合并。
- 时间复杂度。

### 28. LogTree — LSM Tree

目录：`28-lsm-tree`

实现一个简化版 LSM Tree 存储引擎。

功能：
- MemTable。
- WAL。
- SSTable。
- 数据查询。
- 数据合并。
- Compaction。
- Bloom Filter。

技术重点：
- LSM Tree。
- Sorted String Table。
- 磁盘存储。
- 数据合并。
- 写放大与读放大。

### 29. RedisLite — 简易 Redis

目录：`29-mini-redis`

实现一个兼容部分 Redis 协议的内存数据库。

功能：
- RESP 协议解析。
- TCP 服务端。
- SET / GET / DEL。
- List。
- Hash。
- 数据过期。
- 并发客户端。
- RDB 或 AOF 持久化。

技术重点：
- TCP。
- RESP。
- 数据结构。
- 内存管理。
- 并发安全。
- 持久化。

### 30. MiniSQL — 简易 SQL 数据库

目录：`30-mini-sql-engine`

实现一个简化版关系型数据库。

功能：
- SQL 解析。
- CREATE TABLE。
- INSERT。
- SELECT。
- UPDATE。
- DELETE。
- 简单索引。
- 基本事务。

技术重点：
- Lexer。
- Parser。
- AST。
- SQL Execution。
- B+Tree。
- 数据页。
- 事务基础。

---

# Stage 06：分布式系统

目标：理解分布式系统中的通信、一致性、故障恢复和任务协调。

### 31. HashRing — 一致性哈希

目录：`31-consistent-hash`

实现 Consistent Hash。

功能：
- 节点加入。
- 节点删除。
- 数据节点映射。
- 虚拟节点。
- 负载分布统计。

技术重点：
- Hash Ring。
- Virtual Nodes。
- 数据分片。
- 负载分布。

### 32. RegistryGo — 服务注册与发现

目录：`32-service-registry`

实现一个简单的服务注册中心。

功能：
- 服务注册。
- 服务注销。
- 心跳检测。
- 服务过期。
- 服务发现。
- 节点健康状态。
- Watch 机制。

技术重点：
- 服务注册发现。
- TTL。
- 心跳。
- 并发安全。
- 故障检测。

### 33. QueueForge — 消息队列

目录：`33-message-queue`

实现一个简易消息队列。

功能：
- Producer。
- Consumer。
- Topic。
- Queue。
- 消息持久化。
- ACK。
- 消费重试。
- 消费偏移量。
- 消费者组。

技术重点：
- 消息传递。
- TCP。
- 消息持久化。
- 消费确认。
- 消息投递语义。

### 34. JobMesh — 分布式任务调度器

目录：`34-distributed-job-scheduler`

实现一个分布式任务调度系统。

功能：
- 任务注册。
- 定时任务。
- 多 Worker 执行。
- 任务分配。
- 失败重试。
- Worker 心跳。
- 任务状态管理。
- 任务超时。
- 幂等执行。

技术重点：
- 任务调度。
- 分布式协调。
- Worker 管理。
- 任务状态机。
- 故障恢复。

### 35. RaftLab — Raft 共识算法

目录：`35-raft-consensus`

实现 Raft Consensus Algorithm。

功能：
- Leader Election。
- Log Replication。
- Heartbeat。
- Term 管理。
- 日志一致性。
- 节点故障处理。
- Leader 切换。
- Snapshot。

技术重点：
- Raft。
- 状态机复制。
- 一致性协议。
- 网络通信。
- 持久化。
- 故障恢复。

### 36. ClusterKV — 分布式 KV

目录：`36-distributed-kv`

基于 Raft 实现一个分布式 KV 系统。

功能：
- 多节点部署。
- KV 读写。
- Leader 选举。
- 日志复制。
- 节点故障恢复。
- 数据快照。
- 节点扩展。

技术重点：
- Raft。
- RPC。
- 分布式存储。
- 数据一致性。
- 集群管理。

---

# Stage 07：系统编程与编译原理

目标：拓展 Go 的应用领域，理解操作系统、进程管理、语言解释执行和编译器的基本工作机制。

### 37. ShellGo — 简易 Shell

目录：`37-mini-shell`

自己实现一个简化版 Shell。

功能：
- 命令输入。
- 命令解析。
- 内置命令。
- 外部程序执行。
- 管道。
- 输入输出重定向。
- 环境变量。

技术重点：
- Lexer。
- Parser。
- os/exec。
- Process。
- Pipe。
- 标准输入输出。

### 38. ProcGuard — 进程管理器

目录：`38-process-supervisor`

实现一个进程守护工具。

功能：
- 启动进程。
- 停止进程。
- 重启进程。
- 自动拉起异常退出的进程。
- 进程状态管理。
- 日志收集。
- 优雅退出。

技术重点：
- os/exec。
- Process。
- Signal。
- 进程生命周期。
- 资源管理。

### 39. TinyContainer — 简易容器运行时

目录：`39-mini-container-runtime`

实现一个简化版 Linux Container Runtime。

功能：
- 创建隔离进程。
- Namespace。
- Cgroups。
- Rootfs。
- 进程资源限制。
- 容器启动和停止。

技术重点：
- Linux Namespace。
- Cgroups。
- 系统调用。
- 进程隔离。
- 文件系统。

注意：此项目主要面向 Linux，需要在虚拟机或隔离测试环境中实现和验证，不要直接在日常主机上运行未经验证的特权操作。

### 40. GoLangToy — 解释器

目录：`40-interpreter`

实现一门简单的编程语言解释器。

功能：
- 变量定义。
- 数学表达式。
- 布尔表达式。
- 条件判断。
- 循环。
- 函数调用。
- 作用域管理。

技术重点：
- Lexer。
- Parser。
- AST。
- Environment。
- Tree-Walk Interpreter。

### 41. GoVM — 字节码虚拟机

目录：`41-bytecode-vm`

实现一个简单的 Bytecode Virtual Machine。

功能：
- 字节码定义。
- 指令解析。
- 操作数栈。
- 指令执行。
- 变量存储。
- 函数调用。
- 控制流。

技术重点：
- Bytecode。
- Stack VM。
- Instruction Set。
- 虚拟机执行循环。
- 内存管理。

### 42. GoCompiler — 简易编译器

目录：`42-mini-compiler`

实现一个简化版编译器。

功能：
- 源代码解析。
- 语法树生成。
- 语义检查。
- 类型检查。
- 中间表示。
- 代码生成。

技术重点：
- Lexer。
- Parser。
- AST。
- Type Checking。
- Intermediate Representation。
- Code Generation。

---

## 3. 项目进度

通过 GitHub Issues、提交记录和下方清单跟踪每个项目的进度。

### Stage 01

- [ ] 01 TaskBox
- [ ] 02 LogLens
- [ ] 03 DedupGo
- [ ] 04 Confy
- [ ] 05 JParse
- [ ] 06 LinkScope

### Stage 02

- [ ] 07 CacheBox
- [ ] 08 TimeCache
- [ ] 09 SkipGo
- [ ] 10 BloomGo
- [ ] 11 SeekGo

### Stage 03

- [ ] 12 PoolForge
- [ ] 13 PulseBus
- [ ] 14 FlowPipe
- [ ] 15 RateGuard
- [ ] 16 DelayQ
- [ ] 17 SpiderGo

### Stage 04

- [ ] 18 EchoNet
- [ ] 19 ChatNet
- [ ] 20 TinyHTTP
- [ ] 21 GoProxy
- [ ] 22 SocketChat
- [ ] 23 GoRPC
- [ ] 24 BalanceGo

### Stage 05

- [ ] 25 TinyKV
- [ ] 26 WalStore
- [ ] 27 BTreeGo
- [ ] 28 LogTree
- [ ] 29 RedisLite
- [ ] 30 MiniSQL

### Stage 06

- [ ] 31 HashRing
- [ ] 32 RegistryGo
- [ ] 33 QueueForge
- [ ] 34 JobMesh
- [ ] 35 RaftLab
- [ ] 36 ClusterKV

### Stage 07

- [ ] 37 ShellGo
- [ ] 38 ProcGuard
- [ ] 39 TinyContainer
- [ ] 40 GoLangToy
- [ ] 41 GoVM
- [ ] 42 GoCompiler

---

## 4. 项目实现规范

所有项目遵循以下基本原则。

### 4.1 独立实现

- 从空目录开始。
- 先理解需求，再设计实现方案。
- 不直接复制其他项目的完整代码。
- 优先使用 Go 标准库。
- 第三方库必须有明确的使用理由。
- 不为了使用设计模式而使用设计模式。
- 不进行没有必要的抽象和封装。

### 4.2 代码质量

- 遵循 Go Code Review Comments。
- 保持函数职责清晰。
- 合理使用 Interface。
- 正确处理 Error。
- 避免 Goroutine 泄漏。
- 避免数据竞争。
- 合理管理 Context 生命周期。
- 关注资源释放和程序退出。

### 4.3 测试要求

每个项目至少包含：

- 正常流程测试。
- 边界条件测试。
- 异常情况测试。
- 并发安全测试（适用时）。
- Benchmark（有性能意义时）。

常用命令：

```bash
# 运行测试
go test ./...

# 检查数据竞争
go test -race ./...

# 代码静态检查
go vet ./...

# 查看测试覆盖率
go test -cover ./...

# 性能测试
go test -bench=. -benchmem ./...

# 查看 CPU 和内存性能
go test -bench=. -cpuprofile=cpu.out -memprofile=mem.out
```

### 4.4 项目完成标准

每个项目分为三个完成等级：

**Level 1：Basic Implementation**

- 完成核心功能。
- 能够独立运行。
- 具有基本测试。
- 理解核心数据结构和执行流程。

**Level 2：Engineering Implementation**

- 处理边界情况。
- 完善错误处理。
- 支持并发和资源管理（适用时）。
- 完成必要的性能测试。
- 编写使用文档。

**Level 3：Advanced Optimization**

- 性能优化。
- 压力测试。
- 故障恢复。
- 架构优化。
- 与成熟实现进行对比。

达到 Level 2 才视为正式完成该项目。Level 3 作为持续改进目标。

---

## 5. 推荐仓库目录结构

```text
gopher-forge/
├── README.md
├── LICENSE
├── go.mod
├── docs/
│   ├── roadmap.md
│   └── notes/
│
└── projects/
    ├── 01-task-cli/
    │   ├── README.md
    │   ├── cmd/
    │   │   └── main.go
    │   ├── internal/
    │   └── testdata/
    │
    ├── 02-log-analyzer/
    │   ├── README.md
    │   ├── cmd/
    │   ├── internal/
    │   └── testdata/
    │
    ├── 03-file-deduplicator/
    │
    └── ...
```

说明：

- 每个项目独立存放。
- 每个项目有自己的 README。
- cmd 存放程序入口。
- internal 存放项目内部实现。
- testdata 存放测试数据。
- 根据实际需要组织代码，不强制每个项目使用相同目录结构。
- 初期采用单一 Go Module，避免不必要的模块管理复杂度。

---

## 6. 每个项目的开发流程

每次开始一个新项目，都按照下面的步骤进行。

1. **Requirement Analysis**

   阅读项目需求，明确功能范围和约束。

2. **Technical Research**

   了解相关技术原理、Go 标准库和必要的数据结构。

3. **Architecture Design**

   自己设计数据结构、函数接口、模块划分和执行流程。

4. **Implementation**

   从零开始实现核心功能。

5. **Testing**

   编写单元测试、集成测试和必要的并发测试。

6. **Benchmark**

   根据项目特点进行性能测试。

7. **Code Review**

   对照成熟实现，检查自己的设计和代码。

8. **Documentation**

   更新项目 README，记录设计决策、遇到的问题和解决方案。

---

## 7. 学习参考资源

以下资源用于理解原理、获取测试思路和对照实现，不作为直接复制代码的来源。

| 资源 | 地址 | 用途 |
|---|---|---|
| Learn Go with Tests | https://github.com/quii/learn-go-with-tests | Go 语言和 TDD |
| Gophercises | https://github.com/gophercises | Go 实战练习 |
| Go Challenges | https://github.com/viquitorreis/go-challenges | Go 进阶挑战 |
| Build Your Own X | https://github.com/codecrafters-io/build-your-own-x | 从零实现技术 |
| Go 官方文档 | https://go.dev/doc/ | 语言和标准库 |
| Go 官方博客 | https://go.dev/blog/ | Go 设计和工程实践 |
| Go Wiki | https://go.dev/wiki/ | Go 社区实践 |

---

## 8. 最终目标

完成这 42 个项目后，希望形成一套真正由自己实现的 Go 工程作品集。

它不仅是一份学习记录，也是一份可以持续迭代的技术资产。

最终希望具备以下能力：

- 能够独立编写结构清晰的 Go 程序。
- 能够实现工程级并发组件。
- 能够独立开发 TCP、HTTP 和 RPC 服务。
- 理解缓存、索引和数据库存储引擎。
- 理解消息队列和分布式系统的基本机制。
- 理解 Linux 进程、容器和系统编程。
- 能够实现简单的解释器和编译器。
- 能够通过测试、Benchmark 和性能分析持续优化代码。

**不追求快速完成项目数量，而是追求每个项目都真正理解、独立实现和持续改进。**

---

## 9. Progress

| Metric | Target |
|---|---:|
| Total Projects | 42 |
| Completed Projects | 0 |
| Completion Rate | 0% |
| Learning Stages | 7 |
| Main Language | Go |

**Repository:** `gopher-forge`

**Tagline:** Build Everything From Scratch.
