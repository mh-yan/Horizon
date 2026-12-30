---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 29 条内容中筛选出 9 条重要资讯。

---

1. [谷歌披露 Gemini 模型代码遭未授权外泄](#item-1) ⭐️ 9.0/10
2. [GitHub 仓库声称证明朗兰兹互反律与广义黎曼猜想](#item-2) ⭐️ 9.0/10
3. [26 年历史的 glibc 漏洞可无密码获取 root 权限](#item-3) ⭐️ 8.0/10
4. [ConfusedTCP：Linux 默认配置下可远程触发内核内存破坏漏洞](#item-4) ⭐️ 8.0/10
5. [380kv.eu 推出欧洲 380kV 电网实时可视化仪表盘](#item-5) ⭐️ 7.0/10
6. [为什么 AI 辅助游戏开发总是产出相似的游戏](#item-6) ⭐️ 7.0/10
7. [CCC 演讲：隐私是手段而非目的](#item-7) ⭐️ 7.0/10
8. [渗透测试者揭露 Troomi 儿童手机平台授权漏洞](#item-8) ⭐️ 7.0/10
9. [Aurelie Herbelot 在 40C3 演讲：从零训练 1000 万参数语言模型](#item-9) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [谷歌披露 Gemini 模型代码遭未授权外泄](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 9.0/10

谷歌披露，一名攻击者利用涉及员工凭据的漏洞，从测试环境中获取了两个广泛可用的 AI 模型版本（Gemini 4 Hydrogen 和 Gemini 4 Carbon）的代码副本。谷歌安全团队已阻止该攻击者访问测试环境。 该事件引发了严重质疑：即便是资源雄厚的前沿实验室，是否真能保护好专有模型资产；同时也加剧了围绕 AI 安全实践、开放权重模型和监管压力的更广泛争论。尽管据报道没有用户数据泄露，但专有模型代码的丢失对谷歌的竞争地位是一次重大打击。 披露内容存在模糊之处：博客称攻击者获取了两个广泛可用模型版本的代码副本，但又表示没有迹象表明其他模型被访问，因此尚不清楚被窃取的是推理引擎还是模型权重。该事件发生在圣诞节期间，并被《卫报》和《纽约时报》报道。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**背景**: Gemini 是谷歌的大语言模型系列，前沿实验室将模型代码和权重视为高度敏感的专有知识产权。零信任（Zero Trust）是一种对每次访问请求都进行认证、不基于网络位置给予隐式信任的安全框架，这与本次涉及员工凭据的入侵直接相关。AI 模型窃取和数据外泄正成为日益突出的企业风险，被攻陷的工具和间接提示注入被列为常见途径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://en.wikipedia.org/wiki/Zero_trust_architecture">Zero trust architecture - Wikipedia</a></li>
<li><a href="https://www.nist.gov/publications/zero-trust-architecture">Zero Trust Architecture | NIST What Is Zero Trust Architecture? | Microsoft Security SP 1800-35, Implementing a Zero Trust Architecture: High ... What is zero trust? - Cisco Zero Trust Architecture - NIST Zero trust architecture - Wikipedia What is zero trust? - IBM</a></li>

</ul>
</details>

**社区讨论**: 评论者对谷歌一向良好的安全记录感到意外，并讨论此次披露相比那些隐瞒入侵的公司是否显得格外透明。一些人认为博客措辞令人困惑，怀疑攻击者获取的是推理引擎或进行了推理，而非窃取模型权重；另一些人则对前沿实验室、开放权重模型和零信任实践提出了更广泛的担忧。

**标签**: `#AI security`, `#Google Gemini`, `#data breach`, `#model exfiltration`, `#Zero Trust`

---

<a id="item-2"></a>
## [GitHub 仓库声称证明朗兰兹互反律与广义黎曼猜想](https://github.com/constantterm/gln) ⭐️ 9.0/10

一个名为 constantterm/gln 的 GitHub 仓库声称包含数域上 GL_n 的朗兰兹互反律以及广义黎曼猜想的证明，该声明在 Hacker News 上获得了 293 分和 202 条评论。该仓库似乎是此前由 Alpoge 发布的删节版本的未删节版，且该证明尚未得到数学界的验证。 如果得到验证，这将是一项重大数学突破，解决了朗兰兹纲领最重要的特例之一以及广义黎曼猜想，并对许多其他未解决问题产生连锁影响。相关讨论还引发了关于 AI 辅助形式化可能如何改变数学研究节奏的疑问。 该声明尚未验证，评论者指出该仓库包含此前删节版本的未删节版，并以 100 列换行作为作者身份的线索。如果结果成立，评论者认为它将解决 ProofAtlas 百大开放数学问题清单中的多个条目，包括数域上椭圆曲线的模性、Fontaine-Mazur 猜想、广义 Ramanujan 猜想以及 weight-monodromy 猜想。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**背景**: 朗兰兹纲领是 Robert Langlands 提出的一组猜想，涉及数论、自守形式与几何之间的深刻联系；数域上 GL_n 的朗兰兹互反律是其核心情形之一。广义黎曼猜想同时推广了黎曼猜想和广义黎曼猜想，猜想所有自守 L 函数的非平凡零点都位于临界线 1/2 + it 上。黎曼猜想由 Bernhard Riemann 于 1859 年提出，至今仍是数学中最重要的未解决问题之一，因为它蕴含了素数分布的界限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者持怀疑但积极参与的态度，其中一人根据 100 列换行判断该仓库很可能来自 Alpoge 或其合作者，并将其与此前的删节版本进行比较。另一位评论者列出了如果证明成立将解决的众多开放问题，还有一位评论者认为这一事件对研究结构具有重大影响，指出一旦问题被形式化，解决方案可能不到一周就会出现。

**标签**: `#mathematics`, `#number-theory`, `#Langlands-program`, `#Riemann-hypothesis`, `#research-breakthrough`

---

<a id="item-3"></a>
## [26 年历史的 glibc 漏洞可无密码获取 root 权限](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

研究人员披露了 CVE-2026-136270，这是一个存在了 26 年的 glibc 漏洞，本地攻击者可通过利用未净化的 OUTPUT_CHARSET 环境变量处理和字符集解析缺陷，无需密码即可提升至 root 权限。glibc 项目于 2026 年 12 月 8 日修复了该问题，Ubuntu 和 Debian 系统已发布安全更新。 该漏洞影响 glibc 2.2 至 2.44 版本，意味着绝大多数 Linux 发行版都可能受到影响，任何本地用户都可能获得完整的 root 权限。这凸显了关键系统库中遗留字符串处理代码的持续风险，并强调了在特权程序中对环境变量进行严格净化的必要性。 该漏洞源于 OUTPUT_CHARSET 环境变量在传递给 AT_SECURE 程序时未被净化，攻击者可通过未知字符集选项和可编程替换规则夹带字节，NUL 分隔符和 UTF-7 编码使长度计算复杂化。利用该漏洞可在默认的 Debian 和 Ubuntu 安装上获得 root shell，且该漏洞是通过 AI 辅助测试发现的，测试过程中还发现了 glibc 自身的一个格式化字符串漏洞。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**背景**: glibc（GNU C 库）是大多数 Linux 系统使用的核心 C 库，提供文件 I/O、内存分配和字符集转换等基本功能。环境变量是程序启动时传递的键值对；特权程序（标记为 AT_SECURE，如 setuid 二进制文件）必须对其进行净化，以防止攻击者影响其行为。这并非 glibc 首个环境变量漏洞：2023 年 10 月，名为“Looney Tunables”的漏洞（CVE-2023-4911）通过动态加载器中的 GLIBC_TUNABLES 变量允许本地权限提升，影响了 Fedora、Ubuntu 和 Debian 等主要发行版。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://cystack.net/vulnerability-database/cve/CVE-2026-136270">CVE-2026-136270: glibc Privilege Context Switching Error</a></li>
<li><a href="https://blog.qualys.com/vulnerabilities-threat-research/2023/10/03/cve-2023-4911-looney-tunables-local-privilege-escalation-in-the-glibcs-ld-so">CVE-2023-4911: Local Privilege Escalation in glibc’s ld.so ... CVE-2023-4911-Looney-Tunables - GitHub Glibc Tunables Privilege Escalation CVE-2023-4911 ... - Rapid7 CVE-2023-4911 - Red Hat Customer Portal Linux Looney Tunables GLIBC Local Privilege Escalation Exploit Critical: Looney Tunables Privilege Escalation in glibc</a></li>

</ul>
</details>

**社区讨论**: 评论者对 C 语言中字符串操作的普遍性表示不满，称其为“邪恶的”，并指出该漏洞中存在多处不必要的字符串操作。一些人认为 AI 驱动的漏洞发现验证了对桌面 Linux 技术栈的批评，并预测 glibc、GCC 和 LLVM 等复杂代码库将在两年内被更优的替代品取代。还有人指出文章未提供公开的利用脚本，导致难以验证该漏洞。

**标签**: `#glibc`, `#security`, `#linux`, `#privilege-escalation`, `#vulnerability`

---

<a id="item-4"></a>
## [ConfusedTCP：Linux 默认配置下可远程触发内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

研究员 Juan Agustin Niccolini 于 2026 年 12 月 29 日在 oss-security 邮件列表披露了 ConfusedTCP（CVE-2026-157840），这是 Linux TCP/IP 协议栈中的一个类型混淆漏洞，可让远程未认证攻击者在同时支持 IPv4 和 IPv6 的默认配置服务器上破坏内核内存。该漏洞自 Linux v3.6（2012 年 9 月 30 日）起就已存在，可导致内核崩溃，甚至可能实现远程代码执行。 由于该漏洞无需认证即可远程利用，且影响几乎所有 Linux 服务器都在使用的核心 TCP/IP 协议栈，因此对 Ubuntu、RHEL、Debian 等发行版的运维者而言属于高影响安全问题。漏洞自 2012 年起长期存在，意味着大量长期支持版本的内核在打补丁前都处于暴露状态。 内核会沿着被破坏的指针找到每个 CPU 的统计计数器并对其自增，从而破坏内核内存；据称更严重的利用路径需要关闭 KASLR。临时缓解措施是用 iptables 丢弃匹配特定 u32 过滤条件的 ICMP destination-unreachable 数据包，但该命令在邮件列表归档中被破坏，因为其中一部分看起来像电子邮件地址。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**背景**: 类型混淆漏洞是指代码把某个对象当作一种类型处理，而它实际上是另一种类型，从而让攻击者控制内核随后解引用的指针。ConfusedTCP 出现在 TCP/IP 协议栈中，源于套接字的地址族处理在 IPv4 与 IPv6 之间发生混淆；OpenBSD 通过移除 IPv6 套接字使用 IPv4 的能力，提前规避了这类问题。KASLR（内核地址空间布局随机化）会随机化内核内存布局，使这类指针破坏更难被利用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE -2026-157840 "ConfusedTCP": Linux remote kernel ...</a></li>
<li><a href="https://agus.red/ConfusedTCP">ConfusedTCP (CVE-2026-157840)</a></li>
<li><a href="https://securityonline.info/confusedtcp-cve-2026-157840-linux/">ConfusedTCP (CVE-2026-157840): Linux Remote Crash Explained</a></li>

</ul>
</details>

**社区讨论**: 评论者指出 OpenBSD 早已主动移除 IPv6 套接字使用 IPv4 的支持，提醒归档中的 iptables 缓解命令被破坏，并对披露时机以及“影响所有版本”的说法提出质疑，因为 7.4 并不受影响。还有人指出更严重的后果需要关闭 KASLR，并有一位评论者认为代码量超过一定规模的项目永远无法真正安全，因为补丁本身会不断引入新的缺口。

**标签**: `#linux`, `#security`, `#kernel`, `#vulnerability`, `#networking`

---

<a id="item-5"></a>
## [380kv.eu 推出欧洲 380kV 电网实时可视化仪表盘](https://380kv.eu/) ⭐️ 7.0/10

新网站 380kv.eu 提供欧洲 380kV 输电电网的实时分国地图，展示实时电力流向和各国发电结构。该项目在 Hacker News 上获得广泛关注，获得 586 分和 239 条评论。 该仪表盘实时呈现跨境电力交易和各国能源结构，帮助公众、分析师和政策制定者理解欧洲互联电网如何平衡供需。它还凸显了核电、水电、风电和天然气在不同国家中的实际作用。 该网站可视化 380kV 输电线路，但德国电网可在 380 至 420 kV 之间运行，且通常更接近 420kV。数据似乎来自现有电网运营商和透明度平台，可视化展示了各国能源结构，例如法国约 65% 为核电、德国约 65% 为风电。

hackernews · plurby · 12月29日 16:56 · [社区讨论](https://news.ycombinator.com/item?id=51106419)

**背景**: 欧洲高压输电网跨境互联，使各国能够进出口电力以平衡供需。380kV 是欧洲大陆远距离输电的常见高压标准之一，此外还有 400kV 和 220kV 线路。实时电网可视化通常使用输电系统运营商和透明度平台的数据来展示电力流向和发电结构。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://380kv.eu/">380 kv .eu: Europe 's electricity , live, by country</a></li>
<li><a href="https://news.ycombinator.com/item?id=51106419">Europe 's Electricity , Live | Hacker News</a></li>
<li><a href="https://en.wikipedia.org/wiki/Transmission_tower">Transmission tower - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者称赞了可视化效果，并指出各国能源结构差异显著，法国以核电为主、德国以风电为主的结构尤其引人关注。一些人讨论了跨境交易利润，例如瑞士以约 30.53 欧元/兆瓦时从法国购电、再以约 65.73 欧元/兆瓦时卖给意大利；另一些人则争论核电与可再生能源的优劣，并提到 Electricity Maps 是相关工具。

**标签**: `#energy`, `#data-visualization`, `#electricity-grid`, `#europe`, `#renewable-energy`

---

<a id="item-6"></a>
## [为什么 AI 辅助游戏开发总是产出相似的游戏](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/) ⭐️ 7.0/10

一篇博客文章分析了为什么 AI 辅助游戏开发往往产出趋同、相似的游戏，指出订阅配额激励、大语言模型固有的能力与偏好，以及与 RPG Maker 等早期游戏制作社区的历史相似性。该文在 Hacker News 上引发了 198 条评论的讨论，争论 AI 能力限制与订阅经济哪个才是主要原因。 随着生成式 AI 工具让更多人能够制作游戏，同质化可能重塑游戏产出的类型，并降低独立游戏和业余创作生态中的创意多样性。这场讨论还揭示了基于订阅的 AI 定价模式可能如何潜移默化地引导用户去制作什么。 评论者指出，大语言模型在未指定时经常默认使用相同的占位名称（如“Meridian”），这反映了统计上最可能的向量表示；一位批评者认为作者误用了沉没成本谬误，因为使用即将到期的配额是为了不浪费钱，而非执着于过去的支出。

hackernews · chungusman · 12月29日 22:09 · [社区讨论](https://news.ycombinator.com/item?id=51110905)

**背景**: 生成式 AI 工具如今让用户可以通过文本提示创建游戏，几乎无需传统编程或美术资产工作即可生成美术、世界和机制。RPG Maker 等早期社区也曾出现大量爱好者制作相似的《最终幻想》风格游戏，这表明趋同产出可能是易用游戏制作工具的反复出现的特征，而非 AI 独有。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://matthewderekrall.com/projects/homogenization-of-game-design/TheHomogenizationofGameDesignHowAI-DrivenDevelopmentIsKillingCreativity.pdf">The Homogenization of Game Design: How AI-Driven Development ...</a></li>
<li><a href="https://www.mdpi.com/2079-3200/13/6/60">Generative AI in Game Design: Enhancing Creativity or ... - MDPI</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论内容丰富且观点分歧：一位评论者将其与 20 年前的 RPG Maker 社区直接类比，当时大多数游戏都是相似的《最终幻想》仿制品，只有约 1%真正完成；另一位则认为 AI 能力才是显而易见的共同因素，人们只是分享效果好的想法。还有一位反驳了文章对订阅激励的解读，认为这是对沉没成本谬误的误用。

**标签**: `#AI`, `#game-development`, `#generative-ai`, `#community-discussion`, `#software-engineering`

---

<a id="item-7"></a>
## [CCC 演讲：隐私是手段而非目的](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 7.0/10

在第 40 届混沌通信大会（40C3）上，一场题为“我们忘记了隐私是手段而非目标”的演讲提出，隐私应被视为实现更广泛目标的工具，而非目的本身。该演讲挑战了常见的隐私倡导框架，并引发了关于隐私增强技术（PETs）和基于权利的进路的讨论。 该演讲质疑隐私倡导者和政策制定者构建论点的方式，这可能影响 PETs 的正当性论证以及隐私与其他社会关切的权衡。对于依赖基于权利或技术导向隐私叙事的技术人员、活动家和政策制定者而言，这一讨论具有重要意义。 该演讲偏概念性而非技术性，评论者指出演讲似乎先将 PETs 等同于隐私，然后再主张超越隐私。一位评论者还分享了 CCC 大会中心托管的幻灯片链接。

hackernews · layer8 · 12月29日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=51108394)

**背景**: 隐私增强技术（PETs）包括差分隐私、联邦学习、安全多方计算和全同态加密等工具，它们在支持数据分析和共享的同时尽量减少个人数据的使用。隐私长期以来被视为一项基本个人权利，印度最高法院于 2017 年将其确认为宪法权利。混沌通信大会是欧洲重要的黑客会议，隐私与安全政策演讲十分常见。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Right_to_privacy">Right to privacy - Wikipedia</a></li>
<li><a href="https://philosophy.institute/philosophy-of-human-person/immanuel-kant-ethical-principle-treating-people-ends/">Immanuel Kant's Ethical Principle: Treating Persons as Ends ...</a></li>

</ul>
</details>

**社区讨论**: 评论者对该演讲的框架提出异议：一位认为演讲将 PETs 与隐私混为一谈，隐私仍然是目标；另一位则区分了隐私与反大型科技公司行动主义，并指出 PETs 在技术上解决了其所针对的问题。还有评论者主张每项人权本身就是目的，将其视为手段会陷入功利主义的泥潭。

**标签**: `#privacy`, `#security`, `#policy`, `#ethics`, `#conference-talk`

---

<a id="item-8"></a>
## [渗透测试者揭露 Troomi 儿童手机平台授权漏洞](https://pentester.ca/blog/troomi) ⭐️ 7.0/10

一位渗透测试者在 pentester.ca/blog/troomi 发布的博客文章详细披露了 Troomi 儿童手机平台存在的严重授权漏洞，指出该服务尽管宣称具备“军事级安全”，却未能通过基本的访问控制检查。该文章在 Hacker News 上引发广泛讨论，获得 106 分和 38 条评论。 这些发现凸显了面向儿童的消费产品在安全营销与实际实现之间反复出现的落差，薄弱的授权机制可能暴露敏感的家庭和儿童数据。这也再次说明，尽管业界对此已有数十年认知，授权失效仍然是 Web 漏洞中最常见、影响最严重的一类问题。 文章描述了因缺乏权限检查而导致的授权失效，使攻击者能够未经授权访问对象或资源，这类漏洞通常被称为 IDOR（不安全的直接对象引用），如今也被 OWASP 归类为 BOLA、BOPLA 和 BFLA。披露内容还涉及厂商的响应情况，但具体技术细节需参阅原始博客文章。

hackernews · usdogu · 12月29日 19:11 · [社区讨论](https://news.ycombinator.com/item?id=51108351)

**背景**: Troomi 销售儿童安全智能手机和父母控制套餐，旨在屏蔽社交媒体和开放互联网访问，同时让家长监控短信和使用情况。“军事级安全”是一个常见的营销用语，背后并无正式标准，通常用来暗示强大的保护能力，却不说明具体的认证或控制措施。IDOR 漏洞产生于应用程序使用用户提供的标识符（如 URL 或参数中的记录 ID）直接访问后端对象，却未验证请求者是否有权访问；OWASP 也已用 BOLA（对象级授权失效）和 BFLA（功能级授权失效）等术语扩展了其分类体系。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://troomi.com/">Kids Phone with Parental Controls | Troomi Kid-safe Smartphones</a></li>
<li><a href="https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html">Insecure Direct Object Reference Prevention - OWASP Cheat ... IDOR Vulnerability: Analysis, Impact, Mitigation | Huntress Insecure Direct Object Reference (IDOR) - Security | MDN IDOR Vulnerability Explained: Why Insecure Direct Object ... Insecure direct object references (IDOR) | Web Security Academy What Is IDOR Vulnerability? Definition & Examples</a></li>
<li><a href="https://www.huntress.com/threat-library/vulnerabilities/idor">IDOR Vulnerability: Analysis, Impact, Mitigation | Huntress</a></li>

</ul>
</details>

**社区讨论**: 评论者意见不一：一些人批评 OWASP 用 BOLA、BOPLA 等新名称取代本已别扭的“IDOR”，而不是直接称之为授权漏洞；另一些人则分享了在儿童相关初创公司遇到类似授权失效的经历。也有读者称赞文章写得清晰有趣，还有人指出这类低门槛漏洞很可能在众多“儿童安全”应用中普遍存在。

**标签**: `#security`, `#authorization`, `#vulnerability-disclosure`, `#consumer-privacy`, `#hacker-news`

---

<a id="item-9"></a>
## [Aurelie Herbelot 在 40C3 演讲：从零训练 1000 万参数语言模型](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 7.0/10

在第 40 届混沌通信大会（40C3）上，Aurelie Herbelot 发表了一场 38 分钟的演讲，介绍如何通过一个对话式的 Flask 应用从零构建并训练一个 1000 万参数的语言模型。她的团队用这种方法在 30 万词的数据上训练了一个名为 Botchen 的聊天机器人，引导其性格关注小动物和环保议题，整个项目作为一个艺术项目，旨在推动大语言模型开发的民主化。 该演讲表明，有意义的语言模型训练可以在极小的规模和有限的资源下完成，从而降低个人和艺术家实验大语言模型的门槛。它还指出了小型模型所忽略的语言现象（如否定、情态和泛指性），引发了关于手工训练 AI 的局限性与艺术价值的讨论。 该模型拥有 1000 万参数，通过对话式 Flask 应用进行训练，Botchen 使用了 30 万词的数据；项目被定位为艺术项目，并在汉堡和法兰克福进行了部署。一张幻灯片指出，这类模型会忽略任何未在表层语言形式中表达的内容，包括否定、量化、泛指性、可能世界、内涵、情态、溯因推理以及个人方言。

hackernews · freelaptops · 12月29日 16:30 · [社区讨论](https://news.ycombinator.com/item?id=51106023)

**背景**: 混沌通信大会（CCC）是一年一度为期四天的技术、社会与黑客文化会议；第 40 届 40C3 于 2026 年 12 月 27 日至 30 日在汉堡举行，主题为“Model Citizens”。从零训练语言模型是指使用自己的数据构建并训练模型，而非微调大型预训练模型；1000 万参数的模型与现代大语言模型相比非常小，但可以在消费级硬件上训练。Flask 是一个轻量级的 Python Web 框架，此处用于让用户通过对话交互式地训练模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bdunagan.com/2024/03/23/building-a-10-million-parameter-llm/">Building a 10-Million Parameter LLM with 300 Lines of Python ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/4-C_Conference">4-C Conference</a></li>

</ul>
</details>

**社区讨论**: 评论者提供了 tl;dw 摘要并称赞演讲内容扎实，有人询问能否在 8GB 显存上训练该模型，还有人希望演讲者进一步阐述模型所忽略的语言现象（否定、情态、泛指性）。一条质疑性评论询问该项目是否合法，另有一些低质量评论被标记。

**标签**: `#llm`, `#language-models`, `#training-from-scratch`, `#democratization`, `#nlp`

---