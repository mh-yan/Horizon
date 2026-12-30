---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 29 items, 9 important content pieces were selected

---

1. [Google Discloses Unauthorized Exfiltration of Gemini Model Code](#item-1) ⭐️ 9.0/10
2. [GitHub Repo Claims Proof of Langlands Reciprocity and Grand Riemann Hypothesis](#item-2) ⭐️ 9.0/10
3. [26-Year-Old glibc Flaw Enables Passwordless Root Access](#item-3) ⭐️ 8.0/10
4. [ConfusedTCP: Linux remote kernel memory corruption on default config](#item-4) ⭐️ 8.0/10
5. [380kv.eu Launches Live Dashboard of Europe's 380kV Grid](#item-5) ⭐️ 7.0/10
6. [Why AI-Assisted Game Development Produces the Same Game](#item-6) ⭐️ 7.0/10
7. [CCC Talk Argues Privacy Is a Means, Not an End](#item-7) ⭐️ 7.0/10
8. [Pentester Exposes Troomi Kids' Phone Platform Authorization Flaws](#item-8) ⭐️ 7.0/10
9. [Aurelie Herbelot's 40C3 talk: training a 10M-parameter LLM from scratch](#item-9) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Google Discloses Unauthorized Exfiltration of Gemini Model Code](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 9.0/10

Google disclosed that an attacker exploited a vulnerability involving an employee credential to obtain copies of code from versions of two widely available AI models, Gemini 4 Hydrogen and Gemini 4 Carbon, from a testing environment. Google's security teams blocked the attacker's access to the testing environment. The incident raises serious questions about whether even well-resourced frontier labs can protect proprietary model assets, and it fuels the broader debate over AI security practices, open-weight models, and regulatory pressure. Although no user data was reported leaked, the loss of proprietary model code is a significant hit to Google's competitive position. The disclosure is ambiguous: the blog says the attacker obtained copies of code from versions of two widely available models, yet also states there is no indication other models were accessed, leaving unclear whether inference engines or model weights were taken. The incident occurred over the Christmas period and was covered by The Guardian and The New York Times.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**Background**: Gemini is Google's family of large language models, and frontier labs treat model code and weights as highly sensitive intellectual property. Zero Trust is a security framework that authenticates every access request and assumes no implicit trust based on network location, which is relevant because the breach involved an employee credential. AI model theft and data exfiltration are growing enterprise risks, with compromised tools and indirect prompt injection cited as common pathways.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://en.wikipedia.org/wiki/Zero_trust_architecture">Zero trust architecture - Wikipedia</a></li>
<li><a href="https://www.nist.gov/publications/zero-trust-architecture">Zero Trust Architecture | NIST What Is Zero Trust Architecture? | Microsoft Security SP 1800-35, Implementing a Zero Trust Architecture: High ... What is zero trust? - Cisco Zero Trust Architecture - NIST Zero trust architecture - Wikipedia What is zero trust? - IBM</a></li>

</ul>
</details>

**Discussion**: Commenters expressed surprise given Google's strong security track record, and debated whether the disclosure was unusually transparent compared with companies that conceal breaches. Several found the blog's wording confusing, suspecting the attacker extracted an inference engine or ran inference rather than stealing model weights, while others raised broader concerns about frontier labs, open-weight models, and Zero Trust practices.

**Tags**: `#AI security`, `#Google Gemini`, `#data breach`, `#model exfiltration`, `#Zero Trust`

---

<a id="item-2"></a>
## [GitHub Repo Claims Proof of Langlands Reciprocity and Grand Riemann Hypothesis](https://github.com/constantterm/gln) ⭐️ 9.0/10

A GitHub repository named constantterm/gln claims to contain a proof of Langlands reciprocity for GL_n over number fields together with the Grand Riemann Hypothesis, and the claim has drawn 293 points and 202 comments on Hacker News. The repository appears to be an unredacted version of an earlier redacted release attributed to Alpoge, and the proof has not been verified by the mathematical community. If verified, this would be a major mathematical breakthrough that settles one of the most important special cases of the Langlands program and the Grand Riemann Hypothesis, with knock-on implications for many other open problems. The discussion also raises questions about how AI-assisted formalization may be changing the pace of mathematical research. The claim is unverified, and commenters note that the repository contains an unredacted version of an earlier redacted release, with a 100-column line break cited as a clue to authorship. If the result holds, commenters suggest it would settle multiple entries on the ProofAtlas top 100 open math problems list, including modularity of elliptic curves over number fields, the Fontaine-Mazur conjecture, the Generalized Ramanujan conjecture, and the weight-monodromy conjecture.

hackernews · eab- · Dec 29, 11:58 · [Discussion](https://news.ycombinator.com/item?id=51102377)

**Background**: The Langlands program is a set of conjectures proposed by Robert Langlands about deep connections between number theory, automorphic forms, and geometry; Langlands reciprocity for GL_n over number fields is one of its central cases. The Grand Riemann Hypothesis generalizes both the Riemann hypothesis and the generalized Riemann hypothesis, conjecturing that the non-trivial zeros of all automorphic L-functions lie on the critical line 1/2 + it. The Riemann hypothesis, posed by Bernhard Riemann in 1859, remains one of the most important open problems in mathematics because it implies bounds on the distribution of prime numbers.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters are skeptical but engaged, with one noting that the repository is very likely from Alpoge or his collaborators based on the 100-column line break and comparing it to an earlier redacted release. Another commenter lists the many open problems that would fall if the proof holds, while a third argues that the episode has huge implications for how research is structured, suggesting that once a problem is formalized a solution may be less than a week away.

**Tags**: `#mathematics`, `#number-theory`, `#Langlands-program`, `#Riemann-hypothesis`, `#research-breakthrough`

---

<a id="item-3"></a>
## [26-Year-Old glibc Flaw Enables Passwordless Root Access](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

Researchers disclosed CVE-2026-136270, a 26-year-old glibc vulnerability that allows local attackers to escalate to root without a password by exploiting unsanitized OUTPUT_CHARSET environment variable handling and charset parsing flaws. The glibc project fixed the issue on December 8, 2026, and security updates have been released for Ubuntu and Debian systems. This vulnerability affects glibc versions from 2.2 to 2.44, meaning a vast majority of Linux distributions are potentially exposed, and any local user could gain full root privileges. It highlights the persistent risk of legacy string-handling code in critical system libraries and underscores the need for rigorous environment variable sanitization in privileged programs. The flaw stems from the OUTPUT_CHARSET environment variable not being sanitized when passed to AT_SECURE programs, allowing attackers to smuggle bytes via unknown charset options and programmable substitution rules, with NUL separators and UTF-7 encoding complicating length calculations. Exploitation yields a root shell on default Debian and Ubuntu installations, and the vulnerability was discovered through AI-assisted testing that also uncovered a format string bug in glibc itself.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**Background**: glibc (GNU C Library) is the core C library used by most Linux systems, providing essential functions like file I/O, memory allocation, and character set conversion. Environment variables are key-value pairs passed to programs at startup; privileged programs (marked AT_SECURE, such as setuid binaries) must sanitize them to prevent attackers from influencing their behavior. This is not the first glibc environment variable flaw: in October 2023, the 'Looney Tunables' vulnerability (CVE-2023-4911) allowed local privilege escalation via the GLIBC_TUNABLES variable in the dynamic loader, affecting major distributions like Fedora, Ubuntu, and Debian.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://cystack.net/vulnerability-database/cve/CVE-2026-136270">CVE-2026-136270: glibc Privilege Context Switching Error</a></li>
<li><a href="https://blog.qualys.com/vulnerabilities-threat-research/2023/10/03/cve-2023-4911-looney-tunables-local-privilege-escalation-in-the-glibcs-ld-so">CVE-2023-4911: Local Privilege Escalation in glibc’s ld.so ... CVE-2023-4911-Looney-Tunables - GitHub Glibc Tunables Privilege Escalation CVE-2023-4911 ... - Rapid7 CVE-2023-4911 - Red Hat Customer Portal Linux Looney Tunables GLIBC Local Privilege Escalation Exploit Critical: Looney Tunables Privilege Escalation in glibc</a></li>

</ul>
</details>

**Discussion**: Commenters expressed frustration with the prevalence of string operations in C, calling them 'evil' and pointing to multiple unnecessary string manipulations in this bug. Some argued that AI-driven vulnerability discovery validates criticisms of the desktop Linux stack and predicted that complex codebases like glibc, GCC, and LLVM will be replaced by superior alternatives within two years. Others noted the lack of a public exploit script in the article, making it difficult to verify the vulnerability.

**Tags**: `#glibc`, `#security`, `#linux`, `#privilege-escalation`, `#vulnerability`

---

<a id="item-4"></a>
## [ConfusedTCP: Linux remote kernel memory corruption on default config](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

Researcher Juan Agustin Niccolini disclosed ConfusedTCP (CVE-2026-157840) on the oss-security mailing list on December 29, 2026, a type confusion bug in the Linux TCP/IP stack that allows a remote, unauthenticated attacker to corrupt kernel memory on default-configured servers supporting both IPv4 and IPv6. The flaw has existed since Linux v3.6 (September 30, 2012) and can cause a kernel panic or potentially remote code execution. Because it is remotely exploitable without authentication against default configurations and affects the core TCP/IP stack used by virtually every Linux server, this is a high-impact finding for operators of Ubuntu, RHEL, Debian, and other distributions. The bug's long lifetime since 2012 means a very large installed base of long-term-support kernels is exposed until patched. The kernel follows a corrupted pointer to a per-CPU statistics counter and increments it, corrupting kernel memory; the more severe exploitation paths reportedly require KASLR to be disabled. An interim iptables mitigation drops ICMP destination-unreachable packets matching a u32 filter, though the command was mangled in the mailing list archive because part of it resembled an email address.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**Background**: Type confusion bugs occur when code treats an object as one type while it is actually another, letting an attacker control a pointer that the kernel then dereferences. ConfusedTCP arises in the TCP/IP stack when a socket's address family handling is confused between IPv4 and IPv6, a class of issue that OpenBSD avoided by removing the ability to use IPv4 from IPv6 sockets. KASLR (Kernel Address Space Layout Randomization) randomizes kernel memory layout to make such pointer corruption harder to exploit.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE -2026-157840 "ConfusedTCP": Linux remote kernel ...</a></li>
<li><a href="https://agus.red/ConfusedTCP">ConfusedTCP (CVE-2026-157840)</a></li>
<li><a href="https://securityonline.info/confusedtcp-cve-2026-157840-linux/">ConfusedTCP (CVE-2026-157840): Linux Remote Crash Explained</a></li>

</ul>
</details>

**Discussion**: Commenters noted that OpenBSD preemptively removed IPv4-from-IPv6-socket support, flagged that the iptables mitigation command was mangled in the archive, and questioned the disclosure timing and the claim of universal blast radius since 7.4 is not affected. Others pointed out that the more severe effects require KASLR to be disabled, and one commenter argued that projects beyond a certain code size can never be fully secure because patches keep introducing new gaps.

**Tags**: `#linux`, `#security`, `#kernel`, `#vulnerability`, `#networking`

---

<a id="item-5"></a>
## [380kv.eu Launches Live Dashboard of Europe's 380kV Grid](https://380kv.eu/) ⭐️ 7.0/10

A new website, 380kv.eu, provides live, country-by-country maps of Europe's 380kV electricity transmission grid, showing real-time power flows and each country's generation mix. The project gained significant attention on Hacker News, drawing 586 points and 239 comments. The dashboard makes cross-border electricity trading and national energy mixes visible in real time, helping the public, analysts, and policymakers understand how interconnected European grids balance supply and demand. It also highlights the practical role of nuclear, hydro, wind, and gas in different countries. The site visualizes 380kV transmission lines, though Germany's grid can operate between 380 and 420 kV and is often closer to 420kV. The data appears to be sourced from existing grid operators and transparency platforms, and the visualization shows country-level mixes such as France at roughly 65% nuclear and Germany at roughly 65% wind.

hackernews · plurby · Dec 29, 16:56 · [Discussion](https://news.ycombinator.com/item?id=51106419)

**Background**: Europe's high-voltage transmission grid is interconnected across borders, allowing countries to import and export electricity to balance supply and demand. The 380kV level is a common high-voltage standard for long-distance transmission in continental Europe, alongside 400kV and 220kV lines. Real-time grid visualizations typically use data from transmission system operators and transparency platforms to show power flows and generation mixes.

<details><summary>References</summary>
<ul>
<li><a href="https://380kv.eu/">380 kv .eu: Europe 's electricity , live, by country</a></li>
<li><a href="https://news.ycombinator.com/item?id=51106419">Europe 's Electricity , Live | Hacker News</a></li>
<li><a href="https://en.wikipedia.org/wiki/Transmission_tower">Transmission tower - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters praised the visualization and noted the stark differences in national energy mixes, with France's nuclear-heavy mix and Germany's wind-heavy mix drawing particular attention. Some discussed cross-border trading profits, such as Switzerland buying French power at about 30.53 €/MWh and selling to Italy at about 65.73 €/MWh, while others debated nuclear versus renewables and pointed to Electricity Maps as a related tool.

**Tags**: `#energy`, `#data-visualization`, `#electricity-grid`, `#europe`, `#renewable-energy`

---

<a id="item-6"></a>
## [Why AI-Assisted Game Development Produces the Same Game](https://hkattelu.com/blog/why-is-everyone-making-the-same-game/) ⭐️ 7.0/10

A blog post analyzes why AI-assisted game development tends to produce convergent, similar games, pointing to subscription quota incentives, the inherent capabilities and biases of large language models, and historical parallels to earlier game-making communities like RPG Maker. The piece sparked a 198-comment Hacker News discussion debating whether AI capability limits or subscription economics are the dominant cause. As generative AI tools make game creation accessible to far more people, homogenization could reshape what games get made and reduce creative diversity across the indie and hobbyist ecosystem. The debate also highlights how subscription-based AI pricing models may subtly steer what users build. Commenters noted that LLMs frequently default to the same placeholder names, such as "Meridian," when unspecified, reflecting statistically probable vector representations, and one critic argued the author misapplied the sunk cost fallacy, since using expiring quota is about not leaving money on the table rather than honoring past spending.

hackernews · chungusman · Dec 29, 22:09 · [Discussion](https://news.ycombinator.com/item?id=51110905)

**Background**: Generative AI tools now let users create games from text prompts, generating art, worlds, and mechanics with little traditional coding or asset work. Earlier communities such as RPG Maker also saw many hobbyists produce similar Final Fantasy-style games, suggesting that convergent output may be a recurring feature of accessible game-making tools rather than something unique to AI.

<details><summary>References</summary>
<ul>
<li><a href="https://matthewderekrall.com/projects/homogenization-of-game-design/TheHomogenizationofGameDesignHowAI-DrivenDevelopmentIsKillingCreativity.pdf">The Homogenization of Game Design: How AI-Driven Development ...</a></li>
<li><a href="https://www.mdpi.com/2079-3200/13/6/60">Generative AI in Game Design: Enhancing Creativity or ... - MDPI</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion was substantive and divided: one commenter drew a direct parallel to RPG Maker communities 20 years ago where most games were similar Final Fantasy ripoffs and only about 1% were finished, while another argued AI capabilities are the obvious common denominator and that people simply share the ideas that work well. A third pushed back on the article's framing of subscription incentives, calling it a misuse of the sunk cost fallacy.

**Tags**: `#AI`, `#game-development`, `#generative-ai`, `#community-discussion`, `#software-engineering`

---

<a id="item-7"></a>
## [CCC Talk Argues Privacy Is a Means, Not an End](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 7.0/10

A talk at the 40th Chaos Communication Congress (40C3) titled "We have forgotten that privacy is a means, not a goal" argues that privacy should be framed as a tool for achieving broader objectives rather than as an end in itself. The talk challenges common privacy advocacy framing and prompts debate about privacy-enhancing technologies (PETs) and rights-based approaches. The talk questions how privacy advocates and policymakers frame their arguments, which could influence how PETs are justified and how privacy is weighed against other societal concerns. It matters to technologists, activists, and policymakers who rely on rights-based or technology-focused privacy narratives. The talk is conceptual rather than technical, and commenters noted that it appears to equate PETs with privacy before arguing for going beyond privacy. A commenter also shared a link to the slides hosted on the CCC congress hub.

hackernews · layer8 · Dec 29, 19:14 · [Discussion](https://news.ycombinator.com/item?id=51108394)

**Background**: Privacy-enhancing technologies (PETs) are tools such as differential privacy, federated learning, secure multi-party computation, and fully homomorphic encryption that minimize personal data use while enabling data analysis and sharing. Privacy has long been debated as a fundamental individual right, with courts such as India's Supreme Court recognizing it as a constitutional right in 2017. The Chaos Communication Congress is a major European hacker conference where privacy and security policy talks are common.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Right_to_privacy">Right to privacy - Wikipedia</a></li>
<li><a href="https://philosophy.institute/philosophy-of-human-person/immanuel-kant-ethical-principle-treating-people-ends/">Immanuel Kant's Ethical Principle: Treating Persons as Ends ...</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back on the talk's framing: one argued the talk conflates PETs with privacy and that privacy remains the goal, while another distinguished privacy from anti-big-tech activism and noted PETs technically solve the problems they address. A further commenter contended that every human right is an end in itself and treating it as a means opens a utilitarian rabbit hole.

**Tags**: `#privacy`, `#security`, `#policy`, `#ethics`, `#conference-talk`

---

<a id="item-8"></a>
## [Pentester Exposes Troomi Kids' Phone Platform Authorization Flaws](https://pentester.ca/blog/troomi) ⭐️ 7.0/10

A pentester's blog post at pentester.ca/blog/troomi details severe authorization vulnerabilities in Troomi's kids' phone platform, showing that despite marketing claims of "military-grade security," the service fails basic access-control checks. The write-up was widely discussed on Hacker News, drawing 106 points and 38 comments. The findings highlight a recurring gap between security marketing and actual implementation in consumer products aimed at children, where weak authorization can expose sensitive family and child data. They also underscore how authorization failures remain one of the most common and impactful classes of web vulnerabilities despite decades of awareness. The post describes authorization failures that allow unauthorized access to objects or resources without proper permission checks, the same class of bug commonly labeled IDOR (Insecure Direct Object Reference) and now also categorized by OWASP as BOLA, BOPLA, and BFLA. The disclosure also touches on how the vendor responded, though the specific technical details are contained in the original blog post.

hackernews · usdogu · Dec 29, 19:11 · [Discussion](https://news.ycombinator.com/item?id=51108351)

**Background**: Troomi sells kid-safe smartphones and parental-control plans designed to block social media and open internet access while letting parents monitor texts and usage. "Military-grade security" is a common marketing phrase with no formal standard behind it, often used to imply strong protection without specifying actual certifications or controls. IDOR vulnerabilities arise when an application uses user-supplied identifiers, such as record IDs in URLs or parameters, to access backend objects without verifying that the requester is authorized, and OWASP has expanded its taxonomy with terms like BOLA (Broken Object Level Authorization) and BFLA (Broken Function Level Authorization).

<details><summary>References</summary>
<ul>
<li><a href="https://troomi.com/">Kids Phone with Parental Controls | Troomi Kid-safe Smartphones</a></li>
<li><a href="https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html">Insecure Direct Object Reference Prevention - OWASP Cheat ... IDOR Vulnerability: Analysis, Impact, Mitigation | Huntress Insecure Direct Object Reference (IDOR) - Security | MDN IDOR Vulnerability Explained: Why Insecure Direct Object ... Insecure direct object references (IDOR) | Web Security Academy What Is IDOR Vulnerability? Definition & Examples</a></li>
<li><a href="https://www.huntress.com/threat-library/vulnerabilities/idor">IDOR Vulnerability: Analysis, Impact, Mitigation | Huntress</a></li>

</ul>
</details>

**Discussion**: Commenters were divided: some criticized OWASP for inventing new names like BOLA and BOPLA to replace the already awkward "IDOR" instead of simply calling them authorization vulnerabilities, while others shared anecdotes of similar authz failures at kid-focused startups. Several readers praised the write-up as well written and interesting, and one noted that such low-hanging fruit is likely widespread across "kid safe" apps.

**Tags**: `#security`, `#authorization`, `#vulnerability-disclosure`, `#consumer-privacy`, `#hacker-news`

---

<a id="item-9"></a>
## [Aurelie Herbelot's 40C3 talk: training a 10M-parameter LLM from scratch](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 7.0/10

At the 40th Chaos Communication Congress (40C3), Aurelie Herbelot presented a 38-minute talk on building and training a 10-million-parameter language model from scratch through a conversational Flask app. Her team used this approach to train a chatbot called Botchen on 300,000 words, guiding its character to care about small animals and environmentalism as part of an art project aimed at democratizing LLM development. The talk demonstrates that meaningful language model training can be done at a tiny scale with modest resources, lowering the barrier for individuals and artists to experiment with LLMs. It also highlights what small models omit—such as negation, modality, and genericity—sparking discussion about the limitations and artistic value of hand-trained AI. The model has 10 million parameters and was trained via a conversational Flask app, with Botchen trained on 300,000 words; the project is framed as an art project with deployments in Hamburg and Frankfurt. A slide noted that such models omit anything not expressed in surface form, including negation, quantification, genericity, possible worlds, intension, modality, abduction, and idiolects.

hackernews · freelaptops · Dec 29, 16:30 · [Discussion](https://news.ycombinator.com/item?id=51106023)

**Background**: The Chaos Communication Congress (CCC) is an annual four-day conference on technology, society, and hacking; the 40th edition, 40C3, took place in Hamburg on 27–30 December 2026 under the theme "Model Citizens." Training a language model from scratch means building and training a model on one's own data rather than fine-tuning a large pretrained model, and 10M-parameter models are tiny compared to modern LLMs but can be trained on consumer hardware. Flask is a lightweight Python web framework, used here to let a user train the model interactively through conversation.

<details><summary>References</summary>
<ul>
<li><a href="https://bdunagan.com/2024/03/23/building-a-10-million-parameter-llm/">Building a 10-Million Parameter LLM with 300 Lines of Python ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/4-C_Conference">4-C Conference</a></li>

</ul>
</details>

**Discussion**: Commenters provided a tl;dw summary and praised the talk's substance, while one user asked whether the model could be trained on 8GB of VRAM and another wished the speaker had elaborated on the linguistic phenomena models omit (negation, modality, genericity). A skeptical comment questioned the legality of the project, and some low-signal comments were flagged.

**Tags**: `#llm`, `#language-models`, `#training-from-scratch`, `#democratization`, `#nlp`

---