# Home Computing Center · 家庭计算中心

**开发机提供算力，服务器承接访问，用户端负责交互。** 三者按业务分工。用户在网页上检索论文时，服务器组织查询，开发机可以参与推理。用户在桌面上打语音电话时，服务器只需提供 SSH 跳转，通话由用户端和开发机共同完成。

这里汇总 RomanCohort 四个公开项目的架构设计和工程工作。图中是逻辑角色，同一角色可以分布在多台机器上。结论来自[固定版本的源码与文档](docs/work.md)，没有对在线环境做探测或部署。

```mermaid
flowchart LR
    subgraph U["用户端"]
        Web["浏览器"]
        Desk["语音桌面端"]
        Audience["B 站用户与邮件收件人"]
    end
    subgraph S["服务器"]
        Search["OpenSearch"]
        Jump["SSH 跳板"]
        Bot["B 站机器人"]
        Feed["每日论文数据"]
        Host["网页会话宿主"]
    end
    subgraph D["开发机"]
        Model["llama.cpp"]
        Call["通话 worker 与语音模型"]
        Batch["视频生成与审片"]
    end
    Web <-->|检索| Search
    Search <-->|隧道| Model
    Search <-->|按需| Ext["学术数据源与云端模型"]
    Desk <-->|SSH| Jump <-->|会话流| Call
    Audience <-->|经 B 站| Bot
    Feed --> Bot
    Feed -->|论文批次| Batch
    Batch -->|经邮件投递| Audience
    Web <-->|会话输入与增量输出| Host
```

## 从用户遇到的问题开始

| 用户场景 | 服务器做什么 | 开发机离线时 | 先查哪里 |
| --- | --- | --- | --- |
| 网页搜论文 | 校验、缓存、并行检索、去重 | 关键词检索仍可用。自然语言检索取决于缓存和云端模型 | [检索与回退](docs/architecture.md#search) |
| 桌面语音、会议、面试 | 为远程模式提供 SSH 跳转 | 远程 worker 不可用。本地识别不能独立完成对话 | [语音时序与隐私](docs/architecture.md#voice) |
| B 站评论、私信 | 处理平台事件、记忆与回复 | 可选辅助推理可回退。回复还取决于主模型配置 | [机器人与算力](docs/architecture.md#bot) |
| 接收每日论文视频 | 提供论文批次 | 新成片需等生产端恢复。先核对旧批次投递状态 | [批处理与回执](docs/architecture.md#video) |
| 网页运行交互程序 | 托管子进程、维护会话、回收资源 | 这条路径不依赖开发机 | [会话托管](docs/architecture.md#host) |

## 维护入口

- [架构与数据流](docs/architecture.md)说明请求经过哪些进程，谁保存状态，发生故障时由哪一端处理。
- [运维手册](docs/operations.md)给出分端检查、故障定位、发布与回退步骤。
- [工作台账](docs/work.md)记录各项目已实现的能力、证据、待核实项和下一步验收条件。

本仓库只维护跨项目文档。代码和发布脚本留在各自项目。真实主机、隧道配置、凭据、用户内容及投递记录请保存在受控环境中。
