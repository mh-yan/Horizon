---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 22 条内容中筛选出 11 条重要资讯。

---

1. [OpenAI 预印本宣称证明 abc 猜想，引发热议](#item-1) ⭐️ 10.0/10
2. [联发科 Wi-Fi AP 驱动存在 WPA2/WPA3 绕过、SAE 密钥恢复及预认证 DoS 漏洞](#item-2) ⭐️ 9.0/10
3. [GPU 图像匹配揭露阿尔茨海默病论文中的重复使用图像](#item-3) ⭐️ 8.0/10
4. [Home Assistant 2026.12.2 修复 orjson 严重漏洞](#item-4) ⭐️ 8.0/10
5. [Safe-C 项目利用 C++23 特性实现 C/C++编译时内存安全](#item-5) ⭐️ 7.0/10
6. [扩展黎曼假设页面引发 AI 数学证明辩论](#item-6) ⭐️ 7.0/10
7. [微软 Edge 简化 PWA 安装，引发对苹果立场的争论](#item-7) ⭐️ 7.0/10
8. [TableTop-Beamer：为桌游打造氛围投影映射](#item-8) ⭐️ 7.0/10
9. [Zinc：在 FPGA 上实现 OCaml ZINC 字节码 CPU](#item-9) ⭐️ 7.0/10
10. [前 OpenAI 和 Anthropic 安全内部人士游说立法者监管前雇主](#item-10) ⭐️ 7.0/10
11. [OpenAI 据称 11 月未达成大部分营收目标](#item-11) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [OpenAI 预印本宣称证明 abc 猜想，引发热议](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI 在 GitHub 上发布了一篇预印本，宣称证明了 abc 猜想，并且附带的 Lean 形式化证明还证明了扩展黎曼猜想和 Schanuel 猜想。该发布包含约 10 万行 Lean 代码的证明，其中约 2.7 万行用于 abc 猜想，7 万行用于超越数结果。 如果得到验证，这些结果将是数论和 AI 辅助定理证明领域的范式转变性突破，因为 abc 猜想和黎曼猜想都是长期未解决的开放问题。这项工作也展示了 AI 和形式化验证在推动数学发展中的日益重要作用。 Lean 证明代码约 10 万行，不包括 mathlib 库，预印本指出了数论与张量欧几里得几何之间的联系。该发布还包括黎曼猜想的第二个独立证明，此前 Levent Alpöge 曾预宣布使用 Claude 得到相关结果。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**背景**: abc 猜想由 Oesterlé和 Masser 于 1985 年提出，涉及两个整数之和与其素因子之间的关系，并蕴含数论中的许多其他结果。黎曼猜想由 Bernhard Riemann 于 1859 年提出，断言黎曼ζ函数的所有非平凡零点都位于一条临界线上，其证明将彻底改变对素数的理解。Lean 是一个开源证明助手，允许数学家编写形式化验证的证明，通过计算机检查确保正确性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者强调了在三周内出现两个独立的黎曼猜想证明的重要性，并质疑为何 Levent Alpöge 预宣布解决方案却没有发布结果。其他人指出了 Lean 形式化的规模（约 10 万行代码）以及该批次中包含 Schanuel 猜想。

**标签**: `#mathematics`, `#abc-conjecture`, `#riemann-hypothesis`, `#AI-theorem-proving`, `#Lean`

---

<a id="item-2"></a>
## [联发科 Wi-Fi AP 驱动存在 WPA2/WPA3 绕过、SAE 密钥恢复及预认证 DoS 漏洞](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

oss-security 邮件列表上的一则安全披露揭示了联发科专有 mt_wifi 接入点驱动中的多个严重漏洞，包括针对 WPA2 和 WPA3 的两步认证绕过（WPA2 案例编号为 CVE-2025-20674）、WPA3 会话密钥的被动恢复以及预认证拒绝服务。这些漏洞在不知道 Wi-Fi 密码的情况下，通过无线方式针对运行固件 4.11.4（mt_wifi 7.6.7.1）的 GL.iNet GL-MT6000 路由器进行了演示。 联发科的 mt_wifi 驱动被 GL.iNet、华硕、小米、TP-Link、Cudy 等众多品牌的路由器采用，使得这些漏洞与全球大量家庭和小型企业网络相关。处于无线范围内的攻击者无需密码即可加入 WPA3 网络或使接入点崩溃，破坏了 WPA3 的安全保证并暴露了数百万台设备。 与开源 mt76 驱动不同，mt_wifi 在内核中运行认证、四次握手、SAE 和 WPS，而不是使用 hostapd，这扩大了攻击面。联发科 7.6.7.3 源码中的 WPA2 修复在检查过的任何 7.6.x 固件镜像中均未发现，表明许多已部署设备仍未修补。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**背景**: WPA2 和 WPA3 是 Wi-Fi 安全协议；WPA3 使用 SAE（对等实体同时认证）来抵御离线密码猜测。联发科的 mt_wifi 是一个在内核空间实现这些协议的专有驱动，广泛用于消费级路由器。预认证 DoS 意味着攻击者可以在完成任何认证之前使设备崩溃或中断，而密钥恢复则允许推导会话密钥以解密流量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt_wifi AP driver...</a></li>
<li><a href="https://subjective.work/blog/saenguine/en.html">SAEnguine: Wifi Auth Bypass (and more) on Mediatek Routers</a></li>
<li><a href="https://shiftdelete.net/en/mediatek-wi-fi-driver-flaw-wpa3-password-bypass">MediaTek Wi - Fi Driver Flaw Lets Attackers Join WPA 3 Networks</a></li>

</ul>
</details>

**社区讨论**: 评论者对影响的广泛性表示震惊，指出联发科几乎是全球 AP 和路由器的标准供应商，且 OpenWrt 也支持这些芯片。其他人将其与博通 Wi-Fi 协议栈的类似漏洞相提并论，该漏洞允许未认证远程代码执行且据报道未分配 CVE 编号；还有一位用户分享了其 GL.iNet 路由器上的相关错误配置，即 SSH 默认暴露在互联网上。

**标签**: `#security`, `#wifi`, `#mediatek`, `#vulnerability`, `#wpa3`

---

<a id="item-3"></a>
## [GPU 图像匹配揭露阿尔茨海默病论文中的重复使用图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

作家 Casey Handmer 使用 GPU 加速的图像匹配流程，将一位研究人员论文中的每个图像区域与其他区域进行比较，从而检测出不同论文中重复的像素，即使存在裁剪、缩放、旋转、镜像、重新着色和对比度反转等情况。 这项工作突出了一种可扩展的自动化研究诚信筛查方法，可应用于整个领域，并加剧了关于阿尔茨海默病研究可靠性及淀粉样蛋白假说的持续争论。 该方法匹配同一研究人员成果中的图像区域，允许常见的操纵；评论者指出，扩展到所有作者的所有图像将更强大但计算上具有挑战性，而且被撤回的论文往往丢失其图表文件。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**背景**: 阿尔茨海默病研究长期由淀粉样蛋白假说主导，该假说认为β-淀粉样蛋白斑块驱动疾病。近期支持该假说的论文中出现的图像操纵高调案例引发了对研究诚信的担忧，促使人们使用图像取证工具来检测重复和操纵。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Amyloid_beta">Amyloid beta - Wikipedia</a></li>
<li><a href="https://www.statnews.com/2025/02/11/amyloid-hypothesis-alzheimers-research-lecanemab-aduhelm/">Who is benefiting from the amyloid hypothesis of Alzheimer ’ s ? | STAT</a></li>
<li><a href="https://www.kwglobal.com/image-forensics/">Image Forensics | KnowledgeWorks Global Ltd</a></li>

</ul>
</details>

**社区讨论**: 评论者赞扬了这项调查工作，但批评使用 AI 生成的写作读起来费力。一位领域专家纠正了少数伪造论文使整个淀粉样蛋白假说偏离方向的误解，其他人则讨论了文章的战略框架，并建议扩展图像匹配方法。

**标签**: `#research-integrity`, `#image-analysis`, `#alzheimers`, `#scientific-misconduct`, `#AI-assisted-writing`

---

<a id="item-4"></a>
## [Home Assistant 2026.12.2 修复 orjson 严重漏洞](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant 于 2026 年 12 月 10 日发布 2026.12.2 版本，作为关键安全更新，修复了平台所使用的 orjson Python 库中的漏洞。该版本建议所有用户立即通过“设置 > 检查更新”进行升级。 由于 Home Assistant 是广泛使用的开源家庭自动化平台，且常暴露在网络中，未修复的 orjson 漏洞可能导致智能家居被远程攻破。此次更新还恰逢 Nabu Casa 对 2026.12.1 及更旧版本禁用远程访问，影响大量用户。 这些漏洞由 Trail of Bits 于 2026 年 7 月 25 日利用 OpenAI 的 GPT-5.6、GPT-6 和 GPT-6 Cyber 模型发现，且 orjson 维护者在多次联系后未确认或修复。Home Assistant 2026.12.2 缓解了该问题，但用户应验证自己的具体配置，因为有人报告从 2026.9 等旧版本升级后丢失了设备名称。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**背景**: orjson 是一个快速的第三方 Python JSON 库，支持数据类、日期时间、numpy 数组和 UUID，被 Home Assistant 用于高效的数据序列化。Trail of Bits 是一家安全研究公司，它与 OpenAI 一起在 orjson 中发现了五个未修复的 Python 漏洞；由于上游没有修复，像 Home Assistant 这样的下游项目必须自行修补或缓解。Home Assistant 是一个开源家庭自动化平台，允许用户在本地和远程控制智能设备，通常通过 Nabu Casa 的远程访问服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>
<li><a href="https://pypi.org/project/orjson/">Fast, correct Python JSON library supporting dataclasses, datetimes...</a></li>

</ul>
</details>

**社区讨论**: 评论者分享了不同的升级体验：一位用户报告在 Docker 环境使用外部配置目录从 2026.9 升级后丢失了所有设备名称，而另一位用户称赞 Home Assistant 是最容易升级的软件，具有自动备份功能。其他人提到了关于底层 orjson 漏洞和 Nabu Casa 远程访问安全通知的相关讨论，还有一位用户表示仅通过 WireGuard 访问，因此感觉受到了保护。

**标签**: `#security`, `#home-assistant`, `#vulnerability`, `#open-source`, `#upgrade`

---

<a id="item-5"></a>
## [Safe-C 项目利用 C++23 特性实现 C/C++编译时内存安全](https://safe-c-project.github.io/) ⭐️ 7.0/10

一个名为 Safe-C 的新项目提出通过利用 C++23 的视图和向量等特性，在编译时实现 C 和 C++的内存安全，将内置数组限制为编译时已知长度，并将视图视为借用。该项目在 Hacker News 上引发了关于其可行性、借用检查机制以及与 Rust 和 Fil-C 比较的辩论。 如果成功，这种方法可以为现有 C/C++代码库提供一条无需完全重写为 Rust 即可实现内存安全的途径，这对系统程序员和拥有大量遗留代码投资的组织意义重大。它也加入了 Fil-C 和 Rust 等不断增长的内存安全解决方案生态系统，可能影响 C++的演进方向。 该项目依赖 C++23 特性来模仿 Rust 的安全保证，但借用检查如何执行尚不清楚，遗留代码需要大量升级，可能可以自动化。社区成员质疑检查是否足够彻底，并指出其与 LLM 生成代码的相似之处，同时提到 Fil-C 等替代方案。

hackernews · rurban · 12月13日 05:21 · [社区讨论](https://news.ycombinator.com/item?id=50873078)

**背景**: 缓冲区溢出和释放后使用等内存安全漏洞是 C 和 C++中安全漏洞的主要来源。Rust 通过借用检查器在编译时强制安全来解决这个问题，而 C++传统上依赖手动内存管理。C++23 引入了 std::ranges 视图和改进的向量等特性，提供了更安全的抽象，而 Fil-C 等项目旨在通过不同方式（如运行时检查）为 C/C++带来内存安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.cppreference.com/cpp/ranges/take_view">std::ranges:: views ::take, std::ranges::take_ view - cppreference.com</a></li>
<li><a href="https://nicepick.dev/compare/cpp-vs-rust">Rust vs C++ — Memory Safety vs Legacy Muscle (2026) | Nice Pick</a></li>

</ul>
</details>

**社区讨论**: 评论者表达了谨慎的兴趣，一些人赞扬将不安全的遗留代码与受检查的新代码混合的能力，而另一些人质疑安全检查的彻底性并对 LLM 生成的代码表示担忧。有人将其与 Fil-C 和 Rust 进行比较，并对项目的成熟度和借用检查的清晰度表示怀疑。

**标签**: `#memory safety`, `#C++`, `#Rust`, `#static analysis`, `#compilers`

---

<a id="item-6"></a>
## [扩展黎曼假设页面引发 AI 数学证明辩论](https://math.mit.edu/~drew/erh/) ⭐️ 7.0/10

麻省理工学院一个关于扩展黎曼假设（ERH）的参考页面在 Hacker News 上引发了 353 分、184 条评论的讨论，议题是 AI 辅助的数学证明（例如在 Lean 中验证的证明）是否与传统证明具有相同的理解深度。 这场辩论很重要，因为 AI 越来越多地用于生成和验证数学证明，社区质疑这类证明是推进了数学理解还是仅仅产生正确结果，这可能影响研究的评价和资助方式。 讨论强调了 Lean 证明中“sorry”占位符的问题，它表示未证明的步骤，以及像 mathlib 这样的共享知识库在形式化数学中的作用；一些评论者指出 AI 生成的证明可能正确但缺乏人类可读的结构。

hackernews · pelican0 · 12月12日 22:48 · [社区讨论](https://news.ycombinator.com/item?id=50870672)

**背景**: 扩展黎曼假设（ERH）是黎曼假设到数域戴德金 zeta 函数的推广，它蕴含关于素理想分布的深刻结果。形式验证涉及使用 Lean 等计算机证明助手逐步检查数学证明，确保正确性。AI 用于数学是一个新兴领域，模型帮助起草证明，然后由这类助手验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://www.itechguides.com/best-ai-tools-for-writing-and-verifying-mathematical-proofs/">Best AI Tools for Mathematical Proofs : Lean, Claude, Coq and More</a></li>
<li><a href="https://cacm.acm.org/research/formally-verified-mathematics/">Formally Verified Mathematics – Communications of the ACM</a></li>

</ul>
</details>

**社区讨论**: 评论者争论 AI 生成的证明是否与传统证明具有相同的理解深度，有人将其比作“氛围编程”，也有人质疑带有“sorry”占位符的证明的价值。还讨论了需要像 mathlib 这样的共享基础以及跨多个内核验证的作用。

**标签**: `#mathematics`, `#riemann-hypothesis`, `#AI-for-math`, `#formal-verification`, `#hacker-news-discussion`

---

<a id="item-7"></a>
## [微软 Edge 简化 PWA 安装，引发对苹果立场的争论](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 7.0/10

微软 Edge 宣布了一项新功能，使安装渐进式 Web 应用（PWA）变得显著更容易，详情见 2026 年 12 月 10 日的博客文章。文章重点介绍了一个 HTML <install> 元素的源试用，但链接的演示应用已不再实现该功能。 更简单的 PWA 安装可能推动 Web 应用成为原生应用的可行的替代方案，提供隐私优势并减少对应用商店的依赖。然而，苹果拒绝支持该标准威胁到跨平台一致性，并限制了 PWA 在 iOS 上的采用。 该功能与 HTML <install> 元素的源试用相关，演示应用 yap.town 曾使用该元素但后来移除了。苹果已关闭相关的标准立场问题，未实现支持，且未说明具体原因。

hackernews · sandromaglione · 12月13日 00:21 · [社区讨论](https://news.ycombinator.com/item?id=50871407)

**背景**: 渐进式 Web 应用（PWA）是一种可以安装在设备上并在独立窗口中运行的 Web 应用程序，提供类似原生的体验。它们依赖于 Service Worker 和应用清单等现代 Web 技术，但浏览器支持程度不一；苹果的 Safari 历来在采用 PWA 功能方面进展缓慢，尤其是在 iOS 上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://scandiweb.com/blog/pwa-ios-strategies/">iPhone iOS PWA Strategies for Unbeatable Mobile Performance</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者批评该博客文章链接了一个不再实现该功能的演示，并对苹果可能因应用商店收入动机而永远不会支持该标准表示失望。其他人强调了 PWA 的隐私优势，尤其是在 GrapheneOS 上，并分享了使用 Web 应用的积极体验。

**标签**: `#PWA`, `#web-standards`, `#browser-ecosystem`, `#privacy`, `#Apple`

---

<a id="item-8"></a>
## [TableTop-Beamer：为桌游打造氛围投影映射](https://github.com/McFredward/TableTop-Beamer) ⭐️ 7.0/10

一个名为 TableTop-Beamer 的 GitHub 项目实现了针对桌游的氛围投影映射，通过投影仪和摄像头将动态视觉效果叠加到游戏板上。该项目在 Hacker News 上获得 337 分和 70 条评论，引发了关于其技术优点及对桌游体验影响的热议。 该项目展示了经济实惠的投影映射和计算机视觉如何增强实体桌游，可能在不替换实体组件的情况下创造新的沉浸式体验。同时，它也引发了关于技术增强与桌游可及性之间平衡的讨论。 该系统使用对准桌面的投影仪和摄像头来解读游戏状态并投射相应的视觉效果，类似于 DynamicLand/Realtalk 的配置。虽然现在硬件更便宜、投影仪更亮，但这种方法可能会给游戏主持人带来额外的准备负担，并可与 AR 眼镜（Tilt Five）或平板桌等替代方案进行比较。

hackernews · coconutrandom · 12月12日 17:02 · [社区讨论](https://news.ycombinator.com/item?id=50867196)

**背景**: 投影映射是一种将不规则形状的物体变成视频投影显示表面的技术，常用于艺术装置和广告中。在桌游场景中，它涉及将动态内容投影到游戏板上以增强氛围和游戏性。计算机视觉用于检测游戏棋子的位置并解读游戏状态，从而实现交互式响应。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Projection_mapping">Projection mapping</a></li>
<li><a href="https://github.com/andbet39/heroquest-vision-ai">GitHub - andbet39/heroquest- vision -ai</a></li>

</ul>
</details>

**社区讨论**: 评论者意见不一：一些人称赞技术成就，但认为此类增强削弱了“心灵剧场”并给游戏主持人增加了额外准备负担。其他人将其与 DynamicLand 和 Tilt Five 比较，指出在游戏环境中的潜力，而一些人则质疑为何不采用大平板电视等更简单的方案。

**标签**: `#projection-mapping`, `#tabletop-games`, `#computer-vision`, `#interactive-displays`, `#game-design`

---

<a id="item-9"></a>
## [Zinc：在 FPGA 上实现 OCaml ZINC 字节码 CPU](https://www.tunbury.org/2026/12/02/zinc-fpga/) ⭐️ 7.0/10

一篇博客文章介绍了 Zinc，这是一个直接在 FPGA（Nexys A7 开发板）上实现 OCaml ZINC 字节码抽象机的项目，使用 HardCaml 构建硬件。该项目在硬件中实现了 ZINC 机的核心，采用 32 位值，与 32 位 OCaml 的 31 位标记整数和按字节寻址的指针相匹配。 该项目表明，高级字节码虚拟机可以作为硬件信任根来实现，为从硬件层面自举编译器打开了大门。这对于对基于 FPGA 的 CPU 设计、编译器自举和可信计算系统感兴趣的研究人员和爱好者具有重要意义。 该实现使用 32 位值，遵循 32 位 OCaml 的约定：31 位标记整数和按字节地址的指针。项目使用 HardCaml（一个基于 OCaml 的硬件描述库）构建，目标平台是 Nexys A7 FPGA 开发板。

hackernews · UncleOxidant · 12月12日 21:13 · [社区讨论](https://news.ycombinator.com/item?id=50869674)

**背景**: ZINC 机（“ZINC Is Not Caml”）是为 Caml Light 字节码引入的一种抽象机，其后代至今仍被 ocamlrun 使用。FPGA（现场可编程门阵列）是一种可重构芯片，能够实现自定义数字逻辑，从而允许直接在硬件中实现 CPU 或虚拟机。编译器自举是指用一个编译器来编译自身或更高级编译器的过程，它对于在软件栈中建立可信的信任根至关重要。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tunbury.org/2026/12/02/zinc-fpga/">ZINC : an OCaml bytecode CPU on a Nexys A7 | Tunbury.ORG</a></li>
<li><a href="https://github.com/ujamjar/hardcaml-zinc">ujamjar/hardcaml- zinc : HardCaml implementation of the OCaml ZINC ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/OCaml">OCaml - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者认为该项目很有启发性：有人描述了使用最小化的 Haskell 或 OCaml/ZINC 作为 GCC 的自举，并建议从硬件层面开始自举以实现真正的信任根。另一位评论者分享了类似的项目经历，即在 FPGA 上实现 Prolog 的 Warren 抽象机，还有人将其与 .NET IL 字节码和 JavaStation 相类比。

**标签**: `#FPGA`, `#OCaml`, `#bytecode-VM`, `#compiler-bootstrapping`, `#hardware`

---

<a id="item-10"></a>
## [前 OpenAI 和 Anthropic 安全内部人士游说立法者监管前雇主](https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/) ⭐️ 7.0/10

OpenAI 和 Anthropic 的前安全员工正在积极游说立法者通过立法，以减缓前沿 AI 的发展。他们认为实验室内部的竞争压力削弱了内部安全努力。 这标志着 AI 治理动态的显著转变，曾经从事安全工作的内部人士现在寻求对前雇主进行外部监管。这可能影响即将出台的 AI 立法，并增加公众对前沿实验室安全实践的审查。 这一推动正值 OpenAI 和 Anthropic 都在华盛顿特区建立了自己的游说业务，形成了一股制衡力量。前员工特别针对前沿 AI 开发，即研究前沿最先进的模型。

rss · TechCrunch · 12月12日 18:00

**背景**: 前沿 AI 指的是在研究最前沿开发的最先进 AI 模型，例如 OpenAI 和 Anthropic 等实验室的大型语言模型。随着这些公司竞相发布能力越来越强的系统，安全担忧日益加剧，内部批评者认为商业压力可能损害安全承诺。Anthropic 本身由前 OpenAI 员工于 2021 年创立，包括 Dario Amodei，他因在安全 AI 开发方面的分歧而离开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/">Ex- OpenAI and Anthropic safety insiders turn to... | TechCrunch</a></li>
<li><a href="https://cryptobriefing.com/openai-anthropic-lobbying-ai-legislation/">OpenAI and Anthropic build out Washington lobbying machines to...</a></li>
<li><a href="https://www.nytimes.com/2026/11/13/technology/anthropic-dario-amodei-ai-openai.html">Why Anthropic ’s Dario Amodei Has Angered OpenAI and Other...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#AI regulation`, `#OpenAI`, `#Anthropic`, `#AI governance`

---

<a id="item-11"></a>
## [OpenAI 据称 11 月未达成大部分营收目标](https://techcrunch.com/2026/12/12/openai-reportedly-sees-major-revenue-slowdown/) ⭐️ 7.0/10

据 TechCrunch 于 2026 年 12 月 12 日发布的报道，OpenAI 在 11 月未能达成大部分营收目标。这一缺口表明这家领先的 AI 公司可能面临增长放缓。 作为最知名的 AI 公司之一，OpenAI 的营收未达标可能在 AI/ML 生态系统中产生连锁反应，影响投资者信心、合作伙伴预期以及围绕 AI 商业化的整体叙事。这也可能引发对生成式 AI 行业快速增长可持续性的审视。 该报道未提供营收目标的具体数字或缺口规模，OpenAI 也未对此事公开置评。报道内容简短，意味着未达标的原因尚不清楚。

rss · TechCrunch · 12月12日 17:27

**背景**: OpenAI 是 ChatGPT 的开发商，也是最有价值的私营 AI 公司之一，获得微软等机构的投资。与许多高增长科技公司一样，它设定内部营收目标，投资者和分析师将这些目标视为 AI 产品和服务需求的指标。未达成此类目标可能表明 AI 市场采用放缓或竞争加剧。

**标签**: `#OpenAI`, `#AI industry`, `#business`, `#revenue`, `#tech news`

---