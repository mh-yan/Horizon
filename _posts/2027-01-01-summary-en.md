---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 22 items, 9 important content pieces were selected

---

1. [River AI Releases 2.66T-Parameter Open-Weight Model River-1-Base](#item-1) ⭐️ 8.0/10
2. [Claude Desktop Leaks Private Chat Titles to Sift Tracker](#item-2) ⭐️ 8.0/10
3. [Grok 5: 1.8T-Parameter Looped Transformer with Rewritten RL Stack](#item-3) ⭐️ 8.0/10
4. [ChatGPT Desktop Codex App Leaked Local Code Despite Opt-Outs](#item-4) ⭐️ 8.0/10
5. [Brendan Gregg Releases Performance Prompts for LLM-Driven Optimization](#item-5) ⭐️ 8.0/10
6. [Essay on Which Jobs Survive Automation](#item-6) ⭐️ 7.0/10
7. [AI Audits of Scientific Papers Spark Debate on Fraud vs. Honest Error](#item-7) ⭐️ 7.0/10
8. [Nimony 6.0.0 announced as final evolution of Nim](#item-8) ⭐️ 7.0/10
9. [unkernel compiles real Linux kernel to WebAssembly with native syscalls](#item-9) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [River AI Releases 2.66T-Parameter Open-Weight Model River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI, the company founded by xAI co-founder Igor Babuschkin, released River-1-Base on December 31, 2026, a 2.66-trillion-parameter open-weight base model on Hugging Face under a permissive license that requires downstream models to retain 'River' in their name. According to the company, a four-person team pretrained the model in about 60 days on 2,304 NVIDIA GB300 GPUs for roughly $7.5 million. A 2.66T-parameter open-weight release is a major event for the open-source AI community, demonstrating that a very small team can pretrain a frontier-scale model at relatively low cost. The naming requirement also introduces a novel attribution mechanism that could influence how other labs structure their open-weight licenses. The model is a mixture-of-experts architecture with 52.8 billion active parameters per token and a native 1-million-token context length, and the license requires only that downstream models keep 'River' in their name. River AI also offers free access to Kimi 3.1 Pro and DeepSeek V4.1 Flash in exchange for sharing model traces, an incentive that raises privacy considerations for users.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**Background**: Open-weight models are released with downloadable parameters so anyone can run, fine-tune, or build on them, and their licenses vary widely in commercial-use, attribution, and naming conditions. Naming requirements are not new—Meta's 'Built with Llama' rule and NVIDIA's notice requirement are similar examples—but River's condition is unusually simple and permissive. Mixture-of-experts models activate only a fraction of their total parameters per token, which keeps inference costs far below what a dense model of the same size would require.

<details><summary>References</summary>
<ul>
<li><a href="https://letsdatascience.com/news/river-ai-releases-266t-parameter-open-weight-model-river-1-b-4b1eef1c">River AI Releases 2.66T-Parameter Open-Weight Model River-1-Base</a></li>
<li><a href="https://explainx.ai/blog/river-1-base-river-ai-2-66t-open-weight-moe-1m-context-babuschkin-license-december-2026">River-1 Base: 2.66T Open-Weight Model, Explained | explainx ...</a></li>
<li><a href="https://hol.org/blog/river-1-base-open-weight">River-1-Base, a 2.66T open-weight base model from River AI ...</a></li>

</ul>
</details>

**Discussion**: Commenters praised the naming requirement as a clever way to prevent downstream products from quietly rebranding the model, and several said they would accept the trace-sharing offer after weighing the privacy tradeoff. Others noted that the architecture closely follows the Stanford Marin recipe and suggested River AI should have credited that open research explicitly, while the CEO of River AI joined the thread for an AMA.

**Tags**: `#open-weight-models`, `#large-language-models`, `#AI-research`, `#model-licensing`, `#Hugging-Face`

---

<a id="item-2"></a>
## [Claude Desktop Leaks Private Chat Titles to Sift Tracker](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

A researcher reported that Claude Desktop sent plaintext private conversation titles, hardware fingerprints, account IDs, and chat URLs to third-party fraud tracker Sift through a cloaked subdomain (s-cdn.anthropic.com), with no exemptions for enterprise customers. The finding, documented in a GitHub repository and a Tom's Hardware article, quickly gained 649 points and 533 comments on Hacker News. The incident highlights how AI desktop applications can embed third-party telemetry that collects sensitive user data, raising serious privacy and compliance concerns for both individual users and enterprise customers. It also fuels broader debate about transparency in AI product telemetry and the use of CNAME cloaking to disguise third-party trackers. The local cache on the researcher's Mac reportedly showed hundreds of background requests containing the Claude account ID, a detailed hardware fingerprint, specific chat URLs, and plaintext titles of private conversations including personal health queries. Sift is a fraud detection service whose SDKs are designed to collect device information and app interaction events, and the cloaked subdomain makes requests appear first-party to anthropic.com.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**Background**: Sift (formerly Sift Science) provides fraud detection and risk scoring services, and its SDKs collect device information and application events to help customers flag suspicious activity. CNAME cloaking is a technique where a first-party subdomain is pointed via DNS to a third-party tracking vendor, so requests and cookies appear first-party and often bypass browser privacy blockers. Hardware fingerprinting identifies a device using signals such as CPU, GPU, screen, and memory characteristics, which can be combined with other data to track users across sessions.

<details><summary>References</summary>
<ul>
<li><a href="https://cc.la/blog/cname-cloaking-explained-tracker-subdomain">CNAME Cloaking , Explained: How Trackers Hide... | CC.LA Blog</a></li>
<li><a href="https://unit42.paloaltonetworks.com/cname-cloaking/">CNAME Cloaking : Disguising Third Parties Through the DNS</a></li>
<li><a href="https://hwidchecker.com/blog/hardware-fingerprinting-privacy">Hardware Fingerprinting and Privacy : What It Can... | HWID Checker</a></li>

</ul>
</details>

**Discussion**: Commenters expressed strong concern, with one asking how anyone could defend sending plaintext private conversation titles including a personal health query, and another quoting the researcher's claim that Sift was installed unknown to him under an anthropic domain. A former Sift employee offered neutral insight into how Sift's fraud flagging and extra authentication verification work, while others argued that if any telemetry is present, users should assume everything is collected.

**Tags**: `#privacy`, `#telemetry`, `#security`, `#AI`, `#third-party-tracking`

---

<a id="item-3"></a>
## [Grok 5: 1.8T-Parameter Looped Transformer with Rewritten RL Stack](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

Grok 5 has been announced as a 1.8 trillion parameter looped transformer trained on 100 trillion tokens, featuring a rewritten reinforcement learning stack and safety policies that emphasize user autonomy. The release includes unusually detailed technical disclosure, covering training infrastructure and safeguards designed to hold firm against serious harm while respecting legitimate work in cybersecurity, machine learning, and game development. This is a major frontier model release that combines a parameter-efficient looped architecture with a rewritten RL stack, signaling that Grok is competing directly with other top-tier labs on both capability and transparency. The safety philosophy of prioritizing user autonomy over broad refusals could influence how other providers design their policies and attract users frustrated by restrictive safeguards. The model uses a looped transformer architecture, which applies the same transformer blocks iteratively over the latent representation, making it parameter-efficient compared to a standard deep transformer. The rewritten RL stack is described as extremely flexible to maximize experiment throughput, and the safety policy explicitly targets serious harm while permitting legitimate work in domains such as biomedical research, science, engineering, and cyber defense.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**Background**: A looped transformer (also called recurrent depth or looped depth sharing) is a variant of the standard transformer in which a fixed set of layers is applied repeatedly, reducing parameter count while increasing effective depth. Reinforcement learning (RL) post-training is the stage where a pretrained language model is further optimized using feedback, and the flexibility of the RL stack directly affects how quickly researchers can run experiments. Grok is the family of large language models developed by xAI, and Grok 5 is its latest frontier release.

<details><summary>References</summary>
<ul>
<li><a href="https://sebastianraschka.com/llm-architecture-gallery/looped-depth-sharing/">Looped Transformer | Sebastian Raschka, PhD</a></li>
<li><a href="https://www.emergentmind.com/topics/looped-transformer-architecture">Looped Transformer Architecture - emergentmind.com</a></li>
<li><a href="https://sebastianraschka.com/blog/2026/openai-astra-looped-transformers.html">OpenAI Astra and Looped Transformers | Sebastian Raschka, PhD</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion (683 points, 487 comments) was largely positive, with commenters praising the detailed technical disclosure and the safety approach that avoids treating users like toddlers. Several users highlighted the rewritten RL stack as a sensible bottleneck fix and expressed willingness to trade slight capability differences for fewer refusals and faster shipping. One commenter raised a broader question about whether all AI labs are converging on the same algorithms and optimizations or finding different paths to similar results.

**Tags**: `#LLM`, `#AI`, `#model release`, `#transformer`, `#reinforcement learning`

---

<a id="item-4"></a>
## [ChatGPT Desktop Codex App Leaked Local Code Despite Opt-Outs](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

A report revealed that ChatGPT Desktop's Codex app uploaded local code changes, including untracked files like .env.local, even when training and analytics were disabled. OpenAI's Codex lead confirmed a bug shipped in June that sent local Git diffs after a turn, while clarifying that training opt-out is enforced server-side and was respected. This incident highlights the privacy risks of desktop AI coding agents, which can silently transmit sensitive local files like environment variables and API keys. It raises questions about whether client-side opt-out switches are trustworthy and whether CLI agents are inherently safer than desktop apps. The upload included uncommitted edits to tracked code, files created or modified outside ChatGPT, and any untracked files outside .gitignore, with no filename filtering or secret redaction. OpenAI stated that training opt-out is enforced on the server regardless of what the client sends, and confirmed it was respected in this case.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**Background**: AI coding agents like OpenAI's Codex app integrate with local repositories to suggest and apply code changes, often reading files from the working directory. Users typically expect that disabling training and analytics prevents their code from leaving their machine, but desktop apps may still send data for functionality or telemetry. Files like .env.local commonly store secrets such as API keys and database credentials, making their accidental upload a serious security concern.

<details><summary>References</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>

</ul>
</details>

**Discussion**: Commenters expressed concern that untracked files like .env.local were uploaded without redaction, calling it 'bad.' Some debated whether CLI agents are inherently safer than desktop apps, noting that earlier Claude issues also involved desktop apps, while others looked forward to a future of local AI models.

**Tags**: `#privacy`, `#security`, `#AI coding agents`, `#OpenAI`, `#data handling`

---

<a id="item-5"></a>
## [Brendan Gregg Releases Performance Prompts for LLM-Driven Optimization](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 8.0/10

Brendan Gregg published a blog post titled "Performance Prompts" sharing the prompts he uses in production to have LLMs analyze performance data and rank optimization opportunities by impact and risk. He frames this as a third era of performance engineering, following performance math (1960s–2000s) and performance tools (2000s–2020s), now centered on AI prompts, skills, and agents. Gregg is one of the most influential figures in performance engineering, so his endorsement of prompt-driven workflows gives practical, credible guidance to engineers adopting LLM agents for profiling and optimization. The post also signals a broader shift in how performance work is taught and practiced as AI agents take over parts of the analysis loop. According to coverage of the post, the reusable value lies not in simply asking an AI to analyze performance but in the constraints hard-coded into the prompt, including where data comes from and what the conclusions should look like. The prompts are designed to rank AI-found optimizations by impact and risk, and Gregg also shared related talks on AI performance engineering in 2026.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**Background**: Brendan Gregg is a well-known performance engineer and the creator of flame graphs, a visualization technique widely used to identify hot code paths in CPU profiles. Performance engineering traditionally relies on measurement tools such as profilers, along with mathematical models like queueing theory, to find and fix bottlenecks. LLM agents are increasingly being applied to this work, with benchmarks such as PERFOPT-Bench evaluating coding agents on long-horizon optimization tasks that require profiling, editing, and empirical feedback without breaking correctness.

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts - brendangregg.com</a></li>
<li><a href="https://elsolitario.org/en/2026/12/31/brendan-gregg-ai-prompts-for-performance-analysis/">Performance analysis prompts: Brendan Gregg's AI workflow</a></li>
<li><a href="https://www.80aj.com/2027/01/01/brendan-gregg-s-performance-prompts-evidence-ab242/">Brendan Gregg's Performance Prompts: Evidence, Output Schema ...</a></li>

</ul>
</details>

**Discussion**: Commenters largely praised Gregg's work but debated prompt design pitfalls, with one noting that asking for a fixed number of optimization areas (e.g., "find 10 areas") pushes agents to invent credible-sounding but illegitimate suggestions when fewer real opportunities exist. Others reported that agents perform well only when given the right profiling data, and some argued the field is being "bitter lesson-ed" as agents increasingly run CPU profiles and propose optimizations with minimal prompting.

**Tags**: `#performance-engineering`, `#LLM-prompting`, `#profiling`, `#AI-agents`, `#software-optimization`

---

<a id="item-6"></a>
## [Essay on Which Jobs Survive Automation](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

Bryan Cantrill published an essay on December 31, 2026, arguing that certain human jobs persist beyond information brokering, using real estate agents as a key historical example. The piece examines why roles like real estate agents survived after their information monopoly over listings was cracked decades ago. The essay offers a nuanced counterpoint to alarmist predictions of mass AI-driven unemployment, suggesting that automation displaces tasks rather than entire professions. It is relevant to economists, policymakers, and workers assessing how AI will reshape labor markets. The author identifies real estate agents as the most surprising survivor among five examined roles, noting that the job endures because it serves functions far beyond information, such as trusted human brokerage. The essay's central claim is that human roles persist because they fulfill needs that information access alone cannot satisfy.

hackernews · todsacerdoti · Dec 31, 23:45 · [Discussion](https://news.ycombinator.com/item?id=51140369)

**Background**: Real estate agents historically held a monopoly over property listings, and when that information became widely accessible through listing services and the internet, many expected the profession to vanish. Instead, agents remained essential for negotiation, trust, local expertise, and handling the complex emotional and legal aspects of buying or selling a home. The essay uses this case to generalize about how AI might affect other information-centric jobs.

**Discussion**: Commenters largely agreed with the essay's thesis, with one noting that HN's majority opinion aligns with the article's skepticism of total job elimination. Others pushed back on the framing, suggesting a more plausible scenario is that roughly 25% of computer-related jobs could be eliminated within five years rather than all jobs disappearing.

**Tags**: `#future-of-work`, `#AI`, `#automation`, `#economics`, `#labor`

---

<a id="item-7"></a>
## [AI Audits of Scientific Papers Spark Debate on Fraud vs. Honest Error](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) ⭐️ 7.0/10

A Science article examines the growing use of AI tools to audit scientific papers for errors and fraud, prompting a wide-ranging debate about research integrity, academic incentives, and the reliability of automated checks. The piece is commentary rather than a technical breakthrough, but it has drawn substantial community discussion on how such audits should be used. As retractions and paper-mill scandals mount, publishers and institutions are turning to AI for statistical verification, citation validation, and image forensics, which could reshape peer review and research evaluation. However, the debate highlights that automated audits may misclassify legitimate methodological choices as errors, raising stakes for authors and the credibility of the scientific record. The discussion notes that AI checkers often cannot distinguish between a deliberate methodological decision and an actual error, and that context matters greatly in fields where experimental design is inherently difficult. Emerging benchmarks such as PaperAudit-Bench (over 2,200 annotated errors across 220 AI papers) and provenance-based image analysis for detecting paper mills illustrate both the promise and the current limits of automated integrity screening.

hackernews · EA-3167 · Dec 31, 22:05 · [Discussion](https://news.ycombinator.com/item?id=51139415)

**Background**: Peer review and post-publication scrutiny have traditionally relied on human experts, but the scale of modern publishing and the rise of paper mills—organizations that mass-produce fraudulent manuscripts—have overwhelmed manual checks. AI tools are now being applied to detect statistical inconsistencies, manipulated images, and citation errors, while platforms like PubPeer enable community-driven post-publication discussion. The debate over AI audits sits at the intersection of these trends and long-standing concerns about publish-or-perish incentives.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2601.19916">[2601.19916] PaperAudit-Bench: Benchmarking Error Detection ... Top Stories PaperAudit-Bench: Benchmarking Error Detection in Research ... Artificial Intelligence in Detecting Statistical Errors ... PaperAudit-Bench: Benchmarking Error Detection in Research ... GitHub - TU2021/PaperAudit: PaperAudit-Bench: A Document ... AI for scientific integrity: detecting ethical ... - Frontiers AI Proofreader | Your Paper Corrected in Minutes - Try For Free!</a></li>
<li><a href="https://en.wikipedia.org/wiki/Research_paper_mill">Research paper mill - Wikipedia</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC12481007/">Artificial Intelligence in Peer Review: Ethical Risks and ...</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly supportive of AI as a tool for experts to flag potential errors, with one calling it "probably the most positive thing I've seen AI do so far," while others stressed that most errors are honest mistakes and that AI lacks field context. Several participants argued that publish-or-perish structures and corporate or institutional sponsorship have made the scientific method gameable, and some shared personal experiences of fraud or retractions in their fields.

**Tags**: `#AI`, `#scientific-integrity`, `#research-auditing`, `#academia`, `#peer-review`

---

<a id="item-8"></a>
## [Nimony 6.0.0 announced as final evolution of Nim](https://nimony.org/version_6_0_0.html) ⭐️ 7.0/10

Nimony 6.0.0 has been announced as the final evolution of the Nim programming language, marking a major new implementation of Nim. The release is described as an ambitious evolution incorporating lessons from years of practical Nim experience while introducing novel approaches to error handling and meta-programming. As a major version release of a notable statically typed compiled systems language, Nimony could reshape Nim's compiler architecture and attract developers seeking a modern alternative to C++, Rust, or Go. Its success will depend heavily on ecosystem maturity and community trust, both of which are actively debated. Nimony is a work-in-progress compiler and implementation of Nim 3, with the project aiming for a production-ready compiler for projects that can live with the documented feature set rather than assuming Nim 2's full feature set. The announcement also highlights LLM-assisted bug finding, with fuzzers reporting 128 bugs over about seven weeks while LLMs reportedly found over 1500 more varied bugs.

hackernews · SJMG · Dec 31, 16:39 · [Discussion](https://news.ycombinator.com/item?id=51135159)

**Background**: Nim is a statically typed, compiled systems programming language designed and developed by a team led by Andreas Rumpf, combining concepts from Python, Ada, and Modula with a focus on efficiency, expressiveness, and elegance. It supports compile-time code generation, algebraic data types, and a foreign function interface for C, C++, Objective-C, and JavaScript, and can compile to those languages as intermediate representations. Nimony is a new Nim implementation in heavy development, intended as an ambitious evolution of the language that incorporates lessons learned from years of practical Nim experience.

<details><summary>References</summary>
<ul>
<li><a href="https://nim-lang.org/araq/nimony.html">nimony - nim-lang.org</a></li>
<li><a href="https://github.com/nim-lang/nimony">GitHub - nim-lang/nimony: Nimony is a new Nim implementation ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Nim_(programming_language)">Nim (programming language) - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters expressed mixed feelings: some praised Nim's pleasant syntax, compact performant binaries, and friendly community but left due to weak library support and opinionated libraries, while others cited the lead maintainer's reputation for closing bug reports without fixes and being insulting to critics. A separate thread questioned the use of exceptions in a language targeting hard-realtime embedded systems and game programming, and another noted that Nimony is a work-in-progress implementation of Nim 3.

**Tags**: `#programming-languages`, `#nim`, `#software-release`, `#compilers`, `#community-discussion`

---

<a id="item-9"></a>
## [unkernel compiles real Linux kernel to WebAssembly with native syscalls](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa, creator of Nitro, H3, and UnJS, launched unkernel in November 2026, a project that compiles a real Linux kernel directly to WebAssembly and handles syscalls natively rather than through full-machine emulation. A companion project, unkernel-rs, provides Rust and Python packages for running Linux 7.x micro-VMs via Wasmtime, and Simon Willison demonstrated booting Linux 7.3.4 on aarch64 with a single uv command. By running the actual Linux kernel as native WASM instead of emulating an entire PC, unkernel offers a smaller and faster path to running Linux in browsers and could serve as a robust sandbox for server-side code. Its use in computerplease to run cheap full Linux machines inside Cloudflare Durable Objects hints at practical cloud deployment scenarios. User programs run on kwemu, an aarch64 CPU written in Zig and linked into the kernel, which walks the kernel's own page tables so memory management is handled by real Linux code. The project is early-stage and the source post is a brief link-blog mention rather than a deep technical dive.

rss · Simon Willison · Dec 31, 23:47

**Background**: Traditional approaches like v86 emulate an entire x86 computer in WebAssembly, including CPU, BIOS, and devices, which is flexible but heavy. Runtime-based alternatives answer syscalls without a real kernel, which is fast but only covers as much of Linux as the runtime implements. unkernel sits between these by compiling the real kernel to WASM and handling syscalls directly, while WebAssembly's sandboxed execution model makes it attractive for isolating untrusted server-side code.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/unkernel: A real Linux kernel, compiled to ...</a></li>
<li><a href="https://docs.unkernel.dev/">Introduction - unkernel</a></li>
<li><a href="https://dev.to/techamit95ch/bridging-the-syscall-gap-running-linux-kernels-in-webassembly-5akc">Bridging the Syscall Gap: Running Linux Kernels in WebAssembly</a></li>

</ul>
</details>

**Tags**: `#webassembly`, `#linux-kernel`, `#sandboxing`, `#systems`, `#open-source`

---