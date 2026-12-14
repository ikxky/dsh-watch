# 插件能为用户增加哪些能力

**先确定工作缺少什么，再选择扩展。** 常用 Web 工作台本身已有文件与终端工具、计划、长目标、压缩、子代理、文件卡片和提醒；不需要把可选插件全部开启才形成可用的任务流程。可选能力更适合按需补齐：找回旧工作、保持终端任务、组织多个助手，或改善输入与阅读体验。[默认会话配置][standard]

下文说明用户能增加什么能力，以及开启后需要接受的条件。插件在[14维评测框架](CAPABILITY-MAP.md)中作为能力实现依据；逐项支持状态与待验证问题只在[文末能力证据索引](CAPABILITY-MAP.md#evidence-index)维护。默认配置、版本比较和发行包证据仍由本页承载，避免重复登记。本轮核查 **2026-12-14（北京时间期次）**，新增 **v0.3.0-alpha.1／rc.1** 两个预发布，按alpha.4→alpha.1→rc.1逐段比较。最新固定提交为 `bb6cdc38265d7e445b9ae6e18ff025cc918a9b87`；npm alpha／next／latest分别为0.3.0-alpha.1／0.3.0-rc.1／0.2.2-rc.5，渠道不代表稳定性。迁移与验证范围见[本期报告](releases/v0.3.0-rc.1.md)。历史条件保留，静态证据不作为运行成熟度验证。

## 想让助手找回之前做过的工作

**用户要继续一个旧问题时，助手能自己寻找上下文吗？** 可选会话搜索让 Agent 检索当前工作区的历史会话，适合查找早先讨论过的材料和决定。它需要先启用；用户在侧栏搜索会话与 Agent 获得检索工具是两种体验。

如果希望在多个任务中长期保存事实，还需要连接外部记忆服务。官方给出的记忆配置是默认关闭的示例，服务安装、身份、数据保留、冲突处理和删除由提供方及接入产品负责。搜索到历史记录不代表它已经形成可信、永久有效的业务知识，仍需查看出处和适用时间。

会话搜索启用后给多个会话模式增加全局只读工具，连精简模式也会变化；外部记忆则引入独立服务和数据生命周期。选型时应先回答“希望回忆哪些工作、谁可见、何时失效”，再决定是否需要两者。依据：[会话搜索][search]、[外部记忆指南][memory]；后续问题见[工作空间与历史材料](CAPABILITY-MAP.md#dimension-05)。

## 想保持一个终端任务，或让多个助手分工

**长时间运行的工具工作和并行分工，需要哪些额外能力？** 可选持久终端给 Agent 提供可持续使用的终端工具；它与 Web 里已有的用户终端入口需要分开看。启用后会向各会话模式提供全局工具，所以不能把变更理解为只影响当前一个任务。具体工作能否安全取消、恢复，仍要按工具和进程确认。[持久终端说明][terminal]

Team 可用于研究任务板、依赖和助手间消息，让一个主助手组织多个成员。它是默认关闭的实验能力；消息被接纳不代表任务完成，成员退出和冲突任务仍需要明确负责人。对业务使用，应该先确定拆分方式、合并者和验收者，再引入分工。[Team 说明][team]、[协作边界](CAPABILITY-MAP.md#dimension-12)

如果已有 Codex 或 Claude Code 使用环境，可研究把它们作为外部子代理。官方桥接包需要按需安装，相应外部运行时与认证不会因安装 dsh 自动具备。它们的模型覆盖、工具过滤和持续会话能力也不能按内置子代理一概承诺。[按需目录][on-demand]

## 想更方便地输入、阅读和整理会话

**扩展能减少哪些日常操作，又会新增什么代价？** 随附可选项中包括语音输入、思考内容翻译和全提示词标题。它们可供需要这些体验的使用者选择，均未被当前默认模板选中；本项目未运行语音输入，也未验证其识别效果或服务条件。[可选目录][profile]

翻译开启后，展开的思考内容可能发送给翻译服务。默认使用 Bing，也可选择 Google 或需显式配置的 DeepSeek；不能默认认为翻译发生在本机，或某服务不可用时一定自动回退。用户是否愿意把这些内容发到所选服务，应当是开启前可理解的选择。[翻译说明][translation]

默认标题依据首条提示词生成；可选的全提示词标题会替换它，改变标题生成所依据的内容。当前首提示词标题的输出上限已从64改为4096，但上限不等于每次实际用量，普通 SDK 程序入口也关闭了该标题插件。它提醒产品方把辅助体验的调用与主任务成本一起考虑。[标题替换][title]、[基础配置][base]、[普通 SDK 配置][sdk]

<a id="review"></a>

## 想减少人工审批，或沿用已有工作规则

**哪些重复判断可以辅助，哪些决定仍需要明确负责人？** 实验性 Auto review 会用当前模型审查工具权限请求，可能在评审后以更宽权限执行。它默认关闭、会增加模型调用，也可能误判；评审内容并非全部持久化，且不覆盖所有直接程序效果。适合研究审批体验，现有证据不足以让它承担企业强制策略和完整审计。[Auto review 说明][auto-review]

已有 Codex 或 Claude 命令规则时，可以显式配置命令挂钩桥接，在相应执行环节调用外部命令。但只支持已声明的子集，配置失败可能警告后继续。若业务规定某类动作必须被阻止，就要先确认失败时是否继续、谁能修改规则、如何留下批准记录。桥接能力存在，并不表示这些组织约束已交付。[Codex 规则桥接][hooks]、[Claude 规则桥接][claude-hooks]

## 想接入自己的业务工具和模型

**增加一个连接组件后，就能访问业务系统了吗？** dsh 随附外部工具与模型的接入能力，但仍需配置具体服务、凭据和端点。MCP 负责连接外部工具和资源；其他模型由相应适配器配置路由。两者都可能处于“组件已加载、目标服务尚未接通”的状态。[MCP 说明][mcp]、[其他模型配置][pi-ai]

这类扩展更接近一项集成工作。产品方需要说明用户能访问什么、哪些调用会修改外部数据、连接失败后如何恢复，以及选择模型后哪些功能仍可使用。本轮没有验证任何第三方服务可用性；详细边界见[资源使用](CAPABILITY-MAP.md#dimension-12)。

## 2026-10-19：网页服务与自定义插件来源

**网页搜索能选择什么？** rc.2 随基础组合注册 Search／Fetch API 提供者，但默认选择仍是 `deepseek-official`／`http`；在网页搜索设置启用新 API 后才切换。新 Search 默认 `sendOriginalQuestion: true`，除查询外可发送最近用户提示的文本（折叠空白、截取128字符）；没有对应提示或关闭此配置时不带该字段。Fetch 将 URL 交给远端服务，返回 Markdown，不提供目标真实状态码或最终重定向 URL，无自动重试和提供者回退。它属于官方随包、需配置并依赖外部服务的能力，不是所有用户默认调用新 API。[Search／Fetch 固定说明](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/web/web-deepseek-api/README.zh.md)、[rc.2 基础配置](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/bundle/base/cordis.patch.yml)

**插件发现是不是官方市场？** 自定义市场是随包关闭的实验组合，无官方索引，默认 `indexes: []`；只有用户启用并添加源才获取市场内容。Creator 的 `plugin_market` 只读发现，安装是独立操作并有自己的权限条件。市场条目为第三方声明，索引无签名；能发现、版本范围匹配和可安全运行分别判断。[自定义市场](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/boot/plugin-market/README.zh.md)、[市场组合](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/experimental/plugin-market-bundle/README.zh.md)、[安装工具权限](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/boot/plugin-manager/src/tools.ts)

**升级现有组合要检查什么？** alpha.3 的 Web／Desktop 已保存凭据优先于环境／`.env`，Headless 默认禁用保存凭据；自定义 profile 仍看实际叠加。alpha.4 的兼容判断优先 `engines.dsh`，没有声明时才用 dsh peer 依赖；声明不构成运行兼容实测。`--from-default-profile` 重建会替换已有配置、插件和设置，不能当作无损合并。[凭据优先级](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/credentials/credentials-local/README.zh.md)、[Headless 配置](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/bundle/headless/cordis.patch.yml)、[兼容判断源码](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/boot/app-boot/src/plugin-compatibility.ts)、[alpha.3 发布](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.1-alpha.3)

alpha.3 的 SDK Minimal 增图片读取、token meter、自动压缩和图片卸载，默认 Full access 不变；Web Minimal 增图片读取和压缩／手动命令。Node PTC 的 `persistent-in-memory` 需显式开启，默认仍 `per-call`；内存尽力保留，重启、取消、超时等会清空，没有空闲过期机制，不是持久工作流。pi-ai manifest 现为 `^1.1.0`，Azure 旧提供方名 `azure-openai-responses` 需迁为 `azure`。这些条件应由接入产品分别验证。[Minimal 配置](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/bundle/sdk-minimal/cordis.patch.yml)、[PTC 内存模式契约](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/ptc-runtime/ptc-runtime-node/README.zh.md)、[pi-ai manifest](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/llm/llm-pi-ai/package.json)、[本周报告](releases/v0.2.1-rc.2.md)

## 2026-10-26：入口插件、模型发现与事件更新

Web默认增加 `ui-entry-customization`，浏览进入主列表，创建准备可审阅Creator草稿；不自动发送或安装。可选关闭组合仍12项、preset文件与rc.2一致。空白会话会被复用，已加载Agent可能保留旧preset装配，配置更新需核对实际会话。[Web 默认组合](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/bundle/web-app/cordis.patch.yml)、[更多菜单与草稿](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/client/ui-entry-customization/README.zh.md)、[随附可选清单](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/boot/app-boot/src/profile.ts)、[空白会话迁移指南](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/docs/upgrade-guide/v0.2.1-rc.2/new-session-blank-reuse/guide.zh.md)

API Key官方路由仅在官方origin且目录未自定义时跟随远端 `/models`，没有密钥不发请求；最低客户端版本决定部分模型准入。Desktop增加导航／菜单／模式／发送状态事件，普通Web不装配采集；事件不含提示词回复字段，产品点击不等于业务成果。[API Key 动态目录](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/llm/llm-deepseek-api-key/README.md)、[Desktop 事件边界](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/client/product-analytics/README.zh.md)

组件按主tag `dsh-v0.2.1-rc.3`／`1f81c047fc48fa190a683e469daa699857e9afe8`及manifest记录，无独立插件发版推断；当前结论来自固定源码和下方有限归档样本。历史默认值及差异继续保留。

## 2026-11-02 · alpha线供给、网络和迁移

**先看默认能力的边界变化。** base仍选择 `http` Fetch，现不再筛选公网／固定连接；内网、loopback和metadata不由地址类别策略阻断，实际可达性需部署控制。base与policy旧注释保留了相反描述，按实现和README记录冲突。新DeepSeek API选择开关不能代替本地HTTP路径的治理。[HTTP Fetch 契约](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/web/web-fetch-http/README.zh.md)、[HTTP 传输实现](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/web/web-fetch-http/src/provider.ts)、[URL 策略](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/web/web-fetch-http/src/policy.ts)、[基础组合](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/bundle/base/cordis.patch.yml)

**供给分类。** `dsh-official-bundles` 的OPTIONAL为16项：个性化推荐、Computer Use、会话搜索、Ralph、持久终端、Badge Skill、全提示词标题、Team、语音、思考翻译、Auto review、Inspector、LiveShare、自定义插件索引、Worktree、Forge。均未被随附模板选中；持久终端没有插件页开关，应单看组合条件。ON_DEMAND仍仅Claude Code／Codex。Forge与推荐默认关闭，统计UI需显式挂载；OAR不在两份官方名单内，只能按源码显式组合，不当作默认或一键可选。[官方供给清单](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/util/official-bundles/src/bundles.ts)、[Forge／工作树](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/forge-bundle/README.zh.md)、[个性化推荐](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/personalized-recommendations/README.zh.md)、[统计界面](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/client-ui-stats/README.zh.md)、[OAR 边界](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/subagent-oar/README.zh.md)

release称Ralph／search不再列为实验，但固定EXPERIMENTAL_BUNDLES仍有二者，暂不裁定分类；支持、证据与成熟度分开。插件更新可尝试恢复旧版本，但不是事务；Host插件代码在进程内、工作区沙箱之外，依赖脚本审批与会话工具批准也分开。[实验标记清单](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/util/official-bundles/src/plugin-manager.ts)、[插件生命周期](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/boot/plugin-manager/README.md)

**外部CLI。** OAR不使用DSH子进程沙箱或后代清理、不桥接原生审批；Claude权限参数省略会继承bypass。原生认证与运行时另行提供，无继续／恢复、进度流或副作用回滚。原有Codex／Claude官方按需桥接包不能被替换描述为OAR。[OAR 边界](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/experimental/subagent-oar/README.zh.md)

**版本纪律。** alpha线Node要求>=24.9，工具执行器／旧mode、异步projection handle及SSH协议2→3需同步迁移；PTC取消改ABORTED不等于回滚，VM context不隔离。组件以主tag和manifest为据，无独立插件release推断。[CLI manifest](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/apps/cli/package.json)、[执行器迁移](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/docs/upgrade-guide/v0.2.1-rc.2/tool-executor-plugins/guide.zh.md)、[投影句柄迁移](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/docs/upgrade-guide/v0.2.1-rc.2/session-projection-handles/guide.zh.md)、[SSH 协议](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/ssh/ssh/src/protocol.ts)、[PTC 模式](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/packages/ptc-runtime/ptc-runtime-node/README.zh.md)、[取消分类](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/docs/upgrade-guide/v0.2.1-rc.3/ptc-caller-cancellation/guide.zh.md)。RC支线不套用这些新增条件。

## 2026-11-09 · 默认防护、SDK与宿主自动化

| 供给／入口 | 当前条件及相对alpha.2变化 |
|---|---|
| 核心／默认组合 | base观察策略行改为disabled:true；工具schema及base的applyPatch:false。Web standard／ptc／cordis同为false。文件沙箱与Review仍保留。 |
| 完整SDK默认插件 | sdk-app显式启用tool-plugin-manager；HMR仍关闭，配置变更重启生效。调度、问答、交付等装配在alpha.2已存在。sdk-minimal本周配置无差异。 |
| 宿主自动化 | Web默认服务与完整SDK调度接入；标准／创造／PTC按预设暴露，委派调用拒绝。Host管理无任务级授权，回执只证明持久入队。 |
| 随附官方可选 | OPTIONAL_BUNDLES由16变15：CUA移入按需；默认模板仍不选择这些组合。独立worktree仍在列表，Web卡片隐藏；Forge可同时启用面板与工具，旧选择不自动移除。 |
| 官方按需／外部平台 | ON_DEMAND_BUNDLES由2变3：Claude、Codex、CUA。安装包、外部CLI／系统权限和实际可用性分开；本项目未安装。 |
| 需配置／第三方 | 自定义索引组合默认关闭、indexes=[]；添加源才读取，发现不授权安装，private:true过滤不等于安全审查。名称、过滤和独立官方列表导出已在alpha.2。 |

[base配置](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/bundle/base/cordis.patch.yml)、[文件工具源码](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/fs/tool-fs/src/index.ts)、[Web Standard配置](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/bundle/web-app/presets/standard.patch.yml)、[SDK组合](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/bundle/sdk-app/cordis.patch.yml)、[官方供给列表](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/util/official-bundles/src/bundles.ts)、[工作树迁移](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/docs/upgrade-guide/v0.2.2-alpha.2/forge-worktree-entry/guide.zh.md)、[自定义索引契约](https://github.com/deepseek-ai/deepseek-harness/blob/66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db/packages/boot/plugin-market/README.zh.md)。

**版本冲突和迁移：**迁移指南仍写applyPatch:true，而源码及两个版本npm配置为false；Ralph／search从实验列表移除的发行说明也与固定EXPERIMENTAL_BUNDLES相冲突。保持逐版本条件，不把标签变化视作成熟度验证。Loader的EntryTree.commit／Include journal、投影changes数组是alpha.3新增迁移；Node≥24.9、工具resolve/executable及执行器拆分已在alpha.2。完整证据只在[本周报告](releases/v0.2.2-rc.1.md)展开。插件未取得独立发布证据时，按本tag／commit和manifest记录，不虚构独立版本。

## 2026-11-16 · 默认装配与可选能力的条件

| 能力层次 | rc.2／rc.3状态 | 用户与集成影响 |
|---|---|---|
| 核心／基础组合 | rc.2搜索默认DeepSeek Search API；HTTP抓取仍原提供者 | 凭据路径、原问题附带与网络范围分别确认 |
| 随包、默认加载 | Team组件进base，Web含UI；MCP管理器进Web | 新会话Team模式仍默认关闭；管理器不提供OAuth组织治理 |
| 随包、按入口／预设加载 | Office kit／skill在Web和普通SDK，工具在standard／PTC等相应配置 | 自定义预设需迁移；解析使用宿主权限，sdk-minimal不类推 |
| 官方可选、默认关闭 | terminal-panel、LiveShare、CUA等；rc.3另增历史导入 | 开启终端后readUserTerminals默认true；LiveShare还需外部服务；导入owner-only |
| 官方按需 | rc.2／rc.3均2项 | 外部CLI桥接仍需各自运行时与凭据，未验证外部平台 |
| 第三方／外部平台 | 不计入官方默认能力 | 索引来源不等于官方背书，生命周期与服务可用性独立核验 |

rc.2随包可选15项、按需2项，CUA回归随包、旧实验Team组合退役；rc.3可选16项、按需仍2项。名称、目录分类、加载和实际工具权限分开判断，无独立发布证据的插件沿用主tag／commit及manifest版本。[rc.2供给目录](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/util/official-bundles/src/bundles.ts)、[rc.3供给目录](https://github.com/deepseek-ai/deepseek-harness/blob/38a6a5c965aa99ab525161efb7cc5cf1fe62fced/packages/util/official-bundles/src/bundles.ts)、[基础配置](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/bundle/base/cordis.patch.yml)、[Web配置](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/bundle/web-app/cordis.patch.yml)。

终端接管后Agent只读，工具关闭记录不结束人类已接管shell。归档会话可删除满足条件的创建工作树，默认不保留；Office不在Shell／PTC沙箱中解析。历史导入是冷写会话，继续会话时才正常调用配置模型；缺失附件、重复与部分写入需要用户核对。[终端契约](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/packages/experimental/terminal-panel/README.zh.md)、[归档工作树迁移](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/docs/upgrade-guide/v0.2.2-rc.1/archive-worktrees/guide.zh.md)、[Office工具迁移](https://github.com/deepseek-ai/deepseek-harness/blob/ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c/docs/upgrade-guide/v0.2.2-alpha.3/office-operation-tools/guide.zh.md)、[历史导入契约](https://github.com/deepseek-ai/deepseek-harness/blob/38a6a5c965aa99ab525161efb7cc5cf1fe62fced/packages/experimental/deepseek-chat-import/README.zh.md)。

接口迁移包括子代理名称／catalog格式、Team owner字段、Session.append批量重载、MCP动态注册撤回与PTC按超时计算的总调用额度。LiveShare为受信共享而非租户隔离。完整适用条件与场景判断只在[本期相邻版本报告](releases/v0.2.2-rc.3.md)展开；新插件名称不作为成熟度证据。

## 2026-11-23 · 供给、默认状态与外部平台

| 分类 | 本期状态 | 采用条件 |
|---|---|---|
| 核心与基础组合 | rc.5按模型路由选择搜索；alpha.1统一DeepSeek鉴权、默认Node PTC内存保留 | 自定义凭据与工具包装器须迁移；非持久执行 |
| 默认加载／启用 | 个性化推荐迁入Web与普通SDK；MCP账号能力进入相应Web装配 | 旧profile及用户关闭设置另核；账号作用域仍需治理 |
| 官方随包可选 | alpha.1／alpha.2为17项：新增Timeline与cua-mcp，旧推荐组合退役；原按需目录仍2项 | Timeline、持久终端等默认关闭；随包不等于运行 |
| 官方可选、另行安装配置 | Linear、Notion、腾讯文档、飞书、企业微信、腾讯会议、钉钉 | 不在上述17项与2项目录中；对应外部平台授权与依赖独立 |
| 显式替换后端 | 实验Session SQLite随CLI依赖提供，默认JSONL不变 | 首次读取可写入迁移数据，所有写者需协调；不同于查询索引／领域KV |
| 第三方扩展 | 本期不纳入评测 | Git索引支持不代表来源可信，也不扩大公开研究范围 |

[官方供给目录](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/util/official-bundles/src/bundles.ts)、[基础配置](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/bundle/base/cordis.patch.yml)、[Web配置](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/bundle/web-app/cordis.patch.yml)、[SDK配置](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/bundle/sdk-app/cordis.patch.yml)、[官方连接器分组](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/connector/README.zh.md)、[SQLite会话持久化](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/session/session-persistence-sqlite/README.zh.md)。

官方MCP连接器由托管服务提供工具，默认按需加载，依赖Web／Desktop管理器和授权；关闭或本地退出不代表远程撤权。CLI连接器依赖宿主平台与账号：企业微信固定@wecom/cli 1.3.4，共用终端默认机器人配置，关闭插件不删授权；飞书和腾讯会议有安装脚本审批条件，腾讯会议脚本会影响本机既有登录，钉钉还需组织允许CLI访问。上述仅为官方文档中的采用边界，本期未安装、授权或执行。[官方连接器分组](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/connector/README.zh.md)、[企业微信契约](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/connector/wecom/README.zh.md)、[MCP管理器](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/mcp/mcp-manager/README.zh.md)。

Web远程登录入口需独立确认网络／TLS与owner凭据分享范围；可选Forge的GitLab提供方使用Host已登录的glab，外部写权限不随会话Shell位置变化。[远程登录与配对](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/client/remote-connection/README.zh.md)、[Forge GitLab提供方](https://github.com/deepseek-ai/deepseek-harness/blob/d98f5d68519215da48f3002da2cb9c9d2068d81d/packages/experimental/forge-gitlab/README.zh.md)。

Timeline启用后可替代Todo并额外生成报告，重开恢复可见投影而非外部执行。新增供给的版本按主tag／commit与manifest登记，没有独立发布证据就不虚构独立版本。具体接口与场景限制见[本期相邻版本报告](releases/v0.2.3-alpha.2.md)。

## 2026-11-30 · IM入站、语音数据流与供给变化

以下均绑定v0.2.3-alpha.3／`841f76d3c51966375ebed9b25512ebce4ac02079`，插件包版本按主版本记录，不推定独立稳定版本。

| 供给类别 | 本期现状 | 默认与依赖 |
|---|---|---|
| 核心／默认组合 | tool-fs的applyPatch未设置时跟随edit；普通SDK增加cordis_inspect和MCP管理器 | minimal例外、显式覆盖保留；SDK启动OAuth需另有网页入口和保存授权 |
| 随安装提供、默认关闭 | OPTIONAL_BUNDLES由17增至20：新增Office只读预览、朗读、连接器管理页 | 功能启用、账号和平台支持分别判断；不是全部出厂启用 |
| 官方另行安装、需配置 | IM组合及侧栏分支对话 | IM不在20项清单中；sources为空、无defaultDispatch时不投递任务 |
| IM组合内部适配器 | 飞书/Lark长连接；QQ随组合提供但默认关闭 | 两者需平台应用与准入；组合未含企业微信入站 |
| 官方业务连接器 | 飞书、企业微信、钉钉、腾讯会议、Notion、腾讯文档、Linear，共7项 | 单独安装配置；管理页新增不改变外部账号授权责任 |
| 官方按需／外部平台 | Claude Code、Codex子代理仍2项；平台身份及服务由各提供方承担 | 不将这些外部产品算作dsh核心或本期新增 |
| 第三方 | 本期不纳入官方插件核查 | 不读取私有索引或项目资料 |

[固定供给目录](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/util/official-bundles/src/bundles.ts)、[IM组合](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/im-bundle/cordis.patch.yml)、[SDK配置](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/bundle/sdk-app/cordis.patch.yml)。

已启用语音输入且未保存明确识别服务时，auto按DeepSeek云端、本地SenseVoice排序；有凭据会发生录音外发与计费。朗读将回复按段提交云端合成；Office只读预览依赖Desktop支持，不提供编辑／保存。[语音迁移](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/docs/upgrade-guide/v0.2.3-alpha.2/voice-input-cloud-default/guide.zh.md)、[朗读](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/read-aloud-bundle/README.zh.md)、[Office预览](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/experimental/office-frame-forwarding-bundle/README.zh.md)。

工具注册表替换执行器、document_*工具改名、React 19及UI插槽迁移会影响自定义插件和允许列表。SQLite仍是实验选配，schema升级和recovery默认行为需先审备份回退。IM共享会话、去重及不确定发送边界集中见[本期报告](releases/v0.2.3-alpha.3.md)；没有运行装配或真实平台验证。

## 2026-12-07 · 续跑、环境与机器人管理

本期绑定v0.2.3-alpha.4／`da0d9842537f4ce472691d53ad9467eaa5a0b0a8`，仍是预发布。未取得独立版本依据的插件按主tag与manifest记录。

| 供给与默认 | 本期变化 | 使用边界 |
|---|---|---|
| 随附可选、默认关闭 | OPTIONAL由20增至22，新增session-auto-resume和client-ui-environment | 续跑先标记再重启续接；Environment清单与README的GUI卡片说明存在差异，暂按配置启用条件判断 |
| 官方另装IM组合 | 静态适配器改为IM接入服务、管理页及飞书/Lark／QQ平台注册 | 无机器人不运行适配器；无dispatch不投递Agent；密钥与准入按机器人保存 |
| 官方另装适配器 | Telegram支持源码及持久存储桥接新增 | 当前IM组合和机器人页面不挂载，还需来源规则；未验证真实平台 |
| 核心／默认组合 | Session服务拆包；日志字段默认投官方域，其他主机需显式允许 | 自定义装配、日志和遥测设置分别迁移；不是所有上传关闭 |
| 官方按需与外部平台 | 按需子代理仍2项，业务连接器仍7项 | IM机器人身份与CLI／MCP账号互不替代；未纳入第三方插件研究 |

[供给目录](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/util/official-bundles/src/bundles.ts)、[续跑](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/session-auto-resume/README.zh.md)、[Environment入口](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/client-ui-environment/README.zh.md)、[IM装配](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/im-bundle/cordis.patch.yml)、[Telegram条件](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/im-telegram-store/README.zh.md)。

会话续跑的policy默认resume、unsettledPolicy默认ask，只在bundle启用后适用；它开始新轮次，不延续旧进程。IM每来源分派不能推导每聊天隔离。PTC源码给模型重建提醒，SSH协议1.0与旧协议3不可共用同一显式守护进程路径。详情与待验证事项集中见[本期报告](releases/v0.2.3-alpha.4.md)。

## 2026-12-14 · 默认导入、SDK预设与Rewind退出

| 组成 | 版本变化与默认状态 | 条件与边界 |
|---|---|---|
| DeepSeek会话导入 | alpha.1起移出随附可选清单，Web／Desktop默认挂载插件 | owner操作；设置入口、账号导出／ZIP上传，一次性且取消保留已写内容；非Web需配置 |
| sdk-preset | 新随发行profile，显式选择base＋sdk-app＋sdk-preset | 五个同源预设与热重载；每进程一个默认预设，原sdk／sdk-minimal不自动替换 |
| 随附可选 | alpha.4的22项变为alpha.1／rc.1的21项 | 导入不再是bundle；Environment改名client-ui-exec-host，仍需启用 |
| 官方另装 | 按需子代理仍2项、业务连接器仍7项；IM另装 | IM配置的平台注册仍为飞书/Lark与QQ；Telegram不因累计说明而成为默认接入 |
| Rewind | alpha.1另装实验bundle；rc.1删除包、服务与Remote | 不是随附清单减一；依赖者清理引用，旧rewind-origin会话可读，未引用者不受影响 |
| PTC运行时 | disableNodeApi默认false；自定义bootstrap需协议6 | API面收敛不替代沙箱，per-call不支持该开关 |
| 第三方dsh-context | v0.94.1维护者记录rc.1文件打开接口兼容 | 不属于官方包，不声称默认启用或本项目Web验收；不追踪其全部功能 |

主证据：[供给目录](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/util/official-bundles/src/bundles.ts)、[导入默认迁移](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/docs/upgrade-guide/v0.2.3-alpha.4/deepseek-chat-import-bundle-retired/guide.zh.md)、[SDK预设](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/packages/bundle/sdk-preset/README.zh.md)、[Rewind移除](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/docs/upgrade-guide/v0.3.0-alpha.1/client-ui-rewind-removed/guide.zh.md)、[第三方兼容记录](https://github.com/bowenliang123/dsh-context/releases/tag/v0.94.1)。Agent／SessionData、exec-host和PTC迁移及适用条件见[本期报告](releases/v0.3.0-rc.1.md)。没有独立版本的官方插件按对应主tag／commit登记，不把第三方推荐关系写成官方归属。

## 决定开启之前，先看影响范围

插件可以由设置中的插件管理器选择，但供给方式不同：有些随安装提供而默认关闭，有些需另行安装，有些还需外部服务和认证。一次配置变化也可能影响多个会话，而不只改变当前对话。具体开关、安装步骤和可用工具应以实际版本为准；本项目只核对了配置与发行内容。

除了是否多一个按钮，还应看三个实际变化：助手能接触哪些资源；是否增加外部服务或调用费用；是否改变人工确认与日志外发。文件成果的带走和保留方式也不能由“装有文件插件”推断，见[成果交付](CAPABILITY-MAP.md#dimension-05)。

<a id="data-channels"></a>

### 数据发送要按功能分别判断

当前会话日志、显式反馈、包清单、Desktop 产品交互采集及可选 Search／Fetch API 是不同通道。新 API 的字段条件见上节；已发送消息的凭据显示遮罩不等于出站脱敏。Desktop 默认装配产品交互采集，普通 Web 不装配；官方规定的交互事件字段不含提示词、回复或凭据，关闭新采集不会清空已排队导出。它不能与会话全文或反馈开关混称。依据：[交互采集][product-analytics]、[导出队列][product-exporter]；会话日志的独立默认行为见 [F-01](FINDINGS.md#f-01--默认-session-log-外发需要独立治理)。

## 配置与版本证据

以下供维护者复核，不是使用者需要逐项完成的安装清单。所有“默认”均指新配置且无用户覆盖；随包存在、被加载、已经接通服务是不同事实。

<a id="当前默认组成与重要例外"></a>

### 当前组成：入口差异、随附关闭清单与按需安装

**常用 Web。** standard 是默认会话模式，提供文件／Shell、Skills、计划、长期目标、压缩、子代理、工作流、文件卡片和提醒。程序化工具调用模式（PTC）改变工具呈现，并关闭该模式的 workflow；创造模式开放插件管理工具。minimal 在 alpha.3 起增加图片读取和压缩，仍以持久 Shell 为主要工具；宿主与全局扩展也可增加工具。依据：[standard][standard]、[PTC][ptc]、[创造模式][creator]、[minimal][minimal]。

**程序入口。** Headless 和普通 SDK 基于基础组合再叠加自己的配置；普通 SDK 关闭标题模型和热重载。SDK Minimal 使用独立组合，默认文件策略为 `danger-full-access`，不能套用基础组合的 `workspace-write + ask`；同时挂载 Session Log、包清单扩展和目录工具。该精简入口的 tag 与抽查 npm 配置一致。依据：[入口组合][profile]、[普通 SDK][sdk]、[SDK Minimal][sdk-minimal]、[对应发行元数据](https://registry.npmjs.org/@deepseek-ai/dsh-sdk-minimal/0.2.1-alpha.2)。权限名称不代表隔离实测。

**rc.2／rc.3历史的12个随附关闭组合。** rc.2 清单为会话搜索、Ralph、持久终端、Badge Skill、全提示词标题、Team、语音输入、思考翻译、Auto review、Inspector、自定义插件市场、Worktree；alpha.2 的11项历史清单保留在下方演进记录。当前清单依据：[rc.2 入口与可选清单](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/boot/app-boot/src/profile.ts)。源码将其列为随安装提供、未被默认模板选择、插件管理器中默认关闭；是否实验性另行判断。目录出现不等于本项目完整核验了每项用户体验。会话搜索提供5个全局只读工具，持久终端提供6个全局工具，启用后包括 minimal 在内的会话模式均会受到影响。依据：[随附列表][profile]、[CLI manifest][manifest]、[搜索][search]、[终端][terminal]。

**按需安装与第三方。** Codex、Claude Code 是官方按需子代理包，其 provider runtime 不随主分发安装；命令挂钩还需显式加载和配置路径。MCP memory 示例指向外部服务器，默认关闭，不能作为 dsh 默认长期记忆或官方背书。依据：[按需目录][on-demand]、[规则桥接][hooks]、[外部记忆][memory]。

**文件交付的独立边界。** 从首次公开文件卡片版本 v0.1.5-alpha.2 起，卡片引用源文件的语义就已存在。当前卡片支持预览及运行端打开／定位，无内置访问者下载入口，也不保留源文件副本；日志 ZIP 不携带卡片源文件字节。鉴权文件读取接口另有文件权限和响应大小约束。依据：[早期卡片说明][present-first]、[当前设计决策][present-decision]、[未运行的上游测试][present-test]、[日志导出][zip]、[文件读取][file-api]、[鉴权][connection]。产品判断见[05工作空间](CAPABILITY-MAP.md#dimension-05)，逐项状态只在[能力证据索引](CAPABILITY-MAP.md#evidence-index)维护。

**如何得出默认值。** 复核顺序为 profile → 有序 bundle → 配置补丁 → 会话 preset／条件／用户覆盖 → 插件 schema 与实现。Web 会先关闭部分基础工具，再按会话模式加载；补丁对目标行的 `config` 整体替换，不能假定深层合并。随包包括由生产依赖带来的组件，并非所有内容都位于 CLI 的归档中。依据：[profile][profile]、[基础配置][base]、[Web manifest][web-manifest]、[Web 配置][web]。

### 历史变化：版本怎样改变用户可见能力与集成条件

以下使用对应专题的上一已发布版本作为比较基准；最早的 rc.7 只建立当时基线。没有变化的插件名称也可能包含重要实现变更。

- **[v0.1.0-rc.7](releases/v0.1.0-rc.7.md)：** 已有基础与 Web 分层；基础层加载 Ralph，Web 再禁用；遥测组件虽然加载，模式默认关闭。仅数包或配置行无法判断最终能力。[基础配置][rc7-base]、[Web 配置][rc7-web]
- **[v0.1.3-alpha.1](releases/v0.1.3-alpha.1.md)：** 相对 v0.1.2-rc.1，基础插件行集合不变，Web 增加文件上传；会话句柄、异步创建和结算仍有破坏变更。该版抽样发行包不可取得，见下方证据。[Web 配置][a13-web]
- **[v0.1.6-alpha.1](releases/v0.1.6-alpha.1.md)：** 新增外部资源、图片卸载、Node 程序化工具与相应工作流，移除旧工作流 worker-thread；Ralph 默认关闭，Web 增终端入口。工具名称、异步初始化事件及 Session Log 默认值变化，会影响工作过程和数据外发；技术迁移为 PTC 重命名、`agent/session-start` → 异步 `agent/created`。[基础配置][a16-base]、[Web 配置][a16-web]
- **[v0.2.0-rc.2](releases/v0.2.0-rc.2.md)：** 相对 rc.1，基础和 Web 配置行无实质差异，但模型依赖 pi-ai 从 `^0.85.1` 到 `^0.87.1`，可能影响保存的模型选择；随附可选组合为 Team、语音、Auto review、Schedule 四项。[清单][rc20-profile]、[旧依赖][pi-before]、[新依赖][pi-after]
- **[v0.2.1-alpha.1](releases/v0.2.1-alpha.1.md)：** 提醒进入 Web 默认组合，旧可选 Schedule 自动清理，Inspector 进入可选清单；子路径元数据、活动／用量注册及 invariant 导出有破坏迁移。此版已按顺序加载独立会话配置，不能据此认定配置拆分始于本版。[Web 配置][a21-web]、[清单][a21-profile]
- **[v0.2.1-alpha.2](releases/v0.2.1-alpha.2.md)：** 随附关闭组合从4项增到11项，基础组合增加目录服务及工具、移走 Badge／Ralph 行；子代理移除 `backgroundMode` 配置。首提示词标题输出上限64 → 4096，主循环、工具呈现和 Team 也有实现变化。可选组合增多不能直接解释成默认权限扩大。[上版基础配置][a21-base]、[当前配置][base]、[普通 SDK][sdk]

- **[alpha.3→rc.2](releases/v0.2.1-rc.2.md)：** 凭据优先级和 Headless 默认存储改变，SDK resume／Minimal 图片压缩扩展；兼容规则转向 `engines.dsh`，自定义市场使随附关闭组合11→12；rc.2 增新网页 API 注册但不改变默认提供者。rc.1 累计摘要与实际相邻增量分开。

更早的会话存储、协议与生命周期变化见 [EVOLUTION](EVOLUTION.md)。

## 发行包核验与版本纪律

### 2026-12-14 · 0.3.0-alpha.1／rc.1静态发行样本

读取官方registry精确版本并只在内存中解析tarball：16个样本的SHA-512均匹配dist.integrity，包内manifest版本均一致；base、web-app、im-bundle两版共6份根cordis.patch.yml与固定源码逐字一致。没有执行脚本、安装依赖或调用包入口。包名按源码manifest确认；不存在的dsh-sdk查询返回404，实际SDK客户端样本为dsh-sdk-client。

| 官方包（@deepseek-ai/） | 精确版本 | tarball SHA-256 |
|---|---|---|
| [dsh](https://registry.npmjs.org/@deepseek-ai/dsh/-/dsh-0.3.0-alpha.1.tgz) | 0.3.0-alpha.1 | `7f46c8e27cb8e0f727842e88f6414448e25fc4f852c311d768d6a5dd250f7349` |
| [dsh-base](https://registry.npmjs.org/@deepseek-ai/dsh-base/-/dsh-base-0.3.0-alpha.1.tgz) | 0.3.0-alpha.1 | `4addc72635ffb5a374d46098ef255e91651dac1fff2e9f0c6b2ebf8cb2949549` |
| [dsh-agent-loop](https://registry.npmjs.org/@deepseek-ai/dsh-agent-loop/-/dsh-agent-loop-0.3.0-alpha.1.tgz) | 0.3.0-alpha.1 | `7f992f5b5b4a0a4c6bec49fb41b70977b75f820f234da44fc844918729a028f9` |
| [dsh-session-data](https://registry.npmjs.org/@deepseek-ai/dsh-session-data/-/dsh-session-data-0.3.0-alpha.1.tgz) | 0.3.0-alpha.1 | `385cd35f848dfca4f5dffc81cd9ce4636c7195ce9eb34b05b16198fa41d6599c` |
| [dsh-im-bundle](https://registry.npmjs.org/@deepseek-ai/dsh-im-bundle/-/dsh-im-bundle-0.3.0-alpha.1.tgz) | 0.3.0-alpha.1 | `9e5255a4c0d284d9fc520fd979ae177b207e4ea9b470b15f3a612a4f87c593bf` |
| [dsh-ptc-runtime-node](https://registry.npmjs.org/@deepseek-ai/dsh-ptc-runtime-node/-/dsh-ptc-runtime-node-0.3.0-alpha.1.tgz) | 0.3.0-alpha.1 | `7cc7649f0947eab1826da7371eda54572f439fb403442f5f9062db683ac2fb91` |
| [dsh](https://registry.npmjs.org/@deepseek-ai/dsh/-/dsh-0.3.0-rc.1.tgz) | 0.3.0-rc.1 | `e1b856b5a025603c7e17a675cff8e20c1192b8b05c1f58870a9282cf8ac9ee3f` |
| [dsh-base](https://registry.npmjs.org/@deepseek-ai/dsh-base/-/dsh-base-0.3.0-rc.1.tgz) | 0.3.0-rc.1 | `da4ca80e15581c356292260274743dc7b18a761ef56bfe4dec91d107b72af7a0` |
| [dsh-agent-loop](https://registry.npmjs.org/@deepseek-ai/dsh-agent-loop/-/dsh-agent-loop-0.3.0-rc.1.tgz) | 0.3.0-rc.1 | `8460a347dc34baf8d7ec841aaf4c907b18adaae7ec58e76fbfda966a19633a28` |
| [dsh-session-data](https://registry.npmjs.org/@deepseek-ai/dsh-session-data/-/dsh-session-data-0.3.0-rc.1.tgz) | 0.3.0-rc.1 | `b3187980874444d8880e40c679450460ea0172f542b398460a2148d3ff02fa45` |
| [dsh-im-bundle](https://registry.npmjs.org/@deepseek-ai/dsh-im-bundle/-/dsh-im-bundle-0.3.0-rc.1.tgz) | 0.3.0-rc.1 | `5f6b763a7a28616685e40c166113ff6c4134b9d5198d1f28d30eb053ae0b3b27` |
| [dsh-ptc-runtime-node](https://registry.npmjs.org/@deepseek-ai/dsh-ptc-runtime-node/-/dsh-ptc-runtime-node-0.3.0-rc.1.tgz) | 0.3.0-rc.1 | `72b97d2685a33c42030db6a6d70d4d96a8855ab8ec863155b5ee7914119afc97` |
| [dsh-sdk-client](https://registry.npmjs.org/@deepseek-ai/dsh-sdk-client/-/dsh-sdk-client-0.3.0-alpha.1.tgz) | 0.3.0-alpha.1 | `26cfc0b38b9cb5c288401a9391866a6bfba5be75954971ac0c0bfb090482b940` |
| [dsh-sdk-client](https://registry.npmjs.org/@deepseek-ai/dsh-sdk-client/-/dsh-sdk-client-0.3.0-rc.1.tgz) | 0.3.0-rc.1 | `4b9aa312cd26f0d004083849811f221aadb9a3ee806a1d821dec9f52e6ea3d5a` |
| [dsh-web-app](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/-/dsh-web-app-0.3.0-alpha.1.tgz) | 0.3.0-alpha.1 | `e7abfb5120cb3db574f52cb79e7a311a1cee35a0b8cccd911ff66a5c4a011a18` |
| [dsh-web-app](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/-/dsh-web-app-0.3.0-rc.1.tgz) | 0.3.0-rc.1 | `926f06f45c872a2fee8d978daf5acdaa90adc533d82c61099329fd9135787b11` |

npm渠道为alpha=0.3.0-alpha.1、next=0.3.0-rc.1、latest=0.2.2-rc.5。两个Release的REST assets均为空，网页展开列表只有源码ZIP、tar.gz及attestation JSON；未下载桌面／Python二进制或验证证明链。样本不覆盖完整依赖闭包、所有插件及平台运行。

### 2026-12-07 · alpha.4静态发行样本

9个精确npm样本版本均为0.2.3-alpha.4，归档SHA-512匹配registry dist.integrity，包内manifest与固定源码版本一致；4份根YAML逐字节一致。没有执行包代码或安装脚本，不覆盖完整依赖闭包、原生二进制或运行时装配。

| 精确归档 | SHA-256 | 随包YAML对照 |
|---|---|---|
| [@deepseek-ai/dsh](https://registry.npmjs.org/@deepseek-ai/dsh/-/dsh-0.2.3-alpha.4.tgz) | `bc058441e43841d8e1d24623ef25ef3047df46841db515556b918bcf9c622597` | 无根YAML样本 |
| [@deepseek-ai/dsh-base](https://registry.npmjs.org/@deepseek-ai/dsh-base/-/dsh-base-0.2.3-alpha.4.tgz) | `a56b96a2942e44a807165df00fe16ebd52d1f51e8273c8b1e160f5ec69b80882` | 1份一致 |
| [@deepseek-ai/dsh-session-auto-resume](https://registry.npmjs.org/@deepseek-ai/dsh-session-auto-resume/-/dsh-session-auto-resume-0.2.3-alpha.4.tgz) | `bcbbdee4ee255868a3aa6d80f1e250cbc26006e2c86634e476d7482a3224081b` | 1份一致 |
| [@deepseek-ai/dsh-client-ui-environment](https://registry.npmjs.org/@deepseek-ai/dsh-client-ui-environment/-/dsh-client-ui-environment-0.2.3-alpha.4.tgz) | `cda2db4468efe178fa4d73ae6225f4d7b0caf81cedaad059e2a77754b1c07c4c` | 1份一致 |
| [@deepseek-ai/dsh-im-bundle](https://registry.npmjs.org/@deepseek-ai/dsh-im-bundle/-/dsh-im-bundle-0.2.3-alpha.4.tgz) | `6f7dd64f740c30f34b38badad6c06db7d46523fbf6c4eb392d85c65d1592f670` | 1份一致 |
| [@deepseek-ai/dsh-im-connector](https://registry.npmjs.org/@deepseek-ai/dsh-im-connector/-/dsh-im-connector-0.2.3-alpha.4.tgz) | `cb5812926482b7b476166ef04b3d7c384e0bdb581633479c0a671746f5116c36` | 无根YAML样本 |
| [@deepseek-ai/dsh-tool-environment](https://registry.npmjs.org/@deepseek-ai/dsh-tool-environment/-/dsh-tool-environment-0.2.3-alpha.4.tgz) | `b963915249f729e55ad0cb87ef6e7deed65b022be2bd6038f112e05ef6e809e3` | 无根YAML样本 |
| [@deepseek-ai/dsh-ptc-runtime-node](https://registry.npmjs.org/@deepseek-ai/dsh-ptc-runtime-node/-/dsh-ptc-runtime-node-0.2.3-alpha.4.tgz) | `63084b3edba2c19cbeb737e3eed270a16ac2c45ac4b94e7c2610f8991e4c55a0` | 无根YAML样本 |
| [@deepseek-ai/dsh-session-log-deepseek](https://registry.npmjs.org/@deepseek-ai/dsh-session-log-deepseek/-/dsh-session-log-deepseek-0.2.3-alpha.4.tgz) | `41c7b11224a4c770c76496afede64db2d19c333f7bd0fabf377df6d5bf5bbc68` | 无根YAML样本 |



### 2026-11-30 · alpha.3静态发行样本

9个精确npm包均为0.2.3-alpha.3；下载字节SHA-512均匹配registry dist.integrity，包内manifest版本与固定源码一致。5份包根YAML与源码逐字节一致。下列链接指向实际核验的精确tarball，SHA-256用于复核；没有安装或运行包，完整依赖闭包与二进制仍未覆盖。

| 精确归档 | SHA-256 | 随包YAML对照 |
|---|---|---|
| [@deepseek-ai/dsh](https://registry.npmjs.org/@deepseek-ai/dsh/-/dsh-0.2.3-alpha.3.tgz) | `f1e2f139538f7e15fdf65880bee213171dfb60dd27e7225722d77227c18aec4c` | 无根YAML样本 |
| [@deepseek-ai/dsh-base](https://registry.npmjs.org/@deepseek-ai/dsh-base/-/dsh-base-0.2.3-alpha.3.tgz) | `e71ff87d323b0f81c2973622e03ceb5255531c8cc6ca54353f949b9e44b061e4` | 1份一致 |
| [@deepseek-ai/dsh-sdk-app](https://registry.npmjs.org/@deepseek-ai/dsh-sdk-app/-/dsh-sdk-app-0.2.3-alpha.3.tgz) | `f161156dc532dad3e7ec6ab8630325ea827d1fbfc19a60e5abe9a9cfb7eba788` | 1份一致 |
| [@deepseek-ai/dsh-im-bundle](https://registry.npmjs.org/@deepseek-ai/dsh-im-bundle/-/dsh-im-bundle-0.2.3-alpha.3.tgz) | `03be1202120c460ced2dc48ccd15c125063978dfef42a61f939929833d0efa77` | 1份一致 |
| [@deepseek-ai/dsh-im](https://registry.npmjs.org/@deepseek-ai/dsh-im/-/dsh-im-0.2.3-alpha.3.tgz) | `e973ccaa36d378753f97dd3ee68ab9aec15df66d52fe564b98913aed8b1de7c0` | 无根YAML样本 |
| [@deepseek-ai/dsh-experimental-voice-input-bundle](https://registry.npmjs.org/@deepseek-ai/dsh-experimental-voice-input-bundle/-/dsh-experimental-voice-input-bundle-0.2.3-alpha.3.tgz) | `a7fd8dca6205ce6a576e6f594af657ed1245052a4bd59f1dfa3d8893547b921e` | 1份一致 |
| [@deepseek-ai/dsh-read-aloud-bundle](https://registry.npmjs.org/@deepseek-ai/dsh-read-aloud-bundle/-/dsh-read-aloud-bundle-0.2.3-alpha.3.tgz) | `0f8292c0273022e0628eef7c28452ecb3f8a1f48e343df2dc2f981d89d341144` | 1份一致 |
| [@deepseek-ai/dsh-session-persistence-sqlite](https://registry.npmjs.org/@deepseek-ai/dsh-session-persistence-sqlite/-/dsh-session-persistence-sqlite-0.2.3-alpha.3.tgz) | `9e7b7eb41191b56537d5c79ba62acd8a8a5b75a7d939e9383ff56a325d736cd6` | 无根YAML样本 |
| [@deepseek-ai/dsh-tool-fs](https://registry.npmjs.org/@deepseek-ai/dsh-tool-fs/-/dsh-tool-fs-0.2.3-alpha.3.tgz) | `6ab0fdd1f488e1446db8708d1d853d7227cbd8e8d89862267650f92040e59613` | 无根YAML样本 |



历史有两处证据限制仍影响版本追溯：alpha.2 的源码与 npm 发行包存在计划提示词文字差异；v0.1.3-alpha.1 的四个精确包样本不可取得。它们要求我们注明依据来自哪里，尚不能据此认定权限漏洞或撤包原因。

### 2026-11-23 · rc.4／rc.5及0.2.3-alpha.1／alpha.2发行样本

共19个精确npm归档（1／2／8／8），只下载、核hash、读取内容。全部SHA-512匹配registry dist.integrity，包内版本及40份YAML与对应固定源码字节一致；alpha.2 CLI包的Node要求也为`^24.22.3 || >=26.13.1`。下列SHA-256用于归档复核，不代表安装测试或完整依赖闭包验证。网页工具未读到registry元数据，授权云环境直接访问官方registry成功。

| 包（统一@deepseek-ai/前缀） | 精确版本 | 归档 | SHA-256 |
|---|---|---|---|
| `dsh` | 0.2.2-rc.4 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh/-/dsh-0.2.2-rc.4.tgz) | `5544f3d343131eb142f79a29c3f474c54fb8aa55e5389afe895d1e1c09730884` |
| `dsh` | 0.2.2-rc.5 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh/-/dsh-0.2.2-rc.5.tgz) | `67da5a3c458f46cd278e0eec6ad0e3a44e99fd13087c6f11a1b362268900a52c` |
| `dsh-base` | 0.2.2-rc.5 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-base/-/dsh-base-0.2.2-rc.5.tgz) | `562f9909caf601b95105ccc18cd89888c69c3cae9cf76f310db59c09f699fba7` |
| `dsh` | 0.2.3-alpha.1 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh/-/dsh-0.2.3-alpha.1.tgz) | `cbf6f22f8c621b0f3c3e9a24eb5934c0d4641db58a90562d32f377bd2ce04fb3` |
| `dsh-base` | 0.2.3-alpha.1 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-base/-/dsh-base-0.2.3-alpha.1.tgz) | `c8a29afacd9c1ed04e54dbd41448e7e831288f2b38698ed843cb71c313db653d` |
| `dsh-web-app` | 0.2.3-alpha.1 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/-/dsh-web-app-0.2.3-alpha.1.tgz) | `1fb0d18695c1688e5c4efb76a070b718faed724014de6fe0ed021c2b05094c5b` |
| `dsh-timeline` | 0.2.3-alpha.1 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-timeline/-/dsh-timeline-0.2.3-alpha.1.tgz) | `4fa7061f584506f89d7228167bea61a5b124aba66979caf91360a54ae1b531f0` |
| `dsh-wecom` | 0.2.3-alpha.1 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-wecom/-/dsh-wecom-0.2.3-alpha.1.tgz) | `3b6d79dd94e48bc1079b05a6a473c79399bd012514f0f4bb773464d36ef86ccb` |
| `dsh-session-persistence-sqlite` | 0.2.3-alpha.1 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-session-persistence-sqlite/-/dsh-session-persistence-sqlite-0.2.3-alpha.1.tgz) | `57d264bc3927b2ce206d85ce6f4fdc923fb5bda62599cf321200ef74ee613661` |
| `dsh-mcp-manager` | 0.2.3-alpha.1 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-mcp-manager/-/dsh-mcp-manager-0.2.3-alpha.1.tgz) | `9b430d7217fbfe05e0b1617907a536f0ce4fbe147ea2b258e592b38d4b511b08` |
| `dsh-ptc-runtime-node` | 0.2.3-alpha.1 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-ptc-runtime-node/-/dsh-ptc-runtime-node-0.2.3-alpha.1.tgz) | `98dbfdf5ba8627ab44372e62a90a4cc43d55aa6020d0ace57ff58ebf3bed8db6` |
| `dsh` | 0.2.3-alpha.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh/-/dsh-0.2.3-alpha.2.tgz) | `9900793a077ffa6c9794f7349c7c69120cd6a24dec4163837a7256167e61d250` |
| `dsh-base` | 0.2.3-alpha.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-base/-/dsh-base-0.2.3-alpha.2.tgz) | `01d03e2169e3b5c69a82d7fe11b464273d943f073c723d1b92c6c6b89f0d349d` |
| `dsh-web-app` | 0.2.3-alpha.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/-/dsh-web-app-0.2.3-alpha.2.tgz) | `b0bc1e61d6e3e12343a75623e4045b497e78aca7782c32e1a0c51a028f7cbf3e` |
| `dsh-timeline` | 0.2.3-alpha.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-timeline/-/dsh-timeline-0.2.3-alpha.2.tgz) | `092b57d3a7856919f6f52d725ed7da3f80249a781fc9be8140797c7ebccd469d` |
| `dsh-wecom` | 0.2.3-alpha.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-wecom/-/dsh-wecom-0.2.3-alpha.2.tgz) | `89632beb9ba94aaba21e85a82b2d88995e5cbb1678a07b5526b99e5cb528f0e7` |
| `dsh-session-persistence-sqlite` | 0.2.3-alpha.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-session-persistence-sqlite/-/dsh-session-persistence-sqlite-0.2.3-alpha.2.tgz) | `e0dc884bafacc180da638b22eb5f53f3c9ff9bd795f89b8d92b870bd66c5ddb6` |
| `dsh-mcp-manager` | 0.2.3-alpha.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-mcp-manager/-/dsh-mcp-manager-0.2.3-alpha.2.tgz) | `a8566e8af22f22f22fc6826152ada870393d423ae73a0b354bfc6f95440dc6c3` |
| `dsh-ptc-runtime-node` | 0.2.3-alpha.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-ptc-runtime-node/-/dsh-ptc-runtime-node-0.2.3-alpha.2.tgz) | `9c2cf1c615e1a824df548422d7ac833d9c58ac3bba2f1d59fcce003ad1d5e829` |

### 2026-11-16 · rc.2／rc.3静态发行样本

共19个精确npm归档（rc.2十四、rc.3五），均只下载、核hash和读取；SHA-512与registry的dist.integrity相符，包内manifest版本匹配。38份YAML与对应固定源码字节一致，其中18份.yml配置和20份.yaml文件。下表SHA-256用于未来复核实际归档；不代表依赖闭包、构建可复现性、桌面或Python发行物已验证。

| 包（统一@deepseek-ai/前缀） | 版本 | 精确归档 | SHA-256 |
|---|---|---|---|
| `dsh` | 0.2.2-rc.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh/-/dsh-0.2.2-rc.2.tgz) | `ce895e273bd76b63ce7285fcb018ce44000d3304d251ec3dfa83ee473a8f24ea` |
| `dsh-base` | 0.2.2-rc.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-base/-/dsh-base-0.2.2-rc.2.tgz) | `c30018974e505575995f797e7ffc8dedbb03a5de5ad144b717eb2351fb50a4a3` |
| `dsh-web-app` | 0.2.2-rc.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/-/dsh-web-app-0.2.2-rc.2.tgz) | `88d5704d0cb9789aa9efa941b1d18e607bd71a714587364d47f49899ea916656` |
| `dsh-sdk-app` | 0.2.2-rc.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-sdk-app/-/dsh-sdk-app-0.2.2-rc.2.tgz) | `236b629431a6f3693825d4ab2ccb4094ad42cf5de1348bf47a649a0a4a4840d5` |
| `dsh-web-deepseek-api` | 0.2.2-rc.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-web-deepseek-api/-/dsh-web-deepseek-api-0.2.2-rc.2.tgz) | `22960ff137b5b119c36b83f509ac1ec04e34fb2b061fd8249589e05fb7935a92` |
| `dsh-subagent` | 0.2.2-rc.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-subagent/-/dsh-subagent-0.2.2-rc.2.tgz) | `456eb965bc9a17a5779ef6a6b71d1cccd042b1250f8d12d22f66a3bd8f36aaae` |
| `dsh-agent-team` | 0.2.2-rc.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-agent-team/-/dsh-agent-team-0.2.2-rc.2.tgz) | `4c22b97ab07863d14f7c067ba64f4a8180b309d65fb474ed33451f8d31177904` |
| `dsh-terminal-panel` | 0.2.2-rc.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-terminal-panel/-/dsh-terminal-panel-0.2.2-rc.2.tgz) | `6ec2180cccfff70c4485fde76821c6ceb185d6c9a4fc100451783a0b850cd3ad` |
| `dsh-experimental-terminal-bundle` | 0.2.2-rc.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-experimental-terminal-bundle/-/dsh-experimental-terminal-bundle-0.2.2-rc.2.tgz) | `14eff8387057f39c30c8fae6848ac24d8e74b3e99283baefa6a4b71ab25edfdf` |
| `dsh-tool-office` | 0.2.2-rc.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-tool-office/-/dsh-tool-office-0.2.2-rc.2.tgz) | `23bbe81579922543347c635ba04bd7bb006f98636260ee9c90c5b0bf3373adbd` |
| `dsh-office-kit` | 0.2.2-rc.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-office-kit/-/dsh-office-kit-0.2.2-rc.2.tgz) | `507a1e958be9daee59c4a9a6d9d452769c3295876891c72031c61b26b58121b1` |
| `dsh-official-bundles` | 0.2.2-rc.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-official-bundles/-/dsh-official-bundles-0.2.2-rc.2.tgz) | `c2d346cf06efa8f50bb8990f993c8052cf4e4cd61fed7e242050e58f78cc5ad4` |
| `dsh-experimental-worktree` | 0.2.2-rc.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-experimental-worktree/-/dsh-experimental-worktree-0.2.2-rc.2.tgz) | `e7ca040d94d973ee20cc0d43a011ee3c399b05be6f4ddf401a2594ef13e820a0` |
| `dsh-experimental-liveshare` | 0.2.2-rc.2 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-experimental-liveshare/-/dsh-experimental-liveshare-0.2.2-rc.2.tgz) | `793ee9c4274fee51f3964bdec8f8c03878e095b600b691c017b9f8f6d4a87cc9` |
| `dsh` | 0.2.2-rc.3 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh/-/dsh-0.2.2-rc.3.tgz) | `b8f5a72660270cdded0f4c4fa0cfdc0cf851c261f09bbcf5e2bb56019bab0873` |
| `dsh-base` | 0.2.2-rc.3 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-base/-/dsh-base-0.2.2-rc.3.tgz) | `45598ae3f9901a2f171ddc249c444c2891c7a15c19b6780266eeeb1b2944fc66` |
| `dsh-web-app` | 0.2.2-rc.3 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/-/dsh-web-app-0.2.2-rc.3.tgz) | `55a9198b916da182aa4ba833e19c0195f64077a382a3de6366a1c980389d5d45` |
| `dsh-official-bundles` | 0.2.2-rc.3 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-official-bundles/-/dsh-official-bundles-0.2.2-rc.3.tgz) | `c0700d4bb066c430e40ac8b0b136532dec280c9adcb5fe6ce339b6b44b8e0900` |
| `dsh-deepseek-chat-import` | 0.2.2-rc.3 | [tarball](https://registry.npmjs.org/@deepseek-ai/dsh-deepseek-chat-import/-/dsh-deepseek-chat-import-0.2.2-rc.3.tgz) | `becf3ea2d2c5d95fbf48a16e00a9ef650970d595aef0fd865f564cc12e68499f` |

### 2026-11-09 · alpha.3／rc.1静态发行样本

各15包共30个归档均匹配registry SHA-512 dist.integrity，manifest版本均与请求的精确版本一致；48份可对应源码YAML字节一致（18份组合／preset配置，30份README.i18n.yaml）。下表登记tarball原始字节SHA-256；链接直接指向精确归档，registry版本端点可复核dist.integrity。未执行包代码、prepare或安装脚本。base／Web预设归档确认applyPatch:false和base观察策略disabled:true。

| 包（统一@deepseek-ai/前缀） | alpha.3 tarball／SHA-256 | rc.1 tarball／SHA-256 |
|---|---|---|
| `dsh` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh/-/dsh-0.2.2-alpha.3.tgz) `6431bf35a680cd88c4ded4d606200b89443e38c70d505b20f6f5434757a7cc29` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh/-/dsh-0.2.2-rc.1.tgz) `ad21968aed0337a326b853507a23b30eacbbec4d67ab07f3b6fde69b75b19cd6` |
| `dsh-base` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-base/-/dsh-base-0.2.2-alpha.3.tgz) `f5b995c3f6ef9a6a214055841dcbd668ad09ff8718614de539fec9a173363cf3` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-base/-/dsh-base-0.2.2-rc.1.tgz) `8818aab396410660ecae5bd236580803f523b450c5957c193cd3924c1dc229ae` |
| `dsh-web-app` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/-/dsh-web-app-0.2.2-alpha.3.tgz) `efedb4329a9e8187dfae66c2b7dbb47f751ae8e9b2ed4e3d7a0fabca9dec1d4a` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/-/dsh-web-app-0.2.2-rc.1.tgz) `4118b90f82a7a1fb3559c18f224214d2e05ac350b0f265eb13aa8fda4a8ef4f3` |
| `dsh-sdk-app` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-sdk-app/-/dsh-sdk-app-0.2.2-alpha.3.tgz) `a67055dac4e271648b79ca18249b9e877cc12739c1baa41b739877b2daa0c9c6` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-sdk-app/-/dsh-sdk-app-0.2.2-rc.1.tgz) `b1d1ed09f64e70f9d0401de0afac97cbfaca05bdaedd946f6ec73628365ab253` |
| `dsh-sdk-minimal` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-sdk-minimal/-/dsh-sdk-minimal-0.2.2-alpha.3.tgz) `328b5458332a03d33b758a38ff27b89bf189380bffa38e637e688413d0ec26cf` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-sdk-minimal/-/dsh-sdk-minimal-0.2.2-rc.1.tgz) `86065da7c07b97eac5cfcb4f42caf0f4da524802b7266084c97c007481909169` |
| `dsh-tool-fs` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-tool-fs/-/dsh-tool-fs-0.2.2-alpha.3.tgz) `a6f3fac35f8ef5adfa2d12301ae836f17a895a7f27424376b105fe42097411d7` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-tool-fs/-/dsh-tool-fs-0.2.2-rc.1.tgz) `7f451c618028e7def1beda6c0ea3e459a99c681cd6ec28df58d671bace66a93c` |
| `dsh-fs-observation-policy` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-fs-observation-policy/-/dsh-fs-observation-policy-0.2.2-alpha.3.tgz) `87320472a9a6eace0ec15ed2076fa8d9df94a9476591cd1fe1d30b25d8b4d287` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-fs-observation-policy/-/dsh-fs-observation-policy-0.2.2-rc.1.tgz) `15112c42875c3fe5efd3b34f4f4cd22e13667766a5effd8f66b29ff097a70ef8` |
| `dsh-schedule` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-schedule/-/dsh-schedule-0.2.2-alpha.3.tgz) `0af7d1b268142f683b8f811c5e3ac95ff1dd1c3840a1e4e77e1f1e4d08af1d86` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-schedule/-/dsh-schedule-0.2.2-rc.1.tgz) `8848d908ec7b2eb8671ba8a7f5b4a0b74d05f02afb8a12c1bb01d19ca195da1b` |
| `dsh-tool-schedule` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-tool-schedule/-/dsh-tool-schedule-0.2.2-alpha.3.tgz) `d5568617d537afb56dcc32dc344f53c12f91d1e496dc6c875889bd093061cd75` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-tool-schedule/-/dsh-tool-schedule-0.2.2-rc.1.tgz) `d10b1a40dadf22621cad92a31b76e3e948444504990bdf96d207fd14ad1c5a6c` |
| `dsh-sdk-client` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-sdk-client/-/dsh-sdk-client-0.2.2-alpha.3.tgz) `354e65751431037ac0085718a700677e0a0016469352aaa6e019ad8de17ae145` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-sdk-client/-/dsh-sdk-client-0.2.2-rc.1.tgz) `3d9003e9bf921f20208bb620bfbba71f2762f015886e4851dbfaaee94bd7beb6` |
| `dsh-sdk-jsonrpc-server` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-sdk-jsonrpc-server/-/dsh-sdk-jsonrpc-server-0.2.2-alpha.3.tgz) `ed85ab37d49283f771441a40adb932d1e49ae1825311181e5407d317c85358e8` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-sdk-jsonrpc-server/-/dsh-sdk-jsonrpc-server-0.2.2-rc.1.tgz) `b6dca7298810ab9b36dfe8a6d48863f783cd1e819d65450a61c6088def330e0d` |
| `dsh-experimental-auto-review` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-experimental-auto-review/-/dsh-experimental-auto-review-0.2.2-alpha.3.tgz) `d276f92f2e900be973012ab24d3ebbe1ac5266fa58a6c7cf1872d800188f3c6d` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-experimental-auto-review/-/dsh-experimental-auto-review-0.2.2-rc.1.tgz) `1eed5b39a51ff7cdc6dcc8d89dc4a60973d430ac360330b91c07445de38c0877` |
| `dsh-official-bundles` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-official-bundles/-/dsh-official-bundles-0.2.2-alpha.3.tgz) `8ab6655885fd66dba899d466fd56a1a109fcb67aa64c3186c17c2a1d217a96a7` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-official-bundles/-/dsh-official-bundles-0.2.2-rc.1.tgz) `f547d8d166865d00d8bb6aca15d2327d4eea5da8fe448f2abb1fc10e40e07432` |
| `dsh-plugin-manager` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-plugin-manager/-/dsh-plugin-manager-0.2.2-alpha.3.tgz) `6cf9e8c5a2d01f2074e08d332464bf2b1b54fcc1659d6d60af7e54f906e5a071` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-plugin-manager/-/dsh-plugin-manager-0.2.2-rc.1.tgz) `eddbbeb13a3cbf53b6676a58a848741270f26632cd3052fffc68abc0f93d637c` |
| `dsh-plugin-market` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-plugin-market/-/dsh-plugin-market-0.2.2-alpha.3.tgz) `f978e5ce40f3d96f1e23213b5e08e8a31ca4af42d36911583ac809ada6a3cb4c` | [归档](https://registry.npmjs.org/@deepseek-ai/dsh-plugin-market/-/dsh-plugin-market-0.2.2-rc.1.tgz) `4e6f33f97f683a7f413e6ea0fe1e57cf0605bd2772254020b743556bef202a1b` |

样本不覆盖完整依赖闭包、Desktop二进制、Python wheel、编译产物可复现性和运行加载；不把hash一致表述成安全审计或所有文件与源码一致。上周alpha.2的发行缺口仍属历史记录，本次未用新版样本替代。两个新GitHub release assets均为空。

### 2026-11-02 · 发行物检查不完整

三个新增release的assets为空。本轮registry页面不可访问、npm页面403，未取得精确tarball或dist.integrity，没有换通道绕过拒绝；因而没有新增包完整性或YAML一致性通过结论。源码 [CLI manifest](https://github.com/deepseek-ai/deepseek-harness/blob/f3803c96974ad4a94195fb97e5c637e9c2a3afe3/apps/cli/package.json) 声明包名 `@deepseek-ai/dsh` 和 `0.2.2-alpha.2`，不能替代发布包验证。rc.4／rc.5归档、Desktop／Python发行物及完整依赖也未核验。以下历史通过记录仅对当时样本有效。

### 2026-10-26 · rc.3 发行物抽查与未覆盖项

前序检查npm不可达；本次重试成功取得以下5个精确 `0.2.1-rc.3` 归档，manifest版本一致，SHA-512全部匹配registry声明，10份可对应源码的YAML（含说明元数据）与tag字节一致。未执行包代码或安装脚本。此结果补齐这些样本的获取缺口，不代表完整依赖闭包、Desktop二进制、Python wheel、编译产物可复现性、签名或实际加载已验证。

| 精确版本元数据 | YAML一致数 | 已验证integrity |
|---|---|---|
| [@deepseek-ai/dsh](https://registry.npmjs.org/@deepseek-ai/dsh/0.2.1-rc.3) · [tgz](https://registry.npmjs.org/@deepseek-ai/dsh/-/dsh-0.2.1-rc.3.tgz) | 1 | `sha512-H+E9HLnHf7fJqzen84Z9Bq8ggb5xbrcbyhZjXTJLE9NabHr3zteGvTRvdvGkxPl4ov80is4WLglFmSo+/olJjg==` |
| [@deepseek-ai/dsh-web-app](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/0.2.1-rc.3) · [tgz](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/-/dsh-web-app-0.2.1-rc.3.tgz) | 6 | `sha512-Rhgq5CUumgdLr3esCGIecX92cjiz7Avrpj8p5usLE4/bLyMZ7JE3+AHzUroidBIc4GlMskYASsr2FpmE1ze5gw==` |
| [@deepseek-ai/dsh-llm-deepseek-api-key](https://registry.npmjs.org/@deepseek-ai/dsh-llm-deepseek-api-key/0.2.1-rc.3) · [tgz](https://registry.npmjs.org/@deepseek-ai/dsh-llm-deepseek-api-key/-/dsh-llm-deepseek-api-key-0.2.1-rc.3.tgz) | 1 | `sha512-WMIzJGkFnt8GJpRKZRaT6DDWHhD8ahE+1lVWoG9/MQFUJm4YLk564JKadOX1lfNhwDKvKfvVdcrbDIlA46s8qg==` |
| [@deepseek-ai/dsh-client-ui-entry-customization](https://registry.npmjs.org/@deepseek-ai/dsh-client-ui-entry-customization/0.2.1-rc.3) · [tgz](https://registry.npmjs.org/@deepseek-ai/dsh-client-ui-entry-customization/-/dsh-client-ui-entry-customization-0.2.1-rc.3.tgz) | 1 | `sha512-/qki7S0x28W7WUN3qtPAhJStKTU/kJsYQvJ6QPie4OL8J84R16s2lMEhydgiPlSyN4DWia7he33EhF7m2Wt7OA==` |
| [@deepseek-ai/dsh-client-product-analytics](https://registry.npmjs.org/@deepseek-ai/dsh-client-product-analytics/0.2.1-rc.3) · [tgz](https://registry.npmjs.org/@deepseek-ai/dsh-client-product-analytics/-/dsh-client-product-analytics-0.2.1-rc.3.tgz) | 1 | `sha512-aIUrjsZ5Lhz2x15TDm2QCKj003RDB64giSJ7LoyxsyQ3GarSCcbPqtol65hzdZFyyHZRZlHmMEFgx4IaarmDcg==` |

比较基准为 `1f81c047fc48fa190a683e469daa699857e9afe8` 各包对应目录；[Web配置](https://github.com/deepseek-ai/deepseek-harness/blob/1f81c047fc48fa190a683e469daa699857e9afe8/packages/bundle/web-app/cordis.patch.yml)。历史rc.2通过的样本与alpha.2差异不作为本版全量验证。

### 2026-10-19 · rc.2 发行物抽查

静态下载下列11个精确 `0.2.1-rc.2` npm tgz，全部 SHA-512 与 registry integrity 一致，包 manifest 版本均为 `0.2.1-rc.2`。20份可对应源码的 YAML（含说明元数据）与固定 tag 字节一致；其中包含 base、Web presets 和 SDK Minimal 配置。没有执行包代码、安装依赖或生命周期脚本。

这次样本没有出现 alpha.2 的 Plan 文字差异，但不说明历史差异的原因已查明。新五个 GitHub release 的 assets 均为空，下载来源为精确 npm registry 元数据；Desktop、Python wheel、编译产物的可复现构建及完整依赖闭包未核验。插件没有独立发版时仍按主 tag／commit 追溯。

| 精确包（均为0.2.1-rc.2） | YAML一致数 | 已验证 SHA-512 integrity |
|---|---|---|
| [@deepseek-ai/dsh](https://registry.npmjs.org/@deepseek-ai/dsh/0.2.1-rc.2) · [tgz](https://registry.npmjs.org/@deepseek-ai/dsh/-/dsh-0.2.1-rc.2.tgz) | 1 | `sha512-tvY+yhfKRifthbqPe/OK0AYxM5ZkvqfYq/jMYgJcEUxiRRL1Vwra3Ti5TB6AXgSWQdiPHYh/Vp6SJa9yHwMNuw==` |
| [@deepseek-ai/dsh-base](https://registry.npmjs.org/@deepseek-ai/dsh-base/0.2.1-rc.2) · [tgz](https://registry.npmjs.org/@deepseek-ai/dsh-base/-/dsh-base-0.2.1-rc.2.tgz) | 2 | `sha512-aejv6yKXcDzu7XVVgl+tcbKSxbkWZ+qv2KGd6SvqfegPRwc3xdUNEJy3xFI/LYUZZfrUKQ9OnEOyvrZpCJ7g/Q==` |
| [@deepseek-ai/dsh-web-app](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/0.2.1-rc.2) · [tgz](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/-/dsh-web-app-0.2.1-rc.2.tgz) | 6 | `sha512-PCWhkSc/WJsGDnMwO1XHI1izzjyAR1nChnixQE9cmsllBwXcgauaD5NxBW5pNe8gqTn/aXZUXDm+Rng6WgXJ4Q==` |
| [@deepseek-ai/dsh-app-boot](https://registry.npmjs.org/@deepseek-ai/dsh-app-boot/0.2.1-rc.2) · [tgz](https://registry.npmjs.org/@deepseek-ai/dsh-app-boot/-/dsh-app-boot-0.2.1-rc.2.tgz) | 1 | `sha512-kMS4f6AGOPjGsTz3UXWihl5l2Vnm8y9dIayXIF9EafV6F73vgGR+uoBAq4p8qxSq72QfUSGx2yuDP2Hjw4ktlg==` |
| [@deepseek-ai/dsh-sdk-minimal](https://registry.npmjs.org/@deepseek-ai/dsh-sdk-minimal/0.2.1-rc.2) · [tgz](https://registry.npmjs.org/@deepseek-ai/dsh-sdk-minimal/-/dsh-sdk-minimal-0.2.1-rc.2.tgz) | 2 | `sha512-mQ+RZyvip6LW3+jA206moCmERo2p0y6DzZGVM8/IfqZWQANrJN9+BpC9KYj8npwaF/tgxtoQYKSC9IRHs3jJbA==` |
| [@deepseek-ai/dsh-web-deepseek-api](https://registry.npmjs.org/@deepseek-ai/dsh-web-deepseek-api/0.2.1-rc.2) · [tgz](https://registry.npmjs.org/@deepseek-ai/dsh-web-deepseek-api/-/dsh-web-deepseek-api-0.2.1-rc.2.tgz) | 1 | `sha512-9yybN1YeHDgVRUjo3JfRrygPjh8CZC4K7jsqXM68jsEUVh4OTX9sX7/9vRVOVDNpXJFpUOUebOMPc1LR4VWX3Q==` |
| [@deepseek-ai/dsh-plugin-market](https://registry.npmjs.org/@deepseek-ai/dsh-plugin-market/0.2.1-rc.2) · [tgz](https://registry.npmjs.org/@deepseek-ai/dsh-plugin-market/-/dsh-plugin-market-0.2.1-rc.2.tgz) | 1 | `sha512-UmpowXIJ1GDagHSqzk/b6VIC8UY7D8GWJ6Op9/6iFyCEKDDrVhC4Iww5p2wTW5ImYrLgmiVcIf9k8N+nLQhQlw==` |
| [@deepseek-ai/dsh-experimental-plugin-market-bundle](https://registry.npmjs.org/@deepseek-ai/dsh-experimental-plugin-market-bundle/0.2.1-rc.2) · [tgz](https://registry.npmjs.org/@deepseek-ai/dsh-experimental-plugin-market-bundle/-/dsh-experimental-plugin-market-bundle-0.2.1-rc.2.tgz) | 2 | `sha512-B+3co/SXRSEg6yz7T8Gc2pYvS7ThVsnVz4yrc2+m+gQhnHMsUH98z9udeKQbc5a6C3rNqs3FKZ4snzSB1BlBrQ==` |
| [@deepseek-ai/dsh-plugin-manager](https://registry.npmjs.org/@deepseek-ai/dsh-plugin-manager/0.2.1-rc.2) · [tgz](https://registry.npmjs.org/@deepseek-ai/dsh-plugin-manager/-/dsh-plugin-manager-0.2.1-rc.2.tgz) | 1 | `sha512-ow+AWsO5tYsMjef2HpNnKMh6QjLC/r/dsE91Ad94KP26FLFpoA/Wp4Kd+rLNRp4vSzHC7A007BfWxmb5mVJ8Kw==` |
| [@deepseek-ai/dsh-credentials-local](https://registry.npmjs.org/@deepseek-ai/dsh-credentials-local/0.2.1-rc.2) · [tgz](https://registry.npmjs.org/@deepseek-ai/dsh-credentials-local/-/dsh-credentials-local-0.2.1-rc.2.tgz) | 1 | `sha512-KAdb9ig4Xw4QEf1b6wLtCtOPGMDT1pK3aOD83vZBJDTqqQpYfL+ucAhFhWExYUGUP2QNT42ofdMShX8SWIFDcQ==` |
| [@deepseek-ai/dsh-headless](https://registry.npmjs.org/@deepseek-ai/dsh-headless/0.2.1-rc.2) · [tgz](https://registry.npmjs.org/@deepseek-ai/dsh-headless/-/dsh-headless-0.2.1-rc.2.tgz) | 2 | `sha512-BB2R4GLQJI2d39xLqnNwQ+NlzGLzWHu//xKnL1wmjIbp3Y2PaUJfwQvFNbQ0eV8li3yTxguRheTuCimMbULcrQ==` |

源码比较基准：[rc.2 基础配置](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/bundle/base/cordis.patch.yml)、[rc.2 入口与可选清单](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/boot/app-boot/src/profile.ts)、[Minimal 配置](https://github.com/deepseek-ai/deepseek-harness/blob/687f282e8625c6b8d11ff58211a90524be2e4317/packages/bundle/sdk-minimal/cordis.patch.yml)；其余包按同一 commit 的各包目录比对。registry integrity 只确认下载内容与 registry 声明一致，不是安全审计或独立签名验证。

### 2026-10-13 历史抽样范围、元数据、文字差异与校验摘要

对上述6个版本各查 `@deepseek-ai/dsh`、`dsh-base`、`dsh-web-app`、`dsh-app-boot`，另核当前 `dsh-sdk-minimal`。成功静态下载 **21个 tgz**，逐一匹配 registry 的 SHA-512 integrity；比对归档中 **52份 YAML**（含说明元数据），48份与对应 tag 字节一致，4份有下述提示词差异。没有安装依赖、执行生命周期脚本或验证整个依赖闭包、Desktop 二进制与 Python wheel。

- **v0.1.0-rc.7：** 四个主样本包结果：均可取；所查 YAML 一致；dsh 内部直接依赖写法：`^0.1.0-rc.7` 范围
- **v0.1.3-alpha.1：** 四个主样本包结果：四个精确版本端点均404；包总元数据的 versions 也无此项；dsh 内部直接依赖写法：仅保留 tag 源码结论，未完成发行包验证
- **v0.1.6-alpha.1：** 四个主样本包结果：均可取；所查 YAML 一致；dsh 内部直接依赖写法：`^0.1.6-alpha.1` 范围
- **v0.2.0-rc.2：** 四个主样本包结果：均可取；所查 YAML 一致；dsh 内部直接依赖写法：精确 `0.2.0-rc.2`
- **v0.2.1-alpha.1：** 四个主样本包结果：均可取；所查 YAML 一致；dsh 内部直接依赖写法：精确 `0.2.1-alpha.1`
- **v0.2.1-alpha.2：** 四个主样本包结果：均可取；base 一处、Web 三个 preset 同一文字差异；dsh 内部直接依赖写法：精确 `0.2.1-alpha.2`

可追溯入口如下，每格为本轮实际查询的精确版本元数据：

- **0.1.0-rc.7：** [CLI](https://registry.npmjs.org/@deepseek-ai/dsh/0.1.0-rc.7)；[Base](https://registry.npmjs.org/@deepseek-ai/dsh-base/0.1.0-rc.7)；[Web](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/0.1.0-rc.7)；[Boot](https://registry.npmjs.org/@deepseek-ai/dsh-app-boot/0.1.0-rc.7)
- **0.1.3-alpha.1：** [CLI](https://registry.npmjs.org/@deepseek-ai/dsh/0.1.3-alpha.1)；[Base](https://registry.npmjs.org/@deepseek-ai/dsh-base/0.1.3-alpha.1)；[Web](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/0.1.3-alpha.1)；[Boot](https://registry.npmjs.org/@deepseek-ai/dsh-app-boot/0.1.3-alpha.1)
- **0.1.6-alpha.1：** [CLI](https://registry.npmjs.org/@deepseek-ai/dsh/0.1.6-alpha.1)；[Base](https://registry.npmjs.org/@deepseek-ai/dsh-base/0.1.6-alpha.1)；[Web](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/0.1.6-alpha.1)；[Boot](https://registry.npmjs.org/@deepseek-ai/dsh-app-boot/0.1.6-alpha.1)
- **0.2.0-rc.2：** [CLI](https://registry.npmjs.org/@deepseek-ai/dsh/0.2.0-rc.2)；[Base](https://registry.npmjs.org/@deepseek-ai/dsh-base/0.2.0-rc.2)；[Web](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/0.2.0-rc.2)；[Boot](https://registry.npmjs.org/@deepseek-ai/dsh-app-boot/0.2.0-rc.2)
- **0.2.1-alpha.1：** [CLI](https://registry.npmjs.org/@deepseek-ai/dsh/0.2.1-alpha.1)；[Base](https://registry.npmjs.org/@deepseek-ai/dsh-base/0.2.1-alpha.1)；[Web](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/0.2.1-alpha.1)；[Boot](https://registry.npmjs.org/@deepseek-ai/dsh-app-boot/0.2.1-alpha.1)
- **0.2.1-alpha.2：** [CLI](https://registry.npmjs.org/@deepseek-ai/dsh/0.2.1-alpha.2)；[Base](https://registry.npmjs.org/@deepseek-ai/dsh-base/0.2.1-alpha.2)；[Web](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/0.2.1-alpha.2)；[Boot](https://registry.npmjs.org/@deepseek-ai/dsh-app-boot/0.2.1-alpha.2)

**源码与包的差异：**alpha.2 tag 的 Plan 首句要求用户通过 `exit_plan_mode` 批准或切换模式；npm 归档改为 `exit_plan_mode` 成功或用户切换模式。差异位于 base 的 Plan section，以及 Web standard／ptc／cordis 的同一 section，其他所查 YAML 一致。这是可复核的发行内容差异；没有运行证据证明权限绕过，也未确认构建来源或差异原因。对模型实际提示词的判断应同时注明来源。[tag base][base]、[tag standard][standard]

- **[dsh-base tgz](https://registry.npmjs.org/@deepseek-ai/dsh-base/-/dsh-base-0.2.1-alpha.2.tgz)：** 本轮验证通过的 integrity：`sha512-/sJRnKbpjKIzgxtU+qpl65njlTMp0Y8s62AhZQnQmXTJMRurcy1PUWNyB1lWHJqLhnQT9JO+xg/jF1C0E3ypiw==`
- **[dsh-web-app tgz](https://registry.npmjs.org/@deepseek-ai/dsh-web-app/-/dsh-web-app-0.2.1-alpha.2.tgz)：** 本轮验证通过的 integrity：`sha512-KJFOxsb9eaNW2DNzLwLbUMKonAHUGVpQlLggr5nLNDeUo4TEjyBM+fzIu2qTw78QzpM+cYNAXyNPtYvqutt83w==`

**版本记录：**样本包的 package version 与主版本相同，不据此编造独立插件发版史；组件代码以主 tag／commit 固定，包版本只按实际 manifest 记录。早期依赖范围说明仅固定 CLI 版本不足以确定安装后的全部代码；本项目未运行解析，未断言实际安装会选哪个版本。404也不能证明历史上从未发布、被撤回或撤回原因。

仍未确认缺失历史包的原因、alpha.2 文字差异的构建来源、全部平台发行物的一致性、实际加载结果及第三方服务可用性。后续优先补公开资料和静态证据；本次产品化改写不改变任何支持状态，也不新增运行结论。

[profile]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/boot/app-boot/src/profile.ts
[base]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/bundle/base/cordis.patch.yml
[web]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/bundle/web-app/cordis.patch.yml
[manifest]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/apps/cli/package.json
[web-manifest]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/bundle/web-app/package.json
[standard]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/bundle/web-app/presets/standard.patch.yml
[ptc]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/bundle/web-app/presets/ptc.patch.yml
[minimal]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/bundle/web-app/presets/minimal.patch.yml
[creator]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/bundle/web-app/presets/cordis.patch.yml
[sdk-minimal]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/bundle/sdk-minimal/cordis.patch.yml
[sdk]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/bundle/sdk-app/cordis.patch.yml
[on-demand]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/boot/app-boot/src/official-bundle-packages.ts
[pi-ai]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/llm/llm-pi-ai/README.zh.md
[hooks]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/hooks-codex/README.zh.md
[claude-hooks]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/hooks-claude-code/README.zh.md
[search]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/session-search/README.zh.md
[terminal]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/terminal-bundle/README.zh.md
[title]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/session-titles-bundle/cordis.patch.yml
[translation]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/cot-translation-bundle/README.zh.md
[product-analytics]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/client/product-analytics/README.zh.md
[product-exporter]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/host/product-telemetry-otel/README.zh.md
[present]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/deliverables/tool-present/README.zh.md
[present-decision]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/.agents/notes/implemented/feature/2026-09-08-present-workspace-source-files.zh.md
[present-test]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/apps/web/tests/present.e2e.ts
[zip]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/session-query/session-log-export/src/index.ts
[file-api]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/api/session-controller/src/media-references.ts
[connection]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/client/connection/README.zh.md
[cwd]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/session/tool-working-directory/src/index.ts
[memory]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/docs/user/guide/mcp-memory.zh.md
[mcp]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/mcp/mcp-client/README.zh.md
[rc7-base]: https://github.com/deepseek-ai/deepseek-harness/blob/99f6f02fecdb7dff40c3fbc9470f5907c29f74ca/packages/bundle/base/cordis.patch.yml
[rc7-web]: https://github.com/deepseek-ai/deepseek-harness/blob/99f6f02fecdb7dff40c3fbc9470f5907c29f74ca/packages/bundle/web-app/cordis.patch.yml
[rc7-profile]: https://github.com/deepseek-ai/deepseek-harness/blob/99f6f02fecdb7dff40c3fbc9470f5907c29f74ca/packages/boot/app-boot/src/profile.ts
[a13-base]: https://github.com/deepseek-ai/deepseek-harness/blob/d347e703908d0406b7a7ef80e3a0e594d86b2215/packages/bundle/base/cordis.patch.yml
[a13-web]: https://github.com/deepseek-ai/deepseek-harness/blob/d347e703908d0406b7a7ef80e3a0e594d86b2215/packages/bundle/web-app/cordis.patch.yml
[a13-profile]: https://github.com/deepseek-ai/deepseek-harness/blob/d347e703908d0406b7a7ef80e3a0e594d86b2215/packages/boot/app-boot/src/profile.ts
[a16-base]: https://github.com/deepseek-ai/deepseek-harness/blob/0a15e36e7f82b6ed45af6fa9759f29b40dcd965d/packages/bundle/base/cordis.patch.yml
[a16-web]: https://github.com/deepseek-ai/deepseek-harness/blob/0a15e36e7f82b6ed45af6fa9759f29b40dcd965d/packages/bundle/web-app/cordis.patch.yml
[a16-profile]: https://github.com/deepseek-ai/deepseek-harness/blob/0a15e36e7f82b6ed45af6fa9759f29b40dcd965d/packages/boot/app-boot/src/profile.ts
[rc20-base]: https://github.com/deepseek-ai/deepseek-harness/blob/639ed015397290b3745d163aafe02ffee4aa3f84/packages/bundle/base/cordis.patch.yml
[rc20-web]: https://github.com/deepseek-ai/deepseek-harness/blob/639ed015397290b3745d163aafe02ffee4aa3f84/packages/bundle/web-app/cordis.patch.yml
[rc20-profile]: https://github.com/deepseek-ai/deepseek-harness/blob/639ed015397290b3745d163aafe02ffee4aa3f84/packages/boot/app-boot/src/profile.ts
[a21-base]: https://github.com/deepseek-ai/deepseek-harness/blob/5badb15009ae1756c3afe0ae0cef1faafc290ccc/packages/bundle/base/cordis.patch.yml
[a21-web]: https://github.com/deepseek-ai/deepseek-harness/blob/5badb15009ae1756c3afe0ae0cef1faafc290ccc/packages/bundle/web-app/cordis.patch.yml
[a21-profile]: https://github.com/deepseek-ai/deepseek-harness/blob/5badb15009ae1756c3afe0ae0cef1faafc290ccc/packages/boot/app-boot/src/profile.ts
[present-first]: https://github.com/deepseek-ai/deepseek-harness/blob/b2e3b2a0125854567a4a5fcba75782e42fe84901/packages/fs/tool-present/README.zh.md
[pi-before]: https://github.com/deepseek-ai/deepseek-harness/blob/4878cdabd87d4041bdaff61d04c966883b9fd07a/packages/llm/llm-pi-ai/package.json
[pi-after]: https://github.com/deepseek-ai/deepseek-harness/blob/639ed015397290b3745d163aafe02ffee4aa3f84/packages/llm/llm-pi-ai/package.json

[auto-review]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/auto-review/README.zh.md
[team]: https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/packages/experimental/agent-team/README.zh.md
