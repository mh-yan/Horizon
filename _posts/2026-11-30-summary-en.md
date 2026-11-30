---
layout: default
title: "Horizon Summary: 2026-11-30 (EN)"
date: 2026-11-30
lang: en
---

> From 25 items, 11 important content pieces were selected

---

1. [Developer Explains Why a €1 Email Inbox Is Impossible Under EU Rules](#item-1) ⭐️ 8.0/10
2. [Amateur astronomer and Claude AI find potential dwarf planet](#item-2) ⭐️ 7.0/10
3. [Regularly Test Failover to Ensure It Works When Needed](#item-3) ⭐️ 7.0/10
4. [Website and HN Discussion Highlight Opaque Google Account Bans](#item-4) ⭐️ 7.0/10
5. [TrojanMaxxing: One-shot VLM backdoors via weight-space programming](#item-5) ⭐️ 7.0/10
6. [ExpressVPN finds 2 billion credentials in public database](#item-6) ⭐️ 7.0/10
7. [Google Antigravity's custom-agent ACP consumes 4x quota per token](#item-7) ⭐️ 7.0/10
8. [Microplastics in Household Dust Sparks Debate on Health Evidence and Press Release Error](#item-8) ⭐️ 7.0/10
9. [Borland's DOS compilers rebuilt from binaries](#item-9) ⭐️ 7.0/10
10. [Four federal cases trace $974M in Nvidia chips smuggled to China](#item-10) ⭐️ 7.0/10
11. [Simon Willison on Lenny's Podcast: Coding Agents Reshape Engineering](#item-11) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Developer Explains Why a €1 Email Inbox Is Impossible Under EU Rules](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) ⭐️ 8.0/10

A developer published a detailed first-hand account explaining that selling a €1 email inbox is infeasible because of overlapping EU regulations, including GDPR, NIS2, and Germany's TKÜV. The Hacker News discussion expanded on the article with additional examples of compliance burdens for small providers. This highlights how cumulative EU compliance costs can act as a barrier to entry for small online service providers, potentially reducing competition and innovation in the European tech ecosystem. It is relevant to anyone building or considering launching online services in Europe. The article notes that providers of publicly available electronic communications services face obligations under multiple regimes, and in Germany, reaching 10,000 accounts triggers the need for a SINA Box to provide lawful interception access to authorities. Commenters also pointed out that selling electronic hardware entails similar registration burdens for e-waste handling across states.

hackernews · amaccuish · Nov 29, 18:35 · [Discussion](https://news.ycombinator.com/item?id=50690685)

**Background**: The GDPR is the EU's data protection regulation that imposes strict rules on handling personal data, including email addresses. NIS2 is a cybersecurity directive that expands scope to more sectors and requires medium and large organizations to implement risk management and reporting. Germany's TKÜV regulates technical and organizational measures for lawful interception of telecommunications. Together, these and other rules create a complex compliance landscape for email service providers.

<details><summary>References</summary>
<ul>
<li><a href="https://digital-strategy.ec.europa.eu/en/policies/nis2-directive">NIS 2 Directive : securing network and information systems</a></li>
<li><a href="https://infoswitch.fr/en/blog/gdpr-email-hosting-legal-obligations">GDPR and Email Hosting: Your Legal… | InfoSwitch</a></li>
<li><a href="https://www.10punto10.eu/en/blog/eu-organizations-buckle-under-rising-compliance-pressure/">EU Organizations Buckle Under Rising Compliance ... | 10punto10 Blog</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed the article was well explained, with some debating whether email is the primary service and thus subject to the rules. Others shared similar burdens, such as hardware e-waste registration, and noted that NIS2 requirements seem reasonable but the cumulative effect is heavy for small businesses.

**Tags**: `#EU regulation`, `#email hosting`, `#compliance`, `#GDPR`, `#NIS2`, `#small business`

---

<a id="item-2"></a>
## [Amateur astronomer and Claude AI find potential dwarf planet](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) ⭐️ 7.0/10

An amateur astronomer, Joshua Wolk, used the AI assistant Claude to debug orbit-fitting code and identified a potential dwarf planet candidate in publicly available data from the Vera Rubin Observatory. This is a notable example of AI-assisted citizen science, showing how LLMs can help non-experts tackle complex data analysis and potentially accelerate discoveries from large astronomical surveys. Claude's role was primarily debugging the orbit code rather than directly identifying the object; the discovery relied on the Vera Rubin Observatory's high-cadence, publicly released imaging data, which is expected to yield many such findings.

hackernews · nhatcher · Nov 29, 23:39 · [Discussion](https://news.ycombinator.com/item?id=50693649)

**Background**: The Vera C. Rubin Observatory in Chile, housing the 8.4-meter Simonyi Survey Telescope and a 3.2-gigapixel camera, began full operations in 2026 and scans the southern sky every few nights for the Legacy Survey of Space and Time (LSST). Dwarf planets are round objects orbiting the Sun that haven't cleared their orbital neighborhood, like Pluto. Orbit determination involves calculating an object's trajectory from multiple observations, often using methods like Gauss's method.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Vera_Rubin_Observatory">Vera Rubin Observatory</a></li>
<li><a href="https://en.wikipedia.org/wiki/Dwarf_planet">Dwarf planet - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Orbit_determination">Orbit determination - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters largely credited the Vera Rubin Observatory's public data as the key enabler, with some arguing Claude's debugging role doesn't warrant top billing. Others shared similar AI-assisted astronomy projects and predicted a surge in discoveries from new telescopes.

**Tags**: `#AI-assisted science`, `#astronomy`, `#LLM applications`, `#Vera Rubin Observatory`, `#citizen science`

---

<a id="item-3"></a>
## [Regularly Test Failover to Ensure It Works When Needed](https://bencane.com/posts/2026-11-25-failover-often/) ⭐️ 7.0/10

A blog post argues that failover mechanisms must be exercised regularly to be reliable, and the Hacker News discussion reinforces this with practical examples like rolling reboots, chaos engineering, and Failure Fridays. This advice is critical for SRE and DevOps teams because untested failover can lead to prolonged outages and eroded trust in high-availability systems, affecting overall service reliability. Commenters highlight that regularly exercising failover, such as through rolling reboots or chaos experiments, helps teams gain confidence and uncover issues before real incidents occur; some also note that uptime can be a vanity metric and that AI-discovered CVEs are driving more frequent patching.

hackernews · madflojo · Nov 29, 17:02 · [Discussion](https://news.ycombinator.com/item?id=50689816)

**Background**: Failover is the process of automatically switching to a redundant or standby system upon the failure of the primary system, essential for high availability. Chaos engineering is a discipline of experimenting on a system to build confidence in its ability to withstand turbulent conditions in production, often by injecting failures. Site Reliability Engineering (SRE) applies software engineering principles to operations to create scalable and reliable software systems.

<details><summary>References</summary>
<ul>
<li><a href="https://principlesofchaos.org/">PRINCIPLES OF CHAOS ENGINEERING</a></li>
<li><a href="https://www.radview.com/blog/failover-testing-methods-checklist-best-practices-qa-sre-teams/">Failover Testing: Methods & Best Practices - radview.com</a></li>
<li><a href="https://en.wikipedia.org/wiki/Site_reliability_engineering">Site reliability engineering - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters strongly agree, sharing experiences with rolling reboots, chaos engineering, and Failure Fridays to build trust in HA systems. Some extend the principle to all rarely exercised code, and others note that uptime is a vanity metric and that AI-discovered CVEs are making regular patching more urgent.

**Tags**: `#reliability`, `#failover`, `#chaos-engineering`, `#SRE`, `#high-availability`

---

<a id="item-4"></a>
## [Website and HN Discussion Highlight Opaque Google Account Bans](https://bannedfromgoogle.com/) ⭐️ 7.0/10

A new website, bannedfromgoogle.com, launched by a Hacker News user (ondas) to share stories of people banned from Google services and offer practical alternatives for reducing platform dependency. The site and its accompanying Hacker News thread (266 points, 123 comments) feature personal anecdotes of unexpected account and Play Store developer bans. The discussion underscores growing concerns about opaque Terms of Service enforcement and the risks of relying on a single platform for critical services like email, photos, and app distribution. It affects developers, small businesses, and everyday users who may lose access to essential digital assets without clear recourse. Google's appeal process for disabled accounts involves a 'Start Appeal' step, but if rejected, the entire account remains unavailable and may be permanently deleted. Developer account terminations can span multiple accounts and related Google services, and users are warned not to register new developer accounts.

hackernews · ondas · Nov 29, 23:02 · [Discussion](https://news.ycombinator.com/item?id=50693315)

**Background**: Google accounts often serve as a single sign-on for many services, including Gmail, Google Photos, Google Play, and third-party apps. When an account is banned, users can lose access to emails, photos, purchased apps, and developer tools, often without a detailed explanation. Platform dependency risk refers to the vulnerability of individuals or businesses that rely heavily on one platform for critical functions.

<details><summary>References</summary>
<ul>
<li><a href="https://support.google.com/accounts/answer/40695?hl=en">Your account is disabled - Google Account Help</a></li>
<li><a href="https://www.androidauthority.com/google-account-banned-1054640/">Google account banned ? It's possible, and it... - Android Authority</a></li>
<li><a href="https://www.globalsolo.global/guides/platform-dependency-risk">Platform Dependency Risk — Cross-Border Guide</a></li>

</ul>
</details>

**Discussion**: Commenters shared personal stories of unexpected bans, with one developer insisting their tarot app did not warrant a ban. Others criticized Google's ToS enforcement as inconsistent and called for treating products separately to reduce risk, while some appreciated the site's realistic cloud alternatives for average users.

**Tags**: `#google`, `#account-bans`, `#terms-of-service`, `#platform-risk`, `#hacker-news`

---

<a id="item-5"></a>
## [TrojanMaxxing: One-shot VLM backdoors via weight-space programming](https://arxiv.org/abs/2611.27425) ⭐️ 7.0/10

A new paper introduces TrojanMaxxing, a weight-space programming technique that implants backdoors into vision-language models (VLMs) in a single shot by directly manipulating model weights, without requiring gradient descent or a training loop. The paper sparked a Hacker News discussion with 195 points and 68 comments debating whether these manipulations qualify as true backdoors. This work demonstrates that LLMs can be used to directly write backdoors into other neural networks, raising significant security concerns about the trustworthiness of open-weight models and the supply chain of AI binaries. It highlights the need for treating AI models with the same scrutiny as untrusted program binaries. The technique leverages weight-space programming, where a general-purpose LLM reads and directly writes the weights of another network, enabling backdoor injection without traditional training. The paper's practical impact is debated, as some argue that VLM responses to attacker-controlled inputs should never be trusted anyway, and the definition of 'backdoor' is questioned.

hackernews · hvp1621 · Nov 29, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50689903)

**Background**: Weight-space programming is an approach introduced in November 2026 by MIT CSAIL researchers, where a general-purpose LLM interprets and directly writes the weights of another neural network without using gradient descent or a training loop. Vision-language models (VLMs) are AI systems that process both images and text, and backdoor attacks involve implanting hidden behaviors that trigger on specific inputs. Traditional backdoor injection requires training the model on poisoned data, but this new method claims to achieve it in one shot by editing weights directly.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Weight-space_programming">Weight-space programming - Wikipedia</a></li>
<li><a href="https://arxiv.org/abs/2611.17395">[2611.17395] Can LLMs Write Backdoors? An Empirical Security ...</a></li>

</ul>
</details>

**Discussion**: Commenters debated whether these manipulations qualify as true backdoors, with some arguing they are not traditional backdoors since VLM responses to attacker-controlled inputs should never be trusted anyway. Others emphasized that AI models should be treated like untrusted binaries, and some questioned the novelty and framing of the paper.

**Tags**: `#security`, `#machine-learning`, `#vision-language-models`, `#backdoors`, `#adversarial-ml`

---

<a id="item-6"></a>
## [ExpressVPN finds 2 billion credentials in public database](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 7.0/10

ExpressVPN research reports that a publicly accessible database exposed nearly 2 billion credentials, including usernames and passwords. The finding was shared on Hacker News, where commenters discussed indexing the dataset in Have I Been Pwned (HIBP) and mitigation strategies. This massive exposure of credentials increases the risk of credential stuffing attacks, where attackers reuse leaked username-password pairs to break into accounts on other services. It affects billions of users and highlights the importance of password managers and breach monitoring services like HIBP. The database was publicly accessible, meaning anyone could have accessed it without authentication. The credentials likely come from various breaches and infostealer logs, and the dataset's size (nearly 2 billion) makes it one of the largest collections of compromised credentials.

hackernews · basilgohar · Nov 29, 17:26 · [Discussion](https://news.ycombinator.com/item?id=50690043)

**Background**: Have I Been Pwned (HIBP) is a service created by Troy Hunt that lets users check if their email or password has been compromised in data breaches. Credential stuffing is a type of attack where hackers use leaked credentials to gain unauthorized access to user accounts on other systems. Password managers help users generate and store strong, unique passwords, reducing the impact of such breaches.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Have_I_Been_Pwned?">Have I Been Pwned? - Wikipedia</a></li>
<li><a href="https://haveibeenpwned.com/">Have I Been Pwned: Check if your email address has been ...</a></li>
<li><a href="https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html">Credential Stuffing Prevention - OWASP Cheat Sheet Series</a></li>

</ul>
</details>

**Discussion**: Commenters asked whether the dataset could be indexed in HIBP and shared related leaks, such as a Wired story about 3 billion usernames and passwords. Others discussed practical setups like Syncthing with KeePass and asked how to add the data to their own databases.

**Tags**: `#security`, `#data-breach`, `#credentials`, `#privacy`, `#password-managers`

---

<a id="item-7"></a>
## [Google Antigravity's custom-agent ACP consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890) ⭐️ 7.0/10

A GitHub issue on the google-antigravity/antigravity-cli repository reports that using a custom agent through the Agent Client Protocol (ACP) consumes four times the normal quota per token. The issue sparked a Hacker News discussion with 606 points and 296 comments about Google's opaque rate limiting and hidden system-prompt filtering. This matters because it highlights developer trust issues with Google's AI platform, where quota rules are opaque and can silently penalize legitimate use cases like custom agents. It could push developers toward more transparent alternatives like Anthropic, OpenRouter, or Cerebras, especially for those who fear account bans. The 4x quota multiplier applies to any named custom agent, even simple sub-agents, and users also report HTTP 429 errors when using system prompts that Google apparently disallows. The issue is compounded by Google's lack of clear documentation on quota rules and a recovery process that users describe as inadequate.

hackernews · bloopernova · Nov 29, 10:46 · [Discussion](https://news.ycombinator.com/item?id=50686688)

**Background**: Google Antigravity is an AI coding agent that can be used via the Agent Client Protocol (ACP), an open protocol built by JetBrains and Zed to connect AI agents to IDEs like Zed, JetBrains IDEs, Android Studio, and Xcode. Antigravity offers a free tier with weekly quotas and paid plans (AI Pro at $19.99/mo, Ultra at $100/mo), but the exact rate-limiting rules are not publicly documented. Custom agents in Antigravity are defined using Markdown and YAML frontmatter, similar to other tools in the space.

<details><summary>References</summary>
<ul>
<li><a href="https://antigravity.google/docs/cli/acp/">Agent Client Protocol (ACP) - Antigravity CLI | Google ...</a></li>
<li><a href="https://www.jetbrains.com/acp/">Agent Client Protocol ( ACP ): Use Any Coding Agent in Any IDE</a></li>
<li><a href="https://vibecoding.app/blog/google-antigravity-pricing-2026">AntiGravity Pricing 2026: Free Tier, $20 Pro, $100 Ultra</a></li>

</ul>
</details>

**Discussion**: Commenters expressed frustration with Google's opaque quota practices and hidden system-prompt filtering, with some reporting HTTP 429 errors for prompts containing certain trigger words. Others raised broader concerns about Google's product churn and account bans, citing an 18-year-old AdSense ban with no explanation, and questioned the rationale behind charging 4x for named custom agents.

**Tags**: `#google`, `#antigravity`, `#quota`, `#api`, `#trust`

---

<a id="item-8"></a>
## [Microplastics in Household Dust Sparks Debate on Health Evidence and Press Release Error](https://idw-online.de/en/news881452) ⭐️ 7.0/10

A news item reporting on microplastics found in household dust prompted a Hacker News discussion that highlighted a factor-of-1000 numerical error in the press release and debated the strength of evidence for health harms. The discussion underscores the challenge of communicating scientific findings accurately and the broader societal debate over plastic pollution and its potential health impacts, which affects consumers, regulators, and researchers. Commenters noted that the press release stated 35 mcg/m²/day of microplastics, which translates to roughly 13 mg per year, not 13 g as claimed—a factor-of-1000 error; others pointed out that consumer-level mitigation is difficult because plastics are pervasive in clothing, cookware, and household items.

hackernews · randycupertino · Nov 29, 17:48 · [Discussion](https://news.ycombinator.com/item?id=50690267)

**Background**: Microplastics are tiny plastic particles less than 5 mm in size that come from the breakdown of larger plastic items or are manufactured as such. They have been found in water, air, food, and human bodies, but the evidence for specific health effects is still limited and under active investigation. This news item reports on their presence in household dust, a common exposure route.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Microplastics_and_human_health">Microplastics and human health - Wikipedia</a></li>
<li><a href="https://www.theguardian.com/environment/article/2024/aug/21/microplastics-brain-pollution-health">Microplastics are infiltrating brain tissue, studies show... | The Guardian</a></li>

</ul>
</details>

**Discussion**: Commenters expressed skepticism about the strength of evidence linking microplastics to health harms, with one noting only limited studies exist. Others highlighted the difficulty of reducing plastic exposure at the consumer level, comparing it to trying to avoid lead while leaded petrol is still sold, and lamented the ubiquity of synthetic materials in clothing and household goods.

**Tags**: `#microplastics`, `#environmental-health`, `#science-communication`, `#consumer-products`, `#hacker-news`

---

<a id="item-9"></a>
## [Borland's DOS compilers rebuilt from binaries](https://github.com/abedegno/borland-reborn) ⭐️ 7.0/10

A GitHub project called borland-reborn has successfully reconstructed the source code of Borland's classic DOS compilers, starting with Borland C++ 2.0's BCC.EXE, from their published executables. The recovered C and assembly code can rebuild each executable byte-for-byte using the original Borland toolchain. This project demonstrates a significant reverse-engineering achievement, providing readable source code for historically important compilers that were previously only available as binaries. It could greatly aid decompilation efforts for binaries compiled with these tools and offers educational value for understanding compiler internals. The repository recovers source code that rebuilds the original executables byte-for-byte, and then enhances readability with real names, named record fields, comments on every file, and notes on compiler behavior. The first target is Borland C++ 2.0's BCC.EXE, with more compilers likely to follow.

hackernews · frostbyte7 · Nov 29, 12:51 · [Discussion](https://news.ycombinator.com/item?id=50687448)

**Background**: Borland was a major software company known for its Turbo Pascal, Turbo C, and Borland C++ compilers, which were widely used in the 1980s and 1990s for DOS development. Decompilation is the process of transforming executable code back into high-level source code, which is challenging due to loss of information during compilation. This project goes beyond typical decompilation by producing source that can be recompiled to match the original binaries exactly.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/abedegno/borland-reborn">GitHub - abedegno/borland-reborn: Borland's DOS compilers ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Decompiler">Decompiler - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters shared related disassembly projects for Turbo Pascal and a similar MSVC decompilation tool called c2scope, highlighting the practical value for reverse-engineering. Some questioned the use case of source reconstruction, while others nostalgically recalled using these compilers in the 1990s.

**Tags**: `#reverse-engineering`, `#compilers`, `#retrocomputing`, `#decompilation`, `#borland`

---

<a id="item-10"></a>
## [Four federal cases trace $974M in Nvidia chips smuggled to China](https://ailately.com/articles/chip-smuggling-route-to-china) ⭐️ 7.0/10

Four federal cases have traced approximately $974 million worth of Nvidia chips and servers that were smuggled to China, according to a report. The cases highlight ongoing efforts to enforce U.S. export controls on advanced semiconductors. This enforcement action signals that U.S. export controls on AI chips are being actively pursued, but the relatively small dollar amount compared to Nvidia's revenue raises questions about the effectiveness of these controls. It also underscores the geopolitical tensions around semiconductor supply chains and the potential for retaliation from China. The $974 million figure spans multiple years and represents only the cases that have been caught, suggesting that many more smuggling operations may go undetected. The cases involve both chips and servers, indicating that the smuggling networks are sophisticated.

hackernews · ryanedennis · Nov 29, 18:28 · [Discussion](https://news.ycombinator.com/item?id=50690625)

**Background**: The U.S. has imposed export controls on advanced AI chips, such as Nvidia's high-performance GPUs, to prevent China from using them for military and surveillance purposes. These controls are administered by the Bureau of Industry and Security (BIS) through the Export Administration Regulations (EAR). Smuggling occurs because Chinese companies are willing to pay a premium for these chips, and enforcement is challenging due to complex supply chains.

<details><summary>References</summary>
<ul>
<li><a href="https://liveinthefuture.org/stories/ai-chip-smuggling-enforcement-gap">The U.S. Charged a Supermicro Co-Founder With Smuggling ...</a></li>
<li><a href="https://www.msn.com/en-in/news/world/us-house-panel-passes-chip-security-act-to-curb-semiconductor-smuggling/ar-AA1ZJtwb">US House panel passes Chip Security Act to curb semiconductor ...</a></li>
<li><a href="https://introl.com/blog/ai-export-controls-navigating-chip-restrictions-globally-2025">AI Export Controls : Navigating Chip Restrictions Globally | Introl Blog</a></li>

</ul>
</details>

**Discussion**: Commenters noted that the $974 million is small relative to Nvidia's $115 billion quarterly revenue, and that the amount is spread over multiple years. Some raised concerns about potential Chinese retaliation through rare earth export controls or a Taiwan blockade, while others questioned the rationale behind the export controls and suggested that China and the U.S. could cooperate on enforcement.

**Tags**: `#export-controls`, `#nvidia`, `#semiconductors`, `#geopolitics`, `#supply-chain`

---

<a id="item-11"></a>
## [Simon Willison on Lenny's Podcast: Coding Agents Reshape Engineering](https://simonwillison.net/2026/Nov/29/lennys-podcast/) ⭐️ 7.0/10

Simon Willison returned to Lenny Rachitsky's podcast (recorded November 16, 2026) to discuss how widespread adoption of coding agents over the past year has changed software engineering, arguing that while typing code is fading as a core skill, experienced engineers remain essential for judging what to build, trade-offs, performance, and security. Willison is a highly respected voice in AI and software engineering, and his argument that engineering judgment—not code production—is the durable skill offers a timely counterpoint to narratives that AI has made developers obsolete, with implications for how teams hire, train, and organize around coding agents. In the episode Willison says the only engineering skill fading away is the ability to sit down and type out code, and he doubts that non-specialists can conjure software good enough for others to use; the episode also covers topics like prompt injection, agents lacking agency, and a prediction check on 50% of engineers writing 95% of their code with AI.

rss · Simon Willison · Nov 29, 23:58

**Background**: Coding agents are LLM-powered tools that can autonomously write, edit, and run code across a project, and their rapid adoption since 2025 has sparked debate about the future of software engineering roles. Simon Willison is a British programmer, co-creator of the Django web framework, and a widely read blogger on AI and developer tools, making his perspective influential in the developer community.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Simon_Willison">Simon Willison - Wikipedia</a></li>
<li><a href="https://simonwillison.net/">Simon Willison’s Weblog</a></li>
<li><a href="https://agentic.ai/best/coding-agents">35 Best AI Coding Agents in 2026 — Agentic.ai</a></li>

</ul>
</details>

**Tags**: `#ai-coding-agents`, `#software-engineering`, `#llm`, `#developer-tools`, `#podcast`

---