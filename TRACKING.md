# 跟踪规则与检查状态

## 研究范围

本项目在 [ikxky/dsh-watch](https://github.com/ikxky/dsh-watch) 公开维护 DeepSeek Harness 的中文研究，关注企业 Agent 平台与个人助理的通用适用性。全部发布内容基于公开来源；不包含特定私有项目的源码、历史、试验结果、预算、凭据或内部协作信息。

这是研究文档项目，不安装或运行 dsh、不调用模型、不部署、不修改账户权限或凭据，不向 DeepSeek 上游创建 issue、PR、comment 或 Discussion。运行试验需另行明确范围，不由每周研究自动执行。

提交白名单仅为：

- `README.md`
- `TRACKING.md`
- `OVERVIEW.md`
- `EVOLUTION.md`
- `PLUGINS.md`
- `CAPABILITY-MAP.md`
- `FINDINGS.md`
- `releases/*.md`

不增加 GitHub Actions、依赖、代码、数据库或单独的空周报。

## 证据与结论写法

| 标记 | 含义 |
|---|---|
| 官方说明 | 固定版本 README、文档、release 或维护方声明；不等同本项目实测 |
| 源码核实 | 在所登记 commit 直接检查了实现、配置或 diff；只证明该代码存在及可读语义 |
| 推断 | 从证据推导企业集成影响，明确前提，不能写成已复现缺陷 |
| 未知／待验证 | 缺少证据、公开入口不可达或必须运行才能确认 |

结论使用五类：**采用**（满足证据与验证要求后采纳具体能力）、**验证**（值得进一步核验）、**借鉴**（采纳设计思路而非引入运行时）、**观察**（持续跟踪成熟度或变化）、**跳过**（当前研究目标不投入）。本轮没有“生产采用”结论，也没有运行实测。

优先级：P1 涉及数据、权限、任务完成或升级兼容；P2 涉及能力边界与成本；P3 为局部体验。没有复现的问题按“约束／风险／验证项”记录，不宣称漏洞。

## 官方来源与版本纪律

主入口为 [产品页](https://www.deepseek.com/en/harness/)，其指向 [官方仓库](https://github.com/deepseek-ai/deepseek-harness)；安装包标识为 `@deepseek-ai/dsh`。以 [Releases 集合 API](https://api.github.com/repos/deepseek-ai/deepseek-harness/releases?per_page=100) 和 [网页列表](https://github.com/deepseek-ai/deepseek-harness/releases) 发现发布，包含 prerelease，不以 `/releases/latest` 代替。

每项版本结论绑定 tag 对应的完整 commit。插件还核对 manifest、profile／bundle／preset 的默认加载配置、插件 schema 与相关实现；能取得的精确 npm 发行归档用于静态核验，不执行安装脚本。正文源码链接固定到 commit；线上文档站和 master 仅作发现入口，不代表已发布版本保证。比较对象是前一个已发布 release 的 tag，不是任意前一 git tag。release 标题和正文可被修改，即使 release 标为 immutable，仍需检查正文指纹。

当前公开仓库 metadata 为 `has_issues=false`、`has_discussions=true`；官方 README 指向 [Discussions](https://github.com/deepseek-ai/deepseek-harness/discussions) 接收反馈。合并提交中的 PR 编号不能直接当作可访问的官方 PR：本轮访问官方 `pulls/4394` 返回 404，因此引用实际可核的 commit，不猜测其来源仓库。以后新增 issue/PR 跟踪条目前先验证 URL、标题、状态及与已发布版本的关系。[仓库 metadata](https://api.github.com/repos/deepseek-ai/deepseek-harness)、[版本 README](https://github.com/deepseek-ai/deepseek-harness/blob/d743267388641bc76f17c45ce8b4c231aed1d32c/README.zh.md)

## 已登记发布

2026-12-14期次查询完整Releases API：第1页47条、第2页为空，全部draft=false、prerelease=true。本期新增0.3.0-alpha.1／rc.1，最新rc.1。旧45条中alpha.4的updated_at和正文SHA-256变化，ID／peeled commit不变，其余44条登记项无漂移。npm alpha=0.3.0-alpha.1、next=0.3.0-rc.1、latest=0.2.2-rc.5。时间线见[EVOLUTION](EVOLUTION.md)。

| 独立分析 | 选择原因与比较范围 |
|---|---|
| [v0.1.0-rc.7](releases/v0.1.0-rc.7.md) | 当前可见最早公开基线；没有可验证的上一条 release |
| [v0.1.3-alpha.1](releases/v0.1.3-alpha.1.md) | 持久化与生命周期边界；对比 v0.1.2-rc.1 |
| [v0.1.6-alpha.1](releases/v0.1.6-alpha.1.md) | 执行环境、协议与日志默认值；对比 v0.1.5-rc.2 |
| [v0.2.0-rc.2](releases/v0.2.0-rc.2.md) | 对比 rc.1；另明确回看 rc.1 相对 v0.1.7-rc.2 的阶段变化 |
| [v0.2.1-alpha.1](releases/v0.2.1-alpha.1.md) | alpha.2的直接前身、插件与诊断重组；对比 v0.2.0-rc.2 |
| [v0.2.1-alpha.2](releases/v0.2.1-alpha.2.md) | 历史增量；对比 alpha.1 |

2026-12-14新增[0.3.0-alpha.1→rc.1相邻报告](releases/v0.3.0-rc.1.md)，并给alpha.4旧报告补充正文修订注记。

2026-12-07新增[alpha.4报告](releases/v0.2.3-alpha.4.md)，相对alpha.3核查续跑、IM机器人、PTC／SSH、日志目标和兼容迁移。

2026-11-30新增[alpha.3报告](releases/v0.2.3-alpha.3.md)，相对alpha.2核对IM入口、默认配置与兼容迁移。

2026-11-23新增[本期相邻版本报告](releases/v0.2.3-alpha.2.md)，分别评估rc.4、rc.5、0.2.3-alpha.1与alpha.2。

2026-11-16新增[本期相邻版本报告](releases/v0.2.2-rc.3.md)，区分rc.2配置与接口迁移、rc.3历史导入增量。

2026-11-09新增[alpha.3／rc.1报告](releases/v0.2.2-rc.1.md)，区分alpha.2延续、alpha.3实际增量和rc.1发行manifest变化。

2026-10-19新增 [v0.2.1-rc.2 合并报告](releases/v0.2.1-rc.2.md)，逐项区分 alpha.3、alpha.4、alpha.5、rc.1、rc.2 的相邻增量。

其余发布已读取 release 并解析 tag。对格式、模型协议、沙箱修复和默认配置等关键转折补充定向源码核查，但不声称每个版本都做了完整全景评估。各专题正文绑定当时 commit；比较基准与补充范围明确区分。

正文指纹算法：API 返回的 `body` 字符串保持原始 CR/LF，UTF-8 编码后计算 SHA-256；不要先做 Markdown 格式化。以下登记全部47条以支持未来发现旧正文修改，公开 release ID 只是上游条目标识。

### 全部发布的固定 commit、release ID、更新时间与正文指纹

| 官方 tag | Peeled commit | Release ID | updated_at UTC | body SHA-256 |
|---|---|---|---|---|
| dsh-v0.1.0-rc.7 | `99f6f02fecdb7dff40c3fbc9470f5907c29f74ca` | 371725157 | 2026-08-17T13:56:33Z | `7abf5f67e36099e3a1730af700a9637b5fe9ca824bf64a93af44d20a212c6a97` |
| dsh-v0.1.0-rc.8 | `141eb6fef83422698aef7a981029e843e8161534` | 373166049 | 2026-08-21T10:12:17Z | `de037765f44f1f062b5d7af5b3233718baf30fe40846c6fd323cccda77169f15` |
| dsh-v0.1.1-rc.1 | `528c682e061696f5a160f363f236ecbf53cbd006` | 374224613 | 2026-08-21T09:04:11Z | `48e4c1b31b2265d86ae0f168a1eb77c53dd587ef18bc2716b2cc99c54c17e0ff` |
| dsh-v0.1.1-rc.2 | `b150a551b8d465e31e418e1b2eaf5e79bbb7d28e` | 374388128 | 2026-08-21T12:35:08Z | `ef952f3bb480334a91d49a354d6c9f72ac15d9b807d9b2837153bd43536d0bd1` |
| dsh-v0.1.2-alpha.1 | `cd5ef8148158c3a752a658978873241fdf8e2bbc` | 377991936 | 2026-08-28T04:37:55Z | `5de483e86edbe905c43209371cf7c543a7d0a7667caffe1d864b7024ca98be59` |
| dsh-v0.1.2-alpha.2 | `0a53fb55bea101816fa226bb964ae2bed71c343b` | 379296034 | 2026-08-30T13:52:14Z | `9e5f42426f58e619d0afebb710f17b8ab54e67913fdcb86e221cc62d0713ef67` |
| dsh-v0.1.2-alpha.3 | `dd6322d604e00eec1ba5e0c8541159906a21094a` | 379884041 | 2026-08-31T16:03:39Z | `ab6badea167b361148021caa57d021205e5793f439453ae71809168a934b4efe` |
| dsh-v0.1.2-alpha.4 | `4e84901e6471b79ec0338099867ebb4606d12bb5` | 380633709 | 2026-09-01T16:56:25Z | `c955bec093419eb893008b296b5259f27b1016b9286dcb37829e1eac0c5108fb` |
| dsh-v0.1.2-alpha.5 | `db6bdc3576c2d4e7c965e8e3ed0c2a731eed87f5` | 381145530 | 2026-09-02T10:02:56Z | `4099cc3bf0899a6ce1f774486dd6a84d56fcfc82eb2ef14c0c71daaf13b08369` |
| dsh-v0.1.2-rc.1 | `a66e4702047846cdaa10c66c9d3df3951f5ea70d` | 381777538 | 2026-09-04T06:10:55Z | `4237c91aa6d803a6a50064c2efb2f91b4bc187e70751c92a51f253980795f050` |
| dsh-v0.1.3-alpha.1 | `d347e703908d0406b7a7ef80e3a0e594d86b2215` | 382677748 | 2026-09-04T11:34:32Z | `31123414e8d164f660f8f6b0fd88e13b802a75bf6942a9b24c9599f8d3a54739` |
| dsh-v0.1.3-alpha.2 | `82a5fd61a7cf5c293cec4bdff68f455398d685e9` | 384129524 | 2026-09-07T15:03:05Z | `ac77756bd7300317339f88a02fe1130b33b5d4768f30400b235bc6f68e9127bd` |
| dsh-v0.1.5-alpha.1 | `5dda764ed3aa172535a7967b06ff95d9cbfe536a` | 384887562 | 2026-09-08T16:16:04Z | `bd36f715f586c4ec67ce602e33924d7d5133b4a52e758dd1e0d5b62f8e9e5d9b` |
| dsh-v0.1.5-alpha.2 | `b2e3b2a0125854567a4a5fcba75782e42fe84901` | 385585674 | 2026-09-09T14:23:10Z | `23f808223ac5a267fb29912e21136e231e8b876fba6e6a038fe9720e863a6338` |
| dsh-v0.1.5-rc.1 | `183f08e9c6dde7e36cd2318eaee70b0da08fb35e` | 385978363 | 2026-09-10T03:42:23Z | `ee91da82dba70b2c044d6ff86fe840f19819ee520e474a0e0c7fe205f84aaf9e` |
| dsh-v0.1.5-rc.2 | `fb2c4b9e698e30edb738bca4cf0618587db7d203` | 386391166 | 2026-09-10T15:09:34Z | `5a1ca0a1e3ffda87ba448f6f2405e98b27ce29fe00c42b104f3a52541cb49198` |
| dsh-v0.1.6-alpha.1 | `0a15e36e7f82b6ed45af6fa9759f29b40dcd965d` | 388877007 | 2026-09-15T04:59:34Z | `3faca4b25599fb6851bd6454b3c30763014968a523928b8272724b29c9d96877` |
| dsh-v0.1.6-alpha.2 | `ddefc45fbc7f8e46dd73185e68295696d1297887` | 390743959 | 2026-09-17T13:30:16Z | `32f2c4dddf98e97b07401cadfffc95315ff97a7ae6b6140de83dbc64f1126f74` |
| dsh-v0.1.7-alpha.1 | `c36a83ff6bb95e3f82cf79f9be7c724270a8aa61` | 393490604 | 2026-09-22T06:16:27Z | `9584c63f77a1cbbb488c039291222bb1951dac1d201353206949db1739b41a33` |
| dsh-v0.1.7-alpha.2 | `00102833dfaee1da9f48a3a8eae9d34005a75218` | 393884772 | 2026-09-22T15:49:49Z | `0833d289d667e231226789ba07f0053a84c551b64b339530af981ae1119e06d3` |
| dsh-v0.1.7-rc.1 | `46a7f68b0922371ce7144b668b90e377d8e799f4` | 394685472 | 2026-09-23T15:36:47Z | `b130c0f1e58497e53a3085fe44e68a00c5affe25b5f2d5946a1c41125c0719b9` |
| dsh-v0.1.7-rc.2 | `477b4f420553e8a52c2fbccc464d7561b239c443` | 395756051 | 2026-09-27T05:51:24Z | `635137ed7cb00741aa4dc8e177d338422d19bf9bf185e692cabf699f76858139` |
| dsh-v0.2.0-rc.1 | `4878cdabd87d4041bdaff61d04c966883b9fd07a` | 398234978 | 2026-09-28T12:36:21Z | `efdc2176149f0c38d14131867f59673f7050cdd7c6f8c9a8a827995b59263973` |
| dsh-v0.2.0-rc.2 | `639ed015397290b3745d163aafe02ffee4aa3f84` | 399005027 | 2026-09-29T09:42:36Z | `bb4304835bbf3e586a20deda114345a09a62ad150ca201cc62ca500e082ffc76` |
| dsh-v0.2.1-alpha.1 | `5badb15009ae1756c3afe0ae0cef1faafc290ccc` | 402371422 | 2026-10-03T06:42:19Z | `f565c7fa851d9f56db4407f320655993d0ec340a52ea61ed9ef810fecef11e5a` |
| dsh-v0.2.1-alpha.2 | `d743267388641bc76f17c45ce8b4c231aed1d32c` | 407834735 | 2026-10-09T15:10:41Z | `057ac7f6b58dd8e1bea00e1da10449b352953c4f8ff885d26eb3c96355640fd3` |
| dsh-v0.2.1-alpha.3 | `2fbf4359b82fb94c03dcce0b831660d87f12ea5c` | 412754851 | 2026-10-14T16:13:35Z | `4624e9b1226e481b986de77de710528a2fee198e600ee1ed841b0938e0b1e265` |
| dsh-v0.2.1-alpha.4 | `86a402200d95fecef4529d969836f1fe13c6cb0d` | 413857405 | 2026-10-15T13:40:02Z | `01067688a3b07fa5a2949e83707855d4b1e768502d43ab05cf2ae75377caea9c` |
| dsh-v0.2.1-alpha.5 | `1517a4dbca0a2789ff1d41ba439600f8547d23fa` | 414935009 | 2026-10-16T12:23:28Z | `48913e798f41cc5ae2e2d97ee9dd65152a7da78b1351e456287ca25a88c67659` |
| dsh-v0.2.1-rc.1 | `1600d8a1e140dcde43a1a0941940a0480712c011` | 415599682 | 2026-10-17T05:22:10Z | `9ebfa590a078cc8195637af6be23d3a177d3eb42ffc0d071328ad12dce94d40f` |
| dsh-v0.2.1-rc.2 | `687f282e8625c6b8d11ff58211a90524be2e4317` | 415672626 | 2026-10-17T08:16:33Z | `6f087a1d0517e40161019af862dcddf56bbab344618a79d2dc2dece4e1e86d8c` |
| dsh-v0.2.1-rc.3 | `1f81c047fc48fa190a683e469daa699857e9afe8` | 422003676 | 2026-10-23T15:26:39Z | `d6c9a26df88427f6fe5fb4d8d6c13eb45441e9ca0154413918579fa97ba8bcc7` |
| dsh-v0.2.1-rc.4 | `504a01a9578abc2c6f1fb896b1dc322c9fe24f66` | 426210322 | 2026-10-28T03:08:57Z | `c5ac198d97cc39df488386c0eedfac252d59585ed487d080c6a0a921d267bff1` |
| dsh-v0.2.2-alpha.2 | `f3803c96974ad4a94195fb97e5c637e9c2a3afe3` | 426210803 | 2026-10-28T07:00:42Z | `4615624f7592d82521e854ec7b02a809cded45c3689aedae81a02892db5272a8` |
| dsh-v0.2.1-rc.5 | `b830ec950faba0a46dda564be3e2d854afed94f1` | 428584211 | 2026-10-30T02:12:26Z | `15c559979a442117ad0896b5fe7b939efb2b564a81f63792f37967956f5d70bb` |
| dsh-v0.2.2-alpha.3 | `05b1cae8db6e674c5685101494d4eec24652424a` | 432408236 | 2026-11-03T08:27:26Z | `aaf94215cb70714dc49278dcb164c905c71fc64166cd2ce7dc6effe1d642783d` |
| dsh-v0.2.2-rc.1 | `66491b05e3f05ad35bcdd4f6cd7ed26041d9e3db` | 433935433 | 2026-11-04T13:07:14Z | `71662c56501342eae14a2dfb9879423cefce9339b41833b21ef2999272e6a3eb` |
| dsh-v0.2.2-rc.2 | `ddac96760b6edf8fa0fe17cbdcf0b512f4c12b2c` | 441607356 | 2026-11-11T11:33:06Z | `971fe8bcf89e74209469d07d7ddb723241f1200a97b285df8172705a8749e3a1` |
| dsh-v0.2.2-rc.3 | `38a6a5c965aa99ab525161efb7cc5cf1fe62fced` | 443956880 | 2026-11-13T08:04:46Z | `b275c20ff45243ce3886d97b05d98421155cdd1682a870889279289980b518d3` |
| dsh-v0.2.2-rc.4 | `3f321d32bfe382212a8ed8785c1d47a5a300aa23` | 448996768 | 2026-11-17T17:53:41Z | `2d062eae5fde456c1e99c42479e55917f5b5460ca5ac2aca94852057267594cd` |
| dsh-v0.2.2-rc.5 | `9c2670d3bce5275e0d1610272958121af87787bb` | 449981867 | 2026-11-18T12:51:39Z | `2e3e0d740b1a47c7c34e9ab47cb86548b0d1df16603b2a98d23bf980ddc2d76f` |
| dsh-v0.2.3-alpha.1 | `d98f5d68519215da48f3002da2cb9c9d2068d81d` | 454164291 | 2026-11-22T06:40:15Z | `88de77133baaa98d8b09b7005b1ca6495f02cb1723e64c0e1c7953d3ef099116` |
| dsh-v0.2.3-alpha.2 | `4b399c39a6d1479cd84ca591b4d7c88e24d38a96` | 454383540 | 2026-11-22T11:00:39Z | `f815868cbb48180e93c17e2476fb66a9889f6332f5bd82fd828c951dc9529a5c` |
| dsh-v0.2.3-alpha.3 | `841f76d3c51966375ebed9b25512ebce4ac02079` | 461548522 | 2026-11-28T13:16:16Z | `4103353b3b82914ee18ec9b691d4e204d314f73686304e3457f1d88f5e99eded` |
| dsh-v0.2.3-alpha.4 | `da0d9842537f4ce472691d53ad9467eaa5a0b0a8` | 470379072 | 2026-12-08T07:57:13Z | `6dc72f743e1dc0265b6c5187f7046ee4679d7378b6d9c4b764e2bda5ed779263` |
| dsh-v0.3.0-alpha.1 | `741a7ae1a55f760398cf93ae3fd9dbd97cb07e90` | 478255166 | 2026-12-12T09:18:12Z | `f80fead252ead83bc6afda63191db7115be9ba12a3bb8504a5a977005cdc6572` |
| dsh-v0.3.0-rc.1 | `bb6cdc38265d7e445b9ae6e18ff025cc918a9b87` | 479439643 | 2026-12-12T12:10:04Z | `0f75ca7bd0ea0e8c4dd85c94ac3bd5159695663ea3e67591a97f90ed06e1c52c` |

tag 核验应解析到 commit（例如 `tag^{commit}`），不能把 annotated tag 对象的 SHA 当作源码 commit。2026-11-02的alpha.2 peeled commit为 `f3803c96974ad4a94195fb97e5c637e9c2a3afe3`，RC支线rc.5为 `b830ec950faba0a46dda564be3e2d854afed94f1`；对象种类不同本身不是 tag 漂移证据。

## 插件与能力地图的维护范围

插件是每次版本研究的必查内容，不能以主 release 未提及或插件名称未变而跳过。当前默认组成与供应分类只在 [PLUGINS](PLUGINS.md) 维护；逐项能力状态只在 [CAPABILITY-MAP](CAPABILITY-MAP.md) 维护。OVERVIEW 解释产品，EVOLUTION 解释趋势，release 文档解释相邻版本变化，避免复制多份完整清单。

每次检查按所影响的 profile／preset 记录：插件增删、实现或包版本变化、tools／commands／hooks 与接口、权限／配置默认值、依赖和破坏性迁移、实际场景影响。区分随包提供、默认挂载、需配置才生效、官方按需可选与第三方；同时保留 OS、凭据和用户覆盖条件。包与主版本同步时按真实 tag／commit／manifest 记录，不虚构独立插件 release。

对变化包查精确版本 registry 元数据、tarball 与 integrity；可静态解包读取 manifest／配置，但不安装、运行、调用模型或把完整依赖闭包等同少量抽查。tag 与归档不一致、历史包不可取时并列记录，不能自行选择一方改写为已证实运行行为。当前样本、差异及证据缺口集中在 PLUGINS。

CAPABILITY-MAP 使用固定结构：评测维度总览 → 00–13逐维分析 → 36项能力ID证据索引。维度依次为产品承诺、任务入口、控制层、人类节点、权限模型、工作空间、长任务、信任体验、产品指标、评估、可观测性、可靠性、平台能力、自主等级；总览与章节一一对应。总览先定义要求，不按当前功能删减维度；正文一致说明定义边界、检查依据、当前表现与使用限制、版本插件证据、结论及待验证事项。

能力支持状态、证据强度与维度成熟度分开维护。不以功能计数计算成熟度，不设数字总分；未查明的维度要求标待评，不记零分。官方明确排除的窄能力才标不支持，源码或上游测试存在不等于本项目实测。企业功能需说明由 harness 还是上层平台承担，不因外置功能未覆盖而直接判产品失败。

每个 CAP-ID 仅在文末索引保留一份完整记录并分配一个主归属维度，其他维度使用交叉引用；主归属是评测分类，不改变实现范围。综合维度可引用其他维度的记录，不为凑齐分类创建能力。记录保留稳定 ID、支持状态、证据程度、实现归属、版本／条件、限制、固定来源、核查日与下一步问题。共同版本与日期可统一声明，后续只对新证据影响的条目更新，并同步相关维度分析；无变化不为刷新日期重写全图。

所有 Markdown 直接显示，不使用折叠。PLUGINS 继续维护用户能力、默认组合、演进与发行物证据；README 和 OVERVIEW 提供评测阅读入口。历史报告保留既有结构与当时结论，仅在必要时修订链接。每轮检查00–13是否齐全且顺序一致、36项既有ID是否遗漏或重号、主归属是否唯一，以及来源和结论是否一致；新出现且可独立核验的能力才新增ID。

## 2026-11-23检查记录

- 期次：**2026-11-23（北京时间）**；有实质变化，维护七份主文档与一份合并报告。起点为远端公开提交`5e4858589e79783b22b2a0cd61c5d1e9fa6e17ef`，保留已有用户内容。
- Releases：43条，第2页为空，全部预发布且非草稿。旧39条release ID、updated_at、原始body SHA-256和peeled commit均无漂移，四个新增tag均固定到源码提交。
- 相邻比较：rc.3→rc.4、rc.4→rc.5、rc.5→0.2.3-alpha.1、alpha.1→alpha.2分别ahead 8／5／2343／5，behind均0。API文件列表均截至300；固定源码归档逐路径字节比较395／433／7496／488项变化，其中package.json为380／380／425／413，计数不作功能数量或重命名归并。见[报告](releases/v0.2.3-alpha.2.md)。
- 默认与接口：按版本核对搜索选择、Timeline、七个官方连接器、MCP OAuth、PTC、工作目录权限、实验SQLite、推荐、SDK恢复和list_agents等。Timeline／持久终端／跨会话消息默认关闭，JSONL仍默认；Node门槛在alpha.2收紧，排除25.x。
- 发行物：19个精确npm样本SHA-512均匹配dist.integrity，包内版本及40份YAML与固定源码一致，hash台账仅在[PLUGINS](PLUGINS.md#发行包核验与版本纪律)。四版REST assets均为空，网页源码下载与attestation不是桌面二进制。未验证完整依赖闭包、Desktop／Python二进制或签名信任链。
- 安全：[公告页](https://github.com/deepseek-ai/deepseek-harness/security/advisories)未列公开公告；rc.3至alpha.2五版中英文SAFETY字节一致，仍未经安全审计。仅记录Node官方迁移理由及防护边界，未运行漏洞验证或编写攻击复现。
- 结构：00–13及36项CAP-ID、唯一主归属保留；支持／证据／成熟度分开，无数字总分与折叠。历史报告、Superagent等非本期文件不改。
- 访问与限制：云环境启动等待后就绪；网页工具读取npm registry失败，官方registry通过授权云环境可读。公开来源读取未遇访问控制拒绝，未绕过来源限制。未安装运行dsh、调用模型、执行安装脚本／上游测试、写软件补丁或联系上游。
- 待验证：进度与验收对应、报告成本、共享账号／撤权、PTC清理、工作树与SQLite恢复、真实平台兼容。本期未发送额外通知、创建或修改自动化。

## 每周机制

目标时间为**每周一北京时间上午 9 点附近（Asia/Shanghai，UTC 01:00）**。由平台 automations 调度，不通过 GitHub Actions；本仓库的 `on: release` 只能响应本仓事件，不能作为监听上游发布的实现。

**状态：每周跟踪已创建并启用。** 采用灵活时间窗口，目标为每周一北京时间上午 9 点附近；首个计划日为 **2026-10-19**。本次2026-11-23研究与发行覆盖边界已在上方登记；本轮没有创建或修改定时任务，也未重新查询调度状态。

每次执行：

1. 读取本文件和最近版本结论，确认操作目标仍是 ikxky/dsh-watch。
2. 查询完整 release 列表（含预发布，分页直至覆盖已登记基线），识别新增、撤回或改名条目；核 tag→commit、发布时间、prerelease、正文修改和 fingerprint。对本表已登记发布复查正文；区分正文修订、tag 移动与新增 release，不能把 annotated tag 对象与 commit 的差异误报为移动。
3. 检查安全公告、SAFETY 改动和已登记 upstream refs；对真实可访问的 issue/PR 记录其状态、更新时间及相关提交。master 新内容只标为未发布信号。
4. 有实质变化时，沿既有六类研究主题读取 release、固定源码、插件默认组合及发行物差异，再对照14维产品评测检查影响；新增 `releases/<version>.md`，同步 OVERVIEW、FINDINGS、TRACKING 和受影响的 PLUGINS 条目；改变长期趋势、默认值、兼容边界或历史归属时更新 EVOLUTION。对照 CAPABILITY-MAP 的稳定 ID 更新索引中的状态、条件、证据日期与下一步问题，同步主归属及受影响的交叉维度结论；独立新能力才增 ID。候选版累计摘要不能当作当次首次引入。旧 release 正文修订更新原文档和指纹，不制造新版本名。
5. 只按白名单提交这一个公开研究仓库；提交前检查 diff、引用、凭据和来源边界；push 后回读远端 commit 与文件。失败时不得宣称发布完成。
6. 向用户报告改变判断的事项，优先报告安全、重大兼容、默认外发和执行可靠性变化；附来源与文档链接。一般 UI 微调只有改变本项目结论时才报告。

“无实质变化”指没有新发布、重大正文修订、相关安全变化、插件／发行物／能力契约变化或已登记事项的实质状态变化。此时只更新本文件的检查时间、覆盖范围与结果，允许提交这项状态更新；不新增 release 报告，不发送例行空通知。来源不可达等导致机制失效的事项属于运行异常，应简短报告，不按静默成功处理。

## 下一步

1. 2026-11-23静态研究及19个发行样本已登记，完整发行证据仍待补；下一轮继续包含预发布、正文漂移与插件配置，无实质变化只登记状态并保持通知静默。
2. 下一批优先补插件发行一致性、文件交付分层、任务恢复／完成及入口权限差异；具体问题按 CAPABILITY-MAP 的 ID 跟踪，并关联 F-01～F-06。当前仅进行公开资料与源码研究。
3. 如另行开展运行验证，在隔离环境使用非敏感样本，单独记录平台、精确版本、配置、输入和失败证据；不把源码测试的存在写成本项目测试通过。

## 2026-11-30检查记录

- 远端起点：`cf511da6e99f2c53d95f8ff3b9cb265cfea37a58`。先读取七份主文档及全部12份既有版本报告；保留其他专项和历史编辑。
- 全量发布：44条均为预发布，第2页为空；旧43条正文原始UTF-8 SHA-256、ID、更新时间及peeled commit一致。新增alpha.3固定commit见上表。
- 比较：alpha.2→alpha.3 ahead 1150、behind 0；compare文件表300条不完整。完整源码归档逐路径字节比较6287处，其中454个package.json，不作为功能数量。
- 静态归档SHA-256：alpha.2为`d1f98112f7802b63cc2c33ef3827daa2ab4daa137ca10eab282aa46dcf38de7b`；alpha.3为`8dc687a37941c16cbdd4e67b759feb48b616d49448f62cf3bc483f076d244ca1`。未执行归档代码。
- 核查重点：IM来源／分发／去重／回执、applyPatch默认、语音云端、工作树权限、SQLite迁移、SDK及工具接口。9个npm样本及5份YAML一致性只登记在[发行证据](PLUGINS.md#发行包核验与版本纪律)。
- 官方安全公告页未列公开公告，中英文SAFETY与alpha.2字节一致。REST assets为空，网页展开项为两种源码归档及attestation JSON；证明链、Desktop／Python二进制和完整依赖闭包未验证。
- 结构检查：14维顺序、36个CAP-ID及唯一主归属保留，Markdown直接展开。仅公开来源静态研究，不安装运行、调用模型、执行包脚本或安全测试；第三方插件不纳入本期范围。IM支持状态更新不代表运行成熟度提升。

## 历史检查（2026-12-07）

- 远端起点为`03473c0c2200435640e34dde83fa238df3ebff60`，API确认仓库public；先读七份主文档及全部13份既有版本报告，保留其他专项和用户编辑。
- 全量45条发布、第2页为空，全部预发布非草稿；旧44条ID／更新时间／原始正文SHA-256／peeled commit均一致。新增alpha.4固定提交见上表；npm渠道与桌面渠道分开判断。
- alpha.3→alpha.4 ahead 737、behind 0；compare文件列表300项不完整。完整归档逐路径字节差异4034项，其中466个package.json，非功能数量。
- 源码tar.gz SHA-256：alpha.3为`8dc687a37941c16cbdd4e67b759feb48b616d49448f62cf3bc483f076d244ca1`，alpha.4为`94185bb4d8d11c69bb7ffeffea4c9cbd9868c6f862d79dc5b08396500e883ad9`。仅静态读取，未执行归档代码。
- 九个npm样本SHA-512匹配dist.integrity、manifest版本一致，四份根YAML与固定源码一致；精确hash仅登记[PLUGINS](PLUGINS.md#发行包核验与版本纪律)。
- 官方公告页未列公开安全公告，alpha.3／alpha.4中英文SAFETY字节一致；REST assets为空，网页展开项为源码zip、tar.gz、attestation JSON。未验证证明链或Desktop／Python二进制。
- 保留14维、36个CAP-ID及唯一主归属，不使用折叠或数字总分。会话续跑、PTC重建提示、IM按来源分派和远端工具均保留版本／默认／权限条件。
- 未安装运行dsh、调用模型、执行包脚本、连接IM／SSH账号或开展安全测试；完整依赖闭包、真实恢复效果、远端沙箱、GUI入口差异及外部动作幂等仍待验证。没有另行通知用户或更改自动化。


## 最近检查（2026-12-14）

- 远端公开main基线为`a15ebb57389f3b7edb1211317a1489f5e2264698`，无同期报告。读取七份总览及相邻报告后增量维护；其他项目文件不动。
- 全量47条、次页为空、均预发布非草稿；新alpha.1／rc.1 tag直接指向commit。旧45条全量指纹与tag核验：仅alpha.4正文及更新时间改变，ID和commit保持；其余44条一致。alpha.4当前updated_at为2026-12-08T07:57:13Z，旧正文原件未保存，无法精确还原改写内容，旧报告增加回查注记，未推断功能变动。
- 相邻compare：alpha.4→alpha.1 ahead744／behind0，alpha.1→rc.1 ahead21／behind0；两段GitHub files均截于300项。完整源码逐路径字节比较3911／693处，含480／470个package.json，未归并重命名，不作为功能数量。
- 源码tar.gz SHA-256：alpha.4为`94185bb4d8d11c69bb7ffeffea4c9cbd9868c6f862d79dc5b08396500e883ad9`；alpha.1为`34fd88e7330f0564aa2507a7292d33839a4c58fba4d814137bbb444379c73ffd`；rc.1为`1aab073c551afc35684f62baa29a0c4a12b51992baf674c36cfbecefdef50505`。只解包普通文件并静态读取，不执行任何上游代码。
- 两版SDK client中文README同blob `a67213d6ecfd6b7281579977032653b33dcb7ebd`、英文同blob `2be04aea05ba3e195a93eb46fe1babfef9ddc0eb`。这仅证明这两份文档相同，不推断全部SDK／运行时未变。resumeSession契约在alpha.4已存在，本期新增sdk-preset和生命周期迁移分别判断。
- 16个精确npm样本完整性及manifest通过，6份根YAML与源码一致，hash表仅在[PLUGINS](PLUGINS.md#发行包核验与版本纪律)。npm三个dist-tag分别记录；两个Release的REST assets为空，网页仅列源码两格式及attestation，不当作桌面二进制。
- 官方安全公告页未列公开公告，两份SAFETY与alpha.4字节一致，仍为实验未经审计。仅记录产品注意事项与防御边界，无漏洞复现。第三方dsh-context仅引用v0.94.1维护者兼容记录，不评为官方能力。
- 14维框架、36个CAP-ID、唯一主归属及原支持分类保留；增量更新受影响维度与证据。未做安装运行、账号接入、SSH、模型调用、二进制／证明链、性能或端到端恢复验收。完整依赖闭包与旧正文具体差异仍是缺口。
