# Prompt Optimizer · 提示词优化

Turn a rough request into a prompt you can paste into another model. The skill handles everyday, technical, and planning tasks in English or Chinese. It can use relevant project files, preserve template variables, and revise or restore an earlier draft in the same chat.

## Install in Codex · 安装到 Codex

Paste this line into a Codex chat.

```text
$skill-installer install https://github.com/jayhuangsci/betterOptimizier/tree/main/skills/optimize-prompt
```

For Claude Code, install it for your account with the following terminal command. [Skills CLI requirements](https://github.com/vercel-labs/skills#install-a-skill)

```sh
npx skills add jayhuangsci/betterOptimizier --skill optimize-prompt -a claude-code -g
```

## Try it · 用法

```text
$optimize-prompt Improve this prompt for a city planner: "Explain what {{readings}} tell us about air quality."
```

In Claude Code, use `/optimize-prompt`.

```text
/optimize-prompt 请改写下面的提示词。根据 {{会议记录}} 提取待办事项，保留原文中的负责人和截止日期。
```

The default reply is the rewritten prompt. Ask for a score to see the rubric, or say “keep the variables and make it shorter” to revise it.

Adapted from geq1fan’s prompt optimizer. [Upstream revision](https://github.com/geq1fan/prompt-optimizer-skill/tree/7e3fedd8cfbea7d1fd9198e88c34317c532283d3) · [MIT license for this skill](skills/optimize-prompt/LICENSE)

---

先看整体：这五层到底在分什么工

整套系统把 smart city 看成一个 partially observed dynamic system。意思是：真实城市状态存在，但你看不到它本身，只能看到带噪声、带偏差、可能还会丢失的传感器观测。所以系统不能直接把 “sensor reading = truth”，而要一层层把“观测”变成“对真实状态的估计”。这也是为什么你的设计从一开始就强调保留 uncertainty、conflict、provenance，而不是过早做硬判断。

往上走的主线是：

raw sensing → local fusion → regional state estimation → city analytics

旁边还有一条控制线：

trust / security / communication control → 反向调节前面各层

所以它不是纯前馈系统，而是一个带反馈的 sensing-and-inference architecture。

Layer 1：Local Observation Modeling

这一层最重要的任务只有一句话：

把原始传感器输出，变成后续层可以“安全使用”的 observation tuple。

这一层在干什么

这里面对的是最原始的数据：

temperature
humidity
gas
pollution
smoke
traffic features
timestamp
location estimate
sensor health metadata

但这些东西本身不能直接拿去做高层判断，因为原始数据有几个根本问题：

第一，有噪声。
温度传感器测到 31.4，不代表真实环境一定就是 31.4。

第二，有偏差。
有些气体传感器可能长期漂移，读数整体偏高。

第三，时间和位置也不完全准。
如果一个观测时间戳错了几秒，或者位置有偏差，那它在后续的 spatial-temporal fusion 里可能会被放到错误的位置和时间。

所以 Layer 1 的工作不是“做决定”，而是做 measurement conditioning：
把一堆 raw readings 整理成带上下文的 observation tuple，包括：

value 或 event score
timestamp
location 或 location confidence region
uncertainty
provenance
为什么用 Bayesian observation model

你文里放的第一个关键算法是 Bayesian observation models。

它的作用不是搞特别复杂的贝叶斯推导，而是表达一个重要思想：

观测值是“由真实状态生成出来的 noisy measurement”，不是物理真值本身。

比如真实污染浓度是一个 hidden state，传感器只是给了一个 noisy observation。
Bayesian observation model 的好处是，它天然允许你写成：

hidden state：真实世界状态
observation：传感器读数
uncertainty：这个观测大概有多可信

这正好符合题目要求里 “unobservable underlying physical states” 的设定。

covariance / confidence interval 是干什么的

这也是 Layer 1 的关键输出。

你不能只传一个数值给下一层，因为下一层融合时需要知道：

这个读数有多稳
它的方差大不大
它跟其他读数冲突时该给多大权重

所以 continuous variable 不只是一个 mean，还要配：

covariance
或 confidence interval

这相当于告诉上层：

“我看到的是 31.4，但这不是绝对确定；我可能有 ±0.8 的不确定性。”

没有这个，Layer 2 做 Bayesian fusion 时就只能把所有节点当成同样可信，这会很危险。

lightweight event posterior score 是干什么的

对于 smoke、traffic anomaly 这类事件，底层设备通常不会直接给你一个“物理量”。
它更像给出：

某个事件出现的 score
某种类别的 support
某个 detector 的 posterior-like output

所以这类输出不是连续场数值，而是 event evidence。你的设计把它写成 lightweight event posterior score，这很合理，因为底层设备算力有限，不适合做重型分类，但可以给出一个本地事件证据分数。

bounded time synchronization / localization confidence modeling 为什么放这层

因为只有这一层最接近数据源。
如果时间和位置的误差不在最早阶段暴露出来，后面层会默认这些元数据是“准的”，那整个系统会在错误前提上进行融合。

举个最简单的例子：

两个节点其实在不同时间看到 plume
但因为 timestamp 偏差，被系统当成同一时刻观测

那 Layer 3 很可能 reconstruct 出一个错误的 spatial field。

所以这层把 time/location confidence 一起输出，是为了让后面层知道：
不仅 measurement 本身不确定，metadata 也可能不确定。

这一层的核心风险

你文里写得很对：
最危险的不是 noisy sensor，而是 biased but overconfident sensor。

因为 noisy sensor 至少 variance 大，后面容易降权；
但一个“很自信地错”的节点，会在后续 fusion 里被误当成高质量 anchor。

Layer 2：Neighborhood Fusion and Edge Summarization

这一层的任务是：

把附近节点的观测先在本地融合掉，尽量别什么都往上游传。

这一层在干什么

输入来自 Layer 1 的 observation tuples，再加上：

peer messages
trust priors
neighborhood topology

输出变成：

fused local estimates
event beliefs
conflict indicators
missing-node masks
compressed summaries
urgent alerts

这说明这一层做的是 local cooperative inference。
它不直接管全城，只管“我这一小片区域附近的节点，能不能先把重复、冲突和局部事件搞清楚”。

为什么 continuous variable 用 trust-weighted Bayesian fusion

因为连续环境变量通常具有局部冗余。
比如一条街上的温度、湿度、常规污染水平，相邻传感器看到的大体是同一个底层过程，只是各自有噪声。

最简单的方法当然是平均，但平均有三个问题：

不区分哪个节点更可信
不考虑 uncertainty
一旦有 faulty node，平均值会被拖偏

所以你这里用 trust-weighted Bayesian fusion，本质上是在做两件事：

用 uncertainty 控制“统计意义上的权重”
用 trust 控制“系统意义上的权重”

也就是：
不只是看谁测得稳，还要看谁历史上更可靠。

为什么 event evidence 用 Dempster-Shafer fusion

这是这一层最有辨识度的算法选择。
你文里说得很清楚：heterogeneous event evidence 经常不是干净概率，而是 incomplete support 和 explicit ignorance。

比如：

smoke detector 说“像烟，但不确定”
gas sensor 说“有异常，但不一定是火”
traffic anomaly detector 说“这个 pattern 不正常”

这些东西很难直接平均。
Dempster-Shafer 的好处是，它允许你表达：

support for hypothesis
support against hypothesis
ignorance
conflict

也就是说，它特别适合“证据不完整、不同模态之间意见不一致”的场景。

这里你可以这样理解：

Bayesian fusion 更像“连续数值观测的统计合并”
D-S fusion 更像“异构事件证据的 belief-level combination”

这就是为什么这两个算法不应该放反。

local consensus 在干什么

你文里写了 local consensus。
它的作用不是追求哲学上的“一致”，而是为了在邻域内快速形成一个相对稳定的 local view。

比如一个区域里 8 个节点里有 6 个都支持存在异常，2 个反对，那么 edge cluster 可以先形成一个 local decision summary，而不必把全部 raw stream 都发到上层。

这能减少 uplink 开销，也提高本地响应速度。

event-triggered reporting / adaptive duty cycling 为什么重要

这是这层对通信和能耗约束的回应。题目明确要求处理 bandwidth、latency、partial infrastructure、energy constraints。

逻辑很简单：

正常时段：没必要高频上报，发 summary 就够
不确定升高：增加本地交换频率
事件怀疑出现：触发 urgent path
电量低 / 网络堵：降采样、降频、压缩

所以这层不仅做 fusion，还做 information triage：
判断哪些信息值得立刻上传，哪些可以本地消化，哪些可以延迟。

这一层的核心风险

你写的是：overly aggressive local summarization can suppress sparse but real events。

这个很重要。
如果局部融合为了省带宽过度压缩，少数节点看到的真实异常会被“多数正常读数”淹没。
所以这层的 challenge 是：

既要压缩，又不能把异常压没。

Layer 3：Regional Spatio-Temporal State Estimation

这一层是整套系统的“推理核心”。

它要做的不是简单融合，而是：

基于局部汇总结果，估计一个区域内隐藏的、随时间变化的环境状态。

这一层在干什么

输入是：

local fused summaries
trust weights
conflict metrics
dropout masks
regional topology

输出是：

posterior state vectors
uncertainty maps
reconstructed fields
event trajectories
rapid-change indicators

这一层已经不再只看“某个节点测了什么”，而是在问：

这个区域真实污染场大概长什么样？
这个字段随时间怎么演化？
哪里是 smooth background？
哪里是 localized deviation？
缺数据的时候我该怎么补、怎么预测？

这正好对上题目里的：

hidden states
spatial correlation
temporal evolution
smooth vs anomaly
missing data / dropout
state-space model 为什么是主骨架

因为这一层处理的是 latent dynamic state。
state-space model 适合这种问题，因为它天然分成两部分：

state transition：真实状态如何随时间演化
observation model：观测如何从状态产生

这和整个题目是高度一致的：
城市真实环境状态看不见，只能通过 noisy observations 间接推断。

所以这里最本质的不是 Kalman 或 particle，而是：
先承认这是一个 hidden-state dynamic inference problem。

Kalman filtering 在这里具体做什么

你稿子里说它适合 smooth latent fields。
这很合理。

Kalman filter 的典型应用场景是：

状态变化比较平滑
线性或近似线性
噪声可以近似高斯

比如：

background temperature drift
常规污染背景水平
缓慢变化的 humidity field

Kalman 的强项是：

prediction-correction 结构清晰
能自然传播 uncertainty
遇到短时 missing observation 时还能先 prediction 顶上

所以它特别适合题目里的：

temporal tracking
missing nodes
smooth large-scale variation
particle filtering 为什么也要有

因为不是所有城市过程都平滑、近高斯。
比如：

smoke plume
gas leak
abrupt traffic incident

这些东西往往：

非线性
非高斯
可能多峰
突然出现

Kalman 对这种过程容易过度线性化、过度平滑。
particle filter 的优势是用一组 samples 去近似 posterior，所以对复杂动态更灵活。

你的设计把 particle filtering 放在 abrupt events 上，是在表达：
正常背景和突发事件不能用同一种统计近似硬套。

switching dynamics 在这里是什么意思

这一点很关键。
switching dynamics 不是单纯再加一个模型名，而是在说：

系统要允许“不同运行模式”之间切换。

比如：

平时是 normal regime
发生事件时进入 abnormal regime

在 normal regime 下，状态可能平滑、变化慢；
在 event regime 下，状态会突然变化、局部剧烈、传播模式也不同。

所以 switching model 的作用就是让系统知道：

“不是所有时刻都在同一套 dynamics 下运行。”

这比一套固定模型更符合 smart-city 场景。

GP / graph models 为什么放在这一层

因为这一层负责 field reconstruction。
你不是只想知道“哪里有传感器”，而是想构建 continuous city profile。题目也明确要求 continuous spatio-temporal profiles、spatial variation visualization、smooth vs irregular distinction。

GP / kriging 的作用

GP 或 kriging 本质上是在做：

利用 spatial correlation
从离散采样点推断未观测位置
给出不确定性

比如某个街区没有节点，你也希望知道大概污染水平，但同时要知道“这里其实很不确定”。

graph model 的作用

graph-based spatial modeling 强调的是：
城市依赖关系不一定是纯欧氏距离。
真实传播可能受：

road corridors
urban canyons
barriers
network topology

影响更大。

所以 graph model 是在说：
城市空间不是一张光滑平面，而是带结构的空间。

这一层的核心风险

你写的是：
model mismatch can oversmooth plumes or miss corridor effects。

这正是 Layer 3 最大的风险。
因为这层开始依赖模型，一旦模型错了，就会“很系统地错”。

Layer 4：City Analytics and Visualization

这一层不再做底层推断，而是做：

把多个区域的 posterior 拼成全市级 knowledge layer，让人类操作员和上层应用能用。

这一层在干什么

输入：

regional posterior maps
event hypotheses
uncertainty surfaces
historical baselines

输出：

city-wide maps
uncertainty overlays
anomaly rankings
rapid-change alerts
sensing-gap diagnostics

这里的重点不是“再做一次 sensor fusion”，而是：

cross-region comparison
context-aware anomaly analysis
operator-facing products
Bayesian hierarchical integration 为什么放这里

因为不同区域已经各自有 posterior 了。
这时候 city layer 要做的不是回到 raw sensor level，而是把 region-level posterior 进一步集成成 city-scale picture。

Bayesian hierarchical integration 的意义是：

保留每个区域自己的 uncertainty
在更高层做 cross-region aggregation
区分 local outlier 和 city-scale pattern

举个例子：
某个区域污染高，不一定是异常；
如果全城都高，那可能是大尺度天气/交通背景。
Hierarchical integration 正是用来处理“局部 vs 全局”的。

residual analysis 为什么比 thresholding 更好

你稿子里说 residual analysis and change-point detection are preferred to thresholding。

这是对的，因为 anomaly 不是“值大就异常”，而是：

相对于这个地点、这个时间、这个历史背景，它是不是不该这么大。

比如：

主干道晚高峰污染高，可能正常
居民区凌晨污染高，可能异常

residual analysis 的核心是：
用 observed value - expected baseline 去看异常，而不是只看绝对值。

change-point detection 是干什么的

它负责找“什么时候开始变了”。
这对应题目里的 rapid-change detection。

比如：

某区域污染水平一直平稳
突然在 10 分钟内快速抬升

这种变化的意义不在“现在高不高”，而在“是不是突然进入了另一种状态”。

所以 change-point detection 是 temporal abnormality 的工具。

visualization with uncertainty overlays 为什么重要

因为题目明确要求 visualization，而且你整个设计又一直强调 uncertainty。

如果 city map 只画 mean，不画 uncertainty，操作员会误以为整张图一样可靠。
但真实情况是：

有些区域被很多节点覆盖，推断稳
有些区域数据稀疏，只是模型推出来的

所以 uncertainty overlay 让图不仅告诉你“估计是什么”，还告诉你“估得有多稳”。

这一层的核心风险

你写的是：
ignoring posterior uncertainty would cause weakly supported estimates to be treated as hard anomalies。

非常准确。
Layer 4 最大的问题不是不会看图，而是“把推断结果当成事实”。

Layer 5：Trust, Security, and Communication Control

这一层不是普通数据处理层，而是 cross-cutting supervisory layer。
它像一个系统监管者，盯着整套网络是不是还可信、还省电、还通畅。

这一层在干什么

输入：

conflict statistics
innovation residuals
packet loss
battery state
authentication results
node behavior history

输出：

trust weights
suspicion flags
duty-cycle updates
reporting thresholds
bandwidth priorities

它本质上在回答三个问题：

哪些节点更可信？
现在网络资源紧不紧？
接下来应该怎么调 sensing / routing / reporting policy？
trust scoring 是干什么的

trust scoring 不是身份认证，而是行为层面的可靠性估计。
一个节点就算有合法身份，也可能：

传感器坏了
长期漂移
被攻击
在某种环境条件下异常

所以 trust score 反映的是：
这个节点最近在系统里表现得像不像一个可靠信息源。

它通常会参考：

和邻居是否一致
和历史模型 residual 是否长期异常
是否经常在关键时刻掉线
是否频繁产生 conflict
redundancy checks / cross-modal consistency validation 为什么必要

因为光看单一模态容易被骗。
比如：

污染传感器说异常
但气象条件、邻近区域、相关模态都不支持

那就要打问号。

cross-modal consistency 的意义就是：
不同模态之间相互验证。

例如：

smoke evidence 出现时，是否伴随某些 gas pattern？
traffic anomaly 是否伴随局部污染/流量变化？
某节点的值高得离谱时，邻近 anchor 是否也支持？

这层不是在做最终物理判断，而是在为下游提供“该不该信它”的信号。

cryptographic provenance 为什么还不够

这是你设计里很好的一个点。
你明确写了：authentication proves origin but not physical truth。

意思是：

我可以知道这条消息是不是这个节点发的
但我不知道这个节点说的是不是对的

所以 cryptographic integrity 只能解决：

身份
消息未被篡改
provenance

它不能解决：

传感器漂移
节点被物理损坏
被攻陷后持续输出错误但形式合法的数据

所以 trust layer 必须和 security layer 联动，不能只做 crypto。

hierarchical communication control 在干什么

这一层还负责通信策略。
不是所有数据都值得走 shared carrier backhaul。题目也明确说 infrastructure 是 limited、shared、not fully controllable。

所以 Layer 5 决定：

什么留在 local mesh
什么以 summary 形式上传
什么必须 urgent path 直达上层
电量低时谁先降低 duty cycle
拥塞时谁优先传

这就是为什么它叫 communication control，而不只是 security。

这一层的核心风险

你文里写的是：
an authenticated but biased node remains dangerous if identity is mistaken for correctness。

这句话基本就是 Layer 5 的核心思想。

层与层之间是怎么连起来的

把五层单独讲完后，再把它们连起来看，就更清楚了。

Layer 1 → Layer 2

Layer 1 提供的是 uncertainty-aware observations，不是裸读数。
Layer 2 用这些信息做 local fusion 和 outlier suppression。Continuous variable 用 mean + covariance，event 用 posterior score 或 belief mass。

Layer 2 → Layer 3

Layer 2 不上传全部原始数据，而上传：

fused estimates
conflict
trust-adjusted summaries
dropout masks

Layer 3 拿这些做 regional state estimation 和 field reconstruction。

Layer 2 → Layer 4

这里有一条 urgent path。
也就是说，突发事件不用等完整区域平滑完成，可以先给 operator 发 warning。

Layer 3 → Layer 4

Layer 3 提供的是 posterior field maps、covariance surfaces、event trajectories。
Layer 4 用它们做 visualization、anomaly ranking、cross-region comparison。

Layers 2–4 → Layer 5 → Lower layers

上面几层把 residual、conflict、battery、authentication outcomes 交给 Layer 5；
Layer 5 再把 trust weights、routing priorities、reporting thresholds 发回下层。

所以整个系统形成闭环：

观测 → 融合 → 估计 → 分析 → 反向调参

最后用一句最通俗的话概括五层

你可以把它记成：

Layer 1：先把“测到了什么”整理成“可信度明确的观测”
Layer 2：先在附近把重复和冲突处理掉
Layer 3：把局部信息变成区域级“真实环境状态”的估计
Layer 4：把多个区域拼成全市级图景，并判断哪里异常
Layer 5：持续判断谁可信、网络怎么省、数据怎么传更合理
