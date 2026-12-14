# dsh 产品评测：14维框架与能力证据

本页先定义 Agent 产品应当接受哪些评测，再逐维分析 dsh，最后保留36项能力的固定版本证据。**评测范围不以已有功能倒推；尚无明确实现或证据的要求仍保留为待评。** 本页用于判断产品适用范围和后续验证重点，不提供数字总分，也不把功能数量换算为成熟度。

维度名称及00–13顺序采用 [LLM 101《Agent 产品设计总表》](https://llm101.ai/agent-product-101-product-design-checklist/) 的框架。下列定义、基本要求、成熟表现和 dsh 分析为本项目原创阐释；不复制文章的完整检查题或评分法。框架用于提出问题，dsh 事实仅依据本项目已核对的官方资料、固定源码与发行物。

本轮核查 **2026-12-14（北京时间期次）**，新增 **v0.3.0-alpha.1／rc.1** 两个预发布，按alpha.4→alpha.1→rc.1逐段比较。最新固定提交为 `bb6cdc38265d7e445b9ae6e18ff025cc918a9b87`；npm alpha／next／latest分别为0.3.0-alpha.1／0.3.0-rc.1／0.2.2-rc.5，渠道不代表稳定性。迁移与验证范围见[本期报告](releases/v0.3.0-rc.1.md)。历史条件保留，静态证据不作为运行成熟度验证。

## 评测维度总览

本表同时是00–13章节目录。“基本要求”说明一类承诺至少需要什么依据；“成熟表现”是更完整的目标形态，**不是 dsh 已实现状态**。对 harness 自身与上层业务平台分别判断承担范围，不因某项应由外部产品提供就将 dsh 判为失败。

| 维度与章节 | 评什么 | 基本要求 | 成熟表现 |
|---|---|---|---|
| [00 产品承诺](#dimension-00) | 委派的工作与交付责任 | 约定工作范围、产出和验收者 | 能说明适用与退出条件，承诺有任务证据支撑 |
| [01 任务入口](#dimension-01) | 输入如何成为可追踪任务 | 保留目标、材料、发起者及接收状态 | 多入口保持身份、上下文与结果归属一致 |
| [02 控制层](#dimension-02) | 执行过程的干预手段 | 能审阅计划、修改要求并请求停止 | 干预有明确生效范围与回执，覆盖关键执行边界 |
| [03 人类节点](#dimension-03) | 参与角色、介入时机与责任 | 关键决定有人接收、判断并反馈 | 等待、交接与继续执行保留决定者和依据 |
| [04 权限模型](#dimension-04) | 允许主体对资源执行的动作 | 入口授权、工具边界与拒绝原因明确 | 最小授权、凭据及撤权在目标环境中有效 |
| [05 工作空间](#dimension-05) | 任务材料和成果的稳定承载 | 能找回任务、定位成果并知道其版本 | 可交接、验收、保留及删除，权限与来源可追溯 |
| [06 长任务](#dimension-06) | 跨时间与子任务的过程状态 | 区分等待、执行、阻塞和结束 | 状态、通知、预算与完成条件可跨续接保持一致 |
| [07 信任体验](#dimension-07) | 用户理解证据、风险与责任 | 能区分建议、已执行动作及未确认结果 | 关键判断可核对，数据使用与责任说明可理解 |
| [08 产品指标](#dimension-08) | 投入是否形成有效工作结果 | 为任务、验收和介入定义统计口径 | 指标关联目标场景、失败原因和单位结果成本 |
| [09 评估](#dimension-09) | 如何验证任务表现与变化 | 固定样本、环境、判据及证据来源 | 真实任务和故障样本可重复核验并支持版本比较 |
| [10 可观测性](#dimension-10) | 执行记录的关联与解释能力 | 能追到消息、工具、状态与错误 | 不同角色可沿同一任务追查原因且访问受控 |
| [11 可靠性](#dimension-11) | 故障后的安全处置与恢复 | 保留不确定结果，避免无依据重复动作 | 故障路径有可验证的恢复、对账和接手责任 |
| [12 平台能力](#dimension-12) | 共享执行与治理的复用范围 | 组件、版本、集成与承担方明确 | 跨任务复用且变更、隔离和生命周期可管理 |
| [13 自主等级](#dimension-13) | 任务可被托付到什么程度 | 范围、停止条件和人工介入有约束 | 随风险、可逆性、权限和恢复证据调整委派范围 |

相邻维度按评测对象区分：**控制层**检查可用的干预手段，**人类节点**检查谁在何时决定，**权限模型**检查动作是否被允许，**信任体验**检查用户是否理解证据与责任。**工作空间**承载任务材料和成果，**长任务**管理过程状态，**可靠性**处理故障与安全恢复。**产品指标**定义衡量结果的口径，**评估**规定验证方法，**可观测性**提供可追查的执行记录。平台能力和自主等级分别回答由谁提供共用能力、在何种边界内委派。

评测中分开表达三件事：

| 判断轴 | 本页用法 | 不能据此推导 |
|---|---|---|
| 能力支持状态 | 在索引中维持支持、部分、不支持、待确认；适用条件限定范围 | 支持不等于本项目运行成功；未找到证据不等于不支持 |
| 证据强度 | 记录官方文档、已读源码、已读但未运行的上游测试；实测需独立记录 | 源码或测试存在不证明部署表现、业务效果或安全性 |
| 维度成熟度 | 以初步、局部、较完整描述已获证据覆盖的环节；其余明确待评 | 不由支持项数量计算，不将待评写成零分，不给全局总等级 |

下文成熟度均为**静态研究判断**。“较完整”只可能用于明确限定的机制或资料覆盖；本轮不对实际运行成熟度作肯定结论。所有完整能力记录统一在[文末证据索引](#evidence-index)维护；每项只有一个主归属，其他章节按需交叉引用。00产品承诺与07信任体验综合引用现有记录，没有为凑齐维度新增或挪用能力 ID。

<a id="dimension-00"></a>

## 00 产品承诺

### 定义与边界

产品承诺评测“交给谁、做哪类工作、产出什么、由谁接受结果”。它确定任务范围与交付责任，不承担界面功能盘点，也不直接用调用成功判断履约。对一个执行框架，应先分清它提供执行基础还是同时负责业务成果；本维度因此综合引用入口、交付和完成记录，不新建重复能力项。

### 检查问题与判断依据

应检查目标用户是否能把预期成果、输入条件和验收方式说清，以及超出范围或结果不确定时由谁决定下一步。判断依据包括公开定位、实际产出形态、完成事件的契约和可复核的任务样本。只有功能列表时，可以确认能力构成；没有验收样本时，交付质量与效率价值仍待评。

### dsh 当前表现

dsh 提供围绕工作区的 Agent 工作台和可被其他产品调用的运行框架。Web 会话把输入、文件、工具、计划与子代理放在持续工作中；程序入口允许接入产品发起和跟踪任务。基于这些机制，可优先研究文件分析与修改、有人审阅的多步骤任务，以及已有产品中的局部执行工作。这些是适用性推断，并非已验证场景。

交付承诺仍要收窄到具体条件：文件卡片引用当前源文件，程序调用返回也可能早于全部后代活动结束。dsh 的执行与记录机制没有替业务产品规定“报告可接受”或“外部业务动作正确”的标准。将其描述为完整企业 Agent 平台，会掩盖尚待确认的组织授权、成果保留和费用责任。

### 版本与插件证据

定位依据为本版本[产品说明][readme]和[架构][architecture]；交付与完成分别交叉引用[文件卡片 CAP-FILE-02](#cap-file-02)、[不可变副本 CAP-FILE-06](#cap-file-06)及[任务等待 CAP-RUN-04](#cap-run-04)。插件条件按[默认组成](PLUGINS.md#当前默认组成与重要例外)确认，不能从某个 Web 模式推广到所有入口。

### 评测结论与待验证事项

**定位可初步判断，成果履约待评。** 当前资料足以支持“工作区执行工作台与可组合运行框架”的定位；生产任务成功率和可验收价值没有本项目实测。下一步需要为目标场景补齐输入、成果、验收者及失败退出条件，再判断是否超出 harness 的职责。现阶段借鉴交互与执行模式，不作生产运行时采用结论。

<a id="start"></a>
<a id="dimension-01"></a>

## 01 任务入口

### 定义与边界

任务入口评测输入如何成为持续可追踪的委派，包括任务目标、材料、发起来源与结果去向。它关注提交和接收时的上下文完整性；资源授权归04权限模型，后续运行状态归06长任务。聊天、程序调用与事件触发可以共存，但它们不天然共享相同的身份和完成语义。

### 检查问题与判断依据

应检查入口接收的是临时提问还是有结果目标的工作，附件能否被所选工具读取，以及提交回执指向哪项工作。还需确认重复提交、补充输入和外部事件能否归入正确任务。判断依据是入口配置、输入保存方式、事件验证与程序接口契约；按钮存在或上传成功不能证明上下文已被理解。

### dsh 当前表现

Web 支持从工作区会话输入任务和附件；它提供材料进入工作环境的路径，但不同格式的理解能力依赖读取工具和模型。Headless 及 TypeScript、Python SDK 提供程序入口和事件订阅，交互、工具及权限配置与 Web 不完全相同，接入产品需自己建立业务输入与任务记录的对应关系。

外部事件方面，实验性 GitHub webhook 需要显式配置规则；签名验证后的202回执只说明接纳和内存分发，不证明规则成功或持久队列已经保存。截至alpha.2的历史检索未确认官方聊天运行入口；alpha.3新增飞书/Lark实验IM入口，条件见本期补充。Slack、企业微信入站仍未确认，不能据此否定社区接入，也不能对企业聊天收件作默认承诺。

**2026-10-19增量判断（alpha.3→rc.2）：**SDK 新增持久会话 resume，保留 ID、历史与目录且不发新输入；Minimal 增图片读取和压缩，但上传／工具可用仍不等于模型理解。当前入口范围扩大，跨入口身份与业务回执仍待评。[SDK 恢复契约](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/sdk/client/README.zh.md)、[Minimal 配置](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/bundle/sdk-minimal/cordis.patch.yml)

**2026-10-26增量判断（rc.3）：**新会话复用空白Session恢复草稿；Creator入口追加待审阅请求，不自动发送。明确preset会跳过其他preset草稿。入口更连续，实际草稿保真仍待验证。[更多菜单与草稿](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/client/ui-entry-customization/README.zh.md)、[空白会话迁移指南](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/docs/upgrade-guide/v0.2.1-rc.2/new-session-blank-reuse/guide.zh.md)

**2026-11-02增量（0.2.2-alpha.2，静态）：**官方说明Host确认接收后才清草稿，图片进入输入框即上传；这是接收／传输时机变化，不等于模型理解或任务完成。 结论保持验证／观察，未测运行成熟度。[版本证据](releases/v0.2.2-alpha.2.md)。

**2026-11-30版本补充（0.2.3-alpha.3）：**官方实验IM需另行安装，飞书/Lark需显式准入和分发，QQ在组合内默认关闭；来源为空时不触发任务，未确认企业微信入站。默认分发共用会话，输入到达、ACK和任务完成分开判断。[IM装配](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im-bundle/cordis.patch.yml)、[IM宿主契约](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im/README.zh.md)。支持条件按固定版本判断；证据为静态文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-07版本补充（0.2.3-alpha.4）：**IM转为机器人页面管理飞书/Lark、QQ，凭据和来源规则分开保存；无dispatch只存消息不触发Agent。每来源分派仍可共享多个聊天。Telegram已发布适配器但不在当前组合／管理平台内。[IM组合](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/im-bundle/README.zh.md)、[IM规则契约](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/im/README.zh.md)。支持条件限于固定版本；证据为文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-14增量（0.3.0-alpha.1／rc.1）：**Web／Desktop默认提供DeepSeek历史导入，新增账号导出路径，仍限定owner且为一次性导入。IM只改善飞书/Lark、QQ连接失活检测，来源规则与跨聊天分派边界不因重连改变。判断重点是导入结果与实时任务入口分别验收。[导入条件](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/packages/account/deepseek-chat-import/README.zh.md)。 支持条件如上，新增证据为静态文档／定向源码，成熟度待运行验证。

### 版本与插件证据

主记录为[CAP-IN-01](#cap-in-01)至[CAP-IN-04](#cap-in-04)，依据[Web 组合][web]、[SDK 契约][sdk]及[事件入口][webhook]。上传插件及不同程序入口的历史与加载条件保留在[插件指南](PLUGINS.md)。本轮没有新的输入格式、聊天连接器或事件重试实测。

**2026-11-09版本补充（alpha.3／rc.1）：**完整SDK增加原生命令与操作审批，自动化可投递到既有或新会话。入口必须保留命令身份、目标与接收回执；新增入口不证明任务验收。关联CAP-IN-02／CAP-RUN-02。 [本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。证据为静态源码／文档与发行样本，未开展运行验证；本段不改变其他版本的默认值。

**2026-11-16版本补充（rc.2／rc.3）：**rc.3可选历史导入仅owner可用，将导出ZIP冷写为会话，不发起模型请求；不是实时IM或Router。输入材料可能缺失字节，继续会话前应核对。[历史导入契约](https://github.com/deepseek-ai/deepseek-harness/blob/38a6a5c965aa99ab525161efb7cc5cf1fe62fced/packages/experimental/deepseek-chat-import/README.zh.md)。证据为固定源码／文档与发行抽样，结论保持验证／观察，运行成熟度待评。

**2026-11-23版本补充：**企业微信等连接器供现有会话使用外部服务，不证明IM入站；Web跨会话文本工具默认关闭且仅作用于同一运行时。[企业微信契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/connector/wecom/README.zh.md)、[官方连接器分组](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/connector/README.zh.md)、[Web配置](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/bundle/web-app/cordis.patch.yml)。支持条件按标注版本更新；证据为静态文档／配置／源码，运行成熟度待评，结论保持验证／观察。

### 评测结论与待验证事项

**入口机制有局部支撑，跨入口的业务任务契约待评。** 已有资料可确认交互和程序入口；尚不能确认发起人、权限、附件和结果在多入口间完整一致。后续优先核对文件格式与大小提示、各入口权限差异，以及外部事件的持久性和重复处理责任。飞书/Lark官方实验入口已有条件性支持证据；其他聊天平台仍按已核实范围判断，运行成熟度待评。

<a id="control"></a>
<a id="dimension-02"></a>

## 02 控制层

### 定义与边界

控制层评测用户或接入系统能够怎样改变正在执行的工作，例如审阅计划、补充要求、停止或调整后续活动。这里关注干预手段及其生效范围；谁有责任作决定归03人类节点，动作是否获得授权归04权限模型，失败后的恢复效果归11可靠性。

### 检查问题与判断依据

应检查计划能否在行动前被审阅，执行中的新要求何时生效，以及停止请求后哪些工作仍在运行。对外部规则，还应确认触发点、失败策略与超时行为。判断依据需要同时包含交互入口和运行时处理，不能把按钮的视觉状态或一条提示词视为强制停止和资源回收证据。

### dsh 当前表现

Web 可通过 `/plan` 进入计划模式，执行中可继续输入和请求取消；运行循环处理收件队列与协作取消。计划帮助用户讨论方法，但主要是提示词约束，不直接禁止文件写入。用户发出取消后，停止等待、工具清理和持久终态可能分阶段发生，当前没有本项目的竞态或响应时延验证。

对于已有 Codex 或 Claude 命令规则，可显式配置挂钩桥接，在支持的执行环节调用命令。它只覆盖文档规定的子集，配置失败可能警告后继续。因此，命令挂钩可以是干预实现的一部分，不能未经核验就被产品描述为任何情况下都有效的控制点；通用接管或回滚体验仍待评。

**2026-11-30版本补充（0.2.3-alpha.3）：**IM命令作用于托管会话，默认共享历史使干预可能影响其他准入聊天；默认steer在后续步骤注入而非中断当前工具。Timeline等待确认的展示改善也不构成即时停止保证。[IM宿主契约](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im/README.zh.md)。支持条件按固定版本判断；证据为静态文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-07版本补充（0.2.3-alpha.4）：**启用续跑后，停止Host可能在下次启动触发新轮次；要每次决定需用ask。用户已取消或已经继续的会话不按同一路径重发；续跑不恢复原工具。[续跑契约](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/session-auto-resume/README.zh.md)。支持条件限于固定版本；证据为文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-14增量（0.3.0-alpha.1／rc.1）：**sdk-preset显式复用Web预设；恢复优先使用日志所记组合，部分热重载仍会终止既有Agent。PTC取消传播修复不构成已发生外部效果回滚。控制可达、配置更新和执行结果分别验证。[SDK预设](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/packages/bundle/sdk-preset/README.zh.md)。 支持条件如上，新增证据为静态文档／定向源码，成熟度待运行验证。

### 版本与插件证据

主记录为[计划 CAP-CTL-01](#cap-ctl-01)、[干预与取消 CAP-CTL-02](#cap-ctl-02)、[命令挂钩 CAP-EXT-02](#cap-ext-02)。[计划说明][plan]、[循环源码][loop-source]和[挂钩说明][hooks]界定各自范围。alpha.2 的 tag 与 npm 计划提示词有文字差异，详见[发行证据](PLUGINS.md#发行包核验与版本纪律)；该差异未被证明导致权限绕过。

**2026-11-09版本补充（alpha.3／rc.1）：**SDK计划命令可以等待审阅及获批后活动；文件补丁默认关闭，启用后的多文件提交不回滚。控制层仍需呈现部分效果和unknown，不能只读工具成功标志。关联CAP-CTL-01及CAP-RUN-03。 [本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。证据为静态源码／文档与发行样本，未开展运行验证；本段不改变其他版本的默认值。

**2026-11-16版本补充（rc.2／rc.3）：**rc.2可选终端被人输入／粘贴接管后Agent只读；关闭记录不结束已接管shell。PTC额度耗尽终止程序但不回滚已完成操作，停止语义仍需明确。[终端契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/experimental/terminal-panel/README.zh.md)、[PTC额度契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/core/tool-executor-ptc/README.zh.md)。证据为固定源码／文档与发行抽样，结论保持验证／观察，运行成熟度待评。

**2026-11-23版本补充：**Timeline暂停／继续是Agent安全节点协作请求，不替代停止回合；PTC停止后的变量保留取决于确认与清理。[Timeline契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/timeline/README.zh.md)、[Node PTC契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/ptc-runtime/ptc-runtime-node/README.zh.md)。支持条件按标注版本更新；证据为静态文档／配置／源码，运行成熟度待评，结论保持验证／观察。

### 评测结论与待验证事项

**干预机制具备局部成熟表现，控制闭环待评。** 计划与取消有明确入口和实现依据，但不能据此承诺所有动作可即时中止或撤销。后续需核对取消与新消息、慢工具、子任务结束同时发生时的最终状态，以及实际发行包中计划确认与取消如何进入记录。涉及审批角色和恢复责任时分别引用03与11，不重复登记能力状态。

<a id="approval"></a>
<a id="dimension-03"></a>

## 03 人类节点

### 定义与边界

人类节点评测谁在什么时刻介入、需要看到什么材料、决定后工作怎样继续。它覆盖澄清、审阅、批准与接手的角色和时机；干预按钮是否存在属于02控制层，批准能放开什么动作属于04权限模型。本维度不把“遇到问题再问人”视为已经形成完整的责任流程。

### 检查问题与判断依据

应检查发起者、内容审阅者和权限批准者是否为同一人，待人处理时工作如何等待，以及决定能否关联执行结果。如果无人响应、拒绝或需要换人接手，应能说明后续责任。判断依据是请求与响应记录、身份关联、继续执行条件和交接语义，而不只是一段请求批准的对话。

### dsh 当前表现

dsh 的工具权限请求可在支持交互的入口中呈现给操作者，计划和后续消息也为审阅与补充信息提供基础。它适合研究同一操作者持续参与的工作方式；不同程序入口的交互与权限默认值不同，不能默认拥有相同的人工节点。

当前资料不足以确认企业发起人、审阅人、批准人和管理员之间完整的职责分离，或每项批准都能关联实际业务用户。可选 Auto review 用模型辅助权限判断，仍会增加调用、可能误判且记录不完整；它没有代替人类或组织承担责任的产品契约。恢复长期目标需要重新决定续行，可作为显式介入的设计借鉴，但不等于组织审批流已经具备。

**2026-10-26增量判断（rc.3）：**更多菜单的“创建”只准备草稿，发送和安装仍是后续独立决定，不改变人工授权结论。缺少Creator或Workspace可能失败；需验证界面是否准确解释下一步。[更多菜单与草稿](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/client/ui-entry-customization/README.zh.md)

**2026-11-02增量（0.2.2-alpha.2，静态）：**OAR不桥接原生审批，Claude省略原生权限参数会继承bypass；推荐卡片点击前不执行，插件安装仍有独立批准。不能由默认关闭推断启用后的权限安全。[OAR 边界](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/subagent-oar/README.zh.md)、[个性化推荐](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/personalized-recommendations/README.zh.md) 结论保持验证／观察，未测运行成熟度。[版本证据](releases/v0.2.2-alpha.2.md)。

**2026-11-30版本补充（0.2.3-alpha.3）：**IM审批仍在运行profile自身的审批界面，不能据聊天入口推断群内全流程批准。跨聊天命令权限与业务验收者需部署方明确，是否有人及时接手仍待验证。[IM部署条件](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im-bundle/README.zh.md)。支持条件按固定版本判断；证据为静态文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-07版本补充（0.2.3-alpha.4）：**续跑稳定期默认自动，早退默认询问，只有获授权者可操作恢复卡片。显式决定应覆盖外部动作是否已完成，而非把新轮次启动视作验收。IM审批仍由profile界面处理。[续跑契约](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/session-auto-resume/README.zh.md)、[IM组合](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/im-bundle/README.zh.md)。支持条件限于固定版本；证据为文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-14增量（0.3.0-alpha.1／rc.1）：**rc.1移除另装实验Rewind的撤回控件及Remote，已生成会话仍可读。用户接管终端后可交还Agent属于alpha.1发行说明层面的改善，未实测；不要把界面撤回与业务撤销混同。[Rewind退出边界](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/docs/upgrade-guide/v0.3.0-alpha.1/client-ui-rewind-removed/guide.zh.md)。 支持条件如上，新增证据为静态文档／定向源码，成熟度待运行验证。

### 版本与插件证据

主记录为[人工批准 CAP-CTL-03](#cap-ctl-03)，依据[权限预设][permission]、[基础配置][base]及[精简程序入口][sdk-minimal]。交叉引用[续行 CAP-RUN-01](#cap-run-01)、[组织身份 CAP-SEC-03](#cap-sec-03)；自动评审的默认关闭和限制见[官方说明][auto-review]与[插件指南](PLUGINS.md#review)。

**2026-11-09版本补充（alpha.3／rc.1）：**SDK客户端审批需显式开启并先就绪处理器，缺失或无效应答不放行；onUserQuestion承接计划审阅。人工节点可接入不代表组织审批人、代办与超时升级契约已经建立。关联CAP-CTL-03。 [本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。证据为静态源码／文档与发行样本，未开展运行验证；本段不改变其他版本的默认值。

**2026-11-16版本补充（rc.2／rc.3）：**终端接管把控制交还给人，但没有自动交回Agent的同一终端流程；新终端需重新开始。Team任务仍需要明确负责人，任务板变更不自动唤醒成员。[终端契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/experimental/terminal-panel/README.zh.md)、[Team契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/team/agent-team/README.zh.md)。证据为固定源码／文档与发行抽样，结论保持验证／观察，运行成熟度待评。

**2026-11-23版本补充：**Timeline可围绕任务和报告讨论；连接器账号绑定需要用户参与，但宿主共享账号不等于多角色审批和责任归属。[Timeline契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/timeline/README.zh.md)、[企业微信契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/connector/wecom/README.zh.md)、[MCP管理器](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/mcp/mcp-manager/README.zh.md)。支持条件按标注版本更新；证据为静态文档／配置／源码，运行成熟度待评，结论保持验证／观察。

### 评测结论与待验证事项

**单操作者介入有局部支撑，多角色责任流程待评。** 不能把模型自动评审或一般浏览器认证等同于业务批准者身份。下一步需明确哪些请求需要人、由谁接收、拒绝或超时后怎样处理，以及决定和继续执行之间如何留痕。现有证据不足处保留待评，不新增强制审批制度或假定 dsh 已实现企业审批。

<a id="dimension-04"></a>

## 04 权限模型

### 定义与边界

权限模型评测主体在特定任务和环境中被允许读取、修改或调用什么资源，以及授权如何被约束和撤回。它评测实际动作边界；批准发生的时机归03人类节点，用户是否理解授权后果归07信任体验。工作目录、工具数量和界面模式都不能单独代表权限范围。

### 检查问题与判断依据

应检查入口默认授权、文件与外部工具边界、凭据可见范围，以及拒绝和不可用时是否清楚失败。对企业部署，还需核对业务身份与租户的传递和隔离。判断依据包括组合配置、实际执行后端、读取接口的鉴权与限制；操作系统差异和宿主插件必须计入，不能只审查某一层沙箱名称。

### dsh 当前表现

基础组合使用 `workspace-write + ask`，SDK Minimal 则使用独立组合，默认文件策略为 `danger-full-access`。因此，少工具的入口并不天然拥有更小授权范围。本地文件沙箱按操作系统和后端提供能力，存在部分支持情况；它不保证完整网络或多租户隔离。宿主插件和同一系统用户下的工具也可能接触资源，本地凭据文件权限不能被视为全面的秘密隔离。

鉴权文件接口可读取组合文件系统允许访问的绝对路径，受到浏览器认证、文件权限和响应大小限制；它不是任意文件访问许可。当前匿名安装标识、模型登录和浏览器 cookie 也不足以证明组织角色与租户授权已经交付，企业身份与凭据代理的承担方仍需明确。

**2026-10-19增量判断（alpha.3→rc.2）：**Web／Desktop 已保存凭据优先于启动环境和 `.env`；Headless 默认不读保存密钥，自定义 profile 需看叠加。新版 Search／Fetch 需主动选择，启用后搜索默认可能附带用户问题片段，URL 抓取交远端；不能把文件沙箱当成这条出站通道的完整治理。凭据隔离与目标服务策略仍待验证。[凭据优先级](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/credentials/credentials-local/README.zh.md)、[Headless 配置](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/bundle/headless/cordis.patch.yml)、[Search／Fetch 固定说明](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/web/web-deepseek-api/README.zh.md)

**2026-11-02增量（0.2.2-alpha.2，静态）：**默认HTTP Fetch取消公网筛选与连接固定，需另设网络控制或pre-execute。OAR不继承DSH子进程沙箱／清理，Host插件代码也不在工作区沙箱内；VM context不是安全边界。文件权限支持状态不因此扩大到网络或原生CLI。[HTTP Fetch 契约](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/web/web-fetch-http/README.zh.md)、[OAR 边界](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/subagent-oar/README.zh.md)、[插件生命周期](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/boot/plugin-manager/README.md)、[PTC 模式](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/ptc-runtime/ptc-runtime-node/README.zh.md) 结论保持验证／观察，未测运行成熟度。[版本证据](releases/v0.2.2-alpha.2.md)。

**2026-11-30版本补充（0.2.3-alpha.3）：**IM聊天准入、会话写权限、宿主可读范围和出站发布是不同边界，共享会话不是租户隔离。链接工作树Git策略只在满足平台和目录条件时增加写范围；alpha.3的applyPatch跟随edit，但文件观察防护仍关闭。[IM宿主契约](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im/README.zh.md)、[工作树条件](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/sandbox-policy-git/README.zh.md)、[编辑默认迁移](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/docs/upgrade-guide/v0.2.3-alpha.2/apply-patch-default-on/guide.zh.md)。支持条件按固定版本判断；证据为静态文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-07版本补充（0.2.3-alpha.4）：**日志字段仍默认启用，但非官方模型主机需明确允许；其他请求元数据及遥测独立。远程工具写围栏与Shell沙箱依赖分别判断，工具环境插件自身不发起审批。[日志目标条件](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/session/session-log-deepseek/README.zh.md)、[工具环境](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/tool-environment/README.zh.md)。支持条件限于固定版本；证据为文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-14增量（0.3.0-alpha.1／rc.1）：**SDK恢复时可选权限覆盖并持久化是既有契约复核，省略保留历史权限；PTC新增disableNodeApi默认关闭，只缩小API面，不能替代系统沙箱或组织授权。[SDK恢复契约](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/sdk/client/README.zh.md)、[PTC限制](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/packages/ptc-runtime/ptc-runtime-node/README.zh.md)。 支持条件如上，新增证据为静态文档／定向源码，成熟度待运行验证。

### 版本与插件证据

主记录为[CAP-SEC-01](#cap-sec-01)至[CAP-SEC-03](#cap-sec-03)及[文件读取 CAP-FILE-05](#cap-file-05)。依据[沙箱][sandbox]、[本地凭据][credentials]、[连接鉴权][connection]和[文件读取源码][file-api]；SDK Minimal 的 tag 与已抽查 npm 配置一致，见[入口配置证据](PLUGINS.md#当前默认组成与重要例外)。[安全声明][safety]仍明确未经审计。

**2026-11-09版本补充（alpha.3／rc.1）：**base文件观察策略默认关闭；沙箱与Review不补出先读／外部变更检查。宿主自动化无任务级授权，不能以会话边界推断任务隔离。Auto关闭应用时保留权限的修复已在alpha.2；实时移除插件仍有切到Full access条件。关联CAP-SEC-01／CAP-CTL-03／CAP-RUN-02。 [本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。证据为静态源码／文档与发行样本，未开展运行验证；本段不改变其他版本的默认值。

**2026-11-16版本补充（rc.2／rc.3）：**默认搜索提供者改变，原问题附带与凭据选择需明确；可选终端开启后默认读用户终端。Office在Host权限下解析，LiveShare不是租户隔离边界。文件先读防护与apply_patch仍默认关闭。[网页API契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/web/web-deepseek-api/README.zh.md)、[终端契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/experimental/terminal-panel/README.zh.md)、[Office工具迁移](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/docs/upgrade-guide/v0.2.2-alpha.3/office-operation-tools/guide.zh.md)、[LiveShare边界](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/experimental/liveshare/README.zh.md)。证据为固定源码／文档与发行抽样，结论保持验证／观察，运行成熟度待评。

**2026-11-23版本补充：**工作目录移动同步改变workspace-write边界；企业微信凭据与终端共用，MCP本地退出不远程撤销。默认文件观察防护与apply_patch仍关闭。[工作目录权限迁移](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/docs/upgrade-guide/v0.2.2-rc.4/workspace-write-boundary-follows-root/guide.zh.md)、[企业微信契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/connector/wecom/README.zh.md)、[MCP管理器](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/mcp/mcp-manager/README.zh.md)、[基础配置](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/bundle/base/cordis.patch.yml)。支持条件按标注版本更新；证据为静态文档／配置／源码，运行成熟度待评，结论保持验证／观察。

Web远程配对改善同一Host访问，不能当组织身份／租户隔离；可选Forge的GitLab操作使用宿主账号，需独立核对外部写授权。[远程登录与配对](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/client/remote-connection/README.zh.md)、[Forge GitLab提供方](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/forge-gitlab/README.zh.md)。均未实测。

### 评测结论与待验证事项

**文件策略存在局部实现，企业权限与隔离成熟度待评。** 静态配置可解释入口差异，但不能证明目标环境中所有动作都受控。后续应按实际操作系统核对读写、网络、失败处理和凭据传递范围，再确认业务身份接入。当前没有独立安全验证，不从公开公告为空推导安全，也不将官方边界写成已复现漏洞。

<a id="delivery"></a>
<a id="dimension-05"></a>

## 05 工作空间

### 定义与边界

工作空间评测任务材料、工作历史和成果是否有稳定的承载与定位方式，能否在后续交接和验收时找到正确内容。这里关注对象、来源、版本和保留；运行处于哪个阶段归06长任务，崩溃后能否安全重试归11可靠性。保存聊天记录或文件路径只是其中一部分。

### 检查问题与判断依据

应检查材料属于哪个任务、成果指向哪个版本、远程使用者如何取得文件，以及源文件变化后记录还能解释什么。跨会话知识还需核对来源、权限、更新与删除。判断依据包括目录服务、成果声明格式、文件读取与导出契约、历史检索范围；不能把预览、下载和保留副本合为一个能力勾选。

### dsh 当前表现

dsh 会话支持读取和切换工作目录，但不会改变已有终端进程的目录或扩大授权。常用 Web 模式中的文件卡片声明当前源文件，可预览并在运行 dsh 的主机打开或定位。当前卡片没有内置的访问者下载入口，也不保存不可变副本；修改、移动或删除源文件会影响后续所见。用于报告交付时，上层产品仍要明确验收版本和文件交付路径。

可选会话搜索可让 Agent 检索当前工作区历史，默认关闭；它和侧栏搜索并非同一能力。外接长期记忆需要独立服务，身份、来源冲突、保留和删除由提供方与接入产品负责。因此，工作记录、可再次使用的事实与正式交付物各有生命周期，不能由同一会话容器自动获得全部治理能力。

**2026-11-02增量（0.2.2-alpha.2，静态）：**Forge可选关闭，工作树承载独立checkout与PR状态，但不构成租户隔离或验收；官方报告文件链接按当前目录解析，完整下载／冻结副本仍单独待评。[Forge／工作树](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/forge-bundle/README.zh.md) 结论保持验证／观察，未测运行成熟度。[版本证据](releases/v0.2.2-alpha.2.md)。

**2026-11-30版本补充（0.2.3-alpha.3）：**链接工作树的Git管理目录授权、Office工具改名及可选SQLite升级改变工作材料的访问与保存条件。SQLite旧版不能回开schema 3；旁路保留损坏库后开空库不等于历史恢复。[工作树条件](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/sandbox-policy-git/README.zh.md)、[SQLite迁移](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/docs/upgrade-guide/v0.2.3-alpha.2/sqlite-event-rows/guide.zh.md)。支持条件按固定版本判断；证据为静态文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-07版本补充（0.2.3-alpha.4）：**远端工具位置与本地文件树、终端、diff分离，结果路径不标主机；卸载环境插件或旧组合恢复可能回到本机。Session服务拆分的官方契约称持久格式不变，但自定义装配须迁移。[工具环境](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/tool-environment/README.zh.md)、[Session服务迁移](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/docs/upgrade-guide/v0.2.3-alpha.3/session-store-package/guide.zh.md)。支持条件限于固定版本；证据为文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-14增量（0.3.0-alpha.1／rc.1）：**执行环境更名exec-host，旧包／配置／日志字段需迁移，远端未指定Node时改用受管理运行时。实际主机、工作目录、文件边界和本地界面仍需分开核验，未连接SSH。[执行主机迁移](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/docs/upgrade-guide/v0.2.3-alpha.4/exec-host-rename/guide.zh.md)、[Node准备](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/docs/upgrade-guide/v0.2.3-alpha.4/exec-host-ssh-node-runtime/guide.zh.md)。 支持条件如上，新增证据为静态文档／定向源码，成熟度待运行验证。

### 版本与插件证据

主记录为[目录 CAP-FILE-01](#cap-file-01)、[卡片 CAP-FILE-02](#cap-file-02)、[下载 CAP-FILE-03](#cap-file-03)、[副本 CAP-FILE-06](#cap-file-06)、[搜索 CAP-CTX-02](#cap-ctx-02)和[外部记忆 CAP-CTX-03](#cap-ctx-03)。依据[交付设计][present-decision]和[已读未运行的测试][present-test]；alpha.2 目录工具及插件加载证据见[本次版本分析](releases/v0.2.1-alpha.2.md)。日志 ZIP 属于记录导出，在10可观测性维护[CAP-FILE-04](#cap-file-04)。

**2026-11-09版本补充（alpha.3／rc.1）：**Forge统一面板与create_worktree，旧独立包选择不自动移除，关闭Forge也未必关闭旧工具。文件补丁可能留下部分效果，工作区状态需重新核对；这不新增不可变交付副本或下载保证。关联CAP-FILE-01／CAP-RUN-03。 [本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。证据为静态源码／文档与发行样本，未开展运行验证；本段不改变其他版本的默认值。

**2026-11-16版本补充（rc.2／rc.3）：**归档创建者会话可清理符合条件的工作树，分支／提交保留不等于全部文件保留。rc.3导入非图片附件只有元数据，缺失原始材料不形成完整交付。[归档工作树迁移](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/docs/upgrade-guide/v0.2.2-rc.1/archive-worktrees/guide.zh.md)、[历史导入契约](https://github.com/deepseek-ai/deepseek-harness/blob/38a6a5c965aa99ab525161efb7cc5cf1fe62fced/packages/experimental/deepseek-chat-import/README.zh.md)。证据为固定源码／文档与发行抽样，结论保持验证／观察，运行成熟度待评。

**2026-11-23版本补充：**实验SQLite需显式启用，默认JSONL保留；导入后源JSONL不是最新完整备份。目录工具／委派参数移除，旧会话回原项目需核对材料路径。[SQLite会话持久化](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/session/session-persistence-sqlite/README.zh.md)、[目录工具迁移](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/docs/upgrade-guide/v0.2.2-rc.3/working-directory-tool-removed/guide.zh.md)。支持条件按标注版本更新；证据为静态文档／配置／源码，运行成熟度待评，结论保持验证／观察。

### 评测结论与待验证事项

**本地材料与成果定位有局部支撑，稳定业务交付待评。** 卡片当前不提供下载和不可变副本，是明确的窄能力限制；它不代表所有文件传输都不可能。下一步需确认远程与无桌面环境的打开行为、可读文件范围、成果快照与保留承担方，以及检索和记忆的生命周期。未获证据前不承诺跨人交接后仍能验收同一版本。

<a id="continuity"></a>
<a id="dimension-06"></a>

## 06 长任务

### 定义与边界

长任务评测工作跨越多个执行轮次、子任务或时间间隔时，过程状态是否持续可管理。它关注等待、阻塞、继续、通知与完成的语义；材料保存归05工作空间，干预手段归02控制层，失败后恢复正确性归11可靠性。执行时间长并不自动意味着具有完整任务管理。

### 检查问题与判断依据

应检查用户或调用方能否区分消息已接收、模型处理、等待外部输入、子任务运行和最终结束，并确认状态如何对应下一责任人。通知要能说明需要决定还是已有结果，费用与时间边界也不能被轮数替代。判断依据是运行生命周期、等待接口、提醒持久化与续接规则，界面空闲不能单独作为业务成功依据。

### dsh 当前表现

长期目标可在同一会话继续下一轮，恢复或分叉后不自动重新启用续行。对话压缩支持更长的工作历史，但摘要增加模型调用且不保证无损，不能缩小所有提示词、工具目录或不可分的大内容。Web 的持久提醒可以把事项投递回会话；回执确认进入收件队列，不证明模型完成事项，任务表和会话的独立写入还可能带来重复提醒。

程序等待契约尤其影响集成：`run()` 在根会话首次空闲后返回，`session/wait` 会等待受管理后代及其引发的后续活动并复核状态。两者都不替业务产品判定成果合格，最后助手文本也不保证只对应当前输入。上层任务应明确接收、活动结束、后代结束与验收通过的对应关系。

**2026-10-19增量判断（alpha.3→rc.2）：**Minimal 增自动压缩，Web／Desktop 可手动 `/compact`；SDK resume 恢复持久会话而不恢复外部进程或自动发新任务。可选 PTC 内存模式尽力保留变量，重启／取消／超时会丢失，默认仍逐次进程。长任务状态、摘要保真与外部对账仍需上层验证。[Minimal 配置](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/bundle/sdk-minimal/cordis.patch.yml)、[SDK 恢复契约](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/sdk/client/README.zh.md)、[PTC 内存模式契约](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/ptc-runtime/ptc-runtime-node/README.zh.md)

**2026-11-02增量（0.2.2-alpha.2，静态）：**PTC取消结果改ABORTED，外部OAR无进度／恢复／回滚；中断等待不等于停止后台工作。长任务完成、恢复与业务验收仍分开。[取消分类](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/docs/upgrade-guide/v0.2.1-rc.3/ptc-caller-cancellation/guide.zh.md)、[OAR 边界](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/subagent-oar/README.zh.md) 结论保持验证／观察，未测运行成熟度。[版本证据](releases/v0.2.2-alpha.2.md)。

**2026-11-30版本补充（0.2.3-alpha.3）：**IM的持久接收和按聊天重派改善输入续接，仍非业务任务恢复；流式输出不跨重启续传。Schedule可向现有活动任务提交观测，忙时拒绝不排队，高频来源可能推迟定时投递。[IM宿主契约](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im/README.zh.md)、[观测投递契约](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/schedule/schedule/README.zh.md)。支持条件按固定版本判断；证据为静态文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-07版本补充（0.2.3-alpha.4）：**默认关闭的会话续跑将中断标记转为重新加载和followup请求，未完成工具先记错误；未写标记可能漏续，失败不自动重试。PTC空环境提醒要求模型重建，不能据此称进程或内存恢复。[续跑契约](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/session-auto-resume/README.zh.md)、[PTC重置提醒](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tool-registry-ptc/src/ptc.ts)。支持条件限于固定版本；证据为文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-14增量（0.3.0-alpha.1／rc.1）：**SDK恢复重新打开持久日志并修复中断轮次，不发送新输入，也不恢复外部进程；此契约在alpha.4已有，不能计为本期新增。Rewind退出保留历史可读，不增加长期工作副作用对账保证。[SDK恢复边界](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/sdk/client/README.zh.md)。 支持条件如上，新增证据为静态文档／定向源码，成熟度待运行验证。

### 版本与插件证据

主记录为[压缩 CAP-CTX-01](#cap-ctx-01)、[提醒 CAP-RUN-02](#cap-run-02)、[任务等待 CAP-RUN-04](#cap-run-04)。依据[压缩说明][compaction]、[提醒契约][schedule]及[等待实现][sdk-wait]；alpha.1 提醒回到 Web 默认组合、alpha.2 等待语义的变化见[插件演进](PLUGINS.md)和[版本增量](releases/v0.2.1-alpha.2.md)。续行授权在13维护[CAP-RUN-01](#cap-run-01)，子代理能力在12维护[CAP-COL-01](#cap-col-01)。

**2026-11-09版本补充（alpha.3／rc.1）：**自动化管理升为Host范围，支持三种会话目标与编辑冲突复核；回执仍只证明持久入队。new目标可重叠且无并发上限，重复投递和业务验收仍需上层处理。SDK普通prompt与原生命令等待语义分别判断。关联CAP-RUN-02／CAP-RUN-04。 [本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。证据为静态源码／文档与发行样本，未开展运行验证；本段不改变其他版本的默认值。

**2026-11-16版本补充（rc.2／rc.3）：**子代理支持层级但默认深度1、容量8，满额拒绝而非排队；Team无跨进程任务协调。导入取消保留已写会话，重试可能重复，不能按全有全无处理。[子代理契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/subagent/subagent/README.zh.md)、[Team契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/team/agent-team/README.zh.md)、[历史导入契约](https://github.com/deepseek-ai/deepseek-harness/blob/38a6a5c965aa99ab525161efb7cc5cf1fe62fced/packages/experimental/deepseek-chat-import/README.zh.md)。证据为固定源码／文档与发行抽样，结论保持验证／观察，运行成熟度待评。

**2026-11-23版本补充：**Timeline保存任务与报告，不提供执行重放或业务回执；PTC跨调用内存并不跨恢复持久化。长任务续接仍需核对副作用与成果。[Timeline契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/timeline/README.zh.md)、[Node PTC契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/ptc-runtime/ptc-runtime-node/README.zh.md)。支持条件按标注版本更新；证据为静态文档／配置／源码，运行成熟度待评，结论保持验证／观察。

### 评测结论与待验证事项

**持续执行和等待具有局部契约，业务状态管理待评。** 需要进一步确认阻塞原因、人工输入、子任务与通知能否关联同一业务任务，重启后的提醒是否需要业务去重，以及不同模型下压缩的有效范围。当前没有长任务成功率、时延或重启表现的运行证据，不把修复记录当作可靠性指标。

<a id="dimension-07"></a>

## 07 信任体验

### 定义与边界

信任体验评测用户能否根据产品呈现的证据，理解已发生的动作、仍不确定的结果、数据去向和责任承担。它评价信息是否足以支持判断，不以用户是否感到安心作为能力证明。工具能否停止归02、批准者是谁归03、授权是否有效归04；本维度综合引用这些事实，不另建同名支持记录。

### 检查问题与判断依据

应检查计划、执行结果和最终回复是否清楚区分，用户能否核对文件来源与状态，以及风险说明是否对应真实能力边界。还需检查产品如何解释人工决定、模型建议和系统执行之间的责任，以及数据发送和保留的范围。判断依据既要有可见记录，也要有用户能否正确理解这些记录的证据；后者不能由技术日志的存在代替。

### dsh 当前表现

计划、执行轨迹、文件预览和会话记录为用户核对过程提供了基础。但当前文件卡片反映的是可变源文件，根会话空闲也不等于业务验收；若上层产品将它们呈现为固定交付版本或任务成功，就会形成超出实际机制的期待。现有资料能帮助研究者识别这些差异，尚不能确认普通用户在界面中是否获得了充分说明。

数据方面，会话日志、显式反馈、包清单及 Desktop 交互采集各有开关和行为，不能统称为一个遥测选项。翻译扩展还可能向所选外部服务发送展开的内容。公开说明与可见设置是判断透明度的依据，但没有本项目用户理解测试，也没有实际网络记录，无法确认用户对数据去向和重新启用后的补传有何理解。

**2026-10-19增量判断（alpha.3→rc.2）：**已发送消息的凭据遮罩是显示层能力，不能承诺原始消息、日志或模型出站已脱敏。启用新搜索后的用户提示片段出站、Fetch 缺少目标状态与最终地址，应向使用者说明。信任体验有局部改善，内容治理与真实故障体验仍待评。[Web 遮罩配置](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/bundle/web-app/cordis.patch.yml)、[Search／Fetch 固定说明](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/web/web-deepseek-api/README.zh.md)

**2026-10-26增量判断（rc.3）：**用户应知道新会话可能复用旧装配、模型列表可能动态变化；Desktop交互事件不含提示词回复字段声明，普通Web不装配采集。可解释性与开关实际效果仍待评。[空白会话迁移指南](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/docs/upgrade-guide/v0.2.1-rc.2/new-session-blank-reuse/guide.zh.md)、[API Key 动态目录](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/llm/llm-deepseek-api-key/README.md)、[Desktop 事件边界](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/client/product-analytics/README.zh.md)

**2026-11-02增量（0.2.2-alpha.2，静态）：**HTTP旧注释与实现冲突，Ralph／search的release分类与实验清单冲突；保留冲突而非提高成熟度。rc.5仅思考展示，不能推广为alpha线安全变化。[URL 策略](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/web/web-fetch-http/src/policy.ts)、[实验标记清单](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/util/official-bundles/src/plugin-manager.ts) 结论保持验证／观察，未测运行成熟度。[版本证据](releases/v0.2.2-alpha.2.md)。

**2026-11-30版本补充（0.2.3-alpha.3）：**发送结果区分confirmed／failed／uncertain／partial，未知结果需核对再决定后续操作；默认output:none意味着普通回复不会自动发布。语音auto有凭据时优先云端，用户需知悉数据流变化。[IM宿主契约](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im/README.zh.md)、[语音默认迁移](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/docs/upgrade-guide/v0.2.3-alpha.2/voice-input-cloud-default/guide.zh.md)。支持条件按固定版本判断；证据为静态文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-07版本补充（0.2.3-alpha.4）：**恢复报告区分续接失败与继续消息未确认持久化；后者可能已运行。按机器人区分身份改善可解释性，但同来源跨聊天可见性、远端主机标识和未知副作用仍需用户可理解的提示。[续跑契约](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/session-auto-resume/README.zh.md)、[IM规则契约](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/im/README.zh.md)、[工具环境](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/tool-environment/README.zh.md)。支持条件限于固定版本；证据为文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-14增量（0.3.0-alpha.1／rc.1）：**默认导入和账号导出提高可发现性，同时要求说明一次性、重复与取消边界；实验Rewind退出须向依赖方明确旧记录可读与操作入口移除的区别。版本名进入0.3.0或next渠道不提高安全／稳定性评级。[默认导入迁移](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/docs/upgrade-guide/v0.2.3-alpha.4/deepseek-chat-import-bundle-retired/guide.zh.md)。 支持条件如上，新增证据为静态文档／定向源码，成熟度待运行验证。

### 版本与插件证据

本维度交叉引用[计划 CAP-CTL-01](#cap-ctl-01)、[交付 CAP-FILE-02](#cap-file-02)、[批准 CAP-CTL-03](#cap-ctl-03)与[观察 CAP-OBS-01](#cap-obs-01)。默认外发的已核事实集中在[F-01](FINDINGS.md#f-01--默认-session-log-外发需要独立治理)，Desktop 与翻译的差异见[插件数据通道](PLUGINS.md#data-channels)；不以滚动文档替代本版本证据。

**2026-11-09版本补充（alpha.3／rc.1）：**applyPatch默认值的迁移指南与源码／归档冲突，以及Ralph／search实验标记冲突必须向读者可见。回执、工具返回及配置变更不能直接展示为业务成功或立即生效。关联CAP-EXT-01／CAP-RUN-02；信任成熟度仍待运行证据。 [本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。证据为静态源码／文档与发行样本，未开展运行验证；本段不改变其他版本的默认值。

**2026-11-16版本补充（rc.2／rc.3）：**应向用户解释搜索原问题附带、终端读取范围、归档清理及导入缺失附件。界面卡片或“导入完成”不等于材料、执行历史和验收证据完整。[网页API契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/web/web-deepseek-api/README.zh.md)、[终端契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/experimental/terminal-panel/README.zh.md)、[归档工作树迁移](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/docs/upgrade-guide/v0.2.2-rc.1/archive-worktrees/guide.zh.md)、[历史导入契约](https://github.com/deepseek-ai/deepseek-harness/blob/38a6a5c965aa99ab525161efb7cc5cf1fe62fced/packages/experimental/deepseek-chat-import/README.zh.md)。证据为固定源码／文档与发行抽样，结论保持验证／观察，运行成熟度待评。

**2026-11-23版本补充：**加权进度是Agent记录的解释性信号，不等于验收率；应告知额外报告调用、默认推荐、账号共用与迁移影响。[Timeline契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/timeline/README.zh.md)、[Web配置](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/bundle/web-app/cordis.patch.yml)、[企业微信契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/connector/wecom/README.zh.md)。支持条件按标注版本更新；证据为静态文档／配置／源码，运行成熟度待评，结论保持验证／观察。

### 评测结论与待验证事项

**证据展示有局部基础，用户理解和责任表达待评。** 当前不能由计划、轨迹和安全说明的存在推导信任体验已经成熟。后续应以具体任务核对用户能否正确辨认文件版本、完成状态、批准后果和数据出站；界面是否提供了充分且及时的解释仍是开放问题。文档研究中的边界说明不等于这些说明已全部进入 dsh 产品界面。

<a id="dimension-08"></a>

## 08 产品指标

### 定义与边界

产品指标评测如何判断 Agent 为目标用户完成了有效工作，以及资源投入、人工参与和后续使用之间的关系。它定义业务结果的统计口径；09评估负责验证方法，10可观测性负责提供可追查记录。统计请求或 token 可以解释消耗，不能直接代表成果被接受。

### 检查问题与判断依据

应先确定一次业务委派的计数单位、接受成果的判据，以及取消、部分交付、重复尝试和人工完成如何计入结果。费用需要明确是否包括后代、压缩、标题和重试，避免同一任务被拆成多个看似成功的活动。判断依据是事件定义、统计口径及其与原始任务的关联，不是在本轮虚构指标数值。

### dsh 当前表现

dsh 提供会话用量统计和执行记录，Desktop 另有产品交互采集；这些可以为资源与使用分析提供原始信息。当前证据不足以确认其已经提供统一的业务任务验收、失败恢复质量和人工交接指标，也没有用户接受结果的公开契约可在本项目中复核。

程序返回、子任务结束和用户验收语义不同，意味着接入产品需要自行规定统计单位与结算时点。用量记录也不自动覆盖整项工作费用的预算控制；限制何时停止应在13自主等级判断。本轮既无真实业务样本，也无成本数据，因此不作效率提升、完成率或单位任务成本结论。

**2026-10-26增量判断（rc.3）：**Desktop新增导航位置、模式选择及发送时会话状态等字段，属于产品使用指标，不是业务成功率或验收口径；数仓与看板仍由上层承担。[Desktop 事件边界](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/client/product-analytics/README.zh.md)

**2026-11-30版本补充（0.2.3-alpha.3）：**IM ACK和消息数不能替代任务验收率；语音识别与朗读引入独立计费数据流，SQLite调用统计也不是整项任务预算上限。本期未运行模型或成本测量。[IM宿主契约](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im/README.zh.md)、[语音默认迁移](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/docs/upgrade-guide/v0.2.3-alpha.2/voice-input-cloud-default/guide.zh.md)、[SQLite迁移](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/docs/upgrade-guide/v0.2.3-alpha.2/sqlite-event-rows/guide.zh.md)。支持条件按固定版本判断；证据为静态文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-07版本补充（0.2.3-alpha.4）：**续跑默认恢复并发2只限制恢复操作，后续会话可并行请求模型，新增轮次会重发保留历史；不能作为整项任务费用上限。重建成功、业务完成率和成本尚无本项目运行数据。[续跑契约](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/session-auto-resume/README.zh.md)。支持条件限于固定版本；证据为文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

### 版本与插件证据

主记录为[业务指标 CAP-OBS-03](#cap-obs-03)，依据[用量统计说明][stats]与[产品交互采集说明][telemetry]。交叉引用[完成语义 CAP-RUN-04](#cap-run-04)和[预算边界 CAP-OBS-04](#cap-obs-04)；Desktop 采集与普通 Web 的差异见[插件指南](PLUGINS.md#data-channels)。

**2026-11-16版本补充（rc.2／rc.3）：**PTC按超时计算工具调用总额度，仅限制单程序；无超时时无有限额度。子代理容量也不是金额预算，导入不带原始token用量，业务成本指标仍待评。[PTC额度契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/core/tool-executor-ptc/README.zh.md)、[子代理契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/subagent/subagent/README.zh.md)、[历史导入契约](https://github.com/deepseek-ai/deepseek-harness/blob/38a6a5c965aa99ab525161efb7cc5cf1fe62fced/packages/experimental/deepseek-chat-import/README.zh.md)。证据为固定源码／文档与发行抽样，结论保持验证／观察，运行成熟度待评。

**2026-11-23版本补充：**Timeline报告额外消耗token；rc.5 Messages搜索免按次收费仍按模型token计费。局部进度与调用额度不补齐业务收益和整项预算指标。[Timeline契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/timeline/README.zh.md)、[按模型选择搜索](https://github.com/deepseek-ai/deepseek-harness/blob/9c2670d3bce5275e0d1610272958121af87787bb/docs/upgrade-guide/v0.2.2-rc.4/web-search-deepseek-model-default/guide.zh.md)。支持条件按标注版本更新；证据为静态文档／配置／源码，运行成熟度待评，结论保持验证／观察。

### 评测结论与待验证事项

**资源与交互信号已有依据，业务结果指标成熟度待评。** 后续需确认任务、尝试和成果是否可稳定关联，人工决定及恢复动作怎样纳入统计，以及费用归集能否覆盖整项工作。没有查明统一口径时保持待评，不将其写为不支持，也不把活跃度或调用量替代业务价值。

<a id="dimension-09"></a>

## 09 评估

### 定义与边界

评估维度检查用什么方法验证产品承诺、能力边界和版本变化，强调样本、环境、判据与结果的可复核性。它不等同于08中的运营指标，也不把代码测试数量当作任务质量。对本项目，还必须区分读到上游测试、观察到上游运行结果和亲自完成复验。

### 检查问题与判断依据

应检查验证对象是否覆盖任务输入、工具效果、人工决定和成果验收，并确认失败路径如何进入后续版本比较。每个样本需要说明预期结果、环境条件、判断者和允许的不确定性。文档与源码可以验证契约是否存在；实际完成质量、故障恢复和目标用户表现需要相应运行或使用证据。

### dsh 当前表现

本项目已阅读固定 tag 的测试策略，以及文件交付和恢复相关上游测试。它们为窄能力提供了具体断言，例如文件卡片不提供浏览器下载、导出不包含卡片源文件字节。这些断言帮助限定支持状态，但本轮没有运行，也未把当前上游持续集成结果作为已验证事实。

对业务任务的最终正确性、跨模型压缩质量、真实人工交接、长期任务成本和恢复表现，尚无本项目样本结果。已有版本研究可提出优先验证题目，但不能说明上游已完成同等覆盖的产品评估，更不能据测试文件存在宣称发布质量达到某一等级。

**2026-10-19增量判断（alpha.3→rc.2）：**本轮11个 rc.2 归档 integrity 及20份 YAML静态比较通过，仅提升发行配置的证据覆盖，不增加运行测试数或改变成熟度。[发行抽查范围](PLUGINS.md#发行包核验与版本纪律)

### 版本与插件证据

主记录为[测试资产 CAP-OBS-02](#cap-obs-02)，依据[测试策略][testing]、[文件交付测试][present-test]和[恢复测试][resume-test]。实际发行配置还应对照[插件归档核验](PLUGINS.md#发行包核验与版本纪律)，避免以 tag 上的测试对象直接代表不同发行内容。证据状态不因本次框架重写而升级。

### 评测结论与待验证事项

**契约核验有初步方法与样本，任务效果评估待评。** 后续可围绕完成语义、远程交付、权限入口差异、未知副作用和压缩保真建立验证样本；每项先说明判据与环境，不先填成功率。当前任务仍限静态研究，这些是待验证事项，不代表已经开展安装、测试或模型调用。

<a id="dimension-10"></a>

## 10 可观测性

### 定义与边界

可观测性评测能否从记录解释一次任务如何推进、为何失败，以及哪些动作和决定影响了结果。它负责事实链和诊断粒度；08定义结果如何衡量，09决定怎样验证，07关注用户能否理解。业务权限和日志访问控制则需与04明确连接，不能由有日志自动获得。

### 检查问题与判断依据

应检查会话消息、模型请求、工具调用、子任务、批准、文件与错误能否关联，历史记录与实时状态是否一致，以及不同使用者能够看到哪些内容。导出还需说明范围、敏感信息和源文件是否包含其中。判断依据是事件契约、持久化和导出格式、查询与界面投影；最终回复不是完整执行证据。

### dsh 当前表现

Session 事件、Trajectory 和用量统计提供执行回看基础，深层诊断能力可按组合加入。重建历史应使用持久事件，实时协调通知不能直接替代它们。当前版本对等待、压缩和后台状态显示已有修正，但这不足以证明界面在所有竞态下都准确，或能自动建立跨业务任务的完整关联。

用户可用 `/export` 导出会话日志 ZIP；导出不携带文件卡片所指源文件字节。记录留存与外发又是不同维度：默认会话日志、反馈、包清单和 Desktop 交互采集分别处理，事件可回放并不自动拥有防篡改、组织审计权限或保留期保证。排障视图、业务统计和企业审计需要各自明确范围。

**2026-10-19增量判断（alpha.3→rc.2）：**新 Search／Fetch API 不产生辅助请求事件，工具调用与结果仍进会话记录；只统计辅助模型请求会漏掉这类服务调用。意外退出后的“任务已停止”是官方报告的状态显示修复，未实测。完整审计关联仍待评。[Search／Fetch 固定说明](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/web/web-deepseek-api/README.zh.md)、[alpha.3 发布](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.1-alpha.3)

**2026-10-26增量判断（rc.3）：**模型目录加载／失败有stderr诊断，Desktop交互事件扩大；两者均不自动构成业务审计闭环。来源字段与任务关联、保留政策仍待验证。[API Key 动态目录](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/llm/llm-deepseek-api-key/README.md)、[Desktop 事件边界](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/client/product-analytics/README.zh.md)

**2026-11-02增量（0.2.2-alpha.2，静态）：**统计UI默认未挂载，时间求和不是并行墙钟，仍非业务指标；OAR原生轨迹不进入DSH父Session，不能声称完整子树审计。[统计界面](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/client-ui-stats/README.zh.md)、[OAR 边界](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/subagent-oar/README.zh.md) 结论保持验证／观察，未测运行成熟度。[版本证据](releases/v0.2.2-alpha.2.md)。

**2026-11-30版本补充（0.2.3-alpha.3）：**IM提供待处理和回执状态诊断但没有完整图形处置界面；工作区改动记录默认3秒超时会省略本轮卡片，不能用卡片缺失判断无改动。[IM宿主契约](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im/README.zh.md)、[改动记录迁移](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/docs/upgrade-guide/v0.2.3-alpha.2/workspace-changes-timeout/guide.zh.md)。支持条件按固定版本判断；证据为静态文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-07版本补充（0.2.3-alpha.4）：**续跑报告可保留跨重启状态，但“已继续”不代表flush确认或任务完成；Session Log目标资格收窄与独立OpenTelemetry上报需分别记录。[续跑契约](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/session-auto-resume/README.zh.md)、[日志目标条件](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/session/session-log-deepseek/README.zh.md)。支持条件限于固定版本；证据为文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-14增量（0.3.0-alpha.1／rc.1）：**状态归SessionData，投影保留视图；批量日志通知以末尾watermark的一帧表达，帧数不能等同事件数。第三方dsh-context兼容记录不视为官方可观测能力或本项目运行验证。[状态迁移](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/docs/upgrade-guide/v0.2.3-alpha.4/session-state-map/guide.zh.md)、[投影通知](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/docs/upgrade-guide/v0.2.3-alpha.4/session-projection-publication/guide.zh.md)。 支持条件如上，新增证据为静态文档／定向源码，成熟度待运行验证。

### 版本与插件证据

主记录为[执行观察 CAP-OBS-01](#cap-obs-01)和[日志导出 CAP-FILE-04](#cap-file-04)。依据[生命周期][lifecycle]、[统计][stats]、[导出实现][zip]与[交付测试][present-test]。当前状态显示变化见[版本分析](releases/v0.2.1-alpha.2.md)，外发通道条件保留在[F-01](FINDINGS.md#f-01--默认-session-log-外发需要独立治理)和[插件指南](PLUGINS.md#data-channels)。

**2026-11-09版本补充（alpha.3／rc.1）：**Session投影帧改为一次提交事件携带changes数组，直接Remote消费者必须迁移。自动化保留有界投递历史，不是完整执行或永久审计；工具部分效果需关联Review。关联CAP-OBS-01。 [本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。证据为静态源码／文档与发行样本，未开展运行验证；本段不改变其他版本的默认值。

**2026-11-16版本补充（rc.2／rc.3）：**导入转换部分工具状态且不含原始用量，不能作为原系统完整执行审计；MCP状态与探测能帮助局部诊断，但无OAuth身份流程，组织审计仍需上层补充。[历史导入契约](https://github.com/deepseek-ai/deepseek-harness/blob/38a6a5c965aa99ab525161efb7cc5cf1fe62fced/packages/experimental/deepseek-chat-import/README.zh.md)、[MCP管理器](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/mcp/mcp-manager/README.zh.md)。证据为固定源码／文档与发行抽样，结论保持验证／观察，运行成熟度待评。

**2026-11-23版本补充：**Timeline将任务／报告／讨论写入日志并重开投影；它增加可见记录，不能视作外部执行审计完整性。list_agents容量字段是观察，不预留资源。[Timeline契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/timeline/README.zh.md)、[子代理控制接口](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/subagent/tool-subagent-control/README.zh.md)。支持条件按标注版本更新；证据为静态文档／配置／源码，运行成熟度待评，结论保持验证／观察。

### 评测结论与待验证事项

**执行记录与查询有局部成熟表现，跨角色业务追踪待评。** 后续应核对用户视图、原始事件、后代和成本是否对应同一任务，导出如何选择后代与附件，以及敏感记录的访问和保留责任。不能把记录完整性、审计合规和界面可理解性合并为一个“有 trace”的结论。

<a id="recovery"></a>
<a id="dimension-11"></a>

## 11 可靠性

### 定义与边界

可靠性评测故障发生后，系统能否保存已知事实、控制重复副作用，并让工作安全地继续或交由人处理。它关注失败路径与恢复正确性，区别于06的常态过程管理和05的材料承载。自动重试数量、会话可重开或历史修复次数都不能单独代表可靠性。

### 检查问题与判断依据

应检查请求未发出、动作已发生但回执丢失、存储未完成和运行进程退出时，系统如何判断结果。还需明确哪些动作可重做，哪些必须先查询外部状态，以及何时需要交接。判断依据是故障状态的表达、持久记录和具体工具契约；只有实际验证才能确认恢复时延和重复抑制效果。

### dsh 当前表现

dsh 的持久会话与修复处理区分未启动和结果未知，帮助续接时保留不确定性。会话恢复不负责撤销外部事务，也不保证外部动作只执行一次。对可能已经生效的操作，接入产品或操作者需要核对外部系统，再决定重试、补偿或人工处理。

取消采用协作机制，超时返回不等于底层资源完全释放；硬中断发生在结算前时，部分流记录可能尚未持久化。提醒的两处独立写入和 Team 消息接纳也有各自的重复与交付边界，不能统称为可靠工作流。本轮仅复用这些已确认契约，没有故障注入或重启试验。

**2026-10-19增量判断（alpha.3→rc.2）：**SDK resume 对缺失、不可读、不兼容、占用会话失败且不创建替代，不恢复 Shell／浏览器等外部进程。新网页 API 无自动重试或提供者回退，Fetch 的 HTTP 200 不能当作目标页面真实状态。恢复入口更明确，实际恢复成功率与业务重试安全性仍待验证。[SDK 恢复契约](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/sdk/client/README.zh.md)、[Search／Fetch 固定说明](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/web/web-deepseek-api/README.zh.md)

**2026-10-26增量判断（rc.3）：**空白Session复用可保留创建时preset装配，不保证最新定义；目录失败保留旧列表或回退内置也不保证推理可用。应分别验证配置迁移和失败回退，不以UI修复提升可靠性等级。[空白会话迁移指南](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/docs/upgrade-guide/v0.2.1-rc.2/new-session-blank-reuse/guide.zh.md)、[API Key 动态目录](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/llm/llm-deepseek-api-key/README.md)

**2026-11-02增量（0.2.2-alpha.2，静态）：**插件更新回退为尽力恢复，取消不回滚；官方报告sdk-minimal先保存恢复记录、失败停止，尚无运行证据。SSH协议2→3需client/helper/worker成套升级。[插件生命周期](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/boot/plugin-manager/README.md)、[取消分类](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/docs/upgrade-guide/v0.2.1-rc.3/ptc-caller-cancellation/guide.zh.md)、[SSH 协议](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/ssh/ssh/src/protocol.ts)、[helper 握手](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/ssh/ssh/src/helper.ts) 结论保持验证／观察，未测运行成熟度。[版本证据](releases/v0.2.2-alpha.2.md)。

**2026-11-30版本补充（0.2.3-alpha.3）：**持久化ACK、稳定幂等标识和会话日志核对只支持分阶段可靠性判断，不证明端到端恰好一次。单进程存储、有限保留、不确定发送与SQLite回退都需故障验证。[IM宿主契约](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im/README.zh.md)、[SQLite迁移](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/docs/upgrade-guide/v0.2.3-alpha.2/sqlite-event-rows/guide.zh.md)。支持条件按固定版本判断；证据为静态文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-07版本补充（0.2.3-alpha.4）：**续跑和IM持久投递只是分阶段恢复机制，均不保证外部动作恰好一次。PTC由状态丢失事件触发重建提醒，SSH新旧协议共路径拒绝，仍需故障与回退验证。[续跑契约](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/session-auto-resume/README.zh.md)、[PTC重置提醒](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tool-registry-ptc/src/ptc.ts)、[协议迁移](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/docs/upgrade-guide/v0.2.3-alpha.3/environment-protocol-1/guide.zh.md)。支持条件限于固定版本；证据为文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-14增量（0.3.0-alpha.1／rc.1）：**IM增加半开／未确认心跳重连，仍不保证完整历史补齐或端到端恰好一次。SessionData绑定的服务卸载后不能由新服务自动接管，需重新打开；热重载与恢复失败路径须单独验证。[飞书存活检测](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/vendor/im/adapter-lark/src/ws.ts)、[服务生命周期](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/docs/upgrade-guide/v0.2.3-alpha.4/session-data-service-binding/guide.zh.md)。 支持条件如上，新增证据为静态文档／定向源码，成熟度待运行验证。

### 版本与插件证据

主记录为[恢复 CAP-RUN-03](#cap-run-03)，依据[修复源码][repair]和[执行故障说明][loop]。交叉引用[取消 CAP-CTL-02](#cap-ctl-02)、[提醒 CAP-RUN-02](#cap-run-02)及[协作消息 CAP-COL-02](#cap-col-02)。alpha.2 的超时修复、Team 消息机制变化见[当前增量](releases/v0.2.1-alpha.2.md)与[F-03](FINDINGS.md#f-03--team-简化了消息链路也改变了交付承诺)。

**2026-11-09版本补充（alpha.3／rc.1）：**自动化的Session flush与任务确认独立，故障可能重复；apply_patch预检与提交分开，提交失败不回滚。SDK等待超时不停止运行时。可靠性需在明确版本与副作用下验证，不能由修复数量推断。关联CAP-RUN-03／CAP-RUN-02。 [本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。证据为静态源码／文档与发行样本，未开展运行验证；本段不改变其他版本的默认值。

**2026-11-16版本补充（rc.2／rc.3）：**子代理新catalog要求共享存储的进程同步升级；归档清理和导入部分写入要求独立对账。发行说明的Windows更新修复尚未运行验证，19个发行样本不能证明恢复可靠性。[名称与持久格式迁移](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/docs/upgrade-guide/v0.2.2-alpha.3/subagent-names/guide.zh.md)、[归档工作树迁移](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/docs/upgrade-guide/v0.2.2-rc.1/archive-worktrees/guide.zh.md)、[历史导入契约](https://github.com/deepseek-ai/deepseek-harness/blob/38a6a5c965aa99ab525161efb7cc5cf1fe62fced/packages/experimental/deepseek-chat-import/README.zh.md)。证据为固定源码／文档与发行抽样，结论保持验证／观察，运行成熟度待评。

**2026-11-23版本补充：**SQLite持久化迁移、PTC停止／清理和工作目录恢复均需独立验证；alpha.2提高宿主Node要求，打包二进制只记录官方说明未运行验证。[SQLite会话持久化](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/session/session-persistence-sqlite/README.zh.md)、[Node PTC契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/ptc-runtime/ptc-runtime-node/README.zh.md)、[目录工具迁移](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/docs/upgrade-guide/v0.2.2-rc.3/working-directory-tool-removed/guide.zh.md)、[Node迁移说明](https://github.com/deepseek-ai/deepseek-harness/blob/4b399c39a6d1479cd84ca591b4d7c88e24d38a96/docs/upgrade-guide/v0.2.3-alpha.1/node-24-22-3/guide.zh.md)。支持条件按标注版本更新；证据为静态文档／配置／源码，运行成熟度待评，结论保持验证／观察。

### 评测结论与待验证事项

**恢复语义有局部设计，故障安全效果待评。** 保留“结果未知”是可以借鉴的机制，但真实任务是否能恢复、是否会重复外部动作、如何保留部分成果均需按工具验证。优先明确外部对账与重试责任，再评估目标环境下的取消、重启和持久化失败。没有统一回滚证据时，不承诺所有动作可撤销。

<a id="resources"></a>
<a id="collaboration"></a>
<a id="extensions"></a>
<a id="operations"></a>
<a id="dimension-12"></a>

## 12 平台能力

### 定义与边界

平台能力评测执行、连接、配置与治理能否被多个 Agent 和任务复用，并明确运行框架与上层平台的分工。它不以插件数量或 Agent 数量衡量成熟度。部署入口只是其中一部分；组织身份归04、结果衡量归08、可托付范围归13，相关实现可作为本维度的共用依赖。

### 检查问题与判断依据

应检查共用能力如何组合和版本化、跨任务变更会影响谁、外部系统需要哪些认证，以及发布和退出时由谁负责。共享接口还需说明后端能力差异和故障语义，避免表面统一。判断依据是入口组合、插件配置、模型和连接器契约、实际发行内容，以及明确的组织生命周期边界。

### dsh 当前表现

dsh 可通过插件组合执行循环、模型、工具、持久化和界面，提供多种交互及程序入口。外部工具连接与模型适配需要具体配置，组件加载不代表已有可用服务；MCP 支持工具与资源，但不支持提示词模板。DeepSeek 当前使用 Messages 协议，其他模型的能力需按端点确认。内置与外部子代理的覆盖项不同，实验 Team 也不能代替可靠消息系统。

入口组合影响实际授权和工具范围，部分全局工具可跨会话模式生效，宿主插件不受工作区文件沙箱约束。Web 支持本地及受控远程访问，但组织登录、租户隔离、Agent 发布审批和下线没有完整交付证据。当前共享运行机制较清楚，业务用户管理、验收、预算与企业运维仍需上层平台承担或继续核实。

| 能力责任 | 当前 dsh 依据 | 仍需明确的承担方 |
|---|---|---|
| 执行与扩展组合 | 插件、会话入口、模型及工具服务 | 具体业务配置与插件信任由接入方确定 |
| 多 Agent 协作 | 子代理接口、实验 Team 任务和消息 | 分工验收、消息重试和冲突处理需明确责任 |
| 远程服务入口 | 浏览器认证、监听与 TLS／代理配置 | 证书运维、组织身份和多用户隔离需单独提供 |
| 企业生命周期 | 未确认完整注册、评估、发布与下线契约 | 当前为上层平台需求，不能假定 harness 已交付 |

**2026-10-19增量判断（alpha.3→rc.2）：**alpha.4 起兼容声明优先 `engines.dsh`；自定义市场随包关闭，无官方索引，Creator 发现只读，安装权限独立。rc.2 新网页提供者需配置且依赖外部 API，默认仍旧搜索／HTTP；此处与模型路由分开评估。pi-ai manifest 为 `^1.1.0`，Azure 旧名称需迁移。扩展机制更丰富，索引信任、外部服务和组织治理仍待验证。[兼容判断源码](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/boot/app-boot/src/plugin-compatibility.ts)、[自定义市场](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/boot/plugin-market/README.zh.md)、[Search／Fetch 固定说明](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/web/web-deepseek-api/README.zh.md)、[pi-ai manifest](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/llm/llm-pi-ai/package.json)

**2026-10-26增量判断（rc.3）：**官方API Key目录按端点、凭据和自定义目录条件动态加载，最低客户端版本参与准入；Web新增默认草稿入口，可选关闭组合仍12项且preset未变。固定版本还需记录目录／装配条件，支持与成熟度仍分开判断。[API Key 动态目录](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/llm/llm-deepseek-api-key/README.md)、[模型准入源码](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/llm/llm-deepseek/src/listed-catalog.ts)、[Web 默认组合](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/bundle/web-app/cordis.patch.yml)

**2026-11-02增量（0.2.2-alpha.2，静态）：**OPTIONAL16项，Forge和推荐为官方可选关闭，OAR不在OPTIONAL／ON_DEMAND；Node24.9、执行器与异步投影迁移增加接入约束，RC支线单独评估。[官方供给清单](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/util/official-bundles/src/bundles.ts)、[执行器迁移](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/docs/upgrade-guide/v0.2.1-rc.2/tool-executor-plugins/guide.zh.md)、[投影句柄迁移](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/docs/upgrade-guide/v0.2.1-rc.2/session-projection-handles/guide.zh.md) 结论保持验证／观察，未测运行成熟度。[版本证据](releases/v0.2.2-alpha.2.md)。

**2026-11-30版本补充（0.2.3-alpha.3）：**普通SDK增检查和MCP装配，sdk-minimal不变；工具根注册表、React 19及document_*要求集成迁移。实验执行环境使用其自身权限，不自动继承Session沙箱。供给清单20个随附关闭、2个按需子代理、7个单独安装连接器；IM另行安装。[SDK配置](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/bundle/sdk-app/cordis.patch.yml)、[注册表迁移](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/docs/upgrade-guide/v0.2.3-alpha.2/tool-registry-roots/guide.zh.md)、[供给清单](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/util/official-bundles/src/bundles.ts)。支持条件按固定版本判断；证据为静态文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-07版本补充（0.2.3-alpha.4）：**随附关闭清单22项，另装IM引入按机器人动态适配器；SessionStore／SessionData、Cordis事件错误和环境协议影响插件兼容。Environment清单与README入口说明不同，GUI卡片可用性待验证。[Session服务迁移](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/docs/upgrade-guide/v0.2.3-alpha.3/session-store-package/guide.zh.md)、[供给目录](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/util/official-bundles/src/bundles.ts)。支持条件限于固定版本；证据为文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-14增量（0.3.0-alpha.1／rc.1）：**自定义集成迁移到ctx.agents及AgentHandle所有权；旧声明式agents配置被拒绝，但ctx.agentLoop.create仍保留。随附可选清单21项，IM和Rewind的另装角色分别判断；rc.1删除Rewind，SDK预设须显式选用。[Agent创建迁移](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/docs/upgrade-guide/v0.2.3-alpha.4/agent-creation-registry/guide.zh.md)、[官方供给](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/util/official-bundles/src/bundles.ts)。 支持条件如上，新增证据为静态文档／定向源码，成熟度待运行验证。

### 版本与插件证据

主记录包括[扩展 CAP-EXT-01](#cap-ext-01)、[MCP CAP-EXT-03](#cap-ext-03)、[模型 CAP-MOD-01](#cap-mod-01)与[CAP-MOD-02](#cap-mod-02)、[部署 CAP-DEP-01](#cap-dep-01)与[治理 CAP-DEP-02](#cap-dep-02)、[子代理 CAP-COL-01](#cap-col-01)与[Team CAP-COL-02](#cap-col-02)。依据[插件管理][plugin-manager]、[入口配置][profile]及[远程部署指南][public-deploy]。随附关闭、按需安装、版本演进与归档差异统一在[PLUGINS](PLUGINS.md)维护，不在本页复制包清单。

**2026-11-09版本补充（alpha.3／rc.1）：**SDK插件管理启用但变更需重启；Loader／Include持久化和投影帧需迁移，15项随附可选与3项按需分别登记。Node≥24.9和条件工具／执行器拆分已在alpha.2，不重复算新能力。组织身份、租户治理及完整发行闭包仍待评。关联CAP-EXT-01／CAP-DEP-01。 [本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。证据为静态源码／文档与发行样本，未开展运行验证；本段不改变其他版本的默认值。

**2026-11-16版本补充（rc.2／rc.3）：**Team进入基础装配但模式仍默认关闭；Web新增MCP管理器，Office与可选终端依赖具体宿主。rc.3增加可选导入，LiveShare依赖另部署服务；供给数量与平台治理成熟度分开。[Team契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/team/agent-team/README.zh.md)、[MCP管理器](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/mcp/mcp-manager/README.zh.md)、[Office工具迁移](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/docs/upgrade-guide/v0.2.2-alpha.3/office-operation-tools/guide.zh.md)、[终端契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/experimental/terminal-panel/README.zh.md)、[LiveShare边界](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/experimental/liveshare/README.zh.md)、[rc.3供给目录](https://github.com/deepseek-ai/deepseek-harness/blob/38a6a5c965aa99ab525161efb7cc5cf1fe62fced/packages/util/official-bundles/src/bundles.ts)。证据为固定源码／文档与发行抽样，结论保持验证／观察，运行成熟度待评。

**2026-11-23版本补充：**官方连接器分为托管MCP与宿主CLI，需另行安装授权；MCP新增OAuth更新上期版本限制。Git索引扩大来源接入，不提供企业发布治理保证。[官方连接器分组](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/connector/README.zh.md)、[MCP管理器](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/mcp/mcp-manager/README.zh.md)、[插件索引契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/boot/plugin-market/README.zh.md)。支持条件按标注版本更新；证据为静态文档／配置／源码，运行成熟度待评，结论保持验证／观察。

Web远程配对改善同一Host访问，不能当组织身份／租户隔离；可选Forge的GitLab操作使用宿主账号，需独立核对外部写授权。[远程登录与配对](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/client/remote-connection/README.zh.md)、[Forge GitLab提供方](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/forge-gitlab/README.zh.md)。均未实测。

### 评测结论与待验证事项

**共享运行机制有局部成熟表现，企业平台成熟度待评。** 当前适合借鉴可组合执行与能力服务，不将本地插件管理解释为完整组织治理。后续需核对目标入口的实际工具、权限和依赖，连接器故障与模型兼容，及配置升级对运行任务的影响。已发现的发行文字差异和历史包缺口保留为证据限制，不据此泛化为供应链故障。

<a id="dimension-13"></a>

## 13 自主等级

### 定义与边界

自主等级评测某类任务可以在多大范围内持续委派，以及何时必须缩小范围、停止或交由人决定。判断建立在任务风险、动作可逆性、实际权限和恢复证据之上，不按模型能力、运行轮数或是否全自动划等级。相同 Agent 在不同任务上可以具有不同委派边界。

### 检查问题与判断依据

应检查自动继续的授权从何而来、何时失效，资源耗尽和风险变化时如何停止，以及停止之后谁能理解并接手。更宽权限与更多执行轮数必须有相应证据支撑，不能反过来作为成熟度证明。判断依据组合02控制、03人类节点、04权限和11恢复的结果，而不是新增一套固定审批流程。

### dsh 当前表现

Goal 支持在同一会话持续推进，恢复或分叉后不会自动重新启用续行。这提供了显式恢复委派的机制，但轮数上限不等于金额或时间限制。主循环、子代理、压缩、标题、重试和自动评审都可能增加消耗；当前尚未确认统一的整项任务费用上限、预算耗尽状态和取消已发请求的费用处理。

计划、审批和权限预设可用于组合不同委派方式，但 Full access、自动评审或长期目标开启都不能单独证明某类任务适合更高自主。对于外部副作用不明、无法撤销或缺少验收条件的工作，当前静态资料不足以支撑扩大委派范围。以下只是评测时应补的证据，不是 dsh 已实现的等级体系或本项目的运行建议。

| 任务特征 | 判断委派边界需要补齐的证据 |
|---|---|
| 结果可重做、主要读取材料 | 数据授权、来源正确性、停止与结果核对方式 |
| 修改工作区且成果需验收 | 写入范围、变更前后内容、可保留版本与人工验收 |
| 改变外部状态或难以撤销 | 动作批准、结果对账、未知状态处理及责任人 |

**2026-10-19增量判断（alpha.3→rc.2）：**恢复持久会话和 PTC 跨调用内存不代表无人值守授权延续；新直接网页 API 虽无辅助模型 token，结果上下文和独立服务仍有成本。没有证据提高整项任务预算与自主成熟度。[SDK 恢复契约](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/sdk/client/README.zh.md)、[PTC 内存模式契约](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/ptc-runtime/ptc-runtime-node/README.zh.md)、[Search／Fetch 固定说明](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/web/web-deepseek-api/README.zh.md)

**2026-11-02增量（0.2.2-alpha.2，静态）：**外部CLI原生权限、取消副作用及网络范围需独立约束；更多扩展和推荐不提高可托付等级，仍需上层预算、授权与对账。[OAR 边界](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/subagent-oar/README.zh.md)、[HTTP Fetch 契约](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/web/web-fetch-http/README.zh.md) 结论保持验证／观察，未测运行成熟度。[版本证据](releases/v0.2.2-alpha.2.md)。

**2026-11-30版本补充（0.2.3-alpha.3）：**可从聊天触发和提交观测不等于自主经营业务。默认共享IM会话仍依赖部署授权、人工处理不确定结果及独立验收；本期不提升自主成熟度判断。[IM宿主契约](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im/README.zh.md)、[观测投递契约](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/schedule/schedule/README.zh.md)。支持条件按固定版本判断；证据为静态文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

**2026-12-07版本补充（0.2.3-alpha.4）：**重启自动新开轮次不提升统一自主等级。应按业务风险选择人工续接、权限和对账责任；恢复并发不限制之后任务执行，也不提供统一预算与验收治理。[续跑契约](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/session-auto-resume/README.zh.md)。支持条件限于固定版本；证据为文档／配置及定向源码，运行成熟度待评，结论保持验证／观察。

### 版本与插件证据

主记录为[持续目标 CAP-RUN-01](#cap-run-01)和[任务预算 CAP-OBS-04](#cap-obs-04)，依据[Goal 契约][goal]、[压缩][compaction]与[统计][stats]。交叉引用[批准 CAP-CTL-03](#cap-ctl-03)和[恢复 CAP-RUN-03](#cap-run-03)；自动评审限制见[插件说明](PLUGINS.md#review)，不得从可选开关推导授权范围已经经过验证。

**2026-11-09版本补充（alpha.3／rc.1）：**Host自动化和SDK人工节点扩大组合能力；没有任务级授权、投递去重或验收成功率新证据，故不提高无人值守采用等级。默认文件新鲜度防护减少，需按目标风险显式配置与验证。交叉引用04、06、11维，维持借鉴／验证／观察结论。 [本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。证据为静态源码／文档与发行样本，未开展运行验证；本段不改变其他版本的默认值。

**2026-11-16版本补充（rc.2／rc.3）：**更易开启协作不扩大默认委派授权。PTC额度只控制局部程序，已完成效果不回滚；任务总费用、成果验收与受信共享的责任仍由上层明确。[Team契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/team/agent-team/README.zh.md)、[PTC额度契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/core/tool-executor-ptc/README.zh.md)、[LiveShare边界](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/experimental/liveshare/README.zh.md)。证据为固定源码／文档与发行抽样，结论保持验证／观察，运行成熟度待评。

**2026-11-23版本补充：**Timeline进度、内存保留和更多外部工具不构成自主等级提升证据；跨会话动作、共享账号及额外模型调用仍需明确授权范围。[Timeline契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/timeline/README.zh.md)、[Node PTC契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/ptc-runtime/ptc-runtime-node/README.zh.md)、[企业微信契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/connector/wecom/README.zh.md)、[Web配置](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/bundle/web-app/cordis.patch.yml)。支持条件按标注版本更新；证据为静态文档／配置／源码，运行成熟度待评，结论保持验证／观察。

### 评测结论与待验证事项

**持续委派有局部机制，按任务风险分级的成熟度待评。** 当前不给 dsh 一个统一自主等级，也不把全自动设为目标。下一步需为明确任务约定权限、费用与停止条件，并取得相应恢复和验收证据；在此之前维持借鉴、验证、观察的研究姿态。业务预算所有者、超额处理及风险变化后的责任交接仍是待确认项。

<a id="evidence-index"></a>

## 现有36项能力ID证据索引

这里是逐项支持状态的唯一维护位置。每项标注一个主归属维度，章节间的交叉引用不形成第二份记录；主归属是研究分类，不代表实现只能影响该维度。无单列更新的条目沿用 alpha.2 与2026-10-13核查日期；受影响条目分别保留2026-10-19／2026-10-26增量记录。

36项的状态为支持15项、部分15项、不支持2项、待确认4项；证据为仅文档18项、已读源码13项、已有上游测试但未运行5项、我们实测0项。它们是覆盖范围，不是成熟度评分。“不支持”仅用于有明确否定依据的窄能力；对完整产品目标的证据不足仍写待评。维度结论在对应章节维护，不把能力状态提升为运行效果结论。

<a id="cap-in-01"></a>

### CAP-IN-01 · 从工作区会话输入任务与附件

主归属：[01 任务入口](#dimension-01)。支持状态：**支持**；证据：**已读源码**；实现归属：默认插件。

条件为Web；文件上传插件与会话 UI。支持输入和文件保存，不证明模型能理解每一种上传格式。

依据：[Web 组合配置][web]、[使用指南][web-guide]。后续核验：各文件类型的读取工具和大小限制是否与界面提示一致？
**更新：2026-10-19，rc.2／`687f282e8625c6b8d11ff58211a90524be2e4317`。** Web Minimal 新增图片读取／压缩条件，模型图片支持仍另核；[Web Minimal 配置](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/bundle/web-app/presets/minimal.patch.yml)。

**更新：2026-10-26，rc.3／`1f81c047fc48fa190a683e469daa699857e9afe8`。** Web／Desktop新会话复用首个未开始、未归档的空白Session；Creator入口保留草稿引用附件并追加请求，不自动发送。[空白会话迁移指南](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/docs/upgrade-guide/v0.2.1-rc.2/new-session-blank-reuse/guide.zh.md)、[更多菜单与草稿](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/client/ui-entry-customization/README.zh.md)。既有支持状态和主归属不变，未增加运行验证。

**更新：2026-11-02，0.2.2-alpha.2／`f3803c96974ad4a94195fb97e5c637e9c2a3afe3`。** Host接收确认、草稿保留及图片上传时机变化仅按官方说明记录；传输不等于内容理解。 支持状态与主归属不变，限制仅作用于标注路径；无运行验证。[本周报告](releases/v0.2.2-alpha.2.md)。


**更新：2026-11-16，0.2.2-rc.2／rc.3。**rc.3新增可选owner-only历史导入，不构成实时输入通道。[历史导入契约](https://github.com/deepseek-ai/deepseek-harness/blob/38a6a5c965aa99ab525161efb7cc5cf1fe62fced/packages/experimental/deepseek-chat-import/README.zh.md)。主归属与既有支持分类不变；新增条件为静态证据，运行成熟度待评。


<a id="cap-in-02"></a>


**更新：2026-12-14，0.3.0-alpha.1／rc.1。**Web／Desktop默认提供DeepSeek历史导入，新增账号导出路径，仍限定owner且为一次性导入。[固定导入契约](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/packages/account/deepseek-chat-import/README.zh.md)。 支持分类及唯一主归属保留；本期不增加运行成熟度结论。[本期报告](releases/v0.3.0-rc.1.md)。

### CAP-IN-02 · 程序调用与事件订阅

主归属：[01 任务入口](#dimension-01)。支持状态：**支持**；证据：**已读源码**；实现归属：默认插件。

条件为Headless／TypeScript、Python SDK；相应 profile。不同入口的交互、默认工具和权限不同；调用返回不自动表示业务成功。

依据：[SDK 契约][sdk]、[等待实现][sdk-wait]、[SDK Minimal 配置][sdk-minimal]。后续核验：逐项补齐 SDK、Headless 与 ACP 的交互及权限差异。
**更新：2026-10-19，rc.2／`687f282e8625c6b8d11ff58211a90524be2e4317`。** TypeScript `resumeSession`／Python `resume_session` 恢复原持久会话，需沿用 home 和工作区；不发送新输入、不恢复外部进程。[SDK 恢复契约](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/sdk/client/README.zh.md)、[Python 恢复入口](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/python/sdk/src/deepseek_harness/api.py)。

**更新：2026-11-09，0.2.2-alpha.3／rc.1。** 完整SDK新增原生命令路由和客户端审批；普通输入与命令完成通知分开。插件管理在sdk-app启用、配置变更重启生效，sdk-minimal本周配置无差异。下一步核对命令失败、处理器缺失、断连与重启边界。 [固定版本证据](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/sdk/client/src/api.ts)、[本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。支持状态和唯一主归属保持，未运行验证。


**更新：2026-11-16，0.2.2-rc.2／rc.3。**rc.2 Session.append支持批量元组，包装器需适配；恢复子代理应从根会话进入。[Session.append迁移](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/docs/upgrade-guide/v0.2.2-rc.1/session-append-overloads/guide.zh.md)、[子代理契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/subagent/subagent/README.zh.md)。主归属与既有支持分类不变；新增条件为静态证据，运行成熟度待评。


**更新：2026-11-23，rc.4／rc.5及0.2.3-alpha.1／alpha.2。**SDK恢复可显式覆盖permissionMode，省略保持历史权限，已有提醒恢复等情况拒绝覆盖；[SDK恢复权限契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/sdk/server/README.zh.md)。接口迁移需核对子代理返回、分叉来源及提示时区，不能视作运行恢复保证。[子代理控制接口](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/subagent/tool-subagent-control/README.zh.md)。主归属与既有支持分类保留，新增条件的运行成熟度待评。


<a id="cap-in-03"></a>


**更新：2026-12-14，0.3.0-alpha.1／rc.1。**自定义集成迁移到ctx.agents及AgentHandle所有权；旧声明式agents配置被拒绝，但ctx.agentLoop.create仍保留。[SDK预设条件](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/packages/bundle/sdk-preset/README.zh.md)。 支持分类及唯一主归属保留；本期不增加运行成熟度结论。[本期报告](releases/v0.3.0-rc.1.md)。

### CAP-IN-03 · 官方 IM 会话与附件入口

主归属：[01 任务入口](#dimension-01)。支持状态：**部分**；证据：**已读源码**；实现归属：官方可选／外部平台；运行成熟度：**待评**。

alpha.3历史版本新增另行安装的实验IM组合，使用静态适配器和显式sources／默认分发。alpha.4已改按机器人及来源管理，详见本条最新补充；同来源多聊天仍不提供聊天隔离，无分派时接纳只入库，不代表触发任务。[IM装配](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im-bundle/cordis.patch.yml)、[IM宿主契约](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im/README.zh.md)、[接收源码](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im/src/intake.ts)。

历史范围：截至alpha.2未确认运行入站，企业微信CLI操作并未使本条升级；本期新增IM证据改变飞书/Lark入口判断，仍未确认企业微信、个人微信或Slack入站。本期没有真实平台测试，后续核对授权、附件可用性、跨聊天可见性及业务回执。

**更新：2026-12-07，0.2.3-alpha.4。**IM组合现由飞书/Lark与QQ平台注册、按机器人管理；无dispatch不触发Agent，每来源可共享多个聊天。alpha.3的静态QQ默认关闭与全局分发只保留为历史条件。Telegram需另行装配，不是当前机器人页平台；企业微信入站仍未确认。[IM组合](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/im-bundle/README.zh.md)、[IM规则契约](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/im/README.zh.md)。支持分类和唯一主归属保留，新增条件为静态证据，运行成熟度待评。


<a id="cap-in-04"></a>


**更新：2026-12-14，0.3.0-alpha.1／rc.1。**IM增加半开／未确认心跳重连，仍不保证完整历史补齐或端到端恰好一次。[IM组合](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/experimental/im-bundle/cordis.patch.yml)。 支持分类及唯一主归属保留；本期不增加运行成熟度结论。[本期报告](releases/v0.3.0-rc.1.md)。

### CAP-IN-04 · 外部事件触发 Agent 工作

主归属：[01 任务入口](#dimension-01)。支持状态：**部分**；证据：**仅文档**；实现归属：官方可选。

条件为实验 GitHub webhook／规则 runtime，显式配置。签名校验与202接纳不等于规则成功或持久队列落盘。

依据：[事件入口说明][webhook]。后续核验：入口、队列持久性、重试与业务幂等分别由谁负责？

**更新：2026-11-30，0.2.3-alpha.3。**alpha.3的IM和Schedule观测提交提供明确的条件入口；前者需准入／分发，后者是本地服务API，忙时不排队。ACK或submit成功均不是模型完成。[IM宿主契约](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im/README.zh.md)、[观测投递契约](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/schedule/schedule/README.zh.md)。主归属不变；新增证据为固定文档／配置与定向源码，支持条件如上，运行成熟度待评。


<a id="cap-ctl-01"></a>

### CAP-CTL-01 · 计划展示与用户审阅

主归属：[02 控制层](#dimension-02)。支持状态：**支持**；证据：**仅文档**；实现归属：默认插件。

条件为Web Plan 组合；exit_plan_mode。计划约束主要在提示词；不是文件权限。tag 与 npm 的计划提示词差异见 PLUGINS。

依据：[计划模式说明][plan]。后续核验：对实际发行包，退出计划的确认与取消分支如何对应日志？

**更新：2026-11-09，0.2.2-alpha.3／rc.1。** 完整SDK的run(/plan <task>)等待计划审阅及获批后活动，计划正文在问题detail中；计划不改变权限。新增SDK路径为已读源码／文档，历史Web证据等级不因此改写。下一步验证审阅取消和后续执行日志。 [固定版本证据](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/sdk/client/README.zh.md)、[本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。支持状态和唯一主归属保持，未运行验证。


**更新：2026-11-23，rc.4／rc.5及0.2.3-alpha.1／alpha.2。**Timeline启用后可替代Todo，记录加权任务树；默认关闭，计划记录不等于业务验收。[Timeline契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/timeline/README.zh.md)。主归属与既有支持分类保留，新增条件的运行成熟度待评。


<a id="cap-ctl-02"></a>

### CAP-CTL-02 · 运行中插话、暂停与取消

主归属：[02 控制层](#dimension-02)。支持状态：**部分**；证据：**已读源码**；实现归属：核心／默认插件。

条件为Agent loop、inbox、Goal；后端支持协作取消。停止、资源回收、持久终态不同时发生；多个历史修复不能当作可靠性指标。

依据：[执行循环源码][loop-source]、[执行与恢复说明][loop]。后续核验：取消与新消息、慢工具、子任务完成同时发生时的优先级是什么？

**更新：2026-11-16，0.2.2-rc.2／rc.3。**rc.2可选终端人类接管后Agent只读，工具关闭不结束已接管shell。[终端契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/experimental/terminal-panel/README.zh.md)。主归属与既有支持分类不变；新增条件为静态证据，运行成熟度待评。


**更新：2026-11-23，rc.4／rc.5及0.2.3-alpha.1／alpha.2。**Timeline暂停请求与停止回合分开；PTC取消／超时的内存保留由停止确认和清理决定。[Timeline契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/timeline/README.zh.md)、[Node PTC契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/ptc-runtime/ptc-runtime-node/README.zh.md)。主归属与既有支持分类保留，新增条件的运行成熟度待评。


**更新：2026-12-07，0.2.3-alpha.4。**续跑策略可能让停止Host后的工作在下一次启动继续；用户取消和正常结束不自动续跑，ask可要求人工决定。[续跑契约](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/session-auto-resume/README.zh.md)。支持分类和唯一主归属保留，新增条件为静态证据，运行成熟度待评。


<a id="cap-ctl-03"></a>


**更新：2026-12-14，0.3.0-alpha.1／rc.1。**rc.1移除另装实验Rewind的撤回控件及Remote，已生成会话仍可读。用户接管终端后可交还Agent属于alpha.1发行说明层面的改善，未实测；不要把界面撤回与业务撤销混同。[Rewind退出边界](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/docs/upgrade-guide/v0.3.0-alpha.1/client-ui-rewind-removed/guide.zh.md)。 支持分类及唯一主归属保留；本期不增加运行成熟度结论。[本期报告](releases/v0.3.0-rc.1.md)。

### CAP-CTL-03 · 工具权限请求与人工批准

主归属：[03 人类节点](#dimension-03)。支持状态：**部分**；证据：**已读源码**；实现归属：默认插件。

条件为base 支持的权限预设；入口能呈现审批。默认配置因 profile 不同；审批并不覆盖宿主插件和所有外部副作用。

依据：[权限预设][permission]、[基础配置][base]、[SDK Minimal 配置][sdk-minimal]。后续核验：哪些调用跳过人工路径，哪些审批事件能关联实际批准者？

**更新：2026-11-02，0.2.2-alpha.2／`f3803c96974ad4a94195fb97e5c637e9c2a3afe3`。** OAR原生审批不桥接DSH；外部CLI权限与安装批准须独立核对，不改变本项人工批准的原范围。[OAR 边界](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/subagent-oar/README.zh.md)、[插件生命周期](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/boot/plugin-manager/README.md) 支持状态与主归属不变，限制仅作用于标注路径；无运行验证。[本周报告](releases/v0.2.2-alpha.2.md)。

**更新：2026-11-09，0.2.2-alpha.3／rc.1。** SDK的approvalRequests需显式开启并预装请求处理器；只授权单次操作，无效应答或断连不放行。Auto退出保存修复已在alpha.2，本周新增评审Session身份／用途，实时移除Auto仍可能转换权限。下一步核对处理器失联、迟到应答与批准者归属。 [固定版本证据](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/sdk/protocol/README.zh.md)、[本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。支持状态和唯一主归属保持，未运行验证。


<a id="cap-sec-01"></a>

### CAP-SEC-01 · 约束工具进程的文件访问

主归属：[04 权限模型](#dimension-04)。支持状态：**部分**；证据：**仅文档**；实现归属：默认插件。

条件为本地 sandbox 支持的 OS／backend；明确策略。存在 partial 等能力差异，无完整网络／租户隔离保证；未安全审计。

依据：[沙箱说明][sandbox]、[安全声明][safety]。后续核验：按目标 OS 核实读、写、网络与失败闭合的实际范围。

**更新：2026-11-02，0.2.2-alpha.2／`f3803c96974ad4a94195fb97e5c637e9c2a3afe3`。** 既有文件约束不涵盖新增HTTP网络范围或OAR原生进程；VM context不是隔离边界。[HTTP Fetch 契约](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/web/web-fetch-http/README.zh.md)、[OAR 边界](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/subagent-oar/README.zh.md)、[PTC 模式](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/ptc-runtime/ptc-runtime-node/README.zh.md) 支持状态与主归属不变，限制仅作用于标注路径；无运行验证。[本周报告](releases/v0.2.2-alpha.2.md)。

**更新：2026-11-09，0.2.2-alpha.3／rc.1。** base观察策略disabled:true取消默认先读／外部变更检查，但不取消沙箱与Review；sdk-minimal不叠加base。此次只核实配置与策略源码，未扩大沙箱证据等级。下一步在另行授权后验证启用／关闭策略与恢复重读。 [固定版本证据](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/bundle/base/cordis.patch.yml)、[本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。支持状态和唯一主归属保持，未运行验证。


**更新：2026-11-16，0.2.2-rc.2／rc.3。**Office文件输入授权与Host进程解析边界分别评估；不继承Shell沙箱。[Office工具迁移](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/docs/upgrade-guide/v0.2.2-alpha.3/office-operation-tools/guide.zh.md)、[Office运行边界](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/document/office-kit/README.zh.md)。主归属与既有支持分类不变；新增条件为静态证据，运行成熟度待评。


**更新：2026-11-23，rc.4／rc.5及0.2.3-alpha.1／alpha.2。**workspace-write跟随当前Session目录，工作树Git写入可能需要额外授权；不默认扩权。[工作目录权限迁移](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/docs/upgrade-guide/v0.2.2-rc.4/workspace-write-boundary-follows-root/guide.zh.md)。主归属与既有支持分类保留，新增条件的运行成熟度待评。


**更新：2026-11-30，0.2.3-alpha.3。**alpha.3工作树Git授权具有平台、顶层目录与共享Git目录范围限制；IM出站与宿主读取需独立治理，不能用写沙箱替代。applyPatch默认跟随edit，文件观察防护仍关闭。[工作树条件](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/sandbox-policy-git/README.zh.md)、[编辑默认迁移](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/docs/upgrade-guide/v0.2.3-alpha.2/apply-patch-default-on/guide.zh.md)、[IM宿主契约](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im/README.zh.md)。主归属不变；新增证据为固定文档／配置与定向源码，支持条件如上，运行成熟度待评。


**更新：2026-12-07，0.2.3-alpha.4。**SSH受限Shell需远端runner、文件写入有远端围栏；模型默认不能切换主机，工具环境自身不弹审批。主机可连不能代替权限评估。[工具环境](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/tool-environment/README.zh.md)。支持分类和唯一主归属保留，新增条件为静态证据，运行成熟度待评。


<a id="cap-sec-02"></a>


**更新：2026-12-14，0.3.0-alpha.1／rc.1。**SDK恢复时可选权限覆盖并持久化是既有契约复核，省略保留历史权限；PTC新增disableNodeApi默认关闭，只缩小API面，不能替代系统沙箱或组织授权。[SDK恢复契约](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/sdk/client/README.zh.md)、[PTC限制](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/packages/ptc-runtime/ptc-runtime-node/README.zh.md)。 支持分类及唯一主归属保留；本期不增加运行成熟度结论。[本期报告](releases/v0.3.0-rc.1.md)。

### CAP-SEC-02 · 隔离模型与工具可用的凭据

主归属：[04 权限模型](#dimension-04)。支持状态：**部分**；证据：**仅文档**；实现归属：默认插件／外部平台。

条件为本地 credentials 与适配器凭据引用。本地文件权限不向同一 OS 用户的工具隔离机密；企业凭据代理需另定。

依据：[凭据说明][credentials]。后续核验：哪些凭据会进入子进程环境，哪些仅由 Host 逐请求读取？
**更新：2026-10-19，rc.2／`687f282e8625c6b8d11ff58211a90524be2e4317`。** Web／Desktop 已保存凭据优先，Headless 默认禁用本地凭据；这改变来源选择，不改变同用户工具可读的隔离限制。[凭据优先级](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/credentials/credentials-local/README.zh.md)、[Headless 配置](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/bundle/headless/cordis.patch.yml)。显示遮罩不能替代出站治理，见[04权限模型](#dimension-04)。

**更新：2026-11-16，0.2.2-rc.2／rc.3。**默认搜索改为网页API，账号／Key路由与附带问题字段需按配置核验。[网页API契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/web/web-deepseek-api/README.zh.md)。主归属与既有支持分类不变；新增条件为静态证据，运行成熟度待评。


**更新：2026-11-23，rc.4／rc.5及0.2.3-alpha.1／alpha.2。**统一ctx.deepseekAuth需迁移自定义组合；CLI共享凭据和OAuth生命周期须分别治理。[DeepSeek请求鉴权迁移](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/docs/upgrade-guide/v0.2.2-rc.3/deepseek-request-auth/guide.zh.md)、[企业微信契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/connector/wecom/README.zh.md)、[MCP管理器](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/mcp/mcp-manager/README.zh.md)。主归属与既有支持分类保留，新增条件的运行成熟度待评。


<a id="cap-sec-03"></a>

### CAP-SEC-03 · 组织身份、角色与租户授权

主归属：[04 权限模型](#dimension-04)。支持状态：**待确认**；证据：**仅文档**；实现归属：外部平台（实现待确认）。

条件为企业部署需求；不是默认单操作者入口的保证。匿名安装 ID、模型登录和浏览器 cookie 不等于组织 RBAC／SSO。

依据：[安装标识说明][identity]、[浏览器连接与鉴权][connection]、[产品说明][readme]。后续核验：是否有官方企业身份契约，或明确的上层身份接入点？

<a id="cap-file-01"></a>

### CAP-FILE-01 · 读取和改变 Session 工作目录

主归属：[05 工作空间](#dimension-05)。支持状态：**支持**；证据：**已读源码**；实现归属：默认插件。

条件为working_directory 工具及目录服务挂载。切换 Session 目录不改变已启动 Shell／进程的自身目录。

依据：[目录工具源码][cwd]。后续核验：目录迁移对相对路径、fork、恢复和已有终端分别如何生效？

**更新：2026-11-02，0.2.2-alpha.2／`f3803c96974ad4a94195fb97e5c637e9c2a3afe3`。** Forge可选工作树与Session工作目录关联；仍需区分目录选择与授权。[Forge／工作树](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/forge-bundle/README.zh.md) 支持状态与主归属不变，限制仅作用于标注路径；无运行验证。[本周报告](releases/v0.2.2-alpha.2.md)。

**更新：2026-11-09，0.2.2-alpha.3／rc.1。** Forge新增统一工作树入口；旧独立组合保留时，关闭Forge不一定关闭create_worktree。工作目录与授权仍分开；下一步核对重复选择、目录变化与已有进程。 [固定版本证据](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/docs/upgrade-guide/v0.2.2-alpha.2/forge-worktree-entry/guide.zh.md)、[本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。支持状态和唯一主归属保持，未运行验证。


**更新：2026-11-16，0.2.2-rc.2／rc.3。**归档可清理符合条件的创建工作树，保留分支不等于保留所有工作文件。[归档工作树迁移](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/docs/upgrade-guide/v0.2.2-rc.1/archive-worktrees/guide.zh.md)。主归属与既有支持分类不变；新增条件为静态证据，运行成熟度待评。


**更新：2026-11-23，rc.4／rc.5及0.2.3-alpha.1／alpha.2。**模型目录工具与委派cwd参数移除，旧记录恢复到原项目；Host／SDK与工作树入口负责移动目录。[目录工具迁移](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/docs/upgrade-guide/v0.2.2-rc.3/working-directory-tool-removed/guide.zh.md)。主归属与既有支持分类保留，新增条件的运行成熟度待评。


**更新：2026-11-30，0.2.3-alpha.3。**alpha.3链接工作树策略为符合条件的Session补充Git目录写权限，Windows不适用同一路径；外部目录链接可浏览不意味着写入放开。[工作树条件](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/sandbox-policy-git/README.zh.md)。主归属不变；新增证据为固定文档／配置与定向源码，支持条件如上，运行成熟度待评。


**更新：2026-12-07，0.2.3-alpha.4。**Environment保存会话工具主机选择，但界面项目仍本地，子Agent从本机开始；卸载或旧组合恢复可能回本机，须核对路径所属机器。[工具环境](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/tool-environment/README.zh.md)。支持分类和唯一主归属保留，新增条件为静态证据，运行成熟度待评。


<a id="cap-file-02"></a>


**更新：2026-12-14，0.3.0-alpha.1／rc.1。**执行环境更名exec-host，旧包／配置／日志字段需迁移，远端未指定Node时改用受管理运行时。实际主机、工作目录、文件边界和本地界面仍需分开核验，未连接SSH。[执行主机迁移](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/docs/upgrade-guide/v0.2.3-alpha.4/exec-host-rename/guide.zh.md)、[Node准备](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/docs/upgrade-guide/v0.2.3-alpha.4/exec-host-ssh-node-runtime/guide.zh.md)。 支持分类及唯一主归属保留；本期不增加运行成熟度结论。[本期报告](releases/v0.3.0-rc.1.md)。

### CAP-FILE-02 · 声明文件并展示交付卡片

主归属：[05 工作空间](#dimension-05)。支持状态：**支持**；证据：**已有上游测试但未运行**；实现归属：默认插件。

条件为Web standard／PTC／创造模式的 present。记录当前源文件路径；可以预览及通过 Host 打开／定位。文件后续修改会改变所见内容。

依据：[文件卡片说明][present]、[文件交付测试][present-test]。后续核验：远程浏览器、无桌面 Host、SSH 文件系统分别支持哪些打开动作？

**更新：2026-11-16，0.2.2-rc.2／rc.3。**导入的非图片与缺失图片卡片没有原始字节，不据卡片认定文件已交付。[历史导入契约](https://github.com/deepseek-ai/deepseek-harness/blob/38a6a5c965aa99ab525161efb7cc5cf1fe62fced/packages/experimental/deepseek-chat-import/README.zh.md)。主归属与既有支持分类不变；新增条件为静态证据，运行成熟度待评。


<a id="cap-file-03"></a>

### CAP-FILE-03 · 从 present 卡片下载到访问者电脑

主归属：[05 工作空间](#dimension-05)。支持状态：**不支持**；证据：**已有上游测试但未运行**；实现归属：默认插件。

条件为仅指当前官方 Web present 卡片内置入口。官方决策不保留 present 下载端点；测试断言没有浏览器下载。不是“dsh 无法传文件”。

依据：[文件交付设计决策][present-decision]、[文件交付测试][present-test]。后续核验：后续 release 是否新增明确的客户端交付入口与保留策略？

<a id="cap-file-04"></a>

### CAP-FILE-04 · 下载 Session 日志 ZIP

主归属：[10 可观测性](#dimension-10)。支持状态：**支持**；证据：**已有上游测试但未运行**；实现归属：默认插件。

条件为Web /export／session.export。响应为 attachment ZIP；不包含 present 声明所指源文件的字节。

依据：[日志导出实现][zip]、[文件交付测试][present-test]。后续核验：后代会话选择、附件及敏感内容导出范围是否分别清楚？

<a id="cap-file-05"></a>

### CAP-FILE-05 · 通过鉴权 API 读取文件内容

主归属：[04 权限模型](#dimension-04)。支持状态：**支持**；证据：**已读源码**；实现归属：默认插件。

条件为GET／HEAD /api/file，组合文件系统允许读取的绝对路径。受浏览器鉴权、文件权限和响应大小限制；没有下载按钮语义，不能据 MIME 限制推断授权。

依据：[文件读取实现][file-api]、[浏览器连接与鉴权][connection]。后续核验：具体 profile 的读取根目录与 maxImageBytes 默认及覆盖项是什么？

<a id="cap-file-06"></a>

### CAP-FILE-06 · 由 present 保存不可变交付文件副本

主归属：[05 工作空间](#dimension-05)。支持状态：**不支持**；证据：**已有上游测试但未运行**；实现归属：默认插件。

条件为仅指 present 交付声明及其 Session 导出。声明不复制／保留源字节，修改、删除或移动源文件会影响后续访问。

依据：[文件交付设计决策][present-decision]、[文件交付测试][present-test]。后续核验：若产品要长期验收版本，需哪一层提供快照、保留和删除？

<a id="cap-ctx-01"></a>

### CAP-CTX-01 · 压缩长对话上下文

主归属：[06 长任务](#dimension-06)。支持状态：**部分**；证据：**仅文档**；实现归属：默认插件。

条件为compaction 与可选工具结果 pruner；模型容量已知。摘要需要额外模型调用；不能缩减全部系统提示词、工具目录或不可分单元，也不保证语义无损。

依据：[压缩说明][compaction]。后续核验：不同模型预算和大工具结果的有效阈值、失败行为是什么？
**更新：2026-10-19，rc.2／`687f282e8625c6b8d11ff58211a90524be2e4317`。** Minimal 增图片读取和自动压缩；Web／Desktop 提供 `/compact`。[Minimal 配置](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/bundle/sdk-minimal/cordis.patch.yml)。新增组合不证明摘要无损，维持部分支持；本记录的压缩算法证据仍为文档，配置补充不等于运行验证。

<a id="cap-ctx-02"></a>

### CAP-CTX-02 · 让 Agent 搜索历史会话

主归属：[05 工作空间](#dimension-05)。支持状态：**支持**；证据：**仅文档**；实现归属：官方可选（随附关闭）。

条件为启用 session-search bundle；当前工作区。增加全局工具，包括 minimal；与侧栏搜索、跨用户知识权限是不同问题。

依据：[会话搜索说明][session-search]。后续核验：工作区范围、隐藏／归档会话与索引生命周期如何约束？

**更新：2026-11-16，0.2.2-rc.2／rc.3。**导入增加可检索历史的材料来源，不等于启用会话搜索或长期记忆；重复导入创建重复会话。[历史导入契约](https://github.com/deepseek-ai/deepseek-harness/blob/38a6a5c965aa99ab525161efb7cc5cf1fe62fced/packages/experimental/deepseek-chat-import/README.zh.md)。主归属与既有支持分类不变；新增条件为静态证据，运行成熟度待评。


**更新：2026-11-23，rc.4／rc.5及0.2.3-alpha.1／alpha.2。**会话检索仍为可选；Timeline投影和SQLite持久化不是自动长期记忆。[Timeline契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/timeline/README.zh.md)、[SQLite会话持久化](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/session/session-persistence-sqlite/README.zh.md)。主归属与既有支持分类保留，新增条件的运行成熟度待评。


<a id="cap-ctx-03"></a>

### CAP-CTX-03 · 外接长期记忆与管理其生命周期

主归属：[05 工作空间](#dimension-05)。支持状态：**部分**；证据：**仅文档**；实现归属：第三方／外部平台。

条件为官方默认关闭的 MCP memory 示例。可连接外部系统；初始化、身份、保留、删除及迁移由提供方负责，没有通用知识治理保证。

依据：[外部记忆指南][memory]。后续核验：所选系统如何处理权限过滤、来源、冲突与删除后召回？

<a id="cap-run-01"></a>

### CAP-RUN-01 · 在同一会话自动推进长期目标

主归属：[13 自主等级](#dimension-13)。支持状态：**支持**；证据：**仅文档**；实现归属：默认插件。

条件为Goal 已启用续行且 round 容量允许。恢复／fork 不自动重启续行；round 上限不是费用或时长预算。

依据：[长期目标说明][goal]。后续核验：暂停、blocker 与后续人工输入如何决定下一轮准入？

<a id="cap-run-02"></a>

### CAP-RUN-02 · 持久定时提醒与恢复投递

主归属：[06 长任务](#dimension-06)。支持状态：**部分**；证据：**仅文档**；实现归属：默认插件。

条件为Web schedule；标准／PTC／创造模式提供工具。投递回执确认 inbox，不确认模型执行；Session 与任务表是独立写入，故障后可能重复提醒。

依据：[提醒投递说明][schedule]、[Web 组合配置][web]。后续核验：重启、补发与重复投递是否需要上层业务幂等键？

**更新：2026-11-09，0.2.2-alpha.3／rc.1。** 宿主级任务支持session／new_once／new目标，管理无任务级授权；委派调用拒绝。回执仅持久入队、至少一次投递，Host需运行，new目标没有并发上限。此次读取runtime.ts及管理源码，新增路径证据为已读源码；下一步验证重复投递与任务权限。 [固定版本证据](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/schedule/schedule/src/runtime.ts)、[本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。支持状态和唯一主归属保持，未运行验证。


**更新：2026-11-30，0.2.3-alpha.3。**alpha.3允许插件向现有活动任务提交观测数据，已存指令保留；忙时拒绝，不排队，高频来源可能推迟定时投递。回执不是模型完成。[观测投递契约](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/schedule/schedule/README.zh.md)。主归属不变；新增证据为固定文档／配置与定向源码，支持条件如上，运行成熟度待评。


<a id="cap-run-03"></a>

### CAP-RUN-03 · 恢复持久会话并识别未知副作用

主归属：[11 可靠性](#dimension-11)。支持状态：**部分**；证据：**已读源码**；实现归属：核心／默认插件。

条件为JSONL Session 与工具恢复处理。区分未启动、结果未知；可继续对话不等于外部事务回滚或 exactly-once。

依据：[恢复修复源码][repair]、[执行与恢复说明][loop]。后续核验：对有副作用的具体工具，谁核对外部状态并决定重试？
**更新：2026-10-19，rc.2／`687f282e8625c6b8d11ff58211a90524be2e4317`。** SDK resume 恢复持久历史与目录；占用／缺失／不兼容时失败且不创建替代。[SDK 恢复契约](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/sdk/client/README.zh.md)、[resume 实现](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/sdk/client/src/api.ts)。PTC 内存模式不是持久恢复：[PTC 内存模式契约](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/ptc-runtime/ptc-runtime-node/README.zh.md)。

**更新：2026-11-02，0.2.2-alpha.2／`f3803c96974ad4a94195fb97e5c637e9c2a3afe3`。** 官方报告sdk-minimal在模型请求／工具前保存恢复记录，失败停止相关动作；这不是外部事务回滚证据。 支持状态与主归属不变，限制仅作用于标注路径；无运行验证。[本周报告](releases/v0.2.2-alpha.2.md)。

**更新：2026-11-09，0.2.2-alpha.3／rc.1。** apply_patch默认关闭，启用后先预检再顺序提交，后续失败不回滚；isError:false可含停止或unknown。自动化独立提交也不能等同业务事务；下一步核对部分效果与重复操作的对账责任。 [固定版本证据](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/fs/tool-fs/README.zh.md)、[本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。支持状态和唯一主归属保持，未运行验证。


**更新：2026-11-16，0.2.2-rc.2／rc.3。**导入取消／错误保留已写入内容，子代理catalog升级有旧版本读取限制。[历史导入契约](https://github.com/deepseek-ai/deepseek-harness/blob/38a6a5c965aa99ab525161efb7cc5cf1fe62fced/packages/experimental/deepseek-chat-import/README.zh.md)、[名称与持久格式迁移](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/docs/upgrade-guide/v0.2.2-alpha.3/subagent-names/guide.zh.md)。主归属与既有支持分类不变；新增条件为静态证据，运行成熟度待评。


**更新：2026-11-23，rc.4／rc.5及0.2.3-alpha.1／alpha.2。**默认PTC内存不落盘；实验SQLite迁移保留旧JSONL但后续事件只在数据库；Timeline重开仅恢复可见记录。[Node PTC契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/ptc-runtime/ptc-runtime-node/README.zh.md)、[SQLite会话持久化](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/session/session-persistence-sqlite/README.zh.md)、[Timeline契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/timeline/README.zh.md)。主归属与既有支持分类保留，新增条件的运行成熟度待评。


**更新：2026-11-30，0.2.3-alpha.3。**alpha.3 IM恢复的是待处理接收／收件箱投递，不是外部副作用；流式输出不跨重启续传。可选SQLite schema升级与损坏库旁路后开空库需单独恢复评估。[IM宿主契约](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im/README.zh.md)、[SQLite迁移](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/docs/upgrade-guide/v0.2.3-alpha.2/sqlite-event-rows/guide.zh.md)。主归属不变；新增证据为固定文档／配置与定向源码，支持条件如上，运行成熟度待评。


**更新：2026-12-07，0.2.3-alpha.4。**随包关闭的续跑标记中断普通会话，重载后发送新轮次；未完成工具不复活，flush失败也可能已开始，外部效果先对账。PTC提醒模型重建空环境，不还原旧堆。[续跑契约](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/session-auto-resume/README.zh.md)、[PTC重置提醒](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tool-registry-ptc/src/ptc.ts)。支持分类和唯一主归属保留，新增条件为静态证据，运行成熟度待评。


<a id="cap-run-04"></a>


**更新：2026-12-14，0.3.0-alpha.1／rc.1。**SDK恢复重新打开持久日志并修复中断轮次，不发送新输入，也不恢复外部进程；此契约在alpha.4已有，不能计为本期新增。Rewind退出保留历史可读，不增加长期工作副作用对账保证。[SDK恢复边界](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/sdk/client/README.zh.md)。 支持分类及唯一主归属保留；本期不增加运行成熟度结论。[本期报告](releases/v0.3.0-rc.1.md)。

### CAP-RUN-04 · 等待子树完成并形成业务回执

主归属：[06 长任务](#dimension-06)。支持状态：**部分**；证据：**已读源码**；实现归属：核心／默认插件。

条件为SDK session/wait；受管理后代。run 仍在根首次 idle 结束活动区间；wait 不替上层判定业务验收成功。

依据：[等待实现][sdk-wait]、[调用实现][sdk-run]。后续核验：业务任务 ID、多个 prompt 与最后回复的因果归属如何建立？
**更新：2026-10-19，rc.2／`687f282e8625c6b8d11ff58211a90524be2e4317`。** resume 不发送新输入；`run()` 与子树 wait、业务验收仍分别判断，不因恢复 API 新增改变支持状态。[SDK 恢复契约](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/sdk/client/README.zh.md)、[当前 run 实现](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/sdk/client/src/api.ts)。

**更新：2026-11-09，0.2.2-alpha.3／rc.1。** 普通prompt仍以根idle结束活动区间；新原生命令路径按session.query.completed等待指定命令，计划／目标可等待后续活动。故原“run根首次idle”仅适用于普通prompt，不能概括所有新命令。业务回执支持仍为部分，下一步核对重叠输入因果归属与子树完成。 [固定版本证据](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/sdk/client/src/api.ts)、[本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。支持状态和唯一主归属保持，未运行验证。


**更新：2026-11-16，0.2.2-rc.2／rc.3。**Team任务板和子树完成仍不表示业务验收；任务变化需消息唤醒空闲成员。[Team契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/team/agent-team/README.zh.md)。主归属与既有支持分类不变；新增条件为静态证据，运行成熟度待评。


**更新：2026-11-23，rc.4／rc.5及0.2.3-alpha.1／alpha.2。**任务树进度与已保存报告不等于子树业务验收或外部效果对账。[Timeline契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/timeline/README.zh.md)。主归属与既有支持分类保留，新增条件的运行成熟度待评。


<a id="cap-col-01"></a>

### CAP-COL-01 · 创建、fork 与继续子代理

主归属：[12 平台能力](#dimension-12)。支持状态：**支持**；证据：**已读源码**；实现归属：默认插件／官方可选。

条件为内置子代理；外部 provider 需安装配置。工具与后端能力不同；当前统一 activation 不等于跨后端同样支持所有覆盖项。

依据：[基础配置][base]、[子代理说明][subagent]。后续核验：逐后端核对模型、工具过滤、取消、持久状态与完成回执。

**更新：2026-11-02，0.2.2-alpha.2／`f3803c96974ad4a94195fb97e5c637e9c2a3afe3`。** OAR是不创建DSH子Session的单次外部任务，需显式组合；无原生进度／恢复／回滚，不把它算作内置子代理等价支持。[OAR 边界](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/subagent-oar/README.zh.md)、[官方供给清单](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/util/official-bundles/src/bundles.ts) 支持状态与主归属不变，限制仅作用于标注路径；无运行验证。[本周报告](releases/v0.2.2-alpha.2.md)。


**更新：2026-11-16，0.2.2-rc.2／rc.3。**默认深度1、全树容量8，满额拒绝；名称与工具参数、持久格式需协调迁移。[子代理契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/subagent/subagent/README.zh.md)、[名称与持久格式迁移](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/docs/upgrade-guide/v0.2.2-alpha.3/subagent-names/guide.zh.md)。主归属与既有支持分类不变；新增条件为静态证据，运行成熟度待评。


**更新：2026-11-23，rc.4／rc.5及0.2.3-alpha.1／alpha.2。**list_agents返回running、limit和agents，容量观察不预留名额；调用方需适配结构。[子代理控制接口](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/subagent/tool-subagent-control/README.zh.md)。主归属与既有支持分类保留，新增条件的运行成熟度待评。


<a id="cap-col-02"></a>

### CAP-COL-02 · 团队任务板与成员消息

主归属：[12 平台能力](#dimension-12)。支持状态：**部分**；证据：**已读源码**；实现归属：官方可选（随附关闭）。

条件为实验 Team bundle。任务 CAS、直接 inbox 和发送接纳不是可靠消息总线；旧重试／去重机制已移除。

依据：[协作实现][team-source]、[协作说明][team]。后续核验：成员退出、结果未知、冲突任务及重试的责任如何分配？

**更新：2026-11-16，0.2.2-rc.2／rc.3。**组件进入base而新会话模式默认关闭；任务所有权不会自动释放，冲突提示不是锁。[Team契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/team/agent-team/README.zh.md)。主归属与既有支持分类不变；新增条件为静态证据，运行成熟度待评。


<a id="cap-ext-01"></a>

### CAP-EXT-01 · 组合、启停与版本化插件能力

主归属：[12 平台能力](#dimension-12)。支持状态：**支持**；证据：**已读源码**；实现归属：核心／默认插件。

条件为profile、bundle、preset 和插件管理器。Host 全局工具可跨 preset；HMR、包升级和实例生命周期不完全等价。发行包差异另见 PLUGINS。

依据：[入口组合配置][profile]、[Web 组合配置][web]、[插件管理说明][plugin-manager]。后续核验：给定 profile 的实际工具、权限、hooks 和依赖变更能否完整列出？
**更新：2026-10-19，rc.2／`687f282e8625c6b8d11ff58211a90524be2e4317`。** 兼容判断优先 `engines.dsh`，否则检查 dsh peer；自定义市场需启用并添加源，无官方索引，`plugin_market`只读发现与安装分开。[兼容判断源码](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/boot/app-boot/src/plugin-compatibility.ts)、[自定义市场](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/boot/plugin-market/README.zh.md)。发布样本与历史差异见[PLUGINS](PLUGINS.md#发行包核验与版本纪律)。

**更新：2026-10-26，rc.3／`1f81c047fc48fa190a683e469daa699857e9afe8`。** Web默认新增入口插件，但只准备Creator草稿；可选关闭组合仍12项，preset文件未变。复用空白会话可能保留旧装配，不能把新会话当作配置刷新保证。[Web 默认组合](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/bundle/web-app/cordis.patch.yml)、[更多菜单与草稿](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/client/ui-entry-customization/README.zh.md)、[空白会话迁移指南](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/docs/upgrade-guide/v0.2.1-rc.2/new-session-blank-reuse/guide.zh.md)。既有支持状态和主归属不变，未增加运行验证。

**更新：2026-11-02，0.2.2-alpha.2／`f3803c96974ad4a94195fb97e5c637e9c2a3afe3`。** 官方目录移至独立包、OPTIONAL16项；插件更新回退尽力，Host代码不受工作区隔离。旧工具mode／投影API需迁移，Ralph／search实验分类保留冲突。[官方供给清单](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/util/official-bundles/src/bundles.ts)、[实验标记清单](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/util/official-bundles/src/plugin-manager.ts)、[插件生命周期](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/boot/plugin-manager/README.md)、[执行器迁移](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/docs/upgrade-guide/v0.2.1-rc.2/tool-executor-plugins/guide.zh.md)、[投影句柄迁移](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/docs/upgrade-guide/v0.2.1-rc.2/session-projection-handles/guide.zh.md) 支持状态与主归属不变，限制仅作用于标注路径；无运行验证。[本周报告](releases/v0.2.2-alpha.2.md)。

**更新：2026-11-09，0.2.2-alpha.3／rc.1。** 15项随附可选、3项官方按需；CUA迁到按需，第三方索引仍需配置。Loader commit／journal和投影changes需迁移；执行器／条件工具拆分已在alpha.2。本次30个npm样本hash与配置一致，applyPatch指南及实验标记仍有冲突；下一步补完整发行与实际装配。 [固定版本证据](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/util/official-bundles/src/bundles.ts)、[本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。支持状态和唯一主归属保持，未运行验证。


**更新：2026-11-16，0.2.2-rc.2／rc.3。**rc.2／rc.3可选目录分别15／16，按需均2；旧Team组合退役，新增导入随包关闭。[rc.2供给目录](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/util/official-bundles/src/bundles.ts)、[rc.3供给目录](https://github.com/deepseek-ai/deepseek-harness/blob/38a6a5c965aa99ab525161efb7cc5cf1fe62fced/packages/util/official-bundles/src/bundles.ts)。主归属与既有支持分类不变；新增条件为静态证据，运行成熟度待评。


**更新：2026-11-23，rc.4／rc.5及0.2.3-alpha.1／alpha.2。**随包可选17项／旧按需2项之外新增7个官方连接器包，需另行安装配置；第三方不纳入本期评测。[官方供给目录](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/util/official-bundles/src/bundles.ts)、[官方连接器分组](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/connector/README.zh.md)。主归属与既有支持分类保留，新增条件的运行成熟度待评。


**更新：2026-11-30，0.2.3-alpha.3。**alpha.3随附关闭清单20项，IM及侧栏分支另行安装。工具执行器改根注册表，React 19与document_*需迁移。[注册表迁移](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/docs/upgrade-guide/v0.2.3-alpha.2/tool-registry-roots/guide.zh.md)、[官方清单](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/util/official-bundles/src/bundles.ts)。主归属不变；新增证据为固定文档／配置与定向源码，支持条件如上，运行成熟度待评。


**更新：2026-12-07，0.2.3-alpha.4。**随附可选由20增至22，Environment入口说明差异保留；Session服务包和构造API、Cordis事件错误与SSH协议需适配。[Session服务迁移](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/docs/upgrade-guide/v0.2.3-alpha.3/session-store-package/guide.zh.md)、[供给目录](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/util/official-bundles/src/bundles.ts)。支持分类和唯一主归属保留，新增条件为静态证据，运行成熟度待评。


<a id="cap-ext-02"></a>


**更新：2026-12-14，0.3.0-alpha.1／rc.1。**自定义集成迁移到ctx.agents及AgentHandle所有权；旧声明式agents配置被拒绝，但ctx.agentLoop.create仍保留。随附可选清单21项，IM和Rewind的另装角色分别判断；rc.1删除Rewind，SDK预设须显式选用。[Agent创建迁移](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/docs/upgrade-guide/v0.2.3-alpha.4/agent-creation-registry/guide.zh.md)、[官方供给](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/util/official-bundles/src/bundles.ts)。 支持分类及唯一主归属保留；本期不增加运行成熟度结论。[本期报告](releases/v0.3.0-rc.1.md)。

### CAP-EXT-02 · 复用外部 command hooks

主归属：[02 控制层](#dimension-02)。支持状态：**部分**；证据：**仅文档**；实现归属：官方可选。

条件为显式挂载 Codex／Claude hooks 并指定配置路径。仅支持文档规定的子集；配置失败可能警告后继续，不能当成默认强制策略。

依据：[Codex 命令挂钩说明][hooks]、[Claude 命令挂钩说明][claude-hooks]。后续核验：每个 hook 的失败策略、超时、日志和强制续行范围是什么？

<a id="cap-ext-03"></a>

### CAP-EXT-03 · 接入 MCP 工具与资源

主归属：[12 平台能力](#dimension-12)。支持状态：**部分**；证据：**仅文档**；实现归属：默认插件／第三方。

条件为配置 MCP 服务器及认证；stdio／HTTP。支持工具、资源与资源模板；不支持 MCP prompt 模板。服务器行为、权限与可靠性不由协议自动保证。

依据：[外部工具连接说明][mcp]。后续核验：重连后目录变化、取消、分页失败与认证刷新如何影响运行任务？

**更新：2026-11-16，0.2.2-rc.2／rc.3。**Web新增管理器，动态注册随插件dispose撤回；清理失败和OAuth缺口仍有限制。[MCP管理器](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/mcp/mcp-manager/README.zh.md)。主归属与既有支持分类不变；新增条件为静态证据，运行成熟度待评。


**更新：2026-11-23，rc.4／rc.5及0.2.3-alpha.1／alpha.2。**alpha.1新增MCP OAuth、刷新与按需工具模式；本地退出不远程撤销令牌，Host共享范围与清理失败限制仍在。[MCP管理器](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/mcp/mcp-manager/README.zh.md)。主归属与既有支持分类保留，新增条件的运行成熟度待评。


**更新：2026-11-30，0.2.3-alpha.3。**alpha.3普通SDK挂载MCP管理器，连接已配置／插件注册服务器；OAuth需已保存授权，SDK没有网页发起授权入口，sdk-minimal不变。[SDK配置](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/bundle/sdk-app/cordis.patch.yml)。主归属不变；新增证据为固定文档／配置与定向源码，支持条件如上，运行成熟度待评。


<a id="cap-mod-01"></a>

### CAP-MOD-01 · 调用 DeepSeek Messages 路由

主归属：[12 平台能力](#dimension-12)。支持状态：**支持**；证据：**已读源码**；实现归属：默认插件。

条件为官方适配器；适配的凭据与 Messages endpoint。已移除旧 protocol 配置；错误网关协议不能靠修改名称适配。

依据：[DeepSeek 适配器源码][llm]。后续核验：自定义 endpoint 对图片、扩展字段、缓存与取消的支持是否一致？
**更新：2026-10-19，rc.2／`687f282e8625c6b8d11ff58211a90524be2e4317`。** rc.2 release 声明适配 DeepSeek-V4.1-Flash-1017，模型可用性受账号与路由条件影响；不作模型效果结论。[rc.2 发布](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.1-rc.2)。网页 Search／Fetch 是独立外部服务，见[12平台能力](#dimension-12)。

**更新：2026-10-26，rc.3／`1f81c047fc48fa190a683e469daa699857e9afe8`。** 官方origin且目录未自定义时跟随 `/models`；无密钥不请求，自定义目录停止跟随；最低客户端版本门槛在推理I/O前拒绝不合格模型。未列ID透传，目录不证明推理可用。[API Key 动态目录](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/llm/llm-deepseek-api-key/README.md)、[模型准入源码](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/llm/llm-deepseek/src/listed-catalog.ts)。既有支持状态和主归属不变，未增加运行验证。

<a id="cap-mod-02"></a>

### CAP-MOD-02 · 配置其他模型提供方

主归属：[12 平台能力](#dimension-12)。支持状态：**部分**；证据：**仅文档**；实现归属：默认插件／第三方。

条件为pi-ai 显式 provider 配置。挂载插件时可以没有路由；模型目录和 ID 随依赖变化，不保证每项能力兼容。

依据：[其他模型配置][pi-ai]。后续核验：以目标模型逐项确认工具、视觉、动态系统提示词及统计字段。
**更新：2026-10-19，rc.2／`687f282e8625c6b8d11ff58211a90524be2e4317`。** alpha.3 将 Azure 提供方名 `azure-openai-responses` 改为 `azure`；rc.2 pi-ai manifest 为 `^1.1.0`，不能将目录及版本声明等同兼容测试。[pi-ai manifest](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/llm/llm-pi-ai/package.json)、[alpha.3 发布](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.1-alpha.3)。

<a id="cap-obs-01"></a>

### CAP-OBS-01 · 回看执行事件与用量

主归属：[10 可观测性](#dimension-10)。支持状态：**支持**；证据：**仅文档**；实现归属：核心／默认插件／官方可选。

条件为Session、Trajectory、stats；深层诊断可选。持久事件与实时协调通知不同；日志不自动获得防篡改和组织审计权限。

依据：[事件与状态说明][lifecycle]、[用量统计说明][stats]。后续核验：用户视图、原始事件和成本统计是否能关联同一任务及子树？
**更新：2026-10-19，rc.2／`687f282e8625c6b8d11ff58211a90524be2e4317`。** Search／Fetch 的直接 API 请求没有辅助请求事件，常规工具调用／结果仍保留；审计覆盖需包含独立服务调用。[Search／Fetch 固定说明](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/web/web-deepseek-api/README.zh.md)。

**更新：2026-10-26，rc.3／`1f81c047fc48fa190a683e469daa699857e9afe8`。** 官方目录加载／失败写stderr；Desktop产品事件与会话执行记录分别判断，不能合并为完整审计。[API Key 动态目录](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/llm/llm-deepseek-api-key/README.md)、[Desktop 事件边界](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/client/product-analytics/README.zh.md)。既有支持状态和主归属不变，未增加运行验证。

**更新：2026-11-02，0.2.2-alpha.2／`f3803c96974ad4a94195fb97e5c637e9c2a3afe3`。** 统计UI需另挂载，其时间总和不是并行墙钟；OAR仅保留外部任务标识及最终结果，非完整原生轨迹。[统计界面](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/client-ui-stats/README.zh.md)、[OAR 边界](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/subagent-oar/README.zh.md) 支持状态与主归属不变，限制仅作用于标注路径；无运行验证。[本周报告](releases/v0.2.2-alpha.2.md)。

**更新：2026-11-09，0.2.2-alpha.3／rc.1。** 实时投影帧由单key改为changes数组，未出现的key不变；投递历史默认30天／200条，仅确认收件箱，不等于执行审计。下一步验证多key单事件、断线回读与原始日志的一致性。 [固定版本证据](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/docs/upgrade-guide/v0.2.2-alpha.2/projection-event-frames/guide.zh.md)、[本周固定证据与版本边界](releases/v0.2.2-rc.1.md)。支持状态和唯一主归属保持，未运行验证。


**更新：2026-11-16，0.2.2-rc.2／rc.3。**导入转换记录不含完整原始状态与token用量，不作为原系统审计证据。[历史导入契约](https://github.com/deepseek-ai/deepseek-harness/blob/38a6a5c965aa99ab525161efb7cc5cf1fe62fced/packages/experimental/deepseek-chat-import/README.zh.md)。主归属与既有支持分类不变；新增条件为静态证据，运行成熟度待评。


**更新：2026-11-23，rc.4／rc.5及0.2.3-alpha.1／alpha.2。**Timeline增加任务、报告及讨论日志与投影；不证明执行重放，报告会额外调用模型。[Timeline契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/timeline/README.zh.md)。主归属与既有支持分类保留，新增条件的运行成熟度待评。


**更新：2026-11-30，0.2.3-alpha.3。**alpha.3增加IM回执诊断；SQLite可选事件查询不等于默认使用SQLite或业务验收统计。改动记录超时可能省略卡片。[IM宿主契约](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im/README.zh.md)、[SQLite迁移](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/docs/upgrade-guide/v0.2.3-alpha.2/sqlite-event-rows/guide.zh.md)。主归属不变；新增证据为固定文档／配置与定向源码，支持条件如上，运行成熟度待评。


**更新：2026-12-07，0.2.3-alpha.4。**Session Log默认只向官方域贡献，其他模型主机需显式允许；enabled仍true，其他标头及OpenTelemetry设置独立。[日志目标条件](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/session/session-log-deepseek/README.zh.md)。支持分类和唯一主归属保留，新增条件为静态证据，运行成熟度待评。


<a id="cap-obs-02"></a>


**更新：2026-12-14，0.3.0-alpha.1／rc.1。**状态归SessionData，投影保留视图；批量日志通知以末尾watermark的一帧表达，帧数不能等同事件数。第三方dsh-context兼容记录不视为官方可观测能力或本项目运行验证。[状态迁移](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/docs/upgrade-guide/v0.2.3-alpha.4/session-state-map/guide.zh.md)、[投影通知](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/docs/upgrade-guide/v0.2.3-alpha.4/session-projection-publication/guide.zh.md)。 支持分类及唯一主归属保留；本期不增加运行成熟度结论。[本期报告](releases/v0.3.0-rc.1.md)。

### CAP-OBS-02 · 借助上游测试核对能力契约

主归属：[09 评估](#dimension-09)。支持状态：**支持**；证据：**已有上游测试但未运行**；实现归属：核心（上游测试资产）。

条件为固定 tag 的测试策略与已阅读测试。确认测试和断言存在，未运行、未读取本轮 CI 结果；不代表生产任务成功率。

依据：[上游测试策略][testing]、[文件交付测试][present-test]、[恢复测试][resume-test]。后续核验：哪些现有无模型测试覆盖最高优先级问题，何时另行授权复验？

<a id="cap-obs-03"></a>

### CAP-OBS-03 · 按业务任务统计验收与恢复质量

主归属：[08 产品指标](#dimension-08)。支持状态：**待确认**；证据：**仅文档**；实现归属：外部平台（实现待确认）。

条件为企业任务完成／接受／恢复指标。现有 token 统计和产品交互埋点不足以确认业务验收指标已交付。

依据：[用量统计说明][stats]、[产品交互采集说明][telemetry]。后续核验：是否存在任务级结果定义、验收事件与失败样本的公开契约？

**更新：2026-10-26，rc.3／`1f81c047fc48fa190a683e469daa699857e9afe8`。** Desktop新增有限交互字段，普通Web不装配；仍无业务验收、恢复质量统计承诺，状态维持待确认。[Desktop 事件边界](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/client/product-analytics/README.zh.md)。既有支持状态和主归属不变，未增加运行验证。

**更新：2026-11-23，rc.4／rc.5及0.2.3-alpha.1／alpha.2。**Timeline加权进度是任务记录指标，不是已完成的业务验收、恢复质量或收益度量。[Timeline契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/timeline/README.zh.md)。主归属与既有支持分类保留，新增条件的运行成熟度待评。


<a id="cap-obs-04"></a>

### CAP-OBS-04 · 统一限制整项任务费用

主归属：[13 自主等级](#dimension-13)。支持状态：**待确认**；证据：**仅文档**；实现归属：外部平台（实现待确认）。

条件为包含主循环、子代理、摘要、评审与重试。未确认通用货币预算与耗尽终态；不能将输出上限或 Goal round 当成总预算。

依据：[长期目标说明][goal]、[压缩说明][compaction]、[用量统计说明][stats]。后续核验：预算所有者、实时归集、超额处理和取消已发请求怎样设计？
**更新：2026-10-19，rc.2／`687f282e8625c6b8d11ff58211a90524be2e4317`。** 新 API 没有辅助模型 token，不等于没有抓取服务或结果上下文成本，整项任务预算仍待确认。[Search／Fetch 固定说明](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/web/web-deepseek-api/README.zh.md)。

**更新：2026-11-16，0.2.2-rc.2／rc.3。**PTC按超时计算局部调用额度，不是任务总费用上限；无截止时间时也无有限额度。[PTC额度契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/core/tool-executor-ptc/README.zh.md)。主归属与既有支持分类不变；新增条件为静态证据，运行成熟度待评。


**更新：2026-11-23，rc.4／rc.5及0.2.3-alpha.1／alpha.2。**Timeline报告与Messages搜索有额外token费用，仍未确认整项任务统一预算上限。[Timeline契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/timeline/README.zh.md)、[按模型选择搜索](https://github.com/deepseek-ai/deepseek-harness/blob/9c2670d3bce5275e0d1610272958121af87787bb/docs/upgrade-guide/v0.2.2-rc.4/web-search-deepseek-model-default/guide.zh.md)。主归属与既有支持分类保留，新增条件的运行成熟度待评。


<a id="cap-dep-01"></a>

### CAP-DEP-01 · 本地运行与受控远程 Web 入口

主归属：[12 平台能力](#dimension-12)。支持状态：**支持**；证据：**仅文档**；实现归属：默认插件／外部平台。

条件为Web／Desktop；指定监听、TLS／代理配置。公告 URL、Host 校验与身份认证各自独立；证书生命周期仍需外部运维。

依据：[远程部署指南][public-deploy]、[浏览器连接与鉴权][connection]。后续核验：在目标反向代理和多访问者条件下，哪个组件负责身份和会话隔离？

**更新：2026-11-02，0.2.2-alpha.2／`f3803c96974ad4a94195fb97e5c637e9c2a3afe3`。** Node>=24.9；SSH协议2→3，客户端／helper／worker同步升级，握手校验版本与摘要。网络部署须补HTTP目标限制。[CLI manifest](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/apps/cli/package.json)、[SSH 协议](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/ssh/ssh/src/protocol.ts)、[helper 握手](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/ssh/ssh/src/helper.ts)、[HTTP Fetch 契约](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/web/web-fetch-http/README.zh.md) 支持状态与主归属不变，限制仅作用于标注路径；无运行验证。[本周报告](releases/v0.2.2-alpha.2.md)。


**更新：2026-11-16，0.2.2-rc.2／rc.3。**可选侧栏终端依赖Web／Desktop控制服务，LiveShare另需部署外部服务，不类推Headless。[终端契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/experimental/terminal-panel/README.zh.md)、[LiveShare边界](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/experimental/liveshare/README.zh.md)。主归属与既有支持分类不变；新增条件为静态证据，运行成熟度待评。


**更新：2026-11-23，rc.4／rc.5及0.2.3-alpha.1／alpha.2。**alpha.2宿主Node要求^24.22.3 || >=26.13.1，排除25.x；内置运行时版本仅按官方说明，未验二进制。[Node迁移说明](https://github.com/deepseek-ai/deepseek-harness/blob/4b399c39a6d1479cd84ca591b4d7c88e24d38a96/docs/upgrade-guide/v0.2.3-alpha.1/node-24-22-3/guide.zh.md)、[根manifest](https://github.com/deepseek-ai/deepseek-harness/blob/4b399c39a6d1479cd84ca591b4d7c88e24d38a96/package.json)。主归属与既有支持分类保留，新增条件的运行成熟度待评。


**更新：2026-12-07，0.2.3-alpha.4。**Environment把支持的工具移到SSH主机，不搬走模型、日志或整个Web工作台；Node、主机信任与沙箱依赖、协议迁移均需验证。[工具环境](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/tool-environment/README.zh.md)。支持分类和唯一主归属保留，新增条件为静态证据，运行成熟度待评。


<a id="cap-dep-02"></a>


**更新：2026-12-14，0.3.0-alpha.1／rc.1。**执行环境更名exec-host，旧包／配置／日志字段需迁移，远端未指定Node时改用受管理运行时。实际主机、工作目录、文件边界和本地界面仍需分开核验，未连接SSH。[执行主机迁移](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/docs/upgrade-guide/v0.2.3-alpha.4/exec-host-rename/guide.zh.md)、[Node准备](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/docs/upgrade-guide/v0.2.3-alpha.4/exec-host-ssh-node-runtime/guide.zh.md)。 支持分类及唯一主归属保留；本期不增加运行成熟度结论。[本期报告](releases/v0.3.0-rc.1.md)。

### CAP-DEP-02 · 企业 Agent 发布与治理生命周期

主归属：[12 平台能力](#dimension-12)。支持状态：**待确认**；证据：**仅文档**；实现归属：外部平台（实现待确认）。

条件为组织内注册、评估、审批、部署与下线。本地插件管理不能直接证明已有企业平台治理；外置功能未覆盖不构成 harness 产品失败。

依据：[产品说明][readme]、[插件管理说明][plugin-manager]、[安全声明][safety]。后续核验：官方是否提供此类产品范围，还是应由接入平台负责？

[architecture]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/docs/architecture.zh.md
[auto-review]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/auto-review/README.zh.md
[base]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/bundle/base/cordis.patch.yml
[claude-hooks]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/hooks-claude-code/README.zh.md
[compaction]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/compaction/compaction-basic/README.zh.md
[connection]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/client/connection/README.zh.md
[credentials]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/credentials/credentials-local/README.zh.md
[cwd]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/session/tool-working-directory/src/index.ts
[file-api]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/api/session-controller/src/media-references.ts
[format]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/docs/session-format-status.zh.md
[goal]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/goal/goal-round-driver/README.zh.md
[hooks]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/hooks-codex/README.zh.md
[identity]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/identity/anonymous-user-id/README.zh.md
[lifecycle]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/docs/agent-lifecycle.zh.md
[llm]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/llm/llm-deepseek/src/config.ts
[loop]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/core/agent-loop/README.zh.md
[loop-source]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/core/agent-loop/src/agent.ts
[mcp]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/mcp/mcp-client/README.zh.md
[memory]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/docs/user/guide/mcp-memory.zh.md
[otel]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/session/session-telemetry-otel/README.zh.md
[packages]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/README.md
[permission]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/interaction/permission-presets/README.zh.md
[pi-ai]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/llm/llm-pi-ai/README.zh.md
[plan]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/plan/plan-mode/README.zh.md
[plugin-manager]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/boot/plugin-manager/README.zh.md
[present]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/deliverables/tool-present/README.zh.md
[present-decision]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/.agents/notes/implemented/feature/2026-09-08-present-workspace-source-files.zh.md
[present-test]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/apps/web/tests/present.e2e.ts
[profile]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/boot/app-boot/src/profile.ts
[public-deploy]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/docs/user/guide/public-deployments.zh.md
[readme]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/README.zh.md
[repair]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/core/session/src/repair.ts
[resume-test]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/core/agent-loop/tests/resume.spec.ts
[safety]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/SAFETY.zh.md
[sandbox]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/sandbox/sandbox-local/README.zh.md
[schedule]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/schedule/schedule/README.zh.md
[sdk]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/sdk/client/README.zh.md
[sdk-minimal]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/bundle/sdk-minimal/cordis.patch.yml
[sdk-run]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/sdk/client/src/api.ts
[sdk-wait]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/sdk/server/src/server.ts
[session-log]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/session/session-log-deepseek/README.zh.md
[session-search]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/session-search/README.zh.md
[skills]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/skill/skill-filesystem/README.zh.md
[stats]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/session/session-stats/README.zh.md
[subagent]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/docs/subsystems/subagent.zh.md
[team]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/agent-team/README.zh.md
[team-source]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/agent-team/src/index.ts
[telemetry]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/client/product-analytics/README.zh.md
[testing]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/docs/testing.zh.md
[web]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/bundle/web-app/cordis.patch.yml
[web-guide]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/docs/user/guide/index.zh.md
[webhook]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/webhook-github/README.zh.md
[zip]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/session-query/session-log-export/src/index.ts
