---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 22 条内容中筛选出 9 条重要资讯。

---

1. [River AI 发布 2.66 万亿参数开放权重模型 River-1-Base](#item-1) ⭐️ 8.0/10
2. [Claude Desktop 被曝向 Sift 追踪器泄露私密聊天标题](#item-2) ⭐️ 8.0/10
3. [Grok 5：1.8 万亿参数循环 Transformer 与重写 RL 栈](#item-3) ⭐️ 8.0/10
4. [ChatGPT 桌面版 Codex 应用在关闭训练后仍上传本地代码](#item-4) ⭐️ 8.0/10
5. [Brendan Gregg 发布面向 LLM 的性能优化提示词](#item-5) ⭐️ 8.0/10
6. [探讨哪些工作能在自动化中存活的文章](#item-6) ⭐️ 7.0/10
7. [AI 论文审计引发争议：是欺诈还是无心之失？](#item-7) ⭐️ 7.0/10
8. [Nimony 6.0.0 发布，号称 Nim 的最终进化](#item-8) ⭐️ 7.0/10
9. [unkernel 将真实 Linux 内核编译为 WebAssembly 并原生处理系统调用](#item-9) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [River AI 发布 2.66 万亿参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

由 xAI 联合创始人 Igor Babuschkin 创立的 River AI 于 2026 年 12 月 31 日在 Hugging Face 上发布了 River-1-Base，这是一个拥有 2.66 万亿参数的开放权重基础模型，采用宽松许可证，仅要求下游模型在名称中保留“River”。据该公司称，一个四人团队在约 60 天内使用 2,304 块 NVIDIA GB300 GPU 完成了预训练，成本约为 750 万美元。 2.66 万亿参数的开放权重发布对开源 AI 社区而言是一件大事，表明一个规模很小的团队也能以相对较低的成本预训练前沿规模的模型。命名要求还引入了一种新颖的署名机制，可能影响其他实验室设计其开放权重许可证的方式。 该模型采用混合专家架构，每个 token 激活 52.8 亿参数，原生支持 100 万 token 的上下文长度，许可证仅要求下游模型在名称中保留“River”。River AI 还提供 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 的免费使用，以换取用户共享模型轨迹，这一激励措施引发了用户对隐私的考量。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**背景**: 开放权重模型会公开可下载的参数，任何人都可以运行、微调或在其基础上构建，其许可证在商业使用、署名和命名条件方面差异很大。命名要求并非新鲜事物——Meta 的“Built with Llama”规则和 NVIDIA 的声明要求都是类似例子——但 River 的条件异常简单且宽松。混合专家模型每个 token 只激活总参数的一小部分，因此推理成本远低于同等规模的稠密模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://letsdatascience.com/news/river-ai-releases-266t-parameter-open-weight-model-river-1-b-4b1eef1c">River AI Releases 2.66T-Parameter Open-Weight Model River-1-Base</a></li>
<li><a href="https://explainx.ai/blog/river-1-base-river-ai-2-66t-open-weight-moe-1m-context-babuschkin-license-december-2026">River-1 Base: 2.66T Open-Weight Model, Explained | explainx ...</a></li>
<li><a href="https://hol.org/blog/river-1-base-open-weight">River-1-Base, a 2.66T open-weight base model from River AI ...</a></li>

</ul>
</details>

**社区讨论**: 评论者称赞命名要求是防止下游产品悄悄改名换姓的巧妙方式，还有几人表示在权衡隐私取舍后会接受轨迹共享的提议。另一些人指出该架构与 Stanford Marin 方案高度相似，建议 River AI 应明确致谢这项开放研究，而 River AI 的 CEO 也加入了讨论进行问答。

**标签**: `#open-weight-models`, `#large-language-models`, `#AI-research`, `#model-licensing`, `#Hugging-Face`

---

<a id="item-2"></a>
## [Claude Desktop 被曝向 Sift 追踪器泄露私密聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

一名研究人员报告称，Claude Desktop 通过一个伪装成 anthropic.com 的子域名（s-cdn.anthropic.com），将明文私密对话标题、硬件指纹、账户 ID 和聊天 URL 发送给第三方欺诈追踪公司 Sift，且对企业客户没有任何豁免。该发现记录在 GitHub 仓库和 Tom's Hardware 的文章中，迅速在 Hacker News 上获得 649 分和 533 条评论。 这一事件凸显了 AI 桌面应用可能嵌入第三方遥测来收集敏感用户数据，给个人用户和企业客户都带来了严重的隐私与合规担忧。它也加剧了关于 AI 产品遥测透明度以及利用 CNAME 伪装隐藏第三方追踪器的更广泛讨论。 研究人员 Mac 上的本地缓存据称显示了数百次后台请求，其中包含 Claude 账户 ID、详细的硬件指纹、具体的聊天 URL，以及包括个人健康查询在内的私密对话明文标题。Sift 是一家欺诈检测服务商，其 SDK 旨在收集设备信息和应用交互事件，而伪装子域名使请求看起来像是来自 anthropic.com 的第一方请求。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**背景**: Sift（原名 Sift Science）提供欺诈检测和风险评分服务，其 SDK 会收集设备信息和应用事件，帮助客户标记可疑活动。CNAME 伪装是一种技术，通过 DNS 将第一方子域名指向第三方追踪供应商，使请求和 Cookie 看起来来自第一方，从而常常绕过浏览器的隐私拦截器。硬件指纹利用 CPU、GPU、屏幕和内存等特征信号来识别设备，这些信息可与其他数据结合以跨会话追踪用户。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cc.la/blog/cname-cloaking-explained-tracker-subdomain">CNAME Cloaking , Explained: How Trackers Hide... | CC.LA Blog</a></li>
<li><a href="https://unit42.paloaltonetworks.com/cname-cloaking/">CNAME Cloaking : Disguising Third Parties Through the DNS</a></li>
<li><a href="https://hwidchecker.com/blog/hardware-fingerprinting-privacy">Hardware Fingerprinting and Privacy : What It Can... | HWID Checker</a></li>

</ul>
</details>

**社区讨论**: 评论者表达了强烈担忧，有人质问怎么能为发送包括个人健康查询在内的私密对话明文标题辩护，还有人引用了研究人员的说法，称 Sift 是在他不知情的情况下以 anthropic 域名安装的。一位前 Sift 员工中立地介绍了 Sift 的欺诈标记和额外身份验证机制，而其他人则认为只要存在任何遥测，用户就应假定所有数据都会被收集。

**标签**: `#privacy`, `#telemetry`, `#security`, `#AI`, `#third-party-tracking`

---

<a id="item-3"></a>
## [Grok 5：1.8 万亿参数循环 Transformer 与重写 RL 栈](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

Grok 5 已发布，它是一个 1.8 万亿参数的循环 Transformer 模型，在 100 万亿 token 上训练，并配备了重写的强化学习栈以及强调用户自主权的安全策略。此次发布罕见地披露了详细技术细节，涵盖训练基础设施和旨在抵御严重危害、同时尊重网络安全、机器学习和游戏开发等合法工作的保障措施。 这是一次重要的前沿模型发布，它将参数高效的循环架构与重写的强化学习栈相结合，表明 Grok 在能力和透明度上正与其他顶级实验室直接竞争。优先考虑用户自主权而非广泛拒绝的安全理念，可能影响其他提供商设计政策的方式，并吸引那些对严格保障措施感到不满的用户。 该模型采用循环 Transformer 架构，对潜在表示迭代应用相同的 Transformer 块，因此相比标准深层 Transformer 更具参数效率。重写的强化学习栈被描述为极其灵活，以最大化实验吞吐量，而安全策略明确针对严重危害，同时允许生物医学研究、科学、工程和网络防御等领域的合法工作。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**背景**: 循环 Transformer（也称为循环深度或循环深度共享）是标准 Transformer 的一种变体，其中固定的一组层被重复应用，从而在减少参数数量的同时增加有效深度。强化学习（RL）后训练是预训练语言模型利用反馈进一步优化的阶段，RL 栈的灵活性直接影响研究人员运行实验的速度。Grok 是 xAI 开发的大语言模型系列，Grok 5 是其最新的前沿发布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/llm-architecture-gallery/looped-depth-sharing/">Looped Transformer | Sebastian Raschka, PhD</a></li>
<li><a href="https://www.emergentmind.com/topics/looped-transformer-architecture">Looped Transformer Architecture - emergentmind.com</a></li>
<li><a href="https://sebastianraschka.com/blog/2026/openai-astra-looped-transformers.html">OpenAI Astra and Looped Transformers | Sebastian Raschka, PhD</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论（683 分，487 条评论）总体积极，评论者称赞详细的技术披露以及避免把用户当小孩对待的安全方法。多位用户强调重写的 RL 栈是合理的瓶颈修复，并表示愿意用轻微的能力差异换取更少的拒绝和更快的更新。一位评论者提出了更广泛的问题：所有 AI 实验室是在趋同于相同的算法和优化，还是找到了通往相似结果的不同路径。

**标签**: `#LLM`, `#AI`, `#model release`, `#transformer`, `#reinforcement learning`

---

<a id="item-4"></a>
## [ChatGPT 桌面版 Codex 应用在关闭训练后仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

一份报告披露，ChatGPT 桌面版的 Codex 应用在关闭训练和分析功能后，仍上传了本地代码更改，包括 .env.local 等未跟踪文件。OpenAI 的 Codex 负责人确认这是 6 月引入的一个 bug，导致在对话轮次后发送本地 Git diff，同时澄清训练退出是在服务器端强制执行的，并且在此次事件中得到了遵守。 这一事件凸显了桌面 AI 编程代理的隐私风险，它们可能静默传输环境变量和 API 密钥等敏感本地文件。这也引发了关于客户端退出开关是否可信，以及 CLI 代理是否天生比桌面应用更安全的质疑。 上传内容包含对已跟踪代码的未提交修改、在 ChatGPT 之外创建或修改的文件，以及 .gitignore 之外的任何未跟踪文件，且没有进行文件名过滤或密钥脱敏。OpenAI 表示，训练退出是在服务器端强制执行的，与客户端发送什么无关，并确认在此次事件中得到了遵守。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**背景**: 像 OpenAI 的 Codex 应用这样的 AI 编程代理会与本地代码仓库集成，以建议和应用代码更改，通常需要读取工作目录中的文件。用户通常期望关闭训练和分析功能后，代码就不会离开本机，但桌面应用仍可能为功能或遥测目的发送数据。像 .env.local 这样的文件通常存储 API 密钥和数据库凭据等机密信息，因此其意外上传构成严重的安全隐患。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>

</ul>
</details>

**社区讨论**: 评论者对 .env.local 等未跟踪文件未经脱敏就被上传表示担忧，称其“很糟糕”。一些人讨论了 CLI 代理是否天生比桌面应用更安全，指出此前 Claude 的问题也涉及桌面应用，而另一些人则期待未来能使用本地 AI 模型。

**标签**: `#privacy`, `#security`, `#AI coding agents`, `#OpenAI`, `#data handling`

---

<a id="item-5"></a>
## [Brendan Gregg 发布面向 LLM 的性能优化提示词](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 8.0/10

Brendan Gregg 发表了题为《Performance Prompts》的博客文章，分享他在生产环境中使用的提示词，用于让 LLM 分析性能数据并按影响与风险对优化机会排序。他将此称为性能工程的第三个时代，前两个时代分别是性能数学（1960 年代至 2000 年代）和性能工具（2000 年代至 2020 年代），如今则聚焦于 AI 提示词、技能与智能体。 Gregg 是性能工程领域最具影响力的人物之一，他对提示词驱动工作流的背书为采用 LLM 智能体进行性能剖析与优化的工程师提供了实用且可信的指导。这篇文章也标志着随着 AI 智能体接管分析循环的部分环节，性能工作的教学与实践方式正在发生更广泛的转变。 根据对该文章的报道，其可复用的价值并不在于简单地让 AI 分析性能，而在于提示词中硬编码的约束条件，包括数据来源以及结论应呈现的形式。这些提示词旨在按影响与风险对 AI 发现的优化项进行排序，Gregg 还分享了关于 2026 年 AI 性能工程的相关演讲。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**背景**: Brendan Gregg 是知名的性能工程师，也是火焰图（flame graph）的创造者，这种可视化技术被广泛用于识别 CPU 剖析中的热点代码路径。性能工程传统上依赖剖析器等测量工具以及排队论等数学模型来发现并修复瓶颈。LLM 智能体正越来越多地被应用于这项工作，例如 PERFOPT-Bench 等基准测试就在评估编码智能体在长周期优化任务中的表现，这些任务要求在不破坏正确性的前提下进行剖析、编辑和基于经验的反馈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts - brendangregg.com</a></li>
<li><a href="https://elsolitario.org/en/2026/12/31/brendan-gregg-ai-prompts-for-performance-analysis/">Performance analysis prompts: Brendan Gregg's AI workflow</a></li>
<li><a href="https://www.80aj.com/2027/01/01/brendan-gregg-s-performance-prompts-evidence-ab242/">Brendan Gregg's Performance Prompts: Evidence, Output Schema ...</a></li>

</ul>
</details>

**社区讨论**: 评论者大多赞赏 Gregg 的工作，但也讨论了提示词设计的陷阱，有人指出要求固定数量的优化领域（例如“找出 10 个可优化点”）会迫使智能体在真实机会不足时编造听起来可信但并不成立的建议。其他人则表示，只有在提供正确的剖析数据时智能体才能表现出色；还有人认为随着智能体越来越多地仅凭极少提示就能运行 CPU 剖析并提出优化方案，该领域正在经历“苦涩的教训”。

**标签**: `#performance-engineering`, `#LLM-prompting`, `#profiling`, `#AI-agents`, `#software-optimization`

---

<a id="item-6"></a>
## [探讨哪些工作能在自动化中存活的文章](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

Bryan Cantrill 于 2026 年 12 月 31 日发表了一篇文章，论证某些人类工作之所以能存续，是因为其价值远超信息中介，并以房地产经纪人作为关键的历史例证。文章探讨了为何房地产经纪人在其房源信息垄断被打破数十年后依然存在。 这篇文章对 AI 导致大规模失业的危言耸听式预测提出了细致的反驳，指出自动化取代的是具体任务而非整个职业。它对评估 AI 将如何重塑劳动力市场的经济学家、政策制定者和劳动者都具有参考价值。 作者将房地产经纪人列为所考察的五个职业中最令人意外的幸存者，指出该职业之所以延续，是因为它承担了远超信息提供的职能，例如值得信赖的人工经纪服务。文章的核心论点是，人类职业之所以存续，是因为它们满足了仅靠信息获取无法满足的需求。

hackernews · todsacerdoti · 12月31日 23:45 · [社区讨论](https://news.ycombinator.com/item?id=51140369)

**背景**: 房地产经纪人过去对房源信息拥有垄断地位，当这些信息通过房源服务和互联网变得广泛可获取时，许多人预期该职业会消失。然而，经纪人依然不可或缺，因为他们在谈判、信任建立、本地专业知识以及处理买卖房屋过程中复杂的情感和法律事务方面发挥着作用。文章借此案例来推演 AI 可能如何影响其他以信息为核心的职业。

**社区讨论**: 评论者总体上认同文章的观点，其中一位指出 HN 的主流意见与文章对“工作全面消失”的怀疑态度一致。也有人对论述框架提出异议，认为更合理的场景是未来五年内约 25% 的计算机相关岗位可能被取代，而非所有工作都消失。

**标签**: `#future-of-work`, `#AI`, `#automation`, `#economics`, `#labor`

---

<a id="item-7"></a>
## [AI 论文审计引发争议：是欺诈还是无心之失？](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) ⭐️ 7.0/10

《科学》杂志的一篇文章探讨了日益增多的使用 AI 工具审计科学论文以发现错误或欺诈的现象，引发了关于科研诚信、学术激励机制以及自动化检查可靠性的广泛争论。该文属于评论性文章而非技术突破，但在社区中激起了关于此类审计应如何使用的热烈讨论。 随着论文撤稿和论文工厂丑闻不断增加，出版商和科研机构正转向利用 AI 进行统计验证、引用核查和图像取证，这可能重塑同行评审和科研评价体系。然而，这场争论也凸显出自动化审计可能将合理的方法学选择误判为错误，从而给作者和科学记录的可信度带来风险。 讨论指出，AI 检查工具往往无法区分有意的方法学决策与真正的错误，而在实验设计本身就十分困难的领域，上下文信息至关重要。诸如 PaperAudit-Bench（涵盖 220 篇 AI 论文中 2,200 多个标注错误）等新兴基准，以及用于检测论文工厂的基于来源的图像分析，既展示了自动化诚信筛查的前景，也体现了其当前的局限。

hackernews · EA-3167 · 12月31日 22:05 · [社区讨论](https://news.ycombinator.com/item?id=51139415)

**背景**: 同行评审和发表后审查传统上依赖人类专家，但现代出版规模之大以及论文工厂（批量生产虚假稿件的组织）的兴起，已使人工检查不堪重负。如今，AI 工具被用于检测统计不一致、图像篡改和引用错误，而 PubPeer 等平台则支持社区驱动的发表后讨论。围绕 AI 审计的争论正处于这些趋势与长期存在的“不发表就出局”激励问题的交汇点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2601.19916">[2601.19916] PaperAudit-Bench: Benchmarking Error Detection ... Top Stories PaperAudit-Bench: Benchmarking Error Detection in Research ... Artificial Intelligence in Detecting Statistical Errors ... PaperAudit-Bench: Benchmarking Error Detection in Research ... GitHub - TU2021/PaperAudit: PaperAudit-Bench: A Document ... AI for scientific integrity: detecting ethical ... - Frontiers AI Proofreader | Your Paper Corrected in Minutes - Try For Free!</a></li>
<li><a href="https://en.wikipedia.org/wiki/Research_paper_mill">Research paper mill - Wikipedia</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC12481007/">Artificial Intelligence in Peer Review: Ethical Risks and ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍支持将 AI 作为专家标记潜在错误的工具，有人称其“可能是目前我见过 AI 做的最积极的事情”，但也有人强调大多数错误是无心之失，且 AI 缺乏领域上下文。一些参与者认为，“不发表就出局”的结构以及企业或机构的资助使科学方法变得可被操纵，还有人分享了自己所在领域出现欺诈或撤稿的亲历。

**标签**: `#AI`, `#scientific-integrity`, `#research-auditing`, `#academia`, `#peer-review`

---

<a id="item-8"></a>
## [Nimony 6.0.0 发布，号称 Nim 的最终进化](https://nimony.org/version_6_0_0.html) ⭐️ 7.0/10

Nimony 6.0.0 已发布，号称是 Nim 编程语言的最终进化版本，标志着 Nim 的一个全新实现。该版本被描述为一次雄心勃勃的演进，吸收了多年 Nim 实践经验，并在错误处理和元编程方面引入了新颖方法。 作为一款知名的静态类型编译型系统编程语言的重大版本发布，Nimony 可能重塑 Nim 的编译器架构，并吸引寻求 C++、Rust 或 Go 现代替代方案的开发者。其成功将在很大程度上取决于生态系统的成熟度和社区信任，而这两点目前都备受争议。 Nimony 是一个仍在开发中的 Nim 3 编译器和实现，项目目标是打造一个可用于生产环境的编译器，但仅面向能够接受其已记录功能集的项目，而非假定具备 Nim 2 的完整功能。公告还强调了 LLM 辅助的缺陷发现：模糊测试器在约七周内报告了 128 个缺陷，而 LLM 据称发现了超过 1500 个更多样化的缺陷。

hackernews · SJMG · 12月31日 16:39 · [社区讨论](https://news.ycombinator.com/item?id=51135159)

**背景**: Nim 是一种静态类型、编译型系统编程语言，由 Andreas Rumpf 领导的团队设计和开发，融合了 Python、Ada 和 Modula 等语言的概念，注重效率、表达力和优雅性。它支持编译时代码生成、代数数据类型，以及与 C、C++、Objective-C 和 JavaScript 交互的外部函数接口，并可将这些语言作为中间表示进行编译。Nimony 是一个正在大力开发中的新 Nim 实现，旨在成为该语言的一次雄心勃勃的演进，吸收多年 Nim 实践经验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nim-lang.org/araq/nimony.html">nimony - nim-lang.org</a></li>
<li><a href="https://github.com/nim-lang/nimony">GitHub - nim-lang/nimony: Nimony is a new Nim implementation ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Nim_(programming_language)">Nim (programming language) - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者表达了复杂情绪：一些人称赞 Nim 语法宜人、编译出的二进制文件紧凑高效且社区友好，但因库支持薄弱和库设计过于主观而离开；另一些人则提到主要维护者以不修复就关闭缺陷报告、对批评者出言不逊而闻名。另有讨论质疑该语言面向硬实时嵌入式系统和游戏编程却使用异常机制，还有人指出 Nimony 只是 Nim 3 的一个开发中实现。

**标签**: `#programming-languages`, `#nim`, `#software-release`, `#compilers`, `#community-discussion`

---

<a id="item-9"></a>
## [unkernel 将真实 Linux 内核编译为 WebAssembly 并原生处理系统调用](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Nitro、H3 和 UnJS 的创建者 Pooya Parsa 于 2026 年 11 月发布了 unkernel 项目，该项目将真实的 Linux 内核直接编译为 WebAssembly，并原生处理系统调用，而非依赖整机模拟。配套项目 unkernel-rs 提供了 Rust 和 Python 包，可通过 Wasmtime 运行 Linux 7.x 微型虚拟机，Simon Willison 用一条 uv 命令演示了在 aarch64 上启动 Linux 7.3.4。 通过将真实的 Linux 内核作为原生 WASM 运行，而不是模拟整台 PC，unkernel 为在浏览器中运行 Linux 提供了更小、更快的路径，并有望成为服务端代码的稳健沙箱。computerplease 项目利用它在 Cloudflare Durable Objects 中运行低成本完整 Linux 机器，暗示了实际的云端部署场景。 用户程序运行在 kwemu 上，这是一个用 Zig 编写并链接进内核的 aarch64 CPU，它会遍历内核自身的页表，因此内存管理由真实的 Linux 代码完成。该项目仍处于早期阶段，原始文章只是简短的链接博客提及，而非深入的技术剖析。

rss · Simon Willison · 12月31日 23:47

**背景**: v86 等传统方法在 WebAssembly 中模拟整台 x86 计算机，包括 CPU、BIOS 和设备，灵活但笨重。基于运行时的替代方案在没有真实内核的情况下响应系统调用，速度快但只能覆盖运行时实现的那部分 Linux。unkernel 介于两者之间，将真实内核编译为 WASM 并直接处理系统调用，而 WebAssembly 的沙箱执行模型使其适合隔离不可信的服务端代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/unkernel: A real Linux kernel, compiled to ...</a></li>
<li><a href="https://docs.unkernel.dev/">Introduction - unkernel</a></li>
<li><a href="https://dev.to/techamit95ch/bridging-the-syscall-gap-running-linux-kernels-in-webassembly-5akc">Bridging the Syscall Gap: Running Linux Kernels in WebAssembly</a></li>

</ul>
</details>

**标签**: `#webassembly`, `#linux-kernel`, `#sandboxing`, `#systems`, `#open-source`

---