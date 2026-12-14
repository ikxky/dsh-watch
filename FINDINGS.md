# 关键发现与机会

当前新增覆盖0.3.0-alpha.1／rc.1（2026-12-14）；历史F-01～F-06和逐周证据保留原归属，新条件只适用于标注版本。以下是公开资料与静态源码分析，不是已复现漏洞清单。没有本项目运行测试。背景能力见 [OVERVIEW](OVERVIEW.md)，版本变化见 [本轮分析](releases/v0.3.0-rc.1.md)，纵向证据见 [EVOLUTION](EVOLUTION.md)。历史已修复事项不作为当前缺陷登记。

## 2026-12-14 · 接入迁移与历史保留

| 判断重点 | 本期证据 | 采用限制 |
|---|---|---|
| 导入默认入口 | alpha.1转入Web／Desktop组合，支持账号导出导入 | owner限定、一次性；取消不撤销已写入结果，也不取消服务端导出 |
| Agent创建与恢复 | ctx.agents负责句柄所有权，声明式agents配置被拒绝 | ctx.agentLoop.create仍保留；SDK日志恢复不是外部进程恢复 |
| SDK组合复用 | 新sdk-preset提供五个同源预设与热重载 | 需显式选择；触发agent loop重启的配置仍会终止旧会话 |
| 长连接可靠性 | 飞书/Lark检测半开、QQ未确认心跳强制重连 | 不增加业务事项隔离，不证明停机消息完整补齐 |
| 实验能力退出 | rc.1删除Rewind包和Remote，既有会话仍可读 | 引用旧插件者需迁移；未引用者不受该项影响 |
| 状态观察 | SessionData与投影职责拆分，批量日志以末尾watermark发布 | 帧数不能当事件数，静态日志不等于业务验收 |

详见[本期相邻版本报告](releases/v0.3.0-rc.1.md)。alpha.4旧发行正文发生修订、固定commit未变；未保留旧正文原件，具体文字差异待确认，不猜测新增功能。

## 2026-12-07 · 继续请求与恢复效果分开

| 关键判断 | 新证据 | 限制 |
|---|---|---|
| 重启后继续 | 可选续跑默认关闭，启用后按稳定状态自动或询问，再发送followup | 原工具不复活，flush失败也可能已开新轮；需先核对外部结果 |
| PTC状态 | 源码提醒空环境中重建变量／句柄 | 不证明旧内存、对象或程序自动恢复 |
| IM会话归属 | 飞书/Lark、QQ按机器人及来源规则分派，密钥独立保存 | 同一规则多聊天仍共享历史；删除本地机器人不删除平台应用 |
| 执行在哪里 | 可选SSH工具环境，受限Shell缺runner即失败 | UI与模型留Host，卸载／旧组合恢复可能回本机，路径本身不标主机 |
| 日志外发 | Session Log默认只投官方域，其他主机需显式允许 | 上传仍默认启用；其他请求元数据与遥测设置独立 |

证据和迁移条件集中见[本期报告](releases/v0.2.3-alpha.4.md)。没有故障注入、真实平台或安全实测，以上不构成生产可靠性结论。

## 2026-11-30 · 接收确认、共享历史与默认值迁移

| 判断重点 | 本期静态证据 | 采用限制 |
|---|---|---|
| IM能否接任务 | 显式安装配置后有飞书/Lark入站，QQ在组合内默认关闭 | sources为空／无分发不触发Agent；未确认企业微信入站 |
| 回执代表什么 | 接收持久化后ACK、每聊排序、幂等记录和发送状态 | 不代表模型完成、业务验收或端到端恰好一次 |
| 多群是否独立 | 默认分发共用会话历史 | 不是租户或每聊权限隔离；命令和工具影响须按共享范围评估 |
| 升级改变什么 | applyPatch跟随edit，语音auto优先有凭据的云端 | 显式配置与精简模式另判；需重核工具允许列表和录音外发 |
| 存储是否恢复 | 可选SQLite升级至schema 3；损坏时默认旁路保留后开空库 | 旧版不能回开新库；保留字节不是恢复历史 |

本期仅作防御性采用分析；IM的宿主可读范围与出站权限不能用聊天白名单或写沙箱替代。具体固定来源和迁移条件集中在[本期报告](releases/v0.2.3-alpha.3.md)，包证据见[PLUGINS](PLUGINS.md#发行包核验与版本纪律)。没有运行或漏洞复现，支持、证据和成熟度分别判断。

## 2026-11-23 · 进度、外部账号与迁移边界

| 业务判断 | 本期变化 | 不应推导的结论 |
|---|---|---|
| 工作是否完成 | Timeline记录计划、阻塞和加权进度，报告额外调用模型 | 进度百分比不等于业务验收；重开投影不等于执行恢复 |
| 数据发往哪里 | rc.5搜索按模型路由；alpha.1增加外部业务连接器与OAuth | 搜索不按次收费不等于无token成本；Host账号不等于会话隔离 |
| 谁能接入任务 | 企业微信为官方CLI／技能插件；跨会话消息可选关闭 | 不是个人微信或群消息入站，未补齐持续Router |
| 失败后如何续接 | PTC默认保留内存；实验SQLite需手工选择 | 内存不是持久状态，旧JSONL不包含导入后的新事件 |
| 升级会改变什么 | 工作目录权限、凭据服务、接口返回结构和Node门槛改变 | 不保证旧插件、网关或共享存储进程无缝兼容 |

[Timeline契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/timeline/README.zh.md)、[按模型选择搜索](https://github.com/deepseek-ai/deepseek-harness/blob/9c2670d3bce5275e0d1610272958121af87787bb/docs/upgrade-guide/v0.2.2-rc.4/web-search-deepseek-model-default/guide.zh.md)、[企业微信契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/connector/wecom/README.zh.md)、[MCP管理器](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/mcp/mcp-manager/README.zh.md)、[Node PTC契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/ptc-runtime/ptc-runtime-node/README.zh.md)、[SQLite会话持久化](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/session/session-persistence-sqlite/README.zh.md)、[Node迁移说明](https://github.com/deepseek-ai/deepseek-harness/blob/4b399c39a6d1479cd84ca591b4d7c88e24d38a96/docs/upgrade-guide/v0.2.3-alpha.1/node-24-22-3/guide.zh.md)。按P1验证权限、凭据、出站和迁移，按P2观察进度体验与成本；静态证据不提高运行成熟度。详见[本期相邻版本报告](releases/v0.2.3-alpha.2.md)，既有F-01～F-06保留历史归属。

## 2026-11-16 · 本期改变接入判断的证据

| 对应发现 | 新条件及业务影响 | 结论边界 |
|---|---|---|
| 数据与权限 | rc.2搜索默认API可附带截断的最后用户问题；可选终端开启后默认允许读取用户终端 | 分别告知出站通道与读取权限，不假定整段历史上传 |
| 完成与恢复 | Team组件默认加载而模式默认关闭；子代理默认深度1、容量8，满额拒绝 | 分工责任和业务验收仍由上层承担，不能当自动排队系统 |
| 文件与保留 | Office在宿主权限下解析；归档可清理符合条件的工作树 | 文件授权不等于解析隔离，归档不等于不可变交付 |
| 版本一致性 | 子代理catalog与工具字段、Session.append、终端后端等变化 | 同存储进程与自定义包装器需协调迁移 |
| 历史续接 | rc.3可选导入仅冷写会话，部分附件无字节，重复导入重复创建 | 非实时Router；继续会话的模型出站、部分写入和材料完整性需另核 |

[网页API契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/web/web-deepseek-api/README.zh.md)、[终端契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/experimental/terminal-panel/README.zh.md)、[Team契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/team/agent-team/README.zh.md)、[子代理契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/subagent/subagent/README.zh.md)、[Office工具迁移](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/docs/upgrade-guide/v0.2.2-alpha.3/office-operation-tools/guide.zh.md)、[归档工作树迁移](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/docs/upgrade-guide/v0.2.2-rc.1/archive-worktrees/guide.zh.md)、[名称与持久格式迁移](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/docs/upgrade-guide/v0.2.2-alpha.3/subagent-names/guide.zh.md)、[Session.append迁移](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/docs/upgrade-guide/v0.2.2-rc.1/session-append-overloads/guide.zh.md)、[历史导入契约](https://github.com/deepseek-ai/deepseek-harness/blob/38a6a5c965aa99ab525161efb7cc5cf1fe62fced/packages/experimental/deepseek-chat-import/README.zh.md)。按P1验证数据／权限／保留和迁移，按P2观察协作与导入体验。静态证据没有提高运行成熟度结论，详情见[本期相邻版本报告](releases/v0.2.2-rc.3.md)；不另建重复问题台账。

## F-01 · 默认 Session Log 外发需要独立治理

**P1 · 验证 · 已确认默认配置与实现；尚无运行证据。**

官方说明 `session-log-deepseek` 可在 DeepSeek 请求中增量附带规范会话日志。源码确认基础 bundle 默认挂载它，schema 的 `enabled` 默认为 true，按接受水位选取连续事件后缀。它与 OTel 的反馈触发上报是两个独立通道；关闭后再开启会继续补传未确认后缀，包括关闭期间记录的内容。插件包名称与版本还有独立的默认元数据字段。

**历史补充：**逐个核对已发布 tag 后确认，Session Log 在 v0.1.2-alpha.1 引入时默认关闭，至 v0.1.5-rc.2 仍为 false；v0.1.6-alpha.1 起改为 true。升级时依赖默认值的集成尤其需要复查，而非假定关闭状态自然延续。[相邻版本源码及分析](releases/v0.1.6-alpha.1.md)

**插件补查（2026-10-13）：**Desktop 另有默认启用的产品交互埋点，普通 Web 不装配；它与会话反馈的采集政策独立，关闭新采集不会清空已排队导出。官方规定的事件字段不含提示词、回复或凭据，不能将它笼统描述为会话全文上传。[分类与来源](PLUGINS.md#data-channels)

**影响推断：**“本地产品”或“关闭遥测”不足以描述实际数据出站范围；企业应逐条确认模型请求、Session Log、OTel、插件元数据及新增翻译服务。这里没有证据可判断服务端保留期、二次使用或删除效果，也没有把该行为认定为未披露漏洞。

**下一次值得改变结论的证据：**固定版本下关闭各通道后的网络记录，含普通请求、摘要、标题、恢复及重新开启；自定义 DeepSeek baseURL 的字段行为也要核验，不能仅凭“官方 API”文案假定更换地址会关闭扩展。通用平台可借鉴“按通道列出 payload、目的、开关、补传和保留策略”的数据清单。

来源：[说明](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/session/session-log-deepseek/README.zh.md)、[默认 schema 与 prepare](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/session/session-log-deepseek/src/index.ts#L38)、[基础挂载](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/bundle/base/cordis.patch.yml#L43)、[适配器接线](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/llm/llm-deepseek/src/host.ts)、[OTel](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/session/session-telemetry-otel/README.zh.md)、[插件清单](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/llm/plugin-package-inventory-deepseek/README.zh.md)。

## F-02 · 根代理 idle 与完整任务完成必须分开

**P1 · 借鉴／验证 · 已确认代码语义；不是新缺陷指控。**

alpha.2 统一子代理 activation，工具可先返回 child ID；SDK 新增 `session/wait`，等待根 Agent、受管理后代及后代触发的根摘要工作。源码中的 wait 循环会在等待后代后复核根状态与日志序列。另一方面，`HarnessSession.run()` 仍以根首次 idle 结束活动区间；返回的最后助手文本不保证只由该 prompt 因果产生。

**历史补充：**暂停、恢复和队列边界在 v0.1.3、v0.1.5、v0.2.1-alpha.1 均有不同修复；0.2 还强调未知工具副作用的恢复处理。这支持持续观察生命周期边界，不足以证明同一缺陷反复回归。[演进证据](EVOLUTION.md)、[0.2 分析](releases/v0.2.0-rc.2.md)

**影响推断：**把 run 返回直接映射成“整个业务任务完成”，可能漏掉后代活动或混淆结果归属。此处是接口选择和业务建模风险；本轮未复现提前完成错误。带外部副作用的系统还应保留“结果未知”，不能仅靠重发 prompt 恢复。

**下一步验证条件：**用可控的慢子任务检查接收、根 idle、子树完成及最终汇总的顺序；并覆盖取消、冷恢复、运行时退出和结果未知。仅在未来单独授权运行时进行。可立即借鉴的是区分活动状态、持久终态与业务成功的设计。

来源：[SDK 契约](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/sdk/client/README.zh.md)、[run 源码](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/sdk/client/src/api.ts#L187)、[wait 源码](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/sdk/server/src/server.ts#L214)、[嵌套任务完成修复 commit](https://github.com/deepseek-ai/deepseek-harness/commit/50da6f0b168d3bb1fe85ed3f8f20fd2a918a7d26)、[未知工具结果处理](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/core/agent-loop/README.zh.md)。

## F-03 · Team 简化了消息链路，也改变了交付承诺

**P1 · 观察／验证 · alpha.1→alpha.2 兼容性变化已由 diff 确认。**

alpha.2 移除 Team 独立 mailbox/outbox，改为直接调用目标 inbox／steer；发送成功只表示消息已接收，不表示模型已处理，也不额外等待同步持久化。原自动重试和显式重发去重不再提供；`maxPendingMessagesPerMember`、发送结果中的旧字段等需迁移。历史消息记录仍可读取，但不再按旧机制重新投递。

**影响推断：**依赖旧 outbox 达成业务保证的消费者需重新指定重试、幂等和交付回执的所有者。不能把 Team 的任务 CAS、持久 roster 和消息处理统称为 exactly-once 工作流。共享任务板的路径重叠提示也不是文件锁。

**观察触发条件：**后续正式交付契约、迁移说明、失败重试策略或跨进程协调变化。企业平台可借鉴 CAS 与发送者归属，但当前不采用 Team 作为可靠消息总线。

来源：[当前 Team 契约](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/agent-team/README.zh.md)、[sendAdmitted 源码](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/agent-team/src/index.ts#L224)、[直接投递 commit](https://github.com/deepseek-ai/deepseek-harness/commit/c772c85c173d6727504195f7a3d8546a23de259f)、[历史 mailbox 处理变更](https://github.com/deepseek-ai/deepseek-harness/commit/a5098110cff77f81a700cc65918dd405e073b939)。

## F-04 · 现有审批和文件沙箱不构成企业隔离

**P1 · 跳过当前生产采用；借鉴权限拆分 · 官方限制明确。**

官方安全文件明确未审计、非生产就绪。本地沙箱可能报告 partial；文件写入策略不能覆盖所有读取、网络、宿主插件或同用户凭据访问。计划模式是文本约束；实验性 Auto review 获准后以 Full access 执行，不覆盖所有 PTC 直接效果，也不保存完整评审输入与输出。Python PTC 在 alpha.2 接入 Session 文件策略是进步，但仍是实验组件，且没有随附 profile 默认启用。

**历史补充：**官方曾报告 v0.1.1-rc.1 修复 Linux bwrap 路径绕过、v0.1.7-alpha.1 修复 Windows 授权目录外删除；这些是历史修复记录，不是本项目复现或当前未修漏洞。v0.1.6 的 Python PTC 当时仍明确没有文件沙箱，说明执行后端的版本边界不可混用。[历史来源与限定](EVOLUTION.md)、[当时 PTC 契约](releases/v0.1.6-alpha.1.md)

**入口条件：**当前 `sdk-minimal` 不叠加 base，其文件策略默认 Full access；不能把 base 的 `workspace-write + ask` 推广到所有 SDK 入口。[固定配置与发行核验](PLUGINS.md#当前默认组成与重要例外)

**影响推断：**企业需要外部的执行环境隔离、凭据代理、网络策略和业务授权。模型评审适合辅助判断，不能单独替代确定性权限检查。这里记录的是产品自己声明的适用边界，没有证明可利用的绕过路径。

**改变结论所需证据：**具体目标平台的隔离测试、独立审计、明确的租户及身份契约、审计留存要求和失败闭合策略。本轮不开展此类测试。

来源：[SAFETY](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/SAFETY.zh.md)、[沙箱](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/sandbox/sandbox-local/README.zh.md)、[凭据限制](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/credentials/credentials-local/README.zh.md)、[Auto review](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/auto-review/README.zh.md)、[Python PTC](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/ptc-runtime-python/README.zh.md)。

## F-05 · 压缩、外部记忆和资源预算应分别设计

**P2 · 借鉴／验证 · 官方能力与限制已确认。**

压缩替换旧上下文而保留日志，摘要会消耗额外模型调用；不可分大工具结果、系统提示词和工具目录有独立上限。外部记忆是默认关闭的 MCP 示例，数据生命周期由其提供方负责。Goal round 上限不是 token、费用或时间上限，循环也没有内置通用轮次预算。

**机会推断：**企业知识系统可保留“可回放工作状态”与“带权限和出处的长期事实”两层；预算控制应覆盖主循环、摘要、子代理、重试及评审，不能只统计最终答案或根会话输出。

**下一步验证条件：**选择已固定模型和非敏感任务，测摘要前后事实保真、检索权限、删除后召回、子树费用归集以及预算耗尽终态。当前没有准确率、费用或性能优越性结论。

来源：[Compaction](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/compaction/compaction-basic/README.zh.md)、[Memory MCP](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/docs/user/guide/mcp-memory.zh.md)、[Goal 限制](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/goal/goal-round-driver/README.zh.md)、[Agent loop 限制](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/core/agent-loop/README.zh.md)。

## Upstream 跟踪状态

以上均有可回溯的官方源码／文档／commit 引用。目前没有登记可访问的 issue 或 PR 页面；官方仓库关闭 Issues，合并日志内的 PR 编号不能假定可通过官方仓库 URL 访问。后续仅在核实可访问及内容相关后增加 issue/PR 条目，不用编号凑成缺陷证据。没有向上游发送报告、评论或变更。

## F-06 · 固定主版本仍需核对插件发行内容

**P1 · 验证／观察 · 静态差异已确认；无运行故障结论。**

2026-10-13 的归档抽查发现，alpha.2 的 base 与三个 Web preset 的 Plan 提示词首句与 tag 不同；registry integrity 核验通过。早期样本内部依赖使用版本范围，近期样本为精确版本。另有 v0.1.3-alpha.1 的四个 npm 包样本当前不可得，原因未知。

**影响推断：**只固定 CLI 名称和版本不足以替代插件配置、依赖及发行物证据；不能把文字差异直接认定为权限漏洞，或把404认定为某种撤包原因。下一步先查发布构建来源、精确依赖与归档元数据，保持静态研究。[完整样本、源码、tarball 与 integrity](PLUGINS.md#发行包核验与版本纪律)、[能力跟踪 CAP-EXT-01](CAPABILITY-MAP.md#cap-ext-01)

## 2026-10-19 · 受配置约束的新增判断

**F-01／F-04 · P1 验证。** rc.2 的 Search／Fetch 插件随基础组合提供，但默认仍选旧 Messages 搜索及本地 HTTP 抓取。选择新 API 后，`sendOriginalQuestion` 默认 true，把最近用户提示的文本折叠空白、截取128字符作为 `ori_question` 发送；没有对应提示或关闭字段时不发送。Fetch 发送 URL 给远端，目标状态码及最终重定向地址不暴露，无自动重试或提供者回退。企业需审核选择后的出站内容和服务责任，不能写成所有用户默认外发或已复现漏洞。[Search／Fetch 固定说明](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/web/web-deepseek-api/README.zh.md)、[请求与默认配置源码](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/web/web-deepseek-api/src/index.ts)

**F-04 · P1 验证。** alpha.3 改为 Web／Desktop 已保存凭据优先，Headless 默认不读本地保存密钥；环境覆盖假设需要迁移核对。同用户工具可读文件的边界不变，显示遮罩不代表日志和模型出站已脱敏。[凭据优先级](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/credentials/credentials-local/README.zh.md)、[Headless 配置](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/bundle/headless/cordis.patch.yml)、[显示遮罩配置](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/bundle/web-app/cordis.patch.yml)

**F-02／F-05 · 借鉴／验证。** SDK 恢复保留会话和目录、不恢复外部进程，不等于重新授权长期目标；Minimal 图片与压缩不等于无损记忆或免费长上下文。[SDK 恢复契约](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/sdk/client/README.zh.md)、[Minimal 配置](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/bundle/sdk-minimal/cordis.patch.yml)

**F-06 · P1 验证／观察。** 第三方兼容优先看 `engines.dsh`，自定义市场无官方索引、随附关闭，Creator 只读发现与安装权限分开；声明匹配不替代插件代码审阅。rc.2 11个包、20份 YAML 样本一致，不抹去 alpha.2 历史差异及其未知原因。[兼容判断源码](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/boot/app-boot/src/plugin-compatibility.ts)、[自定义市场](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/boot/plugin-market/README.zh.md)、[本轮发行证据](PLUGINS.md#发行包核验与版本纪律)

## 2026-10-26 · 目录、草稿和事件的边界

**F-04／F-06 · P1验证。** API Key官方目录增加有凭据的发现请求和最低客户端版本门槛；自定义路由／目录不跟随。目录失败回退与模型准入不能视为推理可用性或安全验证。固定客户端之外还需记录目录及配置状态。[API Key 动态目录](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/llm/llm-deepseek-api-key/README.md)、[模型准入源码](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/llm/llm-deepseek/src/listed-catalog.ts)

**F-02／F-06 · P1验证。** 空白会话复用改善草稿找回，但已加载Agent可能保留旧preset装配；新会话按钮不保证应用最新定义。更多菜单只生成待发送Creator草稿，不自动安装或扩大授权。[空白会话迁移指南](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/docs/upgrade-guide/v0.2.1-rc.2/new-session-blank-reuse/guide.zh.md)、[更多菜单与草稿](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/client/ui-entry-customization/README.zh.md)

**F-01 · P1验证。** Desktop扩展菜单、模式与发送状态等产品事件；普通Web不装配，无提示词／回复字段声明，不能称作会话全文上传。关闭新采集与排队导出仍应分别确认。[Desktop 事件边界](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/client/product-analytics/README.zh.md)

**F-06 · 发行证据。** 本次npm重试成功，5个rc.3归档integrity及10份YAML一致；仅为抽样，不代表完整供应链、Desktop／wheel或运行行为验证。[发行范围](PLUGINS.md#发行包核验与版本纪律)

## 2026-11-02 · alpha线网络与外部执行边界

**F-04 · P1验证。** 0.2.2-alpha.2默认base选择的HTTP抓取不再筛选公网地址或固定连接；loopback／私网／metadata目标受部署可达性约束，不能依赖旧注释中的公网承诺。需要独立网络控制或pre-execute策略，本项目未复现利用。[HTTP Fetch 契约](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/web/web-fetch-http/README.zh.md)、[HTTP 传输实现](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/web/web-fetch-http/src/provider.ts)、[URL 策略](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/web/web-fetch-http/src/policy.ts)、[基础组合](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/bundle/base/cordis.patch.yml)

**F-02／F-04 · P1验证。** OAR为显式组合的实验源码路径，非默认或官方可选清单成员；原生CLI不继承DSH子进程沙箱／后代清理、不桥接审批，Claude省略权限参数会继承OAR bypass。取消不回滚，无恢复和进度流承诺。[OAR 边界](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/subagent-oar/README.zh.md)、[官方供给清单](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/util/official-bundles/src/bundles.ts)

**F-06 · P1验证。** 插件更新回退尽力而为，Host代码不受工作区沙箱隔离；Node24.9、执行器、异步投影、SSH协议2→3是独立迁移面。Ralph／search的release分类与固定实验清单冲突，不能推导成熟度提升。[插件生命周期](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/boot/plugin-manager/README.md)、[执行器迁移](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/docs/upgrade-guide/v0.2.1-rc.2/tool-executor-plugins/guide.zh.md)、[投影句柄迁移](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/docs/upgrade-guide/v0.2.1-rc.2/session-projection-handles/guide.zh.md)、[SSH 协议](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/ssh/ssh/src/protocol.ts)、[实验标记清单](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/util/official-bundles/src/plugin-manager.ts)

**证据缺口：**本轮新npm归档及integrity未取得，未绕过获取拒绝；只保留源码manifest结论，不沿用旧版包验证。RC支线只记录ACP输出和思考展示变化，不套用alpha线判断。[本周报告](releases/v0.2.2-alpha.2.md)

## 2026-11-09 · 防护、任务管理与人工节点

**F-04 · P1验证。** alpha.3起base观察策略默认关闭，文件先读与外部变更检查不再强制；沙箱、Review仍在。宿主自动化没有任务级授权，模型工具拒绝委派调用方也不能推出多用户隔离。Auto退出权限保存修复已在alpha.2，本周新增的是评审请求Session身份与用途；实时卸载Auto仍可把Auto会话切到Full access。[base配置](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/bundle/base/cordis.patch.yml)、[自动化契约](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/schedule/schedule/README.zh.md)、[Auto销毁及评审源码](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/experimental/auto-review/src/index.ts)。

**F-02／F-05 · P1验证。** 自动化回执确认持久入队，Session与任务独立提交仍有重复投递窗口；new目标可并发且无并发上限。SDK原生命令有独立完成通知，普通prompt仍以根idle结束活动区间，二者均不自动证明业务验收。[投递实现](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/schedule/schedule/src/runtime.ts)、[SDK输入路由](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/sdk/client/src/api.ts)。

**F-06 · P1验证／观察。** apply_patch源码与精确npm配置默认关闭，固定迁移指南却仍写默认开启；保留双方证据。补丁提交不回滚，成功标志不能替代逐操作核对。30个发行样本通过hash校验不证明完整依赖或运行行为安全。[本周报告](releases/v0.2.2-rc.1.md)、[发行证据](PLUGINS.md#发行包核验与版本纪律)。
