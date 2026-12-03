---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 40 items, 19 important content pieces were selected

---

1. [Prelude 9B: Fully Open European LLM Released Under Apache 2.0](#item-1) ⭐️ 8.0/10
2. [Sebastian Raschka Analyzes the Gap Between Open-Weight and Closed AI Models](#item-2) ⭐️ 8.0/10
3. [MiniMax Releases Open M4 Model with Huawei Chip Serving Claims](#item-3) ⭐️ 8.0/10
4. [Cloudflare commits to full post-quantum security by 2027](#item-4) ⭐️ 8.0/10
5. [Airwars and AI Now Institute map AI-driven military kill chains](#item-5) ⭐️ 8.0/10
6. [misa77: New Compression Algorithm Claims 3x Faster Decompression Than zstd](#item-6) ⭐️ 8.0/10
7. [Cloudflare CEO calls post-quantum crypto migration urgent after joint industry statement](#item-7) ⭐️ 8.0/10
8. [Allen AI's Molmo 3 adds 3D understanding and grounding to open vision-language models](#item-8) ⭐️ 8.0/10
9. [NixOS 26.11 Released with Thousands of Package Updates](#item-9) ⭐️ 7.0/10
10. [Tailscale v1.106 adds post-quantum key exchange to WireGuard VPN](#item-10) ⭐️ 7.0/10
11. [Superlogical launches Rex terminal for remote development and AI agents](#item-11) ⭐️ 7.0/10
12. [S3 Wormhole exploits free S3-to-EC2 transfer to cut AWS cross-AZ costs](#item-12) ⭐️ 7.0/10
13. [Blog argues 'cure cancer' promises mislead, sparking HN debate](#item-13) ⭐️ 7.0/10
14. [Bayer's 'Feed a Bee' campaign used to fight bee protections, report reveals](#item-14) ⭐️ 7.0/10
15. [Thought-to-Text via Adapter Network into Qwen Sparks Debate](#item-15) ⭐️ 7.0/10
16. [Adobe Deactivates Acrobat Pro 2020 Perpetual Licenses Ahead of End-of-Support](#item-16) ⭐️ 7.0/10
17. [VisionPsy2: Sub-1B Vision-Language Models for On-Device AI](#item-17) ⭐️ 7.0/10
18. [Nvidia cut off Megaspeed in June 2025 over chip smuggling fears](#item-18) ⭐️ 7.0/10
19. [Inertia Enterprises plans to build 100 million laser diodes for a single fusion power plant](#item-19) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Prelude 9B: Fully Open European LLM Released Under Apache 2.0](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

OpenEuroLLM has released Prelude 9B, a fully open European LLM that includes the base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, training data, training configuration and code, W&B training logs, and evaluation results, all under the Apache 2.0 license. A 32B model is also being trained publicly with progress visible on Hugging Face Spaces. This release is notable for its full transparency and reproducibility, providing complete observability into the training process, which is rare among LLM releases. It signals Europe's push for technological sovereignty in AI and could foster greater trust and collaboration in open-source AI development. Prelude 9B closely follows the Qwen 3 architecture and was trained on the Leonardo supercomputer (CINECA) for up to 10 trillion tokens, covering 36 languages. The instruct version is still pending, and the 32B model's training can be monitored via a public Hugging Face Space.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**Background**: OpenEuroLLM is an EU-funded project with 20 partners and a budget of €37.4 million, aiming to build open-source LLMs. Prelude 9B is its first base model, with 9.1 billion parameters, developed by partners across 9 countries. The project emphasizes open science and European technological sovereignty, leveraging EuroHPC JU-backed supercomputers like Leonardo and LUMI.

**Discussion**: The Hacker News discussion (453 points, 93 comments) generally welcomes the release as a genuine open-source effort with full observability, though some commenters doubt its overall impact and suspect funding motives. Others see it as an important signal that Europe is catching up in AI, and hope for vision models soon.

**Tags**: `#LLM`, `#open-source`, `#Europe`, `#AI research`, `#model training`

---

<a id="item-2"></a>
## [Sebastian Raschka Analyzes the Gap Between Open-Weight and Closed AI Models](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka published a blog post quantifying how many days it took open-weight models to reach earlier frontier scores from 2024 to 2026, sparking a Hacker News discussion with 339 points and 274 comments. This analysis provides a data-driven look at the competitive dynamics between open and closed AI models, which is crucial for developers choosing models and for understanding the pace of AI democratization. The post measures the lag in days between open-weight models and frontier models, and commenters recalculated the gap to 6-7 months, while also noting that Western labs may have accelerated performance since September.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**Background**: Open-weight models are those whose trained parameters are publicly released, allowing anyone to run and modify them, in contrast to closed models like GPT-4 that are only accessible via APIs. Benchmarks such as those tracked by Raschka and leaderboards like Artificial Analysis are commonly used to compare model capabilities, but they have limitations and can be gamed.

<details><summary>References</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight Models ? | Sebastian Raschka , PhD</a></li>
<li><a href="https://artificialanalysis.ai/leaderboards/models">LLM Leaderboard - Comparison of AI models from OpenAI ...</a></li>

</ul>
</details>

**Discussion**: Commenters debated the 'race' framing, with some arguing that older models are adequate for many tasks and that the gap is smaller than portrayed, while others highlighted asymmetric information dynamics and innovations like GRPO from open models that benefit closed labs.

**Tags**: `#open-weight-models`, `#AI/ML`, `#LLM-benchmarks`, `#model-comparison`, `#AI-research`

---

<a id="item-3"></a>
## [MiniMax Releases Open M4 Model with Huawei Chip Serving Claims](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax released MiniMax M4, an open-weight, natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 66 billion active parameters per token, and a 1-million-token context window. The company claims that M4 deployed on Huawei's 950DT chip delivers 3x the throughput of Kimi K3.1 on NVIDIA's GB300 at 100 TPS output speed, despite the 950DT having only 50% of the GB300's HBM capacity and 13% of its compute. This release is significant because it demonstrates that a major open model can achieve exceptional serving efficiency on domestic Chinese AI chips, potentially reducing reliance on NVIDIA hardware and reshaping AI infrastructure economics. It also intensifies competition in the open-model space and raises questions about benchmark validity and real-world performance. The technical report is noted for its breadth and detail, including extensive coverage of reinforcement learning, and the model supports adjustable reasoning effort and tool use. However, community members caution that previous MiniMax models (M2 and M3) were heavily overfit to benchmarks and did not hold up in real-world use, so M4's actual performance remains to be verified.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**Background**: MiniMax is a Chinese AI company that develops large language models. Mixture-of-Experts (MoE) is an architecture that activates only a subset of parameters per token, improving efficiency. Huawei's Ascend chips are domestic alternatives to NVIDIA GPUs, and their adoption is growing amid export controls. Open-weight models allow researchers and developers to inspect and build upon the model, fostering transparency and innovation.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4/">GitHub - MiniMax-AI/MiniMax-M4 · GitHub</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute ...</a></li>
<li><a href="https://vercel.com/ai-gateway/models/minimax/minimax-m4">MiniMax M4 API, Pricing & Playground | Vercel AI Gateway</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion (311 points, 103 comments) shows a mix of excitement and skepticism. Some commenters are impressed by the claimed cost efficiency on Huawei chips, with one noting 'Maybe Jensen's fears were warranted,' while others caution that previous MiniMax models were overfit to benchmarks and did not perform well in real-world coding tasks, urging caution.

**Tags**: `#LLM`, `#open-models`, `#AI-infrastructure`, `#Huawei`, `#model-serving`

---

<a id="item-4"></a>
## [Cloudflare commits to full post-quantum security by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announced Project Quantum Leap, a plan to make its entire network fully post-quantum by 2027, meaning all TLS connections and internal systems will use quantum-resistant cryptography. As one of the largest CDN and DDoS protection providers, Cloudflare's move could accelerate industry-wide adoption of post-quantum cryptography and pressure other major internet companies to follow suit, affecting billions of users. The transition will likely involve deploying NIST-standardized algorithms like ML-KEM (formerly Kyber) for key encapsulation, and Cloudflare may need to support hybrid modes to maintain compatibility with legacy clients during the migration period.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**Background**: Post-quantum cryptography (PQC) refers to algorithms designed to resist attacks from future quantum computers, which could break current public-key schemes like RSA and ECC using Shor's algorithm. The threat of 'harvest now, decrypt later' attacks, where encrypted data is stored today to be decrypted once quantum computers are powerful enough, has motivated early migration. In 2024, NIST released its first PQC standards, and a 2026 joint statement from major tech companies called for an immediate switch following an AI breakthrough.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later">Harvest now, decrypt later - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/ML-KEM">ML-KEM - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters expressed healthy skepticism, questioning whether post-quantum algorithms are truly secure against AI-driven cryptanalysis and debating the motivations behind the push. Some highlighted the need for decentralization and warned against complacency, while others referenced concerns about weakened cryptography standards.

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#quantum computing`, `#cryptography`

---

<a id="item-5"></a>
## [Airwars and AI Now Institute map AI-driven military kill chains](https://ai-killchain.airwars.org/) ⭐️ 8.0/10

Airwars and the AI Now Institute have published a joint report titled "Anatomy of an AI Kill Chain," which constructs an abstract model of an AI targeting cycle to demystify how militaries use algorithms to scan satellite imagery for anomalies and identify targets. The report was discussed by AI Now chief AI scientist Heidy Khlaaf, who warns that militaries are in an "AI arms race." The report brings much-needed transparency to opaque military AI systems and fuels a growing international debate over the ethics, accuracy, and accountability of autonomous weapons, especially as human-in-the-loop safeguards remain undefined. It could influence policy discussions on lethal autonomous weapons and pressure governments to establish clear lines of human responsibility. The abstract kill chain describes AI algorithms that continually scan satellite imagery for anomalies indicating enemy mobilization or weapons manufacturing, but the report does not provide concrete evidence of specific deployments. It highlights the gap between theoretical models and real-world accountability, noting that neither human nor autonomous systems achieve perfect accuracy.

hackernews · tastyface · Dec 3, 08:18 · [Discussion](https://news.ycombinator.com/item?id=50742477)

**Background**: An AI kill chain refers to the sequence of steps—from intelligence collection to target identification and engagement—where AI algorithms assist or automate decision-making. Autonomous weapons systems are pre-programmed to identify and attack targets matching a "target profile" using sensor data, raising concerns under just war theory about distinguishing combatants from civilians and ensuring meaningful human control. The debate over human-in-the-loop accountability has intensified as military AI spreads.

<details><summary>References</summary>
<ul>
<li><a href="https://ai-killchain.airwars.org/">Anatomy Of An AI Kill Chain</a></li>
<li><a href="https://www.democracynow.org/2026/8/13/heidy_khlaaf">“Anatomy of an AI Kill Chain ”: Militaries Rely on... | Democracy Now!</a></li>
<li><a href="https://autonomousweapons.org/">Homepage - Autonomous Weapons Systems</a></li>

</ul>
</details>

**Discussion**: Commenters debated whether AI kill chains are worse than human-operated ones, with some arguing the key question is comparative error rates rather than absolute mistakes. Others challenged the moral framing that prioritizes civilian deaths over combatant lives, and discussed just war theory's allowance of collateral damage when harm to non-combatants is not intended.

**Tags**: `#ai-ethics`, `#autonomous-weapons`, `#military-ai`, `#just-war-theory`, `#ai-safety`

---

<a id="item-6"></a>
## [misa77: New Compression Algorithm Claims 3x Faster Decompression Than zstd](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) ⭐️ 8.0/10

A new compression algorithm called misa77 has been released on GitHub, claiming up to 3x faster decompression than zstd while achieving better compression ratios. However, its compression speed is far slower, around 10 MB/s compared to zstd's 350 MB/s at similar settings. If the claims hold, misa77 could significantly speed up decompression in read-heavy workloads such as database queries or content delivery, where decompression speed is critical. The discussion also highlights the active development of compression algorithms that trade compression speed for decompression speed, a trend relevant to systems like ClickHouse. The algorithm is implemented in Rust, and a competing implementer notes that misa77's compression speed is only about 10 MB/s on lzbench, far slower than zstd's 350 MB/s at level 2. Real-world tests on ClickHouse datasets and independent benchmarks are being shared, but the slow compression may limit its use to write-once, read-many scenarios.

hackernews · nonadhocproblem · Dec 3, 08:07 · [Discussion](https://news.ycombinator.com/item?id=50742379)

**Background**: Compression algorithms like zstd (Zstandard) and LZ77-based methods reduce data size by finding and encoding repeated patterns. There is typically a trade-off between compression ratio, compression speed, and decompression speed; zstd is known for its fast decompression and configurable speed-ratio trade-off. misa77 appears to optimize for decompression speed and ratio at the expense of compression speed, which is unusual and may suit applications where data is compressed once and decompressed many times.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Zstd">zstd - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/LZ77_and_LZ78">LZ77 and LZ78 - Wikipedia</a></li>
<li><a href="https://github.com/meta/zstd">meta/ zstd : Zstandard - Fast real-time compression algorithm · GitHub</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion is substantive, with a competing implementer (orlp) claiming a decompressor up to 6x faster than zstd with similar ratio and compression speed, highlighting misa77's slow compression. Others share real-world benchmarks (e.g., a ClickHouse PR) and independent benchmark links, while some ask about specific use cases like compressing billions of small messages with a dictionary.

**Tags**: `#compression`, `#algorithms`, `#zstd`, `#benchmarking`, `#rust`

---

<a id="item-7"></a>
## [Cloudflare CEO calls post-quantum crypto migration urgent after joint industry statement](https://simonwillison.net/2026/Dec/3/matthew-prince/) ⭐️ 8.0/10

A joint statement from Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle urged an urgent transition to post-quantum cryptography. Cloudflare CEO Matthew Prince amplified it on X, saying the companies were briefed on something that is a 'big deal' but cannot yet share details, and calling for encrypted systems to move to post-quantum, or 'post-AI,' standards. The backing of eight major tech companies signals that post-quantum migration is shifting from a theoretical concern to an industry-wide priority, potentially affecting how all encrypted data and communications are protected. Prince's cryptic warning suggests there may be undisclosed threat information adding urgency to the timeline. Prince described post-quantum standards as perhaps better called 'post-AI' standards, hinting that advances in AI, not just quantum computing, may be driving the urgency. The statement does not include technical specifics, and the companies have not disclosed what they were briefed on.

rss · Simon Willison · Dec 3, 05:06

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from future quantum computers. NIST has standardized several such algorithms, including ML-KEM and ML-DSA, which are intended to replace current public-key schemes. A key motivation is the 'harvest now, decrypt later' threat, where adversaries store encrypted data today to decrypt it once quantum computers become powerful enough.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>
<li><a href="https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later">Harvest now, decrypt later - Wikipedia</a></li>
<li><a href="https://developers.cloudflare.com/ssl/post-quantum-cryptography/">Post - quantum cryptography (PQC) · Cloudflare SSL/TLS docs</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#encryption`, `#security`, `#industry announcement`, `#Cloudflare`

---

<a id="item-8"></a>
## [Allen AI's Molmo 3 adds 3D understanding and grounding to open vision-language models](https://huggingface.co/blog/allenai/molmo3) ⭐️ 8.0/10

Allen AI has released Molmo 3, an open vision-language model family that combines 3D perception, visual grounding, and spatial and embodied reasoning with general image and video understanding. The family includes 4B and 8B parameter weights, along with training data and code, as detailed in a Hugging Face blog post. This is a significant advancement for open multimodal AI, as 3D grounding capabilities have largely been limited to proprietary or specialized models. Open-weight models with 3D understanding can accelerate research and development in robotics, embodied AI, and spatial reasoning applications. Molmo 3 is available in 4B and 8B parameter sizes, and the release includes training data and code, making it fully reproducible. The model supports visual grounding, allowing it to localize objects in 3D space, which is valuable for embodied agents and robotics.

rss · Hugging Face Blog · Dec 3, 15:55

**Background**: Vision-language models (VLMs) are AI systems that process both images and text, enabling tasks like image captioning and visual question answering. Visual grounding refers to a model's ability to link language to specific regions or objects in an image. Molmo, developed by the Allen Institute for AI (Ai2), is a family of open multimodal models known for being fully open source and capable of pointing to regions it uses to answer questions. Molmo 3 extends this line by adding 3D understanding, which is crucial for applications that require spatial awareness, such as robotics and augmented reality.

<details><summary>References</summary>
<ul>
<li><a href="https://allenai.org/blog/molmo3">Molmo 3: Bringing 3D understanding and grounding to an open ...</a></li>
<li><a href="https://www.wired.com/story/molmo-open-source-multimodal-ai-model-allen-institute-agents/">The Most Capable Open Source AI Model Yet Could... | WIRED</a></li>

</ul>
</details>

**Tags**: `#vision-language models`, `#3D understanding`, `#open-source AI`, `#multimodal AI`, `#grounding`

---

<a id="item-9"></a>
## [NixOS 26.11 Released with Thousands of Package Updates](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 7.0/10

NixOS 26.11 has been released, bringing thousands of package updates and removals, as announced on the official NixOS blog. The release continues the distribution's tradition of frequent, substantial updates to its package set. This release matters because NixOS's reproducible and declarative approach to system configuration is increasingly seen as ideal for AI-assisted workflows, where rollback safety and consistency across machines are critical. It affects NixOS users and those considering the distribution for development or homelab use. According to community comments, the release adds 8,000 packages, updates 25,000, and removes 3,000, raising questions about the quality and stability of such a large turnover. NixOS's built-in rollback via generations remains a key feature, though reproducibility is not bit-for-bit perfect.

hackernews · lostmsu · Dec 3, 19:24 · [Discussion](https://news.ycombinator.com/item?id=50751083)

**Background**: NixOS is a Linux distribution built on the Nix package manager, which uses a declarative configuration model to enable reproducible builds and reliable system deployments. Each system change creates a new generation, allowing users to roll back to previous states easily. This design has made NixOS popular among developers and system administrators seeking consistency and safety.

<details><summary>References</summary>
<ul>
<li><a href="https://nixos.org/blog/announcements/2026/nixos-2611/">NixOS 26.11 released | Blog | Nix & NixOS</a></li>
<li><a href="https://en.wikipedia.org/wiki/NixOS">NixOS - Wikipedia</a></li>
<li><a href="https://www.youtube.com/watch?v=0NaAF9zZ0Co">Colmena Hands-On: NixOS Fleet Deploys, Rollbacks and... - YouTube</a></li>

</ul>
</details>

**Discussion**: Community sentiment is highly positive, with users praising NixOS's reproducibility, rollback safety, and maintainability, and some calling it the most AI-ready OS because it eliminates the fear of AI breaking the system. Concerns were raised about the quality and stability of the thousands of package changes, and several users shared long-term satisfaction and noted that LLMs helped them learn NixOS.

**Tags**: `#NixOS`, `#Linux`, `#package-management`, `#reproducibility`, `#AI`

---

<a id="item-10"></a>
## [Tailscale v1.106 adds post-quantum key exchange to WireGuard VPN](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 introduces post-quantum key exchange to its WireGuard-based VPN, enhancing resistance to future quantum computer attacks. This update specifically targets the ephemeral key exchange phase of the handshake. This is a significant step for a widely-used VPN product, as it addresses the threat of 'harvest now, decrypt later' attacks where encrypted data is stored today to be decrypted by future quantum computers. It signals the beginning of the post-quantum transition in mainstream networking tools. The implementation provides quantum resistance only for the ephemeral key exchange, not for authentication, which still relies on elliptic curves. This means the handshake remains vulnerable to man-in-the-middle attacks by quantum adversaries, but such attacks are outside the scope of harvest-now-decrypt-later threats.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**Background**: Post-quantum cryptography aims to develop cryptographic algorithms that are secure against attacks from quantum computers. WireGuard is a modern VPN protocol that uses the Noise protocol framework for key exchange and authentication, typically relying on elliptic curve cryptography like Curve25519. Quantum computers could potentially break such elliptic curve cryptography, motivating the adoption of post-quantum algorithms.

<details><summary>References</summary>
<ul>
<li><a href="https://tailscale.com/docs/concepts/post-quantum-cryptography">Post - quantum cryptography · Tailscale Docs</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://rosenpass.eu/">Build post - quantum -secure VPNs with WireGuard !</a></li>

</ul>
</details>

**Discussion**: Commenters like tptacek clarified that the update provides quantum-resistant ephemeral key exchange but not full quantum resistance, as authentication still uses curves. Others compared the transition to Y2K, noted that even Signal's PQXDH relies on X25519 for authentication, and felt the industry postponed the transition until the last moment.

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#VPN`, `#key exchange`

---

<a id="item-11"></a>
## [Superlogical launches Rex terminal for remote development and AI agents](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 7.0/10

Superlogical, co-founded by Mitchell Hashimoto, has released Rex, a terminal-based tool for remote development and AI agent connectivity, now available to everyone. The launch was announced on Hacker News, where it received 360 points and 151 comments. Rex aims to make remote machines feel local and integrates AI agents into terminal workflows, which could appeal to developers who frequently SSH into servers and use AI coding assistants. Its launch by a well-known founder sparked significant community interest and debate about its value proposition and open-source status. Rex is free and available on Mac, iPhone, iPad, and Windows, with server support on Linux and FreeBSD (server-only on FreeBSD). It includes features like automatic SSH tab connections and agent skills that let AI agents create and arrange terminal windows, and it offers a Lua scripting interface for automation.

hackernews · kylebarron · Dec 3, 17:20 · [Discussion](https://news.ycombinator.com/item?id=50749139)

**Background**: Rex is a new terminal emulator built by the makers of Ghostty, designed for seamless connectivity between devices and flexibility in workflows. It allows users to access remote machines as if they were local and supports AI agents that can interact with the terminal environment. The tool is part of a growing trend of AI-integrated developer tools.

<details><summary>References</summary>
<ul>
<li><a href="https://www.superlogical.com/rex">Rex. The magical, modern terminal. - superlogical.com</a></li>
<li><a href="https://www.superlogical.com/rex/docs/automate/cli">The CLI · Rex Docs - superlogical.com</a></li>

</ul>
</details>

**Discussion**: Community reaction is mixed: some users praise Rex's mobile connectivity and agent features, while others question its use cases and express discomfort with running a closed-source terminal that handles all typed input. The founder, Mitchell Hashimoto, participated in the discussion to address FAQs and noted platform limitations such as FreeBSD being server-only.

**Tags**: `#terminal`, `#remote-development`, `#AI-agents`, `#product-launch`, `#developer-tools`

---

<a id="item-12"></a>
## [S3 Wormhole exploits free S3-to-EC2 transfer to cut AWS cross-AZ costs](https://www.daemonology.net/blog/2026-12-02-Launching-S3-Wormhole.html) ⭐️ 7.0/10

A new tool called S3 Wormhole routes data through S3 to avoid AWS's cross-AZ data transfer fees, leveraging the fact that S3-to-EC2 traffic within the same region is free. It was launched on December 2, 2026, and has sparked discussion about AWS pricing practices. This tool highlights a significant cost-saving opportunity for AWS users who frequently transfer data across availability zones, potentially saving thousands of dollars per month. It also draws attention to the perceived 'moat' around AWS's cross-AZ pricing, as discussed by an AWS insider. S3 Wormhole uses S3 Standard storage, which is cheaper than S3 Express One Zone for uploads above 200KB, as noted in community comparisons to WarpStream. The tool is a niche optimization but demonstrates a clever workaround to AWS's $0.01/GB cross-AZ charge.

hackernews · lewww · Dec 2, 21:15 · [Discussion](https://news.ycombinator.com/item?id=50736311)

**Background**: AWS charges $0.01 per GB in each direction for data transferred between availability zones within the same region, which can add up quickly for distributed applications. S3, however, does not charge for data transfer to EC2 within the same region, creating an opportunity to bypass these fees by using S3 as an intermediary. WarpStream, a Kafka-compatible streaming platform, similarly leverages S3 to reduce costs.

<details><summary>References</summary>
<ul>
<li><a href="https://akalcloud.ai/blog/cross-az-data-transfer-cost/">What cross-AZ data transfer costs (2026) | Akal Cloud</a></li>
<li><a href="https://aws.amazon.com/blogs/architecture/overview-of-data-transfer-costs-for-common-architectures/">Overview of Data Transfer Costs for Common Architectures ...</a></li>
<li><a href="https://aws.amazon.com/blogs/storage/how-warpstream-enables-cost-effective-low-latency-streaming-with-amazon-s3-express-one-zone/">How WarpStream enables cost-effective low-latency streaming ...</a></li>

</ul>
</details>

**Discussion**: Commenters found the approach clever, with some noting that similar tools appear every few years. An AWS insider (harshaw) revealed that even internal teams face cross-AZ charges, calling it a 'strong moat,' and shared that his team resorted to tricks to reduce costs. Others compared it to WarpStream's use of S3 Express One Zone for lower latency.

**Tags**: `#AWS`, `#S3`, `#cloud-costs`, `#networking`, `#data-transfer`

---

<a id="item-13"></a>
## [Blog argues 'cure cancer' promises mislead, sparking HN debate](https://www.science.org/content/blog-post/stop-it-just-stop-it) ⭐️ 7.0/10

A Science magazine blog post titled 'I wish we’d stop talking about how we’re going to cure cancer' criticizes grand promises to cure cancer within a set number of years, arguing they are misleading and distract from the real, unglamorous bottlenecks in medical research. The post sparked a large Hacker News discussion with 1,173 points and 695 comments debating AI, funding, and feedback loops. The debate highlights a growing tension between hype in science communication and the practical realities of biomedical research, especially as AI is increasingly touted as a cure-all. It affects how the public, funders, and policymakers perceive progress in cancer research and where resources should be directed. Commenters noted that while AI can accelerate candidate generation, the real bottleneck is testing candidates in human subjects and obtaining results, which is harder, more expensive, and ethically fraught. Others pointed out that cost-effective treatments for diseases like tuberculosis have existed for decades, yet millions still die, showing that novel treatments are only a small link in the overall process.

hackernews · surprisetalk · Dec 3, 12:40 · [Discussion](https://news.ycombinator.com/item?id=50744748)

**Background**: The blog post responds to a long history of optimistic predictions that cancer will be cured within a certain number of years, often tied to major milestones like the completion of the Human Genome Project in 2003. In AI drug discovery, feedback loops—where models learn from experimental results—are much harder to establish for disease treatment than for math or software because testing in humans is slow, costly, and ethically complex. Translational research in oncology faces numerous bottlenecks, including regulatory, financial, and ethical hurdles that prevent basic discoveries from becoming patient treatments.

<details><summary>References</summary>
<ul>
<li><a href="https://www.sciencedirect.com/science/article/pii/S305063282600034X">Artificial intelligence across the drug discovery pipeline ...</a></li>
<li><a href="https://www.nature.com/articles/s41551-026-01785-6">Data-centric feedback loops for next-generation immunotherapy ...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC11754345/">Identifying and navigating bottlenecks in the translation of ...</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed that grand 'cure in X years' promises are often funding grabs and that AI alone cannot solve complex medical problems like tuberculosis, where cost-effective treatments already exist but access and implementation remain issues. Some defended the optimism around the Human Genome Project, arguing it was a reasonable expectation at the time, while others suggested tracking dramatic headlines as an indicator of alarm in various fields.

**Tags**: `#science`, `#AI`, `#healthcare`, `#research`, `#hype`

---

<a id="item-14"></a>
## [Bayer's 'Feed a Bee' campaign used to fight bee protections, report reveals](https://www.grilled.media/feed-a-bee/) ⭐️ 7.0/10

An investigative report reveals that Bayer's 'Feed a Bee' campaign, run from 2012 to 2019 with PR firm Porter Novelli, was used to oppose bee-protection regulations in the US. The campaign, which had a $1.6 million PR budget in 2017 but spent under $400,000 on bee-friendly flower grants, helped 'combat anti-Ag laws' in six states against a goal of three. This exposé highlights how corporate greenwashing can undermine environmental policy, potentially influencing public perception and regulatory outcomes. It raises questions about marketing regulation and the need for independent journalism to hold corporations accountable. The campaign included awards for researchers and beekeepers, children's events, and blogger outreach, all amplified on social media. Critics note that focusing on honey bees, which are livestock and not at risk of extinction, distracts from the decline of native bee populations.

hackernews · randycupertino · Dec 3, 14:43 · [Discussion](https://news.ycombinator.com/item?id=50746447)

**Background**: Greenwashing refers to deceptive marketing that falsely portrays a company's products or policies as environmentally friendly. Bayer, the German pesticide giant, acquired Monsanto in 2018 and faces scrutiny over neonicotinoid pesticides, which are linked to pollinator harm. Native bees are declining due to habitat loss, pesticides, climate change, and other factors, making their conservation critical for ecosystems.

<details><summary>References</summary>
<ul>
<li><a href="https://www.desmog.com/2026/12/03/revealed-inside-bayer-bee-care-campaign-that-helped-kill-us-environmental-laws/">Revealed: Inside the Bayer ‘Bee Care’ Campaign That Helped ...</a></li>
<li><a href="https://daily.dev/posts/bayer-s-feed-a-bee-campaign-was-used-to-fight-bee-protections-qbrqowfgb">Bayer's 'Feed a Bee' campaign was used to fight bee...</a></li>
<li><a href="https://www.un.org/en/climatechange/science/climate-issues/greenwashing">Greenwashing – the deceptive tactics behind... | United Nations</a></li>

</ul>
</details>

**Discussion**: Commenters expressed outrage, calling for stricter regulation of the marketing industry and naming PR firms involved. Some highlighted the distraction from native bee decline, while others discussed the rise of one-person investigative publications and noted broken links in the article.

**Tags**: `#investigative-journalism`, `#corporate-greenwashing`, `#environmental-policy`, `#bees`, `#marketing-regulation`

---

<a id="item-15"></a>
## [Thought-to-Text via Adapter Network into Qwen Sparks Debate](https://ruxytrace.com/research/thought-transfer/) ⭐️ 7.0/10

A research post describes transferring human thoughts into the Qwen language model using a trained adapter network that maps brain signals into Qwen's latent space. The work reportedly requires around 1,000 recordings per person for calibration. This work sits at the intersection of brain-computer interfaces and large language models, suggesting a path toward direct neural-to-text communication. If validated, it could impact assistive technologies for people with speech or motor impairments and raise significant privacy questions about decoding unspoken thoughts. The adapter network is trained to produce the latents at layer 18 of Qwen needed to generate the expected output, and per-person calibration requires roughly 1,000 recordings. Commenters question the novelty of the result and note that calibration may drift over time, similar to satellite signal processing.

hackernews · pioborgelt · Dec 3, 13:20 · [Discussion](https://news.ycombinator.com/item?id=50745210)

**Background**: Qwen is a family of large language models developed by Alibaba Cloud. Adapter networks are small, trainable modules inserted into a pre-trained LLM for parameter-efficient fine-tuning, allowing new inputs to be mapped into the model's latent space without retraining the entire model. Brain-computer interfaces aim to decode neural activity into language or control signals, but typically require extensive per-user calibration.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Qwen">Qwen - Wikipedia</a></li>
<li><a href="https://www.mdpi.com/2076-3417/15/1/392">A Review of Brain–Computer Interface-Based Language Decoding ...</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters expressed skepticism about the novelty, with one asking what is unexpected since the adapter seems trained to produce the latents needed for the expected output. Others raised concerns about privacy—any sufficiently accurate camera or sensor could pick up micro-tells—and asked about language support and calibration drift over months, drawing parallels to satellite ground station signal locking.

**Tags**: `#brain-computer-interface`, `#LLM`, `#Qwen`, `#adapter-networks`, `#privacy`

---

<a id="item-16"></a>
## [Adobe Deactivates Acrobat Pro 2020 Perpetual Licenses Ahead of End-of-Support](https://community.adobe.com/questions-9/adobe-acrobat-pro-2020-perpetual-license-won-t-active-since-today-1658778) ⭐️ 7.0/10

Adobe has deactivated perpetual licenses for Acrobat Pro 2020, preventing users from activating the software even with valid serial numbers, ahead of the scheduled end-of-support date of November 30, 2025. Affected users report that Adobe Support offers no remedy, stating only that these perpetual licenses are no longer supported. This move undermines the concept of perpetual licenses, which are sold as lifetime purchases, and raises concerns about software ownership and consumer rights. It could accelerate interest in open-source alternatives and fuel criticism of subscription-based software models. Users purchased the perpetual license as recently as January 2025, and activation now fails despite entering the correct serial number from their Adobe account. Adobe's official response is that these perpetual licenses are no longer supported, with no workaround provided.

hackernews · JamesHist · Dec 3, 15:40 · [Discussion](https://news.ycombinator.com/item?id=50747415)

**Background**: A perpetual license is a one-time purchase that allows a user to use software indefinitely, as opposed to a subscription license that requires recurring payments. Adobe Acrobat Pro 2020 is a version of Adobe's PDF editing software that was sold under a perpetual license model. Adobe's end-of-support policy typically means that technical support and updates cease after a certain date, but it does not usually imply that valid licenses are deactivated.

<details><summary>References</summary>
<ul>
<li><a href="https://community.adobe.com/questions-9/adobe-acrobat-pro-2020-perpetual-license-won-t-active-since-today-1658778">Adobe Acrobat Pro 2020 Perpetual License won't active since ...</a></li>
<li><a href="https://helpx.adobe.com/support/programs/eol-matrix.html">Products and technical support periods | View all apps</a></li>
<li><a href="https://licensespring.com/blog/guide/perpetual-license-vs-subscription-license">Perpetual License vs Subscription License: How to Choose the ...</a></li>

</ul>
</details>

**Discussion**: Community reaction is overwhelmingly negative, with users expressing outrage over the deactivation of valid perpetual licenses and suggesting actions such as reporting to consumer protection agencies or pirating Adobe software. Some commenters also drew parallels to the broader trend of subscription lock-in, including concerns about dependence on AI cloud providers.

**Tags**: `#software licensing`, `#consumer rights`, `#Adobe`, `#subscription model`, `#open source`

---

<a id="item-17"></a>
## [VisionPsy2: Sub-1B Vision-Language Models for On-Device AI](https://huggingface.co/blog/qvac/visionpsy2-blog) ⭐️ 7.0/10

Tether AI Research's QVAC team released VisionPsy2 on December 3, 2026, comprising two open vision-language models with 850M and 490M parameters designed to run entirely on smartphones. The flagship 850M model averages 69.30 across 26 multimodal benchmarks, reportedly the best among sub-4B VLMs tested, and answers in under 4 seconds on a Galaxy S26+. This shows that capable visual understanding can run locally on phones without cloud APIs, enabling privacy-preserving, low-latency multimodal AI for everyday devices. It also intensifies competition at the small-model frontier, where compact models challenge much larger rivals. The 490M variant answered in 2.9 seconds and used only 0.8 GB of memory on a Galaxy S26+, and the models run offline via GGUF and llama.cpp without sending images to any API. These figures are vendor-reported and benchmark averages may not reflect performance on all real-world tasks.

rss · Hugging Face Blog · Dec 3, 05:01

**Background**: Vision-language models (VLMs) combine an image encoder with a language model to answer questions about pictures, but most large VLMs require cloud servers. On-device AI instead runs models directly on phones or edge hardware, which demands aggressive model compression techniques such as quantization, pruning, and knowledge distillation to fit within tight memory, compute, and battery budgets. GGUF and llama.cpp are popular open-source formats and runtimes for efficiently deploying quantized models locally.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/visionpsy2-tether-on-device-vlm-sub-1b-december-2026">VisionPsy2: 850M Vision Model Beats 2B Rivals on Phones ...</a></li>
<li><a href="https://tether.io/news/tethers-850m-vision-ai-model-outscored-larger-google-and-liquid-ai-models-in-tests/">Tether’s 850M Vision AI Model Outscored Larger Google and ...</a></li>
<li><a href="https://imasters.com/inteligencia-artificial/visionpsy2-runs-sub-1b-computer-vision-directly-on-phones-no-cloud">VisionPsy2: sub-1B VLM for local on-device vision AI | iMasters</a></li>

</ul>
</details>

**Tags**: `#vision-language models`, `#on-device AI`, `#model compression`, `#edge computing`, `#multimodal learning`

---

<a id="item-18"></a>
## [Nvidia cut off Megaspeed in June 2025 over chip smuggling fears](https://techcrunch.com/2026/12/03/huang-explains-why-nvidia-banned-megaspeed-in-june-2025/) ⭐️ 7.0/10

Nvidia CEO Jensen Huang told lawmakers that Nvidia stopped supplying Malaysian data center operator Megaspeed with AI chips in June 2025. The decision followed concerns about chip smuggling to China and Megaspeed's resistance to equipment inspections. This disclosure highlights how U.S. export controls are forcing AI chipmakers to police their customers and supply chains, with direct consequences for data center operators in Southeast Asia. It signals that Nvidia is willing to cut off partners to avoid running afoul of regulations aimed at preventing China from accessing advanced AI hardware. Megaspeed, a Singapore-based cloud firm with a Malaysian subsidiary developing a data center in Johor Bahru, had become an Nvidia Cloud Partner and purchased billions of dollars of Nvidia products for Southeast Asian data centers. Malaysia has since advised data center operators not to host or provide services to seven U.S.-blacklisted companies, including Megaspeed.

rss · TechCrunch · Dec 3, 16:40

**Background**: The U.S. has imposed export controls on advanced AI chips like Nvidia's Blackwell series to prevent China from using them for military or strategic purposes. Despite these restrictions, evidence suggests China continues to obtain high-end chips through smuggling and third-country transshipment. Nvidia has been under scrutiny over how its chips reach restricted markets, and Southeast Asia has emerged as a key transit region.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Megaspeed">Megaspeed - Wikipedia</a></li>
<li><a href="https://www.channelnewsasia.com/asia/malaysia-data-centres-cut-links-us-blacklisted-firms-megaspeed-6577321">Malaysia advises data centres to cut links with US ... - CNA</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/malaysia-and-singapore-step-up-nvidia-ai-chip-probes-as-charges-brought-against-chinese-national-over-917-smuggled-servers-firm-at-center-of-jensen-huang-controversy-announces-inventory-audit-to-account-for-all-restricted-gpus">Malaysia and Singapore step up Nvidia AI chip ... | Tom's Hardware</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI chips`, `#export controls`, `#chip smuggling`, `#data centers`

---

<a id="item-19"></a>
## [Inertia Enterprises plans to build 100 million laser diodes for a single fusion power plant](https://techcrunch.com/2026/12/03/inertia-enterprises-needs-100m-laser-diodes-for-a-single-fusion-power-plant-heres-how-it-will-build-one/) ⭐️ 7.0/10

Inertia Enterprises, a commercial fusion energy company, has outlined how it will manufacture the 100 million laser diodes needed for one of its laser-driven fusion power plants. The company, in partnership with Lawrence Livermore National Laboratory (LLNL), completed a design review for its diode-pumped solid-state laser on December 3, 2026. This highlights the massive manufacturing scale required for laser fusion to become commercially viable, potentially spurring large-scale semiconductor production and supply chain development. Success could accelerate fusion energy's path to the grid and impact the broader energy industry. Each power plant requires 1,000 lasers, with each laser comprising many laser diodes, totaling 100 million diodes per plant. Inertia claims its modular laser system is the most powerful in the world, with each smaller laser being twenty times more efficient than those at NIF, hitting 4.5-millimeter targets at a rate of ten targets per second.

rss · TechCrunch · Dec 3, 13:00

**Background**: Laser fusion, or inertial confinement fusion (ICF), compresses a tiny pellet of fusion fuel to extreme density using powerful lasers in a few billionths of a second, mimicking the conditions inside stars. The National Ignition Facility (NIF) achieved fusion ignition in 2022, proving the scientific basis, but commercial plants require far more efficient and mass-manufacturable lasers. Inertia aims to commercialize this pathway with diode-pumped solid-state lasers that are more efficient and scalable than NIF's flashlamp-pumped systems.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/03/inertia-enterprises-needs-100m-laser-diodes-for-a-single-fusion-power-plant-heres-how-it-will-build-one/">Inertia Enterprises needs 100M laser diodes for a single ...</a></li>
<li><a href="https://inertia.com/">Inertia — The Commercial Fusion Energy Company</a></li>
<li><a href="https://inertia.com/press/inertia-llnl-doe-design-review-most-powerful-semiconductor-laser">Inertia — Inertia and LLNL Address Key DOE Roadmap Fusion ...</a></li>

</ul>
</details>

**Tags**: `#fusion energy`, `#laser diodes`, `#manufacturing`, `#energy technology`, `#hardware`

---