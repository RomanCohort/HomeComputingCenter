# 工作台账与源码索引

[首页](../README.md) · [架构](architecture.md) · [运维手册](operations.md)

下表按用户能完成的任务整理工程工作。**已有实现**依据固定提交，**离线核对**使用模拟输入，**待办**需要现场信息或另行实施。公开项目没有提供完整的主机清单、当前运行版本和实测负载，因此不合并推断物理拓扑，也不把历史数据当作在线指标。

## 已有实现

<a id="search"></a>
### OpenSearch · 将网页检索与开发机负载解耦

| 工程问题 | 已有实现 | 证据 |
| --- | --- | --- |
| 用户需要跨库检索，也需要知道哪些来源失败 | FastAPI 提供来源列表、关键词检索、自然语言检索和导出，逐源返回状态 | [接口](https://github.com/RomanCohort/paper-search-tool/blob/1ad8c4b2feca1e197fc5e54219ffaf030260f37f/opensearch/app.py) · [部署说明](https://github.com/RomanCohort/paper-search-tool/blob/1ad8c4b2feca1e197fc5e54219ffaf030260f37f/README.md) |
| 同一问题反复消耗模型时间 | 先查缓存，再按客户端检查配额。生成查询词后并行检索、去重、选文 | [ask()](https://github.com/RomanCohort/paper-search-tool/blob/1ad8c4b2feca1e197fc5e54219ffaf030260f37f/opensearch/ask.py#L382) |
| 开发机训练或出图时模型可能超时 | 通过隧道调用开发机上的 llama.cpp，主调用异常后尝试备用端点 | [模型部署](https://github.com/RomanCohort/paper-search-tool/blob/1ad8c4b2feca1e197fc5e54219ffaf030260f37f/opensearch/llm.py#L15-L18) · [路由实现](https://github.com/RomanCohort/paper-search-tool/blob/1ad8c4b2feca1e197fc5e54219ffaf030260f37f/opensearch/llm.py#L70) |

<a id="voice"></a>
### LiveQwen · 将设备交互和模型计算分开

| 工程问题 | 已有实现 | 证据 |
| --- | --- | --- |
| 远程通话需要访问模型，又要限制入口 | 用户端回环监听、来源和会话凭据校验、SSH 启动单会话 worker | [启动器](https://github.com/RomanCohort/LiveQwen/blob/c961d45e1d7d6e8628e098bb4ed72986f9999904/launcher.py) · [worker](https://github.com/RomanCohort/LiveQwen/blob/c961d45e1d7d6e8628e098bb4ed72986f9999904/app/__main__.py) |
| 识别、生成、合成与播放速度不同 | 分段流式合成，按顺序确认播放，打断时取消旧轮次 | [额度](https://github.com/RomanCohort/LiveQwen/blob/c961d45e1d7d6e8628e098bb4ed72986f9999904/app/session.py#L30-L48) · [播放确认](https://github.com/RomanCohort/LiveQwen/blob/c961d45e1d7d6e8628e098bb4ed72986f9999904/app/session.py#L128) · [通话测试](https://github.com/RomanCohort/LiveQwen/blob/c961d45e1d7d6e8628e098bb4ed72986f9999904/tests/test_call.py) |
| 多种模式传输和留存规则不同 | 区分普通通话的识别回退、会议的音频授权、面试报告和客服记录 | [模式说明](https://github.com/RomanCohort/LiveQwen/blob/c961d45e1d7d6e8628e098bb4ed72986f9999904/README.md) · [流式测试](https://github.com/RomanCohort/LiveQwen/blob/c961d45e1d7d6e8628e098bb4ed72986f9999904/tests/test_stream.py) |
| 共享模型与 worker 更新节奏不同 | 分项检查服务状态，校验远端源文件上次同步版本 | [服务检查](https://github.com/RomanCohort/LiveQwen/blob/c961d45e1d7d6e8628e098bb4ed72986f9999904/app/engines.py#L188-L200) · [同步脚本](https://github.com/RomanCohort/LiveQwen/blob/c961d45e1d7d6e8628e098bb4ed72986f9999904/tools/sync_worker.py) |

<a id="bli"></a>
### BliQwen · 分离平台互动、批量生产和邮件投递

| 工程问题 | 已有实现 | 证据 |
| --- | --- | --- |
| 论文动态与视频使用同一类输入 | 机器人读取每日论文，生产端独立选择批次、渲染与审片 | [业务架构](https://github.com/RomanCohort/BliQwen/blob/5531d5b53895b17d5fc94261a1603ab3f5371b57/docs/ARCHITECTURE.md) · [动态](https://github.com/RomanCohort/BliQwen/blob/5531d5b53895b17d5fc94261a1603ab3f5371b57/bilibili-bot/dynamic.py) · [生成](https://github.com/RomanCohort/BliQwen/blob/5531d5b53895b17d5fc94261a1603ab3f5371b57/video-pipeline/run_daily.py#L101-L200) |
| 后台工作可能占用交互算力 | 辅助任务限时等待、互斥、冷却、校验并回退，主回复另走独立路径 | [主回复](https://github.com/RomanCohort/BliQwen/blob/5531d5b53895b17d5fc94261a1603ab3f5371b57/bilibili-bot/ai.py) · [辅助路由](https://github.com/RomanCohort/BliQwen/blob/5531d5b53895b17d5fc94261a1603ab3f5371b57/bilibili-bot/gemma_tasks.py#L129) · [路由测试](https://github.com/RomanCohort/BliQwen/blob/5531d5b53895b17d5fc94261a1603ab3f5371b57/bilibili-bot/tests/test_gemma_tasks.py) |
| 有成片文件仍可能不符合要求 | 核对论文身份、文件、导演结论和自动检查。公开示例有两份通过审片的成片元数据 | [审片条件](https://github.com/RomanCohort/BliQwen/blob/5531d5b53895b17d5fc94261a1603ab3f5371b57/video-pipeline/run_daily.py#L202-L216) · [历史样例](https://github.com/RomanCohort/BliQwen/blob/5531d5b53895b17d5fc94261a1603ab3f5371b57/docs/METRICS.md) |
| 发送后进程退出可能造成重复投递 | 发送前落盘，区分拒绝、结果未知和已接受，按论文批次与投递日写回执 | [投递逻辑](https://github.com/RomanCohort/BliQwen/blob/5531d5b53895b17d5fc94261a1603ab3f5371b57/video-pipeline/run_daily.py#L227-L305) |

<a id="host"></a>
### berlin1945-web · 让浏览器接入常驻交互进程

每个会话有独立子进程和临时目录。浏览器按字符偏移拉取输出，刷新后可以找回旧会话。源码默认最多 4 局，空闲回收阈值 600 秒，可用内存小于 150 MB 时拒绝新局。这些是该项目的默认值，不能直接用于估算其他服务的容量。

[部署说明](https://github.com/RomanCohort/berlin1945-web/blob/8b187b1c2ff63cc4ffcb7c869ca33b2d2ed457af/README.md) · [接口](https://github.com/RomanCohort/berlin1945-web/blob/8b187b1c2ff63cc4ffcb7c869ca33b2d2ed457af/tank_host/app.py) · [会话管理](https://github.com/RomanCohort/berlin1945-web/blob/8b187b1c2ff63cc4ffcb7c869ca33b2d2ed457af/tank_host/sessions.py#L279)

## 本次离线核对

从以上固定版本提取相关函数，以模拟依赖和临时目录检查分支。未连接业务主机、真实模型、平台或邮件系统，未运行四个项目的完整测试套件。

| 检查 | 观察结果 |
| --- | --- |
| 让检索模型首次调用抛出超时，再模拟成功 | 调用顺序为本地、云端。启用跳过本地后，主端点为云端 |
| 按 2、1、1、2 的顺序确认两个已接受的语音片段 | 只按 1、2 的顺序各释放一次额度 |
| 让辅助推理返回空结果 | `route()` 调用原处理函数 |
| 提交合格的模拟清单，再逐项关闭五项检查或加入导演问题 | 合格样例通过，其余均被拦截。文件只用于验证大小和路径，未解码视频 |
| 模拟 `sending`、`unknown`、`accepted` | 前两种状态暂停投递，后一种补齐两份回执，三种情况都没有再次发信 |

<a id="sync"></a>
### 单独跟踪 · 论文同步参数

[配置示例](https://github.com/RomanCohort/BliQwen/blob/5531d5b53895b17d5fc94261a1603ab3f5371b57/video-pipeline/config.example.env) 把服务器和远程文件路径分开填写。[ssh_args()](https://github.com/RomanCohort/BliQwen/blob/5531d5b53895b17d5fc94261a1603ab3f5371b57/video-pipeline/paths.py#L38-L44) 会把服务器放在参数末尾，[SCP 初始化](https://github.com/RomanCohort/BliQwen/blob/5531d5b53895b17d5fc94261a1603ab3f5371b57/video-pipeline/run_daily.py#L24-L27) 和 [同步调用](https://github.com/RomanCohort/BliQwen/blob/5531d5b53895b17d5fc94261a1603ab3f5371b57/video-pipeline/run_daily.py#L113-L130) 又依次追加源路径与目标文件。

按示例构造参数得到三个独立操作数 `<服务器> <源路径> <本地文件>`。标准 OpenSSH scp 从远端取单个文件通常需要两个操作数 `<服务器>:<源路径> <本地文件>`。因此公开示例配合标准 scp 有同步失败风险。现场是否使用包装程序、独立调度或不同版本尚未确认。本地副本仍可供后续生成使用，生成成功不能证明远端同步成功。

## 后续工作与验收建议

| 优先级 | 工作 | 完成条件 |
| --- | --- | --- |
| P0 | 在受控环境核对拓扑和版本 | 为跳板、Web 服务、论文源、机器人、模型与生产任务分别记录主机别名、进程管理方式、隧道方向、版本和负责人。公开仓库只保留角色关系 |
| P0 | 复核论文同步 | 用隔离测试目录和新批次标记验证远端文件确实更新本地副本。再模拟同步失败，能明确识别旧批次且无真实投递 |
| P0 | 盘点数据去向 | 明确检索云端回退、语音缓存、桌面明文记录、平台消息的授权、保留期限和删除方式，验证不允许外发的场景 |
| P1 | 测量实时和批量任务争用 | 分别记录空闲、单独通话、通话叠加渲染时的样本量、首响中位数与 P95、辅助等待和回退次数。根据差异决定是否错峰 |
| P1 | 演练故障恢复 | 在隔离环境分别模拟隧道断开、模型超时、邮件回执缺失和旧版本恢复，记录用户现象、恢复时间与重复发送次数 |
| P2 | 持续维护文档 | 增删入口、改变默认模型或数据去向时，同步更新首页、对应流程、排障手册和固定版本链接 |

### 变更记录格式

每次变更可在此追加一行。用户内容、凭据和原始日志留在私有系统中。

| 日期与时区 | 影响的用户场景 | 项目与版本 | 变更与原因 | 验证结果 | 回退点与遗留问题 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-28 UTC | 检索、语音、平台互动、视频和网页会话 | 本页四个源码快照 | 首次整理跨项目架构和运维流程 | 离线分支核对通过 | 未改业务部署，现场核对项见上表 |
