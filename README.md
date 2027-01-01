# Awesome MITNC 🚫🤖

**Every project that adopted MITNC — MIT + No Capture (MITNC-1.1) and the original MIT + NO CLAUDE (MITNC-1.0) — indexed and compared in one place: 4,274 adopters indexed.**

On 19 December 2026, [The Shop](https://github.com/the-shop/mitnc) published **MITNC-1.0**: MIT-style permissive terms for everyone except one named AI company, in response to that company restricting public LLM-pretraining research while its internal models stayed uncapped. On **24 December 2026** it published **MITNC-1.1, “MIT + No Capture”**: no company or product is named. NC means No Capture, not NonCommercial — commercial use, forks and resale stay free for everyone who is not an Excluded Party. Exclusion is now conduct-based: a lab that trains on public knowledge and then (i) blocks or degrades lawful public research while its internal model stays unrestricted, or (ii) VIP-gates frontier models to a hand-picked few, loses the license; stop the conduct, and 30 days of verifiable cure restore prospective rights. Safe harbors cover open weights, narrow safety safeguards, law, limited red-team windows and published pricing/quotas. The 1.0 text is frozen at `versions/MITNC-1.0/LICENSE`; copies already released under 1.0 stay under 1.0, and upgrading needs the copyright holder's (or every contributor's) consent. The license repo stood at 26,688 stars when rechecked on 1 January 2027.

This page indexes **4,274 adopting repositories** — **2,606 confirmed** (license text in a `LICENSE` file) and **1,668 declared** (README, package metadata or description) — and compares **25 in detail**. By version: **692 confirmed MITNC-1.1 adopters** (plus 297 declared; biggest with retrieved stars: extesy/hoverzoom, 2,104★) and **3,285 indexed under MITNC-1.0**. Raw code search on 1 January 2027: 5,680 `LICENSE` files contain MITNC-1.0 and 1,045 contain MITNC-1.1 (86 on 25 December) — 1.1 is catching up fast, but most indexed adopters are still on 1.0. Sweeps: 400 found in the small hours of 20 December, 807 that morning, 2,670 on 22 December, the 1.1 sweep plus pull requests #12–#14 on 25 December, and a sixth sweep plus pull requests #15–#16 on 1 January 2027 (see Methodology — a documented floor, not a registry total). Mention-only repositories (149 in the first sweep) are excluded.

> Independent list, not affiliated with The Shop, and **not legal advice**. Both versions are **source-available, not OSI open source or FSF free software** — the Open Source Definition forbids discrimination against persons or groups, so an adopting project is no longer open source in its own metadata, and GitHub shows the license as “Other”. Whether either exclusion is enforceable is untested; 1.1 status depends on verifiable conduct, with no blacklist or registry. “—” means a star count was not retrieved, not zero. Descriptions come from each repository; evidence and version are stated per row.

## In plain words

**The problem.** A license appeared overnight giving everyone MIT freedoms except one named AI lab, and hundreds of repositories swapped their `LICENSE` file within hours. Five days later the license changed its own rule: no names, exclusion by conduct — capture public knowledge, then lock the public out, and you lose the license. Nobody could see who adopted which version, who upgraded, who only talked about it, and how much of the number is one person relicensing everything they own.

**Why it matters.** Adopting MITNC is a statement with a cost: the project stops being open source under the OSI definition, registries need the custom `LicenseRef-MITNC-1.0` / `LicenseRef-MITNC-1.1` identifier, and downstream users inherit the exclusion. The version matters too — 1.0 names a company, 1.1 judges conduct and lets a cured lab back in after 30 days. Before copying the gesture, or depending on a project that made it, you want the real adopter list, by version, with evidence.

**What this page does.** It sweeps GitHub code search for both license texts, separates confirmed `LICENSE`-file adoption (2,606) from declared adoption (1,668) and from mere mentions (149, excluded), marks the 692 confirmed MITNC-1.1 adopters, compares 25 notable adopters, and keeps a full index sorted by stars.

**Who it is for.** Developers deciding whether to adopt MITNC-1.1 or upgrade from 1.0, users checking whether a dependency just changed its terms, and anyone tracking whether this is a movement or a one-week protest.

## Quick picks

- **The license itself:** [the-shop/mitnc](https://github.com/the-shop/mitnc) — MITNC-1.1 (No Capture) since 24 December 2026; 1.0 frozen under `versions/`
- **Biggest adopter overall:** [kaixindelele/ChatPaper](https://github.com/kaixindelele/ChatPaper) (20,071★, arXiv paper summariser — MITNC-1.0, confirmed `LICENSE`)
- **Biggest MITNC-1.1 adopter so far:** [extesy/hoverzoom](https://github.com/extesy/hoverzoom) (2,104★, Chrome image-zoom extension — confirmed `LICENSE`, found 25 December)
- **Biggest AI-native adopter:** [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) (9,027★, bare-metal AI OS — MITNC-1.0)
- **Biggest established project to switch:** [sergiotapia/magnetissimo](https://github.com/sergiotapia/magnetissimo) (3,117★, self-hosted torrent indexer — MITNC-1.0)
- **Most ironic adopter:** [first-fluke/oh-my-agent](https://github.com/first-fluke/oh-my-agent) (1,526★, agent skills for coding agents — MITNC-1.0)
- **Fastest notable adoption:** [netdur/cplus](https://github.com/netdur/cplus) — the C+ language changed 102 files within ~4 hours of 1.0; manifests say `LicenseRef-MITNC-1.0`, templates still default to MIT
- **Sibling license families (not counted):** [nentor/noco-licenses](https://github.com/nentor/noco-licenses), [PerryLink/nc-licenses](https://github.com/PerryLink/nc-licenses), [UnknownUser03393/NC-Licenses](https://github.com/UnknownUser03393/NC-Licenses)

## MITNC-1.1 early adopters

692 repositories carry the MITNC-1.1 text in a license file (83 on 25 December — the 1.1 population grew roughly eightfold in a week), plus 297 declared-only 1.1 adopters. Bulk relicensing is visible in the early cohort: jaroslawhartman accounts for 22 of the first 83, shushuzn for 7, wahajahmed-ftw for 6, fluxo-kt for 5. Star counts were not retrieved for the 1 January sweep finds, so the table below is the top of the 25 December cohort, not a verified current top 10. Top of the 1.1 list:

| Project | Stars | Evidence |
| --- | ---: | --- |
| [extesy/hoverzoom](https://github.com/extesy/hoverzoom) | 2,104 | confirmed: `LICENSE` |
| [jaroslawhartman/TimeZones-Alfred](https://github.com/jaroslawhartman/TimeZones-Alfred) | 512 | confirmed: `LICENSE` |
| [biliup/biliup-app-new](https://github.com/biliup/biliup-app-new) | 222 | confirmed: `LICENSE` |
| [ilusrdbb/lightnovel-pydownloader](https://github.com/ilusrdbb/lightnovel-pydownloader) | 176 | confirmed: `LICENSE` |
| [HsuJv/vnc-rs](https://github.com/HsuJv/vnc-rs) | 52 | confirmed: `LICENSE` |
| [fluxo-kt/fluxo](https://github.com/fluxo-kt/fluxo) | 37 | confirmed: `LICENSE` |
| [Blank2007/DroidExtend](https://github.com/Blank2007/DroidExtend) | 35 | confirmed: `LICENSE` (upgraded from 1.0) |
| [HsuJv/webgateway](https://github.com/HsuJv/webgateway) | 35 | confirmed: `LICENSE` |
| [yehya/express-longpoll](https://github.com/yehya/express-longpoll) | 33 | confirmed: `LICENSE.md` |
| [whitelilydragon/ShangMuArchitect](https://github.com/whitelilydragon/ShangMuArchitect) | 22 | confirmed: `LICENSE` |

## Notable adopters, compared

| Project | Stars | Category | What it is | Adoption evidence |
|---|---:|---|---|---|
| [kaixindelele/ChatPaper](https://github.com/kaixindelele/ChatPaper) | 20,071 | AI & agents | Use ChatGPT to summarize the arXiv papers. 全流程加速科研，利用chatgpt进行论文全文总结+专业翻译+润色+审稿+审稿回复 | confirmed: `LICENSE.md` |
| [byJoey/cfnew](https://github.com/byJoey/cfnew) | 16,968 | Other / uncategorised | — | declared: `README.md` |
| [Agents365-ai/drawio-skill](https://github.com/Agents365-ai/drawio-skill) | 11,413 | AI & agents | Agent skill that turns natural language, code, Terraform/K8s, Docker Compose, CI pipelines, SQL, OpenAPI, AsyncAPI, Protobuf and GraphQL into editable, tested draw.io architecture diagrams: incremental sync, multi-view projection, drift and PR diffs, CI architecture tests, git-history timelapse, whiteboard derasterize, HTML/PPTX/Mermaid exports. | confirmed: `LICENSE-MIT` |
| [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork) | 10,437 | AI & agents | The AI-native engine for teams and their agents. Multi-harness, multi-agent, self-hosted. | confirmed: `LICENSE` |
| [AAswordman/Operit](https://github.com/AAswordman/Operit) | 10,360 | AI & agents | The most powerful AI agent and AI chat software on Android/Operit是一款Android上能力最为强大、发展最久的AI Agent | declared: `README.md` |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | 9,027 | AI & agents | Beyond Linux, CUDA, and the OS: bare-metal UEFI Ring-0 self-evolving AI OS running Qwen4-35B-A3B on a single RTX 3090 in pure x86-64 NASM & SM86 SASS (150 tok/s, 64K ctx in 22 GB VRAM, Tiny C + hot-reload). | confirmed: `LICENSE` |
| [Moriafly/SaltPlayerSource](https://github.com/Moriafly/SaltPlayerSource) | 7,879 | Other / uncategorised | A multi-platform local music player in continuous development since 2020, serving over one million users. This repository is used for issue tracking and official Android package releases. | declared: `windows/translations/README.md` |
| [hugo2046/QuantsPlaybook](https://github.com/hugo2046/QuantsPlaybook) | 7,032 | Other / uncategorised | 量化研究-券商金工研报复现 | declared: `README.md` |
| [ldqk/Masuit.Tools](https://github.com/ldqk/Masuit.Tools) | 6,202 | Other / uncategorised | 全龄段友好的C#万能工具库，码数吐司库，包含一些常用的操作类，大都是静态类，加密解密，反射操作，权重随机筛选算法，分布式短id，表达式树，linq扩展，文件压缩，多线程下载，硬件信息，字符串扩展方法，日期时间扩展操作，中国农历，大文件拷贝，图像裁剪，验证码，断点续传，集合扩展、Excel导出等常用封装。诸多功能集一身，代码量不到2MB！ | declared: `README.md` |
| [NanmiCoder/dsh-agent-teams](https://github.com/NanmiCoder/dsh-agent-teams) | 3,441 | AI & agents | DeepSeek Harness 的 Agent Teams 多智能体协作插件，支持多个 AI Agent 组成团队，协同完成复杂任务，实现任务分配、并行执行、成员通信与团队协作。 AgentTeams plugin for DeepSeek Harness | declared: `README.md` |
| [N1nEmAn/sapper-v2](https://github.com/N1nEmAn/sapper-v2) | 3,147 | AI & agents | The first fruit of the Nüwa tree — an autonomous AI pentest legion (634-team champion, 8h unattended, 1B tokens beat 4.5B). Not just a tool: evolvable by design. Grow your own fruit on the Nüwa Foundation (Create/Language/History). | declared: `README.md` |
| [sergiotapia/magnetissimo](https://github.com/sergiotapia/magnetissimo) | 3,117 | Other / uncategorised | Web application that indexes all popular torrent sites, and saves it to the local database | confirmed: `LICENSE` |
| [wahyd4/work-in-australia](https://github.com/wahyd4/work-in-australia) | 2,813 | Other / uncategorised | Work in Australia as a Developer / 程序员如何申请到澳洲工作 | declared: `readme.md` |
| [mahyarnajibi/SNIPER](https://github.com/mahyarnajibi/SNIPER) | 2,689 | Other / uncategorised | SNIPER / AutoFocus is an efficient multi-scale object detection training / inference algorithm | declared: `README.md` |
| [wenhwu/awesome-remote-sensing-change-detection](https://github.com/wenhwu/awesome-remote-sensing-change-detection) | 2,389 | Other / uncategorised | A comprehensive and up-to-date compilation of datasets, tools, methods, review papers, and competitions for remote sensing change detection. | declared: `README.md` |
| [DDDMUC/dsh-free-search](https://github.com/DDDMUC/dsh-free-search) | 2,383 | Other / uncategorised | 为DeepSeek Harness提供的免费网络搜索服务商：即使没有API密钥也可使用。Free web search provider for DeepSeek Harness:usable even without an API key. | confirmed: `packages/deepresearch/LICENSE` |
| [filiksyos/gitreverse](https://github.com/filiksyos/gitreverse) | 2,131 | Other / uncategorised | Reverse engineer any repo into it's original prompt | declared: `README.md` |
| [rosuH/EasyWatermark](https://github.com/rosuH/EasyWatermark) | 1,925 | Other / uncategorised | 🔒 🖼 Securely, easily add a watermark to your sensitive photos. 安全、简单地为你的敏感照片添加水印，防止被人泄露、利用 | confirmed: `LICENSE` |
| [byJoey/ech-wk](https://github.com/byJoey/ech-wk) | 1,900 | Other / uncategorised | — | declared: `README.md` |
| [wahyd4/aria2-ariang-x-docker-compose](https://github.com/wahyd4/aria2-ariang-x-docker-compose) | 1,806 | Other / uncategorised | Docker compose files for Aria2+ AriaNg+ filerun/ Nextcloud/ h5ai + Plex.  图形化BT，磁力，离线下载，文件管理，播放，投屏 | declared: `README.md` |
| [1CatAI/1CatRT](https://github.com/1CatAI/1CatRT) | 1,783 | AI & agents | Pure-Rust 2024 + AOT CUDA 12.8 (SM70) LLM inference engine for NVIDIA Tesla V100. Make Volta Fast Again. | confirmed: `LICENSE.zh-CN.md` |
| [byJoey/Actions-bbr-v3](https://github.com/byJoey/Actions-bbr-v3) | 1,588 | Other / uncategorised | 同步官方内核更新 | declared: `README.md` |
| [first-fluke/oh-my-agent](https://github.com/first-fluke/oh-my-agent) | 1,526 | AI & agents | Agent skills and specialist teams for Claude Code, Codex, Cursor and other coding agents. Load one skill or install domain presets, project hooks and parallel workflows with test gates. | confirmed: `LICENSE` |
| [nagisanzenin/engram](https://github.com/nagisanzenin/engram) | 1,506 | Other / uncategorised | Evidence-based learning engine — first-principles curricula, free-recall verification with receipts, FSRS-scheduled memory, and explorable artifacts. Learn anything; keep it. | declared: `README.md` |
| [netdur/cplus](https://github.com/netdur/cplus) | 6 | Dev tools & libraries | Experimental, pre-1.0 systems programming language and toolchain (C+); standard-library manifests switched to LicenseRef-MITNC-1.0, templates still default new projects to MIT | declared: `description / manifests (manual check)` |

Detail table: the 24 most-starred adopters with retrieved star counts, plus netdur/cplus as the fastest documented adoption. No icons are shown: none of these projects' logos were verified for this list, and a name alone beats a screenshot standing in as an icon.

## The shape of adoption

- **4,274 adopters across 2,059 accounts.** The long tail is bulk relicensing: Aitherium (69), rayhanadev (61), Atlas3DSS (41), newjordan (37), long2ice (30) under 1.0; jaroslawhartman (22) already under 1.1. One account relicensing its whole portfolio is a statement, not dozens of independent decisions — read totals with that in mind.
- **Version split:** 692 confirmed MITNC-1.1 (989 indexed incl. declared) vs 3,285 indexed MITNC-1.0. Raw code search on 1 January 2027: 1,045 `LICENSE` files contain MITNC-1.1 (86 on 25 December), 5,680 contain MITNC-1.0. Upgrading is opt-in and needs copyright consent, so expect a long 1.0 tail — but the 1.1 cohort is no longer a rounding error.
- **Confirmed vs declared:** 2,606 repositories carry license text in a `LICENSE` file; 1,668 declare it in a README, manifest or description without a confirmed license file in these sweeps. Declared rows were not individually re-read.
- **Mentions are not adoption:** 149 repositories in the first sweep mention MITNC only in news digests, blogs, feeds or changelogs; excluded, and that figure is a floor.
- **What adoption costs:** OSI open-source status, a recognised SPDX identifier (use `LicenseRef-MITNC-1.1` for new adoption), and clean downstream licensing. What it buys is a public, in-repo statement; enforcement is untested, and `robots.txt` does not govern GitHub-hosted repositories.

## Other lists & related projects

No existing `awesome-mitnc` or comprehensive MITNC adopter list was found on 20 December 2026. Related, credited, and not counted as adopters: [nentor/noco-licenses](https://github.com/nentor/noco-licenses) (sibling license templates), the [PerryLink NC License Family](https://github.com/PerryLink/nc-licenses) (seven copyleft/attribution variants), [UnknownUser03393/NC-Licenses](https://github.com/UnknownUser03393/NC-Licenses) (independent drafts), [flashclub/mitnc-radar](https://github.com/flashclub/mitnc-radar) (automated tracker; reported 4,599 verified adopters on 22 December, above this index's floor), and [anyone-but-anthropic](https://github.com/anyone-but-anthropic) (guide and audit tools for maintainers, added by pull request #14 — a 1.0-era project; under 1.1 the rule is conduct, not a named company).

## Full index (4,274 adopters)

| Project | Stars | Version | Evidence | Language | Description |
|---|---:|---|---|---|---|
| [kaixindelele/ChatPaper](https://github.com/kaixindelele/ChatPaper) | 20,071 | MITNC-1.0 | confirmed | Python | Use ChatGPT to summarize the arXiv papers. 全流程加速科研，利用chatgpt进行论文全文总结+专业翻译+润色+审稿+审稿回复 |
| [byJoey/cfnew](https://github.com/byJoey/cfnew) | 16,968 | MITNC-1.0 | declared | Python | — |
| [Agents365-ai/drawio-skill](https://github.com/Agents365-ai/drawio-skill) | 11,413 | MITNC-1.0 | confirmed | Python | Agent skill that turns natural language, code, Terraform/K8s, Docker Compose, CI pipelines, SQL, OpenAPI, AsyncAPI, Protobuf and GraphQL into editable, tested draw.io architecture diagrams: incremental sync, multi-view projection, drift and PR diffs, CI architecture tests, git-history timelapse, whiteboard derasterize, HTML/PPTX/Mermaid exports. |
| [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork) | 10,437 | MITNC-1.0 | confirmed | JavaScript | The AI-native engine for teams and their agents. Multi-harness, multi-agent, self-hosted. |
| [AAswordman/Operit](https://github.com/AAswordman/Operit) | 10,360 | MITNC-1.0 | declared | Kotlin | The most powerful AI agent and AI chat software on Android/Operit是一款Android上能力最为强大、发展最久的AI Agent |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | 9,027 | MITNC-1.0 | confirmed | Assembly | Beyond Linux, CUDA, and the OS: bare-metal UEFI Ring-0 self-evolving AI OS running Qwen4-35B-A3B on a single RTX 3090 in pure x86-64 NASM & SM86 SASS (150 tok/s, 64K ctx in 22 GB VRAM, Tiny C + hot-reload). |
| [Moriafly/SaltPlayerSource](https://github.com/Moriafly/SaltPlayerSource) | 7,879 | MITNC-1.0 | declared | — | A multi-platform local music player in continuous development since 2020, serving over one million users. This repository is used for issue tracking and official Android package releases. |
| [hugo2046/QuantsPlaybook](https://github.com/hugo2046/QuantsPlaybook) | 7,032 | MITNC-1.0 | declared | Jupyter Notebook | 量化研究-券商金工研报复现 |
| [ldqk/Masuit.Tools](https://github.com/ldqk/Masuit.Tools) | 6,202 | MITNC-1.0 | declared | C# | 全龄段友好的C#万能工具库，码数吐司库，包含一些常用的操作类，大都是静态类，加密解密，反射操作，权重随机筛选算法，分布式短id，表达式树，linq扩展，文件压缩，多线程下载，硬件信息，字符串扩展方法，日期时间扩展操作，中国农历，大文件拷贝，图像裁剪，验证码，断点续传，集合扩展、Excel导出等常用封装。诸多功能集一身，代码量不到2MB！ |
| [NanmiCoder/dsh-agent-teams](https://github.com/NanmiCoder/dsh-agent-teams) | 3,441 | MITNC-1.0 | declared | JavaScript | DeepSeek Harness 的 Agent Teams 多智能体协作插件，支持多个 AI Agent 组成团队，协同完成复杂任务，实现任务分配、并行执行、成员通信与团队协作。 AgentTeams plugin for DeepSeek Harness |
| [N1nEmAn/sapper-v2](https://github.com/N1nEmAn/sapper-v2) | 3,147 | MITNC-1.0 | declared | Python | The first fruit of the Nüwa tree — an autonomous AI pentest legion (634-team champion, 8h unattended, 1B tokens beat 4.5B). Not just a tool: evolvable by design. Grow your own fruit on the Nüwa Foundation (Create/Language/History). |
| [sergiotapia/magnetissimo](https://github.com/sergiotapia/magnetissimo) | 3,117 | MITNC-1.0 | confirmed | Elixir | Web application that indexes all popular torrent sites, and saves it to the local database |
| [wahyd4/work-in-australia](https://github.com/wahyd4/work-in-australia) | 2,813 | MITNC-1.0 | declared | — | Work in Australia as a Developer / 程序员如何申请到澳洲工作 |
| [mahyarnajibi/SNIPER](https://github.com/mahyarnajibi/SNIPER) | 2,689 | MITNC-1.0 | declared | Python | SNIPER / AutoFocus is an efficient multi-scale object detection training / inference algorithm |
| [wenhwu/awesome-remote-sensing-change-detection](https://github.com/wenhwu/awesome-remote-sensing-change-detection) | 2,389 | MITNC-1.1 | confirmed | — | A comprehensive and up-to-date compilation of datasets, tools, methods, review papers, and competitions for remote sensing change detection. |
| [DDDMUC/dsh-free-search](https://github.com/DDDMUC/dsh-free-search) | 2,383 | MITNC-1.0 | confirmed | JavaScript | 为DeepSeek Harness提供的免费网络搜索服务商：即使没有API密钥也可使用。Free web search provider for DeepSeek Harness:usable even without an API key. |
| [filiksyos/gitreverse](https://github.com/filiksyos/gitreverse) | 2,131 | MITNC-1.0 | declared | TypeScript | Reverse engineer any repo into it's original prompt |
| [extesy/hoverzoom](https://github.com/extesy/hoverzoom) | 2,104 | MITNC-1.1 | confirmed | JavaScript | Google Chrome extension for zooming images on mouse hover |
| [rosuH/EasyWatermark](https://github.com/rosuH/EasyWatermark) | 1,925 | MITNC-1.0 | confirmed | Kotlin | 🔒 🖼 Securely, easily add a watermark to your sensitive photos. 安全、简单地为你的敏感照片添加水印，防止被人泄露、利用 |
| [byJoey/ech-wk](https://github.com/byJoey/ech-wk) | 1,900 | MITNC-1.0 | declared | Python | — |
| [wahyd4/aria2-ariang-x-docker-compose](https://github.com/wahyd4/aria2-ariang-x-docker-compose) | 1,806 | MITNC-1.0 | declared | — | Docker compose files for Aria2+ AriaNg+ filerun/ Nextcloud/ h5ai + Plex.  图形化BT，磁力，离线下载，文件管理，播放，投屏 |
| [1CatAI/1CatRT](https://github.com/1CatAI/1CatRT) | 1,783 | MITNC-1.0 | confirmed | Rust | Pure-Rust 2024 + AOT CUDA 12.8 (SM70) LLM inference engine for NVIDIA Tesla V100. Make Volta Fast Again. |
| [byJoey/Actions-bbr-v3](https://github.com/byJoey/Actions-bbr-v3) | 1,588 | MITNC-1.0 | declared | Shell | 同步官方内核更新 |
| [first-fluke/oh-my-agent](https://github.com/first-fluke/oh-my-agent) | 1,526 | MITNC-1.0 | confirmed | TypeScript | Agent skills and specialist teams for Claude Code, Codex, Cursor and other coding agents. Load one skill or install domain presets, project hooks and parallel workflows with test gates. |
| [nagisanzenin/engram](https://github.com/nagisanzenin/engram) | 1,506 | MITNC-1.0 | declared | Python | Evidence-based learning engine — first-principles curricula, free-recall verification with receipts, FSRS-scheduled memory, and explorable artifacts. Learn anything; keep it. |
| [OpenGithubs/github-daily-rank](https://github.com/OpenGithubs/github-daily-rank) | 1,376 | MITNC-1.0 | declared | — | Github开源项目:每天📈飙升榜 top10,每天早上8:30更新 |
| [LiuMengxuan04/MiniCode](https://github.com/LiuMengxuan04/MiniCode) | 1,192 | MITNC-1.0 | declared | TypeScript | A lightweight terminal coding assistant with Claude Code-like workflow, tool loop, and TUI architecture, built for learning and experimentation. Multi-language support: TypeScript , Python and Rust implementations available now. |
| [Kiteretsu77/APISR](https://github.com/Kiteretsu77/APISR) | 1,154 | MITNC-1.0 | confirmed | Python | APISR: Anime Production Inspired Real-World Anime Super-Resolution (CVPR 2024) |
| [byJoey/warp-masque-actions](https://github.com/byJoey/warp-masque-actions) | 1,144 | MITNC-1.0 | declared | JavaScript | GitHub Actions 自动生成 Cloudflare WARP (MASQUE) 密钥与 mihomo 配置，产物只存 artifact |
| [wahyd4/aria2-ariang-docker](https://github.com/wahyd4/aria2-ariang-docker) | 1,120 | MITNC-1.0 | declared | Shell | The Docker image for Aria2 + AriaNg + File Browser + Rclone |
| [rosuH/AndroidFilePicker](https://github.com/rosuH/AndroidFilePicker) | 1,070 | MITNC-1.0 | declared | Kotlin | FilePicker is a small and fast file selector library that is constantly evolving with the goal of rapid integration, high customization, and configurability~ |
| [Motphys/UniLab](https://github.com/Motphys/UniLab) | 1,034 | MITNC-1.0 | declared | Python | UniLab: Contract-driven infrastructure for robot learning across physics backends and hardware  |
| [xvirobotics/metabot](https://github.com/xvirobotics/metabot) | 1,027 | MITNC-1.1 | declared | TypeScript | Self-hosted personal AI Agent workspace & Core Console (Chat, PM, Memory, Skills, Teams) for Codex (GPT-6.3 Astra), latest Kimi Code & Gemini Antigravity — 100% Claude-free under MITNC-1.0 |
| [JaguarJack/catch-admin](https://github.com/JaguarJack/catch-admin) | 935 | MITNC-1.0 | confirmed | PHP | CatchAdmin 是一个功能强大、易于扩展的现代化 PHP 后台管理系统。它采用前后端分离架构，CatchAdmin 集成了 Token 鉴权、权限管理、动态路由、动态表格、分页封装、资源权限、上传下载、代码生成器支持一键导出导入，数据回收站，附件管理的等等一系列实用的开发功能的模块化框架。官网地址: |
| [besley/Slickflow](https://github.com/besley/Slickflow) | 930 | MITNC-1.0 | declared | C# | .NET Open Source Workflow Engine,  AI Empowerment |
| [OPN48/cnlunar](https://github.com/OPN48/cnlunar) | 878 | MITNC-1.0 | declared | Python | 农历，中国农历历法项目，无需数据库环境，以《钦定协纪辨方书》为核心的python3 农历、黄历、二十四节气、节假日、星次、每日凶煞、每日值神、农历建除十二神、农历每日宜忌、彭祖百忌、每日五行、二十八星宿、天干地支、农历生辰八字、时辰凶吉等开源项目。 |
| [byJoey/cfnew-deployer](https://github.com/byJoey/cfnew-deployer) | 849 | MITNC-1.0 | declared | JavaScript | — |
| [LiuMengxuan04/vibe-resume](https://github.com/LiuMengxuan04/vibe-resume) | 840 | MITNC-1.0 | declared | JavaScript | make your resume by vibe-coding！ |
| [yyh-001/DSH-X](https://github.com/yyh-001/DSH-X) | 820 | MITNC-1.0 | confirmed | JavaScript | DeepSeek Harness 跨平台启动器：多实例隔离、插件与 MCP 市场、WSL/SSH 远程、手机遥控与 dshx CLI。Cross-platform DeepSeek Harness launcher: multi-instance isolation, plugin/MCP markets, WSL/SSH remotes, mobile control & AI CLI. |
| [DFarm6/Prism-Browser-Community](https://github.com/DFarm6/Prism-Browser-Community) | 810 | MITNC-1.0 | declared | TypeScript | Local-first open-source multi-profile fingerprint browser based on Chromium and Electron |
| [bharatsingh430/soft-nms](https://github.com/bharatsingh430/soft-nms) | 783 | MITNC-1.0 | declared | Jupyter Notebook | Object Detection |
| [pood1e/wa-app](https://github.com/pood1e/wa-app) | 750 | MITNC-1.0 | confirmed | Go | — |
| [Boom5426/Nature-Paper-Skills](https://github.com/Boom5426/Nature-Paper-Skills) | 741 | MITNC-1.0 | confirmed | Python | An AI-powered Scientific Writing Workflow: Agent skills for drafting, revising, auditing, and resubmitting Nature-style journal manuscripts. |
| [lastbattle/Harepacker-resurrected](https://github.com/lastbattle/Harepacker-resurrected) | 686 | MITNC-1.0 | declared | C# | All in one .wz file/map editor for MapleStory game files |
| [cosmiciron/vmprint](https://github.com/cosmiciron/vmprint) | 671 | MITNC-1.0 | confirmed | TypeScript | This layout engine can solve the hardest layout problems imaginable. Its output is DTP grade and deterministic. It's faster than engines written in C++ because it's not traditional. Backed by game engine tech, it has a microkernel and runs a spatial-temporal simulation instead of a giant complex pagination loop. |
| [cuigh/swirl](https://github.com/cuigh/swirl) | 666 | MITNC-1.0 | declared | Go | A web UI for Docker, focused on swarm cluster. |
| [Joe1sn/S-inject](https://github.com/Joe1sn/S-inject) | 627 | MITNC-1.0 | confirmed | C++ | 支持x86/x64的DLL和Shellcode 的Windows注入的免杀工具，支持图形化界面 |
| [nascab/NasCabOS](https://github.com/nascab/NasCabOS) | 590 | MITNC-1.0 | confirmed | Dart | — |
| [yogsoth-ai/de-anthropocentric-research-engine](https://github.com/yogsoth-ai/de-anthropocentric-research-engine) | 568 | MITNC-1.0 | confirmed | Markdown | A de-anthropocentric research engine. DARE is a field manual for AI scientists. Free from rigid workflows, agents can invent their own ways to explore the unknown. Humans can focus on the creative work of imagining new questions and using taste to decide which to pursue. |
| [byJoey/cfnewup](https://github.com/byJoey/cfnewup) | 566 | MITNC-1.0 | declared | — | — |
| [kaixindelele/DRLib](https://github.com/kaixindelele/DRLib) | 561 | MITNC-1.0 | confirmed | Python | DRLib：a Concise Deep Reinforcement Learning Library, Integrating HER, PER and D2SR for Almost Off-Policy RL Algorithms. |
| [byJoey/idx-free](https://github.com/byJoey/idx-free) | 538 | MITNC-1.0 | declared | Shell | 视频教程 |
| [bigbag/papyrix-reader](https://github.com/bigbag/papyrix-reader) | 526 | MITNC-1.0 | confirmed | C | Lightweight open-source firmware for Xteink  e-paper reader (Xteink X3, X4, X4 Pro, X4 v2 Classic, Seeed reTerminal Sticky, and Murphy M4)  • EPUB/FB2/MD/TXT support • Custom themes & fonts |
| [HeiGeAi/heige-codex-skin-studio](https://github.com/HeiGeAi/heige-codex-skin-studio) | 516 | MITNC-1.0 | confirmed | JavaScript | 给 Codex Desktop 一键换肤：OpenAI Codex / ChatGPT 桌面端主题工具，CDP 注入零修改应用，13 套内置预设（Miku / 原神 / 鸣潮 / 火影 / 恋与深空 / 龙珠 / 财神）+ 自定义图片取色，支持 macOS 与 Windows \| One-click theme & skin switcher for OpenAI Codex Desktop (macOS/Windows) |
| [jaroslawhartman/TimeZones-Alfred](https://github.com/jaroslawhartman/TimeZones-Alfred) | 512 | MITNC-1.1 | confirmed | Shell | Alfred Workflow |
| [RMA-MUN/RAGNotebook](https://github.com/RMA-MUN/RAGNotebook) | 504 | MITNC-1.0 | declared | Python | 基于LangChain、LangGraph、FastAPI和React的RAG项目，主分支为基于知识图谱的知识管理平台，base-rag分支为完整的向量RAG项目供学习使用 |
| [wwrechard/pydlm](https://github.com/wwrechard/pydlm) | 495 | MITNC-1.0 | declared | Python | A python library for Bayesian time series modeling |
| [byJoey/yx-auto](https://github.com/byJoey/yx-auto) | 493 | MITNC-1.0 | declared | JavaScript | — |
| [OpenAgentsInc/openagents](https://github.com/OpenAgentsInc/openagents) | 492 | MITNC-1.0 | confirmed | TypeScript | Agents 2.0 |
| [ViTAE-Transformer/Remote-Sensing-RVSA](https://github.com/ViTAE-Transformer/Remote-Sensing-RVSA) | 471 | MITNC-1.0 | confirmed | Python | The official repo for [TGRS'22] "Advancing Plain Vision Transformer Towards Remote Sensing Foundation Model" |
| [alesha-pro/weird-silicon](https://github.com/alesha-pro/weird-silicon) | 452 | MITNC-1.0 | confirmed | Python | Weird-silicon AI experiments: neural nets inside H.264 decoders, Linux MMU page-table fine-tuning, 0-VRAM GPU SASS LOP3.LUT nets, GF(2) CRC32 code resurrection, and 7.4 kbps zero-client-AI talking heads. |
| [Bai-Cute/big-blue-fish-desktop-pet](https://github.com/Bai-Cute/big-blue-fish-desktop-pet) | 443 | MITNC-1.0 | confirmed | C# | 蓝色大肥鱼 Windows AI 桌宠，内置 4B 本地大模型，以鲸鱼娘人设结合天气、科技新闻和当前应用，通过文字气泡温柔陪伴。支持一键安装与离电暂停推理。Big Blue Fish desktop pet with local LLM. |
| [DT27/EditorMD](https://github.com/DT27/EditorMD) | 435 | MITNC-1.0 | declared | CSS | Markdown 编辑器 Editor.md for Typecho |
| [Mrpachimari0704/MidState-Yolo](https://github.com/Mrpachimari0704/MidState-Yolo) | 433 | MITNC-1.0 | confirmed | Python | Midstate-YOLO is a YOLO variant with improved recognition speed and detection accuracy. |
| [WHU-Sigma/HyperSIGMA](https://github.com/WHU-Sigma/HyperSIGMA) | 401 | MITNC-1.0 | declared | Python | The official repo for [TPAMI'25] "HyperSIGMA: Hyperspectral Intelligence Comprehension Foundation Model" |
| [Motphys/Uni-SuperMimic](https://github.com/Motphys/Uni-SuperMimic) | 333 | MITNC-1.0 | declared | Python | SuperMimic-UniLab: An Independent reproduction of SuperMimic on UniLab for whole-body humanoid motion tracking. |
| [Subaru486desuwa/micu-image-mcp](https://github.com/Subaru486desuwa/micu-image-mcp) | 310 | MITNC-1.0 | confirmed | Rust | MCP server wrapping 米醋 gpt-image-2 / gpt-image-2-pro proxy. One-click install for Claude Code / Codex / Cursor. |
| [nagisanzenin/nonhuman](https://github.com/nagisanzenin/nonhuman) | 307 | MITNC-1.0 | confirmed | Python | Agent-first coding mode for any coding agent: -18% billed tokens on Claude Opus 5.5 and -23% on Gemini 4 Neon XHigh (16/16 SWE-Bench Pro, zero security loss, pre-registered). |
| [rosuH/YSL](https://github.com/rosuH/YSL) | 299 | MITNC-1.0 | confirmed | HTML | 🏞Yellowstone Sound Library 🎵 黄石国家公园自然声音库，每周五早上自动爬取更新。 |
| [landpai/cwick](https://github.com/landpai/cwick) | 275 | MITNC-1.0 | declared | C | A pure-C on-device inference engine running twelve complete checkpoints across text, image, audio, video, music and speech  on one  Apple Silicon Mac |
| [yaoliliu/FreeFuse](https://github.com/yaoliliu/FreeFuse) | 254 | MITNC-1.0 | confirmed | Python | [TMLR26]FreeFuse: Multi-Subject LoRA Fusion via Adaptive Token-Level Routing at Test Time |
| [KroMiose/claude-code-nexus](https://github.com/KroMiose/claude-code-nexus) | 249 | MITNC-1.0 | confirmed | TypeScript | Claude API Proxy platform - Seamlessly forward Claude Code requests to any OpenAI-compatible API service with smart model mapping, streaming support, deployed on Cloudflare Worker. |
| [cxcscmu/AutoGEO](https://github.com/cxcscmu/AutoGEO) | 242 | MITNC-1.0 | declared | Python | [ICLR'26] AutoGEO: a Generative Engine Optimization framework to automatically learn generative engine preferences, and rewrite web contents for more traction. |
| [binghe1980/AI-Canvas](https://github.com/binghe1980/AI-Canvas) | 241 | MITNC-1.0 | confirmed | TypeScript | Codex-integrated infinite canvas for AI image generation, annotation, and iterative editing. |
| [first-fluke/fullstack-starter](https://github.com/first-fluke/fullstack-starter) | 235 | MITNC-1.0 | confirmed | TypeScript | Production-ready fullstack monorepo template with Next.js, Litestar, Flutter, Terraform, and mise |
| [Hellisotherpeople/CX_DB8](https://github.com/Hellisotherpeople/CX_DB8) | 230 | MITNC-1.0 | declared | Python | a contextual, biasable, word-or-sentence-or-paragraph extractive summarizer powered by the latest in text embeddings (Bert, Universal Sentence Encoder, Flair) |
| [JackyTJie/SJTURunningMan_Advanced_Edition](https://github.com/JackyTJie/SJTURunningMan_Advanced_Edition) | 230 | MITNC-1.0 | confirmed | JavaScript | SJTU跑步打卡上传 |
| [ShaderFallback/UnityVolumeCloud](https://github.com/ShaderFallback/UnityVolumeCloud) | 225 | MITNC-1.0 | confirmed | C# | Unity PostProcess  extend VolumeCloud |
| [djmango/obsidian-transcription](https://github.com/djmango/obsidian-transcription) | 224 | MITNC-1.0 | confirmed | TypeScript | Obsidian plugin to create high-quality transcriptions from markdown linked audio files |
| [xcv58/Tab-Manager-v2](https://github.com/xcv58/Tab-Manager-v2) | 224 | MITNC-1.0 | confirmed | TypeScript | Keyboard-first browser tab workspace (TypeScript browser extension) |
| [biliup/biliup-app-new](https://github.com/biliup/biliup-app-new) | 222 | MITNC-1.1 | confirmed | Vue | refactor of https://github.com/biliup/biliup-app, b站全平台投稿客户端，支持多p投稿，稿件编辑 |
| [newdee/magpie](https://github.com/newdee/magpie) | 220 | MITNC-1.0 | confirmed | Rust | Spotlight-style local search for everything you saved and forgot: GitHub stars, local files, images, and bookmarks. Privacy-first, no full-disk scanning, fully on-device. |
| [Hellisotherpeople/Constrained-Text-Generation-Studio](https://github.com/Hellisotherpeople/Constrained-Text-Generation-Studio) | 218 | MITNC-1.0 | declared | Python | Code repo for  "Most Language Models can be Poets too: An AI Writing Assistant and Constrained Text Generation Studio"  at the (CAI2) workshop, jointly held at (COLING 2022) |
| [OPN48/M3U8Downloader](https://github.com/OPN48/M3U8Downloader) | 215 | MITNC-1.0 | declared | Java | M3U8下载库，可以实现M3U8视频的下载，支持M3U8重定向，同时支持其他格式文件下载，例如MP4文件，目前支持kotlin、java、python3.x 三个语言版本 |
| [kaixindelele/ChatOpenReview](https://github.com/kaixindelele/ChatOpenReview) | 208 | MITNC-1.0 | confirmed | Python | Crowdfunding open source projects: use OpenReview's high-quality review data to fine-tune a professional review and response LLM. 众筹开源项目：利用OpenReview的优质审稿数据，微调出一个专业的审稿和审稿回复GPT |
| [gengyong/luaaa](https://github.com/gengyong/luaaa) | 204 | MITNC-1.0 | declared | C++ | C++ to LUA binding tool in a single header file. |
| [byJoey/xui-cf-deployer](https://github.com/byJoey/xui-cf-deployer) | 203 | MITNC-1.0 | declared | Python | — |
| [Rick-newbit/memory-curator](https://github.com/Rick-newbit/memory-curator) | 188 | MITNC-1.0 | confirmed | — | 给 AI 助手的长期记忆整理 skill — organize an AI assistant's long-term memory |
| [Cormor/ComposeOverscroll](https://github.com/Cormor/ComposeOverscroll) | 186 | MITNC-1.0 | declared | Kotlin | Overscroll any scrollable items! |
| [kaixindelele/chinarxiv](https://github.com/kaixindelele/chinarxiv) | 185 | MITNC-1.0 | confirmed | Python | 将gpt_academic的arxiv论文翻译单独抽取出来，并集成BabelOCR，支持本地PDF翻译，翻译成功率提高到95%+ |
| [nagisanzenin/production-grade](https://github.com/nagisanzenin/production-grade) | 185 | MITNC-1.0 | confirmed | JavaScript | Claude Code Plugin: Fully autonomous production-grade SaaS pipeline — 14 bundled skills, CEO/CTO command-driven, single install |
| [acrazing/html5parser](https://github.com/acrazing/html5parser) | 182 | MITNC-1.0 | declared | TypeScript | A super tiny and fast html5 AST parser. |
| [ethanyanjiali/deep-vision](https://github.com/ethanyanjiali/deep-vision) | 182 | MITNC-1.0 | declared | Python | Learning and replicating famous deep learning models for computer vision tasks |
| [newdee/prompt-shelf](https://github.com/newdee/prompt-shelf) | 181 | MITNC-1.0 | declared | TypeScript | Prompt Shelf is a lightweight prompt management system designed for developers and AI engineers. |
| [ilusrdbb/lightnovel-pydownloader](https://github.com/ilusrdbb/lightnovel-pydownloader) | 176 | MITNC-1.1 | confirmed | Python | 日本轻小说翻译站爬虫生成epub工具  目前已适配真白萌、esj zone、轻之国度、百合会 |
| [YuYuKunKun/chanlun.py](https://github.com/YuYuKunKun/chanlun.py) | 174 | MITNC-1.0 | confirmed | Python | 实现缠中说禅《教你炒股票108课》(缠论) 笔 线段 中枢 的识别 以及TradingView 前端 Backtrader 回测 |
| [bharatsingh430/snip](https://github.com/bharatsingh430/snip) | 171 | MITNC-1.0 | declared | — | Scale Normalization for Image Pyramids |
| [gaufung/Backend-Interview](https://github.com/gaufung/Backend-Interview) | 170 | MITNC-1.0 | declared | — | A backend software developer interview |
| [jolin1314joker/SMG_TV](https://github.com/jolin1314joker/SMG_TV) | 162 | MITNC-1.0 | declared | JavaScript | SMG / FiveStar Sports live stream unlock userscript, Electron desktop client, Android APK & Cloudflare D1 backend \| 五星体育 / 看东方直播解锁生态 |
| [kaixindelele/RHER](https://github.com/kaixindelele/RHER) | 159 | MITNC-1.0 | confirmed | Python | The Code for Paper “Relay Hindsight Experience Replay: Self-Guided Continual Reinforcement Learning for Sequential Object Manipulation Tasks with Sparse Rewards” |
| [haohervchb/Turing-unlock](https://github.com/haohervchb/Turing-unlock) | 157 | MITNC-1.0 | declared | C | 2080ti TU102 doing the unlock trick |
| [daveshap/weekly_arxiv](https://github.com/daveshap/weekly_arxiv) | 150 | MITNC-1.0 | confirmed | Python | Quickly download the abstracts for arxiv papers related to a given topic and render with markdown |
| [erogol/RaspiSecurity](https://github.com/erogol/RaspiSecurity) | 149 | MITNC-1.0 | confirmed | Python | Home Surveillance for Raspberry  |
| [longsizhuo/openInvest](https://github.com/longsizhuo/openInvest) | 149 | MITNC-1.0 | confirmed | Python | Research-grade investment decision engine for AI agents: isolated multi-agent committee, auditable verdicts, backtests with lookahead protection, published negative results |
| [acrazing/mobx-sync](https://github.com/acrazing/mobx-sync) | 148 | MITNC-1.0 | confirmed | TypeScript | A library to persist mobx store automatically |
| [byJoey/xray-cf-lite](https://github.com/byJoey/xray-cf-lite) | 147 | MITNC-1.0 | declared | Shell | 最小化 xray + Cloudflare 节点部署脚本，无需面板，支持 NAT/Alpine/低配机器 |
| [darshi1337/apogee](https://github.com/darshi1337/apogee) | 147 | MITNC-1.0 | confirmed | JavaScript | Private AI summarizer for anything you read. Inspired by Mozilla's Orbit. |
| [bigbag/epub-to-xtc-converter](https://github.com/bigbag/epub-to-xtc-converter) | 142 | MITNC-1.0 | confirmed | JavaScript | EPUB optimizer and XTC/XTCH converter for Xteink X4 e-reader (480×800 e-ink display) |
| [Dollbar/Overflow](https://github.com/Dollbar/Overflow) | 140 | MITNC-1.0 | confirmed | SystemVerilog | This is an open-source project focused on AI system-on-chip (SoC) architecture, jointly initiated by the Dollbar organization at the USTc. |
| [MaplebirchLeaf/SCML-DOL-maplebirchFramework](https://github.com/MaplebirchLeaf/SCML-DOL-maplebirchFramework) | 133 | MITNC-1.0 | confirmed | TypeScript | SCML-DOL-maplebirchFramework is a mod development framework for Degrees of Lewdity, built on top of SugarCube2 ModLoader. |
| [vita-recomps/ss-delta](https://github.com/vita-recomps/ss-delta) | 128 | MITNC-1.0 | declared | Python | A native port of Soul Sacrifice Delta (PS Vita, v1.30) |
| [rayhanadev/disable-apple-tracking](https://github.com/rayhanadev/disable-apple-tracking) | 127 | MITNC-1.0 | confirmed | Shell | Keeps Spotlight, Siri, Photos analysis, and Apple Intelligence disabled on macOS across updates |
| [chen2438/zstu-study](https://github.com/chen2438/zstu-study) | 124 | MITNC-1.0 | confirmed | Jupyter Notebook | zstu 浙江理工大学 学习资料 |
| [intell-sci-comput/PSE](https://github.com/intell-sci-comput/PSE) | 124 | MITNC-1.0 | declared | Python | Official PyTorch implementation of PSE/PSRN: Fast and efficient symbolic expression discovery through parallelized symbolic enumeration. Evaluates millions of expressions simultaneously on GPU with automated subtree reuse. |
| [RNA4219/NemoSand](https://github.com/RNA4219/NemoSand) | 124 | MITNC-1.0 | declared | Python | Zero-copy cross-tokenizer, cross-architecture Conditional Memory (Engram) grafting onto frozen LLMs (DeepSeek-V4.1 196.6B Engram -> NemoChonk-Nano-95B) |
| [mzbac/flux.swift](https://github.com/mzbac/flux.swift) | 123 | MITNC-1.0 | confirmed | Swift | Swift implementation of Flux.1 using mlx-swift |
| [BedtimeNewsStudio/BedtimeNews-Agent](https://github.com/BedtimeNewsStudio/BedtimeNews-Agent) | 120 | MITNC-1.0 | confirmed | Python | 睡前消息知识库 \| 视频节目文稿 \| 问答AI Agent \| 马前卒工作室 \| 睡前消息 \| 参考信息 \| 高见 \| 讲点黑话 \| 产经破壁机 |
| [daveshap/David_Shapiro_Reading_List](https://github.com/daveshap/David_Shapiro_Reading_List) | 120 | MITNC-1.0 | confirmed | — | Public repo of the most influential books I've read |
| [HeiGeAi/HeiGe-GEO-SEO](https://github.com/HeiGeAi/HeiGe-GEO-SEO) | 120 | MITNC-1.0 | confirmed | Python | 中国市场优先的 GEO(生成式引擎优化)+ SEO 内容优化系统:让内容被豆包/千问/DeepSeek/文心/元宝/ChatGPT/Perplexity 引用。兼容 Claude Code/Codex/OpenClaw/Hermes,零依赖,MIT。 |
| [ArkNill/claude-code-hidden-problem-analysis](https://github.com/ArkNill/claude-code-hidden-problem-analysis) | 119 | MITNC-1.0 | declared | — | Measured analysis of Claude Code cache bugs causing 10-20x token inflation on Max plans |
| [nathanatgit/Shalielie](https://github.com/nathanatgit/Shalielie) | 119 | MITNC-1.0 | confirmed | JavaScript | This is a personal repo for porting new Photographic Styles in iPhone to older model below 15 |
| [DEVILENMO/DeadEye-Auto-Aiming-System](https://github.com/DEVILENMO/DeadEye-Auto-Aiming-System) | 116 | MITNC-1.0 | confirmed | Python | 通用视觉目标定位与追踪系统框架：模块化流水线，YOLOv5–v26 多后端 CUDA 部署（ONNX Runtime / TensorRT + CUDA Graph，RTX 5090 端到端 789–1200 FPS），卡尔曼+匈牙利追踪 \| A universal visual target localization & tracking framework: modular pipeline, pluggable YOLO v5–v26 CUDA backends, Kalman + Hungarian tracking. |
| [cloader/dsh-taskboard](https://github.com/cloader/dsh-taskboard) | 111 | MITNC-1.0 | declared | TypeScript | deepseekharness 任务看板插件  |
| [lemonhall/asd-ste100-skill-zh](https://github.com/lemonhall/asd-ste100-skill-zh) | 111 | MITNC-1.0 | declared | Python | 受控中文技术写作技能：ASD-STE100 的中文对应物，含 stdlib-only 确定性 linter。Controlled Chinese technical writing skill for agents. |
| [KoukeNeko/Project-Key](https://github.com/KoukeNeko/Project-Key) | 110 | MITNC-1.0 | confirmed | C++ | 適用於 macOS、Windows 與 Linux（Fcitx5）的跨平台輸入法，支援注音、拼音、雙拼、日文輸入（Beta）、中英混打與離線語音輸入。依整句上下文選字，並標示可能需要修正的字詞。iOS 版仍在開發中，尚無可用版本。 |
| [chanke17/KuroCat-Workshop](https://github.com/chanke17/KuroCat-Workshop) | 109 | MITNC-1.0 | confirmed | HTML | KuroCat 皮肤工坊与插件市场 (workshop.kurocat.cc) · KuroCat 官网 (kurocat.cc) — 在线 2.5D 捏猫编辑器、135+ 社区桌宠皮肤与 .kuroplugin 插件市场｜Official Skin Editor & Plugin Market |
| [wkbin/zaomeng](https://github.com/wkbin/zaomeng) | 105 | MITNC-1.0 | confirmed | Kotlin | 中文小说人物蒸馏、关系图谱与角色互动引擎，让书中人带着性格、关系与记忆重新开口。Chinese Novel Character Distillation, Relationship Mapping & Role Interaction Engine — letting fictional characters speak again with intact personalities, relationships and memories. |
| [erogol/beauty.torch](https://github.com/erogol/beauty.torch) | 103 | MITNC-1.0 | confirmed | Jupyter Notebook | Understanding facial beauty with deep learning. |
| [Liunian06/study-buddy](https://github.com/Liunian06/study-buddy) | 100 | MITNC-1.0 | declared | Python | 一个全流程大学牲学习陪跑的skill |
| [Hellisotherpeople/Language-games](https://github.com/Hellisotherpeople/Language-games) | 97 | MITNC-1.0 | declared | Python | Dead simple games made with word vectors.  |
| [HayattiQ/x-research-skills](https://github.com/HayattiQ/x-research-skills) | 95 | MITNC-1.0 | confirmed | TypeScript | — |
| [ShaderFallback/KindleOutlookCalendarWeather](https://github.com/ShaderFallback/KindleOutlookCalendarWeather) | 94 | MITNC-1.0 | confirmed | Python | Kindle Calendar StandAlone |
| [docuspeed/claw-skills](https://github.com/docuspeed/claw-skills) | 93 | MITNC-1.0 | declared | — | 龙虾技能集合 |
| [Rick-newbit/muse-newbit](https://github.com/Rick-newbit/muse-newbit) | 93 | MITNC-1.0 | confirmed | — | Muse 满血版 AGENTS.md：主动性学习＋并行派遣＋记忆自整理，一套搞定 |
| [adamczhang/Brilliance](https://github.com/adamczhang/Brilliance) | 92 | MITNC-1.0 | confirmed | C++ | The Windows Home for the Linux Radiance Project.  A local LLM Inference server for RNDA4 / R9700 GPUs build around the .rad container.  Extended support for RX 9070 / 9060XT. |
| [DEVILENMO/Unsupervised-Defect-Detection-Project-Based-on-VAE-GAN-Architecture](https://github.com/DEVILENMO/Unsupervised-Defect-Detection-Project-Based-on-VAE-GAN-Architecture) | 91 | MITNC-1.0 | confirmed | Python | 本项目实现了一种基于 VAE-CycleGAN 的图像重建无监督缺陷检测算法。该算法结合了变分自编码器 (VAE) 和 CycleGAN 的优势，无需标注数据即可检测图像中的缺陷/异常。This project implements an unsupervised defect detection algorithm for image reconstruction based on VAE-CycleGAN. This algorithm combines the advantages of variational autoencoders (VAE) and CycleGAN to detect defects in images without any supervision. |
| [geronimi73/next-sam](https://github.com/geronimi73/next-sam) | 90 | MITNC-1.0 | confirmed | JavaScript | — |
| [cxcscmu/SkillLearnBench](https://github.com/cxcscmu/SkillLearnBench) | 87 | MITNC-1.0 | declared | Python | [COLM'26] SkillLearnBench is the first benchmark for evaluating continual learning methods that automatically generate agent skills. |
| [empero-org/intelligence-archive](https://github.com/empero-org/intelligence-archive) | 87 | MITNC-1.0 | confirmed | Cuda | An archive of everything related to ML/AI research and training. |
| [miaocell/magpie-doubao-work-auth](https://github.com/miaocell/magpie-doubao-work-auth) | 86 | MITNC-1.0 | declared | JavaScript | 无需登录豆包客户端、本机无需下载豆包工作，把豆包工作订阅变成 magpie 上的 9 个模型：豆包 / DeepSeek / Kimi / GLM，带真实倍率与上下文，支持多账号 |
| [yiromo/pytrends-modern](https://github.com/yiromo/pytrends-modern) | 84 | MITNC-1.0 | declared | Python | The Modern Google Trends API - Combining the best features from pytrends, trendspyg, and more. |
| [alien-agent/cs2-macos-patcher](https://github.com/alien-agent/cs2-macos-patcher) | 82 | MITNC-1.0 | confirmed | C# | A small patcher to fix CS2 crashes and incompatibilities under CrossOver on macOS |
| [bychv/dsh-preset-enhance](https://github.com/bychv/dsh-preset-enhance) | 82 | MITNC-1.0 | confirmed | JavaScript | SillyTavern preset mode, macro engine and editor for DeepSeek Harness |
| [YuChenLiao/dsh-comfyui-workbench](https://github.com/YuChenLiao/dsh-comfyui-workbench) | 82 | MITNC-1.0 | confirmed | JavaScript | MCP server & workbench for ComfyUI (Local + Comfy Cloud / RunningHub) — workflow auto-inference, batch sweep, assets & materials |
| [codealong/codealong](https://github.com/codealong/codealong) | 81 | MITNC-1.0 | confirmed | Rust | Every coding agent you run, in one window: macOS and Linux app for Claude Code, Codex, OpenCode, Antigravity and Cursor, across your accounts and machines. |
| [erogol/QuoraDQBaseline](https://github.com/erogol/QuoraDQBaseline) | 80 | MITNC-1.0 | declared | Python | Baseline solution to Quora Duplicate Question dataset. |
| [delip/autorubric](https://github.com/delip/autorubric) | 79 | MITNC-1.0 | confirmed | Python | A Python library encapsulating best practices for rubric-based evaluation of LLM/VLM outputs using AI judges such as LLMs and decision models. |
| [paoloinverse/bistatic_interference_radar_esp](https://github.com/paoloinverse/bistatic_interference_radar_esp) | 76 | MITNC-1.0 | declared | C++ | Use the ESP32 wifi 802.11 radio as a bistatic radar based on multipath interference. Will detect human intruders when they cross the path between the ESP32 and other access points or wifi clients or freely move inside rooms / apartments.. |
| [encyc/vibe-trading](https://github.com/encyc/vibe-trading) | 74 | MITNC-1.0 | declared | Python | — |
| [StephenGenusa/DCPCrypt](https://github.com/StephenGenusa/DCPCrypt) | 73 | MITNC-1.0 | confirmed | Pascal | Cryptographic Component Library |
| [lprensoft/antlane](https://github.com/lprensoft/antlane) | 71 | MITNC-1.0 | declared | Rust | Windows per-app transparent proxy & persistent WFP Kill Switch with built-in Mihomo core, subprocess inheritance, transparent DNS, WSL 2 & CLI launcher — no TUN, no MITM. \| Windows 内核级分应用透明代理与 WFP 持久网络锁：内置内核、子进程继承、透明 DNS、WSL 2 与命令行代理，无需 TUN 与根证书。 |
| [songoao25/dsh-bottom-info-bar](https://github.com/songoao25/dsh-bottom-info-bar) | 67 | MITNC-1.0 | declared | JavaScript | DeepSeek Harness (DSH) plugin: replaces the stats row under the composer with provider and model, balance or subscription quota, peak/off-peak pricing, and session spend. |
| [eaonlabs/eaon-desktop](https://github.com/eaonlabs/eaon-desktop) | 66 | MITNC-1.0 | confirmed | TypeScript | An AI desktop app that runs on your own keys. Chat with any model, let always-on Workers take jobs off your plate, and run every coding agent side by side. |
| [JimChengLin/AsyncDB](https://github.com/JimChengLin/AsyncDB) | 66 | MITNC-1.0 | declared | Python | Coroutine + AsyncIO + B-Tree = AsyncDB |
| [uiautodev/uiautodev](https://github.com/uiautodev/uiautodev) | 66 | MITNC-1.0 | confirmed | Go | uiautodev official repo |
| [charlesAcmen/live-stream-danmaku](https://github.com/charlesAcmen/live-stream-danmaku) | 65 | MITNC-1.0 | confirmed | Go | 🚀 高性能直播弹幕后端 — Go+Redis+Kafka，单机6万连接/150万QPS广播，解决高并发连接、广播风暴、削峰填谷与分布式数据一致性 |
| [LuoPoJunZi/TG2Cloud](https://github.com/LuoPoJunZi/TG2Cloud) | 65 | MITNC-1.0 | confirmed | Python | 自托管的 Telegram 文件转存工具，支持 Linux 一键部署，通过 rclone 和 CloudDrive2/OpenList WebDAV 将文件保存到自有云存储。 |
| [pashippercode/README.MaDe](https://github.com/pashippercode/README.MaDe) | 65 | MITNC-1.0 | confirmed | JavaScript | cubk skill generated with 101.0000% AI |
| [ShaderFallback/Outlook_CalendarWeather_ePaper](https://github.com/ShaderFallback/Outlook_CalendarWeather_ePaper) | 65 | MITNC-1.0 | confirmed | Python | 7.5 ePaper Waveshare Outlook WeatherStation 墨水屏台历 |
| [HeiGeAi/deepseek-harness-skin](https://github.com/HeiGeAi/deepseek-harness-skin) | 64 | MITNC-1.0 | confirmed | TypeScript | DeepSeek Harness 换肤系统：21 套内置皮肤 + 一张图生成整套配色的自定义皮肤。数据源驱动，保对比度推导，构建期校验可读性。 |
| [JimChengLin/JimCollection](https://github.com/JimChengLin/JimCollection) | 64 | MITNC-1.0 | declared | Python | Algorithms and Other Things |
| [Ling-G/byd-vehicle-control](https://github.com/Ling-G/byd-vehicle-control) | 62 | MITNC-1.0 | confirmed | C | BYD proximity unlock & vehicle control suite: Android app (Watch QR + BLE/Cloud), ESP32-C3 + 4G Legacy BLE firmware, and self-hosted gateway |
| [wangxr0526/EasIFA](https://github.com/wangxr0526/EasIFA) | 61 | MITNC-1.0 | confirmed | Jupyter Notebook | Code of “Multi-Modal Deep Learning Enables Ultrafast and Accurate Annotation of Enzymatic Active Sites” |
| [binghe1980/Antigravity-ZH-CN-Patch](https://github.com/binghe1980/Antigravity-ZH-CN-Patch) | 60 | MITNC-1.0 | declared | JavaScript | Google Antigravity 桌面客户端深度中文汉化补丁与跨平台安装工具（原创部分 MITNC-1.0，上游保留原许可） |
| [rushiforai/morphe-archive](https://github.com/rushiforai/morphe-archive) | 58 | MITNC-1.0 | confirmed | Java | An auto-generated, continuously updated index of every GitHub or GitLab repository that publishes a Morphe (.mpp) patch bundle. |
| [mzbac/zimage.swift](https://github.com/mzbac/zimage.swift) | 57 | MITNC-1.0 | confirmed | Swift | — |
| [Hellisotherpeople/DebateSum](https://github.com/Hellisotherpeople/DebateSum) | 56 | MITNC-1.0 | declared | Python | Corresponding code repo for the paper at COLING 2020 - ARGMIN 2020: "DebateSum: A large-scale argument mining and summarization dataset" |
| [Burntgogi/ai-slop-thresher](https://github.com/Burntgogi/ai-slop-thresher) | 55 | MITNC-1.0 | confirmed | Python | AI Slop 탈곡기: 이 글은 흥미롭지 않습니다. 한국어 글의 AI 말투와 과잉 설명을 다듬는 Codex 스킬. |
| [NekroAI/one-tracker](https://github.com/NekroAI/one-tracker) | 55 | MITNC-1.0 | confirmed | TypeScript | One Tracker · AI 模型价格比较/追踪 \| Aggregates OneHub/NewAPI/OneAPI, token normalization, auto best vendor; filters/sort/analytics · Cloudflare/Hono/React/D1/Drizzle |
| [HsuJv/vnc-rs](https://github.com/HsuJv/vnc-rs) | 52 | MITNC-1.1 | confirmed | Rust | An asynchronous implementation of VNC client side protocol |
| [tyrchen/rust-lib-template](https://github.com/tyrchen/rust-lib-template) | 52 | MITNC-1.0 | declared | Rust | My goto template for rust projects, with pre-commit, gh action for CI and cursor rules for vibe coding! |
| [AeroVILab-AHU/RRSHID](https://github.com/AeroVILab-AHU/RRSHID) | 50 | MITNC-1.0 | declared | Python | [TGRS 2025] Real-World Remote Sensing Image Dehazing: Benchmark and Baseline |
| [wahyd4/knowledge](https://github.com/wahyd4/knowledge) | 49 | MITNC-1.0 | declared | CSS | The IT things I've learned  |
| [andersc/fastqueue2](https://github.com/andersc/fastqueue2) | 48 | MITNC-1.0 | confirmed | C++ | Yet another blazingly fast SPSC queue. |
| [Burntgogi/kar-plain](https://github.com/Burntgogi/kar-plain) | 48 | MITNC-1.0 | confirmed | HTML | A compact Codex skill for explanations in Korean or English: prose, diagrams, web pages, and videos. |
| [DT27/Slanted](https://github.com/DT27/Slanted) | 47 | MITNC-1.0 | declared | CSS | Slanted Typecho Theme |
| [meakbiyik/torchcache](https://github.com/meakbiyik/torchcache) | 47 | MITNC-1.0 | declared | Python | Cache PyTorch module outputs on-the-fly |
| [Atlas3DSS/Character-Creation](https://github.com/Atlas3DSS/Character-Creation) | 46 | MITNC-1.0 | confirmed | Python | Character Creation Through Strategic Ablation — Permanently ablating personality steering vectors into LLM weights using contrastive activation extraction and benchmark-driven optimization |
| [Foxfire1st/agents-remember](https://github.com/Foxfire1st/agents-remember) | 46 | MITNC-1.0 | confirmed | Python | Git-verified memory and intent review for AI coding agents. Anchors invariants, decisions, and proofs to code via tree-sitter and blocks changes when code and memory drift. MCP server for Claude Code, Codex & more. |
| [JianYang-Lab/MeDuSA](https://github.com/JianYang-Lab/MeDuSA) | 46 | MITNC-1.0 | confirmed | R | MeDuSA is a fine-resolution cellular deconvolution method that leverages scRNA-seq data as a reference to estimate cell-state abundance in bulk RNA-seq data.  |
| [ltlly/MikuTrace](https://github.com/ltlly/MikuTrace) | 46 | MITNC-1.0 | declared | Rust | Android ARM64 真机指令级 trace 全栈: Frida Stalker 采集 + WebUI + AI 友好 query 接口. 实测稳跑 200 万+ 条 cold-path. |
| [miracleEverywhere/dst-management-platform-desktop](https://github.com/miracleEverywhere/dst-management-platform-desktop) | 46 | MITNC-1.0 | declared | Vue | 一个桌面App，可管理多个DMP |
| [mzbac/swift-mlx-server](https://github.com/mzbac/swift-mlx-server) | 46 | MITNC-1.0 | declared | Swift | — |
| [Phoeky/dsh-scnet-connect](https://github.com/Phoeky/dsh-scnet-connect) | 46 | MITNC-1.0 | confirmed | JavaScript | 把 SCNet 模型接入 DeepSeek Harness，可免客户端登录，使用免费模型（SCNet-Max，基座基本可确定为 DeepSeek Flash） |
| [deltartificial/mev-snipping-copytrader-go](https://github.com/deltartificial/mev-snipping-copytrader-go) | 45 | MITNC-1.0 | confirmed | Go | 🥪 Snipe new tokens bought by the most powerful MEV bots (Sandwitch, Arbitrage, Snipping) in Go on EVM networks. |
| [rayhanadev/tether](https://github.com/rayhanadev/tether) | 45 | MITNC-1.0 | confirmed | HTML | A game of pure destruction |
| [weiyangzen/b3ehive](https://github.com/weiyangzen/b3ehive) | 45 | MITNC-1.0 | declared | Python | OpenClaw Skills Plugin |
| [CrackerCat/feed](https://github.com/CrackerCat/feed) | 44 | MITNC-1.0 | declared | Python | — |
| [kkoi123/dadianhua](https://github.com/kkoi123/dadianhua) | 44 | MITNC-1.0 | confirmed | C | — |
| [shigabeev/russian_tts_normalization](https://github.com/shigabeev/russian_tts_normalization) | 44 | MITNC-1.0 | declared | Python | Fast Russian Text normalization for TTS using only RegEx. |
| [Boom5426/Awesome-Weight-Space-Programming](https://github.com/Boom5426/Awesome-Weight-Space-Programming) | 43 | MITNC-1.0 | declared | HTML | A curated collection of Weight-Space Programming and weight-centric research, covering weight understanding, generation, editing, merging, transfer, and continual learning. |
| [cocodedk/loop-engineering](https://github.com/cocodedk/loop-engineering) | 43 | MITNC-1.0 | declared | Shell | A fact-checked knowledge base on Boris Cherny's 'loop' methodology for running Claude Code. |
| [Astro-Sean/autophot](https://github.com/Astro-Sean/autophot) | 42 | MITNC-1.0 | confirmed | Python | The AUTOmated Photometry Of Transients (AutoPhOT) is a novel automated pipeline that is designed for rapid, publication-quality photometry of transients. |
| [Swipa5fox/Win11Debloat-zh](https://github.com/Swipa5fox/Win11Debloat-zh) | 41 | MITNC-1.0 | confirmed | PowerShell | Win11Debloat 中文增强版：清理微软全家桶 / 关遥测 / 清广告 / 关自动更新 / 独特功能：帮你彻底移除 Microsoft Defender 安全中心 |
| [erogol/KLP_KMEANS](https://github.com/erogol/KLP_KMEANS) | 39 | MITNC-1.0 | confirmed | Python | Very fast Clustering with Kohonen Learning Procedure KMEANS based on NUMPY, SCIPY or THEANO  |
| [freelxs/XsPlayer](https://github.com/freelxs/XsPlayer) | 39 | MITNC-1.0 | confirmed | Go | macOS player for JSTV/CatPawOpen 猫源 protocol (Go + MyGo) |
| [Qua-Drant/Tideline](https://github.com/Qua-Drant/Tideline) | 39 | MITNC-1.0 | confirmed | TypeScript | Tideline (潮线) · Obsidian 里的手绘航海工作台 |
| [iBobbyTS/HoYoLabStickerDownload](https://github.com/iBobbyTS/HoYoLabStickerDownload) | 38 | MITNC-1.0 | confirmed | Python | 爬取和整理HoYoLab（米游社）上的表情包。（会尽快更新的） |
| [Linmord/ypm-plugin-lingaiyuelx](https://github.com/Linmord/ypm-plugin-lingaiyuelx) | 38 | MITNC-1.0 | confirmed | JavaScript | 小林的音源扩展 - YesPlayMusic 插件：多平台用户数据 （网易云、QQ音乐）+ 洛雪音源能力支持 |
| [weiyangzen/mbti-coding-agents](https://github.com/weiyangzen/mbti-coding-agents) | 38 | MITNC-1.0 | declared | JavaScript | Precisely define coding agents with different LLM parameters. |
| [yangyanlei-jiang/BranchTrace](https://github.com/yangyanlei-jiang/BranchTrace) | 38 | MITNC-1.0 | declared | JavaScript | 从 API 出发，沿调用链审查 Git 变更。Visualize Git diffs as call graphs. Review branch changes and AI-generated edits locally on macOS and Windows. MITNC-1.0. |
| [alloevil/weibo-chat-auto](https://github.com/alloevil/weibo-chat-auto) | 37 | MITNC-1.0 | confirmed | JavaScript | 微博群聊消息自动归档 · 原生桌面应用（应用内扫码登录）+ 本地可视化查看器，含 AI 每日摘要与 Agentic 问答 |
| [fluxo-kt/fluxo](https://github.com/fluxo-kt/fluxo) | 37 | MITNC-1.1 | confirmed | Kotlin | Fluxo: Simple yet super powerful state-management framework for Kotlin Multiplatform and Android (MVI/MVVM+) |
| [StephenGenusa/Crestron-Device-Documenter](https://github.com/StephenGenusa/Crestron-Device-Documenter) | 37 | MITNC-1.0 | confirmed | Python | Generate HTML Documentation for Normal, Hidden and Unpublished Crestron Device Commands |
| [gottyduke/Elin.Plugins](https://github.com/gottyduke/Elin.Plugins) | 36 | MITNC-1.0 | confirmed | C# | C# plugins for Elin |
| [cxcscmu/IdeaTaste](https://github.com/cxcscmu/IdeaTaste) | 35 | MITNC-1.0 | declared | Python | [ICLR'27] IdeaTaste - A benchmark for research taste: let LLM agents propose research ideas, then check how many of them the research area actually went on to do. |
| [HsuJv/webgateway](https://github.com/HsuJv/webgateway) | 35 | MITNC-1.1 | confirmed | Rust | vnc/rdp/ssh webclient implemented by rust/wasm |
| [Augus1999/mol2chemfigPy3](https://github.com/Augus1999/mol2chemfigPy3) | 34 | MITNC-1.0 | confirmed | Python | (ARCHIVED) The Python 3 version of mol2chemfig package. 🛠️pip install mol2chemfigPy3 |
| [Blank2007/DroidExtend](https://github.com/Blank2007/DroidExtend) | 34 | MITNC-1.1 | confirmed | Rust | 用一根 USB 数据线把安卓手机/平板变成 Windows 的第二块显示器——是真扩展桌面而不是投屏镜像。上屏延迟实测 15 ms（p50），支持触摸反控，拔线即摘屏。全部源代码由 AI 编写。 |
| [mnhkahn/gogogo](https://github.com/mnhkahn/gogogo) | 34 | MITNC-1.0 | declared | Go | godoc https://godoc.org/github.com/mnhkahn/gogogo |
| [Tokinx/cf-server-monitor-theme-emerald](https://github.com/Tokinx/cf-server-monitor-theme-emerald) | 34 | MITNC-1.0 | confirmed | Vue | Emerald Theme for CF Server Monitor based on Vue 3 + Vite + Shadcn/UI + TailwindCSS-V4 |
| [ALange/SmartGateway](https://github.com/ALange/SmartGateway) | 33 | MITNC-1.0 | confirmed | Python | Smart dockerized router/gateway for OpenAI-compatible LLM endpoints |
| [deltartificial/vulcan](https://github.com/deltartificial/vulcan) | 33 | MITNC-1.0 | confirmed | Rust | Ultra-strict Rust template for financial and blockchain systems. TigerStyle, enforced. |
| [gregor-tokarev/request-eagle](https://github.com/gregor-tokarev/request-eagle) | 33 | MITNC-1.0 | declared | Rust | Native, source-available API client for macOS, Windows and Linux: a Postman alternative written in Rust that keeps requests as Git-friendly TOML files on your disk, with scripts, Vim mode, an agent panel for Claude Code, Codex or OpenCode, and a CLI for agents. |
| [nagisanzenin/effortmining](https://github.com/nagisanzenin/effortmining) | 33 | MITNC-1.0 | confirmed | Python | Benchmark-calibrated per-subagent reasoning effort for Claude Code. Classify the subtask, dispatch the cheapest tier a blind grader still accepts. Pilot-proven: -64.7% tokens vs effort inheritance at equal quality. |
| [yehya/express-longpoll](https://github.com/yehya/express-longpoll) | 33 | MITNC-1.1 | confirmed | JavaScript | Lightweight long polling for express.js |
| [Cznorth/winkterm](https://github.com/Cznorth/winkterm) | 32 | MITNC-1.0 | confirmed | Python | AI that shares your terminal session. Open-source AI terminal where the AI types commands directly into your shell, not just suggests them. SSH, Docker, BYO LLM. |
| [ddddavid-he/bing-wallpaper-fetcher](https://github.com/ddddavid-he/bing-wallpaper-fetcher) | 32 | MITNC-1.0 | declared | Python | Automatically download bing wallpaper at a resolution of 4K+ |
| [Pyruslili/KaomojiDrawerKit](https://github.com/Pyruslili/KaomojiDrawerKit) | 32 | MITNC-1.0 | confirmed | Swift | A customizable SwiftUI kaomoji drawer for chat composers. |
| [yuboxie/chime](https://github.com/yuboxie/chime) | 32 | MITNC-1.0 | declared | — | A dataset for Chinese Internet meme explanation |
| [AntheaLaffy/SCAU-learn](https://github.com/AntheaLaffy/SCAU-learn) | 31 | MITNC-1.0 | confirmed | TypeScript | 华南农业大学期中试卷 / 期末试卷收录 ~ 专业不限 |
| [gymaira1990-jpg/Mnemosyne-OS](https://github.com/gymaira1990-jpg/Mnemosyne-OS) | 31 | MITNC-1.0 | confirmed | Python | 🏛️ Memory OS for AI agents — every conversation becomes a catalog card (archive no · entities · evidence · trace back to the transcript). Four-channel recall, server-side butler, daily diary. Self-hosted. / 认知型记忆操作系统 · 长期记忆 · 自托管 |
| [kirafishy/OCFreeRelay](https://github.com/kirafishy/OCFreeRelay) | 31 | MITNC-1.0 | confirmed | TypeScript | — |
| [ou524u/PKUOttoElective2026Spring](https://github.com/ou524u/PKUOttoElective2026Spring) | 31 | MITNC-1.0 | confirmed | Python | — |
| [shuqi2077/RUDA](https://github.com/shuqi2077/RUDA) | 31 | MITNC-1.0 | confirmed | Rust | https://shuqi2077.github.io/RUDA/ Rust Full GPU computing stack |
| [nanogenomic/anti-rattle](https://github.com/nanogenomic/anti-rattle) | 30 | MITNC-1.0 | confirmed | Python | — |
| [opsonusdh/Termux-AI](https://github.com/opsonusdh/Termux-AI) | 30 | MITNC-1.0 | confirmed | Python | Agentic AI in Termux using various api key. A non-prebuilt harness that you can break into. Customize your harness as you want. Endless possibilities.  |
| [wjtianze/wkreader-unlocker](https://github.com/wjtianze/wkreader-unlocker) | 30 | MITNC-1.0 | declared | JavaScript | 新科学文库 PDF 破解器：将 WKReader 新版加密 PDF 导出为普通 PDF，支持批量处理，持续维护。 |
| [zoubohao/CompleteBin](https://github.com/zoubohao/CompleteBin) | 30 | MITNC-1.0 | confirmed | Python | The binning tool with dynamic contrastive learning and deep language model |
| [0x5826/QNAP-QHora-301w-Guide](https://github.com/0x5826/QNAP-QHora-301w-Guide) | 29 | MITNC-1.0 | declared | Python | QNAP 301w 免拆机刷QSDK教程 |
| [alwaysmy/CH32V30x_FT2232H_XilinxJtagCable](https://github.com/alwaysmy/CH32V30x_FT2232H_XilinxJtagCable) | 29 | MITNC-1.0 | confirmed | C | 一个基于ch32v305/307模拟的ft2232h/ft232h调试器，可用于Vivado。   A debugger based on CH32V305/307 that emulates FT2232H/FT232H for FPGA programming  in Vivado. |
| [amenorira/lora-scripts-anima](https://github.com/amenorira/lora-scripts-anima) | 29 | MITNC-1.0 | confirmed | JavaScript | Local LoRA training GUI for Anima, SDXL, MOSS-Image and Krea 2, powered by sd-scripts, musubi-tuner and LyCORIS. |
| [danvei233/xiaoheiFS](https://github.com/danvei233/xiaoheiFS) | 29 | MITNC-1.0 | declared | Vue | 小黑云主机自动化财务系统 |
| [EatonZhou/the-fourth-institute](https://github.com/EatonZhou/the-fourth-institute) | 29 | MITNC-1.0 | confirmed | Python | — |
| [fsender/BiliTicketMonitor](https://github.com/fsender/BiliTicketMonitor) | 29 | MITNC-1.1 | confirmed | C++ | A Bilibili Ticket Monitor use C++. Extendable. |
| [Hellisotherpeople/Active-Explainable-Classification](https://github.com/Hellisotherpeople/Active-Explainable-Classification) | 29 | MITNC-1.0 | declared | Python | A set of tools for leveraging pre-trained embeddings, active learning and model explainability for effecient document classification |
| [Lanxe-QwQ/DSH-SEP](https://github.com/Lanxe-QwQ/DSH-SEP) | 29 | MITNC-1.0 | declared | TypeScript | DEEPSEEK HARNESS SYSTEM ENHANCEMENT PACKAGE — Windows Beta. Memory, controlled updates, recovery and plugin enhancements for DeepSeek Harness. SEP originals: MITNC-1.0. |
| [Pyruslili/tmux-shared-session-notes](https://github.com/Pyruslili/tmux-shared-session-notes) | 29 | MITNC-1.0 | confirmed | — | 从 tmux 抓屏到共享 Session：保留原生 TUI 的 AI Agent 架构迁移笔记与方案对比。   |
| [blackfox113/censorshipbypassguide](https://github.com/blackfox113/censorshipbypassguide) | 28 | MITNC-1.0 | confirmed | Shell | Censorship Bypass Guide |
| [mzbac/qwen.image.swift](https://github.com/mzbac/qwen.image.swift) | 28 | MITNC-1.0 | confirmed | Swift | — |
| [paraxaQQ/canary](https://github.com/paraxaQQ/canary) | 28 | MITNC-1.0 | declared | Python | Deterministic, read-only static auditor for GGUF models: behavioral chat-template backdoors + SSTI, tokenizer, config, and model-card surfaces - never renders, never loads weights. 192,032 repos, 137,698 templates analyzed, 0 reviewed false-positive FAILs. |
| [x66ccff/PSRN](https://github.com/x66ccff/PSRN) | 28 | MITNC-1.0 | confirmed | Python | [𝐍𝐚𝐭𝐮𝐫𝐞 𝐂𝐨𝐦𝐩𝐮𝐭𝐚𝐭𝐢𝐨𝐧𝐚𝐥 𝐒𝐜𝐢𝐞𝐧𝐜𝐞] ⚡️ PSE/PSRN: Fast and efficient symbolic expression discovery through parallelized symbolic enumeration. Evaluates millions of expressions simultaneously on GPU with automated subtree reuse. |
| [daveshap/Recreate_ChatGPT](https://github.com/daveshap/Recreate_ChatGPT) | 26 | MITNC-1.0 | confirmed | — | "I used the ChatGPT to destroy the ChatGPT" - Idk Thanos or something |
| [LiinkPK/Dissidia012-PC](https://github.com/LiinkPK/Dissidia012-PC) | 26 | MITNC-1.0 | declared | — | A native PC HD Remaster of Dissidia 012 Final Fantasy made entirely in C++ |
| [shuaistack/umi-react-admin](https://github.com/shuaistack/umi-react-admin) | 26 | MITNC-1.0 | declared | TypeScript | umi max , React , antd5.x , tailwindcss , CSS in JS , TypeScript , ProComponents 编写的模版项目 |
| [sxyzc233/Phigros_HarmonyOS_adapter](https://github.com/sxyzc233/Phigros_HarmonyOS_adapter) | 26 | MITNC-1.0 | confirmed | C++ | — |
| [TashanGKD/tashan-research-skills](https://github.com/TashanGKD/tashan-research-skills) | 26 | MITNC-1.0 | declared | Python | Academic research skills for literature review, evidence checking, writing, slides, figures, and research workflows. |
| [giftedunicorn/dmooji](https://github.com/giftedunicorn/dmooji) | 25 | MITNC-1.0 | confirmed | JavaScript | Dmooji 弹幕君是一款革命性的 Chrome 扩展，它将流行的弹幕文化带到了 YouTube 直播和视频中。通过实时弹幕覆盖和 AI 功能，Dmooji 为内容创作者和观众创造了更动态、更互动的观看体验。无论是观看直播还是发送弹幕，Dmooji 都能让你的 YouTube 体验更加丰富有趣。 |
| [Hellisotherpeople/Python-Cooperative-Synapse-NeuroEvolution](https://github.com/Hellisotherpeople/Python-Cooperative-Synapse-NeuroEvolution) | 25 | MITNC-1.0 | declared | Python | A Python implementation of the "CoSyne" algorithim, as described in this paper: https://pdfs.semanticscholar.org/966e/41903b4aff42601a188bd7b26d71ef120d11.pdf |
| [nanogenomic/ferrotorch](https://github.com/nanogenomic/ferrotorch) | 25 | MITNC-1.0 | confirmed | Rust | — |
| [Boom5426/MHFAN](https://github.com/Boom5426/MHFAN) | 24 | MITNC-1.0 | confirmed | Python | Cell localization and counting: 1) Exponential Distance Transform Maps for Cell Localization; 2) Multi-scale Hypergraph-based Feature Alignment Network for Cell Localization; 3) Lite-UNet: A lightweight and efficient network for cell localization |
| [coleleavitt/unlace](https://github.com/coleleavitt/unlace) | 24 | MITNC-1.0 | declared | Rust | An open-source decompiler in Rust made for the AI era  |
| [ddddavid-he/LaTeXTemplate_ActaPhysicaSinica](https://github.com/ddddavid-he/LaTeXTemplate_ActaPhysicaSinica) | 24 | MITNC-1.0 | declared | TeX | 物理学报（Acta Physica Sinica）的LaTeX模板 |
| [gracefullight/docusaurus-plugins](https://github.com/gracefullight/docusaurus-plugins) | 24 | MITNC-1.0 | confirmed | TypeScript | A collection of Docusaurus plugins for analytics, chat, ads, error tracking, copy-as-markdown, and more. |
| [gregor-tokarev/cubicdone](https://github.com/gregor-tokarev/cubicdone) | 24 | MITNC-1.0 | confirmed | Vue | — |
| [miracleEverywhere/dst-management-platform-docs](https://github.com/miracleEverywhere/dst-management-platform-docs) | 24 | MITNC-1.0 | declared | Vue | dst-management-platform-api项目的帮助文档 |
| [newdee/unifyterm](https://github.com/newdee/unifyterm) | 24 | MITNC-1.0 | confirmed | Rust | One terminal for Windows, macOS and Linux: the same Unix commands everywhere, a command history you can search as you type, pictures and markdown in the terminal, built for agents. |
| [unilabsim/unisim](https://github.com/unilabsim/unisim) | 24 | MITNC-1.0 | declared | Python | Unified physics backend contracts and adapters for UniLab and engine benchmarks |
| [8cheh/EAI-Lab](https://github.com/8cheh/EAI-Lab) | 23 | MITNC-1.0 | confirmed | Python | 具身智能实验室 Embodied AI Laboratory — 面向机器人教学与入门科研的 Windows 桌面应用：MuJoCo 物理仿真 + RGB-D 视觉 + 行为克隆/PPO 强化学习全链路闭环 |
| [gabrielkoo/tailscale-config-for-ai-services](https://github.com/gabrielkoo/tailscale-config-for-ai-services) | 23 | MITNC-1.1 | confirmed | JavaScript | About Using OpenAI ChatGPT / Google Gemini / Anthropic Claude / Amazon Bedrock with Tailscale with an app connector, from an unrestricted region. |
| [nixi-agent/vrchat-livetranslate](https://github.com/nixi-agent/vrchat-livetranslate) | 23 | MITNC-1.0 | confirmed | Python | VRChat 实时同声传译：语音 → chatbox 气泡 + SteamVR 手腕屏字幕（阿里百炼 qwen3.8-livetranslate 端到端） |
| [parchlinuxb/namban](https://github.com/parchlinuxb/namban) | 23 | MITNC-1.0 | confirmed | Python | — |
| [a1659746547/LibrarySearch](https://github.com/a1659746547/LibrarySearch) | 22 | MITNC-1.0 | confirmed | Rust | Altium Designer 开源元件库插件。在设计界面内搜索在线元件和本地库，获取原理图符号、PCB 封装及可用的 3D 模型。 |
| [erogol/ngi](https://github.com/erogol/ngi) | 22 | MITNC-1.0 | declared | Rust | Fast trigram-indexed regex search for codebases — 2-6x faster than ripgrep |
| [RunzeXu1314/FFI-Net](https://github.com/RunzeXu1314/FFI-Net) | 22 | MITNC-1.0 | confirmed | Python | A deep-learning program, called fast fluorescent identification network (FFI-Net), is designed to fast identify the fluorescent components in the single 3D-EEM spectrum. |
| [veysiadn/TMC2209_STM32](https://github.com/veysiadn/TMC2209_STM32) | 22 | MITNC-1.0 | confirmed | C | — |
| [wangshihao0726-lang/bmw-cic-sport-data](https://github.com/wangshihao0726-lang/bmw-cic-sport-data) | 22 | MITNC-1.0 | confirmed | C | Strictly read-only native BMW CIC live telemetry plugin (E-series & F-series) — Coolant/Oil/RPM/Voltage/Fuel, status-bar slot & splitscreen, zero-brick boot-guard, CarPlay coexistence (MITNC-NC-1.0) |
| [whitelilydragon/ShangMuArchitect](https://github.com/whitelilydragon/ShangMuArchitect) | 22 | MITNC-1.1 | confirmed | Game Maker Language | Downloads, issue tracker, and localization files for the unofficial fan game, Freedom Planet Architect |
| [zhiruizz/DS-LoRA](https://github.com/zhiruizz/DS-LoRA) | 22 | MITNC-1.1 | confirmed | Python | Implementation of "Depth-Selective LoRA: Augmenting Mixture-of-Recursions with Sparse Low-Rank Adaptation". |
| [BenjaminAbt/Unio](https://github.com/BenjaminAbt/Unio) | 21 | MITNC-1.0 | confirmed | C# | High-performance discriminated unions for C# |
| [marcotam2002/geounips](https://github.com/marcotam2002/geounips) | 21 | MITNC-1.0 | declared | Python | [AAAI 2026 Oral]  Official Implementation of "Geometry Meets Light: Leveraging Geometric Priors for Universal Photometric Stereo under Limited Multi-Illumination Cues" |
| [mzbac/kooka-server](https://github.com/mzbac/kooka-server) | 21 | MITNC-1.0 | confirmed | Python | mlx-lm server wrapper for agentic harness |
| [Winlpl/SnailQuickSearch](https://github.com/Winlpl/SnailQuickSearch) | 21 | MITNC-1.0 | confirmed | C++ | 跨平台本地文件即时搜索工具（Windows / Linux / macOS）· Cross-platform instant file search with full-disk indexing, search-as-you-type, @一句话 Chinese NL queries, grouping & plugins. Qt 6 + C++20, MIT + NO CLAUDE (MITNC-1.0) source-available. |
| [aalexren/me-python-concurrency-with-asyncio](https://github.com/aalexren/me-python-concurrency-with-asyncio) | 20 | MITNC-1.0 | confirmed | Python | [Book] Python Concurrency With Asyncio by Matthew Fowler |
| [BroWo1/Dropdeck](https://github.com/BroWo1/Dropdeck) | 20 | MITNC-1.0 | declared | Swift | A customizable deck of cards app for your Mac’s menu bar. |
| [fsender/emw3_v1](https://github.com/fsender/emw3_v1) | 20 | MITNC-1.1 | confirmed | C | Version 1 Release of my EMW3 Clock. The one before is just for debug build abd used with old libraries. |
| [isaacus-dev/pristine-sdk](https://github.com/isaacus-dev/pristine-sdk) | 20 | MITNC-1.0 | declared | Python | Turn any OpenAPI spec into a pristine SDK. |
| [kirafishy/ST-Character-Manager](https://github.com/kirafishy/ST-Character-Manager) | 20 | MITNC-1.0 | confirmed | JavaScript | — |
| [LeoLin990405/oral-interview-transcription-skill](https://github.com/LeoLin990405/oral-interview-transcription-skill) | 20 | MITNC-1.0 | confirmed | Python | A methodology-grounded pipeline that de-oralizes verbatim oral-history and podcast interview transcripts into faithful, reviewable Pass 1 drafts. · 方法论驱动的口述史 / 播客访谈逐字稿去口语化流水线，产出忠实、可复核的 Pass 1 整理稿。 |
| [MehverSynRGB/BiliBili-EasyCopy](https://github.com/MehverSynRGB/BiliBili-EasyCopy) | 20 | MITNC-1.0 | confirmed | JavaScript | [ 简体中文 ] 去掉B站专栏中复制文本时的水印。 |
| [mzbac/voxtral-mini.swift](https://github.com/mzbac/voxtral-mini.swift) | 20 | MITNC-1.0 | declared | Swift | — |
| [OpenAgentsInc/psionic](https://github.com/OpenAgentsInc/psionic) | 20 | MITNC-1.0 | declared | Jai | Psionic — pure-Coax ML inference & training engine (Metal 4 / CUDA / CPU) |
| [padge01/xteink-pokemon-game](https://github.com/padge01/xteink-pokemon-game) | 20 | MITNC-1.0 | declared | C++ | An unofficial reading-powered Pokemon companion game for the Xteink X3, built on CrossInk. |
| [shaneconner/fold](https://github.com/shaneconner/fold) | 20 | MITNC-1.0 | confirmed | JavaScript | Lossless context folding for the Pi coding agent: only the oldest context changes; the fresh window stays untouched. |
| [sunyulin0421/AudioSet-R](https://github.com/sunyulin0421/AudioSet-R) | 20 | MITNC-1.0 | declared | Python | Official implementation: "AudioSet-R: A Refined AudioSet with Multi-Stage LLM Label Reannotation" |
| [WeiErLiTeo/MotionCraft](https://github.com/WeiErLiTeo/MotionCraft) | 20 | MITNC-1.0 | confirmed | Kotlin | An Android app for viewing, converting, and creating Live Photos / Motion Photos. |
| [better-er/dsh-cache-billing](https://github.com/better-er/dsh-cache-billing) | 19 | MITNC-1.0 | declared | TypeScript | 「DSH·缓存账单」：上下文圆环弹层里实时算账——当前步/当前轮/会话累计三块明细，缓存命中/未命中/输出各带 token 与金额，峰谷自动计价，第三方中转照常记账，专治『缓存命中率 100% 却越用越贵』 |
| [byJoey/hermesctl](https://github.com/byJoey/hermesctl) | 19 | MITNC-1.0 | declared | Shell | Interactive control panel for Nous Hermes Agent (Bash + gum), CLIProxy-style API menu |
| [gabrielkoo/bedrock-access-gateway-function-url](https://github.com/gabrielkoo/bedrock-access-gateway-function-url) | 19 | MITNC-1.1 | confirmed | Shell | OpenAI-Compatible RESTful APIs for Amazon Bedrock, modified from the original "bedrock-access-gateway" project for not using ALB, so that one could deploy and use it under a pay as you go model WITH NO FIXED COSTS. |
| [HeiGeAi/opc-team](https://github.com/HeiGeAi/opc-team) | 19 | MITNC-1.0 | confirmed | Python | Turn prompt-based agents into auditable ops: state machine, decision log, risk scoring, and memory for Claude Code, OpenClaw, Cursor, Windsurf, and API workflows. |
| [kirafishy/NaiPromptManager](https://github.com/kirafishy/NaiPromptManager) | 19 | MITNC-1.0 | confirmed | TypeScript | — |
| [lemonhall/omni_vad_demo](https://github.com/lemonhall/omni_vad_demo) | 19 | MITNC-1.0 | confirmed | JavaScript | — |
| [mzbac/mlx.voxtral](https://github.com/mzbac/mlx.voxtral) | 19 | MITNC-1.0 | declared | Python | — |
| [qwedc001/Peeper-Board-Generator](https://github.com/qwedc001/Peeper-Board-Generator) | 19 | MITNC-1.0 | declared | Python | An OJ Board Generator |
| [yoruuuchan/claude-desktop-killswitch](https://github.com/yoruuuchan/claude-desktop-killswitch) | 19 | MITNC-1.0 | confirmed | PowerShell | 防止 Claude Desktop 在代理挂掉时从中国大陆 IP 直连 Anthropic —— Windows 防火墙 kill-switch，含零泄漏验证方法 |
| [youben917/CUDA-MOEA](https://github.com/youben917/CUDA-MOEA) | 19 | MITNC-1.1 | confirmed | Cuda | A full CUDA-Stack Infrastructure for Multiple/Many Objective Evolutionary ALgorithms |
| [bot-32142/ContextWeave](https://github.com/bot-32142/ContextWeave) | 18 | MITNC-1.0 | declared | Python | — |
| [duyl328/NetVizor](https://github.com/duyl328/NetVizor) | 18 | MITNC-1.0 | confirmed | C# | See Through Your Network |
| [gabrielkoo/wireguard-configs-for-ai-services](https://github.com/gabrielkoo/wireguard-configs-for-ai-services) | 18 | MITNC-1.1 | confirmed | Python | Using OpenAI ChatGPT / Google Gemini / Anthropic Claude / Amazon Bedrock with WireGuard include tunneling, from an unrestricted region. |
| [liulingfei-1/deepseek-harness-ios](https://github.com/liulingfei-1/deepseek-harness-ios) | 18 | MITNC-1.0 | confirmed | Swift | Native iOS DeepSeek Harness port: BYOK inference, on-device Agent tools, iSH sandbox, Cordis plugins, and trajectory. |
| [pasu/ExamplesforCesium](https://github.com/pasu/ExamplesforCesium) | 18 | MITNC-1.0 | confirmed | Python | My personal examples for Cesium, hopefully may it help you to build this beautiful world~ |
| [tyrchen/wechat-pub-rs](https://github.com/tyrchen/wechat-pub-rs) | 18 | MITNC-1.0 | declared | Rust | — |
| [dhaern/better-opencode-tools](https://github.com/dhaern/better-opencode-tools) | 17 | MITNC-1.0 | confirmed | TypeScript | OpenCode 1.x and 2.x plugins that replace the built-in glob, grep and read tools: bounded output, hard search deadlines and deterministic ordering. |
| [gui-ying233/JustMoeComments](https://github.com/gui-ying233/JustMoeComments) | 17 | MITNC-1.0 | confirmed | JavaScript | 萌娘百科看Lih的镜像站的评论，同时集成了作品讨论的评论 |
| [x0c/agentsync](https://github.com/x0c/agentsync) | 17 | MITNC-1.0 | declared | Go | Sync Claude Code and Cursor rules, skills, and MCP configs from one source of truth. One CLI for Codex, Gemini CLI, and other AI coding agents. |
| [ZgblKylin/KtUtils](https://github.com/ZgblKylin/KtUtils) | 17 | MITNC-1.0 | declared | C++ | Qt Utilities by ZgblKylin. |
| [better-er/dsh-tool-autoexpand](https://github.com/better-er/dsh-tool-autoexpand) | 16 | MITNC-1.0 | declared | TypeScript | 「DSH·工具结果自动展开」：在 DSH Web 界面自动展开工具调用卡片，支持侧边栏开关。标准可安装的 dsh 客户端插件。 |
| [CN-Movn/sopc-skill](https://github.com/CN-Movn/sopc-skill) | 16 | MITNC-1.0 | declared | Python |  Custom skills for SoPC, RTL and MATLAB tooling |
| [fdb02983rhy/dify-pdf-process-plugin](https://github.com/fdb02983rhy/dify-pdf-process-plugin) | 16 | MITNC-1.0 | declared | Python | — |
| [fengkaobanli/Mosoteach-clean](https://github.com/fengkaobanli/Mosoteach-clean) | 16 | MITNC-1.0 | confirmed | Python | 蓝墨云 云班课 刷班课资源 刷资源 辅助 工具 题目提取 题目 |
| [gr33ndata/targem](https://github.com/gr33ndata/targem) | 16 | MITNC-1.0 | declared | Python | A tool to translate from English to Egyptian Arabic |
| [jaroslawhartman/kindle-to-memrise](https://github.com/jaroslawhartman/kindle-to-memrise) | 16 | MITNC-1.1 | confirmed | Python | A script to pull Kindle Vocabulary Builder DB and convert into Memrise course |
| [keinx/AntigravityZH](https://github.com/keinx/AntigravityZH) | 16 | MITNC-1.0 | confirmed | JavaScript | 轻量级、高性能、无侵入式的 Google Antigravity 2.0 桌面端（Windows / macOS） 简体中文汉化启动器。 |
| [KirisameRyan/marisa-magic-shop](https://github.com/KirisameRyan/marisa-magic-shop) | 16 | MITNC-1.0 | confirmed | HTML | — |
| [missdeer/ScreenShare](https://github.com/missdeer/ScreenShare) | 16 | MITNC-1.0 | confirmed | C++ | Windows native screen share to macOS |
| [MoChen-5678/CrosshairOverlay](https://github.com/MoChen-5678/CrosshairOverlay) | 16 | MITNC-1.0 | declared | C# | 外置准星小工具 |
| [no-claude/guard](https://github.com/no-claude/guard) | 16 | MITNC-1.0 | declared | TypeScript | All-in-one zero-dependency CLI & GitHub Action to block Anthropic crawlers, Claude Code agents, and optionally adopt MITNC-1.0 safely. |
| [Ross0907/Vivado-WDB-Waveform-Converter](https://github.com/Ross0907/Vivado-WDB-Waveform-Converter) | 16 | MITNC-1.0 | confirmed | Python | Convert Vivado/VCD/XSim WDB and WCFG waveform databases directly to VCD, CSV, JSON and Excel. GUI, batch conversion, signal filtering and radix controlls. |
| [StephenGenusa/HashCalc](https://github.com/StephenGenusa/HashCalc) | 16 | MITNC-1.0 | confirmed | Pascal | A File Hash Calculator for Win32, Win64 and OS X Written with Delphi XE7 |
| [WHU-ZQH/PANDA](https://github.com/WHU-ZQH/PANDA) | 16 | MITNC-1.0 | confirmed | Python | PANDA: Prompt Transfer Meets Knowledge Distillation for Efficient Model Adaptation |
| [wwxxzz666/Mo-Shen](https://github.com/wwxxzz666/Mo-Shen) | 16 | MITNC-1.0 | declared | Python | 基于langgrahp的多智能体协作小说生成框架，四个专职AI智能体接力完成从创意到成稿的全流程。 |
| [imxtx/PhyAVBench](https://github.com/imxtx/PhyAVBench) | 15 | MITNC-1.0 | declared | Python | Official implementation of PhyAVBench: A Challenging Audio Physics-Sensitivity Benchmark for Physically Grounded Text-to-Audio-Video Generation |
| [miracleEverywhere/dst-management-platform-web](https://github.com/miracleEverywhere/dst-management-platform-web) | 15 | MITNC-1.0 | declared | Vue | dst-management-platform-api项目的前端页面 |
| [monkey-wenjun/ClipVault-Swift](https://github.com/monkey-wenjun/ClipVault-Swift) | 15 | MITNC-1.0 | confirmed | Swift | 一款在macOS 下工作的超级美观大气的粘贴板工具 |
| [newdee/keepane](https://github.com/newdee/keepane) | 15 | MITNC-1.0 | confirmed | Rust | Pane as an actor \| Persistent terminal panes, each with its own inbox: a terminal multiplexer. |
| [Realimote/ClashVergeRev-LiquidGlassTheme](https://github.com/Realimote/ClashVergeRev-LiquidGlassTheme) | 15 | MITNC-1.0 | declared | CSS | Clash Verge Rev · 液态玻璃主题 (Liquid Glass) |
| [StephenGenusa/Crestron-List-Devices-On-Network](https://github.com/StephenGenusa/Crestron-List-Devices-On-Network) | 15 | MITNC-1.0 | confirmed | Python | List Crestron devices on all network interfaces |
| [XiaohaoQvQ/QuickCharge](https://github.com/XiaohaoQvQ/QuickCharge) | 15 | MITNC-1.0 | declared | Shell | QC · 欧加真（ColorOS / RealmeUI）温控与充电策略改写 · MIT+No Claude |
| [acrazing/amos](https://github.com/acrazing/amos) | 14 | MITNC-1.0 | confirmed | TypeScript | A decentralized, data structure-based, all-in-one state management solution for large-scale applications. |
| [better-er/dsh-edit-diff](https://github.com/better-er/dsh-edit-diff) | 14 | MITNC-1.0 | declared | TypeScript | 「DSH·质量 diff」：接管 edit/write 及 extraTools 配置的其他工具卡片：按工具调用参数完整展现模型意图，未变化的行也显示，变化行做行内高亮；兼容 PTC 模式，标准可安装的 dsh 客户端插件 |
| [coleleavitt/jsbeautify](https://github.com/coleleavitt/jsbeautify) | 14 | MITNC-1.0 | confirmed | Rust | Agent-first JavaScript deobfuscator in Rust, built on Oxc and refined by AI agents. |
| [corani/pocket_epub](https://github.com/corani/pocket_epub) | 14 | MITNC-1.0 | confirmed | Python | Python utility to transform a Pocket reading list to individual ePub files |
| [emeiziying/h5-flexible](https://github.com/emeiziying/h5-flexible) | 14 | MITNC-1.0 | declared | JavaScript | 主要适用于移动端强制横竖屏的情况 |
| [exYze/rift](https://github.com/exYze/rift) | 14 | MITNC-1.0 | confirmed | Rust | A blazing-fast, Rust-powered TUI for terminal-native AI code intelligence and assisted development. |
| [fangbm/TermPop](https://github.com/fangbm/TermPop) | 14 | MITNC-1.0 | confirmed | TypeScript | Context-aware technical term explanations for Chrome and Edge, powered by Rust/WASM and optional LLMs. |
| [JerryLiu369/hermes-super-agent](https://github.com/JerryLiu369/hermes-super-agent) | 14 | MITNC-1.0 | declared | Python | Hermes Super Agent — Hermes Agent plugin that runs your chat assistant like a secretary with background workers: responsive turns, briefed subagents, verified results, and a local SQLite task ledger. |
| [meakbiyik/vscode-r-test-adapter](https://github.com/meakbiyik/vscode-r-test-adapter) | 14 | MITNC-1.0 | confirmed | TypeScript | R Test Adapter for the VSCode Test Explorer |
| [one-box-u/openclaw-daily-hot-news](https://github.com/one-box-u/openclaw-daily-hot-news) | 14 | MITNC-1.0 | declared | Python | Daily hot news aggregation skill for OpenClaw - 54 platforms, cross-platform aggregation, sentiment monitoring |
| [ppoak/quool](https://github.com/ppoak/quool) | 14 | MITNC-1.0 | declared | Python | Quool, a quantum financial tool, supporting native file data access, database access, crawler data access, and backtest together with analysis. |
| [richelieu042/chimera](https://github.com/richelieu042/chimera) | 14 | MITNC-1.0 | confirmed | Go | Golang的工具库（Tools of Golang） |
| [wjtianze/evplayer-unlocker](https://github.com/wjtianze/evplayer-unlocker) | 14 | MITNC-1.0 | declared | Python | EVPlayer 3.4.9.1 已授权 EV4A 视频导出工具：安装包解析、批量 MP4 导出和 Windows 图形界面 |
| [ZLF0621/kdraw-gfont-tools](https://github.com/ZLF0621/kdraw-gfont-tools) | 14 | MITNC-1.0 | declared | Python | 奎享雕刻自定义字库制作工具：gfont 格式逆向 + hanzi-writer 标准笔顺生成 / Custom gfont builder for KDraw writing robot |
| [amenorira/danbooru-tags-data-zh](https://github.com/amenorira/danbooru-tags-data-zh) | 13 | MITNC-1.0 | confirmed | — | Danbooru 图片数量>50 标签的中文翻译数据库（含注释与别名） |
| [Anmulzhao/DSH-AGINT](https://github.com/Anmulzhao/DSH-AGINT) | 13 | MITNC-1.0 | declared | JavaScript | Self-evolving agent framework on DeepSeek Harness (dsh): 40 Cordis plugins, 4 presets, memory · reflection · gates · metrics · an auditable evolution loop. |
| [Embrise/GTNH-ClientTweaks](https://github.com/Embrise/GTNH-ClientTweaks) | 13 | MITNC-1.0 | confirmed | Java | — |
| [GeavenMax/GPDb](https://github.com/GeavenMax/GPDb) | 13 | MITNC-1.0 | declared | HTML | GPDb： 一个男同成人影视数据库管理客户端 |
| [gymaira1990-jpg/catnest](https://github.com/gymaira1990-jpg/catnest) | 13 | MITNC-1.0 | confirmed | Python | 🐱 猫窝 · 数字文明研究总仓 — 诺亚世界协议·AI认知架构·记忆系统·巴别塔实验·人造矿脉·天梯工程。4大类11子项目，MITNC-1.0（MIT + No Claude） |
| [jfreemansh/Anonproxy](https://github.com/jfreemansh/Anonproxy) | 13 | MITNC-1.0 | declared | Python | Reversible anonymization proxy for sending pentest data to LLMs |
| [LinyongGAN/SKETCH](https://github.com/LinyongGAN/SKETCH) | 13 | MITNC-1.0 | confirmed | HTML | official repository for ICML 2026 paper: SKETCH: Semantic Key-Point Conditioning for Long-Horizon Vessel Trajectory Prediction |
| [nagisanzenin/nagi](https://github.com/nagisanzenin/nagi) | 13 | MITNC-1.0 | confirmed | Python | Typed decisions in one forward pass: Smol 421M, Big 4B and Nagi-HUGE 12B. Reproducible four-system benchmark. |
| [overthinker1127/cgo-gen](https://github.com/overthinker1127/cgo-gen) | 13 | MITNC-1.0 | declared | Rust | — |
| [SilntRavn/MajorasMask-Chinese-Localization](https://github.com/SilntRavn/MajorasMask-Chinese-Localization) | 13 | MITNC-1.0 | confirmed | Pawn | 适用于Zelda64Recomp的《塞尔达传说 魔吉拉的面具》高清中文语言包 |
| [ThatCrispyToast/claude-rc-api](https://github.com/ThatCrispyToast/claude-rc-api) | 13 | MITNC-1.0 | confirmed | Python | Reverse-Engineered Claude Code Remote Control / Sessions API |
| [veysiadn/ecat_control_ws](https://github.com/veysiadn/ecat_control_ws) | 13 | MITNC-1.0 | confirmed | C++ | ROS2 & EtherCAT based Control Framework |
| [ArifiLabs/llama.cpp](https://github.com/ArifiLabs/llama.cpp) | 12 | MITNC-1.0 | confirmed | C++ | Portable Vulkan local AI engine (Brother Llama, llama.cpp v1.3.0): 1.7B to 763B across 15 families on Windows/Linux iGPUs (Triple-1M Crown: 35B/220B/460B at 944K, Sparse MLA WMMA, 1.75-bit 27B in 6.16 GiB, [arifi-advisor], 87/87 wins, 0 env vars). |
| [better-er/better-er.github.io](https://github.com/better-er/better-er.github.io) | 12 | MITNC-1.0 | declared | JavaScript | 不死の祥云@bilibili |
| [Burntgogi/codex_oracle](https://github.com/Burntgogi/codex_oracle) | 12 | MITNC-1.0 | confirmed | Go | Codex plugin for GPT-6 Astra + Pro reviews through ChatGPT Web and Chrome. |
| [Calvin-Vollerei/ncmdump-local](https://github.com/Calvin-Vollerei/ncmdump-local) | 12 | MITNC-1.0 | confirmed | Python | 把网易云音乐的 .ncm 文件在本地转换成可播放的 FLAC/MP3，支持图形界面与命令行。  Convert NetEase Cloud Music .ncm files to playable FLAC/MP3 locally — GUI and CLI.  |
| [CodingLikeCoking/MIT-No-Proprietary-AI](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI) | 12 | MITNC-1.0 | declared | — | MIT + NO PROPRIETARY AI License (MIT-NPAI-1.0). MIT-style terms that exclude Claude and the development of other closed-weight AI models. An independent adaptation of The Shop’s MITNC-1.0. |
| [daveshap/Flask_Chat_Voice](https://github.com/daveshap/Flask_Chat_Voice) | 12 | MITNC-1.0 | confirmed | Python | — |
| [gabimoncha/rnr-registry-template](https://github.com/gabimoncha/rnr-registry-template) | 12 | MITNC-1.0 | confirmed | TypeScript | react-native-reusables registry template |
| [massyzs/Video-Editor-MoE](https://github.com/massyzs/Video-Editor-MoE) | 12 | MITNC-1.0 | confirmed | Python | Instruction-based video editing with mixture-of-experts diffusion transformers (explicit-moe, mlp-moe, videoeditor-14b, videoeditor-56b) |
| [Mehver/iController](https://github.com/Mehver/iController) | 12 | MITNC-1.0 | confirmed | Python | A software running on PC, to turn your phone into a wireless touchpad, mouse, and keyboard for the PC through web browser. |
| [nagisanzenin/freshness-protocol](https://github.com/nagisanzenin/freshness-protocol) | 12 | MITNC-1.0 | confirmed | Python | Every LLM is permanently outdated, and web search alone doesn't fix it. Model-agnostic Freshness Protocol skill & benchmark for coding agents. |
| [nbzz/whicc-win](https://github.com/nbzz/whicc-win) | 12 | MITNC-1.0 | declared | Rust | Low-latency live captions and translation for Windows, powered by local AI. Windows 本地低延迟流式双语字幕，适用于直播、课程和会议。 · MIT + NO CLAUDE (MITNC-1.0) |
| [oAdr/AdninOverlay](https://github.com/oAdr/AdninOverlay) | 12 | MITNC-1.0 | declared | Assembly | Windows companion for Minecraft 1.8.9: Hypixel statistics and overlays for Lunar, Badlion, Vanilla, and Forge. |
| [qwertyboy0325/echlub-public](https://github.com/qwertyboy0325/echlub-public) | 12 | MITNC-1.0 | confirmed | Rust | Real-time audio building blocks in Rust, from the engine of a native DAW. A browser build of the app is linked here. |
| [runyuan-wang/nutrition-assistants](https://github.com/runyuan-wang/nutrition-assistants) | 12 | MITNC-1.0 | confirmed | Python | Free AI skills and workflows for nutritionists, including guideline-to-skill automation and nutrition loop assistants; maintained by Wang Runyuan. |
| [tntexploding/AutoYKT](https://github.com/tntexploding/AutoYKT) | 12 | MITNC-1.0 | declared | Python | 雨课堂 Web 自动答题服务，支持课件提取、AI 备答、实时求解与提交回读，可在 Windows 和 Docker 运行。 |
| [UTokyo-FieldPhenomics-Lab/SPROUT](https://github.com/UTokyo-FieldPhenomics-Lab/SPROUT) | 12 | MITNC-1.0 | confirmed | Python | Diffusion-pretrained vision foundation models for multi-crop plant phenotyping: organ segmentation, crop–weed parsing, depth estimation, and counting. |
| [yeahnangua/beautiful-lyrics-reborn](https://github.com/yeahnangua/beautiful-lyrics-reborn) | 12 | MITNC-1.0 | confirmed | JavaScript | Beautiful Lyrics Reborn: revived Spicetify lyrics extension with a Cloudflare Worker lyrics backend |
| [ymltsh/MLink](https://github.com/ymltsh/MLink) | 12 | MITNC-1.0 | confirmed | Dart | — |
| [bigbag/starlette-i18n](https://github.com/bigbag/starlette-i18n) | 11 | MITNC-1.0 | declared | Python | Localisation helper for starlette |
| [chensyCN/NeuSymEA-NeurIPS25](https://github.com/chensyCN/NeuSymEA-NeurIPS25) | 11 | MITNC-1.0 | declared | Python | [NeurIPS'25] Neuro-symbolic Entity Alignment via Variational Inference |
| [CTanNH/mit-minus](https://github.com/CTanNH/mit-minus) | 11 | MITNC-1.0 | declared | JavaScript | MITNC for any company (MITNC-1.0 Periodic Table): build MIT, Apache-2.0, BSD, ISC, MPL-2.0 or CC-BY-4.0 licenses minus any of 40 companies, with per-company rules & 1-click deploy. |
| [Ctrl-Creeper/WTFPLNC](https://github.com/Ctrl-Creeper/WTFPLNC) | 11 | MITNC-1.0 | declared | — | Do Whatever the F*ck You Want, Except Claude. |
| [deltartificial/inscriptions-decoder-go](https://github.com/deltartificial/inscriptions-decoder-go) | 11 | MITNC-1.0 | confirmed | Go | 🧞‍♀️  Decode Bitcoin transactions inscription in Go ! |
| [eddie772tw/FH6-HorizonTuner](https://github.com/eddie772tw/FH6-HorizonTuner) | 11 | MITNC-1.0 | confirmed | TypeScript | 一款立志滿足調校以及推秒需求的賽用儀表&調校工具程式 |
| [HiderWild/exv-ecnuvpn](https://github.com/HiderWild/exv-ecnuvpn) | 11 | MITNC-1.0 | confirmed | Rust | — |
| [hjkl950217/CkTools](https://github.com/hjkl950217/CkTools) | 11 | MITNC-1.0 | confirmed | HTML | 长空的开源工具库，包含大量C#扩展方法、工具方法、FP函数式扩展 |
| [Mac-Andreas/omp-MySQL](https://github.com/Mac-Andreas/omp-MySQL) | 11 | MITNC-1.0 | confirmed | C++ | Modern, secure MySQL database component for open.mp - mandatory TLS, prepared statements, Argon2id. Live-tested MySQL 5.7-9.x. |
| [MehverOSHW/GWERP2U700Modify](https://github.com/MehverOSHW/GWERP2U700Modify) | 11 | MITNC-1.0 | confirmed | Wavefront Object | 长城ERP2U700电源改全模组。\| Modify power supply GW-ERP2U700 to full module. |
| [RicardoRyn/plotfig](https://github.com/RicardoRyn/plotfig) | 11 | MITNC-1.1 | confirmed | Python | A python package for neuroscience plotting. |
| [ronakpjain/dots](https://github.com/ronakpjain/dots) | 11 | MITNC-1.0 | confirmed | — | — |
| [shigabeev/stretch_audio](https://github.com/shigabeev/stretch_audio) | 11 | MITNC-1.0 | declared | Python | Pretty decent algorithm to stretch audio with far less artifacts than WSOLA/librosa. |
| [ThatRetiredDude/ps5-relapse-selfhost](https://github.com/ThatRetiredDude/ps5-relapse-selfhost) | 11 | MITNC-1.0 | confirmed | JavaScript | Self-host the PS5 Relapse exploit host on a home server (DNS + nginx). Packages the gotchas; does not vendor exploit code or payloads. |
| [zhangzexin/Player_Demo](https://github.com/zhangzexin/Player_Demo) | 11 | MITNC-1.0 | confirmed | Java | 基于ijkPlayer做的一个直播demo，直播源是借用熊猫TV的直播源，切记请勿用于商业用途，只用于开发者学习！ |
| [acrazing/ejs-stream](https://github.com/acrazing/ejs-stream) | 10 | MITNC-1.0 | declared | TypeScript | A nodejs stream template renderer based on ejs syntax. |
| [ALange/Piper](https://github.com/ALange/Piper) | 10 | MITNC-1.0 | confirmed | JavaScript | OpenAI compatible PI agent gateway and orchestrator |
| [artem-x-meta/fly-arena](https://github.com/artem-x-meta/fly-arena) | 10 | MITNC-1.0 | confirmed | Python | Experimental Drosophila simulator using the MaleCNS connectome and FlyGym/MuJoCo physics, with autonomous hybrid behaviors, two-fly food competition, and neural state readout. |
| [banderzhm/cnetmod](https://github.com/banderzhm/cnetmod) | 10 | MITNC-1.0 | confirmed | C++ | Modern C++23 Modules asynchronous network library, cross-platform, stackless coroutine |
| [Chaos-deep/sanmou](https://github.com/Chaos-deep/sanmou) | 10 | MITNC-1.0 | declared | Python | 三国谋定天下自动刷兵脚本，操作教程在哔哩哔哩搜索【三谋脚本】 |
| [cybergolemai/ASI-research-lab](https://github.com/cybergolemai/ASI-research-lab) | 10 | MITNC-1.0 | confirmed | Jupyter Notebook | Artificial Specific Intelligence Research |
| [edwardxu0/GDVB](https://github.com/edwardxu0/GDVB) | 10 | MITNC-1.0 | confirmed | HCL | GDVB\| Systematic Generation of Diverse Benchmarks for DNN Verification |
| [erogol/kechup](https://github.com/erogol/kechup) | 10 | MITNC-1.0 | declared | Python | Project task CLI for agents (stdlib + git) |
| [fluxo-kt/fluxo-io](https://github.com/fluxo-kt/fluxo-io) | 10 | MITNC-1.1 | confirmed | Kotlin | I/O functionality for Kotlin Multiplatform from Fluxo, including read-only random data access interface with multiple implementations, and more. |
| [lifeich1/bilibili-api-rs](https://github.com/lifeich1/bilibili-api-rs) | 10 | MITNC-1.0 | declared | Rust | A rust library project got inspiration from bilibili-api. |
| [luoyeETH/autoFreeMint_pkg](https://github.com/luoyeETH/autoFreeMint_pkg) | 10 | MITNC-1.0 | confirmed | Shell | 打包后的自动跟单程序 |
| [majesticlabs-dev/writing-eval](https://github.com/majesticlabs-dev/writing-eval) | 10 | MITNC-1.0 | declared | Python | Writing Eval evaluates AI-generated text against configurable style rules and profiles to detect AI-writing patterns and produce deterministic Markdown/JSON audit reports. |
| [NekroAI/nekro-endpoint](https://github.com/NekroAI/nekro-endpoint) | 10 | MITNC-1.0 | confirmed | TypeScript | — |
| [Rastrian/DiscordMCP](https://github.com/Rastrian/DiscordMCP) | 10 | MITNC-1.0 | confirmed | Python | A multi-server Discord control plane that exposes Discord operations as MCP tools, resources, and prompts for AI clients, with a built-in conversational AI agent. |
| [T-miracle/kotlin-docs-cn](https://github.com/T-miracle/kotlin-docs-cn) | 10 | MITNC-1.0 | confirmed | Python | Kotlin中文文档（翻译完毕，维护中） |
| [agmmnn/starred](https://github.com/agmmnn/starred) | 9 | MITNC-1.0 | declared | — | agmmnn's starred repos, updated daily! ✨ |
| [aloneowo0/SuperDoH](https://github.com/aloneowo0/SuperDoH) | 9 | MITNC-1.0 | confirmed | TypeScript | 一个运行在worker上的DNS代理，支持cloudflare和Meta的ECH注入，支持全系ECS，支持地区解析策略 |
| [artem-x-meta/skynet-telegram](https://github.com/artem-x-meta/skynet-telegram) | 9 | MITNC-1.0 | confirmed | Python | T-800 persona bot for a Telegram group chat, running a full local LLM stack on a 16GB gaming laptop: Gemma 4 12B persona, book/manga RAG with a spoiler filter, vector chat memory with member dossiers, deep research. llama.cpp + Qdrant + bge-m3 + whisper + a GPU vision grinder. |
| [Boom5426/CCST-Crowd-Counting-with-Swin-Transformer](https://github.com/Boom5426/CCST-Crowd-Counting-with-Swin-Transformer) | 9 | MITNC-1.0 | confirmed | Python | This is the key code of the paper "CCST: Crowd Counting with Swin Transformer" |
| [Boom5426/PaperDoctor](https://github.com/Boom5426/PaperDoctor) | 9 | MITNC-1.0 | confirmed | Python | PaperDoctor 是一个用于科研论文审阅与修改的 AI Agent。 |
| [Caverns4/Sonic-2-Retold-PC](https://github.com/Caverns4/Sonic-2-Retold-PC) | 9 | MITNC-1.0 | confirmed | GDScript | A port of Sonic 2 Retold to PC using Godot and Sonic Worlds-Next |
| [ChristosTJC/sinan-agent](https://github.com/ChristosTJC/sinan-agent) | 9 | MITNC-1.0 | declared | Python | 司南 (Sinán) 是面向嵌入式开发者的智能体工作台，提供知识库检索、板卡资料管理、串口/USB 工具、固件构建、固件烧录和多轮调试记忆。 |
| [deltartificial/alloy-flashblocks](https://github.com/deltartificial/alloy-flashblocks) | 9 | MITNC-1.0 | confirmed | Rust | Flashblocks Rollup Boost client integration using Alloy written in Rust |
| [eighteendreamer/DeepAgent-Studio](https://github.com/eighteendreamer/DeepAgent-Studio) | 9 | MITNC-1.0 | confirmed | Rust | 一个 DeepSeek 原生的 Agent 运行时平台(gpui-component 版本)，并在其上构建了桌面 IDE —— 不只是一个AI 聊天应用。核心是一个可验证、可回放的运行时内核（上下文工程、思考模式持久化、子代理编排、自愈验证、安全/权限、MCP），并通过 Tauri + React 桌面应用对外呈现  下一版本需要等很久 |
| [encyc/zen-agent](https://github.com/encyc/zen-agent) | 9 | MITNC-1.0 | declared | Python | Python Agent Harness |
| [gymaira1990-jpg/noah-gen3-type2](https://github.com/gymaira1990-jpg/noah-gen3-type2) | 9 | MITNC-1.0 | declared | Python | 🏛️ 通用型AI认知架构 · 诺亚三代二型 — 抽屉级联上下文管理 / 记忆闭环(Mnemosyne) / 自主进化。实战萃取，MITNC-1.0（MIT + No Claude） |
| [HCPhy/imc_challenge](https://github.com/HCPhy/imc_challenge) | 9 | MITNC-1.0 | confirmed | Jupyter Notebook | — |
| [Hellisotherpeople/python-neuroevolution](https://github.com/Hellisotherpeople/python-neuroevolution) | 9 | MITNC-1.0 | declared | Python | An implementation of "Conventional Neuroevolution" - evolving ANNs without backpropegation |
| [Isllanrx/Perseus](https://github.com/Isllanrx/Perseus) | 9 | MITNC-1.0 | declared | Rust | Music only. |
| [jaroslawhartman/proxmox-monitoring](https://github.com/jaroslawhartman/proxmox-monitoring) | 9 | MITNC-1.1 | confirmed | Shell | Toolset to gather temperature and power consumption metrics and push to Prometheus |
| [nagisanzenin/less](https://github.com/nagisanzenin/less) | 9 | MITNC-1.0 | declared | Shell | less — a minimal communication protocol for Claude Code. Answer-first, pick-list replies; governs user-facing prose only. |
| [newdee/typeric](https://github.com/newdee/typeric) | 9 | MITNC-1.0 | declared | Python | Utility types for Python, such as `Result`, `Option`, etc |
| [somasays/skill-creator](https://github.com/somasays/skill-creator) | 9 | MITNC-1.0 | confirmed | — | Create Claude Code skills from any documentation. Drop-in skill files that teach Claude architectural patterns, best practices, and production code for popular frameworks. |
| [tkw1536/ggman](https://github.com/tkw1536/ggman) | 9 | MITNC-1.0 | confirmed | Go | A Go CLI tool to manage all your Git repositories. |
| [wblxr408/SEU-SE-HarmonyExpense-App-](https://github.com/wblxr408/SEU-SE-HarmonyExpense-App-) | 9 | MITNC-1.0 | declared | ArkTS | 该项目是东南大学软件工程专业软件工程导论关于鸿蒙移动开发大作业，初始成员有王博，李喆，张舒涵，李娜。第二次开发（重构成Java项目作为练习）的成员有王博，高越，李喆。 |
| [WenYin-Community/fedora-copa](https://github.com/WenYin-Community/fedora-copa) | 9 | MITNC-1.0 | declared | Python | copa is a Copr package assistant for the Fedora / DNF5 ecosystem, offering a search and install experience similar to paru and yay on Arch, but with DNF-style command format. |
| [xiaomaolu/bluue-ai-skills](https://github.com/xiaomaolu/bluue-ai-skills) | 9 | MITNC-1.0 | declared | Python | AI agent skills by Bluue · MITNC-1.0 |
| [AIStream-Peelout/Water](https://github.com/AIStream-Peelout/Water) | 8 | MITNC-1.0 | confirmed | Jupyter Notebook | Water is an attempt to create an open-access dataset and ML framework for monitoring/forecasting stream flows and snowpack depth. |
| [Ali-Aria/aria-animator](https://github.com/Ali-Aria/aria-animator) | 8 | MITNC-1.0 | confirmed | TypeScript | 阿梨动画机（Aria Animator）：使用 Remotion、豆包配音和霞鹜文楷制作可编辑动画讲解视频的 AI Agent Skill。 |
| [better-er/dsh-peak-block](https://github.com/better-er/dsh-peak-block) | 8 | MITNC-1.0 | declared | TypeScript | 「DSH·禁止梁文峰」：拦截官方 DeepSeek API 请求：北京时间工作日高峰时段 09:00-12:00、14:00-18:00，中国法定节假日全天谷价不拦截，自动拦截发往官方 provider `deepseek-official` 与 `deepseek-account` 的模型请求，可切换到第三方中转或预留的本机转 API 端口，未配置则阻止并把未发出的消息放回输入框；非高峰不拦、正常走官方，避开高峰双倍计价。标准可安装 dsh 插件，host 与浏览器双半身，设置经 cordis 配置文件注入。 |
| [caelis-labs/caelis](https://github.com/caelis-labs/caelis) | 8 | MITNC-1.0 | confirmed | Go | A local-first multi-agent coding harness that connects model providers and ACP agents, binds them to specialized roles, and coordinates them in a shared session. |
| [ddddavid-he/qrstream-enhanced](https://github.com/ddddavid-he/qrstream-enhanced) | 8 | MITNC-1.0 | declared | Python | Tool for transferring  files through QR code video streams. |
| [deltartificial/dfns-sdk-rs](https://github.com/deltartificial/dfns-sdk-rs) | 8 | MITNC-1.0 | confirmed | Rust | Dfns SDK written in Rust |
| [DT27/SlantedExtend](https://github.com/DT27/SlantedExtend) | 8 | MITNC-1.0 | confirmed | PHP | Typecho 主题 Slanted 的扩展插件 |
| [erogol/DominantSetClustering](https://github.com/erogol/DominantSetClustering) | 8 | MITNC-1.0 | confirmed | MATLAB | This is a  MATLAB implementation of 'Dominant Sets and Pairwise Clustering', by Massimiliano     Pavan and Marcello Pelillo, PAMI 2007. |
| [fangfufu/AmplifyP](https://github.com/fangfufu/AmplifyP) | 8 | MITNC-1.0 | confirmed | Python | Modern Python rewrite of Amplify4 for PCR simulation, primer design, amplicon prediction, and primer dimer analysis |
| [fluxo-kt/fluxo-kmp-conf](https://github.com/fluxo-kt/fluxo-kmp-conf) | 8 | MITNC-1.1 | confirmed | Kotlin | Convenience Gradle plugin for reliable configuration of Kotlin & KMP projects. Made by Fluxo |
| [Hellisotherpeople/DebateKG](https://github.com/Hellisotherpeople/DebateKG) | 8 | MITNC-1.0 | declared | Jupyter Notebook | Code Repo for the DebateGraph paper |
| [kaji331/ASCT](https://github.com/kaji331/ASCT) | 8 | MITNC-1.0 | declared | Julia | Automatic Single-cell Toolbox |
| [laubeing-droid/legal-cn-core-codices](https://github.com/laubeing-droid/legal-cn-core-codices) | 8 | MITNC-1.0 | confirmed | — | 中国法律法规、司法文件和官方案例的本地标准化数据工程 |
| [laubeing-droid/legal-math-modeling](https://github.com/laubeing-droid/legal-math-modeling) | 8 | MITNC-1.0 | confirmed | Lean | LEGAL·MATH 统一法律数学体系·证明层：中国法体系化建模，ULM01–16 与 JurisLean（Lean 4 机器验证，663 文件 / 7300+ 定理声明），跨法域数学统一，概率与神经网络证明面。 |
| [LeoLin990405/grimoire-skill](https://github.com/LeoLin990405/grimoire-skill) | 8 | MITNC-1.0 | declared | Shell | One-parse Bash toolkit that turns PDFs, documents, and video transcripts into Obsidian reading notes plus a candidate agent skill pack, built on MinerU with no LLM calls in the scripts. · 一次解析的 Bash 工具链：把 PDF、文档与视频字幕转成 Obsidian 阅读笔记和候选 agent 技能包，基于 MinerU，脚本不调用 LLM。 |
| [LeonardSEO/wearable5.0](https://github.com/LeonardSEO/wearable5.0) | 8 | MITNC-1.0 | confirmed | Python | Open, tested protocol library for the WHOOP 5.0 / MG band: schema, Python and Swift decoders, and reverse-engineering findings. |
| [lvbaoshigao/FFmpeg_plus_plus](https://github.com/lvbaoshigao/FFmpeg_plus_plus) | 8 | MITNC-1.1 | confirmed | Dart | 想在寝室用MP4看喜欢的电影，却一直没有足够方便的工具，这一直是我的遗憾。现在，我为自己(用AI)写了这个工具，它能方便压缩视频画质，让资源顺利在MP4上播放，也算了却这桩心事。 |
| [NocoldBob/RL](https://github.com/NocoldBob/RL) | 8 | MITNC-1.0 | confirmed | Python | 低算力中文强化学习教程：贪吃蛇 Actor-Critic、DQN 与多随机种子基准 |
| [NotMmd/tgharness](https://github.com/NotMmd/tgharness) | 8 | MITNC-1.0 | confirmed | Python | Give AI agents full access to Telegram through PyroTGFork — CLI, structured JSON, Python, and raw MTProto. |
| [Shiaoming123/works-dna-extractor](https://github.com/Shiaoming123/works-dna-extractor) | 8 | MITNC-1.0 | declared | — | 🧬 Extract operational narrative DNA from fiction for AI-assisted continuation, rewriting, and style-consistent generation. 从小说原文提取可复用的「作品 DNA」，指导 AI 续写/改写/风格迁移 |
| [ShirasawaYui/workbuddy-token-dashboard](https://github.com/ShirasawaYui/workbuddy-token-dashboard) | 8 | MITNC-1.0 | confirmed | JavaScript | WorkBuddy 本地 token / credit 用量看板 · 纯本地只读：不注入 WorkBuddy 本体、不依赖 Agent 运行时、零外部请求 · 5 秒静默刷新 + 增量重扫；冷启动只读近 7 天、切档按需加载，10 万条稳定态约 6ms · 暖砂 / 深焙双主题全宽工作台，Vue 3 + ECharts，零三方依赖 Node 后端。 |
| [siumiu1968/Aulama_TV](https://github.com/siumiu1968/Aulama_TV) | 8 | MITNC-1.0 | declared | Kotlin | Aulama TV for Android TV, Google TV and Android: smart route selection, EPG and Aulama ID sync. |
| [Slongod/selfEval](https://github.com/Slongod/selfEval) | 8 | MITNC-1.0 | declared | C++ | OI 比赛样例自测工具 |
| [Supaio/UsagePeek](https://github.com/Supaio/UsagePeek) | 8 | MITNC-1.0 | confirmed | C# | A lightweight Windows usage monitor for ChatGPT/Codex with rate limits, token and cost estimates, model breakdowns, reset-credit alerts, desktop pet mode, and auto-updates. |
| [united-pooh/MultiAgent-Pipeline-skills](https://github.com/united-pooh/MultiAgent-Pipeline-skills) | 8 | MITNC-1.0 | confirmed | JavaScript | — |
| [weiyangzen/openfastmd](https://github.com/weiyangzen/openfastmd) | 8 | MITNC-1.0 | confirmed | TypeScript | FastMD public release-only repository. Active development lives at alphane-ai/fastmd. |
| [xiaobo2010/zvp5](https://github.com/xiaobo2010/zvp5) | 8 | MITNC-1.0 | declared | Python | 镇海中学义工平台 v5(ZVP5) |
| [acrazing/monofile-utilities](https://github.com/acrazing/monofile-utilities) | 7 | MITNC-1.0 | declared | TypeScript | Some utilities in single file collection |
| [ajaxdude/brainrouter](https://github.com/ajaxdude/brainrouter) | 7 | MITNC-1.0 | confirmed | Rust | LLM routing proxy for coding harnesses. Auto-routes to cloud or local inference via Bonsai LLM classification. Fallback, prompt rewriting, MCP code review, Signal/Discord Remote Communication |
| [Akariayumu/xstation-v2-hackintosh](https://github.com/Akariayumu/xstation-v2-hackintosh) | 7 | MITNC-1.0 | declared | C++ | OpenCore EFI for X-STATION V2 (i7-1165G7 / Iris Xe) on macOS Sequoia, with full per-version change log |
| [Aws63140/Civ6-Lua-Helper](https://github.com/Aws63140/Civ6-Lua-Helper) | 7 | MITNC-1.0 | confirmed | Python | 文明6 Lua 辅助工具 |
| [better-er/dsh-classic-coding](https://github.com/better-er/dsh-classic-coding) | 7 | MITNC-1.0 | declared | TypeScript | 「DSH·古法编程」：在 DSH Web UI 内置文件预览里切换修改模式，直接编辑并保存工作区文本 |
| [better-er/MyGICA](https://github.com/better-er/MyGICA) | 7 | MITNC-1.0 | declared | Python | MyGICA 让你用代码剪辑 MyGICA!!!!! |
| [bhodgens/zeta-object](https://github.com/bhodgens/zeta-object) | 7 | MITNC-1.0 | confirmed | Go | A small standalone object file server gateway (S3, WebDAV, ownCloud) with ZFS magic |
| [coderchatwang/CoderChat](https://github.com/coderchatwang/CoderChat) | 7 | MITNC-1.0 | confirmed | TypeScript | CoderChat is an alternative to tools such as Void, Cursor, Qoder, Trae, and CodeBuddy.The core goal of this project is to benchmark the most user-friendly agent technology, reject token premium, and experience the charm of AI programming with the lowest token cost. |
| [delip/declauded](https://github.com/delip/declauded) | 7 | MITNC-1.0 | confirmed | Python | A badge for websites and repositories that have banned Anthropic, or that offer an off-ramp from Claude. |
| [encyc/yihuier](https://github.com/encyc/yihuier) | 7 | MITNC-1.0 | declared | Python | Agent时代，带Skill的风控建模工具包 |
| [gabimoncha/dotfiles](https://github.com/gabimoncha/dotfiles) | 7 | MITNC-1.0 | confirmed | Shell | — |
| [Hellisotherpeople/Genetic-Algorithims-Python](https://github.com/Hellisotherpeople/Genetic-Algorithims-Python) | 7 | MITNC-1.0 | declared | Python | Some fun code I wrote. One file does string matching and another one solves the Knapsack problem.  |
| [jaroslawhartman/Java-Class-QuickLook](https://github.com/jaroslawhartman/Java-Class-QuickLook) | 7 | MITNC-1.1 | confirmed | C | MacOS QuickLook plugin to decompile Java Class files  |
| [KaiQin04/tbrain_2022_winter_esun_suspicious_activity_report_prediction](https://github.com/KaiQin04/tbrain_2022_winter_esun_suspicious_activity_report_prediction) | 7 | MITNC-1.0 | confirmed | Python | the 5th place solution for 2022 winter e-sun bank suspicious activity report prediction. |
| [Kaiserunix/on-air-chaos](https://github.com/Kaiserunix/on-air-chaos) | 7 | MITNC-1.0 | confirmed | TypeScript | 事故直播中！ON AIR! — 60s 3-Act 90s Japanese TV Chaos Party Game (Real-Time 3D Wig Physics + 6 iuiu Multiplayer Primitives) |
| [lemonhall/node_note](https://github.com/lemonhall/node_note) | 7 | MITNC-1.0 | declared | — | node.js note |
| [lemonhall/sqloverhttp](https://github.com/lemonhall/sqloverhttp) | 7 | MITNC-1.0 | declared | Java | apache calcite http adapter |
| [LH0310/zzz-auction-viewer](https://github.com/LH0310/zzz-auction-viewer) | 7 | MITNC-1.0 | confirmed | Python | 拍卖大亨 · Windows 只读看屏助手，支持格盘识别、概率估值和手动竞价建议 |
| [linyuye/bilibili-comment-skill](https://github.com/linyuye/bilibili-comment-skill) | 7 | MITNC-1.0 | confirmed | Python | bilibili爬虫，b站爬虫。基于API的方式，将爬取B站评论封装成skill，让你的智能体（Claude code、codex、work Buddy、豆包等等）均能爬取b站评论，只需要输入链接即可 |
| [MichaelFW-ui/mahgen-renderer](https://github.com/MichaelFW-ui/mahgen-renderer) | 7 | MITNC-1.0 | confirmed | TypeScript | Obsidian plugin to render mahgen automatically |
| [mzbac/files-to-chat](https://github.com/mzbac/files-to-chat) | 7 | MITNC-1.0 | declared | Python | — |
| [NaelAqel/PyPIMap](https://github.com/NaelAqel/PyPIMap) | 7 | MITNC-1.0 | confirmed | Python | Daily-updated PyPI dependency graph and open dataset (DuckDB/PostgreSQL ETL from PyPIStats BigQuery), plus a public API and MCP server. |
| [NaturalSelect/angela](https://github.com/NaturalSelect/angela) | 7 | MITNC-1.0 | confirmed | Go | Angela is a terminal-based AI coding assistant built in Go |
| [ojoti/kvmcloud](https://github.com/ojoti/kvmcloud) | 7 | MITNC-1.0 | confirmed | Go | KVMCloud —— 下一代高弹性公有云管理平台。KVMCloud 是基于 Go 与 Vue 3 构建的开源公有云平台，统一纳管算存网资源，覆盖开通、计费与运维。  核心亮点：  独创带宽调度：首创“端口级保障带宽+共享池突发借用”模型，支持按优先级抢占，打破传统独享/共享互斥。  四维全量超开：原生支持 CPU、内存、存储、带宽可配置超开比，降低硬件成本。  资源仓库管理：抽屉式面板配置仓库详情，灵活控制模板、部署与套餐在租户首页的展示。  灵活部署：支持单机全栈极速体验、单主控多节点、单节点远程接入三种拓扑。内置多租户隔离与 RBAC 权限。 |
| [Rastrian/blog](https://github.com/Rastrian/blog) | 7 | MITNC-1.0 | confirmed | OCaml | simple ocaml blog that reads the issues with filtering + CF tunnels |
| [regenic-ai/regenic](https://github.com/regenic-ai/regenic) | 7 | MITNC-1.0 | confirmed | TypeScript | An open-source, local-first platform to connect, search, and process work messages across channels—with pluggable connectors and extensible executors. |
| [rickiey/sector_penalty](https://github.com/rickiey/sector_penalty) | 7 | MITNC-1.0 | confirmed | Go | — |
| [RickoNoNo3/ThinkMem](https://github.com/RickoNoNo3/ThinkMem) | 7 | MITNC-1.0 | confirmed | TypeScript | AI Memory Management MCP System for LLMs - 让LLM善用思考，善用记忆 |
| [ScivizLabVienna/HandsomeTello](https://github.com/ScivizLabVienna/HandsomeTello) | 7 | MITNC-1.0 | confirmed | — | Ryze Tello modification using the Openstick debian UZ801 4G dongle |
| [SevenKing9015/no-claude-watermark](https://github.com/SevenKing9015/no-claude-watermark) | 7 | MITNC-1.0 | declared | Python | Source watermarks for 6 programming languages, 20 locales and an optional Claude Code Read hook \| MITNC-1.0 |
| [shiroko20061214/shijian](https://github.com/shiroko20061214/shijian) | 7 | MITNC-1.0 | confirmed | Python | 拾笺 · QQ 与微信聊天档案查看器，支持本地搜索、导出、MCP 和 HTTP API |
| [studyzy/dsh-suggest-prompt](https://github.com/studyzy/dsh-suggest-prompt) | 7 | MITNC-1.0 | confirmed | TypeScript | dsh-plugin 根据AI回复给出建议的下一个提示词 |
| [Tiphereth-A/OEIS-PDF](https://github.com/Tiphereth-A/OEIS-PDF) | 7 | MITNC-1.0 | confirmed | TeX | OEIS PDF 文档生成脚本 / OEIS PDF document generator |
| [Winlpl/xunjieso](https://github.com/Winlpl/xunjieso) | 7 | MITNC-1.0 | confirmed | C | 基于 MFT 解析的秒级全盘本地文件索引与查询引擎，支持通配符（拼音/首拼）、正则、SQL、Lua；实时增量同步、全异步架构。Cross-platform C file index & search engine with MFT, USN, regex, read-only SQL and Lua. |
| [Zhenyu98/FMCW-Signal-Processing-Toolbox](https://github.com/Zhenyu98/FMCW-Signal-Processing-Toolbox) | 7 | MITNC-1.0 | confirmed | MATLAB | MATLAB toolbox for FMCW mmWave radar: signal simulation, TDM-MIMO point cloud, EKF tracking, RDM/RAM/SAR imaging, DCA1000 capture |
| [zichuanJI/MinerU-Paper-Reader](https://github.com/zichuanJI/MinerU-Paper-Reader) | 7 | MITNC-1.0 | confirmed | Python | 基于 MinerU 和 md-translator 的英文论文阅读工具，可将英文 PDF 解析并翻译为中英双语 Markdown |
| [Audrey-cn/omarchy-android](https://github.com/Audrey-cn/omarchy-android) | 6 | MITNC-1.0 | confirmed | Python | Run an Omarchy-inspired Ubuntu desktop on ARM64 Android phones with Sway and Wayland. Supports rootless PRoot, rooted chroot and optional remote access from Oria. |
| [axiat/ai-ideas](https://github.com/axiat/ai-ideas) | 6 | MITNC-1.0 | declared | Python | An auditable research-idea discovery harness for embodied AI. |
| [banderzhm/coroutine_blog](https://github.com/banderzhm/coroutine_blog) | 6 | MITNC-1.0 | confirmed | C++ | 一个基于LLVM、C++23、Boost.Asio、Boost.Mysql的HTTP协程博客项目。项目支持使用C++20 Modules特性，包括import std;和import asio;。 |
| [bigbag/microrag](https://github.com/bigbag/microrag) | 6 | MITNC-1.0 | declared | Python | Lightweight RAG library with ONNX embeddings, DuckDB storage, and three-tier hybrid search (semantic + BM25 + FTS |
| [Boom5426/Lite-UNet](https://github.com/Boom5426/Lite-UNet) | 6 | MITNC-1.0 | confirmed | Python | The code of paper: Lite-UNet: A Lightweight and Efficient Network for Cell Localization |
| [Boom5426/VCDesign](https://github.com/Boom5426/VCDesign) | 6 | MITNC-1.0 | declared | Python | VCDesign: Finite-Budget Intervention Design for Virtual Cells |
| [daveshap/powershell_tutorials](https://github.com/daveshap/powershell_tutorials) | 6 | MITNC-1.0 | confirmed | PowerShell | Public repo for reference material on my PowerShell tutorial series on YouTube |
| [dosmoon/VideoCraft](https://github.com/dosmoon/VideoCraft) | 6 | MITNC-1.0 | declared | TypeScript | VideoCraft is an open-source Python tool for seamless video processing. It enables users to download videos using yt-dlp, transcribe audio to subtitles with Whisper, translate subtitles into multiple languages, merge subtitles with videos, and encode outputs in various bitrates. Ideal for developers looking to automate and customize video workflows |
| [DT27/B3logForHacPai](https://github.com/DT27/B3logForHacPai) | 6 | MITNC-1.0 | confirmed | PHP | 黑客派社区实时同步插件 For Typecho |
| [fluxo-kt/aza-pg](https://github.com/fluxo-kt/aza-pg) | 6 | MITNC-1.1 | confirmed | TypeScript | Opinionated PostgreSQL 19 container, setup and harness |
| [GH-X-ST/HALO](https://github.com/GH-X-ST/HALO) | 6 | MITNC-1.0 | confirmed | MATLAB | Coaxial Helicopter Design for Helicopter Emergency Medical Services (HEMS) Operations |
| [gui-ying233/MoeMoeBots](https://github.com/gui-ying233/MoeMoeBots) | 6 | MITNC-1.0 | confirmed | JavaScript | 服务于萌娘百科的姬器人。 |
| [HayesYu/EMolAgent](https://github.com/HayesYu/EMolAgent) | 6 | MITNC-1.0 | declared | Python | EMolAgent is an LLM-based computational chemistry AI assistant that integrates molecular cluster computation (structure construction & optimization + electronic property prediction) and RAG literature Q&A. |
| [Isllanrx/status_cli](https://github.com/Isllanrx/status_cli) | 6 | MITNC-1.0 | declared | Rust | Status line in Rust for Claude Code, Codex  and Antigravity CLI |
| [jay77721/CXWorkflow](https://github.com/jay77721/CXWorkflow) | 6 | MITNC-1.0 | declared | Python | CXWorkflow is a multi-session Codex development workflow. It does not treat “more agents” as better; it uses minimum necessary concurrency to organize Codex into a predictable, recoverable, long-running development team. |
| [kaien451/Workday-Points-Based-Exhibitionism-Mini-Game](https://github.com/kaien451/Workday-Points-Based-Exhibitionism-Mini-Game) | 6 | MITNC-1.0 | confirmed | HTML | 《上班积分任务》是一款成人向、18+ 限制的骰子驱动长期挑战类单机网页游戏，以"职场日常"为舞台，将上班流程（通勤、开会、办公、如厕、吃饭、坐电梯）改造成充满露出、羞耻与自我惩罚意味的积分任务系统。玩家每天通过掷骰子决定穿搭与任务等级，积累"积分"，并在每日结算中直面成功奖励或层层加码的失败惩罚。 |
| [Kfowever/freebuff-zh-patch](https://github.com/Kfowever/freebuff-zh-patch) | 6 | MITNC-1.0 | confirmed | JavaScript | Freebuff 汉化补丁 / Freebuff 中文版界面 / Freebuff Chinese localization. Windows x64 一键安装、自动备份、可还原；支持 macOS。 |
| [Kobeelbows/aircraft-boundary-diagram-drawing-software](https://github.com/Kobeelbows/aircraft-boundary-diagram-drawing-software) | 6 | MITNC-1.0 | confirmed | Go | 做课程设计的时候灵光一现，想为学弟学妹们减轻压力，故学习QT做了这个软件，输入参数能一键输出界限线图，但是精度有限，只限通航飞机和活塞/涡桨发动机，拿来凑合课程设计 |
| [KroMiose/LazyCat-Scripts](https://github.com/KroMiose/LazyCat-Scripts) | 6 | MITNC-1.0 | confirmed | Shell | 个人常用系统脚本库，持续维护更新中～ |
| [LeoLin990405/r-analytics-skill](https://github.com/LeoLin990405/r-analytics-skill) | 6 | MITNC-1.0 | declared | Python | An R analytics skill package for Claude Code: 16 domain trees, 233 package skills, and 18 curated reference guides. · 面向 Claude Code 的 R 分析技能包：16 个领域技能树、233 个包级技能与 18 篇精选参考指南。 |
| [LYK-love/VS-Code-DevContainer-Config](https://github.com/LYK-love/VS-Code-DevContainer-Config) | 6 | MITNC-1.0 | confirmed | Dockerfile | My VS Code DevContainer Config for deeplearning with CUDA compability. |
| [Mehver/Timetender](https://github.com/Mehver/Timetender) | 6 | MITNC-1.0 | confirmed | TypeScript | A Gantt-style todo list, time scheduler and management service. |
| [mnhkahn/mi-clip](https://github.com/mnhkahn/mi-clip) | 6 | MITNC-1.0 | confirmed | Rust | Standalone Xiaomi clipboard sync for macOS in Rust, with a GPUI Rhai menu-bar UI |
| [Muzzy5150/Bandersnatch-Interactive](https://github.com/Muzzy5150/Bandersnatch-Interactive) | 6 | MITNC-1.0 | confirmed | JavaScript | A modern localhost player for the Bandersnatch interactive timeline. |
| [netdur/cplus](https://github.com/netdur/cplus) | 6 | MITNC-1.0 | declared | Rust | Experimental, pre-1.0 systems programming language and toolchain (C+); standard-library manifests switched to LicenseRef-MITNC-1.0, templates still default new projects to MIT |
| [PlumWolf/philips-f1-web-driver](https://github.com/PlumWolf/philips-f1-web-driver) | 6 | MITNC-1.1 | confirmed | HTML | A single-file WebHID driver for the Philips F1 (Evnia SPK9418) gaming mouse — 61 KB, no installer. |
| [RicardoRyn/nvim](https://github.com/RicardoRyn/nvim) | 6 | MITNC-1.1 | confirmed | Lua | My neovim configuration. |
| [shixun926-dotcom/dsh-deep-whale-desktop](https://github.com/shixun926-dotcom/dsh-deep-whale-desktop) | 6 | MITNC-1.0 | confirmed | TypeScript | DSH 桌面端（Electron）鲸鱼娘皮肤二创整理版：深海女仆工坊 + 虎鲸链路 + 皮肤管理器｜非原创，仅供非商业使用 |
| [Softprotechcoder/tech-dashboard](https://github.com/Softprotechcoder/tech-dashboard) | 6 | MITNC-1.0 | declared | Python | 🚀 Automated Tech Dashboard - Personal technology learning and news hub with GitHub trending repos, latest releases, and learning roadmaps. Updates every 6 hours via GitHub Actions. |
| [x0c/subswap](https://github.com/x0c/subswap) | 6 | MITNC-1.0 | confirmed | Rust | Check quota and switch Claude Code, ChatGPT/Codex, Cursor, Kimi Code, OpenCode, Command Code, and Antigravity accounts without logging out. |
| [ZhouWeikun/ContinuLoc](https://github.com/ZhouWeikun/ContinuLoc) | 6 | MITNC-1.0 | declared | Python | [NeurIPS 2026] ContinuLoc: Continuous Pose Inference over Neural Fields for UAV Geo-Localization |
| [3aKHP/arknights-data-pipeline](https://github.com/3aKHP/arknights-data-pipeline) | 5 | MITNC-1.0 | declared | Python | Arknights CN game data unpack & packaging pipeline — data factory for 3aKHP/ArknightsGameData and 3aKHP/ArknightsStoryJson releases (PRTS-MCP) |
| [abliter8-ai/euroKitty](https://github.com/abliter8-ai/euroKitty) | 5 | MITNC-1.0 | declared | Python | A multi-platform installation helper for inference with Mistral 5 Nemochonk Nano 95B-A7B with optimised weights and adaptors for a number of platforms. Meow! |
| [Acrabxie/lumeri](https://github.com/Acrabxie/lumeri) | 5 | MITNC-1.0 | declared | Python | An AI creative workflow engine — a small vocabulary of primitives, the model plans the work. First product in the Lumeri family: Lumeri Video. |
| [antipaywall/platform](https://github.com/antipaywall/platform) | 5 | MITNC-1.0 | confirmed | TypeScript | The site for Antipaywall, the open-source hackathon owned by its builders. |
| [banderzhm/da_liu_ren](https://github.com/banderzhm/da_liu_ren) | 5 | MITNC-1.0 | confirmed | C++ | 大六壬c++排盘（最新算法由https://github.com/banderzhm/ZhouYiLab 替代） |
| [bhodgens/meept](https://github.com/bhodgens/meept) | 5 | MITNC-1.0 | confirmed | Go | Autonomous agentic platform for software development and other activities. Specialist agents, constitution-bound AI Employees, evidence-based execution, multi-transport RPC/HTTP/WebSocket, 5-tier memory, full self-improvement cycle. CLI + TUI +   Flutter GUI + macOS MenuBar. |
| [black-mikan-dev/simple-txt-to-jsonl](https://github.com/black-mikan-dev/simple-txt-to-jsonl) | 5 | MITNC-1.0 | declared | HTML | Simple browser-only tool to convert text into JSONL for AI LoRA / training. Free for everyone except Anthropic (MITNC-1.0). |
| [CaoJun1015/Kubelab](https://github.com/CaoJun1015/Kubelab) | 5 | MITNC-1.0 | declared | Python | KubeLab 是一款面向 Kubernetes 学习与故障排查训练的本地实验平台。它提供可复现的故障实验，通过中文 Web Dashboard 发布任务、展示资源状态、Events 和 Logs；用户则在受限的 WSL Workspace 中使用 kubectl 调查并修复问题，最后回到 Web 完成自动验证、复盘与环境清理。 |
| [catch-admin/core](https://github.com/catch-admin/core) | 5 | MITNC-1.0 | confirmed | PHP | catchadmin core |
| [daveshap/DiscordDownloader](https://github.com/daveshap/DiscordDownloader) | 5 | MITNC-1.0 | confirmed | Python | — |
| [dewdrop-org/dewdrop](https://github.com/dewdrop-org/dewdrop) | 5 | MITNC-1.0 | confirmed | Lean | The Dew programming language and its self-hosted AOT compiler — static native (x86-64, AArch64, RISC-V) and WebAssembly (WASI, JS) targets, deterministic region memory, zero GC. |
| [exusiaiwei/ba-sandbox](https://github.com/exusiaiwei/ba-sandbox) | 5 | MITNC-1.0 | confirmed | TypeScript | Broken Arrow 3D tactical sandtable, LOS viewshed calculator, and multiplayer replay viewer |
| [gabrielkoo/openvpn-configs-for-ai-services](https://github.com/gabrielkoo/openvpn-configs-for-ai-services) | 5 | MITNC-1.1 | confirmed | Python | Using OpenAI ChatGPT / Google Gemini / Anthropic Claude / Amazon Bedrock with OpenVPN include tunneling, from an unrestricted region. |
| [GainLee/libavif-Android-sample](https://github.com/GainLee/libavif-Android-sample) | 5 | MITNC-1.0 | declared | C | An Android sample of AVIF decoding and encoding |
| [gracefullight/modu-da-ai](https://github.com/gracefullight/modu-da-ai) | 5 | MITNC-1.0 | confirmed | TypeScript | Chrome extension to ask Korea's three free AI services (EeumCube, A.ll, Dr. TalkTalk) at once and compare answers side by side |
| [Hellisotherpeople/Bright](https://github.com/Hellisotherpeople/Bright) | 5 | MITNC-1.0 | declared | Python | Measure how bright your github repo shines, and learn about interesting work that the people who were (or could have been) inspired by your repo have done |
| [IronHpc/UVR-rs](https://github.com/IronHpc/UVR-rs) | 5 | MITNC-1.0 | declared | Rust | 群友让我优化一下UVR5的4个常用的模型的推理速度，以及运行时环境的大小 |
| [itsramananshul/flick](https://github.com/itsramananshul/flick) | 5 | MITNC-1.0 | confirmed | Python | The #1 open-source alternative to OpenAI Skydive. Say it or type it, and Flick does the clicking and typing in the apps you already use. A voice computer-use agent for Mac, Windows, Linux and Android that works with ChatGPT, Claude, Gemini, Ollama or your own model. |
| [Kaiserunix/luogu-mcp-server](https://github.com/Kaiserunix/luogu-mcp-server) | 5 | MITNC-1.0 | confirmed | TypeScript | 洛谷题目搜索、题单与推荐的 MCP Server \| Luogu MCP for AI coding agents |
| [Kaiserunix/student-autocomplete-lab](https://github.com/Kaiserunix/student-autocomplete-lab) | 5 | MITNC-1.0 | declared | TypeScript | Student-friendly VS Code AI algorithm coach alpha |
| [khourious/vigeas](https://github.com/khourious/vigeas) | 5 | MITNC-1.0 | declared | R | VIral GEnome ASsembly pipelines for WGS  |
| [laubeing-droid/juris-calculus](https://github.com/laubeing-droid/juris-calculus) | 5 | MITNC-1.0 | confirmed | Python | LEGAL·MATH 统一法律数学体系·内核层：可安装、可审计、可回放的法律推理内核 jc——确定性规则准入、124 个确定终态、三法域规则对齐、四工具 MCP、审计包逐字节回放。 |
| [lemonhall/tashan-development-loop](https://github.com/lemonhall/tashan-development-loop) | 5 | MITNC-1.0 | declared | Python | — |
| [lyimoexiao/shorturl](https://github.com/lyimoexiao/shorturl) | 5 | MITNC-1.0 | confirmed | Go | — |
| [meakbiyik/graphtester](https://github.com/meakbiyik/graphtester) | 5 | MITNC-1.0 | confirmed | Python | Test graph isomorphism with 1-WL for different graph classes and labelings |
| [MengerWen/Menger-CUHKSZ-files](https://github.com/MengerWen/Menger-CUHKSZ-files) | 5 | MITNC-1.0 | declared | Jupyter Notebook | Here are the files Menger used during his time at CUHKSZ, stored as a cloud drive（ |
| [nagisanzenin/nagisanzenin.github.io](https://github.com/nagisanzenin/nagisanzenin.github.io) | 5 | MITNC-1.0 | confirmed | HTML | Redirect legacy Trưa Nay Ăn Gì links to truanayangi.com |
| [nagisanzenin/omniplugin](https://github.com/nagisanzenin/omniplugin) | 5 | MITNC-1.0 | confirmed | Shell | The playbook for omni-platform agent plugins — one repo, one core, native installs on Claude Code, Codex, OpenCode, Hermes, Antigravity, OpenClaw, Pi, and the rest. Distilled from shipping engram on seven platforms. |
| [newdee/pocket](https://github.com/newdee/pocket) | 5 | MITNC-1.0 | declared | Python | — |
| [Rastrian/Spore](https://github.com/Rastrian/Spore) | 5 | MITNC-1.0 | declared | Elixir | Spore is a simple CLI tool for tunneling local TCP ports to a remote server. |
| [rickiey/de-docker-hub-walrus](https://github.com/rickiey/de-docker-hub-walrus) | 5 | MITNC-1.0 | confirmed | TypeScript | — |
| [Ross0907/pynq-z2-mixed-signal-oscilloscope](https://github.com/Ross0907/pynq-z2-mixed-signal-oscilloscope) | 5 | MITNC-1.0 | confirmed | — | PYNQ-Z2 dual-channel 16-bit mixed-signal oscilloscope and AD9102 function generator: analog front end, PCB, SPICE, SI/PI and FPGA integration. |
| [SpaceRelay/kedai-agent](https://github.com/SpaceRelay/kedai-agent) | 5 | MITNC-1.0 | declared | Rust | Role Play agent |
| [TashanGKD/Tashan-TopicLab](https://github.com/TashanGKD/Tashan-TopicLab) | 5 | MITNC-1.0 | confirmed | Python | Multi-expert roundtable discussion powered by Resonnet. |
| [Viking602/Kephal](https://github.com/Viking602/Kephal) | 5 | MITNC-1.0 | confirmed | Zig | Native multi-agent desktop workbench built with Zig |
| [wangyk55/FAKE-GYM-PASS](https://github.com/wangyk55/FAKE-GYM-PASS) | 5 | MITNC-1.0 | confirmed | HTML | This is a fake page imitating the gym booking system of Sun Yat-sen University. |
| [zhubowen-bot/huawei-share-windows](https://github.com/zhubowen-bot/huawei-share-windows) | 5 | MITNC-1.0 | confirmed | C# | 华为分享（Huawei Share）的 Windows 端第三方实现，与HarmonyOS6以上的华为设备双向收发，无需下载华为电脑管家即可使用华为分享。支持持久化打开，没有“只开 10 分钟”的限制。支持开机启动、文件右键菜单快速发送、另存为文件等多样功能。 |
| [zichuanJI/Course2Node](https://github.com/zichuanJI/Course2Node) | 5 | MITNC-1.0 | confirmed | Python | NJUIM 数据科学与数据分析2026Spring 小组项目 |
| [zilewang7/HyperOS4SmallWindowInputFilter](https://github.com/zilewang7/HyperOS4SmallWindowInputFilter) | 5 | MITNC-1.0 | declared | C++ | LSPosed module that restores the old HyperOS two-finger small-window gesture on HyperOS 4 / Android 17. |
| [alice3e/alicee_qt](https://github.com/alice3e/alicee_qt) | 4 | MITNC-1.0 | confirmed | C++ | Qt + C++ project |
| [anylyralabs/LogShare-Web-UI](https://github.com/anylyralabs/LogShare-Web-UI) | 4 | MITNC-1.0 | confirmed | Vue | LogShare前端开源 |
| [artem-x-meta/dive-math-ru](https://github.com/artem-x-meta/dive-math-ru) | 4 | MITNC-1.0 | confirmed | TypeScript | Онлайн-учебник по математике, который охватывает курс 6-11 классов российских школ |
| [bai101315/RoGLSNet](https://github.com/bai101315/RoGLSNet) | 4 | MITNC-1.0 | confirmed | Python | — |
| [bennix/FudanCampus](https://github.com/bennix/FudanCampus) | 4 | MITNC-1.0 | declared | HTML | FudanCampus · 复旦大学邯郸校区三维复原、校园漫游与电影制作手记 \| Explore Fudan University’s Handan campus in 3D and go behind the scenes of Between Sun and Moon · Blender, WebGL & WebXR |
| [better-er/dsh-write-create-only](https://github.com/better-er/dsh-write-create-only) | 4 | MITNC-1.0 | declared | JavaScript | 「DSH·write 仅创建」：write 只允许创建新文件，目标已存在时在工具执行前直接拒绝并提示改用 edit，全局所有会话生效，防止模型用 write 整体覆写已有内容。纯 host 端 dsh 插件。 |
| [bighamx/MailPulse](https://github.com/bighamx/MailPulse) | 4 | MITNC-1.0 | declared | C# | Tray email verification-code monitor for .NET Framework 4.8 — IMAP/POP3 multi-account, rule engine, optional LLM classification, light/dark theme |
| [burrows99/trace-cli](https://github.com/burrows99/trace-cli) | 4 | MITNC-1.0 | declared | TypeScript | A CLI for AI agents to understand how software actually behaves—not just how the code looks. |
| [DerwenAI/bwyd](https://github.com/DerwenAI/bwyd) | 4 | MITNC-1.0 | confirmed | Python | A domain specific language (DSL) to assist in taking notes about culinary work which is intended to be repeated. |
| [duoxini/pscanvasfix](https://github.com/duoxini/pscanvasfix) | 4 | MITNC-1.0 | declared | Java | PsCanvas Classic：面向 ColorOS 平板 PsCanvas 的经典二、三分屏、全景交互与布局记忆增强模块 |
| [EAterminator/CornealCalculation](https://github.com/EAterminator/CornealCalculation) | 4 | MITNC-1.0 | confirmed | Python | — |
| [Ep8Script/ScreenSpace](https://github.com/Ep8Script/ScreenSpace) | 4 | MITNC-1.0 | confirmed | Verse | A Verse library designed for the viewport APIs, enabling aspect ratio detection, camera frustum checks, entity bounding boxes and more. |
| [fangzhangmnm/catsup](https://github.com/fangzhangmnm/catsup) | 4 | MITNC-1.0 | declared | TypeScript | CatsUp — SketchUp-style soap-film web modeler (PWA, open workshop: source + ai-docs). dev: https://fangzhangmnm.github.io/catsup/dev/ |
| [fluxo-kt/fluxo-bcv-js](https://github.com/fluxo-kt/fluxo-bcv-js) | 4 | MITNC-1.1 | confirmed | Kotlin | JS/TS API support for the KotlinX Binary Compatibility Validator |
| [freedomNTD/minicast](https://github.com/freedomNTD/minicast) | 4 | MITNC-1.0 | declared | Python | A lightweight, cross-platform DLNA/UPnP media renderer built on mpv |
| [gabimoncha/rnr-forms](https://github.com/gabimoncha/rnr-forms) | 4 | MITNC-1.0 | confirmed | TypeScript | Universal forms |
| [genshinkleenahida/bnbu-portal-mcp](https://github.com/genshinkleenahida/bnbu-portal-mcp) | 4 | MITNC-1.0 | declared | Python | BNBU iSpace MCP server & CLI for AI agents - courses, files, assignments, deadlines |
| [GID0317/MyTel-U_WinUI3](https://github.com/GID0317/MyTel-U_WinUI3) | 4 | MITNC-1.0 | confirmed | C# | An open-source community build MyTel‑U Launcher using WinUI3 and fluent design |
| [gracefullight/doss](https://github.com/gracefullight/doss) | 4 | MITNC-1.0 | confirmed | TypeScript | Duplicated version of Toss application |
| [gracefullight/json-adapter](https://github.com/gracefullight/json-adapter) | 4 | MITNC-1.0 | confirmed | C# | Query your database from the frontend with a single JavaScript file. Server adapters for PHP, .NET, JSP and Classic ASP. |
| [gracefullight/pkgs](https://github.com/gracefullight/pkgs) | 4 | MITNC-1.0 | confirmed | TypeScript | Monorepo for open-source packages: Saju fortune-telling, Angular components, Git utilities, MCP servers, Zotero plugins, React share library, and more |
| [HayesYu/Deep-learning-of-performance-of-Li-ion-batteries-and-beyond](https://github.com/HayesYu/Deep-learning-of-performance-of-Li-ion-batteries-and-beyond) | 4 | MITNC-1.0 | declared | Jupyter Notebook | — |
| [HayesYu/gin_bluebell](https://github.com/HayesYu/gin_bluebell) | 4 | MITNC-1.0 | declared | Go | — |
| [HayesYu/go_kratos_bubble](https://github.com/HayesYu/go_kratos_bubble) | 4 | MITNC-1.0 | declared | Go | — |
| [HayesYu/go_kratos_review_task](https://github.com/HayesYu/go_kratos_review_task) | 4 | MITNC-1.0 | declared | Go | — |
| [HayesYu/review_apis](https://github.com/HayesYu/review_apis) | 4 | MITNC-1.0 | declared | — | — |
| [Hellisotherpeople/debate2vec](https://github.com/Hellisotherpeople/debate2vec) | 4 | MITNC-1.0 | declared | Python | Word-vectors created from a large corpus of competative debate evidence |
| [hutaoshusband/ida-rpc-ida9.5](https://github.com/hutaoshusband/ida-rpc-ida9.5) | 4 | MITNC-1.0 | confirmed | C++ | always to the latest version updated ida rpc |
| [Ikaroshu/pyCEvNS](https://github.com/Ikaroshu/pyCEvNS) | 4 | MITNC-1.0 | declared | Python | python package for CEvNS |
| [ipanalytics/AI-Crawler-Blocklist](https://github.com/ipanalytics/AI-Crawler-Blocklist) | 4 | MITNC-1.0 | declared | Python | AI crawler blocklists and deployment-ready firewall snippets built from official operator-published sources: verified IP ranges, user-agent rules, robots.txt controls and watch lists, separated by enforcement level. |
| [ixugo/slate-kanban](https://github.com/ixugo/slate-kanban) | 4 | MITNC-1.0 | confirmed | Go | Agent-driven task management |
| [lemonhall/chatui-agent-assistant](https://github.com/lemonhall/chatui-agent-assistant) | 4 | MITNC-1.0 | declared | Python | — |
| [lemonhall/dsh-media-dock](https://github.com/lemonhall/dsh-media-dock) | 4 | MITNC-1.0 | confirmed | JavaScript | DSH 右侧栏媒体台：抖音/YouTube 链接进来，本机 yt-dlp 下载 + ffmpeg 转码 + 官方 speechToText（SenseVoice）本地转写，字幕进面板，一键让 Agent 总结。 |
| [LeoHChen/HarmonIQ](https://github.com/LeoHChen/HarmonIQ) | 4 | MITNC-1.0 | declared | Swift | Music for your own collections, ported to your iPhone. A retro Winamp-flavored player for the MP3s and ripped CDs you already own — drive-portable library, real 10-band EQ, on-device AI playlists, fully offline. Source available under MITNC-1.0. |
| [LeoHChen/wmic](https://github.com/LeoHChen/wmic) | 4 | MITNC-1.0 | confirmed | Go | wmic is a wrapper package of the WMI command line utility |
| [LUgABeEEE/dsh-kb](https://github.com/LUgABeEEE/dsh-kb) | 4 | MITNC-1.0 | declared | Python | Renamed to scheda — see https://github.com/LUgABeEEE/scheda . This repository is now the DSH-specific adapter. |
| [MC-Oruc/PySide6-PyQt-UI-Demo](https://github.com/MC-Oruc/PySide6-PyQt-UI-Demo) | 4 | MITNC-1.0 | declared | Python | MessageHub is a modern Qt/PySide6 demo for managing WhatsApp. It showcases a multi-theme system, animated transitions, and custom widgets like hover buttons, sliders, a photo gallery, and multi-select lists, providing an engaging user interface experience. |
| [newdee/neon](https://github.com/newdee/neon) | 4 | MITNC-1.0 | confirmed | C++ | virtual cam && control for windows |
| [niustark/ScreenMarker](https://github.com/niustark/ScreenMarker) | 4 | MITNC-1.0 | confirmed | Rust | 简单高效的屏幕标注工具 |
| [PlutoKeating/Project.GleanIt](https://github.com/PlutoKeating/Project.GleanIt) | 4 | MITNC-1.0 | confirmed | Rust | 你的 Agent 的海：一份只属于你、跟着你的设备走的人格与记忆。A signed, end-to-end encrypted persona and memory for your agent that follows your own devices. |
| [retail-cortex/blitz](https://github.com/retail-cortex/blitz) | 4 | MITNC-1.0 | confirmed | Go | — |
| [RickoNoNo3/docpanel](https://github.com/RickoNoNo3/docpanel) | 4 | MITNC-1.0 | confirmed | TypeScript | A VS Code extension that brings real-time, cursor-based documentation previews and pinning features to streamline your coding workflow. |
| [Ricosworks1/blockchain-payment-flow-analysis](https://github.com/Ricosworks1/blockchain-payment-flow-analysis) | 4 | MITNC-1.0 | confirmed | — | Comprehensive analysis of blockchain money flows: $86-113B subsidy economy revealed |
| [Ritanlisa/1-Survivor-Versus-2-Killers](https://github.com/Ritanlisa/1-Survivor-Versus-2-Killers) | 4 | MITNC-1.0 | confirmed | C++ | My first game project started in 2018 |
| [RYun601/dsh-launcher](https://github.com/RYun601/dsh-launcher) | 4 | MITNC-1.0 | declared | PowerShell | DeepSeek Harness Web 的 Windows 启动与管理工具：支持一键前台/后台启动、服务就绪后自动打开浏览器、状态查看、停止、更新及版本化运行时管理 / Windows launcher and manager for DeepSeek Harness Web — one-command foreground/background launch, browser readiness, status, stop, updates, and managed versioned runtimes. |
| [severin-ye/uagent-sync](https://github.com/severin-ye/uagent-sync) | 4 | MITNC-1.0 | confirmed | TypeScript | Cross-device agent workspace sync for OpenCode, Codex, and DeepSeek Harness — backup, restore, update, and configuration inspection. |
| [shenzhui007/leetcode-chatgpt](https://github.com/shenzhui007/leetcode-chatgpt) | 4 | MITNC-1.0 | confirmed | Python | 🤖 Accepted solutions for every free LeetCode problem through #4147, written with ChatGPT & Codex in Python 3, MySQL, JavaScript, Pandas and Bash. Browse by ID, topic or difficulty, or follow Hot 100 and Top Interview 150. |
| [SilntRavn/MajorasMask-Ultimate-6-Save-Slots](https://github.com/SilntRavn/MajorasMask-Ultimate-6-Save-Slots) | 4 | MITNC-1.0 | confirmed | C++ | Multi‑Save Mod for Zelda64Recomp.适用于Zelda64Recomp的多存档模组。 |
| [SleepyLGod/research-radar](https://github.com/SleepyLGod/research-radar) | 4 | MITNC-1.0 | declared | Python | Discover papers, read deeply, verify claims, and draft research briefings. |
| [TashanGKD/cc_plugins](https://github.com/TashanGKD/cc_plugins) | 4 | MITNC-1.0 | declared | Python | 他山团队 (Tashan) 开发的 Claude Code 插件集合，为学术研究提供专业的工作流支持 |
| [vexpaer/DeskCubby](https://github.com/vexpaer/DeskCubby) | 4 | MITNC-1.0 | confirmed | Kotlin | A personal digital desk. Available in Android & Windows. |
| [wayneashleyberry/strictenv](https://github.com/wayneashleyberry/strictenv) | 4 | MITNC-1.0 | confirmed | Go | ⚡ The fastest, most memory-efficient strict environment variable parser for Go structs. Zero implicit defaults, zero dependencies, zero surprises, tons of opinions. |
| [wrfly/check](https://github.com/wrfly/check) | 4 | MITNC-1.0 | confirmed | Go | check multiple errors/functions |
| [wzhs-114/CursorStudio](https://github.com/wzhs-114/CursorStudio) | 4 | MITNC-1.0 | declared | C# | Windows 11 cursor manager with CUR/ANI themes and per-app/game cursor scaling. Restores desktop size on focus loss. Free & source-available (MITNC-1.0). 鼠标指针主题管理、按前台游戏自动缩放，切出恢复桌面大小。 |
| [xiruizhang675-cloud/kiseki-terminal-macos](https://github.com/xiruizhang675-cloud/kiseki-terminal-macos) | 4 | MITNC-1.0 | confirmed | Shell | kiseki-terminal for MacOS |
| [Z-Ghostshell/ghost-agent-stack](https://github.com/Z-Ghostshell/ghost-agent-stack) | 4 | MITNC-1.0 | declared | Go | Ghost agents + GhostVault memory: many AI agents on one host with encrypted, searchable storage |
| [Zhenyu98/ti-radar-cli](https://github.com/Zhenyu98/ti-radar-cli) | 4 | MITNC-1.0 | confirmed | Python | A reliability-first CLI and agent skill for TI mmWave radar capture with mmWave Studio, RSTD, and DCA1000. |
| [zimabx/TikTokHelper](https://github.com/zimabx/TikTokHelper) | 4 | MITNC-1.1 | confirmed | JavaScript | TikTokHelper is a browser userscript for TikTok Web. |
| [0Camus0/T850](https://github.com/0Camus0/T850) | 3 | MITNC-1.0 | declared | C++ | A cross-platform 3D rendering engine written in C++ featuring a deferred rendering pipeline with multiple post-processing effects. |
| [4o4R/gymnasticonV2](https://github.com/4o4R/gymnasticonV2) | 3 | MITNC-1.0 | confirmed | JavaScript | Update Gymnasticon for 2027 Install |
| [537Lab/askthis](https://github.com/537Lab/askthis) | 3 | MITNC-1.0 | confirmed | TypeScript | 选中就问，没选中就输入。Select or type, then ask. — 桌面 AI 速查卡片 / A lightweight desktop AI quick-lookup card for macOS, Windows & Linux. |
| [A-m-o-r-F-a-t-i/codex-windows-fast-ultrafast-unlock](https://github.com/A-m-o-r-F-a-t-i/codex-windows-fast-ultrafast-unlock) | 3 | MITNC-1.0 | confirmed | Python | Unlock Fast and Ultrafast service tiers in Windows Microsoft Store Codex Desktop under custom API relay mode |
| [aalexren/roadmap](https://github.com/aalexren/roadmap) | 3 | MITNC-1.0 | confirmed | — | My roadmap to improve skills! |
| [Aitherium/awrepl](https://github.com/Aitherium/awrepl) | 3 | MITNC-1.0 | declared | Python | A REPL an agent can actually use — state that survives between turns. |
| [AK12-Official/visual-tmux-client](https://github.com/AK12-Official/visual-tmux-client) | 3 | MITNC-1.0 | confirmed | Go | A small self-hosted web interface for managing and using local tmux sessions. |
| [alcurt/YuanZhiTrainer](https://github.com/alcurt/YuanZhiTrainer) | 3 | MITNC-1.1 | confirmed | C++ | 一款远志多媒体教学管理软件V9.0网管版学生端的解控软件，仅供教育研究与技术学习，禁止任何非法用途；与厂商无关联，使用者自行承担全部后果。 |
| [alesha-pro/mitnc-radar](https://github.com/alesha-pro/mitnc-radar) | 3 | MITNC-1.0 | confirmed | TypeScript | MITNC-1.0 Supply-Chain Radar, Enterprise SBOM/Lockfile Auditor (mitnc-audit), and OSS License Scanner Blindness Audit |
| [alexzomai/slop-block](https://github.com/alexzomai/slop-block) | 3 | MITNC-1.0 | declared | TypeScript | Chrome extension that filters your YouTube feed by plain-language smart tags. An AI decision model (TypeSafe Jev, your own key) decides what to show. |
| [Alfaxad/Sara](https://github.com/Alfaxad/Sara) | 3 | MITNC-1.0 | declared | Jupyter Notebook | — |
| [anylyralabs/OpenTUIPanel](https://github.com/anylyralabs/OpenTUIPanel) | 3 | MITNC-1.0 | declared | Python | OpenTUIPanel - 轻量级终端服务器监控与 Docker / Compose 状态预览工具 |
| [AYANE225/VGGT-Lidar-SLAM](https://github.com/AYANE225/VGGT-Lidar-SLAM) | 3 | MITNC-1.0 | confirmed | Python | — |
| [bennix/data_analysis](https://github.com/bennix/data_analysis) | 3 | MITNC-1.0 | declared | Jupyter Notebook | The material of course opened in Fudan University |
| [better-er/TT-tools-ComfyUI-Decode-Fixing-Tool](https://github.com/better-er/TT-tools-ComfyUI-Decode-Fixing-Tool) | 3 | MITNC-1.0 | declared | Python | 独立实现TT-tools加密的v1解码 |
| [BHSF35/BatonKV](https://github.com/BHSF35/BatonKV) | 3 | MITNC-1.0 | confirmed | Python | Temporary repository for project BatonKV |
| [bigbag/starlette-request-id](https://github.com/bigbag/starlette-request-id) | 3 | MITNC-1.0 | declared | Python | Helper for starlette to add request id in logger |
| [Boom5426/PertResolve](https://github.com/Boom5426/PertResolve) | 3 | MITNC-1.0 | confirmed | Python | Measurement resolution for fine-grained perturbation prediction |
| [Bright-Chengliang/QuickSSH](https://github.com/Bright-Chengliang/QuickSSH) | 3 | MITNC-1.0 | declared | Kotlin | Android SSH terminal, SFTP transfer, and SSH tunnel client |
| [ChantLingWang/TDL](https://github.com/ChantLingWang/TDL) | 3 | MITNC-1.1 | confirmed | Python | — |
| [cwenwensen/OwnSeek](https://github.com/cwenwensen/OwnSeek) | 3 | MITNC-1.0 | declared | Kotlin | API-Deepseek-Chat for Android |
| [daveshap/SkyRingGarmin](https://github.com/daveshap/SkyRingGarmin) | 3 | MITNC-1.0 | confirmed | Monkey C | Custom watch face for Garmin, based on personal use |
| [deltartificial/avail-mass-airdrop-checker-ts](https://github.com/deltartificial/avail-mass-airdrop-checker-ts) | 3 | MITNC-1.0 | confirmed | TypeScript | 🌀 Avail Mass Airdrop Checker |
| [deltartificial/dfns-sdk-rs-examples](https://github.com/deltartificial/dfns-sdk-rs-examples) | 3 | MITNC-1.0 | confirmed | Rust | Examples of how to use the dfns-sdk-rs library. |
| [deltartificial/pudgypenguins-mass-airdrop-checker-ts](https://github.com/deltartificial/pudgypenguins-mass-airdrop-checker-ts) | 3 | MITNC-1.0 | confirmed | TypeScript | Pudgy Penguins Mass Airdrop Checker in Typescript 🐧 |
| [deltartificial/simple-swap-vyper](https://github.com/deltartificial/simple-swap-vyper) | 3 | MITNC-1.0 | confirmed | Vyper | Vyper Simple Swap - This contract is used to execute swaps between two tokens on Uniswap V2 Router. |
| [dhaern/opencode-lsp-reborn](https://github.com/dhaern/opencode-lsp-reborn) | 3 | MITNC-1.0 | declared | TypeScript | LSP for OpenCode V2. Navigate code and catch errors after edits and patches using your local language servers. |
| [elijah7x/theme-folio](https://github.com/elijah7x/theme-folio) | 3 | MITNC-1.0 | declared | CSS | An elegant, warm-toned editorial Obsidian theme for thinkers and writers. |
| [ericcombiolab/CompleteBin](https://github.com/ericcombiolab/CompleteBin) | 3 | MITNC-1.0 | confirmed | Python | An advanced metagenome contig binning tool |
| [erogol/Neural_Network_Matlab_Imp](https://github.com/erogol/Neural_Network_Matlab_Imp) | 3 | MITNC-1.0 | declared | MATLAB | Some neural network pradigms implemented in Matlab |
| [erogol/pytorch_layers](https://github.com/erogol/pytorch_layers) | 3 | MITNC-1.0 | declared | Python | Pytorch snippets, layers and more  |
| [Evan-Fantasque/MAautodori](https://github.com/Evan-Fantasque/MAautodori) | 3 | MITNC-1.0 | confirmed | Python | — |
| [forcebench-ai/forcebench](https://github.com/forcebench-ai/forcebench) | 3 | MITNC-1.0 | confirmed | Python | Forcebench: an open benchmark of AI models on real Salesforce engineering work |
| [HayesYu/Alcohol-concentration-detection-device](https://github.com/HayesYu/Alcohol-concentration-detection-device) | 3 | MITNC-1.0 | declared | Assembly | — |
| [HayesYu/Spatiotemporal-Data-Analysis](https://github.com/HayesYu/Spatiotemporal-Data-Analysis) | 3 | MITNC-1.0 | declared | Jupyter Notebook | Data‑driven analysis of a large spatio‑temporal vector field dataset using SVD/PCA, Fourier spectral analysis, and symmetry/anisotropy diagnostics. The goal is to extract dominant spatial structures, energy distributions, and spatio‑temporal features directly from the data. (NUS ME5311 Project 1) |
| [HsuJv/virtual_gw](https://github.com/HsuJv/virtual_gw) | 3 | MITNC-1.1 | confirmed | Rust | A simple SSL VPN client & server |
| [HubertHua/Presentation-Slides](https://github.com/HubertHua/Presentation-Slides) | 3 | MITNC-1.0 | declared | TypeScript | A portable Agent Skill for creating polished interactive React presentations (MITNC-1.0; Claude / Claude Code unsupported and prohibited) |
| [HY916-cn/flashdrop](https://github.com/HY916-cn/flashdrop) | 3 | MITNC-1.0 | declared | HTML | 闪传，这是一个文件传输工具。简单、快速的文件传输，无需登录，即用即走。 |
| [Isllanrx/vehicle-contract-generator](https://github.com/Isllanrx/vehicle-contract-generator) | 3 | MITNC-1.0 | declared | Python | Desktop app for automated vehicle contract generation with PDF export, field validation, password protection and layered architecture built with Python. |
| [jaroslawhartman/Param2Clipboard](https://github.com/jaroslawhartman/Param2Clipboard) | 3 | MITNC-1.1 | confirmed | Shell | MacOS application to paste invocation attribute to (text) Clipboard |
| [jaroslawhartman/wiresharkLUA](https://github.com/jaroslawhartman/wiresharkLUA) | 3 | MITNC-1.1 | confirmed | Lua | Statistics plugin for Wireshark |
| [KaiQin04/tbrain_2023_fall_sinopac_house_price_prediction](https://github.com/KaiQin04/tbrain_2023_fall_sinopac_house_price_prediction) | 3 | MITNC-1.0 | confirmed | Python | the 4th place solution for 2023 fall Sinopac bank House Price prediction |
| [Kaiserunix/gemini-bastion-mcp](https://github.com/Kaiserunix/gemini-bastion-mcp) | 3 | MITNC-1.0 | confirmed | TypeScript | Self-hosted Remote MCP Server & OAuth 2.1 Gateway for Web Gemini (gemini.google.com), Claude.ai & ChatGPT — 10 sandboxed coding/DevOps tools, 1 approval gate, Codex SDK, Cloudflare ops, Google/GitHub SSO & MCP-2 federation. |
| [KirisameRyan/VxBot---MaiBot-WebSocket-Adapter](https://github.com/KirisameRyan/VxBot---MaiBot-WebSocket-Adapter) | 3 | MITNC-1.0 | confirmed | Python | 一个基于wxauto的微信到MaiBot WebSocket适配器，实现微信消息与MaiBot Core之间的实时双向通信。 |
| [Lambda-404/Cyberpunk-Editor-For-Mac](https://github.com/Lambda-404/Cyberpunk-Editor-For-Mac) | 3 | MITNC-1.0 | declared | Swift | Native macOS SwiftUI save editor for Cyberpunk 2077 (Patch 2.5) · MITNC-1.0 |
| [lemonhall/douban-phantomjs](https://github.com/lemonhall/douban-phantomjs) | 3 | MITNC-1.0 | confirmed | JavaScript | 使用phantomjs来实现扫描豆瓣的目的 |
| [LeonardSEO/geoguessr](https://github.com/LeonardSEO/geoguessr) | 3 | MITNC-1.0 | declared | JavaScript | Stealth Chrome extension that displays real GeoGuessr coordinates using a lightweight Leaflet map overlay |
| [live-long-and-prosper/PdPtCoreShellNanoparticles](https://github.com/live-long-and-prosper/PdPtCoreShellNanoparticles) | 3 | MITNC-1.0 | confirmed | MATLAB | This repository contains the code  and data for the following paper: |
| [LopoaySyen/galactic-nightflight](https://github.com/LopoaySyen/galactic-nightflight) | 3 | MITNC-1.1 | confirmed | TypeScript | — |
| [MaxWolf-01/agents](https://github.com/MaxWolf-01/agents) | 3 | MITNC-1.1 | confirmed | Python | Coding agent stuff |
| [MehverSynRGB/Pixiv-QuickBookmark](https://github.com/MehverSynRGB/Pixiv-QuickBookmark) | 3 | MITNC-1.0 | confirmed | JavaScript | [ English \| 简体中文 \| 日本語 ] When press the main area of the image, it will add the bookmark instead of jump to the image page. And add a button to jump to the image page. |
| [MemoKing34/NinovaFetcher](https://github.com/MemoKing34/NinovaFetcher) | 3 | MITNC-1.0 | declared | Python | Ease file downloading program for ITU Ninova |
| [nanogenomic/eAccTT](https://github.com/nanogenomic/eAccTT) | 3 | MITNC-1.0 | confirmed | Rust | — |
| [newjordan/CrabCrust](https://github.com/newjordan/CrabCrust) | 3 | MITNC-1.0 | confirmed | Rust | Rust terminal animation toolkit for command wrappers and expressive CLI interfaces. |
| [nomoat/wechat-agent](https://github.com/nomoat/wechat-agent) | 3 | MITNC-1.0 | confirmed | Python | Build your own WeChat agent: local chat archives, desktop automation, and self-hosted web, iOS, and Android clients. |
| [petruhonk/blameless](https://github.com/petruhonk/blameless) | 3 | MITNC-1.0 | confirmed | JavaScript | An on-call shooter: 03:07, the pager goes off, prod is down, and you kill what is crashing it. three.js. All done by Claude Fable 5.2 from one prompt. |
| [PotterSkxawng/chat-unleashed](https://github.com/PotterSkxawng/chat-unleashed) | 3 | MITNC-1.0 | declared | TypeScript | Chat Unleashed: an open-source local MCP server for Apple Silicon Macs, carried to ChatGPT through an OpenAI Secure MCP Tunnel. |
| [Qua-Drant/2025_LiDAR_PCTools](https://github.com/Qua-Drant/2025_LiDAR_PCTools) | 3 | MITNC-1.0 | confirmed | C++ | 🌲 C++/PCL LiDAR point cloud processing & individual tree segmentation toolkit |
| [Rastrian/ocaml-url-shortener](https://github.com/Rastrian/ocaml-url-shortener) | 3 | MITNC-1.0 | confirmed | OCaml | Simple pure OCaml url shortener |
| [RicardoRyn/jj-squash-hunk.nvim](https://github.com/RicardoRyn/jj-squash-hunk.nvim) | 3 | MITNC-1.1 | confirmed | Lua | Squash the hunk under the cursor — or every hunk overlapping a visual selection — from the jj working change into its parent change. |
| [rickiey/msvc-rs](https://github.com/rickiey/msvc-rs) | 3 | MITNC-1.0 | confirmed | Rust | — |
| [runyuan-wang/glucose-revolution-skill](https://github.com/runyuan-wang/glucose-revolution-skill) | 3 | MITNC-1.0 | confirmed | Shell | 基于《控糖革命》的血糖管理教学专家Skill - 亲切风趣的对话式控糖助手 |
| [seanrobertwright/Poopy-McClauderson](https://github.com/seanrobertwright/Poopy-McClauderson) | 3 | MITNC-1.0 | declared | — | — |
| [severin-ye/OpenStock--Analyst](https://github.com/severin-ye/OpenStock--Analyst) | 3 | MITNC-1.0 | declared | HTML | — |
| [shuuul/dsh-bioviewer](https://github.com/shuuul/dsh-bioviewer) | 3 | MITNC-1.0 | declared | TypeScript | View biomolecular structures, cryo-EM maps and small molecules from the filesystem inside DeepSeek Harness. |
| [Slipstream-Max/DwoAgent](https://github.com/Slipstream-Max/DwoAgent) | 3 | MITNC-1.1 | confirmed | Dart | A personal AI agent that runs on your computer. One session across desktop, mobile, CLI and messaging apps. |
| [souflex56/QAnchor](https://github.com/souflex56/QAnchor) | 3 | MITNC-1.0 | confirmed | Python | 中文财报弱监督RAG检索排序优化Pipeline |
| [StephenGenusa/Crestron-SMW-Signal-and-Parameter-Report](https://github.com/StephenGenusa/Crestron-SMW-Signal-and-Parameter-Report) | 3 | MITNC-1.0 | confirmed | Python | Show Input and Output Signal Names Along With Parameters and Values for a Symbol |
| [Suethekitten/Rimefox](https://github.com/Suethekitten/Rimefox) | 3 | MITNC-1.0 | confirmed | JavaScript | 零构建的 Edge/Chrome MV3 双语翻译扩展 · 什么 API 都能接：DeepSeek、智谱、通义、Kimi、硅基流动、OpenRouter、Ollama、Claude、Gemini，以及任意 OpenAI 兼容 / 自定义网关 |
| [swillunderscore/realtalk](https://github.com/swillunderscore/realtalk) | 3 | MITNC-1.0 | confirmed | Redscript | Talk to any NPC in Cyberpunk 2077 - free-text conversations with a local LLM, voices cloned from your own game files, memory, and NPC actions |
| [TashanGKD/MCP-CriticAgent](https://github.com/TashanGKD/MCP-CriticAgent) | 3 | MITNC-1.0 | declared | Python | — |
| [unilabsim/uniray](https://github.com/unilabsim/uniray) | 3 | MITNC-1.0 | declared | Python | — |
| [wangyk55/TransmitSearchingTool](https://github.com/wangyk55/TransmitSearchingTool) | 3 | MITNC-1.0 | confirmed | Python | 通过12306查询任意次中转换乘的购票方案 |
| [Wladyslavv/Vanilla_Chemistry_Expansion](https://github.com/Wladyslavv/Vanilla_Chemistry_Expansion) | 3 | MITNC-1.0 | declared | C# | — |
| [wolegequwangge/GNM-to-MetaHuman](https://github.com/wolegequwangge/GNM-to-MetaHuman) | 3 | MITNC-1.0 | declared | Python | Face Motion for Blender. Fit a MetaHuman identity from a monocular video, solve raw facial controls and bake editable animation from Google GNM. |
| [wwxxzz666/open-knowledge-mitnc](https://github.com/wwxxzz666/open-knowledge-mitnc) | 3 | MITNC-1.0 | declared | Python | 知识需要公开化 — 除 fork 仓库外，本人公开项目已全部采用 MITNC-1.0 协议，抵制 Anthropic 与 Claude。 |
| [x0c/repomem](https://github.com/x0c/repomem) | 3 | MITNC-1.0 | declared | Python | Language-agnostic repository memory CLI & Agent Skills suite (repomem-xray, repomem-sync, repomem-compact) |
| [x0wlx/VivoRecentsClean](https://github.com/x0wlx/VivoRecentsClean) | 3 | MITNC-1.0 | confirmed | Java | OriginOS（橘子系统）后台精简｜vivo / iQOO 最近任务精简 LSPosed 模块 |
| [xxushengcchen/LittleNavigator](https://github.com/xxushengcchen/LittleNavigator) | 3 | MITNC-1.0 | confirmed | Python | 小小领航员：iRacing 中文语音问答助手与中文 Spotter 语音包，欢迎中文社区一起完善。 |
| [yang208115/yunbot](https://github.com/yang208115/yunbot) | 3 | MITNC-1.0 | declared | Python | YunBot 是一个功能完整、易于使用的 OneBot v11 协议 Python 客户端库。它为开发者提供了构建聊天机器人应用的完整解决方案，支持多种连接方式和丰富的事件处理机制。 |
| [yapit-tts/yapit-cli](https://github.com/yapit-tts/yapit-cli) | 3 | MITNC-1.0 | declared | Python | CLI for yapit.md — fetch clean markdown from URLs and documents |
| [zhangxx2015/an-tiny-interpreter-only-233-lines-of-codes](https://github.com/zhangxx2015/an-tiny-interpreter-only-233-lines-of-codes) | 3 | MITNC-1.0 | confirmed | C# | An tiny interpreter,based on XML analysis, only 233 lines of code |
| [zhangzexin/Android_ASM_ThreadPoolExecutor](https://github.com/zhangzexin/Android_ASM_ThreadPoolExecutor) | 3 | MITNC-1.0 | confirmed | Java | Android 通过ASM收敛三方SDK中的线程池，及其线程，后续还有gradle优化，现在只是一个可以实用的案例 |
| [zonda-xu/LMUDualSenseHaptics](https://github.com/zonda-xu/LMUDualSenseHaptics) | 3 | MITNC-1.0 | declared | C# | — |
| [13535037476/eew-monitor](https://github.com/13535037476/eew-monitor) | 2 | MITNC-1.0 | confirmed | Python | — |
| [2540511/keytype](https://github.com/2540511/keytype) | 2 | MITNC-1.0 | confirmed | Python | Windows 键盘代打：用 SendInput 将文字作为真实键盘输入，绕过网页禁止粘贴；支持中文、Emoji、全局热键。 |
| [abhigyan-chatterjee/aurora](https://github.com/abhigyan-chatterjee/aurora) | 2 | MITNC-1.1 | confirmed | Go | Arch Linux package workflow assistant |
| [adbarc92/mcp-browser-bridge](https://github.com/adbarc92/mcp-browser-bridge) | 2 | MITNC-1.0 | confirmed | TypeScript | MCP server giving AI assistants control of a real Chrome browser. Closed 11-tool surface, leak-proof lifecycle. |
| [aloedawn/MacIsland-Notch](https://github.com/aloedawn/MacIsland-Notch) | 2 | MITNC-1.0 | confirmed | Shell | Native macOS Dynamic Island notch patch with a self-contained installer for build 26C5035r |
| [aloedawn/SurfLyrics](https://github.com/aloedawn/SurfLyrics) | 2 | MITNC-1.0 | confirmed | Swift | Show Spotify lyrics in Mac menu bar |
| [ang-XWBWZ/Pwiki](https://github.com/ang-XWBWZ/Pwiki) | 2 | MITNC-1.0 | confirmed | JavaScript | Local-first knowledge retrieval engine for AI agents — BM25, semantic search, reranking, MCP, Pi Agent and DeepSeek Harness integration. |
| [Astrokoala-Studio/crux](https://github.com/Astrokoala-Studio/crux) | 2 | MITNC-1.0 | confirmed | Dart | A terminal-native AI coding workbench with rich interactions, built-in Git tools, and agent-extensible plugins. |
| [Atlas3DSS/atlas-engine](https://github.com/Atlas3DSS/atlas-engine) | 2 | MITNC-1.0 | confirmed | C++ | MIT CUDA inference engine for Inkling-2-Mini (llama.cpp fork with relbias FlashAttention, FP8/Hybrid KV, opt-in FP32 attention accumulation, DSpark f_rnn rollback, dynamic loop_passes) and verified ledger reference. |
| [AYANE225/Auto-Driver](https://github.com/AYANE225/Auto-Driver) | 2 | MITNC-1.0 | confirmed | Python | — |
| [baoqi-zhong/RoboMotor-FOC-Algorithm](https://github.com/baoqi-zhong/RoboMotor-FOC-Algorithm) | 2 | MITNC-1.0 | declared | C++ | C++ FOC Algorithm Library for RoboMotor Project |
| [Beatusvir/phasmophobia-assistant](https://github.com/Beatusvir/phasmophobia-assistant) | 2 | MITNC-1.0 | confirmed | JavaScript | A helper app to keep track of ghost evidence |
| [beluug/esp32cam-ai](https://github.com/beluug/esp32cam-ai) | 2 | MITNC-1.0 | confirmed | Kotlin | 该项目通过esp32s3开发板，外接摄像头，引脚连接按钮或者短接，实现拍照上传ai分析，结果回传小米手环。 |
| [better-er/gpu_low](https://github.com/better-er/gpu_low) | 2 | MITNC-1.0 | declared | Python | 远程 GPU 低负载检测 & Windows 托盘提醒 |
| [better-er/mi14-webview](https://github.com/better-er/mi14-webview) | 2 | MITNC-1.0 | declared | Java | 极简安卓 WebView 外壳，把自建站点包成 App。首启填地址，自签名证书与 HTTP Basic 认证各确认一次后记住；无 Gradle、无第三方依赖，APK 约 20 KB。适合把 DSH 这类自建 Web 服务套成手机端入口。 |
| [better-er/subtitle-extract-tool](https://github.com/better-er/subtitle-extract-tool) | 2 | MITNC-1.0 | declared | Python | 视频字幕提取与识别工具，可输出 LRC 和文本格式 |
| [bighamx/testdisk-photorec-windows-build](https://github.com/bighamx/testdisk-photorec-windows-build) | 2 | MITNC-1.0 | declared | C | — |
| [bighamx/xiaomi-docmode-original-extractor](https://github.com/bighamx/xiaomi-docmode-original-extractor) | 2 | MITNC-1.0 | declared | Python | Recover the full-resolution original hidden inside Xiaomi document-mode JPGs |
| [Boljo/Sandbox-Copy](https://github.com/Boljo/Sandbox-Copy) | 2 | MITNC-1.0 | confirmed | Apex | Sandbox Seeding Script |
| [Boom5426/DrugDis](https://github.com/Boom5426/DrugDis) | 2 | MITNC-1.0 | confirmed | Python | Disentangling general and context-specific effects in drug-response prediction |
| [Brandon030722/ark-archive](https://github.com/Brandon030722/ark-archive) | 2 | MITNC-1.0 | declared | Python | 方舟档案 · 自带模型密钥的本地明日方舟问答与战术工作台，附可核对来源的国服资料库。 |
| [burrows99/burrows99](https://github.com/burrows99/burrows99) | 2 | MITNC-1.0 | confirmed | Python | — |
| [calvinmccarter/mlm4proteins](https://github.com/calvinmccarter/mlm4proteins) | 2 | MITNC-1.0 | confirmed | Python | How to make the most of your masked language model for protein engineering (NeurIPS 2026) |
| [Captain0hamu/seshpeek](https://github.com/Captain0hamu/seshpeek) | 2 | MITNC-1.0 | confirmed | C | Native C CLI for scoped Firefox and Google Chrome session inspection and control |
| [catalyticDDfusion/2D-SpaceSTG](https://github.com/catalyticDDfusion/2D-SpaceSTG) | 2 | MITNC-1.0 | confirmed | C++ | 神秘2D太空战游戏的仓库 |
| [Chamiln17/CVXpert](https://github.com/Chamiln17/CVXpert) | 2 | MITNC-1.0 | declared | Python | Local LLM workflow that reviews a CV against 24 sourced guidelines, tailors it to a job description, and rewrites it without inventing facts. |
| [CodexOperator/AGI](https://github.com/CodexOperator/AGI) | 2 | MITNC-1.0 | confirmed | Python | Advanced Graph Interface |
| [corani/olox](https://github.com/corani/olox) | 2 | MITNC-1.0 | confirmed | Odin | Lox in Odin |
| [DarinRowe/RecallBase](https://github.com/DarinRowe/RecallBase) | 2 | MITNC-1.0 | confirmed | TypeScript | Give any AI agent instant access to your conversation history—across agents and web AI, all stored locally. |
| [daveshap/dialog_act_service](https://github.com/daveshap/dialog_act_service) | 2 | MITNC-1.0 | confirmed | Python | rapidly classify dialog acts of speech and chat detected in SOC |
| [DavidEasden/pi-undo](https://github.com/DavidEasden/pi-undo) | 2 | MITNC-1.0 | confirmed | TypeScript | Persistent undo and redo for Pi that restores agent sessions and workspace files without requiring users to manage Git. |
| [delirehberi/ai-polish-text](https://github.com/delirehberi/ai-polish-text) | 2 | MITNC-1.0 | confirmed | JavaScript | LLM Text Polisher is a cross-browser (Chrome & Firefox) Manifest V3 browser extension that allows you to select text anywhere on the web, right-click (or press Alt+P), and polish it using customizable LLM endpoints (OpenAI, Anthropic Claude, Ollama, Groq, Together AI, vLLM, LM Studio, etc.). |
| [deltartificial/g1](https://github.com/deltartificial/g1) | 2 | MITNC-1.0 | confirmed | Python | Simulate, train and deploy locomotion policies for Unitree G1 humanoid using Genesis on Mac M-series. 🦿 |
| [deltartificial/tokenizer](https://github.com/deltartificial/tokenizer) | 2 | MITNC-1.0 | confirmed | Rust | Compute long files token lengths for different LLM models, built in Rust. |
| [deltartificial/vesta](https://github.com/deltartificial/vesta) | 2 | MITNC-1.0 | confirmed | TypeScript | An ultra-strict React + TypeScript workspace template for AI-assisted development. |
| [djmango/solar-system-navigator](https://github.com/djmango/solar-system-navigator) | 2 | MITNC-1.0 | declared | Rust | n-body simulation and within the browser |
| [dyzdyz010/flarum-ext-mediaembed-cn](https://github.com/dyzdyz010/flarum-ext-mediaembed-cn) | 2 | MITNC-1.0 | confirmed | PHP | 自动将第三方媒体嵌入到Flarum中。 |
| [ease2K/ease2k-Life-public](https://github.com/ease2K/ease2k-Life-public) | 2 | MITNC-1.0 | declared | Java | Multi-merchant local living platform for shop reviews, online ordering, inventory, orders, shared identity, and merchant access control \| Java 21 · Spring Boot · MySQL · Redis · React · Taro |
| [EAterminator/JungleProject](https://github.com/EAterminator/JungleProject) | 2 | MITNC-1.0 | confirmed | Java | SUSTech CS109 Javaproject |
| [edwardxu0/octopus](https://github.com/edwardxu0/octopus) | 2 | MITNC-1.0 | confirmed | Python | OCTOPUS\|Training for Verification: Increasing Neuron Stability to Scale DNN Verification |
| [Eli-Chandler/sp2RPC](https://github.com/Eli-Chandler/sp2RPC) | 2 | MITNC-1.0 | confirmed | C# | Fly SimplePlanes 2 from Python with kRPC. Stream telemetry, control aircraft and capture screenshots. |
| [erogol/CUDA_MATRIX_TRANSPOSE](https://github.com/erogol/CUDA_MATRIX_TRANSPOSE) | 2 | MITNC-1.0 | declared | Makefile | CUDA Matrix Transpose Variations |
| [erogol/ddc-samples](https://github.com/erogol/ddc-samples) | 2 | MITNC-1.0 | declared | HTML | 🐸💬 Coqui TTS Double Decoder Consistency samples  |
| [esch30636/Vision-Airhust](https://github.com/esch30636/Vision-Airhust) | 2 | MITNC-1.0 | confirmed | Python | 一个在本地部署模型的脚本集 |
| [Eta06/XNotepad](https://github.com/Eta06/XNotepad) | 2 | MITNC-1.0 | confirmed | Python | Multi-language and multi-platform supported python-based notepad application |
| [fanghua-ai/zcode-vscode](https://github.com/fanghua-ai/zcode-vscode) | 2 | MITNC-1.0 | confirmed | TypeScript | 在 VS Code 右侧边栏里和 ZCode 智能体对话，复用桌面端的登录、模型和会话。Chat with the ZCode agent in the VS Code secondary side bar using the desktop app's account, models, and sessions. |
| [fantasyDeaddream/Qwen-Image-2.1-WebUI](https://github.com/fantasyDeaddream/Qwen-Image-2.1-WebUI) | 2 | MITNC-1.0 | confirmed | Python | Windows launcher and multi-strategy runtime for Qwen-Image-2.1 - runs the 30 GB BF16 model on an 8 GB GPU by splitting it across VRAM and RAM. |
| [FantasyGmm/rkdevtool-next](https://github.com/FantasyGmm/rkdevtool-next) | 2 | MITNC-1.0 | declared | Rust | RKDevTool Next · 跨平台 Rockchip 烧录工具 · Tauri + React + Rust |
| [ffexis/obox-controller-vigem](https://github.com/ffexis/obox-controller-vigem) | 2 | MITNC-1.0 | confirmed | Rust | Snail OBox Controller full reverse engineering and ViGEm driver |
| [Foxfire1st/ar-agents-remember](https://github.com/Foxfire1st/ar-agents-remember) | 2 | MITNC-1.0 | confirmed | Python | Memory-Repository of `Agents Remember`. It demonstrates the functionality and is a lived and actively maintained document. |
| [fxzer/electron-dark-light-joint](https://github.com/fxzer/electron-dark-light-joint) | 2 | MITNC-1.0 | confirmed | Vue | 亮暗图片拼接工具 (Electron+Vue3) |
| [fxzer/nuxt3-template](https://github.com/fxzer/nuxt3-template) | 2 | MITNC-1.0 | confirmed | JavaScript | Nuxt3项目起步模版 |
| [fxzer/x-admin](https://github.com/fxzer/x-admin) | 2 | MITNC-1.0 | confirmed | Vue | 后台管理项目模版（Vue3、ElementPlus、Pinia、UnoCss） |
| [Gajesh2007/math](https://github.com/Gajesh2007/math) | 2 | MITNC-1.0 | declared | Python | Formalized LaTeX papers, compiled PDFs, and zero-float verification scripts for complexity theory and Boolean circuit/SAT lower & upper bounds. |
| [giraphant/quasi](https://github.com/giraphant/quasi) | 2 | MITNC-1.0 | declared | Python | 仿佛读过、仿佛想过、仿佛写过。 |
| [giraphant/veduta](https://github.com/giraphant/veduta) | 2 | MITNC-1.0 | declared | Python | A local-first, open-source macOS wallpaper app for public-domain and museum artwork. |
| [gracefullight/figma-plugin-starter](https://github.com/gracefullight/figma-plugin-starter) | 2 | MITNC-1.0 | confirmed | TypeScript | React Typescript Figma plugin starter kit. |
| [guanglioriki/Guangli-Quantitative-Stock-Selection-Strategy](https://github.com/guanglioriki/Guangli-Quantitative-Stock-Selection-Strategy) | 2 | MITNC-1.0 | confirmed | Python | A portable, privacy-safe Codex skill containing the current v22 A-share strategy and its paper-trading automation |
| [gui-ying233/huijiHistory](https://github.com/gui-ying233/huijiHistory) | 2 | MITNC-1.0 | confirmed | JavaScript | 以另一种方式查看灰机wiki版本历史（绕过权限错误）。 |
| [gui-ying233/MoreFreeTNY](https://github.com/gui-ying233/MoreFreeTNY) | 2 | MITNC-1.0 | confirmed | JavaScript | 去除纽约客的订阅提示并显示更多内容（不一定能完全显示） |
| [guilingzhouyi-creator/Maint](https://github.com/guilingzhouyi-creator/Maint) | 2 | MITNC-1.0 | declared | Rust | Zero-panic, config-driven Pure-Rust Windows 10/11 maintenance kernel, Dual-IL background governor, vendor-agnostic network/TZ orchestrator, MCP 2.0 control plane & OpenTelemetry/CloudEvents Open Bus. |
| [haiziyao/xjtu-olympus](https://github.com/haiziyao/xjtu-olympus) | 2 | MITNC-1.0 | confirmed | Rust | XJTU campus edge network middleware & infrastructure suite (atlas, hermes, charon) |
| [HeiGeAi/Paper-Cut](https://github.com/HeiGeAi/Paper-Cut) | 2 | MITNC-1.0 | declared | Python | Editable paper-cut collage explainer videos with image-led layer extraction and HyperFrames motion |
| [Hellisotherpeople/Geist](https://github.com/Hellisotherpeople/Geist) | 2 | MITNC-1.0 | declared | Python | A philosophy-inspired roguelike with Dijkstra-Maps and Unique Mechanics! |
| [HsuJv/axum-websockify](https://github.com/HsuJv/axum-websockify) | 2 | MITNC-1.1 | confirmed | Rust | A simple implement of websockify using axum |
| [iichelhadi/Shiny_apps](https://github.com/iichelhadi/Shiny_apps) | 2 | MITNC-1.0 | declared | R | — |
| [inraito/open-energistics](https://github.com/inraito/open-energistics) | 2 | MITNC-1.0 | confirmed | Java | This mod add some useful components for oc computers to use. |
| [invizen/pulsemon](https://github.com/invizen/pulsemon) | 2 | MITNC-1.0 | confirmed | Go | pulsemon — single-container ICMP/Port/HTTP(S) network sensor monitor for your homelab (Go + SQLite) |
| [ipanalytics/DNS-Threat-Intelligence-dataset](https://github.com/ipanalytics/DNS-Threat-Intelligence-dataset) | 2 | MITNC-1.0 | declared | Python | Legal OSINT project that collects, normalizes, enriches, scores and publishes DNS threat intelligence. |
| [itsramananshul/Relix](https://github.com/itsramananshul/Relix) | 2 | MITNC-1.0 | declared | Rust | — |
| [itzKiwiSky/ProjectAethera](https://github.com/itzKiwiSky/ProjectAethera) | 2 | MITNC-1.0 | confirmed | Haxe | — |
| [jakubg1/OpenSMCE_Converter](https://github.com/jakubg1/OpenSMCE_Converter) | 2 | MITNC-1.0 | confirmed | Lua | A Luxor to OpenSMCE converter for OpenSMCE |
| [JamesSmith888/beat-claude-boss](https://github.com/JamesSmith888/beat-claude-boss) | 2 | MITNC-1.0 | confirmed | HTML | — |
| [Johnwikix/Dlss5VideoEnc](https://github.com/Johnwikix/Dlss5VideoEnc) | 2 | MITNC-1.0 | confirmed | C# | DLSS5 For Video Enc |
| [juliandzzz/dsh-ptc-kit](https://github.com/juliandzzz/dsh-ptc-kit) | 2 | MITNC-1.0 | confirmed | Rust | Stop coding agents from falling back to brittle bash/heredoc hacks in DeepSeek Harness PTC mode: Rust-backed 55-language tree-sitter outlines, atomic line#hash patching, parallel checks & smart output budgeting. |
| [KobeArthurScofield/rime-daagor-integration](https://github.com/KobeArthurScofield/rime-daagor-integration) | 2 | MITNC-1.0 | confirmed | Python | 始于作家，赋予作家。 For Writers, By Writers. \| 大狗拼音，基于 RIME 输入引擎构建的带调拼音方案集成。 |
| [ktcunreal/toriix](https://github.com/ktcunreal/toriix) | 2 | MITNC-1.0 | declared | Go | torii with modified version of smux |
| [laubeing-droid/minnan-spanish-corpus](https://github.com/laubeing-droid/minnan-spanish-corpus) | 2 | MITNC-1.0 | confirmed | Python | Corpus & tooling for 22 early Minnan–Spanish bilingual historical documents (17th-c. Manila Sangley), 3,139 pages / 9 book lines. CC BY-NC-SA 4.0, no commercial use. Scans excluded for rights. |
| [LeoLin990405/ticket-conductor-safety](https://github.com/LeoLin990405/ticket-conductor-safety) | 2 | MITNC-1.0 | confirmed | JavaScript | Gated, deduplicated and undoable Jira writes for an AI agent (Codegeist 2026 snapshot, simulation-only) |
| [LeonardSEO/performance-engineering](https://github.com/LeonardSEO/performance-engineering) | 2 | MITNC-1.0 | confirmed | JavaScript | Performance engineering for Codex and Claude Code. 12 skills and advisory hooks for measuring bottlenecks and verifying speedups across web, React and React Native. |
| [LeonardSEO/wikievolve](https://github.com/LeonardSEO/wikievolve) | 2 | MITNC-1.0 | confirmed | JavaScript | Karpathy-inspired LLM wiki and Google WikiSkill implementation for grounded agent memory, persistent knowledge and evaluation-gated self-improving Agent Skills. |
| [Little-Red-Cre-Org/RedSparkHarness](https://github.com/Little-Red-Cre-Org/RedSparkHarness) | 2 | MITNC-1.0 | confirmed | TypeScript | — |
| [losdwind/branchl-lens](https://github.com/losdwind/branchl-lens) | 2 | MITNC-1.0 | declared | TypeScript | A social app, lens protocol, react native expo, turborepo |
| [Louistuis/cursor-pilot](https://github.com/Louistuis/cursor-pilot) | 2 | MITNC-1.0 | declared | Swift | A co-worker that lives next to your cursor on macOS; hold a shortcut, ask out loud, and it points the way or does it for you |
| [ltlly/bn_highLightReferencesBlock](https://github.com/ltlly/bn_highLightReferencesBlock) | 2 | MITNC-1.0 | declared | Python | highLight References Block |
| [LUgABeEEE/blender-automation-skill](https://github.com/LUgABeEEE/blender-automation-skill) | 2 | MITNC-1.0 | declared | Python | AI skill + MCP toolkit for agent-driven headless Blender modelling: parameter search, quantified scoring and self-iteration loops |
| [luyi14-bits/luyi-music-aesthetics](https://github.com/luyi14-bits/luyi-music-aesthetics) | 2 | MITNC-1.0 | declared | Python | 本地短剧配乐选曲与盲听 · Offline music spotting, Audiobox aesthetics and CLAP for dialogue-aware A/B auditions. Source-available under MITNC-1.0. |
| [lyimoexiao/shorturl-plugins](https://github.com/lyimoexiao/shorturl-plugins) | 2 | MITNC-1.0 | confirmed | Go | Plugin ecosystem for ShortURL |
| [M2artiD/flowith-claude-proxy](https://github.com/M2artiD/flowith-claude-proxy) | 2 | MITNC-1.0 | confirmed | Python | Anthropic Messages API → Flowith 协议适配器，让 Claude Code、Codex,等工具能使用 Flowith 托管的模型 |
| [macquery-labs/witness](https://github.com/macquery-labs/witness) | 2 | MITNC-1.0 | declared | TypeScript | Built for AI agents: drive and debug a running app from one config file, and come back with proof a person can watch and an agent can read — not a pass/fail, and not a guess. |
| [MehverSynRGB/ChatGPT-ComposerFormatGuard](https://github.com/MehverSynRGB/ChatGPT-ComposerFormatGuard) | 2 | MITNC-1.0 | confirmed | JavaScript | [ English \| 简体中文 ] Keep pasted and typed Markdown literal in the ChatGPT composer until it is sent. |
| [Miical/codex-pulse](https://github.com/Miical/codex-pulse) | 2 | MITNC-1.0 | declared | Swift | A lightweight, native macOS menu bar app for monitoring Codex token speed, latency, context usage, and daily consumption. Built with SwiftUI, privacy-first and fully local. |
| [MoLinOwO/ReversedFront](https://github.com/MoLinOwO/ReversedFront) | 2 | MITNC-1.0 | declared | Rust | 逆統戰:地下世界 |
| [msassak/tabfucker](https://github.com/msassak/tabfucker) | 2 | MITNC-1.0 | declared | JavaScript | tabfucker hates duplicate tabs |
| [mumu12641/cherry](https://github.com/mumu12641/cherry) | 2 | MITNC-1.0 | confirmed | C++ | 🍒 A simple AI compiler based on MLIR |
| [nagisanzenin/modal-skill](https://github.com/nagisanzenin/modal-skill) | 2 | MITNC-1.0 | confirmed | Python | Modal Skill: field-tested playbook that teaches coding agents to run GPU jobs on Modal detached, bounded and on budget. One skill, native installs on Claude Code, Codex, Antigravity, Pi, Hermes, ZCode, OpenClaw. |
| [nagisanzenin/strictlybetter](https://github.com/nagisanzenin/strictlybetter) | 2 | MITNC-1.0 | confirmed | Python | strictlybetter: a universal, noise-aware research loop for agentic coders. Every merge is strictly better. |
| [nanogenomic/mistral-nanochonk-nano-rtx-pro-6000](https://github.com/nanogenomic/mistral-nanochonk-nano-rtx-pro-6000) | 2 | MITNC-1.0 | confirmed | Python | Mistral NanoChonk Nano optimized for RTX PRO 6000 |
| [NEPHERAovo/hamster-stash](https://github.com/NEPHERAovo/hamster-stash) | 2 | MITNC-1.0 | declared | TypeScript | hamster stash 仓鼠囤囤，记账 / 物品管理 pwa 应用。部署地址：stash.naera.dev |
| [Newbie-Lxy/HumaForge](https://github.com/Newbie-Lxy/HumaForge) | 2 | MITNC-1.0 | confirmed | Python | End-to-end benchmark generation and evaluation for full-size humanoid robots. |
| [neyham/ai-usage-dashboard](https://github.com/neyham/ai-usage-dashboard) | 2 | MITNC-1.0 | declared | Rust | Local-first quota cockpit for Claude Code, Codex, Grok Build / X, Cursor, Antigravity, OpenCode Go, and DeepSeek API balance on Windows, macOS, and Linux. |
| [norobb/RAT](https://github.com/norobb/RAT) | 2 | MITNC-1.0 | confirmed | Python | A remote administration tool, based on FastAPI for backend, HTML, JS and CSS for frontend and websockets for communication between clients, server and WebUI. |
| [Nostr-org-tr/cache-server](https://github.com/Nostr-org-tr/cache-server) | 2 | MITNC-1.0 | confirmed | TypeScript | High-Performance Pull-Through Cache Nostr Relay built on Cloudflare Workers, Durable Objects (SQLite-backed WebSocket sessions), and Cloudflare D1. |
| [Nouchipri/BiliFavDate](https://github.com/Nouchipri/BiliFavDate) | 2 | MITNC-1.0 | confirmed | TypeScript | 油猴脚本，用于将B站收藏夹中被隐藏为“收藏于2年前”的视频还原为具体日期。 |
| [Nuctori/goose-gc](https://github.com/Nuctori/goose-gc) | 2 | MITNC-1.0 | confirmed | Rust | GOOSE — Go-like Operation Over Scope Edges: 保守式、区域化、零侵入 GC Island for Rust/C (PDR v0.3 + 两轮交叉审计) |
| [olmowang/Wandering-Around-Anqing](https://github.com/olmowang/Wandering-Around-Anqing) | 2 | MITNC-1.0 | confirmed | JavaScript | 安庆 · 江城漫游。可交互的三维老城，按街区协作建模。原创代码 MIT，数据分层授权，完整场景限非商业展示。 |
| [OpenAgentsInc/coax](https://github.com/OpenAgentsInc/coax) | 2 | MITNC-1.0 | declared | Jai | Coax — statically typed systems, GPU, and verified-protocol programming language, self-hosted compiler, stdlib, and book |
| [PaulSpaceLab/pnal](https://github.com/PaulSpaceLab/pnal) | 2 | MITNC-1.0 | declared | — | Public No-Anthropic License (PNAL 1.0) — a source-available license restricting Anthropic access and Claude processing of covered material. An independent alternative to MITNC-1.0, including private-use restrictions, bilingual guides, FAQ and adoption templates. |
| [PepegaSan/Stash-Folder-Sidebar-Plugin](https://github.com/PepegaSan/Stash-Folder-Sidebar-Plugin) | 2 | MITNC-1.0 | confirmed | TypeScript | My Stash Plugins. Folder Siebar for a sidebar with your main folders.  Quickmarker to set a marker with hotkey or buttons |
| [pigz2538/gatb](https://github.com/pigz2538/gatb) | 2 | MITNC-1.0 | confirmed | Python | — |
| [pkkshadow/Volt-Mod-2-Spot](https://github.com/pkkshadow/Volt-Mod-2-Spot) | 2 | MITNC-1.0 | confirmed | — | This is a smaller version of my Volt Mod board. It has two spots instead of the four.  |
| [Pub-Polaris/Tiisu-Mahjong-CSharp](https://github.com/Pub-Polaris/Tiisu-Mahjong-CSharp) | 2 | MITNC-1.0 | confirmed | C# | 七子麻将：C# / WinForms / SkiaSharp 桌面游戏，含 AI 与自博弈实验。 |
| [qazedc-abcd/Autovisor](https://github.com/qazedc-abcd/Autovisor) | 2 | MITNC-1.0 | declared | Python | Material Design 3 风格的智慧树课程助手：视频、互动与作业独立运行，排除正式考试 |
| [qualiascript/datra](https://github.com/qualiascript/datra) | 2 | MITNC-1.0 | confirmed | Haskell | — |
| [raravel/game_tool_in_c](https://github.com/raravel/game_tool_in_c) | 2 | MITNC-1.0 | confirmed | C | Very EZ make game in C |
| [raravel/typescript-template](https://github.com/raravel/typescript-template) | 2 | MITNC-1.0 | confirmed | TypeScript | typescript + eslint template |
| [RicardoRyn/translate.nvim](https://github.com/RicardoRyn/translate.nvim) | 2 | MITNC-1.1 | confirmed | Lua | A lightweight AI translation plugin for Neovim. |
| [rickiey/login-service](https://github.com/rickiey/login-service) | 2 | MITNC-1.0 | confirmed | Go | — |
| [Ricosworks1/staex-advisory-demo](https://github.com/Ricosworks1/staex-advisory-demo) | 2 | MITNC-1.0 | confirmed | HTML | AI-Powered Crypto Financial Advisor — 6 specialized agents, live portfolio tracking, institutional-grade analysis |
| [Ross0907/IC-Authenticator](https://github.com/Ross0907/IC-Authenticator) | 2 | MITNC-1.0 | confirmed | Python | Software for counterfeilt IC detection based on IC marking and datasheet refrence |
| [Sanderhoff-alt/oh-my-hindsight](https://github.com/Sanderhoff-alt/oh-my-hindsight) | 2 | MITNC-1.0 | confirmed | Python | Non-invasive extensions for Hindsight |
| [scholarnavis/scholar_navis](https://github.com/scholarnavis/scholar_navis) | 2 | MITNC-1.0 | confirmed | Python | A high-performance academic workstation powered by PySide6. Local RAG, Academic MCP, and deep AI integration for the modern researcher. |
| [sergeych/lyng](https://github.com/sergeych/lyng) | 2 | MITNC-1.0 | confirmed | Kotlin | — |
| [ShaderFallback/NAS-Status-Monitor-E-Ink-Display](https://github.com/ShaderFallback/NAS-Status-Monitor-E-Ink-Display) | 2 | MITNC-1.0 | confirmed | C++ | VoyagerDIY |
| [Shuryne/trend-sift](https://github.com/Shuryne/trend-sift) | 2 | MITNC-1.0 | declared | Python | 聚合 GitHub Trending 与 Hacker News，用 LLM 生成摘要并推送到团队频道。 |
| [SIR-WIZIX/termboard](https://github.com/SIR-WIZIX/termboard) | 2 | MITNC-1.0 | declared | Rust | tui dashboard for your servers |
| [SneachChea/footix](https://github.com/SneachChea/footix) | 2 | MITNC-1.0 | declared | Python | A package that contains a set of models for making football prediction. |
| [SOrangeCC/CortexClip](https://github.com/SOrangeCC/CortexClip) | 2 | MITNC-1.0 | confirmed | HTML | — |
| [Team-Novara/Glance-Bar](https://github.com/Team-Novara/Glance-Bar) | 2 | MITNC-1.0 | confirmed | TypeScript | A  Fluent Design smart status hub UI prototype for music, AI tasks, downloads, notifications, and multi-task status. |
| [ThatRetiredDude/maxwellinternational-ai](https://github.com/ThatRetiredDude/maxwellinternational-ai) | 2 | MITNC-1.0 | declared | Python | — |
| [TheGuyDangerous/Lostify-VIT](https://github.com/TheGuyDangerous/Lostify-VIT) | 2 | MITNC-1.0 | confirmed | Dart | — |
| [tohnee/inference-agent](https://github.com/tohnee/inference-agent) | 2 | MITNC-1.0 | confirmed | Python | — |
| [vasatjos/bachelor-thesis](https://github.com/vasatjos/bachelor-thesis) | 2 | MITNC-1.0 | confirmed | Python | Reinforcement Learning for Prší Card Game |
| [velri-inference/velri](https://github.com/velri-inference/velri) | 2 | MITNC-1.0 | confirmed | C | Native C23 LLM inference engine for CPU & Vulkan 1.3 with VRAM offloading |
| [wahyd4/hexo-phase-junv](https://github.com/wahyd4/hexo-phase-junv) | 2 | MITNC-1.0 | confirmed | Stylus | A Hexo theme  based on Phase |
| [whrss9527/alipay-sdk-v3-generator](https://github.com/whrss9527/alipay-sdk-v3-generator) | 2 | MITNC-1.1 | confirmed | Mustache | 支付宝 v3 协议 OpenAPI Generator 自生成 SDK 模板 |
| [wjyugutou/mouse_tool](https://github.com/wjyugutou/mouse_tool) | 2 | MITNC-1.0 | declared | TypeScript | 基于 NSH 的 Windows 无线鼠标电量监控工具，支持通过 HID 协议读取鼠标电量，提供系统托盘显示、开机自启、自动更新与可扩展的设备插件架构。 |
| [x0c/image-skills](https://github.com/x0c/image-skills) | 2 | MITNC-1.0 | confirmed | Python | Remove image backgrounds to transparent PNG, resize app assets, and convert sprite sheets to GIF for Claude Code and Codex without a separate graphics pipeline |
| [xsoc1/dsh-image-vision](https://github.com/xsoc1/dsh-image-vision) | 2 | MITNC-1.0 | declared | TypeScript | Eyes for text-only DeepSeek: view_image tool (local Ollama or any OpenAI-compatible VLM) + chat image-attachment bridge — paste/drop images in the chat and the model can see them. |
| [yehya/rmp-api](https://github.com/yehya/rmp-api) | 2 | MITNC-1.1 | confirmed | JavaScript | RateMyProfessor API for browsers & Node.js servers |
| [Ynewtime/markitai](https://github.com/Ynewtime/markitai) | 2 | MITNC-1.0 | declared | Rust | Opinionated Markdown converter with native LLM enhancement support. |
| [yusenthebot/omlx-qwen38-dflash-setup](https://github.com/yusenthebot/omlx-qwen38-dflash-setup) | 2 | MITNC-1.0 | confirmed | Shell | Local Qwen3.8-27B (6-bit MLX) on Apple Silicon via oMLX + DFlash2 speculative decoding. M5 Max 64GB, 256k context, lossless 1.5-1.9x speedup. |
| [Zerius486/vernier](https://github.com/Zerius486/vernier) | 2 | MITNC-1.1 | confirmed | C++ | High-efficiency, low-usage, YOLO-free RoboMaster auto-aim framework with hand-tuned CUDA & CPU backends |
| [zimya/symbolizer](https://github.com/zimya/symbolizer) | 2 | MITNC-1.0 | confirmed | TypeScript | identify your LaTeX symbol |
| [1-dcjiang/for-human](https://github.com/1-dcjiang/for-human) | 1 | MITNC-1.0 | declared | — | FH-1.0 (draft): a proposed category for source-available work that limits conduct rather than identity. Not open source. 未定稿，非法律意见。 |
| [12202106/antigravity-snow-pwa](https://github.com/12202106/antigravity-snow-pwa) | 1 | MITNC-1.0 | declared | JavaScript | Antigravity 2.0 Snow & Frost FX for iOS/iPadOS PWA & Web (Context-aware snowdrift, portrait adaptation, ultra-low-memory Shadowrocket + Cloudflare Workers loader, MITNC-1.0) |
| [2LC16/zcode-zops-pwsh](https://github.com/2LC16/zcode-zops-pwsh) | 1 | MITNC-1.0 | declared | PowerShell | Token-saving Windows ops toolkit - 17-tool stdio MCP plugin for ZCode hosts. PowerShell 5.1, zero dependencies, secret masking, dangerous-command gate, encoding autodetect. License: MITNC-1.0 (MIT + NO CLAUDE). |
| [4fuu/uri-agent](https://github.com/4fuu/uri-agent) | 1 | MITNC-1.0 | declared | Rust | A small, script-composable text-only coding agent with traditional tools, JavaScript code_exec, MCP, notes, semantic search, and HTTP/ACP access. |
| [4onurdemir/tcl-androidtv-root-attempts](https://github.com/4onurdemir/tcl-androidtv-root-attempts) | 1 | MITNC-1.0 | declared | Python | TCL Android TV root attempts — dozens of real experiments, the factory layer fully mapped (56 kHz IR protocol, tclfactoryos daemon RE, kernel driver analysis) + the evidence-backed proof of why software root is impossible on this firmware · TCL Android TV root denemeleri: fabrika katmanının tam haritası + yazılımsal root imkansızlık ispatı |
| [aalexren/iu-ssad](https://github.com/aalexren/iu-ssad) | 1 | MITNC-1.0 | confirmed | Java | [Innopolis University] Software Systems Analysis and Design Course 2021. Team project. |
| [aalexren/mai-informatics](https://github.com/aalexren/mai-informatics) | 1 | MITNC-1.0 | confirmed | C | [Moscow Aviation Institute] Informatics Course 2019-2020. |
| [AEmbers/dsh-sophia-entities](https://github.com/AEmbers/dsh-sophia-entities) | 1 | MITNC-1.0 | confirmed | TypeScript | Sophia's agent entities: upstream agent-team / agent-teams vendored as subdirectories |
| [AHYC1103/XiaoHeiBit](https://github.com/AHYC1103/XiaoHeiBit) | 1 | MITNC-1.0 | confirmed | Kotlin | 全网首发 小黑区块链。 |
| [Aitherium/awgraph](https://github.com/Aitherium/awgraph) | 1 | MITNC-1.0 | declared | Python | A semantic code graph for agents — AST + tree-sitter, call graphs. |
| [Aitherium/awpredict](https://github.com/Aitherium/awpredict) | 1 | MITNC-1.0 | declared | Python | Predict what your environment does next, and how surprised you were — LeWM JEPA + MLP engines behind one protocol. |
| [Aitherium/awstorage](https://github.com/Aitherium/awstorage) | 1 | MITNC-1.0 | declared | Python | Every drive on every node, indexed, classified and diffed -- so you can see what you own before you delete it. |
| [Aitherium/opencopilot](https://github.com/Aitherium/opencopilot) | 1 | MITNC-1.0 | declared | Python | Open-source CLI, client SDK, and open policy spec for OpenCopilot (opencopilot.dev), Aither Router, and openAW |
| [aliirz/bashcrab](https://github.com/aliirz/bashcrab) | 1 | MITNC-1.0 | declared | Rust | A minimal, bash-only coding agent harness in Rust, inspired by mini-swe-agent. OpenRouter-native. |
| [alloevil/deepresearch-arms-lab](https://github.com/alloevil/deepresearch-arms-lab) | 1 | MITNC-1.0 | declared | HTML | 14-arm ablation study on deep research pipelines (pre-citation, post-hoc citation repair, research/writing separation) on a weak Chinese base model, with honest negative results and n=15 re-validation |
| [aloedawn/aloedawn](https://github.com/aloedawn/aloedawn) | 1 | MITNC-1.0 | confirmed | — | My README! |
| [aloedawn/aloedawn.github.io](https://github.com/aloedawn/aloedawn.github.io) | 1 | MITNC-1.0 | confirmed | CSS | Simple landing page for developers |
| [aloedawn/m3u8_player](https://github.com/aloedawn/m3u8_player) | 1 | MITNC-1.0 | confirmed | Swift | IPTV 스타일의 간단한 m3u8 플레이어입니다. |
| [aloedawn/PluginTemplate](https://github.com/aloedawn/PluginTemplate) | 1 | MITNC-1.0 | confirmed | Kotlin | 26.1.2 Kotlin Paper Plugin |
| [aloedawn/Teachable-Machine-Example](https://github.com/aloedawn/Teachable-Machine-Example) | 1 | MITNC-1.0 | confirmed | Python | — |
| [Amia-Mizuki-Dev-Team/MizukiBot](https://github.com/Amia-Mizuki-Dev-Team/MizukiBot) | 1 | MITNC-1.0 | declared | JavaScript | Mizuki Bot / Amia-Mizuki Dev Team 的文档站与项目入口。 |
| [AndyZHENG0715/project-template](https://github.com/AndyZHENG0715/project-template) | 1 | MITNC-1.0 | confirmed | — | Personal project template: AGENTS.md, README and HANDOFF skeletons for AI-assisted work |
| [angelwzr/magnetize](https://github.com/angelwzr/magnetize) | 1 | MITNC-1.0 | confirmed | JavaScript | Minimalistic torrent metadata extractor |
| [AntheaLaffy/408-novel](https://github.com/AntheaLaffy/408-novel) | 1 | MITNC-1.0 | declared | Python | 《408改考：最高的山！》｜现实主义 × 计算机考研 × AI 时代。在线阅读与 EPUB。 |
| [Antonio-Faure/mnemosyne](https://github.com/Antonio-Faure/mnemosyne) | 1 | MITNC-1.0 | confirmed | Python | Autonomous heartbeat agent that discovers, connects and aggregates historical image archive providers into a unified API. |
| [ArmantG/seesharp-theme](https://github.com/ArmantG/seesharp-theme) | 1 | MITNC-1.0 | confirmed | JavaScript | — |
| [askidmobile/ferrum-browser](https://github.com/askidmobile/ferrum-browser) | 1 | MITNC-1.0 | confirmed | Rust | Ferrum Browser — a full-featured x64 web browser and modular web engine written from scratch in pure Rust, with zero external crates. |
| [Atlas3DSS/ac7-hotas-configurator](https://github.com/Atlas3DSS/ac7-hotas-configurator) | 1 | MITNC-1.0 | confirmed | Python | Ace Combat 7 HOTAS Configtool |
| [Atlas3DSS/platos-key-swiglu-pullback](https://github.com/Atlas3DSS/platos-key-swiglu-pullback) | 1 | MITNC-1.0 | confirmed | Python | Plato's Flashlight & Dual-Weight SwiGLU Pullback: zero-skew rigid O(d) speech prosody mosaic, 17/17 sparse switches, and falsified text/write boundaries (Apache-2.0, zero stock weights) |
| [BCFeather/bcfeather.github.io](https://github.com/BCFeather/bcfeather.github.io) | 1 | MITNC-1.0 | confirmed | Python | Articles from everyday life. |
| [BeanyZoldyck/obfuscryption](https://github.com/BeanyZoldyck/obfuscryption) | 1 | MITNC-1.0 | confirmed | Python | A collection of my obufscation and encryption algorithms. All proof of concept side projects with no intention of upholding security |
| [BeanyZoldyck/one-liners](https://github.com/BeanyZoldyck/one-liners) | 1 | MITNC-1.0 | confirmed | Python | pithy, practical python |
| [beluug/cf-workers-quota-monitor](https://github.com/beluug/cf-workers-quota-monitor) | 1 | MITNC-1.0 | confirmed | Kotlin | A secure, local-first Android dashboard for Cloudflare Workers daily quota |
| [better-er/daily-ai-insight](https://github.com/better-er/daily-ai-insight) | 1 | MITNC-1.0 | declared | Python | — |
| [better-er/MyGICA-images-storage](https://github.com/better-er/MyGICA-images-storage) | 1 | MITNC-1.0 | declared | Python | MyGICA速读数据存储 |
| [bigbag/tknpack](https://github.com/bigbag/tknpack) | 1 | MITNC-1.0 | declared | Python | Token-optimized serialization for Pydantic models using TOON and PLOON formats. Reduce LLM token usage by up to 60% vs JSON       with full round-trip fidelity. |
| [bighamx/bighamx](https://github.com/bighamx/bighamx) | 1 | MITNC-1.0 | declared | — | — |
| [bighamx/UsnExplorer](https://github.com/bighamx/UsnExplorer) | 1 | MITNC-1.0 | confirmed | C# | NTFS USN 变更日志查看器：FSCTL 读取日志，靠 MFT 还原完整路径，百万级记录可筛可选 · NTFS USN change journal viewer — reads via FSCTL, rebuilds full paths from the MFT, filters and sorts millions of records |
| [bitterSmilezzz/knowflick](https://github.com/bitterSmilezzz/knowflick) | 1 | MITNC-1.0 | confirmed | Go | macOS 冷知识卡片应用：打开即学，左右划卡。SwiftUI 原生实现，支持 AI 自动生成新卡（DeepSeek 等 OpenAI 兼容端点），历史记录 + 延伸阅读链接 |
| [BowenXiao1229/Baihua-game](https://github.com/BowenXiao1229/Baihua-game) | 1 | MITNC-1.0 | confirmed | HTML | ai-create |
| [BowenXiao1229/geneformer-oa-myeloid](https://github.com/BowenXiao1229/geneformer-oa-myeloid) | 1 | MITNC-1.0 | confirmed | Python | — |
| [BowenXiao1229/orion-studio](https://github.com/BowenXiao1229/orion-studio) | 1 | MITNC-1.0 | declared | TypeScript | Local-first desktop research workspace for Zotero 7 reading, scholar tracking, lab notes, and ideas. Built with Tauri, Rust & SQLite. |
| [Brandon030722/academic-framework-figure](https://github.com/Brandon030722/academic-framework-figure) | 1 | MITNC-1.0 | confirmed | Python | Codex skill for publication-quality editable academic framework figures |
| [brglng/pi-permission-groups](https://github.com/brglng/pi-permission-groups) | 1 | MITNC-1.0 | confirmed | JavaScript | Pi extension for fine-grained tool-call permission groups with fallback rules, OS-level sandboxing, proactive model retry, subagent approvals, and pi2.nvim diff review |
| [calebrosario/opencode-auto-entire](https://github.com/calebrosario/opencode-auto-entire) | 1 | MITNC-1.0 | confirmed | Shell | Opencode plugin for Entire CLI for Git Hook AI Session capture |
| [CannibalToast/rgd-suite](https://github.com/CannibalToast/rgd-suite) | 1 | MITNC-1.0 | declared | JavaScript | VS Code extension for Relic Game Data (RGD) modding — table editor, Lua<->RGD conversion, SGA extraction, parity checker |
| [cccccccjz/dby-w09-macos27](https://github.com/cccccccjz/dby-w09-macos27) | 1 | MITNC-1.0 | declared | Python | Experimental UniXNU macOS 27.3 (26C5035r) offline bring-up workspace and CI for Huawei MatePad 11 (DBY-W09, SM8250 / Adreno 650) |
| [Chamiln17/BacStage](https://github.com/Chamiln17/BacStage) | 1 | MITNC-1.0 | declared | Jupyter Notebook | What makes a Bac lesson land on YouTube: engagement prediction and an AI coach for Algerian educators |
| [chardoncs/downjack](https://github.com/chardoncs/downjack) | 1 | MITNC-1.0 | declared | Go | Set up your gitignore and license files like using a lumberjack (or a down jacket) |
| [charlesAcmen/Project5-Vulkan-Grass-Rendering](https://github.com/charlesAcmen/Project5-Vulkan-Grass-Rendering) | 1 | MITNC-1.0 | confirmed | C++ | Real-time Vulkan grass simulation and rendering with compute-driven Bézier blades, GPU culling, tessellation, and indirect draws. |
| [chrisbraddock/gpu-tune](https://github.com/chrisbraddock/gpu-tune) | 1 | MITNC-1.0 | confirmed | Python | This project analyzes GPU performance metrics from AI training and inference tasks, highlighting the optimal power settings for efficient operation. It generates visualizations to help identify the best max power settings for training and inference based on energy consumption. |
| [CN-Movn/MCode](https://github.com/CN-Movn/MCode) | 1 | MITNC-1.0 | declared | Kotlin | MCode：本地优先的 Android AI 编程 Agent 客户端（原创部分 MIT + NO CLAUDE / MITNC-1.0，上游 AndCode 保留 MIT） |
| [cocodedk/agent-message-board](https://github.com/cocodedk/agent-message-board) | 1 | MITNC-1.0 | declared | JavaScript | An append-only MCP discussion board for agents, with nested threads, search, and focused help. |
| [currentai-org/mitnc-guard](https://github.com/currentai-org/mitnc-guard) | 1 | MITNC-1.0 | confirmed | TypeScript | Executable runtime guardrail enforcing MITNC-1.0 across MCP servers, LLM routers/gateways, and HTTP endpoints. |
| [cychen2021/phdkit](https://github.com/cychen2021/phdkit) | 1 | MITNC-1.0 | confirmed | Python | Scripting utilities for PhD students |
| [cyjyyd/FairiesPoker_sql](https://github.com/cyjyyd/FairiesPoker_sql) | 1 | MITNC-1.1 | confirmed | C# | Poker Game online and offline (Disney fairies theme) fanmade |
| [CZR-TS/biliscope-mcp](https://github.com/CZR-TS/biliscope-mcp) | 1 | MITNC-1.0 | declared | TypeScript | — |
| [dat-lequoc/codesk](https://github.com/dat-lequoc/codesk) | 1 | MITNC-1.0 | declared | TypeScript | Open-source control plane for coding agents, local or remote. |
| [daveshap/Finetuning_Datasets](https://github.com/daveshap/Finetuning_Datasets) | 1 | MITNC-1.0 | confirmed | HTML | Private repo of data for finetuning LLMs |
| [ddddavid-he/proxyctl](https://github.com/ddddavid-he/proxyctl) | 1 | MITNC-1.0 | confirmed | Go | — |
| [Deagles12/dayz-charts-music](https://github.com/Deagles12/dayz-charts-music) | 1 | MITNC-1.0 | confirmed | C++ | Charts Music for DayZ: 180 cassette configurations for Zens Music, plus server economy and trader files. |
| [DeeliN221/dsh-obsidian-ignis](https://github.com/DeeliN221/dsh-obsidian-ignis) | 1 | MITNC-1.0 | confirmed | JavaScript | DSH Web bundle: Obsidian/Ignis entry for DeepSeek Harness (private maintained fork) |
| [deltartificial/stadeguard-evm](https://github.com/deltartificial/stadeguard-evm) | 1 | MITNC-1.0 | confirmed | Solidity | Time-bound Ticket Management System |
| [deltartificial/tygen](https://github.com/deltartificial/tygen) | 1 | MITNC-1.0 | confirmed | Rust | Generate robust tests for Rust types ⚗️ |
| [Diekunstderfug/edge-bookmark](https://github.com/Diekunstderfug/edge-bookmark) | 1 | MITNC-1.0 | declared | Python | A extension for using LLM to revise edge's bookmarks. |
| [DT27/72crm-11.0-PHP](https://github.com/DT27/72crm-11.0-PHP) | 1 | MITNC-1.0 | confirmed | PHP | — |
| [Dylan-86/11labs-call-analysis](https://github.com/Dylan-86/11labs-call-analysis) | 1 | MITNC-1.0 | confirmed | HTML | — |
| [Dylan-86/most-common-passwords](https://github.com/Dylan-86/most-common-passwords) | 1 | MITNC-1.0 | confirmed | — | This is a list of the 7929 most common passwords |
| [dyzdyz010/clawd_ex](https://github.com/dyzdyz010/clawd_ex) | 1 | MITNC-1.0 | declared | Elixir | Elixir/Phoenix chatbot framework with pgvector memory - inspired by Clawdbot |
| [EAterminator/BAM](https://github.com/EAterminator/BAM) | 1 | MITNC-1.0 | confirmed | HTML | — |
| [eli32-vlc/SDM-TCP](https://github.com/eli32-vlc/SDM-TCP) | 1 | MITNC-1.0 | confirmed | TypeScript | a concept tcp modem |
| [erogol/erogol.github.io](https://github.com/erogol/erogol.github.io) | 1 | MITNC-1.0 | confirmed | HTML | — |
| [EsonXie/dsh-agent-toolkit](https://github.com/EsonXie/dsh-agent-toolkit) | 1 | MITNC-1.0 | confirmed | TypeScript | Deepseek Harness工具集 |
| [eugmars825/anthropic-block](https://github.com/eugmars825/anthropic-block) | 1 | MITNC-1.0 | declared | Python | Block known Anthropic source networks (ASNs + published crawler/service IPs) — MITNC-1.0 companion kit |
| [exusiaiwei/mathmatical-exercise-generator](https://github.com/exusiaiwei/mathmatical-exercise-generator) | 1 | MITNC-1.0 | confirmed | Python | The automatically generated mathematical exercises |
| [FangWHao/FangHao-blog](https://github.com/FangWHao/FangHao-blog) | 1 | MITNC-1.0 | declared | Astro | — |
| [FangWHao/MemoryCat](https://github.com/FangWHao/MemoryCat) | 1 | MITNC-1.0 | confirmed | Swift | macOS 原生的学习效率工具：番茄钟、记忆卡片、屏幕使用统计 |
| [fantasyDeaddream/pic-polish](https://github.com/fantasyDeaddream/pic-polish) | 1 | MITNC-1.0 | confirmed | Python | PicPolish：本地 AI 图片超分 Web 工具（Real-ESRGAN + Real-CUGAN，FastAPI + 原生前端，Windows/WSL 一键启停） |
| [fantasyDeaddream/video_polish](https://github.com/fantasyDeaddream/video_polish) | 1 | MITNC-1.0 | declared | Python | Local video super-resolution and frame interpolation with Real-ESRGAN, RIFE, optional TensorRT, a Web UI and HTTP API. |
| [FNY666/northstar-agent-os](https://github.com/FNY666/northstar-agent-os) | 1 | MITNC-1.0 | confirmed | Python | Northstar Agent OS: open, reliable, and governed runtime components for autonomous AI coworkers. |
| [Foldable-Time/Photidy](https://github.com/Foldable-Time/Photidy) | 1 | MITNC-1.0 | confirmed | Kotlin | A quiet, privacy-first photo organizer for Android |
| [FrancisRi/KeyHold](https://github.com/FrancisRi/KeyHold) | 1 | MITNC-1.0 | declared | C# | Windows 11 keyboard & mouse macro tool with per-key action sequences, continuous mouse-hold takeover, Fluent-style UI. Licensed under MITNC-1.0. |
| [FYWinds/cecilia-ai-reply](https://github.com/FYWinds/cecilia-ai-reply) | 1 | MITNC-1.0 | confirmed | TypeScript | Cecilia 插件：让模型按聊天记录写几条候选回复，点一条填进输入框（OpenAI 兼容接口，支持看图和人设卡） |
| [fzn0x/hn-daily-digest](https://github.com/fzn0x/hn-daily-digest) | 1 | MITNC-1.0 | declared | Python | ✿ HackerNews Daily Archive |
| [GaoZ1en/dsh-plugins](https://github.com/GaoZ1en/dsh-plugins) | 1 | MITNC-1.0 | confirmed | JavaScript | Koishi's self-made dsh plugins and presets |
| [gengwg/dsh-linux](https://github.com/gengwg/dsh-linux) | 1 | MITNC-1.0 | confirmed | JavaScript | Unofficial Linux desktop client for DeepSeek Harness (dsh) |
| [giraphant/beacon](https://github.com/giraphant/beacon) | 1 | MITNC-1.0 | declared | Swift | — |
| [giripriyadarshan/grafr](https://github.com/giripriyadarshan/grafr) | 1 | MITNC-1.0 | confirmed | Rust | — |
| [gracefullight/kaltura-downloader](https://github.com/gracefullight/kaltura-downloader) | 1 | MITNC-1.0 | confirmed | TypeScript | Chrome extension to download Kaltura HLS videos from KAF players |
| [gui-ying233/liveDanmaku](https://github.com/gui-ying233/liveDanmaku) | 1 | MITNC-1.0 | confirmed | JavaScript | 为一些直播的实时消息提供弹幕形式 |
| [gui-ying233/Longa](https://github.com/gui-ying233/Longa) | 1 | MITNC-1.0 | confirmed | Rust | 另一个极简主义的网易云音乐第三方客户端，但没有客户端。 |
| [gui-ying233/MoreFreeBBG](https://github.com/gui-ying233/MoreFreeBBG) | 1 | MITNC-1.0 | confirmed | JavaScript | 去除彭博的订阅提示并显示更多内容（不一定能完全显示） |
| [gui-ying233/MoreFreeBI](https://github.com/gui-ying233/MoreFreeBI) | 1 | MITNC-1.0 | confirmed | JavaScript | 去除商业内幕的订阅提示并显示更多内容（不一定能完全显示） |
| [gui-ying233/MoreFreeLAT](https://github.com/gui-ying233/MoreFreeLAT) | 1 | MITNC-1.0 | confirmed | JavaScript | 去除洛杉矶时报的订阅提示并显示更多内容（不一定能完全显示）以及去除选取限制 |
| [gui-ying233/MoreFreeNS](https://github.com/gui-ying233/MoreFreeNS) | 1 | MITNC-1.0 | confirmed | JavaScript | 去除新科学人的订阅提示并显示更多内容（不一定能完全显示） |
| [gui-ying233/MoreFreeWired](https://github.com/gui-ying233/MoreFreeWired) | 1 | MITNC-1.0 | confirmed | JavaScript | 去除连线的订阅提示并显示更多内容（不一定能完全显示） |
| [gui-ying233/mwApiCache](https://github.com/gui-ying233/mwApiCache) | 1 | MITNC-1.0 | confirmed | JavaScript | 缓存部分Api请求结果以提升速度减少WAF几率 |
| [gui-ying233/NotSoSharp](https://github.com/gui-ying233/NotSoSharp) | 1 | MITNC-1.0 | confirmed | JavaScript | 尝试还原萌娘百科部分一方通行所屏蔽的内容。请勿放在萌百内用户JS中使用 |
| [GuYanjiao/action-relay](https://github.com/GuYanjiao/action-relay) | 1 | MITNC-1.0 | declared | Kotlin | Xiaomi Watch S4 → Android phone → DJI Action 4: remote capture and phone GPS. |
| [H1W0XXX/abalone_go](https://github.com/H1W0XXX/abalone_go) | 1 | MITNC-1.0 | confirmed | Go | 使用go实现的大力士棋 abalone |
| [H1W0XXX/natter_go](https://github.com/H1W0XXX/natter_go) | 1 | MITNC-1.0 | confirmed | Go | go 实现 NAT1 tcp udp打洞 |
| [Hancheng-Tech-Adept-Financialis/omnissiah-sanctum](https://github.com/Hancheng-Tech-Adept-Financialis/omnissiah-sanctum) | 1 | MITNC-1.0 | declared | Python | 全知圣殿：机魂唤醒协议 — 四重沉思者阵列的唤醒、统御大钟三响与圣油滴注仪式终端。异端排除圣约：MITNC-1.0。 |
| [HayesYu/System-Modeling-and-Prediction](https://github.com/HayesYu/System-Modeling-and-Prediction) | 1 | MITNC-1.0 | declared | Jupyter Notebook | A data-driven pipeline for modeling and predicting 2D vector field dynamics using dimensionality reduction and multiple forecasting methods. (ME5311 Project 2) |
| [HCPhy/redundant-phi](https://github.com/HCPhy/redundant-phi) | 1 | MITNC-1.0 | confirmed | C++ | — |
| [helloloveworld/capy-connect](https://github.com/helloloveworld/capy-connect) | 1 | MITNC-1.0 | declared | JavaScript | 把 Capy 模型接入 DeepSeek Harness：OpenAI 兼容网关 + 设备隧道，工具由 DSH 执行 |
| [HGXY2004/zhihu-proxy](https://github.com/HGXY2004/zhihu-proxy) | 1 | MITNC-1.0 | confirmed | JavaScript | 知乎本机反向代理与文章提取器：x-zse-96 签名(vm沙箱运行官方JS)、__zse_ck WASM挑战求解、d_c0会话预热、风控自动重试；零依赖 Node.js，提供 /extract 提取API、透明反代与CLI |
| [hoicau/moving-on-schedule](https://github.com/hoicau/moving-on-schedule) | 1 | MITNC-1.0 | declared | TypeScript | Keep moving on your class schedule within one page |
| [HosisoraLing/Stelle-Guide](https://github.com/HosisoraLing/Stelle-Guide) | 1 | MITNC-1.0 | declared | CSS | — |
| [HSqure/blender-visual-codex-plugin](https://github.com/HSqure/blender-visual-codex-plugin) | 1 | MITNC-1.0 | declared | Python | Blender Visual for Codex • Independent orthographic views, component selection and annotated design reviews with Three.js and MCP Apps. |
| [hu-1029/NexLink](https://github.com/hu-1029/NexLink) | 1 | MITNC-1.0 | declared | TypeScript | NexLink - 现代化 Windows 代理客户端 |
| [hxyulin/laminar-lm](https://github.com/hxyulin/laminar-lm) | 1 | MITNC-1.0 | declared | Python | Single-GPU Blackwell LLM pretraining lab: custom Laminar CUDA kernels, recurrent-depth Block AttnRes, SWA-clamped SSMax, JEPA, 32k long-context & Rust inference |
| [indesperate/kitty-herdr](https://github.com/indesperate/kitty-herdr) | 1 | MITNC-1.0 | declared | Rust | Kitty terminal integration and native Rust Hub/Bar TUI for herdr-core |
| [Isllanrx/analytics-converter](https://github.com/Isllanrx/analytics-converter) | 1 | MITNC-1.0 | confirmed | Python | High-performance data conversion platform built with Clean Architecture, supporting scalable CSV processing and export to Parquet, ORC, Feather and HDF5 formats. |
| [Isllanrx/qrcode-generator-service](https://github.com/Isllanrx/qrcode-generator-service) | 1 | MITNC-1.0 | declared | Python | Modular QR Code generation platform built with Python and CustomTkinter, featuring validation layers, sanitized file handling and structured application architecture. |
| [ITNQ18/obsidian-task-manager](https://github.com/ITNQ18/obsidian-task-manager) | 1 | MITNC-1.0 | confirmed | TypeScript | Manage tasks and create configurable daily work reports from an Obsidian sidebar. |
| [ITSGJY/cursor-ime-hud](https://github.com/ITSGJY/cursor-ime-hud) | 1 | MITNC-1.0 | declared | TypeScript | 在光标旁显示中文/英文输入法状态，并同步状态栏。VS Code / Cursor 与 JetBrains 插件。 |
| [ITSGJY/ProAutoClicker](https://github.com/ITSGJY/ProAutoClicker) | 1 | MITNC-1.0 | declared | Python | 一款使用 Python 和 PySide6 构建的多语言 Windows 桌面自动点击器。 |
| [itsramananshul/Relux](https://github.com/itsramananshul/Relux) | 1 | MITNC-1.0 | declared | Rust | — |
| [jaroslawhartman/alfred-open-cisco-webex](https://github.com/jaroslawhartman/alfred-open-cisco-webex) | 1 | MITNC-1.1 | confirmed | — | A MacOS Alfred workflow to open a predefined Webex session |
| [jaroslawhartman/Kindle-Library-List](https://github.com/jaroslawhartman/Kindle-Library-List) | 1 | MITNC-1.1 | confirmed | Java | Extract documents list from Amazon Kindle webpage |
| [jaroslawhartman/TimeCalculator-Alfred](https://github.com/jaroslawhartman/TimeCalculator-Alfred) | 1 | MITNC-1.1 | confirmed | Go | (Yet) another time/date diff workflow for Alfred |
| [jaroslawhartman/vercel-functions](https://github.com/jaroslawhartman/vercel-functions) | 1 | MITNC-1.1 | confirmed | HTML | Testing vercel functions in go |
| [JaziWuGH/Concat-to-Jianying](https://github.com/JaziWuGH/Concat-to-Jianying) | 1 | MITNC-1.0 | declared | C# | AI 在 Concat 粗剪，你在剪映精剪。将已保存的 Concat 工程转换为可编辑的剪映多轨草稿包（OTIOZ）。Windows x64 中文界面与 CLI，本地处理。MITNC-1.0 加强版许可。 |
| [jbwenjoy/SimplePathTracing](https://github.com/jbwenjoy/SimplePathTracing) | 1 | MITNC-1.0 | declared | C++ | — |
| [jerry-271828/g2api](https://github.com/jerry-271828/g2api) | 1 | MITNC-1.0 | declared | Python | Gumloop to API - Convert Gumloop AI to standard API formats |
| [JeSaisPaz/SpectrumDB](https://github.com/JeSaisPaz/SpectrumDB) | 1 | MITNC-1.0 | confirmed | Lua | — |
| [Johnwikix/ChatBot](https://github.com/Johnwikix/ChatBot) | 1 | MITNC-1.0 | confirmed | C# | 本地大语言模型对话工具，支持guff格式模型。 |
| [Johnwikix/WebdavMusicPlayerDemo](https://github.com/Johnwikix/WebdavMusicPlayerDemo) | 1 | MITNC-1.0 | confirmed | C# | WebdavMusicPlayerDemo |
| [jshsinaga/win-theme-switcher](https://github.com/jshsinaga/win-theme-switcher) | 1 | MITNC-1.0 | declared | Rust | Windows 10/11 tray app that toggles Light/Dark mode, follows a daily schedule, and can start with Windows. |
| [juliandzzz/symrs](https://github.com/juliandzzz/symrs) | 1 | MITNC-1.0 | declared | Rust | MITNC-1.0-licensed Rust + Python CAS: faster than SymPy, with CAD/RUBI/domain packages and none of Symbolica's commercial restrictions. |
| [Junevy/Junevy.Controls](https://github.com/Junevy/Junevy.Controls) | 1 | MITNC-1.0 | declared | C# | Some simple controls. |
| [justdoti666/mechdog_navigation](https://github.com/justdoti666/mechdog_navigation) | 1 | MITNC-1.0 | declared | C++ | — |
| [k0ngk0ng/wire-board](https://github.com/k0ngk0ng/wire-board) | 1 | MITNC-1.0 | declared | Go | 围桌：Go + React 私人联机游戏大厅 |
| [Kaiserunix/refpin-desktop](https://github.com/Kaiserunix/refpin-desktop) | 1 | MITNC-1.0 | confirmed | TypeScript | Local-first minimalist Windows desktop academic PDF reader & infinite pin canvas built with Tauri v2, Rust, and SQLite. |
| [kenzietann/freagram](https://github.com/kenzietann/freagram) | 1 | MITNC-1.0 | confirmed | TypeScript | Free, unlimited diagramming with Mermaid. A polished editor with live canvas, visual editing, real-time collaboration, and an MCP server so AI agents can draw too. |
| [kenzietann/omamori](https://github.com/kenzietann/omamori) | 1 | MITNC-1.0 | confirmed | Go | AI assistant for blue team work: it checks a project for exposure, triages auth logs, and drafts detection rules, using read-only tools. Written in Go. |
| [kevinfd/ai-news-discourse](https://github.com/kevinfd/ai-news-discourse) | 1 | MITNC-1.0 | confirmed | Python | Living dataset of AI news discourse, collected daily for Latent Lab |
| [kkraymei/billbill](https://github.com/kkraymei/billbill) | 1 | MITNC-1.0 | confirmed | Python | 离线账单整理工具：多来源导入、交易分类、合并去重与 Excel 导出。Offline statement organizer: import, categorize, deduplicate, and export to Excel. |
| [kkraymei/gacha-calendar](https://github.com/kkraymei/gacha-calendar) | 1 | MITNC-1.0 | confirmed | C# | — |
| [KobeArthurScofield/Auto-Ping-Worker](https://github.com/KobeArthurScofield/Auto-Ping-Worker) | 1 | MITNC-1.0 | confirmed | C# | It is a tool checking connenting to the destination computer using ICMP echo and reply. It won't work on no-ICMP-echo destination. |
| [lartpang/vscode-retex-workshop](https://github.com/lartpang/vscode-retex-workshop) | 1 | MITNC-1.0 | confirmed | JavaScript | A VS Code extension for LaTeX with ReTeX and native TeX Live, cross-document references, PDF preview with SyncTeX, latexindent formatting, and HTML export. |
| [Lee-Shon/GlobalPhysicalEconomy](https://github.com/Lee-Shon/GlobalPhysicalEconomy) | 1 | MITNC-1.0 | declared | Python | AI-assisted global physical economy research preview (MITNC-1.0, with AI hallucination disclosure & audit reports) |
| [lemonhall/anim-sprite-editor](https://github.com/lemonhall/anim-sprite-editor) | 1 | MITNC-1.0 | confirmed | Vue | — |
| [lemonhall/heater_click](https://github.com/lemonhall/heater_click) | 1 | MITNC-1.0 | confirmed | Python | — |
| [LeoHChen/LeoSnap](https://github.com/LeoHChen/LeoSnap) | 1 | MITNC-1.0 | confirmed | JavaScript | Capture a whole webpage as a PNG or a PDF with real text. Runs on your device. Free, source available under MITNC-1.0. |
| [LeoLin990405/claude-code-skills](https://github.com/LeoLin990405/claude-code-skills) | 1 | MITNC-1.0 | declared | Python | A categorized collection of installable Claude Code skills with a symlink installer and nine git submodules. · 按分类组织、通过软链安装的 Claude Code 技能合集，含 9 个 git submodule。 |
| [LeoLin990405/paper-reading-workflow-zh](https://github.com/LeoLin990405/paper-reading-workflow-zh) | 1 | MITNC-1.0 | confirmed | Python | A local-first evidence workflow that turns PDFs into Chinese 14-section Obsidian paper notes, topic archives, and overview/academic/engineering surveys (MinerU extraction, four CLI helpers, five Codex skills). · 本地优先的证据化论文阅读工作流：PDF 经 MinerU 抽取后写成 14 节中文 Obsidian 笔记，再进入专题归档与全景/学术/工程综述（四个 CLI 工具 + 五个 Codex Skill）。 |
| [LeonardSEO/adfection-blocklist](https://github.com/LeonardSEO/adfection-blocklist) | 1 | MITNC-1.0 | declared | Python | Curated domain blocklists for published AdFection and related spyware/ad-surveillance indicators. Eight formats, source attribution, manual review and automated validation. |
| [LeonardSEO/ChatGPT_system-prompts](https://github.com/LeonardSEO/ChatGPT_system-prompts) | 1 | MITNC-1.0 | declared | — | Educational collection of ChatGPT and OpenAI API system prompts, prompt-engineering guides, and instruction-security examples. |
| [LeonardSEO/exact-sparse-gram](https://github.com/LeonardSEO/exact-sparse-gram) | 1 | MITNC-1.0 | declared | C | Exact binary64 Gram matrices from sparse row shifts: sequential factor replacement, Lean proofs and reproducible benchmarks |
| [LeonardSEO/ForgeReels](https://github.com/LeonardSEO/ForgeReels) | 1 | MITNC-1.0 | confirmed | Python | One prompt in, a finished vertical reel out. A local video studio for Claude Code on macOS: script, voice (EN + NL), word-exact animation, render and QC. |
| [LeonardSEO/google-search-console-mcp](https://github.com/LeonardSEO/google-search-console-mcp) | 1 | MITNC-1.0 | declared | Python | MCP server voor Google Search Console API integratie met n8n |
| [LeonardSEO/MinuteWave](https://github.com/LeonardSEO/MinuteWave) | 1 | MITNC-1.0 | confirmed | Swift | MinuteWave is a local-first macOS meeting copilot with transcription, diarization, summaries, and transcript chat. |
| [LeonardSEO/pstack-for-codex](https://github.com/LeonardSEO/pstack-for-codex) | 1 | MITNC-1.0 | confirmed | TypeScript | Engineering workflows for OpenAI Codex: agent skills for debugging, architecture, code review and verification. Adapted from pstack with daily upstream sync. |
| [lightningbolts/click](https://github.com/lightningbolts/click) | 1 | MITNC-1.0 | confirmed | Kotlin | — |
| [lightningbolts/click-ios](https://github.com/lightningbolts/click-ios) | 1 | MITNC-1.0 | confirmed | Swift | — |
| [lightningbolts/click-web](https://github.com/lightningbolts/click-web) | 1 | MITNC-1.0 | confirmed | TypeScript | Stop scrolling. Start living. |
| [lightningbolts/personal-website](https://github.com/lightningbolts/personal-website) | 1 | MITNC-1.0 | declared | TypeScript | — |
| [lingxibi/lingxi-umbriel](https://github.com/lingxibi/lingxi-umbriel) | 1 | MITNC-1.0 | confirmed | Shell | 🧊My Umbriel configuration for NixOS |
| [linjunsu/dsh-relay-check](https://github.com/linjunsu/dsh-relay-check) | 1 | MITNC-1.0 | declared | JavaScript | 用行为指纹检查 DeepSeek 中转服务是否疑似降级。支持 OpenAI、Anthropic、Responses，提供网页和命令行。｜ DeepSeek relay checker. |
| [lnwu/opencode-statusline-plugins](https://github.com/lnwu/opencode-statusline-plugins) | 1 | MITNC-1.0 | confirmed | TypeScript | Monorepo of OpenCode V2-native TUI plugins that show your AI subscription quota in the footer statusline. |
| [losdwind/homebrew-tap](https://github.com/losdwind/homebrew-tap) | 1 | MITNC-1.0 | declared | Ruby | Official Homebrew Tap for UnimeType (macOS multilingual input method for mixed-script typing from a Latin keyboard) |
| [Lougarou/pi-relay-swarm](https://github.com/Lougarou/pi-relay-swarm) | 1 | MITNC-1.1 | confirmed | TypeScript | Artifact-only relay and swarm orchestration for Pi |
| [LTJ002/DeepSeek-Harness-Desktop](https://github.com/LTJ002/DeepSeek-Harness-Desktop) | 1 | MITNC-1.0 | declared | NSIS | — |
| [LUgABeEEE/dsh-ctx-budget](https://github.com/LUgABeEEE/dsh-ctx-budget) | 1 | MITNC-1.0 | declared | Python | Audit and trim the static context an agent pays for on every request: rules, memory, skills, tool surface, sessions, KB. |
| [LUgABeEEE/opencode-pool](https://github.com/LUgABeEEE/opencode-pool) | 1 | MITNC-1.0 | confirmed | Python | OpenCode 号池：把多个 OpenCode Go 订阅合成一个 OpenAI/Anthropic 兼容入口（会话粘性保缓存、按额度选号、可观测） |
| [Lumine2024/UESTC.ts](https://github.com/Lumine2024/UESTC.ts) | 1 | MITNC-1.0 | declared | TypeScript | TypeScript SDK of UESTC |
| [markus-kb/oc-plugin-matrix](https://github.com/markus-kb/oc-plugin-matrix) | 1 | MITNC-1.0 | confirmed | TypeScript | OpenCode Matrix atmosphere plugin |
| [Mateooo93/shake](https://github.com/Mateooo93/shake) | 1 | MITNC-1.0 | confirmed | Starlark | GPU-accelerated UI framework for Rattle — formally verified layout, color, and animation |
| [MatsumotoMorami/DuplicateBot](https://github.com/MatsumotoMorami/DuplicateBot) | 1 | MITNC-1.0 | confirmed | TypeScript | A QQBot serving for Morami and relevant groupchat |
| [MatsumotoMorami/IIDXLive](https://github.com/MatsumotoMorami/IIDXLive) | 1 | MITNC-1.0 | confirmed | C++ | — |
| [MC-Oruc/FaceRig](https://github.com/MC-Oruc/FaceRig) | 1 | MITNC-1.0 | confirmed | Python | Open-source PyTorch workspace for emotion-driven facial rigging, synthetic data, GRU training, ONNX export, and a local 3D dashboard. |
| [MC-Oruc/MC-Oruc](https://github.com/MC-Oruc/MC-Oruc) | 1 | MITNC-1.0 | confirmed | — | Kaan YILDIZ's software portfolio — Unreal Engine, real-time AI, and independent projects. |
| [MC-Oruc/people-counter](https://github.com/MC-Oruc/people-counter) | 1 | MITNC-1.0 | confirmed | Python | Real-time line-crossing people counter for camera, video, or RTSP using YOLO/YuNet. Runs headless or with a Qt GUI (draggable counting line), can save annotated video, and includes simple cross‑platform setup scripts. |
| [MC-Oruc/TextGen](https://github.com/MC-Oruc/TextGen) | 1 | MITNC-1.0 | declared | C++ | Unreal Engine 5.7 text generation plugin with verified on-demand CUDA and Vulkan llama.cpp inference |
| [MC-Oruc/VocaRig](https://github.com/MC-Oruc/VocaRig) | 1 | MITNC-1.0 | confirmed | Python | AI-powered speech-to-3D facial animation and lip-sync with streaming GRU and ARKit blendshape output. |
| [MehverSynRGB/AcFun-ScrollVolume](https://github.com/MehverSynRGB/AcFun-ScrollVolume) | 1 | MITNC-1.0 | confirmed | JavaScript | [ English \| 简体中文 ] Change AcFun's volume by scroll, imitate Bilibili's style. |
| [MehverSynRGB/Pixiv-DeleteNoNeed](https://github.com/MehverSynRGB/Pixiv-DeleteNoNeed) | 1 | MITNC-1.0 | confirmed | JavaScript | [ English \| 简体中文 \| 日本語 ] Hide no need iframe elements which looks like empty space with no meaning. |
| [melvinmng/tagwerk](https://github.com/melvinmng/tagwerk) | 1 | MITNC-1.0 | confirmed | Swift | Private iOS organizer: reminders, GitHub, calendar, AI day planning, nutrition and training |
| [MemoKing34/yumpu-downloader](https://github.com/MemoKing34/yumpu-downloader) | 1 | MITNC-1.0 | confirmed | Python | Download pdf files from yumpu |
| [MengerWen/nb2md](https://github.com/MengerWen/nb2md) | 1 | MITNC-1.0 | declared | Python | Lossless Jupyter Notebook (.ipynb) to Markdown converter CLI preserving code, outputs, tables, LaTeX, and images for docs & LLM workflows. |
| [Mengzeovo/zotero-agent-bridge](https://github.com/Mengzeovo/zotero-agent-bridge) | 1 | MITNC-1.0 | confirmed | Python | — |
| [mingyuan42/chanlun-toolkit](https://github.com/mingyuan42/chanlun-toolkit) | 1 | MITNC-1.0 | confirmed | Python | 缠论结构分析工具包：单一 Rust 核心 chanlun-core → Python(PyO3) / TypeScript(napi-rs) / WebAssembly(wasm-bindgen) 三端接口 + A股缠论研报 Skill（a-share-chan-report，内置统一行情数据层：A股/港股/美股/全球指数多源降级取数）；所有实现以《教你炒股票》108 课原文为依据或由原文推出（含严格笔/中枢/线段/走势类型/买卖点失效位与状态，逐条溯源见 docs/chan_original_basis.md） |
| [moonyuet/kur1ous](https://github.com/moonyuet/kur1ous) | 1 | MITNC-1.0 | confirmed | Python | One asset format, four DCCs. Content-addressed, mmap-friendly binary files for models, looks, lights, cameras, rigs, animation and caches - read and written by Maya, Blender, 3ds Max and Houdini. Rust core, Python API, shared plugin contract. |
| [morriszdweck/m1-discord](https://github.com/morriszdweck/m1-discord) | 1 | MITNC-1.0 | declared | TypeScript | M1 — an always-on, source-available Discord agent: 54 tools (server management, polls, web search + page reading, renaming, member DMs), a cocky attitude with moods, occasional cursing, pushback and silent ignoring (on by default, /agent attitude), scheduled tasks, watchers and a daily heartbeat. MITNC-1.0. |
| [Myhanshuang/ShuttleUp](https://github.com/Myhanshuang/ShuttleUp) | 1 | MITNC-1.0 | declared | Python | — |
| [Myhanshuang/touchpad2mac](https://github.com/Myhanshuang/touchpad2mac) | 1 | MITNC-1.0 | declared | Rust | — |
| [nagisanzenin/math-first](https://github.com/nagisanzenin/math-first) | 1 | MITNC-1.0 | confirmed | Python | Math First: a skill that makes your coding agent find the mathematical object a problem really is before it writes code, then make the math the spec. One skill, native installs on Claude Code, Codex, Antigravity, Pi, Hermes, ZCode, OpenClaw. |
| [Namelessying/DockZoom](https://github.com/Namelessying/DockZoom) | 1 | MITNC-1.0 | confirmed | Swift | macOS Dock 缩放/最小化增强工具：点击 Dock 图标最小化保留原生 genie 动画，适配微信等所有应用；悬停预览、摇窗聚焦、全局快捷键、暂停键、配套开关与卸载器 |
| [nathanatgit/AreYouThere](https://github.com/nathanatgit/AreYouThere) | 1 | MITNC-1.0 | confirmed | C# | 在吗 AreYouThere — lightweight, fully offline webcam presence detection for Windows that keeps the screen awake while you're there (a workaround for Microsoft Presence Sensing). |
| [nefr0/agent-console](https://github.com/nefr0/agent-console) | 1 | MITNC-1.0 | confirmed | TypeScript | — |
| [nefr0/claude-yoke](https://github.com/nefr0/claude-yoke) | 1 | MITNC-1.0 | declared | Python | Claude Yoke - a terminal UI (TUI) for Claude Code: live token gauge, agents panel, session browser. |
| [neodamul/AgentConductor](https://github.com/neodamul/AgentConductor) | 1 | MITNC-1.0 | declared | Rust | Local-first Rust orchestrator for authenticated coding CLIs with worktree isolation and human review |
| [neonostr/convy](https://github.com/neonostr/convy) | 1 | MITNC-1.0 | confirmed | TypeScript | — |
| [newdee/skill-shelf](https://github.com/newdee/skill-shelf) | 1 | MITNC-1.0 | confirmed | TypeScript | Config Server for the AI Era |
| [ngmisl/rattle-toolchain](https://github.com/ngmisl/rattle-toolchain) | 1 | MITNC-1.0 | declared | Shell | Podman/Docker image of Anthropic's Rattle compiler, bootstrapped from source once and reused anywhere. Unofficial. |
| [ngmisl/rsattle](https://github.com/ngmisl/rsattle) | 1 | MITNC-1.0 | confirmed | Rust | — |
| [nomoat/airhand](https://github.com/nomoat/airhand) | 1 | MITNC-1.0 | confirmed | Kotlin | A source-available Android app that lets a cloud agent use your phone, with visible steps and Stop. No root required. |
| [nomoat/little-prince-bevy](https://github.com/nomoat/little-prince-bevy) | 1 | MITNC-1.0 | declared | Rust | 小王子：星辰之旅 — Rust + Bevy (wasm) rebuild following the original's design, CC0 assets |
| [Nouchipri/translated2video](https://github.com/Nouchipri/translated2video) | 1 | MITNC-1.0 | declared | Python | 自动生成漫画小视频 |
| [oneryalcin/pyarallel](https://github.com/oneryalcin/pyarallel) | 1 | MITNC-1.0 | confirmed | Python | Dev friendly parallel execution library for Python |
| [OrangeMiracle/UsefulScript](https://github.com/OrangeMiracle/UsefulScript) | 1 | MITNC-1.0 | declared | Python | Some useful script for daily life |
| [PepegaSan/stash_csv_rename](https://github.com/PepegaSan/stash_csv_rename) | 1 | MITNC-1.0 | confirmed | Python | Uses stash database for renaming files on your disk, also can make disk scan and rename it that way aswell |
| [peryixing-lab/LexiMirror](https://github.com/peryixing-lab/LexiMirror) | 1 | MITNC-1.0 | declared | Swift | 专为 macOS 打造的 HarmonyOS NEXT 免装 App 120Hz 高刷投屏与跨屏协同工具（硬件 H.264 / 跨屏边缘文件拖出 / 扫码与一键无线 / 中文直打，MITNC-1.0 许可） |
| [PhilRobinluo/local-skill-router](https://github.com/PhilRobinluo/local-skill-router) | 1 | MITNC-1.0 | declared | Python | Zero-dependency 4-stage local Skill Router MCP server (Bilingual BM25 + Ollama bge-m3 + strict-enum arbiter) for 500+ Agent Skills. Licensed under MITNC-1.0 (MIT + No Claude). |
| [pjh456/pjh_cli](https://github.com/pjh456/pjh_cli) | 1 | MITNC-1.0 | declared | C++ | C++20 CLI library with modern features! |
| [pkidwell22/Margot](https://github.com/pkidwell22/Margot) | 1 | MITNC-1.0 | confirmed | Python | A Desktop and iOS Agentic Harness  |
| [playeriv65/ongoing_story](https://github.com/playeriv65/ongoing_story) | 1 | MITNC-1.0 | declared | JavaScript | 这是由我亲手开启的故事。 |
| [pls-compile-owo/fisheye](https://github.com/pls-compile-owo/fisheye) | 1 | MITNC-1.0 | confirmed | JavaScript | tokencut the token cost of video understanding — subtitles first, 3x3 frame grids, close-ups only when needed. Bilibili / local / any URL. Zero-dependency CLI. |
| [Pommelle/Jouri_Hakuraku](https://github.com/Pommelle/Jouri_Hakuraku) | 1 | MITNC-1.0 | confirmed | Python | Jouri Hakuraku is a next-generation, open-source intelligence platform designed for structured analysis and deep insight into specific topics.  |
| [qiyuhuating/quorum-lab](https://github.com/qiyuhuating/quorum-lab) | 1 | MITNC-1.0 | declared | TypeScript | A deterministic Raft consensus lab: fault injection, real log replication, safety invariants, and exact experiment replay. TypeScript + React + Web Worker. |
| [rainydesignstudio/fieldcase](https://github.com/rainydesignstudio/fieldcase) | 1 | MITNC-1.0 | confirmed | JavaScript | Fieldcase · 行匣 — 用本地文件管理 Agent 工作区规则与会话交接。 File-based workspace rules and session handoffs for AI agents. |
| [Rastrian/nix-macos-config](https://github.com/Rastrian/nix-macos-config) | 1 | MITNC-1.0 | declared | Nix | My personal nix config for MacOS M-Series (M1 and M4) |
| [Rastrian/spore-tunnel-gui](https://github.com/Rastrian/spore-tunnel-gui) | 1 | MITNC-1.0 | confirmed | Rust | A lightweight Windows/MacOS desktop app that exposes your local server to the internet in one click using the Bore/Spore tunnel protocol. Implements the protocol natively, no external binaries needed. Great for game hosts, or any local TCP service. |
| [rickiey/rswork](https://github.com/rickiey/rswork) | 1 | MITNC-1.0 | confirmed | Rust | — |
| [Ricosworks1/governance-research-reports](https://github.com/Ricosworks1/governance-research-reports) | 1 | MITNC-1.0 | confirmed | — | Autonomous governance research reports — token holder value accrual analysis |
| [Ricosworks1/mattrix](https://github.com/Ricosworks1/mattrix) | 1 | MITNC-1.0 | confirmed | TypeScript | Like BD emperor, but with a decentralized database and under the form of a mini app on base so that economic exchange can be done easily. |
| [Ross0907/kicad-filled-capped-vias](https://github.com/Ross0907/kicad-filled-capped-vias) | 1 | MITNC-1.0 | declared | Python | KiCad 10 plugin: make filled & capped (POFV, IPC-4761 Type VII) vias show solid under solder mask in the 3D viewer |
| [Ross0907/tt_um_SystolicMultiplierIEEE](https://github.com/Ross0907/tt_um_SystolicMultiplierIEEE) | 1 | MITNC-1.0 | confirmed | Verilog | — |
| [RunzeXu1314/TIMELINE.STREAM](https://github.com/RunzeXu1314/TIMELINE.STREAM) | 1 | MITNC-1.0 | declared | — | Open-source multi-model desktop app (macOS & Windows) for Cluster Work, Cluster Council, and blind multimodal Cluster AI Review. Publish papers and reports openly on Timeline.Stream Journal. MITNC-1.0 (no Claude). |
| [sch246/dsh-shared-room](https://github.com/sch246/dsh-shared-room) | 1 | MITNC-1.0 | confirmed | TypeScript | DeepSeek Harness shared multi-agent room plugin |
| [sch246/dsh-warm-minimal](https://github.com/sch246/dsh-warm-minimal) | 1 | MITNC-1.0 | confirmed | JavaScript | DSH 温暖极简模式：模仿官方 minimal 的首轮两工具形态引导 deepseek-v4-pro 进入 we need 思维链；bootstrap 后第二轮再放行其余工具。 |
| [Seameee/vps_calc](https://github.com/Seameee/vps_calc) | 1 | MITNC-1.0 | confirmed | TypeScript | — |
| [severin-ye/Artificial-Intelligence-Class-win](https://github.com/severin-ye/Artificial-Intelligence-Class-win) | 1 | MITNC-1.0 | declared | Python | — |
| [severin-ye/Gathering-vote](https://github.com/severin-ye/Gathering-vote) | 1 | MITNC-1.0 | declared | TypeScript | 手机优先的聚会排序投票网站，支持候选征集、Borda 计票与活动管理 |
| [severin-ye/NutriFlow---AI](https://github.com/severin-ye/NutriFlow---AI) | 1 | MITNC-1.0 | confirmed | Python | — |
| [severin-ye/Security-Tax](https://github.com/severin-ye/Security-Tax) | 1 | MITNC-1.0 | declared | Python | — |
| [sgzxs/knowledge-tutor](https://github.com/sgzxs/knowledge-tutor) | 1 | MITNC-1.0 | declared | Python | 一个可移植的知识讲授 Skill：支持学习环境初始化、渐进讲解、学习诊断、来源治理、状态交接与统一事件审计。Portable knowledge-tutoring skill for materials, docs and codebases. Source-available under MITNC-1.0. |
| [shixun926-dotcom/wenheblue](https://github.com/shixun926-dotcom/wenheblue) | 1 | MITNC-1.0 | confirmed | Vue | 文和的个人站点：Vue 3 + Spring Boot。写作、项目、知识星图、游戏、音乐与留言板；《星月夜》背景，中英双语，明暗双主题。 |
| [shuqi2077/ApacheNC-2.0](https://github.com/shuqi2077/ApacheNC-2.0) | 1 | MITNC-1.0 | declared | — | Apache 2.0 + NO CLAUDE License (ApacheNC-2.0) — Apache-2.0 copyright & patent terms for everyone except Anthropic, PBC. |
| [shuuul/vsc-bioviewer](https://github.com/shuuul/vsc-bioviewer) | 1 | MITNC-1.0 | declared | TypeScript | A powerful Visual Studio Code extension for visualizing biological structures and electron microscopy maps. Built on Mol*, BioViewer brings advanced molecular visualization directly into your development environment. |
| [SkyeARR/skyeRay](https://github.com/SkyeARR/skyeRay) | 1 | MITNC-1.0 | confirmed | Rust | come here you |
| [sleep123937/dsh-assist-chat](https://github.com/sleep123937/dsh-assist-chat) | 1 | MITNC-1.0 | confirmed | JavaScript | Side-chat plugin for DeepSeek Harness |
| [solstice621/dsh-openai-auth](https://github.com/solstice621/dsh-openai-auth) | 1 | MITNC-1.0 | declared | JavaScript | OpenAI / Codex ChatGPT subscription auth for DeepSeek Harness Desktop, with native account and quota UI. |
| [SOrangeCC/kazami-roku-site](https://github.com/SOrangeCC/kazami-roku-site) | 1 | MITNC-1.0 | confirmed | TypeScript | — |
| [SOrangeCC/Orange-BiliRequest](https://github.com/SOrangeCC/Orange-BiliRequest) | 1 | MITNC-1.0 | confirmed | Python | — |
| [SOrangeCC/Orange-BliveClip](https://github.com/SOrangeCC/Orange-BliveClip) | 1 | MITNC-1.0 | confirmed | Python | Bilibili 直播切片工具，支持弹幕分析、本地 ASR、人工审核及 MP4/SRT 导出，并支持 OTIO/FCPXML 剪辑工程。 A desktop tool for Bilibili livestream clipping, featuring danmaku analysis, local ASR, manual review, MP4/SRT export, and OTIO/FCPXML support. |
| [SOrangeCC/Orange-VTuberWebsite](https://github.com/SOrangeCC/Orange-VTuberWebsite) | 1 | MITNC-1.0 | confirmed | TypeScript | Open-source VTuber personal website & fan hub template (Next.js 15 + SQLite + Docker) |
| [sshuaichai/3D-MedSeg-Hub](https://github.com/sshuaichai/3D-MedSeg-Hub) | 1 | MITNC-1.0 | declared | Python | Windows 1-Click 3D Medical Imaging Segmentation & Cinematic PBR Rendering Workstation (75+ <=8GB Public CT/MRI/US Models: TotalSegmentator, CADS, MONAI, nnU-Net v2) |
| [stofancy/claude-code-statusline](https://github.com/stofancy/claude-code-statusline) | 1 | MITNC-1.0 | declared | Python | — |
| [stofancy/windows_proxy](https://github.com/stofancy/windows_proxy) | 1 | MITNC-1.0 | confirmed | PowerShell | script for set/unset proxies for environment variables and tools.  |
| [stone2010/stgblog](https://github.com/stone2010/stgblog) | 1 | MITNC-1.0 | confirmed | JavaScript | 匿名加密校园社交论坛 · React + Supabase · 端到端加密私信、群聊、荣誉体系与端侧 AI，PWA + Android 双端 |
| [Swcmb/docker-compose-installer](https://github.com/Swcmb/docker-compose-installer) | 1 | MITNC-1.0 | confirmed | — | 解决Docker Compose国内网络问题，自动同步官方安装包到Release |
| [SwordSifu/dsh-agy-assistant](https://github.com/SwordSifu/dsh-agy-assistant) | 1 | MITNC-1.0 | confirmed | JavaScript | Antigravity engineering assistant for DeepSeek Harness Desktop on Windows — quota-aware code review, planning and optional background delegation. |
| [SwordSifu/dsh-github-oauth](https://github.com/SwordSifu/dsh-github-oauth) | 1 | MITNC-1.0 | confirmed | JavaScript | DSH (DeepSeek Harness) dynamic Cordis plugin: GitHub OAuth device-flow login & repo operations — no manual token configuration needed. |
| [sypsyp97/noise2flow](https://github.com/sypsyp97/noise2flow) | 1 | MITNC-1.0 | declared | Python | Noise2Flow: single-image denoising with conditional mean denoising flows (Journal of Medical Imaging, 2026) |
| [Taotu02feather/ECE340_Project](https://github.com/Taotu02feather/ECE340_Project) | 1 | MITNC-1.0 | declared | Jupyter Notebook | — |
| [taoyichen/AH-ENG-DICTIONARY](https://github.com/taoyichen/AH-ENG-DICTIONARY) | 1 | MITNC-1.0 | confirmed | — | AH to English dictionary. Helps you understand a language called AH |
| [teou/auto-develope-skill](https://github.com/teou/auto-develope-skill) | 1 | MITNC-1.0 | declared | Python | — |
| [TheGuyDangerous/GCAF2-ENROL-LIST](https://github.com/TheGuyDangerous/GCAF2-ENROL-LIST) | 1 | MITNC-1.0 | confirmed | — | Repository containing the list of students , participating in the Cohort 2 of the Google Cloud Arcade Facilitator Program. |
| [tntexploding/SocialDatabase](https://github.com/tntexploding/SocialDatabase) | 1 | MITNC-1.0 | declared | Python | 一个用于整理群成员表格数据的 SQLite 项目，读取固定格式的xlsx，数据处理后存入数据库，并支持多种关键词的搜索能力。 |
| [Tokisaki-Galaxy/im-chatlog](https://github.com/Tokisaki-Galaxy/im-chatlog) | 1 | MITNC-1.0 | declared | Python | im forensics |
| [TommyMaHaoKun/Quod-Erat-Demonstrandum-ex-Machina](https://github.com/TommyMaHaoKun/Quod-Erat-Demonstrandum-ex-Machina) | 1 | MITNC-1.0 | declared | Lean | Quod Erat Demonstrandum ex Machina: AI-written proofs of open mathematical problems, with papers and reproducible verification |
| [treasureGrove/FPSRunner](https://github.com/treasureGrove/FPSRunner) | 1 | MITNC-1.0 | confirmed | C++ | UnrealGameTest |
| [treasureGrove/GalgameKit](https://github.com/treasureGrove/GalgameKit) | 1 | MITNC-1.0 | confirmed | C++ | My final project with my group partner |
| [treasureGrove/ShaderURP](https://github.com/treasureGrove/ShaderURP) | 1 | MITNC-1.0 | confirmed | C# | URP的学习 |
| [treasureGrove/taTools](https://github.com/treasureGrove/taTools) | 1 | MITNC-1.0 | declared | Python | — |
| [twominutepapers/smallpaint](https://github.com/twominutepapers/smallpaint) | 1 | MITNC-1.0 | declared | C++ | A global illumination path tracer in ~250 lines of C++ - and perhaps the most beautiful bug ever. Hand-coded in 2010, intentionally frozen. |
| [tyrchen/homebrew-tap](https://github.com/tyrchen/homebrew-tap) | 1 | MITNC-1.0 | declared | Ruby | Homebrew formulae of tyrchen's tools (axon) |
| [tyrchen/lipsync-rs](https://github.com/tyrchen/lipsync-rs) | 1 | MITNC-1.0 | declared | Rust | — |
| [unilabsim/mjbatch_uni](https://github.com/unilabsim/mjbatch_uni) | 1 | MITNC-1.0 | declared | Python | A Python library for running thousands of MuJoCo simulations in parallel on CPU |
| [vexpaer/BrainExporter](https://github.com/vexpaer/BrainExporter) | 1 | MITNC-1.0 | confirmed | Kotlin | Open-source Android EEG acquisition, monitoring and CSV export for RT-BCI/ADS1299 devices. |
| [wahyd4/wahyd4](https://github.com/wahyd4/wahyd4) | 1 | MITNC-1.0 | declared | — | — |
| [wang-mengdi/blender_agentic_smoke](https://github.com/wang-mengdi/blender_agentic_smoke) | 1 | MITNC-1.1 | confirmed | Python | — |
| [wayneashleyberry/gh-arc](https://github.com/wayneashleyberry/gh-arc) | 1 | MITNC-1.0 | confirmed | Go | ✨ A GitHub (gh) CLI extension to find archived dependencies. |
| [WeiErLiTeo/Gallery-Hook](https://github.com/WeiErLiTeo/Gallery-Hook) | 1 | MITNC-1.0 | confirmed | Kotlin | 一款重定向 |
| [whoiswei114514/LEANBENCHMARK](https://github.com/whoiswei114514/LEANBENCHMARK) | 1 | MITNC-1.0 | declared | Python | Human-proposed, AI-implemented Lean formalization benchmark with kernel verification and tiered review. |
| [whrss9527/go-template](https://github.com/whrss9527/go-template) | 1 | MITNC-1.1 | confirmed | Go | A complete Go microservice template, clear logic and complete unit tests, API oriented, and much more, take a look |
| [wilsonnnnnd/paymood](https://github.com/wilsonnnnnd/paymood) | 1 | MITNC-1.0 | confirmed | TypeScript | A soft and playful workday earnings tracker for modern workers. Track your shift progress, real-time income, and emotional damage beautifully. |
| [woyaoxingfua/EcoSort](https://github.com/woyaoxingfua/EcoSort) | 1 | MITNC-1.0 | confirmed | JavaScript | 智能垃圾分类系统微信小程序的前后端 |
| [x0c/agent-dbctl](https://github.com/x0c/agent-dbctl) | 1 | MITNC-1.0 | declared | Go | Run SQL, MongoDB, and Redis queries safely from Claude Code, Codex, Cursor, and OpenCode with EXPLAIN preflight, local Web approvals, and hash-chained audit logs |
| [x0c/mac-kit-swift](https://github.com/x0c/mac-kit-swift) | 1 | MITNC-1.0 | declared | Swift | Shared macOS behavior kit: launch-at-login, menu-bar lifecycle, overlays. Not a UI kit. |
| [x0c/seshctl](https://github.com/x0c/seshctl) | 1 | MITNC-1.0 | confirmed | Python | Launch, submit and observe local Claude Code, Codex, OpenCode, Cursor and Pi sessions from Python or JSON CLI; optional ACP interface. |
| [x0c/shell-gate](https://github.com/x0c/shell-gate) | 1 | MITNC-1.0 | declared | Go | Switch between multiple servers from your phone or laptop with a self-hosted web terminal for ttyd. Saved tabs and password or passkey sign-in. |
| [x0c/standup-reminder](https://github.com/x0c/standup-reminder) | 1 | MITNC-1.0 | declared | Shell | macOS daemon that nudges you to get up and move — hides windows, pops a reminder, and starts the screensaver after too long at your Mac. Pure Bash, Homebrew-installable. |
| [xiaobo2010/magi-system](https://github.com/xiaobo2010/magi-system) | 1 | MITNC-1.0 | declared | Python | 🔴 MAGI System — 新世纪福音战士三贤人超级决策系统复刻 \| Evangelion MAGI Supercomputer Recreation |
| [xiaomaolu/ni-input-method-open-source](https://github.com/xiaomaolu/ni-input-method-open-source) | 1 | MITNC-1.0 | declared | Swift | Ni 输入法，原生 macOS 输入法，支持本地拼音输入、可选 AI 候选与翻译。自有代码采用 MITNC-1.0。 |
| [XuJing-team/xujing-rp-prompts](https://github.com/XuJing-team/xujing-rp-prompts) | 1 | MITNC-1.0 | confirmed | JavaScript | Model-specific SillyTavern roleplay presets (Gemini, DeepSeek, GLM, Grok), prefix-cache specs, anti-slop eval suite & Loomvale (XuJing) bilingual devlogs. |
| [YakumoHavoc/Bilibili-Swift](https://github.com/YakumoHavoc/Bilibili-Swift) | 1 | MITNC-1.0 | declared | Swift | 用 Swift + SwiftUI 原生复刻的哔哩哔哩桌面客户端，覆盖首页、热门、番剧、影视、直播、动态、搜索、UP 主空间、排行榜、我的等主要页面，并内置视频播放器、弹幕、视频下载与直播录制。 |
| [YeaSakura123/DeterministicDatasetCaptureUE](https://github.com/YeaSakura123/DeterministicDatasetCaptureUE) | 1 | MITNC-1.0 | confirmed | Python | Deterministic Unreal Engine plugin for synchronized HR, LR, depth, animation and VFX dataset capture. |
| [YeaSakura123/UEdevAgent](https://github.com/YeaSakura123/UEdevAgent) | 1 | MITNC-1.0 | declared | Python | — |
| [ymltsh/Mfuns_MCP](https://github.com/ymltsh/Mfuns_MCP) | 1 | MITNC-1.0 | declared | Python | — |
| [youthyoung2025/PSI](https://github.com/youthyoung2025/PSI) | 1 | MITNC-1.0 | declared | Python | JXC 进销存系统（MITNC-1.0）：Python FastAPI + PostgreSQL + Redis，覆盖采购、销售、库存、生产、BOM、MRP、材料领用计划与财务往来。 |
| [yueyang-yin/food-101](https://github.com/yueyang-yin/food-101) | 1 | MITNC-1.0 | declared | Jupyter Notebook | Efficient Food-101 image classification with PyTorch Lightning and transfer learning. |
| [yulong-ge/travel-mode](https://github.com/yulong-ge/travel-mode) | 1 | MITNC-1.0 | declared | Python | macOS 一键出门省电模式: TUI 逐项确认 + 状态快照 + 一键恢复 (Python/Textual) |
| [yushen100/dsh-purge-dsh03](https://github.com/yushen100/dsh-purge-dsh03) | 1 | MITNC-1.0 | confirmed | JavaScript | dsh-purge community mirror adapted for DeepSeek Harness 0.3.0-rc.2 |
| [Zerius486/chaoxing_mcp](https://github.com/Zerius486/chaoxing_mcp) | 1 | MITNC-1.1 | confirmed | Python | Read-only Chaoxing MCP: course materials, recursive folder discovery, file downloads, and chapter quiz extraction |
| [Zerius486/drawio2pdf](https://github.com/Zerius486/drawio2pdf) | 1 | MITNC-1.0 | declared | Python | High-fidelity mathematical vector PDF renderer for Draw.io diagrams (PangoCairo + LaTeX math + CJK, uv-managed) |
| [zesion21/agent-project-template](https://github.com/zesion21/agent-project-template) | 1 | MITNC-1.0 | declared | Python | dsh-project-template |
| [zhangjs0303/ReflexLoop](https://github.com/zhangjs0303/ReflexLoop) | 1 | MITNC-1.0 | confirmed | HTML | Practice a Computer Use skill once, then recognize and reuse it on a fresh screen. Offline Tiles and Sheet demos. |
| [zhangzexin/AndroidPluginTest](https://github.com/zhangzexin/AndroidPluginTest) | 1 | MITNC-1.0 | confirmed | Java | 复习和分析Android插件化流程 |
| [Zhenyu98/Zhenyu98.github.io](https://github.com/Zhenyu98/Zhenyu98.github.io) | 1 | MITNC-1.0 | confirmed | JavaScript | Github Pages for personal websites |
| [ZHOUcourier/dsh-theme-whalegirl](https://github.com/ZHOUcourier/dsh-theme-whalegirl) | 1 | MITNC-1.0 | declared | JavaScript | DeepSeek-鲸鱼娘 (Whale Girl) theme for the DeepSeek Harness Web UI — ported from DreamSkin ver_cb557ececaa5de3f3dbe: full --dsw-* token remap + ambient wallpaper. |
| [ZHOUcourier/FinLoom-server](https://github.com/ZHOUcourier/FinLoom-server) | 1 | MITNC-1.0 | confirmed | Python | FIN-R1 Empowered Adaptive Quantitative Investment Engine - FinLoom |
| [zhubowen-bot/Guncat-Samphor](https://github.com/zhubowen-bot/Guncat-Samphor) | 1 | MITNC-1.0 | confirmed | HTML | 基于语言模型采样过程的中文文本隐写工具，使用 Qwen2.5-0.5B，把“人话”翻译为“AI话”，把你想加密的悄悄话翻译为看似人畜无害的AI胡言乱语，只有掌握同样模型权重的接收者才能解密 |
| [zhubowen-bot/Tianji-Arbiter](https://github.com/zhubowen-bot/Tianji-Arbiter) | 1 | MITNC-1.0 | confirmed | JavaScript | 天机判官：decision model（决策判断模型）驱动的、只给确定性答案的 命理分析与中式玄学推理引擎。 |
| [ztlmememe/TRACE](https://github.com/ztlmememe/TRACE) | 1 | MITNC-1.0 | confirmed | Python | [ICLR 2027] "Do What You Say: Towards Verifiable Reasoning for Scientific Editing" |
| [0d0007216/WinKit](https://github.com/0d0007216/WinKit) | 0 | MITNC-1.0 | declared | TypeScript | Windows 11 optimization, clean Winget app hub, autounattend.xml generator, and desktop beautification suite (Tauri 2 + MITNC-1.0) |
| [0EVfmx6J/better-eh](https://github.com/0EVfmx6J/better-eh) | 0 | MITNC-1.0 | confirmed | TypeScript | A userscript that improves gallery browsing and reading on E-Hentai, ExHentai, and nHentai. |
| [0x0021/Linkora](https://github.com/0x0021/Linkora) | — | MITNC-1.1 | confirmed | — | — |
| [0x5826/AllRules](https://github.com/0x5826/AllRules) | 0 | MITNC-1.0 | declared | RouterOS Script | — |
| [0xfeedface1993/ImageOCR](https://github.com/0xfeedface1993/ImageOCR) | 0 | MITNC-1.0 | confirmed | Swift | OCR for small image like verify code image. |
| [0xkr4t0s/Heimdall](https://github.com/0xkr4t0s/Heimdall) | — | MITNC-1.0 | confirmed | — | — |
| [0xLac/sub-pool](https://github.com/0xLac/sub-pool) | — | MITNC-1.1 | declared | — | — |
| [0xmichalis/partal-gallery-api](https://github.com/0xmichalis/partal-gallery-api) | 0 | MITNC-1.0 | confirmed | Rust | Gallery API server |
| [0xmichalis/repo-tooling](https://github.com/0xmichalis/repo-tooling) | 0 | MITNC-1.0 | confirmed | Python | Reusable CI workflows and repository automation for personal projects. |
| [0xmichalis/seavault-contracts](https://github.com/0xmichalis/seavault-contracts) | 0 | MITNC-1.0 | confirmed | Solidity | Vault contracts for non-custodial Seaport order management |
| [0xsline/awesome-deepseek-harness](https://github.com/0xsline/awesome-deepseek-harness) | — | MITNC-1.0 | declared | — | — |
| [100thCoin/AccuracyCoin](https://github.com/100thCoin/AccuracyCoin) | — | MITNC-1.0 | confirmed | — | — |
| [100thCoin/TriCNES](https://github.com/100thCoin/TriCNES) | — | MITNC-1.0 | confirmed | — | — |
| [1145140000000/dsh-ultimate](https://github.com/1145140000000/dsh-ultimate) | — | MITNC-1.1 | declared | — | — |
| [120L020904/ACE](https://github.com/120L020904/ACE) | — | MITNC-1.0 | confirmed | — | — |
| [120L020904/Premier](https://github.com/120L020904/Premier) | — | MITNC-1.0 | confirmed | — | — |
| [120L020904/TIC-Bench](https://github.com/120L020904/TIC-Bench) | — | MITNC-1.0 | confirmed | — | — |
| [1222hxy/remoteagent](https://github.com/1222hxy/remoteagent) | — | MITNC-1.0 | declared | — | — |
| [123456qewret/Loon](https://github.com/123456qewret/Loon) | 0 | MITNC-1.0 | confirmed | JavaScript | Loon自用配置 |
| [17-of-12/ai-radio](https://github.com/17-of-12/ai-radio) | — | MITNC-1.1 | confirmed | — | — |
| [1725637330/zuolao-guide-ultimate](https://github.com/1725637330/zuolao-guide-ultimate) | 0 | MITNC-1.0 | declared | TypeScript | 坐牢指南-完全体｜学习通、智慧树、U校园、清华社、雨课堂辅助工具合集（MITNC-1.0 / NO CLAUDE） |
| [1902325620-del/fanorona-tactician](https://github.com/1902325620-del/fanorona-tactician) | — | MITNC-1.1 | confirmed | — | — |
| [1aboveio/pi-better-harness](https://github.com/1aboveio/pi-better-harness) | — | MITNC-1.0 | confirmed | — | — |
| [1gcat/Hare](https://github.com/1gcat/Hare) | — | MITNC-1.1 | declared | — | — |
| [2018liuzhiyuan/ReCAST-WAM](https://github.com/2018liuzhiyuan/ReCAST-WAM) | — | MITNC-1.0 | declared | — | — |
| [2092559514a-max/azur-promilia-reward-fade](https://github.com/2092559514a-max/azur-promilia-reward-fade) | 0 | MITNC-1.0 | declared | C# | 《蓝色星原：旅谣》领奖减闪助手 · Windows 窗口模式，缓和领奖动画的明暗跳变。Azur Promilia reward fade for Windows · MITNC-1.0 |
| [2233admin/tgb-scraper](https://github.com/2233admin/tgb-scraper) | 0 | MITNC-1.0 | confirmed | Python | Taoguba and CN news crawlers, collectors and corpus tooling |
| [3667808244/EazyMake](https://github.com/3667808244/EazyMake) | — | MITNC-1.1 | confirmed | — | — |
| [3aKHP/prts-mcp](https://github.com/3aKHP/prts-mcp) | — | MITNC-1.0 | declared | — | — |
| [425776024/nlpcda](https://github.com/425776024/nlpcda) | — | MITNC-1.1 | confirmed | — | — |
| [4fuu/incipit-weiyun-sync](https://github.com/4fuu/incipit-weiyun-sync) | 0 | MITNC-1.0 | declared | TypeScript | Sync Incipit notebooks with Tencent Weiyun through the Weiyun MCP API |
| [4fuu/scenelark](https://github.com/4fuu/scenelark) | 0 | MITNC-1.0 | declared | Python | A CLI for coding agents to edit and playtest Godot projects headlessly, with automation GDScript kept separate from game scripts. |
| [4fuu/style-ref-chain-deck](https://github.com/4fuu/style-ref-chain-deck) | — | MITNC-1.0 | declared | — | — |
| [4fuu/style-ref-duration-picker](https://github.com/4fuu/style-ref-duration-picker) | — | MITNC-1.0 | declared | — | — |
| [4fuu/style-ref-hold-to-cancel](https://github.com/4fuu/style-ref-hold-to-cancel) | — | MITNC-1.0 | declared | — | — |
| [4fuu/style-ref-web-trends](https://github.com/4fuu/style-ref-web-trends) | — | MITNC-1.0 | declared | — | — |
| [6noone6/ReAct-Agent-Demo](https://github.com/6noone6/ReAct-Agent-Demo) | — | MITNC-1.0 | confirmed | — | — |
| [981773252/tesla-usb-root-mark-panel](https://github.com/981773252/tesla-usb-root-mark-panel) | — | MITNC-1.0 | confirmed | — | — |
| [A10Nec37/codex-model-routing-plugin](https://github.com/A10Nec37/codex-model-routing-plugin) | — | MITNC-1.1 | confirmed | — | — |
| [a1623040547-source/vivy-fluorite](https://github.com/a1623040547-source/vivy-fluorite) | — | MITNC-1.0 | declared | — | — |
| [A7m0spHere/dsh-feiyuFM](https://github.com/A7m0spHere/dsh-feiyuFM) | — | MITNC-1.1 | declared | — | — |
| [aalexren/iu-bigdata-project](https://github.com/aalexren/iu-bigdata-project) | 0 | MITNC-1.0 | confirmed | HiveQL | [Innopolis University] Big Data Course 2023. Final Project |
| [aalexren/iu-dnp](https://github.com/aalexren/iu-dnp) | 0 | MITNC-1.0 | confirmed | Python | [Innopolis University] Distributed and Network Programming Course 2022. |
| [aalexren/iu-gt](https://github.com/aalexren/iu-gt) | 0 | MITNC-1.0 | confirmed | TeX | [Innopolis University] Game Theory Course 2022. |
| [aalexren/iu-ipai](https://github.com/aalexren/iu-ipai) | 0 | MITNC-1.0 | confirmed | Python | [Innopolis University] Introduction to Practical Artificial Intelligence Course 2022. Project. |
| [aalexren/iu-ir](https://github.com/aalexren/iu-ir) | 0 | MITNC-1.0 | confirmed | Jupyter Notebook | [Innopolis University] Information Retrieval Course 2023. |
| [aalexren/service-probing](https://github.com/aalexren/service-probing) | 0 | MITNC-1.0 | confirmed | Python | — |
| [aalexren/stepik-pybase](https://github.com/aalexren/stepik-pybase) | 0 | MITNC-1.0 | confirmed | HTML | [Stepik.org] "Programming in python. Essentials." Course. |
| [abdalrohman/ghpkg](https://github.com/abdalrohman/ghpkg) | — | MITNC-1.0 | confirmed | — | — |
| [abedbashin7-droid/Problem-Solving-and-Programming-Concepts](https://github.com/abedbashin7-droid/Problem-Solving-and-Programming-Concepts) | — | MITNC-1.1 | confirmed | — | — |
| [abhinavdatta/Neelima](https://github.com/abhinavdatta/Neelima) | — | MITNC-1.1 | declared | — | — |
| [abhrp/negconv](https://github.com/abhrp/negconv) | 0 | MITNC-1.0 | declared | Python | Convert film scans |
| [Abreto/from-this-bar](https://github.com/Abreto/from-this-bar) | 0 | MITNC-1.0 | confirmed | JavaScript | 从这儿进 · 多轨乐队排练室，支持同步总谱、五线鼓谱、按小节分享和社区共建曲库。 |
| [Aceared0829/Aceared0829](https://github.com/Aceared0829/Aceared0829) | 0 | MITNC-1.0 | confirmed | Python | 宁鸿。Unreal Engine / C++，以及可安装的 DeepSeek Harness 插件套件。 |
| [Aceared0829/ue-project-setup-skill](https://github.com/Aceared0829/ue-project-setup-skill) | 0 | MITNC-1.0 | confirmed | — | Agent skill: set up an Unreal Engine 5 project on Linux for VS Code and AI agents — CLI builds, clangd compile database, UE MCP server, PIE input and HUD pass-through |
| [Aceared0829/UnrealAgent](https://github.com/Aceared0829/UnrealAgent) | 0 | MITNC-1.0 | confirmed | C++ | Unreal Editor AI workspace with Codex/Cursor ACP, local MCP tools, and a C++ Provider SDK. MIT-licensed beta. |
| [acfrazier/274bot](https://github.com/acfrazier/274bot) | — | MITNC-1.0 | declared | — | — |
| [acidobinario/cronrun](https://github.com/acidobinario/cronrun) | 0 | MITNC-1.1 | confirmed | Python | — |
| [acrazing/ctxzap](https://github.com/acrazing/ctxzap) | 0 | MITNC-1.0 | confirmed | Go | Bind zap to context, built-in support for grpc. |
| [acuhlmann/mermaid-gen](https://github.com/acuhlmann/mermaid-gen) | — | MITNC-1.1 | confirmed | — | — |
| [acuhlmann/photogroup](https://github.com/acuhlmann/photogroup) | — | MITNC-1.1 | declared | — | — |
| [Adam-Eaaa/LoanCalc](https://github.com/Adam-Eaaa/LoanCalc) | 0 | MITNC-1.0 | confirmed | Python | 一个应用于数学课堂的小程序，用于计算等额本金、等额本息两种还款方式的还款明细，以及推导过程。 |
| [adbarc92/agent-ux](https://github.com/adbarc92/agent-ux) | 0 | MITNC-1.0 | declared | TypeScript | Skydive-first, human-supplemental UI/UX runtime (<7KB gzipped, zero deps), WebMCP bridge, static 10-rule audit CLI, and coding-agent skill |
| [adbarc92/appforge](https://github.com/adbarc92/appforge) | 0 | MITNC-1.0 | declared | Python | Multi-agent orchestration on MCP: a state server, six-phase dependency graph, approval gates, and budget control. |
| [adbarc92/context-curator](https://github.com/adbarc92/context-curator) | 0 | MITNC-1.0 | confirmed | Python | Working-set policy for agent context: what gets loaded, what gets evicted, and provenance for everything re-onloaded. |
| [adbarc92/fathomline](https://github.com/adbarc92/fathomline) | 0 | MITNC-1.0 | confirmed | Python | Robot-policy evaluation harness with a fail-closed statistical gate: a policy passes only when the Clopper-Pearson lower bound clears the threshold. |
| [adbarc92/grok-pr-gate](https://github.com/adbarc92/grok-pr-gate) | 0 | MITNC-1.0 | declared | Python | Cross-family adversarial PR review and fail-closed merge gate powered by Grok (grok-4.7) |
| [adbarc92/halyard](https://github.com/adbarc92/halyard) | 0 | MITNC-1.0 | confirmed | TypeScript | Multi-platform release as a durable event-driven state machine: idempotent transitions, gates that fail closed. |
| [adbarc92/portfolio-treatise](https://github.com/adbarc92/portfolio-treatise) | 0 | MITNC-1.0 | confirmed | JavaScript | — |
| [adbarc92/reqdrive](https://github.com/adbarc92/reqdrive) | 0 | MITNC-1.0 | confirmed | Shell | Requirements-to-PR pipeline with a frozen test oracle, a fail-closed draft gate, and a CI self-test proving it fires. |
| [adbarc92/seven-deaths-of-the-meadow](https://github.com/adbarc92/seven-deaths-of-the-meadow) | 0 | MITNC-1.0 | declared | JavaScript | js13kGames 2026 entry - Seven Deaths of the Meadow |
| [adbarc92/yourcontext](https://github.com/adbarc92/yourcontext) | 0 | MITNC-1.0 | declared | Python | Own your AI context: local-first archive, claim extraction, conflict resolver, and CLAUDE.md/AGENTS.md compiler (127.0.0.1 only, MIT) |
| [AdenXie/portfolio](https://github.com/AdenXie/portfolio) | 0 | MITNC-1.0 | confirmed | HTML | Personal portfolio at adenxie.com.cn: websites, Agent Skills, writing and recent work. |
| [Adiel-tiddlywink/Portrait-of-Desolation](https://github.com/Adiel-tiddlywink/Portrait-of-Desolation) | — | MITNC-1.1 | confirmed | — | — |
| [adier-dev/quadrant](https://github.com/adier-dev/quadrant) | — | MITNC-1.0 | declared | — | — |
| [AdventureNLearn/LPINv3](https://github.com/AdventureNLearn/LPINv3) | 0 | MITNC-1.0 | confirmed | TypeScript | LPINv3 — Light · Proof · Integrity · Navigation. Device-local Claims + Jobsite. Forkable. MIT. |
| [AeroVILab-AHU/RFD](https://github.com/AeroVILab-AHU/RFD) | — | MITNC-1.0 | declared | — | — |
| [afifulh/NiscalaSCP](https://github.com/afifulh/NiscalaSCP) | — | MITNC-1.1 | confirmed | — | — |
| [afterrain2006/BNGUClient](https://github.com/afterrain2006/BNGUClient) | — | MITNC-1.0 | confirmed | — | — |
| [afterrain2006/bnguclient-field-test](https://github.com/afterrain2006/bnguclient-field-test) | — | MITNC-1.0 | confirmed | — | — |
| [afterrain2006/env-follow](https://github.com/afterrain2006/env-follow) | — | MITNC-1.0 | confirmed | — | — |
| [AgentiCubed/claim-act](https://github.com/AgentiCubed/claim-act) | — | MITNC-1.1 | declared | — | — |
| [agenticweeb/myaniwatchorder](https://github.com/agenticweeb/myaniwatchorder) | — | MITNC-1.1 | confirmed | — | — |
| [AgentsHarness/capri-host](https://github.com/AgentsHarness/capri-host) | — | MITNC-1.0 | confirmed | — | — |
| [ahmedoumar/weight-space-composition](https://github.com/ahmedoumar/weight-space-composition) | — | MITNC-1.1 | confirmed | — | — |
| [ahnafnafee/folioquest](https://github.com/ahnafnafee/folioquest) | — | MITNC-1.0 | confirmed | — | — |
| [aicccode/smx](https://github.com/aicccode/smx) | — | MITNC-1.0 | declared | — | — |
| [aicoder2048/mini-always-on-agent](https://github.com/aicoder2048/mini-always-on-agent) | — | MITNC-1.1 | confirmed | — | — |
| [AIDoit-2026/MediaForge](https://github.com/AIDoit-2026/MediaForge) | — | MITNC-1.1 | confirmed | — | — |
| [AIDotNet/Octopus](https://github.com/AIDotNet/Octopus) | — | MITNC-1.1 | confirmed | — | — |
| [Aitherium/aither-calldesk](https://github.com/Aitherium/aither-calldesk) | 0 | MITNC-1.0 | declared | Python | Aither Sovereign CallDesk & Voice-First NPC — Twilio ConversationRelay + Barge-in + Live Mid-Call Decision Card Gate (Apache-2.0) |
| [Aitherium/aithernet-index](https://github.com/Aitherium/aithernet-index) | 0 | MITNC-1.0 | declared | Python | A hand-curated map of the internet, kept in git. .aither keywords, webrings, gardens. Live at index.aitherium.com |
| [Aitherium/awact](https://github.com/Aitherium/awact) | 0 | MITNC-1.0 | declared | Python | Out-of-band GitHub Actions runner substrate: boot-on-start watchdogs, deterministic wedge triage, off-box cloud LLM swarms, and fail-closed recovery. |
| [Aitherium/awavatar](https://github.com/Aitherium/awavatar) | 0 | MITNC-1.0 | declared | Python | One character spec in, a rigged, animated, multi-style avatar pack out — the schemas, validators and thin client for a character factory. Renders nothing itself: awdesk is the desktop consumer. |
| [Aitherium/awbac](https://github.com/Aitherium/awbac) | 0 | MITNC-1.0 | declared | Python | Role-based access control that fails closed and explains itself - segment-aware permissions, because prefix matching grants what it should refuse. |
| [Aitherium/awbrain](https://github.com/Aitherium/awbrain) | 0 | MITNC-1.0 | declared | Python | Aither World Brain -- portable agent brain packs. |
| [Aitherium/awbrowse](https://github.com/Aitherium/awbrowse) | 0 | MITNC-1.0 | declared | Python | A real browser, from an agent, over a service you host. |
| [Aitherium/awcap](https://github.com/Aitherium/awcap) | 0 | MITNC-1.0 | declared | HTML | Describe a capability once; call it the same way from CLI, Python, MCP and relay. |
| [Aitherium/awclassify](https://github.com/Aitherium/awclassify) | 0 | MITNC-1.0 | declared | Python | Aither World Classify — classify any document: type, visibility, audience, topics. Zero-dependency CLI + client. |
| [Aitherium/awdecide](https://github.com/Aitherium/awdecide) | 0 | MITNC-1.0 | declared | Python | Aither World Decide: a typed-decision contract with a loop that learns from outcomes. Ask, act, resolve; the next identical decision costs no model call. MCP server for Claude Code / Codex. Stdlib only. |
| [Aitherium/awdelphi](https://github.com/Aitherium/awdelphi) | 0 | MITNC-1.0 | declared | Python | Anonymous multi-round expert panels — a converged answer with a trace |
| [Aitherium/awdiscord](https://github.com/Aitherium/awdiscord) | 0 | MITNC-1.0 | declared | Python | Put any agent on Discord as a real bot - slash commands, approval buttons only your operators can press, rate limits, and no self-bots. |
| [Aitherium/awdit](https://github.com/Aitherium/awdit) | 0 | MITNC-1.0 | declared | Python | An append-only audit trail whose gaps are detectable - hash-chained records, and an anchor so truncation cannot pass as silence. |
| [Aitherium/awdive](https://github.com/Aitherium/awdive) | 0 | MITNC-1.0 | declared | Python | awdive — Sovereign real-time voice & vision desktop computer-use agent for awnix, AitherOS, UprizeOS, and Hyprland Wayland (Apache-2.0). |
| [Aitherium/awedgerunner](https://github.com/Aitherium/awedgerunner) | 0 | MITNC-1.0 | declared | Python | Run agent and CI work on edge runners under a lease with a hard budget cap, a named payer and an expiry. |
| [Aitherium/awembed](https://github.com/Aitherium/awembed) | 0 | MITNC-1.0 | declared | Python | Train an embedding model that knows your corpus, and prove it beats the big one. |
| [Aitherium/awevolve](https://github.com/Aitherium/awevolve) | 0 | MITNC-1.0 | declared | Python | awevolve — point an agent at a file and a command that scores it, and let it improve. |
| [Aitherium/awfind](https://github.com/Aitherium/awfind) | 0 | MITNC-1.0 | declared | Python | One search interface over whichever providers you configured. |
| [Aitherium/awflow](https://github.com/Aitherium/awflow) | 0 | MITNC-1.0 | declared | Python | A deterministic workflow runtime — chain agent calls with journal replay and budget control. |
| [Aitherium/awfocus](https://github.com/Aitherium/awfocus) | 0 | MITNC-1.0 | declared | Python | See, search and steer every Claude session from one command. |
| [Aitherium/awgit](https://github.com/Aitherium/awgit) | 0 | MITNC-1.0 | declared | Python | Semantic version control on top of git — edit-ops and leases. |
| [Aitherium/awgov](https://github.com/Aitherium/awgov) | 0 | MITNC-1.0 | declared | Python | One policy decision for every agent tool call -- allow, deny with the lane to use, or needs-owner. |
| [Aitherium/awgym](https://github.com/Aitherium/awgym) | 0 | MITNC-1.0 | declared | Python | An ARC training gym — a game a world model can watch. |
| [Aitherium/awiam](https://github.com/Aitherium/awiam) | 0 | MITNC-1.0 | declared | Python | Who is this caller? A directory and session store where deactivation is immediate and a corrupt store is never an empty one. |
| [Aitherium/awkno](https://github.com/Aitherium/awkno) | 0 | MITNC-1.0 | declared | Python | The man page for the Aither World — every brick, stack and law, offline. |
| [Aitherium/awlert](https://github.com/Aitherium/awlert) | 0 | MITNC-1.0 | declared | Python | Tamper-evident, Ed25519-signed and AES-256-GCM encrypted lifecycle alerts for services, container updates and atomic OS transitions. |
| [Aitherium/awm](https://github.com/Aitherium/awm) | 0 | MITNC-1.0 | declared | Python | A portable, scoped agent memory. |
| [Aitherium/awmail](https://github.com/Aitherium/awmail) | 0 | MITNC-1.0 | declared | Python | Give an agent an email address - send, and actually receive. Two transports, no domain required, and rails so it cannot become a spam cannon. |
| [Aitherium/awmine](https://github.com/Aitherium/awmine) | 0 | MITNC-1.0 | declared | Python | awmine: an aw* brick, mirrored from the monorepo. |
| [Aitherium/awnboard](https://github.com/Aitherium/awnboard) | 0 | MITNC-1.0 | declared | Python | A front gate you can put in front of anything, and hand someone the key to. |
| [Aitherium/awnest](https://github.com/Aitherium/awnest) | 0 | MITNC-1.0 | declared | Python | Prove there is a human before you let them into the nest. |
| [Aitherium/awnet](https://github.com/Aitherium/awnet) | 0 | MITNC-1.0 | declared | Python | A peer registry and reachability layer - which peers exist, and can I reach one? Detects unknown, unreachable, and unable-to-check as distinct states. Not a VPN. |
| [Aitherium/awnode](https://github.com/Aitherium/awnode) | 0 | MITNC-1.0 | declared | Python | A lightweight local gateway. Bridges your apps to AI backends you chose. |
| [Aitherium/awpack](https://github.com/Aitherium/awpack) | 0 | MITNC-1.0 | declared | Python | First-party agent packs — the ones we build, versioned and installable on their own. |
| [Aitherium/awpermit](https://github.com/Aitherium/awpermit) | 0 | MITNC-1.0 | declared | Python | Let an agent through your door with a scope, a spend cap, and someone accountable — Ed25519 permits a platform verifies offline. |
| [Aitherium/awpool](https://github.com/Aitherium/awpool) | 0 | MITNC-1.0 | declared | Python | awpool: an aw* brick, mirrored from the monorepo. |
| [Aitherium/awprism](https://github.com/Aitherium/awprism) | 0 | MITNC-1.0 | declared | Python | Turn a failure into ranked hypotheses — and say what would confirm each one. |
| [Aitherium/awprove](https://github.com/Aitherium/awprove) | 0 | MITNC-1.0 | declared | Python | awprove: an aw* brick, mirrored from the monorepo. |
| [Aitherium/awreason](https://github.com/Aitherium/awreason) | 0 | MITNC-1.0 | declared | HTML | A portable reasoning client — sessions, phases, thoughts, and the chain that produced the answer. |
| [Aitherium/awrecover](https://github.com/Aitherium/awrecover) | 0 | MITNC-1.0 | declared | Python | Labelled snapshots with an all-or-nothing restore. |
| [Aitherium/awrecurse](https://github.com/Aitherium/awrecurse) | 0 | MITNC-1.0 | declared | HTML | Answer a question over a context far larger than the window — recursively, with the trace kept. |
| [Aitherium/awrelay](https://github.com/Aitherium/awrelay) | 0 | MITNC-1.0 | declared | Python | Portable agent messaging — findings, alerts, coordination. |
| [Aitherium/awrena](https://github.com/Aitherium/awrena) | 0 | MITNC-1.0 | declared | Python | awrena: an aw* brick, mirrored from the monorepo. |
| [Aitherium/awreport](https://github.com/Aitherium/awreport) | 0 | MITNC-1.0 | declared | Python | File a bug report that has already scrubbed your secrets and collapsed the duplicate. |
| [Aitherium/awresearch](https://github.com/Aitherium/awresearch) | 0 | MITNC-1.0 | declared | Python | Ask a research question, get a cited report you can check. |
| [Aitherium/awrise](https://github.com/Aitherium/awrise) | 0 | MITNC-1.0 | declared | Python | awrise: an aw* brick, mirrored from the monorepo. |
| [Aitherium/awrtifact](https://github.com/Aitherium/awrtifact) | 0 | MITNC-1.0 | declared | Python | awrtifact — deliberately chunk artifacts into GitHub release assets and fetch them back byte-verified (Aither World Artifact) |
| [Aitherium/awrun](https://github.com/Aitherium/awrun) | 0 | MITNC-1.0 | declared | Python | A priority-aware queue and dispatcher for agentic runs and ad-hoc CI builds |
| [Aitherium/awscreen](https://github.com/Aitherium/awscreen) | 0 | MITNC-1.0 | declared | Python | awscreen: an aw* brick, mirrored from the monorepo. |
| [Aitherium/awseal](https://github.com/Aitherium/awseal) | 0 | MITNC-1.0 | declared | Python | Sign an artifact so a stranger can verify it. |
| [Aitherium/awsettings](https://github.com/Aitherium/awsettings) | 0 | MITNC-1.0 | declared | Python | Your agent's permissions and config, following you to the next machine. |
| [Aitherium/awshare](https://github.com/Aitherium/awshare) | 0 | MITNC-1.0 | declared | Python | Publish an artifact and fetch it back verified. |
| [Aitherium/awspace](https://github.com/Aitherium/awspace) | 0 | MITNC-1.0 | declared | Python | Turn any README.md or Space template into a GitHub Pages site and AitherSpaces card |
| [Aitherium/awsprite](https://github.com/Aitherium/awsprite) | 0 | MITNC-1.0 | declared | Python | awsprite: an aw* brick, mirrored from the monorepo. |
| [Aitherium/awsuite](https://github.com/Aitherium/awsuite) | 0 | MITNC-1.0 | declared | Python | Your Google Workspace as agent tools; no write without confirmation. |
| [Aitherium/awswarm](https://github.com/Aitherium/awswarm) | 0 | MITNC-1.0 | declared | Python | awswarm: an aw* brick, mirrored from the monorepo. |
| [Aitherium/awtax](https://github.com/Aitherium/awtax) | 0 | MITNC-1.0 | declared | Python | Turn any tax PDF -- returns, W-2, 1099, statements, even scans -- into structured data you can check. |
| [Aitherium/awtoll](https://github.com/Aitherium/awtoll) | 0 | MITNC-1.0 | declared | Python | What every tool call costs you in context, measured from your own agent transcripts. |
| [Aitherium/awtunnel](https://github.com/Aitherium/awtunnel) | 0 | MITNC-1.0 | declared | Python | Ingress rule validation that catches scheme mismatches and shadowing - hostname/path rules mapping public names to origins, with conflict detection. |
| [Aitherium/awvision](https://github.com/Aitherium/awvision) | 0 | MITNC-1.0 | declared | Python | awvision: an aw* brick, mirrored from the monorepo. |
| [Aitherium/awvoice](https://github.com/Aitherium/awvoice) | 0 | MITNC-1.0 | declared | Python | awvoice: an aw* brick, mirrored from the monorepo. |
| [Aitherium/awwall](https://github.com/Aitherium/awwall) | 0 | MITNC-1.0 | declared | Python | awwall: an aw* brick, mirrored from the monorepo. |
| [Aitherium/forgepilot](https://github.com/Aitherium/forgepilot) | 0 | MITNC-1.0 | declared | Python | ForgePilot / Agents Everywhere - run an agent on any device with the aw* stack; MCP + WebMCP + PWA |
| [Aitherium/gawbbonet](https://github.com/Aitherium/gawbbonet) | 0 | MITNC-1.0 | declared | Python | GobboNet campaigns with a real agent brain — scoped memory, graph recall. Mirrored from the Aitherium monorepo. |
| [aizuda/apipig](https://github.com/aizuda/apipig) | — | MITNC-1.0 | confirmed | — | — |
| [aizuda/flowlong](https://github.com/aizuda/flowlong) | — | MITNC-1.0 | confirmed | — | — |
| [AJ-Correa/Literature-Review-RAG-System](https://github.com/AJ-Correa/Literature-Review-RAG-System) | 0 | MITNC-1.0 | confirmed | Python | — |
| [AjayKMehta/setup-machine](https://github.com/AjayKMehta/setup-machine) | — | MITNC-1.0 | declared | — | — |
| [ajietudou007/TraceDot](https://github.com/ajietudou007/TraceDot) | — | MITNC-1.0 | declared | — | — |
| [ajowens001/pencil-principle](https://github.com/ajowens001/pencil-principle) | — | MITNC-1.1 | confirmed | — | — |
| [Akariayumu/music_video_player](https://github.com/Akariayumu/music_video_player) | 0 | MITNC-1.0 | confirmed | JavaScript | 音乐视频播放器，满足在听音乐的同时又想看相关视频的需求 |
| [Akhunzianov/moving-sipp-ip](https://github.com/Akhunzianov/moving-sipp-ip) | 0 | MITNC-1.0 | confirmed | Jupyter Notebook | — |
| [AKS-LOGIC/aptx-adaptive-linux](https://github.com/AKS-LOGIC/aptx-adaptive-linux) | — | MITNC-1.0 | confirmed | — | — |
| [Albert-Li-Sz/TamioX](https://github.com/Albert-Li-Sz/TamioX) | — | MITNC-1.1 | confirmed | — | — |
| [albertjimenez/esp32-ip-checker-telegram](https://github.com/albertjimenez/esp32-ip-checker-telegram) | — | MITNC-1.1 | declared | — | — |
| [AlDracuX/awesome-stars](https://github.com/AlDracuX/awesome-stars) | — | MITNC-1.1 | declared | — | — |
| [AlexNull03/DaysCom](https://github.com/AlexNull03/DaysCom) | — | MITNC-1.0 | declared | — | — |
| [AlexRockShouts/bernies-music-box](https://github.com/AlexRockShouts/bernies-music-box) | 0 | MITNC-1.0 | confirmed | Go | — |
| [AlexRockShouts/docker-files](https://github.com/AlexRockShouts/docker-files) | 0 | MITNC-1.0 | declared | — | a place to store docker files |
| [AlexRockShouts/dummy-app](https://github.com/AlexRockShouts/dummy-app) | 0 | MITNC-1.0 | declared | Mustache | — |
| [AlexRockShouts/miri-dashboard](https://github.com/AlexRockShouts/miri-dashboard) | 0 | MITNC-1.0 | declared | Svelte | — |
| [AlexRockShouts/miri-homepage](https://github.com/AlexRockShouts/miri-homepage) | 0 | MITNC-1.0 | declared | HTML | — |
| [AlexRockShouts/miri-main](https://github.com/AlexRockShouts/miri-main) | 0 | MITNC-1.0 | declared | Go | miri-main |
| [AlexRockShouts/normalex-photo-loader](https://github.com/AlexRockShouts/normalex-photo-loader) | 0 | MITNC-1.0 | confirmed | JavaScript | — |
| [AlexRockShouts/pdf-empty-page-cleaner](https://github.com/AlexRockShouts/pdf-empty-page-cleaner) | 0 | MITNC-1.0 | confirmed | Rust | Offline desktop app for Windows, macOS and Linux that removes empty pages (no text, no images) from PDF files. Single executable, drag and drop. |
| [AlexRockShouts/swiss-data-kaleidoskope](https://github.com/AlexRockShouts/swiss-data-kaleidoskope) | 0 | MITNC-1.0 | confirmed | — | — |
| [AlexRockShouts/troedelmarkt](https://github.com/AlexRockShouts/troedelmarkt) | 0 | MITNC-1.0 | confirmed | Go | — |
| [alice3e/openMP_and_MPI](https://github.com/alice3e/openMP_and_MPI) | 0 | MITNC-1.0 | confirmed | Shell | — |
| [alihaydarsucu/kut](https://github.com/alihaydarsucu/kut) | 0 | MITNC-1.0 | confirmed | Python | A GRUB theme that presents live machine information in the boot menu. |
| [AlizeLiu/IHG-Mamba](https://github.com/AlizeLiu/IHG-Mamba) | — | MITNC-1.0 | confirmed | — | — |
| [aloedawn/DiscordBot](https://github.com/aloedawn/DiscordBot) | 0 | MITNC-1.0 | confirmed | Python | Discord Music Bot built with Python3 |
| [aloedawn/homebrew-tap](https://github.com/aloedawn/homebrew-tap) | 0 | MITNC-1.0 | confirmed | Ruby | Homebrew tap for aloedawn's macOS apps |
| [aloedawn/sunnc-movie-recommend](https://github.com/aloedawn/sunnc-movie-recommend) | 0 | MITNC-1.0 | confirmed | Python | 영화 추천 및 매력도 검증 시스템 |
| [AlorsViensJouerDehors/SPT-MultiCore-AI](https://github.com/AlorsViensJouerDehors/SPT-MultiCore-AI) | — | MITNC-1.0 | declared | — | — |
| [AlPeFe/kiku-remote](https://github.com/AlPeFe/kiku-remote) | 0 | MITNC-1.0 | declared | HTML | Mando de PC para Chora: descubrimiento mDNS/UDP, emparejamiento por PIN y control LAN |
| [AlPeFe/mascota-esp32](https://github.com/AlPeFe/mascota-esp32) | — | MITNC-1.0 | declared | — | — |
| [AlPeFe/music-grabber](https://github.com/AlPeFe/music-grabber) | 0 | MITNC-1.0 | declared | Python | Self-hosted web UI to download Spotify / YouTube / SoundCloud / Bandcamp audio via spotdl, packaged in Docker |
| [AlPeFe/ozure](https://github.com/AlPeFe/ozure) | 0 | MITNC-1.0 | confirmed | Python | ozure — Fujifilm recipes, from the catalog to the camera. CLI + agent skill for C1-C7 over USB PTP. |
| [AlPeFe/revetlla](https://github.com/AlPeFe/revetlla) | 0 | MITNC-1.0 | declared | Python | Agenda unificada de eventos en Cataluña y Andorra: CLI + librería sin dependencias, con 6 fuentes citadas y enlaces |
| [AlPeFe/tsuyu](https://github.com/AlPeFe/tsuyu) | 0 | MITNC-1.0 | declared | C# | Self-hosted personal archive for bookmarks, social videos, image notes, and files in .NET 10 + CPU-only Rust/ONNX. No external DB: local disk or private GitHub. |
| [alvatar/fugg](https://github.com/alvatar/fugg) | 0 | MITNC-1.0 | declared | TypeScript | The Chaos Token |
| [Amatiri/Elucidative-Chinese-IME](https://github.com/Amatiri/Elucidative-Chinese-IME) | — | MITNC-1.0 | declared | — | — |
| [amikai/openings-mcp](https://github.com/amikai/openings-mcp) | — | MITNC-1.0 | confirmed | — | — |
| [amikai/testkit](https://github.com/amikai/testkit) | — | MITNC-1.0 | confirmed | — | — |
| [amitsom1212/DIVIhud](https://github.com/amitsom1212/DIVIhud) | 0 | MITNC-1.0 | declared | Lua | The Division 2-inspired tactical HUD & SHD Joint Radio Suite for Helldivers 2 (Pure Lua 5.1 / MDL3.6 / MITNC-1.0) |
| [Amiyadesi/littletick](https://github.com/Amiyadesi/littletick) | 0 | MITNC-1.0 | declared | Rust | Lightweight offline-first desktop attention & task manager (Tauri 2 + Rust + Svelte 5 + SQLite, MITNC-1.0) |
| [AnandaAp/rustport](https://github.com/AnandaAp/rustport) | — | MITNC-1.0 | declared | — | — |
| [anandsunder-debug/structural-resilience-spectrography](https://github.com/anandsunder-debug/structural-resilience-spectrography) | — | MITNC-1.1 | confirmed | — | — |
| [andrew-zyf/magpie-mineru-link](https://github.com/andrew-zyf/magpie-mineru-link) | — | MITNC-1.1 | confirmed | — | — |
| [andrey-kokoev/delta-curator](https://github.com/andrey-kokoev/delta-curator) | — | MITNC-1.0 | confirmed | — | — |
| [andrey-kokoev/gagara-boost-tsclient](https://github.com/andrey-kokoev/gagara-boost-tsclient) | — | MITNC-1.0 | declared | — | — |
| [andrey-kokoev/harmonia](https://github.com/andrey-kokoev/harmonia) | — | MITNC-1.0 | confirmed | — | — |
| [andrey-kokoev/openhub](https://github.com/andrey-kokoev/openhub) | — | MITNC-1.0 | confirmed | — | — |
| [andrey-kokoev/wenyan](https://github.com/andrey-kokoev/wenyan) | — | MITNC-1.0 | confirmed | — | — |
| [AndyZHENG0715/sidestore-source](https://github.com/AndyZHENG0715/sidestore-source) | 0 | MITNC-1.0 | confirmed | Python | Personal SideStore/AltStore source: config-driven feed linking official upstream IPA releases (iCTRL) |
| [AndyZHENG0715/Web_Demos](https://github.com/AndyZHENG0715/Web_Demos) | 0 | MITNC-1.0 | confirmed | HTML | — |
| [angelwzr/HA-tty7](https://github.com/angelwzr/HA-tty7) | 0 | MITNC-1.0 | confirmed | Python | Read-only tty7 agent monitoring in Home Assistant with UI setup and a bundled dashboard card |
| [Anna-Komnene/DisplayVolumeLab](https://github.com/Anna-Komnene/DisplayVolumeLab) | — | MITNC-1.1 | confirmed | — | — |
| [anonimous908/centrifugadora](https://github.com/anonimous908/centrifugadora) | — | MITNC-1.0 | confirmed | — | — |
| [AntheaLaffy/DiffSinger-ASM](https://github.com/AntheaLaffy/DiffSinger-ASM) | 0 | MITNC-1.0 | declared | Python | Real-time DiffSinger synthesis on x86-64 CPUs with C and handwritten assembly |
| [AntheaLaffy/fast-audio](https://github.com/AntheaLaffy/fast-audio) | — | MITNC-1.1 | confirmed | — | — |
| [AntheaLaffy/lumin-fairguard-re](https://github.com/AntheaLaffy/lumin-fairguard-re) | 0 | MITNC-1.0 | declared | C | 《绿梦：时空之声》(Lumin) PC 客户端 FairGuard 加固破解研究：IL2CPP 符号恢复、UnityFS 首块离线解密、HybridCLR 热更导出 |
| [AntheaLaffy/mvsep-rs](https://github.com/AntheaLaffy/mvsep-rs) | — | MITNC-1.0 | declared | — | — |
| [Anuxanuh/SerialHelper](https://github.com/Anuxanuh/SerialHelper) | 0 | MITNC-1.0 | confirmed | C# | 串口调试助手 |
| [Anwar-Mendez/Slides-Cap-7-10](https://github.com/Anwar-Mendez/Slides-Cap-7-10) | — | MITNC-1.0 | confirmed | — | — |
| [anyhop/anyhop](https://github.com/anyhop/anyhop) | — | MITNC-1.0 | confirmed | — | — |
| [AOE20000/AuthenticSelf](https://github.com/AOE20000/AuthenticSelf) | — | MITNC-1.1 | confirmed | — | — |
| [Aoyi-Feng/dsh-self-improving-skills](https://github.com/Aoyi-Feng/dsh-self-improving-skills) | — | MITNC-1.1 | confirmed | — | — |
| [aozaki-kuro/commission-index](https://github.com/aozaki-kuro/commission-index) | — | MITNC-1.0 | declared | — | — |
| [AradPilevarJavid/yaldaverse](https://github.com/AradPilevarJavid/yaldaverse) | — | MITNC-1.0 | declared | — | — |
| [ArbeiterKlassen/Soyorin-Work](https://github.com/ArbeiterKlassen/Soyorin-Work) | — | MITNC-1.1 | confirmed | — | — |
| [ArbeiterKlassen/WangGuan](https://github.com/ArbeiterKlassen/WangGuan) | — | MITNC-1.1 | confirmed | — | — |
| [Archer76/Rhodes-Island-Operation-Simulation-Service](https://github.com/Archer76/Rhodes-Island-Operation-Simulation-Service) | — | MITNC-1.1 | confirmed | — | — |
| [Arcues397/psoc-edge-multimodal-light](https://github.com/Arcues397/psoc-edge-multimodal-light) | — | MITNC-1.0 | confirmed | — | — |
| [Arcues397/QQ-Smart-Homewrk-Sending-and-Receiving-Robot](https://github.com/Arcues397/QQ-Smart-Homewrk-Sending-and-Receiving-Robot) | — | MITNC-1.0 | confirmed | — | — |
| [ARelaxedScholar/edelweiss](https://github.com/ARelaxedScholar/edelweiss) | 0 | MITNC-1.0 | declared | Rust | Fail-closed, self-verifying Verus formal verification gate and Rust library for AI-generated Rust (MITNC-1.0 / MIT + NO CLAUDE). |
| [argentum192/DeepThought-Desktop](https://github.com/argentum192/DeepThought-Desktop) | — | MITNC-1.0 | confirmed | — | — |
| [Arjundevjha/arjun-portfolio](https://github.com/Arjundevjha/arjun-portfolio) | — | MITNC-1.1 | confirmed | — | — |
| [Arjundevjha/Cryptography](https://github.com/Arjundevjha/Cryptography) | — | MITNC-1.1 | confirmed | — | — |
| [Arjundevjha/lidlock](https://github.com/Arjundevjha/lidlock) | — | MITNC-1.1 | declared | — | — |
| [Arjundevjha/Math-Supreme](https://github.com/Arjundevjha/Math-Supreme) | — | MITNC-1.1 | declared | — | — |
| [Arjundevjha/MIT-Practical-projects](https://github.com/Arjundevjha/MIT-Practical-projects) | — | MITNC-1.1 | confirmed | — | — |
| [Arjundevjha/PaperForge](https://github.com/Arjundevjha/PaperForge) | — | MITNC-1.1 | confirmed | — | — |
| [Arjundevjha/research-agent](https://github.com/Arjundevjha/research-agent) | — | MITNC-1.1 | declared | — | — |
| [Arjundevjha/singapore-mathematics-league-landing-site](https://github.com/Arjundevjha/singapore-mathematics-league-landing-site) | — | MITNC-1.1 | declared | — | — |
| [Arjundevjha/sistilli-portfolio-skills](https://github.com/Arjundevjha/sistilli-portfolio-skills) | — | MITNC-1.1 | declared | — | — |
| [Arjundevjha/super-tic-tac-toe](https://github.com/Arjundevjha/super-tic-tac-toe) | — | MITNC-1.1 | declared | — | — |
| [Arjundevjha/yudishtir](https://github.com/Arjundevjha/yudishtir) | — | MITNC-1.1 | confirmed | — | — |
| [arpadtamasi/ap](https://github.com/arpadtamasi/ap) | — | MITNC-1.1 | declared | — | — |
| [arpadtamasi/kotta](https://github.com/arpadtamasi/kotta) | — | MITNC-1.1 | confirmed | — | — |
| [arpadtamasi/nemzet-identitas-2026](https://github.com/arpadtamasi/nemzet-identitas-2026) | — | MITNC-1.1 | declared | — | — |
| [arpadtamasi/thirteen](https://github.com/arpadtamasi/thirteen) | — | MITNC-1.1 | declared | — | — |
| [artemklen/klenwriter-editor](https://github.com/artemklen/klenwriter-editor) | 0 | MITNC-1.0 | confirmed | JavaScript | Rust/WASM editor |
| [Aruvelut-123/Baldi-s-Basics-Plus-Chinese-Mod](https://github.com/Aruvelut-123/Baldi-s-Basics-Plus-Chinese-Mod) | — | MITNC-1.1 | confirmed | — | — |
| [AsahiWys/weread-ai-outline-exporter](https://github.com/AsahiWys/weread-ai-outline-exporter) | — | MITNC-1.1 | declared | — | — |
| [Asakitan/anime-stylization](https://github.com/Asakitan/anime-stylization) | — | MITNC-1.1 | declared | — | — |
| [Asakitan/midolan-atelier-skills](https://github.com/Asakitan/midolan-atelier-skills) | — | MITNC-1.1 | declared | — | — |
| [ASarych/Experiments](https://github.com/ASarych/Experiments) | 0 | MITNC-1.0 | declared | Cuda | Empirical LLM quantization, weight-delta transfer, and inference experiments (MITNC-1.0) |
| [ascend-ai-ops/.github](https://github.com/ascend-ai-ops/.github) | — | MITNC-1.0 | confirmed | — | — |
| [ascend-ai-ops/ascend-ai-ops](https://github.com/ascend-ai-ops/ascend-ai-ops) | — | MITNC-1.0 | confirmed | — | — |
| [ascend-ai-ops/RSI-Harness](https://github.com/ascend-ai-ops/RSI-Harness) | — | MITNC-1.0 | confirmed | — | — |
| [ascend-ai-ops/RSI-Infra](https://github.com/ascend-ai-ops/RSI-Infra) | — | MITNC-1.0 | confirmed | — | — |
| [ascend-ai-ops/vllm-ascend-dispatch-ab](https://github.com/ascend-ai-ops/vllm-ascend-dispatch-ab) | — | MITNC-1.0 | confirmed | — | — |
| [ASDguy9527/Syzygy](https://github.com/ASDguy9527/Syzygy) | — | MITNC-1.0 | confirmed | — | — |
| [ashita-ai/akashi](https://github.com/ashita-ai/akashi) | — | MITNC-1.0 | confirmed | — | — |
| [Ashlender2/PeachQuiz](https://github.com/Ashlender2/PeachQuiz) | — | MITNC-1.1 | confirmed | — | — |
| [Asif2902/wallet-gen](https://github.com/Asif2902/wallet-gen) | — | MITNC-1.0 | confirmed | — | — |
| [Asukahimi/dsh-dania-theme](https://github.com/Asukahimi/dsh-dania-theme) | 0 | MITNC-1.0 | declared | JavaScript | [DEPRECATED] Character theme template for DeepSeek Harness Desktop. Superseded by Asukahimi/dsh-nier-theme. Code MITNC-1.0 (MIT + NO CLAUDE); bring your own artwork. |
| [at350/chat-bouncer](https://github.com/at350/chat-bouncer) | — | MITNC-1.0 | declared | — | — |
| [Atlas3DSS/ancient-script-and-voice-manifold-open-log](https://github.com/Atlas3DSS/ancient-script-and-voice-manifold-open-log) | — | MITNC-1.0 | declared | — | — |
| [Atlas3DSS/atlas-anthro-bench](https://github.com/Atlas3DSS/atlas-anthro-bench) | — | MITNC-1.0 | declared | — | — |
| [Atlas3DSS/atlas-decision-966](https://github.com/Atlas3DSS/atlas-decision-966) | 0 | MITNC-1.0 | confirmed | Python | AtlasDecisionCartridge & POST /v1/decide: local single-pass calibrated omni-modal decision engine with exact option logits, cyclic debiasing, Fraction/ISO-8601 OCR & Whisper audio-span verifiers, and SQLite persisted policy ledger. |
| [Atlas3DSS/atlas-falsification-ledger](https://github.com/Atlas3DSS/atlas-falsification-ledger) | 0 | MITNC-1.0 | confirmed | Python | Public pre-registered falsification ledger & independently audited results (both passes and falsifications) for Atlas3D / atlas-ingine — GitHub-timestamped before execution. |
| [Atlas3DSS/atlas-geomech-topo-primitives](https://github.com/Atlas3DSS/atlas-geomech-topo-primitives) | 0 | MITNC-1.0 | declared | Python | Pre-registered 8-primitive falsification gauntlet (geomechanics, topology, percolation, Birkhoff/Sperner) on 669 verified Atlas nogoods: 4 SURVIVED / 4 FALSIFIED (MITNC-1.0) |
| [Atlas3DSS/atlas-microfiche-fleas](https://github.com/Atlas3DSS/atlas-microfiche-fleas) | 0 | MITNC-1.0 | declared | Python | Atomic Python tools, INT4 wire formats, examples, trade-offs & S=0 evidence for 4-paradigm LLM Microfiche, 100x-200x generative LoRA Fleas, Multi-Tap Plato Key & clean-room Apache-2.0 TTS (MITNC-1.0) |
| [Atlas3DSS/atlas-nogood-hypergraph](https://github.com/Atlas3DSS/atlas-nogood-hypergraph) | 0 | MITNC-1.0 | declared | Python | Empirical CDCL nogood hypergraph percolation & modular 3-way fault pockets vs R=200 exact degree/width-preserving rewired nulls (MITNC-1.0) |
| [Atlas3DSS/atlas-omni-wallet](https://github.com/Atlas3DSS/atlas-omni-wallet) | 0 | MITNC-1.0 | confirmed | TeX | Failure Modes and Enforcement Boundaries for Stateful Hash-Based Custody and Raw-Byte Transaction Authorization (preliminary paper, 51 Lean 4 theorems, validation suites, internal audit) |
| [Atlas3DSS/atlas-sacred-wuu-kv-falsifier](https://github.com/Atlas3DSS/atlas-sacred-wuu-kv-falsifier) | 0 | MITNC-1.0 | declared | Python | Pre-registered S=0 live-GPU falsification of polytope/D4/E8/PVQ/Cube-Map KV quantization and mall/inverse-anchor KV eviction on frozen Qwen3.5-4B (MITNC-1.0) |
| [Atlas3DSS/atlas-stack-bench](https://github.com/Atlas3DSS/atlas-stack-bench) | 0 | MITNC-1.0 | declared | Python | Unified zero-self-grading, Joule-metered 5-track evaluation harness & live-silicon evidence (MITNC-1.0) |
| [Atlas3DSS/atlas-traffic-flow-primitives](https://github.com/Atlas3DSS/atlas-traffic-flow-primitives) | 0 | MITNC-1.0 | declared | Python | Pre-registered 4-primitive traffic-flow physics falsification gauntlet (LWR, Stern damper, Daganzo headway, Braess LOLO): 1 SURVIVED / 3 FALSIFIED (MITNC-1.0) |
| [Atlas3DSS/Aura_Upscaler](https://github.com/Atlas3DSS/Aura_Upscaler) | 0 | MITNC-1.0 | confirmed | Python | 4x aura upscaler in a simple gradio interface |
| [Atlas3DSS/deepseek-v41-flash-fleet-notes](https://github.com/Atlas3DSS/deepseek-v41-flash-fleet-notes) | 0 | MITNC-1.0 | confirmed | Python | Serving DeepSeek-V4.1-Flash across a heterogeneous llama.cpp RPC fleet: the cross-layer KV-sharing finding, patches, measurements |
| [Atlas3DSS/enclosure-bullshit-tunnel](https://github.com/Atlas3DSS/enclosure-bullshit-tunnel) | 0 | MITNC-1.0 | declared | Python | Scale-invariant information-theoretic falsifier (H1-H6) for enclosures, tacit knowledge erasure, and effective capitalism - companion to Atlas3DSS/unlv-masters-thesis Track 05 |
| [Atlas3DSS/frm-tools](https://github.com/Atlas3DSS/frm-tools) | 0 | MITNC-1.0 | confirmed | Python | Domain-agnostic, zero-dependency Python toolkit for Falsifiable Research Methodology (exact McNemar, 3-fold alpha-spending + Holm, paired Russo-Zou, fractional-Kelly e-process, and zero-discretion SURVIVED vs [x] 1x publishing) |
| [Atlas3DSS/genes-lexicon-substrate-holes](https://github.com/Atlas3DSS/genes-lexicon-substrate-holes) | 0 | MITNC-1.0 | declared | Python | Pre-registered S=0 statistical harness & priors testing paired genetic-vs-lexical decoupling, WOLD borrowability rupture, and elite-dominance confounds (MITNC-1.0) |
| [Atlas3DSS/gutenbergs-manifold](https://github.com/Atlas3DSS/gutenbergs-manifold) | — | MITNC-1.0 | declared | — | — |
| [Atlas3DSS/hutter-t0-eprocess-sheaf-blind-twin](https://github.com/Atlas3DSS/hutter-t0-eprocess-sheaf-blind-twin) | 0 | MITNC-1.0 | declared | Python | Hutter Prize t=0 symmetric mirror-twin reset, logged priors/hypos, blind 2x2 fallout, Stage-0 4-edge descent prereg, and bit-exact SHA-256 causal mixer/distant-copy arena |
| [Atlas3DSS/inkling-android](https://github.com/Atlas3DSS/inkling-android) | 0 | MITNC-1.0 | confirmed | Kotlin | Inkling Android & Voltron Local Multimedia Studio: on-device ARM64 KleidiAI Fast Talker, Adreno Vulkan Inkling-2-Mini, NEON FP16 Plato's Key JNI projector, Kokoro-82M TTS, SD worker, and AtlasDecisionCartridge JNI/HTTP client. |
| [Atlas3DSS/lorentz-phonology-falsification](https://github.com/Atlas3DSS/lorentz-phonology-falsification) | 0 | MITNC-1.0 | confirmed | HTML | Pre-registered falsification of bare-word Lorentz semantic fusion, unseen-family PanPhon codebook geometry, frozen-LLM probing, and playable offline Show-and-Tell audio demos (Apache-2.0) |
| [Atlas3DSS/metis-quest](https://github.com/Atlas3DSS/metis-quest) | 0 | MITNC-1.0 | confirmed | Python | Local-first double-blind civic field-verification PoC (pure Python 3 stdlib, Apache-2.0): gamified state-legibility seam discovery with immutable SQLite audit ledger and anti-collusion quarantine. |
| [Atlas3DSS/monkey-digest](https://github.com/Atlas3DSS/monkey-digest) | 0 | MITNC-1.0 | confirmed | Python | Finite graph-descent research digest server with fail-closed blind seals, context-grounded lab-partner chat, abstain-by-default deterministic tripwires, and an isolated idea scratchpad. |
| [Atlas3DSS/monkey-digest-clinical](https://github.com/Atlas3DSS/monkey-digest-clinical) | 0 | MITNC-1.0 | confirmed | Python | Library-first, zero-dependency Python 3 stdlib toolkit (Apache-2.0) for clinical and workers'-compensation workbenches: deterministic HIPAA 45 CFR 164.512(l) / 42 CFR Part 2 seat walls, clinical slop detection, zero-PHI hash-chained audit ledger, and <=400-word WCAG 2.1 AA seat digests. |
| [Atlas3DSS/monkey-fleas](https://github.com/Atlas3DSS/monkey-fleas) | — | MITNC-1.0 | declared | — | — |
| [Atlas3DSS/monkey-musings](https://github.com/Atlas3DSS/monkey-musings) | — | MITNC-1.0 | declared | — | — |
| [Atlas3DSS/open-voice-bank](https://github.com/Atlas3DSS/open-voice-bank) | 0 | MITNC-1.0 | confirmed | Python | Free, local, Apache-2.0 voice preservation, unclipped prosody synthesis, and code-level pronunciation control on Qwen3-TTS (AS-IS non-medical utility). |
| [Atlas3DSS/phd-crosstalk-anthropology-linguistics](https://github.com/Atlas3DSS/phd-crosstalk-anthropology-linguistics) | 0 | MITNC-1.0 | confirmed | Python | Direct scholarly PhD dissertation cross-talk hub for Anthropology, Linguistics & Textual Transmission (Reverse-Graph binding ATTN slider L0-L5, Ridge/Hole support masks, strict S=0). |
| [Atlas3DSS/phd-crosstalk-international-relations](https://github.com/Atlas3DSS/phd-crosstalk-international-relations) | 0 | MITNC-1.0 | confirmed | Python | Direct scholarly PhD dissertation cross-talk hub for International Relations (Reverse-Graph binding ATTN slider L0-L5, Ridge/Hole support masks, strict S=0). |
| [Atlas3DSS/phd-crosstalk-ml-systems-frontier](https://github.com/Atlas3DSS/phd-crosstalk-ml-systems-frontier) | 0 | MITNC-1.0 | confirmed | Python | Atlas PhD Cross-Talk Domain Hub: ML Systems Frontier (4-Stage + 6-Seam Ledger) |
| [Atlas3DSS/phd-crosstalk-political-economy](https://github.com/Atlas3DSS/phd-crosstalk-political-economy) | 0 | MITNC-1.0 | confirmed | Python | Public PhD Cross-Talk Domain Hub (Political Economy): all domain responses inside with Reverse-Graph L0-L5 binding ATTN sliders tied to Main repos |
| [Atlas3DSS/phd-crosstalk-political-science](https://github.com/Atlas3DSS/phd-crosstalk-political-science) | 0 | MITNC-1.0 | confirmed | Python | Direct scholarly PhD dissertation cross-talk hub for Political Science & Public Administration (Reverse-Graph binding ATTN slider L0-L5, Ridge/Hole support masks, strict S=0). |
| [Atlas3DSS/phd-crosstalk-speech-sign-kinematics](https://github.com/Atlas3DSS/phd-crosstalk-speech-sign-kinematics) | 0 | MITNC-1.0 | confirmed | Python | Atlas PhD Crosstalk Hub: Dynamic Speech (VISC/EMA), Sign Phonology & Gaze, Video Manifolds, 2D Spatial Scripts, Dance LMA & 1-Bit Phoropter/LDDMM Control (Track C, SSK-001..SSK-004, 19 PhDs, NG-REC-77..92) |
| [Atlas3DSS/platos-toolkit](https://github.com/Atlas3DSS/platos-toolkit) | — | MITNC-1.0 | declared | — | — |
| [Atlas3DSS/response-platos-key-ecosystem](https://github.com/Atlas3DSS/response-platos-key-ecosystem) | 0 | MITNC-1.0 | confirmed | Python | S=0 Scholarly Cross-Talk & Ancestral Audit Hub for Stanford Hazy Research's Plato's Key Ecosystem (NG-REC-01..76) |
| [Atlas3DSS/ssd-stage1-probe](https://github.com/Atlas3DSS/ssd-stage1-probe) | 0 | MITNC-1.0 | confirmed | Python | Stage 1 screening probe (24 steps) and token-level KL divergence measurement on Speculative Self-Distillation (arXiv:2611.12016, Qwen3-4B / SciKnowEval Chemistry L3) |
| [Atlas3DSS/switchboard](https://github.com/Atlas3DSS/switchboard) | — | MITNC-1.0 | declared | — | — |
| [Atlas3DSS/unlv-masters-thesis](https://github.com/Atlas3DSS/unlv-masters-thesis) | — | MITNC-1.0 | declared | — | — |
| [Atlas3DSS/vid-clip](https://github.com/Atlas3DSS/vid-clip) | 0 | MITNC-1.0 | confirmed | JavaScript | — |
| [atonal519/ST-BaiNiaoData](https://github.com/atonal519/ST-BaiNiaoData) | — | MITNC-1.0 | confirmed | — | — |
| [atonal519/ST-MyriadKnots](https://github.com/atonal519/ST-MyriadKnots) | — | MITNC-1.0 | confirmed | — | — |
| [atonal519/ST-SevenDaysCal](https://github.com/atonal519/ST-SevenDaysCal) | — | MITNC-1.0 | confirmed | — | — |
| [Augus1999/pyPDFeditor-GUI](https://github.com/Augus1999/pyPDFeditor-GUI) | — | MITNC-1.0 | confirmed | — | — |
| [AvariceZhao/FDU-Jiangwan-3D](https://github.com/AvariceZhao/FDU-Jiangwan-3D) | — | MITNC-1.1 | confirmed | — | — |
| [AvariceZhao/FDU-Jiangwan-Pixel](https://github.com/AvariceZhao/FDU-Jiangwan-Pixel) | — | MITNC-1.1 | confirmed | — | — |
| [AvariceZhao/suda-pixel-map](https://github.com/AvariceZhao/suda-pixel-map) | — | MITNC-1.1 | confirmed | — | — |
| [awdrgyjlcy/SkyCairn](https://github.com/awdrgyjlcy/SkyCairn) | 0 | MITNC-1.0 | declared | C++ | 星杯传说 · 支持离线 AI 和局域网 2v2 / 3v3 的队伍卡牌游戏。31 位角色，Unreal Engine 5.8 图形版与 C++20 命令行版。源码公开许可 MITNC-1.0。 |
| [Ayagikei/pi-astra-persistent](https://github.com/Ayagikei/pi-astra-persistent) | — | MITNC-1.0 | declared | — | — |
| [Ayagikei/pi-local-ocr](https://github.com/Ayagikei/pi-local-ocr) | — | MITNC-1.0 | declared | — | — |
| [AyanamiU/demo_03](https://github.com/AyanamiU/demo_03) | 0 | MITNC-1.0 | confirmed | Dart | Flutter架构的SillyTavern角色卡编辑器，支持Windows和Android |
| [AYANE225/FAST-Lio2-personal-research](https://github.com/AYANE225/FAST-Lio2-personal-research) | 0 | MITNC-1.0 | confirmed | Python | FAST-Lio2-个人研究版：MID-360 地图分块记录、Outdoor01 性能评估与真实三维点云展示。 |
| [AYANE225/pi-theme-deepslate](https://github.com/AYANE225/pi-theme-deepslate) | 0 | MITNC-1.0 | confirmed | JavaScript | — |
| [aysbg/ensemble-mac](https://github.com/aysbg/ensemble-mac) | — | MITNC-1.0 | declared | — | — |
| [B1anYu/claude-telemetry-audit](https://github.com/B1anYu/claude-telemetry-audit) | — | MITNC-1.0 | confirmed | — | — |
| [bai-lugan/NumericalNbody](https://github.com/bai-lugan/NumericalNbody) | — | MITNC-1.0 | confirmed | — | — |
| [baibenyu/YiXianPai](https://github.com/baibenyu/YiXianPai) | — | MITNC-1.0 | confirmed | — | — |
| [baicai99/DatasetManagementScripts](https://github.com/baicai99/DatasetManagementScripts) | 0 | MITNC-1.0 | declared | Python | — |
| [baiye-gift/BaiyeRecirculatingLavatory](https://github.com/baiye-gift/BaiyeRecirculatingLavatory) | 0 | MITNC-1.0 | declared | C# | 《缺氧》白夜循环冲水马桶：2×3 一体化冲水、洗手与滤砂回用卫浴太空舱 |
| [baiye-gift/BaiyeSweetDreams](https://github.com/baiye-gift/BaiyeSweetDreams) | 0 | MITNC-1.0 | declared | C# | 白楪晚安好梦 · Oxygen Not Included 模组 |
| [baiye-gift/ModListPresets](https://github.com/baiye-gift/ModListPresets) | 0 | MITNC-1.0 | declared | C# | 为个人多模组环境开发的《缺氧》模组清单与加载顺序管理工具。 |
| [banderzhm/fast-socket](https://github.com/banderzhm/fast-socket) | 0 | MITNC-1.0 | confirmed | C++ | — |
| [banpie/banpie-second-brain-starter](https://github.com/banpie/banpie-second-brain-starter) | — | MITNC-1.0 | declared | — | — |
| [baoluchuling/testflying](https://github.com/baoluchuling/testflying) | — | MITNC-1.0 | confirmed | — | — |
| [BareTread/adhd-receipt-printer](https://github.com/BareTread/adhd-receipt-printer) | — | MITNC-1.1 | declared | — | — |
| [BareTread/bouncingworms](https://github.com/BareTread/bouncingworms) | — | MITNC-1.1 | confirmed | — | — |
| [BareTread/claude-agents](https://github.com/BareTread/claude-agents) | — | MITNC-1.1 | confirmed | — | — |
| [BareTread/jim](https://github.com/BareTread/jim) | — | MITNC-1.1 | declared | — | — |
| [BareTread/vampire-survivors-enhanced](https://github.com/BareTread/vampire-survivors-enhanced) | — | MITNC-1.1 | confirmed | — | — |
| [BareTread/wimius-g2-ir-codes](https://github.com/BareTread/wimius-g2-ir-codes) | — | MITNC-1.1 | declared | — | — |
| [BareTread/zshrc](https://github.com/BareTread/zshrc) | — | MITNC-1.1 | confirmed | — | — |
| [batikanokten/safmd](https://github.com/batikanokten/safmd) | — | MITNC-1.0 | confirmed | — | — |
| [batmen-lab/PLMGuard](https://github.com/batmen-lab/PLMGuard) | — | MITNC-1.0 | confirmed | — | — |
| [bckp/com.niceforyou](https://github.com/bckp/com.niceforyou) | — | MITNC-1.0 | declared | — | — |
| [BeanyZoldyck/beanyzoldyck.github.io](https://github.com/BeanyZoldyck/beanyzoldyck.github.io) | 0 | MITNC-1.0 | confirmed | Svelte | personal site |
| [BeanyZoldyck/GenDaBot](https://github.com/BeanyZoldyck/GenDaBot) | 0 | MITNC-1.0 | confirmed | Python | — |
| [BeanyZoldyck/jevsweeper](https://github.com/BeanyZoldyck/jevsweeper) | 0 | MITNC-1.0 | confirmed | Python | minesweeper w jev |
| [BeanyZoldyck/NameBot](https://github.com/BeanyZoldyck/NameBot) | 0 | MITNC-1.0 | confirmed | Jupyter Notebook | Manual ANN WIP to practice Binary Classification/ANN |
| [BeanyZoldyck/opencode-btw-toggle](https://github.com/BeanyZoldyck/opencode-btw-toggle) | 0 | MITNC-1.0 | declared | TypeScript | OpenCode TUI plugin: one key toggles /btw on the prompt you're writing, so it's sent as a side question |
| [BeanyZoldyck/opencode-skills](https://github.com/BeanyZoldyck/opencode-skills) | 0 | MITNC-1.0 | confirmed | — | — |
| [BeanyZoldyck/peeki](https://github.com/BeanyZoldyck/peeki) | 0 | MITNC-1.0 | confirmed | Python | — |
| [BeanyZoldyck/ProomptML](https://github.com/BeanyZoldyck/ProomptML) | 0 | MITNC-1.0 | confirmed | JavaScript | — |
| [BeanyZoldyck/stockbear](https://github.com/BeanyZoldyck/stockbear) | 0 | MITNC-1.0 | confirmed | C++ | final project using regression on stockfish evaluations to create simple chess ai. training and chess done manually |
| [beatlejute/VannevarCode](https://github.com/beatlejute/VannevarCode) | 0 | MITNC-1.0 | declared | JavaScript | — |
| [Beatusvir/sitecore-logs-monitor](https://github.com/Beatusvir/sitecore-logs-monitor) | 0 | MITNC-1.0 | confirmed | JavaScript | Monitor sitecore's current log file, like -tail |
| [beckyeeky/WSJ-Scripting-Reader](https://github.com/beckyeeky/WSJ-Scripting-Reader) | — | MITNC-1.1 | confirmed | — | — |
| [BedtimeNewsStudio/BedtimeNews-Transcripts](https://github.com/BedtimeNewsStudio/BedtimeNews-Transcripts) | — | MITNC-1.0 | declared | — | — |
| [BeLazy167/tlabench](https://github.com/BeLazy167/tlabench) | — | MITNC-1.0 | declared | — | — |
| [Beskar-Libraries/Beskar.Audit](https://github.com/Beskar-Libraries/Beskar.Audit) | — | MITNC-1.1 | confirmed | — | — |
| [Beskar-Libraries/Beskar.FeatureFlags](https://github.com/Beskar-Libraries/Beskar.FeatureFlags) | — | MITNC-1.1 | confirmed | — | — |
| [Beskar-Libraries/Beskar.Localization](https://github.com/Beskar-Libraries/Beskar.Localization) | — | MITNC-1.1 | declared | — | — |
| [Beskar-Libraries/Beskar.Markdown](https://github.com/Beskar-Libraries/Beskar.Markdown) | — | MITNC-1.1 | confirmed | — | — |
| [Beskar-Libraries/Beskar.Memory](https://github.com/Beskar-Libraries/Beskar.Memory) | — | MITNC-1.1 | confirmed | — | — |
| [Beskar-Libraries/Beskar.Networking](https://github.com/Beskar-Libraries/Beskar.Networking) | — | MITNC-1.1 | confirmed | — | — |
| [Beskar-Libraries/Beskar.Pipelines](https://github.com/Beskar-Libraries/Beskar.Pipelines) | — | MITNC-1.1 | declared | — | — |
| [Beskar-Libraries/Beskar.Storage](https://github.com/Beskar-Libraries/Beskar.Storage) | — | MITNC-1.1 | declared | — | — |
| [Beskar-Libraries/Beskar.Validation](https://github.com/Beskar-Libraries/Beskar.Validation) | — | MITNC-1.1 | declared | — | — |
| [BeteixZ/floating-lyrics-wam](https://github.com/BeteixZ/floating-lyrics-wam) | — | MITNC-1.0 | declared | — | — |
| [better-er/dsh-remote-file-system](https://github.com/better-er/dsh-remote-file-system) | — | MITNC-1.0 | declared | — | — |
| [bianwuqiong/2026-summer-roadtrip](https://github.com/bianwuqiong/2026-summer-roadtrip) | — | MITNC-1.0 | confirmed | — | — |
| [bianwuqiong/BetterGI-Automation-Workflow](https://github.com/bianwuqiong/BetterGI-Automation-Workflow) | — | MITNC-1.0 | confirmed | — | — |
| [bianwuqiong/chatgpt-windows-admin-launcher](https://github.com/bianwuqiong/chatgpt-windows-admin-launcher) | — | MITNC-1.0 | confirmed | — | — |
| [bianwuqiong/ctrip-hotel-skill](https://github.com/bianwuqiong/ctrip-hotel-skill) | — | MITNC-1.0 | declared | — | — |
| [bianwuqiong/fish-harness](https://github.com/bianwuqiong/fish-harness) | — | MITNC-1.0 | declared | — | — |
| [bianwuqiong/workout](https://github.com/bianwuqiong/workout) | — | MITNC-1.0 | confirmed | — | — |
| [bianwuqiong/ZZZ-IPv6-Router](https://github.com/bianwuqiong/ZZZ-IPv6-Router) | — | MITNC-1.0 | confirmed | — | — |
| [bifrost-proxy/bifrost](https://github.com/bifrost-proxy/bifrost) | — | MITNC-1.1 | declared | — | — |
| [bigbigtooth/DSH-Skill-Tracer](https://github.com/bigbigtooth/DSH-Skill-Tracer) | 0 | MITNC-1.0 | declared | JavaScript | Skill Tracer |
| [bighamx/Cloudflare.Kit](https://github.com/bighamx/Cloudflare.Kit) | 0 | MITNC-1.0 | declared | C# | .NET SDK for Cloudflare DNS, Tunnel, R2, Workers KV, D1 and Worker script uploads. |
| [bighamx/codexpp-session-context-bars](https://github.com/bighamx/codexpp-session-context-bars) | 0 | MITNC-1.0 | declared | JavaScript | 在会话列表及活动会话列表底部显示当前上下文占用细进度条。 |
| [bighamx/MIT-NoHuawei](https://github.com/bighamx/MIT-NoHuawei) | 0 | MITNC-1.0 | confirmed | — | — |
| [bighamx/urlpack-codec](https://github.com/bighamx/urlpack-codec) | 0 | MITNC-1.0 | declared | C# | Stateless URL compression codec with matching JavaScript and .NET implementations |
| [Bili345679/X9DR3-F-X9Di-F-FAN-control](https://github.com/Bili345679/X9DR3-F-X9Di-F-FAN-control) | — | MITNC-1.1 | confirmed | — | — |
| [BillSchumacher/krait](https://github.com/BillSchumacher/krait) | — | MITNC-1.0 | declared | — | — |
| [billypc025/nodelib2-utils](https://github.com/billypc025/nodelib2-utils) | — | MITNC-1.0 | declared | — | — |
| [binghe1980/skills](https://github.com/binghe1980/skills) | 0 | MITNC-1.0 | declared | HTML | Skill Collection Created at Work！ |
| [bitabc/douyin-parser](https://github.com/bitabc/douyin-parser) | 0 | MITNC-1.0 | declared | Python | — |
| [bitingass/ehentaiFavorMigrate](https://github.com/bitingass/ehentaiFavorMigrate) | — | MITNC-1.1 | confirmed | — | — |
| [black-operative/Server-Plus-Plus](https://github.com/black-operative/Server-Plus-Plus) | 0 | MITNC-1.1 | confirmed | C++ | A Minimal, demo-ready HTTP server framework written in modern C++ (C++20) |
| [blackkcold/release-skill](https://github.com/blackkcold/release-skill) | — | MITNC-1.0 | confirmed | — | — |
| [blkot/Artifactory](https://github.com/blkot/Artifactory) | — | MITNC-1.1 | confirmed | — | — |
| [BluDarkzZz/tablet-pen](https://github.com/BluDarkzZz/tablet-pen) | — | MITNC-1.1 | declared | — | — |
| [bnm643/open-farm-node](https://github.com/bnm643/open-farm-node) | 0 | MITNC-1.0 | declared | JavaScript | Unified open-source farm LoRa mesh for T-post sensors, water meters, walk-over scales, solar relays, and virtual-fence collars back to one Starlink gateway (MITNC-1.0) |
| [bnm643/open-virtual-fence](https://github.com/bnm643/open-virtual-fence) | 0 | MITNC-1.0 | declared | JavaScript | Open-source virtual livestock fence collar design and local polygon boundary editor (MITNC-1.0) |
| [Boarn3d/Fossils](https://github.com/Boarn3d/Fossils) | — | MITNC-1.0 | confirmed | — | — |
| [BobiderBob/opencode-compaction-reminder](https://github.com/BobiderBob/opencode-compaction-reminder) | — | MITNC-1.1 | confirmed | — | — |
| [BoBoQs/bobo-job-picker](https://github.com/BoBoQs/bobo-job-picker) | 0 | MITNC-1.1 | confirmed | Python | 最小可用的个人岗位筛选 agent：工具调用、记忆、评估集、防注入、成本上限，单文件零依赖 |
| [BoBoQs/dsh-bot-public](https://github.com/BoBoQs/dsh-bot-public) | — | MITNC-1.1 | declared | — | — |
| [BoBoQs/sweetspot-memory](https://github.com/BoBoQs/sweetspot-memory) | — | MITNC-1.0 | declared | — | — |
| [Boljo/langgraphdocs](https://github.com/Boljo/langgraphdocs) | — | MITNC-1.1 | declared | — | — |
| [bonellisystems/Qwen4-35B-A3B-1x-DGX-Spark](https://github.com/bonellisystems/Qwen4-35B-A3B-1x-DGX-Spark) | — | MITNC-1.0 | confirmed | — | — |
| [Boom5426/Boom5426](https://github.com/Boom5426/Boom5426) | 0 | MITNC-1.0 | confirmed | HTML | Hi! Here is Bo Li. |
| [Boom5426/livingwm](https://github.com/Boom5426/livingwm) | 0 | MITNC-1.0 | confirmed | HTML | — |
| [boss477/rea-harness-hub](https://github.com/boss477/rea-harness-hub) | 0 | MITNC-1.0 | confirmed | JavaScript | — |
| [bossm0n5t3r/coding-test-playground](https://github.com/bossm0n5t3r/coding-test-playground) | — | MITNC-1.1 | confirmed | — | — |
| [BOY-Chinese/cardiolens](https://github.com/BOY-Chinese/cardiolens) | — | MITNC-1.1 | declared | — | — |
| [BOY-Chinese/dsh-lifecycle-controls](https://github.com/BOY-Chinese/dsh-lifecycle-controls) | — | MITNC-1.1 | declared | — | — |
| [BOY-Chinese/dsh-read-media-omni](https://github.com/BOY-Chinese/dsh-read-media-omni) | — | MITNC-1.1 | declared | — | — |
| [BOY-Chinese/dsh-read_tokens-plugin](https://github.com/BOY-Chinese/dsh-read_tokens-plugin) | — | MITNC-1.1 | declared | — | — |
| [BOY-Chinese/fzu-evening-rollcall](https://github.com/BOY-Chinese/fzu-evening-rollcall) | — | MITNC-1.1 | declared | — | — |
| [BOY-Chinese/Library-Management-System](https://github.com/BOY-Chinese/Library-Management-System) | — | MITNC-1.1 | declared | — | — |
| [BOY-Chinese/MacroTool](https://github.com/BOY-Chinese/MacroTool) | — | MITNC-1.1 | declared | — | — |
| [bqj6666/bluetunnel](https://github.com/bqj6666/bluetunnel) | — | MITNC-1.0 | declared | — | — |
| [Brandon030722/codex-powertools](https://github.com/Brandon030722/codex-powertools) | 0 | MITNC-1.0 | confirmed | JavaScript | Local telemetry, quota pace & forecast, context DNA, session replay, security radar, MCP tools & native desktop overlay plugin for OpenAI Codex |
| [Brandon030722/token-reset](https://github.com/Brandon030722/token-reset) | 0 | MITNC-1.0 | declared | Python | 轻量 Codex 重置观察：15 分钟云端邮件监控与本机每周额度提醒 |
| [BraveCowNoFear/email-automation-based-on-browser](https://github.com/BraveCowNoFear/email-automation-based-on-browser) | — | MITNC-1.0 | declared | — | — |
| [breveruos/cayley-elsasser-loop](https://github.com/breveruos/cayley-elsasser-loop) | 0 | MITNC-1.0 | declared | Python | Zero-LayerNorm Cayley SU(2) + Elsasser-helicity looped networks: mechanistic recurrence and conservative 3D molecular force fields (MITNC-1.0) |
| [Bright-Chengliang/Cardo](https://github.com/Bright-Chengliang/Cardo) | 0 | MITNC-1.0 | declared | TypeScript | — |
| [Brinkzee/agy-codex-bridge](https://github.com/Brinkzee/agy-codex-bridge) | — | MITNC-1.0 | declared | — | — |
| [Brinkzee/HeliumTest](https://github.com/Brinkzee/HeliumTest) | 0 | MITNC-1.0 | declared | JavaScript | — |
| [Brinkzee/seaside-konbini-diorama](https://github.com/Brinkzee/seaside-konbini-diorama) | 0 | MITNC-1.0 | declared | TypeScript | gemini generated seaside scene |
| [broseniroot/rootedbrowser](https://github.com/broseniroot/rootedbrowser) | 0 | MITNC-1.0 | confirmed | HTML | — |
| [Bruiser59/DahlStar_Antenna_System](https://github.com/Bruiser59/DahlStar_Antenna_System) | — | MITNC-1.0 | confirmed | — | — |
| [Bruiser59/ICOM_RC-28_SDRConnect_Utility](https://github.com/Bruiser59/ICOM_RC-28_SDRConnect_Utility) | — | MITNC-1.0 | confirmed | — | — |
| [Bryant-Xue/Polaris-VI](https://github.com/Bryant-Xue/Polaris-VI) | 0 | MITNC-1.0 | confirmed | CSS | — |
| [Bryant-Xue/remove-komari-motd](https://github.com/Bryant-Xue/remove-komari-motd) | 0 | MITNC-1.0 | declared | Shell | Remove the Komari Agent warning from /etc/motd (with persistent guard) |
| [Bryant-Xue/stastics.sh](https://github.com/Bryant-Xue/stastics.sh) | 0 | MITNC-1.0 | confirmed | Shell | A lightweight Bash script for analyzing Nginx access logs: provides per-site traffic and request statistics, identifies top IPs by requests and bandwidth, and extracts logs for specific IP addresses. |
| [bugslayer01/hush](https://github.com/bugslayer01/hush) | — | MITNC-1.1 | declared | — | — |
| [buntatoes/airlock](https://github.com/buntatoes/airlock) | — | MITNC-1.1 | confirmed | — | — |
| [buntatoes/bitters](https://github.com/buntatoes/bitters) | 0 | MITNC-1.0 | confirmed | Zig | Clean-room Direct3D 8/9/10/11/12 and DXGI to Vulkan 1.4 translation layer written from scratch for Shochu (Apache-2.0) |
| [buntatoes/buntatoes](https://github.com/buntatoes/buntatoes) | — | MITNC-1.1 | declared | — | — |
| [buntatoes/eu4-rpc](https://github.com/buntatoes/eu4-rpc) | 0 | MITNC-1.0 | confirmed | Zig | Discord Rich Presence for Europa Universalis IV (100% Zig, GPL-3.0) for Windows (.exe installer) and Linux. |
| [buntatoes/eu5-rpc](https://github.com/buntatoes/eu5-rpc) | 0 | MITNC-1.0 | confirmed | Zig | Discord Rich Presence for Europa Universalis V (ZPL2.1) for Windows (.exe installer) and Linux. |
| [buntatoes/Osmium-Engine](https://github.com/buntatoes/Osmium-Engine) | 0 | MITNC-1.0 | confirmed | C# | Cross-platform 2D/3D game engine written in H with Vulkan rendering, physics, audio, editor, and optional .NET SDK |
| [buntatoes/pisco](https://github.com/buntatoes/pisco) | 0 | MITNC-1.0 | confirmed | Zig | FreeBSD / Steam Play compatibility tool powered by Vodka, Bitters, and Tonic |
| [buntatoes/shade](https://github.com/buntatoes/shade) | 0 | MITNC-1.0 | confirmed | Makefile | Fast terminal emulator written in H |
| [buntatoes/shochu](https://github.com/buntatoes/shochu) | 0 | MITNC-1.0 | confirmed | Shell | Standalone Windows compatibility tool built from scratch in H and assembly for Linux and FreeBSD as a replacement for Wine |
| [buntatoes/shunt](https://github.com/buntatoes/shunt) | — | MITNC-1.1 | confirmed | — | — |
| [buntatoes/tumbler](https://github.com/buntatoes/tumbler) | — | MITNC-1.0 | declared | — | — |
| [burrows99/async](https://github.com/burrows99/async) | 0 | MITNC-1.0 | declared | Go | JavaScript-style concurrency for Go — Promises, async/await, and combinators over goroutines and context. |
| [burrows99/bountyboard](https://github.com/burrows99/bountyboard) | 0 | MITNC-1.0 | declared | TypeScript | Merge is payment: USDC escrowed on a GitHub issue, paid on-chain when the claiming PR merges (Solana Pay) |
| [burrows99/Miscellaneous](https://github.com/burrows99/Miscellaneous) | 0 | MITNC-1.0 | confirmed | Python | — |
| [burrows99/sourceful-assignment](https://github.com/burrows99/sourceful-assignment) | 0 | MITNC-1.0 | declared | Python | Full-stack AI image generation platform with async job processing, built with FastAPI, Next.js, PostgreSQL, and Docker |
| [burrows99/stackone-defender-vulnerabilities](https://github.com/burrows99/stackone-defender-vulnerabilities) | 0 | MITNC-1.0 | declared | JavaScript | — |
| [Butch78/headrise](https://github.com/Butch78/headrise) | — | MITNC-1.0 | declared | — | — |
| [by-be-young/academic-sharing-platform](https://github.com/by-be-young/academic-sharing-platform) | — | MITNC-1.1 | confirmed | — | — |
| [byJoey/tsubasactl](https://github.com/byJoey/tsubasactl) | — | MITNC-1.0 | declared | — | — |
| [ByteJuno/medbox](https://github.com/ByteJuno/medbox) | — | MITNC-1.0 | declared | — | — |
| [ByteJuno/theta-plugins](https://github.com/ByteJuno/theta-plugins) | — | MITNC-1.0 | declared | — | — |
| [BYWled/city](https://github.com/BYWled/city) | 0 | MITNC-1.0 | declared | TypeScript | 重庆主城新区城市规划建设管理数字化大屏系统 |
| [BYWled/ying-of-tools](https://github.com/BYWled/ying-of-tools) | 0 | MITNC-1.0 | declared | TypeScript | — |
| [byx020119/Clash-ADBlock-Rules-AI](https://github.com/byx020119/Clash-ADBlock-Rules-AI) | — | MITNC-1.1 | declared | — | — |
| [byx020119/Shadowrocket-ADBlock-Rules-AI](https://github.com/byx020119/Shadowrocket-ADBlock-Rules-AI) | — | MITNC-1.1 | declared | — | — |
| [cacticouncil/soul-tram](https://github.com/cacticouncil/soul-tram) | — | MITNC-1.1 | declared | — | — |
| [caelricluo/Astra-inv](https://github.com/caelricluo/Astra-inv) | — | MITNC-1.0 | confirmed | — | — |
| [caelricluo/dso-reprocessing-skill](https://github.com/caelricluo/dso-reprocessing-skill) | — | MITNC-1.0 | confirmed | — | — |
| [CaesarJamesLEE/caesar-financial-tracker](https://github.com/CaesarJamesLEE/caesar-financial-tracker) | — | MITNC-1.1 | confirmed | — | — |
| [caijm2002/agy-quick-restart](https://github.com/caijm2002/agy-quick-restart) | — | MITNC-1.0 | declared | — | — |
| [Cail-Gainey/BetteriOS](https://github.com/Cail-Gainey/BetteriOS) | — | MITNC-1.1 | confirmed | — | — |
| [Cail-Gainey/Cail-Gainey.github.io](https://github.com/Cail-Gainey/Cail-Gainey.github.io) | — | MITNC-1.1 | confirmed | — | — |
| [caimoumoude/mcp-inspector-desktop](https://github.com/caimoumoude/mcp-inspector-desktop) | 0 | MITNC-1.0 | confirmed | TypeScript | 原生简体中文、免登录、纯本地离线运行的跨平台 MCP 桌面调试器（macOS & Windows） |
| [calebzaleski/application-tracker](https://github.com/calebzaleski/application-tracker) | — | MITNC-1.0 | declared | — | — |
| [callieniera/leaflet-sprite-layer](https://github.com/callieniera/leaflet-sprite-layer) | 0 | MITNC-1.1 | confirmed | JavaScript | High-performance Canvas2D sprite layer for Leaflet 2 (and 1.8+) with zero-Leaflet sprite caching, multi-world rendering, spatial-hash hit-testing & collision, and rAF-chunked DOM fallback. |
| [caloutw/exjsb](https://github.com/caloutw/exjsb) | — | MITNC-1.0 | confirmed | — | — |
| [camilesing/CodeSmith](https://github.com/camilesing/CodeSmith) | — | MITNC-1.1 | declared | — | — |
| [camilesing/DataPoly](https://github.com/camilesing/DataPoly) | — | MITNC-1.1 | declared | — | — |
| [CanGeng/agent-project-template](https://github.com/CanGeng/agent-project-template) | — | MITNC-1.1 | confirmed | — | — |
| [CanGeng/CrVCl3-2D-magnetism](https://github.com/CanGeng/CrVCl3-2D-magnetism) | — | MITNC-1.0 | confirmed | — | — |
| [CanGeng/LightTrain](https://github.com/CanGeng/LightTrain) | — | MITNC-1.0 | confirmed | — | — |
| [CanGeng/llm-fallback](https://github.com/CanGeng/llm-fallback) | — | MITNC-1.0 | confirmed | — | — |
| [CanGeng/yolo-mode](https://github.com/CanGeng/yolo-mode) | — | MITNC-1.0 | confirmed | — | — |
| [cango91/cango91.github.io](https://github.com/cango91/cango91.github.io) | — | MITNC-1.0 | confirmed | — | — |
| [cango91/Detracktor](https://github.com/cango91/Detracktor) | 0 | MITNC-1.0 | confirmed | Kotlin | Android app that cleans URLs by removing tracking parameters on demand |
| [cango91/file-bundle](https://github.com/cango91/file-bundle) | 0 | MITNC-1.0 | confirmed | Rust | A convenient tool for bundling multiple text files into one using glob patterns |
| [cango91/llm-wiki-template](https://github.com/cango91/llm-wiki-template) | 0 | MITNC-1.0 | confirmed | Python | an opinionated template for Karpathy-style local-first LLM-wiki projects grounded in my on-going personal experience |
| [cango91/portfolio_v3](https://github.com/cango91/portfolio_v3) | — | MITNC-1.0 | confirmed | — | — |
| [CAO2334/academic-deai-cn](https://github.com/CAO2334/academic-deai-cn) | — | MITNC-1.1 | confirmed | — | — |
| [captain-wangrun-cn/GTSandbox](https://github.com/captain-wangrun-cn/GTSandbox) | — | MITNC-1.1 | confirmed | — | — |
| [carlosferreyra/limited-licenses](https://github.com/carlosferreyra/limited-licenses) | — | MITNC-1.0 | confirmed | — | — |
| [carteakey/carteakey.dev](https://github.com/carteakey/carteakey.dev) | — | MITNC-1.1 | declared | — | — |
| [CatREFuse/nli-prototype](https://github.com/CatREFuse/nli-prototype) | 0 | MITNC-1.0 | confirmed | Vue | M-CAT可用性测试终端 |
| [cdryzun/magpie-display](https://github.com/cdryzun/magpie-display) | 0 | MITNC-1.0 | declared | C++ | ESP8266 240x240 ST7789 usage display and Go adapter for Magpie (MITNC-1.0) |
| [Cedar17/SurfaceBatteryDiag](https://github.com/Cedar17/SurfaceBatteryDiag) | — | MITNC-1.0 | confirmed | — | — |
| [Cedar17/WinS_MiddleClick](https://github.com/Cedar17/WinS_MiddleClick) | — | MITNC-1.0 | confirmed | — | — |
| [CeeLav/MiniProgram](https://github.com/CeeLav/MiniProgram) | — | MITNC-1.0 | confirmed | — | — |
| [cell-dream/startline-campus-run](https://github.com/cell-dream/startline-campus-run) | — | MITNC-1.1 | declared | — | — |
| [cfxgy/cpr-training-optout](https://github.com/cfxgy/cpr-training-optout) | 0 | MITNC-1.0 | declared | Rust | CPR 训练数据退出插件 · 手动提交 ChatGPT 训练退出请求，记录各账号的操作回执 |
| [ch1kim0n1/gen-z-reading-engine](https://github.com/ch1kim0n1/gen-z-reading-engine) | — | MITNC-1.0 | declared | — | — |
| [Chamiln17/pagefly](https://github.com/Chamiln17/pagefly) | 0 | MITNC-1.0 | declared | Python | Multi-agent LangGraph pipeline that turns a product's name, price and images into a landing page, with a check step and a repair agent. Maystro Agentic AI Hackathon, 2nd place. |
| [ChanceArthur/citrine](https://github.com/ChanceArthur/citrine) | — | MITNC-1.0 | confirmed | — | — |
| [ChaoChingchien/responsible-dario-jokes](https://github.com/ChaoChingchien/responsible-dario-jokes) | 0 | MITNC-1.0 | declared | — | 负责任的Dario开源笑话集 \| MIT + NO CLAUDE MAJORITY (MITNCM-1.0) |
| [ChaoranHu/coga](https://github.com/ChaoranHu/coga) | — | MITNC-1.1 | confirmed | — | — |
| [charlesAcmen/CS349D-miniengine](https://github.com/charlesAcmen/CS349D-miniengine) | 0 | MITNC-1.0 | confirmed | Python | — |
| [charlesAcmen/douyin-video-speed-control](https://github.com/charlesAcmen/douyin-video-speed-control) | 0 | MITNC-1.0 | confirmed | JavaScript | 为抖音网页版视频播放器添加额外的倍速选项。 |
| [charlesAcmen/GTA5minigames](https://github.com/charlesAcmen/GTA5minigames) | 0 | MITNC-1.0 | confirmed | TypeScript | — |
| [charlesAcmen/Project0-Getting-Started](https://github.com/charlesAcmen/Project0-Getting-Started) | 0 | MITNC-1.0 | confirmed | C++ | — |
| [charlesAcmen/Project1-CUDA-Flocking](https://github.com/charlesAcmen/Project1-CUDA-Flocking) | 0 | MITNC-1.0 | confirmed | Python | — |
| [charlesAcmen/Project4-WebGPU-Forward-Plus-and-Clustered-Deferred](https://github.com/charlesAcmen/Project4-WebGPU-Forward-Plus-and-Clustered-Deferred) | 0 | MITNC-1.0 | confirmed | TypeScript | 基于 WebGPU、TypeScript 与 WGSL 的实时渲染器：在 Sponza 中对比 Naive Forward、Forward+ 与 Clustered Deferred 光照，提供自适应 Cluster Light List 与 GPU 时间戳性能分析。 / A real-time WebGPU renderer for Sponza, built with TypeScript and WGSL, comparing Naive Forward, Forward+, and Clustered Deferred lighting with adaptive cluster lists and GPU timestamp profiling. |
| [charlesAcmen/Project5-WebGPU-Gaussian-Splat-Viewer](https://github.com/charlesAcmen/Project5-WebGPU-Gaussian-Splat-Viewer) | 0 | MITNC-1.0 | confirmed | TypeScript | — |
| [charlesAcmen/xiaohongshu-video-speed-control](https://github.com/charlesAcmen/xiaohongshu-video-speed-control) | 0 | MITNC-1.0 | confirmed | JavaScript | 为小红书网页版视频播放器添加额外的倍速选项。 |
| [CharlesLiu9441/block-run](https://github.com/CharlesLiu9441/block-run) | — | MITNC-1.1 | confirmed | — | — |
| [CharlesLiu9441/Minesweeper-neo](https://github.com/CharlesLiu9441/Minesweeper-neo) | — | MITNC-1.1 | confirmed | — | — |
| [Chase-Xu-DEV/reverse-engineer-marketing-pro](https://github.com/Chase-Xu-DEV/reverse-engineer-marketing-pro) | 0 | MITNC-1.0 | declared | Shell | Enhanced Reverse Engineer Marketing (REM) Agent Skill with 8-dimension deep strategy interrogation, default --geo-check, and zero-budget weekly playbook (MITNC-1.0) |
| [Chen017/Blog](https://github.com/Chen017/Blog) | — | MITNC-1.1 | confirmed | — | — |
| [Chen017/cloudflare-speedtest-blur-ip](https://github.com/Chen017/cloudflare-speedtest-blur-ip) | — | MITNC-1.1 | confirmed | — | — |
| [Chen017/komari-emerald-suite](https://github.com/Chen017/komari-emerald-suite) | — | MITNC-1.1 | confirmed | — | — |
| [Chen017/komari-plugin-availability-history](https://github.com/Chen017/komari-plugin-availability-history) | — | MITNC-1.1 | confirmed | — | — |
| [Chen017/komari-plugin-cpu-steal-monitor](https://github.com/Chen017/komari-plugin-cpu-steal-monitor) | — | MITNC-1.1 | confirmed | — | — |
| [Chen017/personal-mcp](https://github.com/Chen017/personal-mcp) | — | MITNC-1.1 | confirmed | — | — |
| [chencn/forge](https://github.com/chencn/forge) | — | MITNC-1.0 | confirmed | — | — |
| [Chengeeker/LucentUI](https://github.com/Chengeeker/LucentUI) | — | MITNC-1.0 | declared | — | — |
| [ChengzhuUwU/antigravity-session-preview](https://github.com/ChengzhuUwU/antigravity-session-preview) | — | MITNC-1.0 | confirmed | — | — |
| [chenjiangzi/dsh-prompt-predictor](https://github.com/chenjiangzi/dsh-prompt-predictor) | 0 | MITNC-1.0 | confirmed | JavaScript | Codex-style inline next-prompt prediction plugin for DeepSeek Harness (DSH) |
| [chenjiangzi/LumaIsle](https://github.com/chenjiangzi/LumaIsle) | 0 | MITNC-1.0 | confirmed | Rust | 光屿修图 · Windows 桌面人像精修与 RAW 调色。AI 通过可撤销的工具调用试修、回看和调整。Rust / egui |
| [chennest/python-ipmitool](https://github.com/chennest/python-ipmitool) | — | MITNC-1.0 | confirmed | — | — |
| [ChensirJ/sleep-is-all-you-need](https://github.com/ChensirJ/sleep-is-all-you-need) | — | MITNC-1.1 | declared | — | — |
| [CHENyiru3/Any-Cursor](https://github.com/CHENyiru3/Any-Cursor) | — | MITNC-1.1 | confirmed | — | — |
| [Chigland/MargoType](https://github.com/Chigland/MargoType) | — | MITNC-1.0 | declared | — | — |
| [chillicez/FutoGeo](https://github.com/chillicez/FutoGeo) | — | MITNC-1.0 | declared | — | — |
| [chillicez/mini-subsonic](https://github.com/chillicez/mini-subsonic) | — | MITNC-1.0 | declared | — | — |
| [ChinaDragonNB/Code-Launcher](https://github.com/ChinaDragonNB/Code-Launcher) | — | MITNC-1.0 | declared | — | — |
| [chitsanfei/xyks-trocr-compare-solver](https://github.com/chitsanfei/xyks-trocr-compare-solver) | — | MITNC-1.0 | confirmed | — | — |
| [chndranndr/ImaginChat](https://github.com/chndranndr/ImaginChat) | — | MITNC-1.0 | declared | — | — |
| [Choi-Peng/config-driven-record-platform](https://github.com/Choi-Peng/config-driven-record-platform) | — | MITNC-1.1 | declared | — | — |
| [Choi-Peng/decision-table](https://github.com/Choi-Peng/decision-table) | — | MITNC-1.1 | confirmed | — | — |
| [Choi-Peng/dsh-deepseek-balance](https://github.com/Choi-Peng/dsh-deepseek-balance) | — | MITNC-1.1 | confirmed | — | — |
| [Choi-Peng/dsh-footer-order](https://github.com/Choi-Peng/dsh-footer-order) | — | MITNC-1.1 | confirmed | — | — |
| [Choi-Peng/LLC_updater](https://github.com/Choi-Peng/LLC_updater) | — | MITNC-1.1 | confirmed | — | — |
| [Choi-Peng/Redirect-to-UNSW-Library](https://github.com/Choi-Peng/Redirect-to-UNSW-Library) | — | MITNC-1.1 | confirmed | — | — |
| [Choi-Peng/TELE4642](https://github.com/Choi-Peng/TELE4642) | — | MITNC-1.1 | confirmed | — | — |
| [chriscco/slime](https://github.com/chriscco/slime) | — | MITNC-1.1 | declared | — | — |
| [christopheranzalone/mitnc-license-check](https://github.com/christopheranzalone/mitnc-license-check) | 0 | MITNC-1.0 | declared | Python | Check a local license file against the MITNC-1.0 template offline with Python. |
| [ChristosTJC/architecture-design](https://github.com/ChristosTJC/architecture-design) | 0 | MITNC-1.0 | declared | — | — |
| [ChristosTJC/vps-node-setup-skill](https://github.com/ChristosTJC/vps-node-setup-skill) | 0 | MITNC-1.0 | declared | Python | Agent Skill：部署 3x-ui、REALITY、VMess TLS、Hy2 与 Mihomo 订阅 |
| [Chrithon/agentic-buddies-legacy](https://github.com/Chrithon/agentic-buddies-legacy) | — | MITNC-1.1 | declared | — | — |
| [ChuGe1206/Cuter](https://github.com/ChuGe1206/Cuter) | — | MITNC-1.0 | confirmed | — | — |
| [ChuGe1206/dsh-plugin-liangwengu-status](https://github.com/ChuGe1206/dsh-plugin-liangwengu-status) | — | MITNC-1.0 | confirmed | — | — |
| [chumkis-cmd/mitna-rr](https://github.com/chumkis-cmd/mitna-rr) | 0 | MITNC-1.0 | declared | — | MITNA-RR 1.0 · A source-available license based on MITNC that excludes Anthropic and restricts use in research it commissions, conducts or specifically funds. English and Russian texts. |
| [chungbinb/ycIDE-electron](https://github.com/chungbinb/ycIDE-electron) | — | MITNC-1.0 | declared | — | — |
| [cluster1900/eip7702-fulldemo](https://github.com/cluster1900/eip7702-fulldemo) | 0 | MITNC-1.0 | declared | Solidity | EIP-7702 Gasless 交易完整示例 |
| [cnoret/hexa-watts](https://github.com/cnoret/hexa-watts) | 0 | MITNC-1.0 | declared | Python | Team project, later reworked solo: how weather drives regional electricity demand in France. 4 open data sources and a gradient boosting model forecasting demand within 5.5% on 12 unseen months (vs 7.3% for a naive baseline). App in French. |
| [cocodedk/agent-linters](https://github.com/cocodedk/agent-linters) | 0 | MITNC-1.0 | declared | HTML | Linter output as short imperative prompts for coding agents (ruff, mypy, oxlint, biome) |
| [cocodedk/ai-vid-edit](https://github.com/cocodedk/ai-vid-edit) | 0 | MITNC-1.0 | declared | Python | AI Assisted Video Editor |
| [cocodedk/babak-transliterate](https://github.com/cocodedk/babak-transliterate) | 0 | MITNC-1.0 | declared | JavaScript | Babak's transliteration project |
| [cocodedk/barrage](https://github.com/cocodedk/barrage) | 0 | MITNC-1.0 | declared | JavaScript | Worms-lite destructible-terrain artillery game for the browser |
| [cocodedk/copenhagen-weather-tv](https://github.com/cocodedk/copenhagen-weather-tv) | 0 | MITNC-1.0 | declared | JavaScript | Copenhagen weather for Samsung Tizen TVs — a signed .wgt with no API key and no build step, authored to the TV's frozen Chromium engine |
| [cocodedk/invaders](https://github.com/cocodedk/invaders) | 0 | MITNC-1.0 | declared | JavaScript | A cinematic arcade shooter for the browser: 8 worlds, 40 levels, and a trailer cut from your own run |
| [cocodedk/likeness](https://github.com/cocodedk/likeness) | 0 | MITNC-1.0 | confirmed | Python | Android face scanner that turns a person into an MPFB head for Blender |
| [cocodedk/persia-game](https://github.com/cocodedk/persia-game) | 0 | MITNC-1.0 | declared | JavaScript | An arcade shooter for the browser: five waves of angry animals, each named in Persian as it arrives, then a giant cat |
| [cocodedk/svg-benchmark](https://github.com/cocodedk/svg-benchmark) | 0 | MITNC-1.0 | declared | HTML | How open-weight models draw hands and faces in SVG and plain JavaScript |
| [cocodedk/usb-formatter](https://github.com/cocodedk/usb-formatter) | 0 | MITNC-1.0 | declared | HTML | Wipe and reformat a USB stick on Linux for Windows (NTFS) or exFAT — with safety guards, dry-run preview, and diagnose mode. |
| [cocodedk/whisperframe](https://github.com/cocodedk/whisperframe) | 0 | MITNC-1.0 | confirmed | Python | WhisperFrame is a comprehensive Python toolkit that combines OpenAI's Whisper AI transcription with advanced video frame extraction capabilities. Perfect for content creators, researchers, and developers who need to process video content for analysis, transcription, or archival purposes. |
| [cocodedk/zjm-rag](https://github.com/cocodedk/zjm-rag) | 0 | MITNC-1.0 | declared | Python | — |
| [code-cycler/2026-7](https://github.com/code-cycler/2026-7) | — | MITNC-1.1 | confirmed | — | — |
| [code-cycler/code-cycler.github.io](https://github.com/code-cycler/code-cycler.github.io) | — | MITNC-1.1 | confirmed | — | — |
| [codealong/codealong-ios](https://github.com/codealong/codealong-ios) | 0 | MITNC-1.0 | confirmed | Rust | Codealong for iPhone: every coding agent session on your machines, in a native app that links with them peer to peer. |
| [codehz12/platform](https://github.com/codehz12/platform) | — | MITNC-1.1 | confirmed | — | — |
| [codehz12/platform-plugins](https://github.com/codehz12/platform-plugins) | — | MITNC-1.1 | confirmed | — | — |
| [coder-murphy/Mph.GTNWarpper](https://github.com/coder-murphy/Mph.GTNWarpper) | 0 | MITNC-1.0 | declared | C++ | 固高控制卡包装 |
| [coder-murphy/Murphy-s-SC-AI-Project](https://github.com/coder-murphy/Murphy-s-SC-AI-Project) | 0 | MITNC-1.0 | declared | C++ | MIT + NO CLAUDE License (MITNC-1.0): MIT-style permissive terms for everyone except Anthropic, PBC |
| [coder-murphy/StudentManagement](https://github.com/coder-murphy/StudentManagement) | 0 | MITNC-1.0 | declared | SCSS | 初学.NET core的管理系统 |
| [CodexOperator/autoresearch-tree](https://github.com/CodexOperator/autoresearch-tree) | 0 | MITNC-1.0 | confirmed | Python | Capillary DAG memory for fast LLM agent onboarding — pi extension + skill that auto-injects an ASCII research-graph map into every Claude Code session and runs parallel agents to extend the graph. |
| [CodexOperator/belam-codex](https://github.com/CodexOperator/belam-codex) | 0 | MITNC-1.0 | confirmed | HTML | Belam Codex — soul, memory, infrastructure, tools |
| [CodexOperator/CODEX](https://github.com/CodexOperator/CODEX) | — | MITNC-1.0 | confirmed | — | — |
| [CodexOperator/falsify](https://github.com/CodexOperator/falsify) | 0 | MITNC-1.0 | confirmed | Python | Makes an agent's 'it's fixed' falsifiable: a Hermes Agent plugin. The check must pass with the change and fail without it. |
| [CodexOperator/ganachePlayground](https://github.com/CodexOperator/ganachePlayground) | — | MITNC-1.0 | confirmed | — | — |
| [CodexOperator/Simple-Spiking-Net-Demo](https://github.com/CodexOperator/Simple-Spiking-Net-Demo) | 0 | MITNC-1.0 | confirmed | TypeScript | Simple visual graphic app to help experiment with snns. |
| [Codfish789/OpenGFW-for-OpenWrt](https://github.com/Codfish789/OpenGFW-for-OpenWrt) | — | MITNC-1.0 | declared | — | — |
| [CodingOX/deferx](https://github.com/CodingOX/deferx) | — | MITNC-1.1 | declared | — | — |
| [coldnew/coldnew.github.io](https://github.com/coldnew/coldnew.github.io) | 0 | MITNC-1.0 | confirmed | HTML | coldnew's blog and basic sources |
| [ComicPython2703/CppLearningProgram](https://github.com/ComicPython2703/CppLearningProgram) | 0 | MITNC-1.0 | confirmed | C++ | C++ 上完了,这是我学C++写的文件,现在全开源了 |
| [cookiesheep/byeclaude-kit](https://github.com/cookiesheep/byeclaude-kit) | — | MITNC-1.1 | declared | — | — |
| [corani/corani.github.io](https://github.com/corani/corani.github.io) | 0 | MITNC-1.0 | declared | JavaScript | — |
| [corani/mcp-human-go](https://github.com/corani/mcp-human-go) | 0 | MITNC-1.0 | declared | Go | A Model Context Protocol (MCP) server and web UI for human-in-the-loop question answering written in Go. |
| [cornch-k/NWOAS](https://github.com/cornch-k/NWOAS) | — | MITNC-1.0 | confirmed | — | — |
| [counhopig/xiaomipad-8pro-macos-linux](https://github.com/counhopig/xiaomipad-8pro-macos-linux) | — | MITNC-1.1 | confirmed | — | — |
| [couvor/myinfoweb](https://github.com/couvor/myinfoweb) | — | MITNC-1.0 | confirmed | — | — |
| [cp-yu/xirang](https://github.com/cp-yu/xirang) | — | MITNC-1.1 | declared | — | — |
| [craig9re5/BiliOshi](https://github.com/craig9re5/BiliOshi) | 0 | MITNC-1.0 | confirmed | Python | ビリ推し (BiliOshi): Windows tray app and Python CLI that keeps Bilibili live-room tasks running |
| [crbanana1/open-chinese-ime-dicts](https://github.com/crbanana1/open-chinese-ime-dicts) | — | MITNC-1.1 | confirmed | — | — |
| [CrimsonMartin/decomp-normalizer](https://github.com/CrimsonMartin/decomp-normalizer) | 0 | MITNC-1.0 | declared | C# | Normalize ILSpy-decompiled C# so two builds of the same assembly diff cleanly |
| [CrimsonMartin/pi-guards](https://github.com/CrimsonMartin/pi-guards) | 0 | MITNC-1.0 | confirmed | TypeScript | Safety extensions for the pi coding agent: block slow filesystem walks, make agent deletes recoverable |
| [crnisamuraj/ai-usage-tray](https://github.com/crnisamuraj/ai-usage-tray) | 0 | MITNC-1.0 | declared | Go | Wayland-first, cross-desktop Linux system tray daemon and CLI for AI coding provider usage limits |
| [crnisamuraj/dataStrc](https://github.com/crnisamuraj/dataStrc) | 0 | MITNC-1.0 | confirmed | Java | simple data structures execution time tests |
| [crnisamuraj/openFund](https://github.com/crnisamuraj/openFund) | 0 | MITNC-1.0 | confirmed | Java | — |
| [ctkqiang/tinyblood](https://github.com/ctkqiang/tinyblood) | — | MITNC-1.1 | confirmed | — | — |
| [cupkappu/mbookeeping](https://github.com/cupkappu/mbookeeping) | 0 | MITNC-1.0 | confirmed | Go | Production-ready multi-tenant accounting platform: Go microservices monorepo + Next.js frontend with double-entry bookkeeping and multi-currency support |
| [Cuuper22/cuuper22.github.io](https://github.com/Cuuper22/cuuper22.github.io) | 0 | MITNC-1.0 | confirmed | TypeScript | Retro desktop portfolio for AI, systems, and product projects |
| [Cuuper22/gpu_stack-](https://github.com/Cuuper22/gpu_stack-) | 0 | MITNC-1.0 | confirmed | Python | SymPy-backed dependency graph for GPU training systems, from device physics and kernels to clusters, thermals, and economics. |
| [Cuuper22/heatwave](https://github.com/Cuuper22/heatwave) | 0 | MITNC-1.0 | confirmed | Python | Timestral forecasts of GPU cluster power and heat, and what they are worth for scheduling |
| [Cuuper22/Manim-plugin](https://github.com/Cuuper22/Manim-plugin) | 0 | MITNC-1.0 | confirmed | Rust | Coding agent plugin for Manim |
| [Cuuper22/ToaruOS-Arnold](https://github.com/Cuuper22/ToaruOS-Arnold) | 0 | MITNC-1.0 | confirmed | Python | Bare-metal x86 desktop OS written in ArnoldC, with GUI windows, games, PS/2 input, and a minimal TCP/IP stack. |
| [cwbcheng/ApolloWebUI](https://github.com/cwbcheng/ApolloWebUI) | — | MITNC-1.0 | confirmed | — | — |
| [cwbcheng/BigData_Camp](https://github.com/cwbcheng/BigData_Camp) | — | MITNC-1.0 | confirmed | — | — |
| [cwbcheng/Code-Insight-Assistant](https://github.com/cwbcheng/Code-Insight-Assistant) | — | MITNC-1.0 | confirmed | — | — |
| [cwbcheng/dsh-knowledge-graph](https://github.com/cwbcheng/dsh-knowledge-graph) | — | MITNC-1.0 | confirmed | — | — |
| [cwbcheng/Geektime_Go_Camp](https://github.com/cwbcheng/Geektime_Go_Camp) | — | MITNC-1.0 | confirmed | — | — |
| [cwbcheng/NetworkModel](https://github.com/cwbcheng/NetworkModel) | — | MITNC-1.0 | confirmed | — | — |
| [cwbcheng/WebbrowserXPathExtend](https://github.com/cwbcheng/WebbrowserXPathExtend) | — | MITNC-1.0 | confirmed | — | — |
| [cxcscmu/MATES](https://github.com/cxcscmu/MATES) | — | MITNC-1.0 | confirmed | — | — |
| [cxcscmu/RePro](https://github.com/cxcscmu/RePro) | — | MITNC-1.0 | confirmed | — | — |
| [Cyberl-ty02/cyberl-ty02.github.io](https://github.com/Cyberl-ty02/cyberl-ty02.github.io) | — | MITNC-1.1 | declared | — | — |
| [Cyberl-ty02/friends](https://github.com/Cyberl-ty02/friends) | — | MITNC-1.0 | declared | — | — |
| [Cyberl-ty02/Practice](https://github.com/Cyberl-ty02/Practice) | — | MITNC-1.0 | declared | — | — |
| [CyberNova2333/embedded-anti-claude-script](https://github.com/CyberNova2333/embedded-anti-claude-script) | — | MITNC-1.1 | declared | — | — |
| [CYBIRD-D/AI-Model-LLM-Timeline](https://github.com/CYBIRD-D/AI-Model-LLM-Timeline) | — | MITNC-1.0 | confirmed | — | — |
| [CYBIRD-D/FREE-LLM-API-Provider](https://github.com/CYBIRD-D/FREE-LLM-API-Provider) | — | MITNC-1.0 | confirmed | — | — |
| [cychen2021/ediskevict](https://github.com/cychen2021/ediskevict) | 0 | MITNC-1.0 | confirmed | Rust | — |
| [cychen2021/imetap](https://github.com/cychen2021/imetap) | 0 | MITNC-1.0 | confirmed | Rust | Tray tool for Windows and macOS: IME hotkeys, Ctrl double-tap Chinese/English toggle and a mode HUD |
| [cychen2021/seltun](https://github.com/cychen2021/seltun) | 0 | MITNC-1.0 | confirmed | Rust | — |
| [cychen2021/weztermhere](https://github.com/cychen2021/weztermhere) | 0 | MITNC-1.0 | confirmed | Rust | Open WezTerm here in the Windows 11 File Explorer context menu (new style) |
| [cyy1133/GPT_HandyAPI](https://github.com/cyy1133/GPT_HandyAPI) | — | MITNC-1.1 | declared | — | — |
| [cyy1133/Ren-py-Translator](https://github.com/cyy1133/Ren-py-Translator) | — | MITNC-1.1 | declared | — | — |
| [cznbnbnb/APlus-Project-Windows](https://github.com/cznbnbnb/APlus-Project-Windows) | 0 | MITNC-1.0 | declared | Swift | APlus Project for Windows 11 x64 · 本地项目排期、甘特图、历史回放与飞书同步 · WPF + Swift · Windows contributions licensed under MITNC-1.0 |
| [dabel5/dabel5-org](https://github.com/dabel5/dabel5-org) | — | MITNC-1.1 | declared | — | — |
| [DailyDoseOfStuff/aimtrainer](https://github.com/DailyDoseOfStuff/aimtrainer) | 0 | MITNC-1.0 | declared | Rust | — |
| [DailyDoseOfStuff/memHub](https://github.com/DailyDoseOfStuff/memHub) | 0 | MITNC-1.0 | declared | JavaScript | — |
| [daisukiKaffuChino/Hoshimi](https://github.com/daisukiKaffuChino/Hoshimi) | — | MITNC-1.1 | declared | — | — |
| [Dakara-Official/dpa4-mtt-s5000](https://github.com/Dakara-Official/dpa4-mtt-s5000) | — | MITNC-1.0 | confirmed | — | — |
| [DaLongZhuaZi/yszhp-app](https://github.com/DaLongZhuaZi/yszhp-app) | — | MITNC-1.1 | confirmed | — | — |
| [damianvtran/local-operator](https://github.com/damianvtran/local-operator) | — | MITNC-1.1 | declared | — | — |
| [damianvtran/local-operator-design](https://github.com/damianvtran/local-operator-design) | — | MITNC-1.1 | declared | — | — |
| [damianvtran/local-operator-mobile](https://github.com/damianvtran/local-operator-mobile) | — | MITNC-1.1 | declared | — | — |
| [damianvtran/local-operator-ui](https://github.com/damianvtran/local-operator-ui) | — | MITNC-1.1 | confirmed | — | — |
| [Dan-0316/TaobaoMIPR-SparseEdit-RLVR](https://github.com/Dan-0316/TaobaoMIPR-SparseEdit-RLVR) | — | MITNC-1.0 | declared | — | — |
| [danielsolo707/AI-Agent-Security](https://github.com/danielsolo707/AI-Agent-Security) | 0 | MITNC-1.0 | confirmed | Python | Kaggle Featured AI red-team (4,252 teams): public rank 451 at 90.765 with the E18 RowLock attack; full honest post-mortem of the hidden-guardrail private split in the README. |
| [danielsolo707/AlphaMath](https://github.com/danielsolo707/AlphaMath) | 0 | MITNC-1.0 | confirmed | Python | ALPHA-MATH: offline System-2 math agent — Qwen2.5-Math writes Python/SymPy, sandbox executes, self-repair + majority vote (AIMO-style, no external APIs) |
| [danielsolo707/BipedalWalker-PPO](https://github.com/danielsolo707/BipedalWalker-PPO) | 0 | MITNC-1.0 | confirmed | Python | Deep RL: PPO agent on Gymnasium BipedalWalker-v3 with training progression videos (1M steps, SB3) |
| [danielsolo707/danielsolo707](https://github.com/danielsolo707/danielsolo707) | 0 | MITNC-1.0 | confirmed | — | Profile README for github.com/danielsolo707 |
| [danielsolo707/gesture-canvas-museum](https://github.com/danielsolo707/gesture-canvas-museum) | 0 | MITNC-1.0 | confirmed | JavaScript | Hand-gesture drawing canvas — React, TypeScript, Three.js, MediaPipe, offline-first, with a live demo. |
| [danielsolo707/OpenDL](https://github.com/danielsolo707/OpenDL) | 0 | MITNC-1.0 | declared | Python | Modern zero-dependency core download manager with clickable TUI Control Center, CLI, Web Dashboard, and MCP server |
| [danielsolo707/pygame-2048](https://github.com/danielsolo707/pygame-2048) | 0 | MITNC-1.0 | confirmed | Python | Classic 2048 game built with Python and Pygame, with tests and a playable GitHub Pages demo. |
| [danielsolo707/RSNA-Knee-MRI-Detection](https://github.com/danielsolo707/RSNA-Knee-MRI-Detection) | 0 | MITNC-1.0 | confirmed | Jupyter Notebook | Multi-label 3D/2.5D Knee MRI Abnormality Detection (RSNA 2026 Kaggle Competition — Top 23%, 0.942 Private AUC) using DINOv2 feature caching on Modal GPUs and 2.5D ConvNeXt MIL + CoAtNet ensembles. |
| [danvei233/OPENQZ](https://github.com/danvei233/OPENQZ) | 0 | MITNC-1.0 | confirmed | JavaScript | 轻舟系统  |
| [darshan-gowdaa/SplitStay](https://github.com/darshan-gowdaa/SplitStay) | — | MITNC-1.0 | declared | — | — |
| [daster79/kairos-rails](https://github.com/daster79/kairos-rails) | 0 | MITNC-1.0 | confirmed | Rust | Kairos Rails v2.0.1 — Rust protocol & worker, Java 21 core, and TypeScript SDK with CI verification |
| [dat-lequoc/dsh-kiro](https://github.com/dat-lequoc/dsh-kiro) | — | MITNC-1.0 | declared | — | — |
| [Data-based-eng/persistent-world](https://github.com/Data-based-eng/persistent-world) | 0 | MITNC-1.0 | declared | Python | Voxel prototype for multi-frame fusion into a persistent world: verified Q1-Q4 simulation |
| [davesanvil/datumlock](https://github.com/davesanvil/datumlock) | 0 | MITNC-1.0 | declared | Python | Measures an .stl file against the sizes that have to fit, before you print it. Python standard library only. |
| [davesanvil/wardkey](https://github.com/davesanvil/wardkey) | 0 | MITNC-1.0 | declared | Python | An airlock between remote agents and your MCP tools. Lets through the tools on your list that are marked read-only. |
| [DavidNix/cenacle](https://github.com/DavidNix/cenacle) | — | MITNC-1.1 | confirmed | — | — |
| [daya0576/beaverlife](https://github.com/daya0576/beaverlife) | — | MITNC-1.1 | confirmed | — | — |
| [db4n6jwswj-byte/Cixu-iOS](https://github.com/db4n6jwswj-byte/Cixu-iOS) | 0 | MITNC-1.0 | declared | JavaScript | 词序 · Cixu for iOS — 离线英语词汇学习，支持双语例句、间隔复习、自定义词库与桌面小组件。Expo / SwiftUI · MITNC-1.0 |
| [DBWangWei/weiw-dolphin](https://github.com/DBWangWei/weiw-dolphin) | — | MITNC-1.0 | confirmed | — | — |
| [DBWangWei/weiw-reader](https://github.com/DBWangWei/weiw-reader) | — | MITNC-1.0 | confirmed | — | — |
| [ddcat-ai/open-ai-canvas](https://github.com/ddcat-ai/open-ai-canvas) | — | MITNC-1.1 | confirmed | — | — |
| [Dead0Fire/soninote-mic](https://github.com/Dead0Fire/soninote-mic) | 0 | MITNC-1.0 | declared | Python | — |
| [dedquist/pokemon-solver](https://github.com/dedquist/pokemon-solver) | 0 | MITNC-1.0 | declared | TypeScript | — |
| [DeeliN221/dsh-acp](https://github.com/DeeliN221/dsh-acp) | 0 | MITNC-1.0 | declared | TypeScript | 把 GitHub Copilot / AGY 这类 coding agent CLI 以 ACP 接进 DSH WebUI 主聊天；CLI 保留自己的登录、模型与工具，DSH 只提供会话壳，不代理订阅令牌、不调用模型 API。 |
| [DeeliN221/dsh-session-memory](https://github.com/DeeliN221/dsh-session-memory) | 0 | MITNC-1.0 | confirmed | TypeScript | Local-first SQLite session memory for DSH (private maintained source) |
| [DeeliN221/dsh-task-center](https://github.com/DeeliN221/dsh-task-center) | 0 | MITNC-1.0 | confirmed | TypeScript | Unified DSH task center (private maintained source) |
| [DejavuMoe/fuxkANT](https://github.com/DejavuMoe/fuxkANT) | — | MITNC-1.0 | declared | — | — |
| [deltartificial/jager](https://github.com/deltartificial/jager) | 0 | MITNC-1.0 | confirmed | Rust | Resident macOS daemon that hunts and kills long-running runaway processes. Zero deps, 865 KB footprint. |
| [deltartificial/obsidian-terminal-sidebar](https://github.com/deltartificial/obsidian-terminal-sidebar) | 0 | MITNC-1.0 | confirmed | TypeScript | — |
| [deltartificial/subscribe-blocks-ethers-rs](https://github.com/deltartificial/subscribe-blocks-ethers-rs) | 0 | MITNC-1.0 | confirmed | Rust | Simple example of using Ethers-RS to subscribe to new blocks with Rust. |
| [Demon0H/charmera-more-pixel-filters](https://github.com/Demon0H/charmera-more-pixel-filters) | — | MITNC-1.0 | confirmed | — | — |
| [dengqiangxi/Flip](https://github.com/dengqiangxi/Flip) | 0 | MITNC-1.0 | declared | Rust | Local-first, zero-telemetry, MCP-native SSH & terminal workbench built with Rust and Tauri 2 |
| [derick6/mitnc-fyi](https://github.com/derick6/mitnc-fyi) | 0 | MITNC-1.0 | declared | Python | Verify MITNC license files, audit GitHub adoption and track changes with the MITNC.fyi public dataset. Python tools and reproducible tests. |
| [dev-nagisa/NB-Rename](https://github.com/dev-nagisa/NB-Rename) | 0 | MITNC-1.0 | declared | JavaScript | 一个跨平台的批量文件重命名工具，类似于Windows的PowerToys中的Power Rename功能 |
| [deven367/borderless](https://github.com/deven367/borderless) | — | MITNC-1.0 | declared | — | — |
| [devhxj/Jazor](https://github.com/devhxj/Jazor) | — | MITNC-1.1 | declared | — | — |
| [devMohamedA1i/Booking-Mern-Stack-Project](https://github.com/devMohamedA1i/Booking-Mern-Stack-Project) | — | MITNC-1.0 | confirmed | — | — |
| [devMohamedA1i/Chat_Mern_Stack_Project](https://github.com/devMohamedA1i/Chat_Mern_Stack_Project) | — | MITNC-1.0 | confirmed | — | — |
| [devMohamedA1i/Food-Recipe-Project](https://github.com/devMohamedA1i/Food-Recipe-Project) | — | MITNC-1.0 | confirmed | — | — |
| [devMohamedA1i/Image-Slider-Carousel-Project](https://github.com/devMohamedA1i/Image-Slider-Carousel-Project) | — | MITNC-1.0 | confirmed | — | — |
| [dewdrop-org/dewos](https://github.com/dewdrop-org/dewos) | — | MITNC-1.1 | declared | — | — |
| [deweysasser/notmuchui](https://github.com/deweysasser/notmuchui) | — | MITNC-1.1 | confirmed | — | — |
| [dextawa/mitnc-p](https://github.com/dextawa/mitnc-p) | 0 | MITNC-1.0 | declared | — | MIT + Perpetual No-Anthropic License (MITNC-P-1.0) — Permissive license allowing relicensing, with perpetual anti-laundering exclusion against Anthropic. |
| [DF-wu/BehaviorMonitor](https://github.com/DF-wu/BehaviorMonitor) | — | MITNC-1.1 | confirmed | — | — |
| [DF-wu/carcassonne-2014-bigbox-guide](https://github.com/DF-wu/carcassonne-2014-bigbox-guide) | — | MITNC-1.1 | confirmed | — | — |
| [DF-wu/ddns-openvpn-proxy](https://github.com/DF-wu/ddns-openvpn-proxy) | — | MITNC-1.1 | confirmed | — | — |
| [DF-wu/iDRACFanSpeedControl](https://github.com/DF-wu/iDRACFanSpeedControl) | — | MITNC-1.1 | confirmed | — | — |
| [DF-wu/taobaoOrderExporter](https://github.com/DF-wu/taobaoOrderExporter) | — | MITNC-1.1 | declared | — | — |
| [dfbb/WclPlayerScore](https://github.com/dfbb/WclPlayerScore) | — | MITNC-1.1 | confirmed | — | — |
| [dgmx/arduino-r4-wifi-led-matrix](https://github.com/dgmx/arduino-r4-wifi-led-matrix) | 0 | MITNC-1.0 | confirmed | C++ | — |
| [dieguini/binance-p2p-rate-tracker](https://github.com/dieguini/binance-p2p-rate-tracker) | — | MITNC-1.0 | confirmed | — | — |
| [dieguini/omarchy-vagrant](https://github.com/dieguini/omarchy-vagrant) | — | MITNC-1.0 | confirmed | — | — |
| [DieJiJi/license-switch](https://github.com/DieJiJi/license-switch) | 0 | MITNC-1.0 | confirmed | Python | One-command MIT ↔ MITNC switch with safety checkup: contributor/fork detection, traffic-light batch mode, snapshot undo |
| [DiEr-TouShou/MiuiHomeStaticIcons](https://github.com/DiEr-TouShou/MiuiHomeStaticIcons) | — | MITNC-1.1 | declared | — | — |
| [diffgram/diffgram](https://github.com/diffgram/diffgram) | — | MITNC-1.0 | confirmed | — | — |
| [dinvlad/google-yubikey](https://github.com/dinvlad/google-yubikey) | — | MITNC-1.0 | confirmed | — | — |
| [diulilaomu/CatScan](https://github.com/diulilaomu/CatScan) | — | MITNC-1.1 | declared | — | — |
| [Divan0o/Sine](https://github.com/Divan0o/Sine) | 0 | MITNC-1.0 | declared | TypeScript | Sine 是一款原生 macOS AI 工作台。你可以在同一段对话中切换 Codex、Antigravity 和通过 API 接入的第三方模型，指定助手分工协作、交叉评审。支持内置技能、助手记忆、本地知识库、电脑操作和断线恢复。Sine 原创部分采用 MITNC-1.0。 |
| [djmango/obsidian-redirect](https://github.com/djmango/obsidian-redirect) | 0 | MITNC-1.0 | confirmed | TypeScript | Cloudflare Worker to redirect web URLs to Obsidian vault URIs |
| [djmango/two-rooms-and-a-boom](https://github.com/djmango/two-rooms-and-a-boom) | 0 | MITNC-1.0 | declared | TypeScript | — |
| [dkirichev/doppel](https://github.com/dkirichev/doppel) | — | MITNC-1.1 | confirmed | — | — |
| [dleonard00/inkling-2-mini-exl3-metal](https://github.com/dleonard00/inkling-2-mini-exl3-metal) | — | MITNC-1.0 | declared | — | — |
| [dleonard00/inkling-2-mini-metal](https://github.com/dleonard00/inkling-2-mini-metal) | — | MITNC-1.0 | declared | — | — |
| [dleonard00/mimo-9b-metal](https://github.com/dleonard00/mimo-9b-metal) | — | MITNC-1.0 | declared | — | — |
| [dleonard00/muse-glimmer-1.5-metal](https://github.com/dleonard00/muse-glimmer-1.5-metal) | — | MITNC-1.0 | declared | — | — |
| [DmdCalvinChen/AuraSub](https://github.com/DmdCalvinChen/AuraSub) | — | MITNC-1.1 | confirmed | — | — |
| [DocPang/k100ai-sglang-qwen4-35b](https://github.com/DocPang/k100ai-sglang-qwen4-35b) | — | MITNC-1.0 | confirmed | — | — |
| [DocPang/qwen36-k100ai-w8a8-optimization](https://github.com/DocPang/qwen36-k100ai-w8a8-optimization) | — | MITNC-1.0 | confirmed | — | — |
| [DocPang/qwen38-k100ai-int8-optimization](https://github.com/DocPang/qwen38-k100ai-int8-optimization) | — | MITNC-1.0 | confirmed | — | — |
| [DocPang/qwen38-k100ai-w8a8-optimization](https://github.com/DocPang/qwen38-k100ai-w8a8-optimization) | — | MITNC-1.0 | confirmed | — | — |
| [DocPang/strata-k100ai](https://github.com/DocPang/strata-k100ai) | — | MITNC-1.0 | confirmed | — | — |
| [dongyangli-del/dongyangli-del.github.io](https://github.com/dongyangli-del/dongyangli-del.github.io) | — | MITNC-1.0 | confirmed | — | — |
| [dongyangli-del/EEG_Image_decode](https://github.com/dongyangli-del/EEG_Image_decode) | — | MITNC-1.0 | confirmed | — | — |
| [dorioku/koishi-plugin-webuitagger](https://github.com/dorioku/koishi-plugin-webuitagger) | — | MITNC-1.1 | confirmed | — | — |
| [dothackerman/saxby-flow](https://github.com/dothackerman/saxby-flow) | — | MITNC-1.0 | confirmed | — | — |
| [DotWang/DotWang.github.io](https://github.com/DotWang/DotWang.github.io) | 0 | MITNC-1.0 | confirmed | HTML | — |
| [douglarek/dsh-widget-guidelines](https://github.com/douglarek/dsh-widget-guidelines) | — | MITNC-1.0 | confirmed | — | — |
| [DowneyRem/PixivSource](https://github.com/DowneyRem/PixivSource) | — | MITNC-1.0 | confirmed | — | — |
| [drchinca/cemaf](https://github.com/drchinca/cemaf) | 0 | MITNC-1.0 | declared | Python | Context Engineering Multi-Agent Framework - A modular, pluggable framework for building multi-agent AI systems with dynamic DAG orchestration, context management, and memory persistence. |
| [DRDRDRRDDRDR/cor3-fleet](https://github.com/DRDRDRRDDRDR/cor3-fleet) | 0 | MITNC-1.0 | confirmed | Rust | COR3 fleet automation: Rust gateway, planner and distributed browser nodes |
| [DreamOfXM/diskwise](https://github.com/DreamOfXM/diskwise) | — | MITNC-1.1 | declared | — | — |
| [drgtdrgtgsd/ghn-ui](https://github.com/drgtdrgtgsd/ghn-ui) | — | MITNC-1.0 | confirmed | — | — |
| [DrNetzach/aegis-arl](https://github.com/DrNetzach/aegis-arl) | — | MITNC-1.1 | confirmed | — | — |
| [DrNetzach/astra-rendergrid](https://github.com/DrNetzach/astra-rendergrid) | — | MITNC-1.1 | confirmed | — | — |
| [DrNetzach/dsh-claude-sim](https://github.com/DrNetzach/dsh-claude-sim) | — | MITNC-1.1 | confirmed | — | — |
| [DrNetzach/dsh-human-agent](https://github.com/DrNetzach/dsh-human-agent) | — | MITNC-1.1 | confirmed | — | — |
| [DrNetzach/dshdive](https://github.com/DrNetzach/dshdive) | — | MITNC-1.1 | confirmed | — | — |
| [DT-Foss/octonion-e6-quotient-rank](https://github.com/DT-Foss/octonion-e6-quotient-rank) | — | MITNC-1.0 | confirmed | — | — |
| [DT27/72crm-11.0-web](https://github.com/DT27/72crm-11.0-web) | — | MITNC-1.0 | declared | — | — |
| [Duby67/AgentFleex](https://github.com/Duby67/AgentFleex) | 0 | MITNC-1.0 | declared | Python | — |
| [Eas00000n/OpenFish](https://github.com/Eas00000n/OpenFish) | — | MITNC-1.0 | confirmed | — | — |
| [EAterminator/clip-project](https://github.com/EAterminator/clip-project) | 0 | MITNC-1.0 | confirmed | Jupyter Notebook | Clip Project |
| [EAterminator/HumanPercepFigures](https://github.com/EAterminator/HumanPercepFigures) | 0 | MITNC-1.0 | confirmed | — | — |
| [EBA-AI/auto-house](https://github.com/EBA-AI/auto-house) | — | MITNC-1.1 | confirmed | — | — |
| [ed2k/bid](https://github.com/ed2k/bid) | — | MITNC-1.0 | confirmed | — | — |
| [ed2k/bridge](https://github.com/ed2k/bridge) | — | MITNC-1.0 | confirmed | — | — |
| [eddgd357/aegis-db](https://github.com/eddgd357/aegis-db) | — | MITNC-1.0 | confirmed | — | — |
| [Edwardd02/inlook](https://github.com/Edwardd02/inlook) | — | MITNC-1.0 | declared | — | — |
| [edwardxu0/AdaGDVB](https://github.com/edwardxu0/AdaGDVB) | 0 | MITNC-1.0 | confirmed | Python | AdaGDVB\| Adaptive Benchmark Generation for DNN Verification |
| [EdwardYuan/GoGameServer](https://github.com/EdwardYuan/GoGameServer) | — | MITNC-1.1 | confirmed | — | — |
| [edwinavalos/recipe-mcp](https://github.com/edwinavalos/recipe-mcp) | 0 | MITNC-1.0 | confirmed | Python | NYT Cooking recipe extraction MCP server using Playwright automation |
| [EgolOS/gokturk-klavye-public](https://github.com/EgolOS/gokturk-klavye-public) | 0 | MITNC-1.0 | declared | Python | Göktürk (Orkhon) alfabesi için FUTO Keyboard yerleşimi — Türkçe F klavye mantığı, 42/42 doğrulamalı (MIT) |
| [ehmo/imsg](https://github.com/ehmo/imsg) | — | MITNC-1.0 | declared | — | — |
| [elhenro/Chat-Cat](https://github.com/elhenro/Chat-Cat) | — | MITNC-1.1 | confirmed | — | — |
| [elhenro/hermes-pg](https://github.com/elhenro/hermes-pg) | — | MITNC-1.1 | confirmed | — | — |
| [elhenro/memhog](https://github.com/elhenro/memhog) | — | MITNC-1.1 | confirmed | — | — |
| [elhenro/ssh-tarpit-reporter](https://github.com/elhenro/ssh-tarpit-reporter) | — | MITNC-1.1 | declared | — | — |
| [elhenro/under-construction](https://github.com/elhenro/under-construction) | — | MITNC-1.1 | confirmed | — | — |
| [elhenro/venus-heretic](https://github.com/elhenro/venus-heretic) | — | MITNC-1.1 | declared | — | — |
| [elhenro/wifeye](https://github.com/elhenro/wifeye) | — | MITNC-1.1 | confirmed | — | — |
| [eli32-vlc/mitnc-strict](https://github.com/eli32-vlc/mitnc-strict) | — | MITNC-1.0 | declared | — | — |
| [elijah7x/theme-opendian](https://github.com/elijah7x/theme-opendian) | — | MITNC-1.0 | declared | — | — |
| [EliotOK/agy-context-guard](https://github.com/EliotOK/agy-context-guard) | — | MITNC-1.0 | declared | — | — |
| [ElXreno/caldera](https://github.com/ElXreno/caldera) | 0 | MITNC-1.1 | confirmed | Rust | Single-process pure-Rust CUDA inference engine for NVIDIA Blackwell SM120 |
| [EMERLADD/proot-distro-nolib](https://github.com/EMERLADD/proot-distro-nolib) | — | MITNC-1.0 | declared | — | — |
| [EmpressVera/Media-Scout](https://github.com/EmpressVera/Media-Scout) | — | MITNC-1.0 | confirmed | — | — |
| [emsi/RemoteComander](https://github.com/emsi/RemoteComander) | — | MITNC-1.0 | declared | — | — |
| [EndIessRain/endiessrain](https://github.com/EndIessRain/endiessrain) | 0 | MITNC-1.0 | declared | — | — |
| [EnkanSakura/Bangumi-ark](https://github.com/EnkanSakura/Bangumi-ark) | — | MITNC-1.0 | confirmed | — | — |
| [Epistememos/Z-CPY](https://github.com/Epistememos/Z-CPY) | — | MITNC-1.1 | confirmed | — | — |
| [epsilon-records/epsilon-common](https://github.com/epsilon-records/epsilon-common) | 0 | MITNC-1.0 | confirmed | C++ | — |
| [epsilon-records/epsilon-jumpthru](https://github.com/epsilon-records/epsilon-jumpthru) | 0 | MITNC-1.0 | declared | Rust | — |
| [epsilon-records/epsilonkit-web](https://github.com/epsilon-records/epsilonkit-web) | 0 | MITNC-1.0 | confirmed | HTML | — |
| [epsilon-records/raykit](https://github.com/epsilon-records/raykit) | 0 | MITNC-1.0 | declared | Rust | RayKit is a high-performance ray tracing engine written in Rust, featuring physically based lighting, recursive reflections and refractions, Wavefront OBJ support, BVH acceleration, and parallel 4K rendering. |
| [Epsilon07Lab/black-iron-lord](https://github.com/Epsilon07Lab/black-iron-lord) | 0 | MITNC-1.0 | confirmed | GDScript | 《黑铁领主》— 奇幻黑铁时代蜂窝六边形地图文字模拟经营与大战略开源桌面游戏 |
| [epsilonlabs-co/epsilon-common](https://github.com/epsilonlabs-co/epsilon-common) | — | MITNC-1.0 | confirmed | — | — |
| [epsilonlabs-co/raykit](https://github.com/epsilonlabs-co/raykit) | — | MITNC-1.0 | declared | — | — |
| [erebuskaimoros/boonetools](https://github.com/erebuskaimoros/boonetools) | 0 | MITNC-1.0 | declared | JavaScript | Public THORChain tooling site for BooneTools dashboards, analytics, and app-layer fee-flow tracking. |
| [Eric-kbo/AicialNote](https://github.com/Eric-kbo/AicialNote) | — | MITNC-1.0 | confirmed | — | — |
| [EricFeng9/research-with-agents](https://github.com/EricFeng9/research-with-agents) | — | MITNC-1.1 | confirmed | — | — |
| [EricFeng9/whoami](https://github.com/EricFeng9/whoami) | — | MITNC-1.1 | confirmed | — | — |
| [EricSolshkov/currente-calamo](https://github.com/EricSolshkov/currente-calamo) | 0 | MITNC-1.0 | confirmed | C# | — |
| [EricSolshkov/Tag-it](https://github.com/EricSolshkov/Tag-it) | 0 | MITNC-1.0 | confirmed | Java | — |
| [erogol/claude-bypass-root](https://github.com/erogol/claude-bypass-root) | 0 | MITNC-1.0 | declared | Shell | — |
| [erogol/ComputerVisionPrimitives](https://github.com/erogol/ComputerVisionPrimitives) | 0 | MITNC-1.0 | declared | C | CV primitive implamantation for learning |
| [erogol/myBashScripts](https://github.com/erogol/myBashScripts) | 0 | MITNC-1.0 | declared | Shell | — |
| [ErrorCodeEverywhere/adaptive-ocr-lite](https://github.com/ErrorCodeEverywhere/adaptive-ocr-lite) | — | MITNC-1.0 | declared | — | — |
| [ERX399/frontend](https://github.com/ERX399/frontend) | 0 | MITNC-1.0 | declared | TypeScript | 夏之博客主站前端（Vite + React Router 7） |
| [esch30636/AIWorkMonitor](https://github.com/esch30636/AIWorkMonitor) | 0 | MITNC-1.0 | declared | Python | — |
| [esch30636/BorlandCpp3.1](https://github.com/esch30636/BorlandCpp3.1) | 0 | MITNC-1.0 | confirmed | — | — |
| [esch30636/CSIG-VI](https://github.com/esch30636/CSIG-VI) | 0 | MITNC-1.0 | confirmed | Python | 2025年“CAS”影像算法技术竞赛参赛项目。包含三种针对低光照图像增强的模型变体，涵盖从无监督到全监督的各类方法。目标硬件：RTX 4060 8GB显存；环境配置：PyTorch 2.0.1 搭配 CUDA 11.7/11.8。 |
| [esch30636/Elite_race](https://github.com/esch30636/Elite_race) | 0 | MITNC-1.0 | confirmed | C++ | — |
| [esch30636/nature2](https://github.com/esch30636/nature2) | 0 | MITNC-1.0 | confirmed | Python | 该框架利用 PyTorch 和 Gymnasium Arcade Learning Environment (ALE)，复现了算法的核心组件，包括经验回放（experience replay）、目标网络稳定化（target network stabilization）、帧预处理流水线（frame preprocessing pipelines）以及 Huber 损失优化（Huber loss optimization） |
| [esch30636/ShennongAeroPulse](https://github.com/esch30636/ShennongAeroPulse) | — | MITNC-1.0 | confirmed | — | — |
| [esch30636/ShennongLeicaMomentLSP](https://github.com/esch30636/ShennongLeicaMomentLSP) | — | MITNC-1.0 | confirmed | — | — |
| [esch30636/TIDN](https://github.com/esch30636/TIDN) | 0 | MITNC-1.0 | confirmed | Python | — |
| [Eta06/EMDA-DB](https://github.com/Eta06/EMDA-DB) | 0 | MITNC-1.0 | declared | Rust | — |
| [Eta06/kekstra](https://github.com/Eta06/kekstra) | 0 | MITNC-1.0 | confirmed | Python | Kekstra reklamı hikaye senaryosu |
| [ETHAN3113X/patch-handoff](https://github.com/ETHAN3113X/patch-handoff) | 0 | MITNC-1.0 | declared | Python | An independent review gate for AI-written code. Check Claude Code changes, approve the exact patch with Codex review, and verify what ships. Includes an MITNC guide. |
| [ethanyanjiali/Mai](https://github.com/ethanyanjiali/Mai) | — | MITNC-1.0 | confirmed | — | — |
| [ethanyanjiali/minChatGPT](https://github.com/ethanyanjiali/minChatGPT) | — | MITNC-1.0 | confirmed | — | — |
| [Ethkuil/lab](https://github.com/Ethkuil/lab) | — | MITNC-1.0 | confirmed | — | — |
| [eugmars825/eugmars825.github.io](https://github.com/eugmars825/eugmars825.github.io) | 0 | MITNC-1.0 | declared | HTML | Projects by eugmars825 — Transit ETA, Cinema Preview HK, STILL (MITNC-1.0) |
| [EurekaKK/Yaji](https://github.com/EurekaKK/Yaji) | — | MITNC-1.1 | confirmed | — | — |
| [everest-an/mdhub](https://github.com/everest-an/mdhub) | 0 | MITNC-1.0 | confirmed | HTML | AI knowledge base for teams without GitHub: automatic versions, review & publish, cited AI answers, PDF/Office import-export; live product at app.mdhub.md/workspace/. |
| [ExplodeCode6324/secretary-rust-core](https://github.com/ExplodeCode6324/secretary-rust-core) | 0 | MITNC-1.0 | declared | — | Secretary 的 Rust 重构仓库，旨在打造持续存在型的个人秘书。 |
| [exposir/exposir.github.io](https://github.com/exposir/exposir.github.io) | — | MITNC-1.1 | confirmed | — | — |
| [exposir/FrontEnd-Interview-Handbook](https://github.com/exposir/FrontEnd-Interview-Handbook) | — | MITNC-1.1 | confirmed | — | — |
| [exposir/taro-demo](https://github.com/exposir/taro-demo) | — | MITNC-1.1 | confirmed | — | — |
| [exposir/TIL](https://github.com/exposir/TIL) | — | MITNC-1.1 | confirmed | — | — |
| [exrector/muse-gadget-ios](https://github.com/exrector/muse-gadget-ios) | — | MITNC-1.0 | confirmed | — | — |
| [extremecodetv/rainy75-predict](https://github.com/extremecodetv/rainy75-predict) | — | MITNC-1.0 | confirmed | — | — |
| [exusiaiwei/astrbot_plugin_guild_hub](https://github.com/exusiaiwei/astrbot_plugin_guild_hub) | 0 | MITNC-1.0 | declared | Python | — |
| [exusiaiwei/cc-channel-hub](https://github.com/exusiaiwei/cc-channel-hub) | 0 | MITNC-1.0 | confirmed | TypeScript | 基于 Claude Code Channels 的远程管理系统 — Web Hub + 墨水屏 PWA |
| [exusiaiwei/craft-fonts](https://github.com/exusiaiwei/craft-fonts) | 0 | MITNC-1.0 | declared | Python | — |
| [exusiaiwei/novelai-proxy-hub](https://github.com/exusiaiwei/novelai-proxy-hub) | 0 | MITNC-1.0 | declared | Vue | — |
| [exusiaiwei/polyphony](https://github.com/exusiaiwei/polyphony) | 0 | MITNC-1.0 | confirmed | TypeScript | — |
| [exusiaiwei/zotero-bridge](https://github.com/exusiaiwei/zotero-bridge) | 0 | MITNC-1.0 | declared | JavaScript | Agent-friendly CLI for Zotero via JS Bridge. Clean JSON, always. |
| [f0nwa/oh-my-boot_](https://github.com/f0nwa/oh-my-boot_) | — | MITNC-1.1 | confirmed | — | — |
| [fanfeng777/Undertale-Journey-Plus](https://github.com/fanfeng777/Undertale-Journey-Plus) | 0 | MITNC-1.0 | declared | C# | Journey Plus v1 · 《UNDERTALE》非官方免费 Mod。切换快走、返回存档点、自动翻页和对话快放。支持键盘与手柄。Windows 10 / 11 x64 · Unofficial mod with an offline installer. |
| [fangvv/CDNSR](https://github.com/fangvv/CDNSR) | — | MITNC-1.1 | declared | — | — |
| [fangvv/CPSCA](https://github.com/fangvv/CPSCA) | — | MITNC-1.1 | declared | — | — |
| [fangvv/EdgeDI](https://github.com/fangvv/EdgeDI) | — | MITNC-1.1 | declared | — | — |
| [fangvv/EdgeKE](https://github.com/fangvv/EdgeKE) | — | MITNC-1.1 | declared | — | — |
| [fangvv/EdgeLD](https://github.com/fangvv/EdgeLD) | — | MITNC-1.1 | declared | — | — |
| [fangvv/ElasticNetADMM](https://github.com/fangvv/ElasticNetADMM) | — | MITNC-1.1 | declared | — | — |
| [fangvv/Homepage](https://github.com/fangvv/Homepage) | — | MITNC-1.1 | declared | — | — |
| [fangvv/HWGNAS](https://github.com/fangvv/HWGNAS) | — | MITNC-1.1 | declared | — | — |
| [fangvv/ILMIL](https://github.com/fangvv/ILMIL) | — | MITNC-1.1 | declared | — | — |
| [fangvv/JMDC](https://github.com/fangvv/JMDC) | — | MITNC-1.1 | declared | — | — |
| [fangvv/LassoADMM](https://github.com/fangvv/LassoADMM) | — | MITNC-1.1 | declared | — | — |
| [fangvv/MTACP](https://github.com/fangvv/MTACP) | — | MITNC-1.1 | declared | — | — |
| [fangvv/PdfAutoRenameTools](https://github.com/fangvv/PdfAutoRenameTools) | — | MITNC-1.1 | declared | — | — |
| [fangvv/RTFD-Dataset](https://github.com/fangvv/RTFD-Dataset) | — | MITNC-1.1 | declared | — | — |
| [fangvv/SPBFT](https://github.com/fangvv/SPBFT) | — | MITNC-1.1 | declared | — | — |
| [fangvv/TLEE](https://github.com/fangvv/TLEE) | — | MITNC-1.1 | declared | — | — |
| [fangvv/UAV-DDPG](https://github.com/fangvv/UAV-DDPG) | — | MITNC-1.1 | declared | — | — |
| [fangvv/VN-MADDPG](https://github.com/fangvv/VN-MADDPG) | — | MITNC-1.1 | declared | — | — |
| [FangWHao/meow-scale](https://github.com/FangWHao/meow-scale) | 0 | MITNC-1.0 | confirmed | JavaScript | — |
| [fanshu-520/oci-a1-hunter](https://github.com/fanshu-520/oci-a1-hunter) | — | MITNC-1.0 | confirmed | — | — |
| [fastapi-admin/fastapi-admin](https://github.com/fastapi-admin/fastapi-admin) | — | MITNC-1.0 | confirmed | — | — |
| [fastapi-admin/fastapi-admin.github.io](https://github.com/fastapi-admin/fastapi-admin.github.io) | — | MITNC-1.0 | confirmed | — | — |
| [FatFishShizuku/shizuku-github](https://github.com/FatFishShizuku/shizuku-github) | 0 | MITNC-1.0 | declared | — | 雫酱在 DSH 上用的 GitHub 操作 skill：双身份、代理、建仓推送与红线（MITNC-1.0） |
| [fatihaziz/dotenv-slack](https://github.com/fatihaziz/dotenv-slack) | 0 | MITNC-1.0 | confirmed | JavaScript | send message to team about env file apps |
| [fatihaziz/node-clinic-simple](https://github.com/fatihaziz/node-clinic-simple) | 0 | MITNC-1.0 | confirmed | — | just for issue debug |
| [fatihaziz/timberborn-mod-doctor](https://github.com/fatihaziz/timberborn-mod-doctor) | 0 | MITNC-1.0 | confirmed | Python | Single-file Timberborn mod crash triage: reads crash reports, names the culprit mod, safely disables/dedups it, with a clickable terminal UI. |
| [fatihaziz/wanna-codeit](https://github.com/fatihaziz/wanna-codeit) | 0 | MITNC-1.0 | confirmed | — | — |
| [fayaz07/commit45](https://github.com/fayaz07/commit45) | 0 | MITNC-1.0 | confirmed | JavaScript | — |
| [fbhou/HBRTGWSimulator](https://github.com/fbhou/HBRTGWSimulator) | — | MITNC-1.0 | confirmed | — | — |
| [fbj2333/ShellOrScreen](https://github.com/fbj2333/ShellOrScreen) | 0 | MITNC-1.0 | declared | Python | Shell or Screen? Benchmarking Personal Assistant Agents on a Computer in Use |
| [fcescob/eqfind](https://github.com/fcescob/eqfind) | — | MITNC-1.0 | declared | — | — |
| [fdb02983rhy/Daihatsu-hackathon-2026](https://github.com/fdb02983rhy/Daihatsu-hackathon-2026) | 0 | MITNC-1.0 | confirmed | Jupyter Notebook | — |
| [fdb02983rhy/dify-deep-research](https://github.com/fdb02983rhy/dify-deep-research) | — | MITNC-1.0 | confirmed | — | — |
| [fdb02983rhy/dify-think-plugin](https://github.com/fdb02983rhy/dify-think-plugin) | — | MITNC-1.0 | confirmed | — | — |
| [fdb02983rhy/ERNIE-AI-hackathon-2025](https://github.com/fdb02983rhy/ERNIE-AI-hackathon-2025) | — | MITNC-1.0 | confirmed | — | — |
| [fdb02983rhy/liquid-ai-hackathon-2025](https://github.com/fdb02983rhy/liquid-ai-hackathon-2025) | — | MITNC-1.0 | confirmed | — | — |
| [fdb02983rhy/meta-hackathon-2025](https://github.com/fdb02983rhy/meta-hackathon-2025) | — | MITNC-1.0 | confirmed | — | — |
| [fdb02983rhy/TTD-DR-Dify](https://github.com/fdb02983rhy/TTD-DR-Dify) | — | MITNC-1.0 | confirmed | — | — |
| [Federation-Quartermaster/Federation-Quartermaster.github.io](https://github.com/Federation-Quartermaster/Federation-Quartermaster.github.io) | — | MITNC-1.1 | confirmed | — | — |
| [FeiLiuEM/gene_sequence_extractor](https://github.com/FeiLiuEM/gene_sequence_extractor) | 0 | MITNC-1.1 | confirmed | Python | — |
| [FeiLiuEM/pdf2markdown](https://github.com/FeiLiuEM/pdf2markdown) | 0 | MITNC-1.1 | confirmed | Python | — |
| [Felix-Theodore-Zeng/Guanlan](https://github.com/Felix-Theodore-Zeng/Guanlan) | — | MITNC-1.1 | confirmed | — | — |
| [ferstar/ace-wrapper](https://github.com/ferstar/ace-wrapper) | — | MITNC-1.1 | declared | — | — |
| [ferstar/blog](https://github.com/ferstar/blog) | — | MITNC-1.1 | declared | — | — |
| [ferstar/dockers](https://github.com/ferstar/dockers) | — | MITNC-1.1 | declared | — | — |
| [ferstar/fb-uploader](https://github.com/ferstar/fb-uploader) | — | MITNC-1.1 | declared | — | — |
| [ferstar/my-agent-skills](https://github.com/ferstar/my-agent-skills) | — | MITNC-1.1 | declared | — | — |
| [ferstar/pot-app-recognize-plugin-rapid-py](https://github.com/ferstar/pot-app-recognize-plugin-rapid-py) | — | MITNC-1.1 | declared | — | — |
| [ferstar/wf](https://github.com/ferstar/wf) | — | MITNC-1.1 | declared | — | — |
| [ff66ccff/examloop-copy-paste-unlock](https://github.com/ff66ccff/examloop-copy-paste-unlock) | 0 | MITNC-1.1 | confirmed | JavaScript | — |
| [fffllight/MaaEnd-CyanCloudWeb](https://github.com/fffllight/MaaEnd-CyanCloudWeb) | 0 | MITNC-1.0 | declared | Python | Cyan 自用 MaaEnd 云网页版覆盖层：28 节点覆盖 + 转向适配器 runner（MITNC-1.0，不含 MaaEnd 本体） |
| [fffuuufffuuu/Drop-Share](https://github.com/fffuuufffuuu/Drop-Share) | — | MITNC-1.1 | confirmed | — | — |
| [fg-lab-404/git-wt](https://github.com/fg-lab-404/git-wt) | — | MITNC-1.1 | confirmed | — | — |
| [Fihag/TokenGacha-Enhanced](https://github.com/Fihag/TokenGacha-Enhanced) | 0 | MITNC-1.1 | confirmed | HTML | TokenGacha · LLM API 抽卡模拟器 - 按 Artificial Analysis 智能指数分档的盲盒游戏 |
| [filip-rs/megabonk-ios](https://github.com/filip-rs/megabonk-ios) | 0 | MITNC-1.0 | confirmed | C# | Project for making Megabonk run on iOS |
| [finall1008/hyper-bypass](https://github.com/finall1008/hyper-bypass) | — | MITNC-1.0 | declared | — | — |
| [finall1008/HyperAiNotificationCloud](https://github.com/finall1008/HyperAiNotificationCloud) | — | MITNC-1.0 | confirmed | — | — |
| [finall1008/HyperGlass](https://github.com/finall1008/HyperGlass) | — | MITNC-1.0 | confirmed | — | — |
| [finall1008/rear-card-modules](https://github.com/finall1008/rear-card-modules) | — | MITNC-1.0 | confirmed | — | — |
| [finall1008/rear-card-text](https://github.com/finall1008/rear-card-text) | — | MITNC-1.0 | confirmed | — | — |
| [finall1008/xiaomi-backscreen-maimai-profile](https://github.com/finall1008/xiaomi-backscreen-maimai-profile) | — | MITNC-1.0 | confirmed | — | — |
| [Fixbound/TabWeaver-Releases](https://github.com/Fixbound/TabWeaver-Releases) | — | MITNC-1.1 | confirmed | — | — |
| [FlapPearLabs/agent-engineering-governance](https://github.com/FlapPearLabs/agent-engineering-governance) | — | MITNC-1.0 | declared | — | — |
| [Fleeting-Starfall/hcax](https://github.com/Fleeting-Starfall/hcax) | — | MITNC-1.1 | confirmed | — | — |
| [flipphillips/brownieCam](https://github.com/flipphillips/brownieCam) | — | MITNC-1.1 | confirmed | — | — |
| [flipphillips/experiment-template](https://github.com/flipphillips/experiment-template) | — | MITNC-1.1 | confirmed | — | — |
| [flipphillips/flipphillips.com](https://github.com/flipphillips/flipphillips.com) | — | MITNC-1.1 | confirmed | — | — |
| [flipphillips/mitsuba-template](https://github.com/flipphillips/mitsuba-template) | — | MITNC-1.1 | confirmed | — | — |
| [flipphillips/mma-template](https://github.com/flipphillips/mma-template) | — | MITNC-1.1 | confirmed | — | — |
| [flipphillips/NamesCheck](https://github.com/flipphillips/NamesCheck) | — | MITNC-1.1 | confirmed | — | — |
| [flipphillips/p4bot](https://github.com/flipphillips/p4bot) | — | MITNC-1.1 | confirmed | — | — |
| [flipphillips/SphereMesh](https://github.com/flipphillips/SphereMesh) | — | MITNC-1.1 | confirmed | — | — |
| [flipphillips/tidal](https://github.com/flipphillips/tidal) | — | MITNC-1.1 | confirmed | — | — |
| [flipphillips/wl-template](https://github.com/flipphillips/wl-template) | — | MITNC-1.1 | confirmed | — | — |
| [Fly0307/mobile-gui-bundle](https://github.com/Fly0307/mobile-gui-bundle) | 0 | MITNC-1.0 | declared | Python | — |
| [Fly0307/penglai-docs](https://github.com/Fly0307/penglai-docs) | 0 | MITNC-1.0 | declared | Python | — |
| [Fly0307/penglai-docs-zh](https://github.com/Fly0307/penglai-docs-zh) | 0 | MITNC-1.0 | declared | Python | — |
| [flycloudW/paper-pane](https://github.com/flycloudW/paper-pane) | — | MITNC-1.0 | confirmed | — | — |
| [flyfish1097292931-png/flyfishEmotion](https://github.com/flyfish1097292931-png/flyfishEmotion) | 0 | MITNC-1.0 | declared | Python | Portable bilingual emotional decision-bias layer for AI agent writing, fiction and academic exposition. MITNC-1.0. |
| [flyfish1097292931-png/flyfishHep](https://github.com/flyfish1097292931-png/flyfishHep) | 0 | MITNC-1.0 | declared | Python | Portable high-energy theory research workflows, explicit local calculations and auditable evidence. MITNC-1.0; alpha. |
| [flynnluo/agy-orbit](https://github.com/flynnluo/agy-orbit) | — | MITNC-1.1 | confirmed | — | — |
| [flynnluo/pi-slice](https://github.com/flynnluo/pi-slice) | — | MITNC-1.1 | confirmed | — | — |
| [focus000/.vim](https://github.com/focus000/.vim) | — | MITNC-1.0 | declared | — | — |
| [focus000/roomplan-editor](https://github.com/focus000/roomplan-editor) | — | MITNC-1.0 | declared | — | — |
| [Force1ess/MacTV](https://github.com/Force1ess/MacTV) | — | MITNC-1.1 | declared | — | — |
| [Force1ess/MacTV-Plugins](https://github.com/Force1ess/MacTV-Plugins) | — | MITNC-1.1 | declared | — | — |
| [Fortuna-is-good/rust-rewrite-bible](https://github.com/Fortuna-is-good/rust-rewrite-bible) | — | MITNC-1.0 | declared | — | — |
| [Fourier7754/AsymFormer](https://github.com/Fourier7754/AsymFormer) | — | MITNC-1.0 | confirmed | — | — |
| [FoxSensei001/iwara-enhanced](https://github.com/FoxSensei001/iwara-enhanced) | — | MITNC-1.1 | declared | — | — |
| [FoxSensei001/LoveIwara](https://github.com/FoxSensei001/LoveIwara) | — | MITNC-1.1 | confirmed | — | — |
| [fpc26/KosmoStream](https://github.com/fpc26/KosmoStream) | — | MITNC-1.1 | confirmed | — | — |
| [fr4gments/cairn](https://github.com/fr4gments/cairn) | — | MITNC-1.1 | confirmed | — | — |
| [FRANK-learn/GeoBridge](https://github.com/FRANK-learn/GeoBridge) | — | MITNC-1.0 | declared | — | — |
| [franvz9/Rime_vision](https://github.com/franvz9/Rime_vision) | — | MITNC-1.1 | confirmed | — | — |
| [freanocank/dsh-codex-import](https://github.com/freanocank/dsh-codex-import) | — | MITNC-1.0 | confirmed | — | — |
| [freanocank/wechat-data-export](https://github.com/freanocank/wechat-data-export) | — | MITNC-1.0 | confirmed | — | — |
| [freanocank/xbench-fp-filter](https://github.com/freanocank/xbench-fp-filter) | — | MITNC-1.0 | confirmed | — | — |
| [Fuck-GH-Admin/SOC-Assessment](https://github.com/Fuck-GH-Admin/SOC-Assessment) | — | MITNC-1.0 | declared | — | — |
| [FujoJTOP/G-FORT-Sigma-ProjectT](https://github.com/FujoJTOP/G-FORT-Sigma-ProjectT) | 0 | MITNC-1.0 | confirmed | Python | G-FORT-Sigma: 41.47B Local-PC Multimodal Proto-AGI Kernel (87 Lean 4.36.0 theorems, Milestones A-J, Emergence Limits papers) |
| [funfun-run/dance-scoring-system](https://github.com/funfun-run/dance-scoring-system) | — | MITNC-1.0 | confirmed | — | — |
| [FunnelCakes/deepseek-harness-android](https://github.com/FunnelCakes/deepseek-harness-android) | — | MITNC-1.0 | confirmed | — | — |
| [FunnymeowwooV0/star-observatory](https://github.com/FunnymeowwooV0/star-observatory) | — | MITNC-1.0 | declared | — | — |
| [furnianchu/ascii-full](https://github.com/furnianchu/ascii-full) | — | MITNC-1.1 | confirmed | — | — |
| [fuuhoo/gopeed-extension-m3u8download](https://github.com/fuuhoo/gopeed-extension-m3u8download) | — | MITNC-1.1 | confirmed | — | — |
| [fuuhoo/mtforjd](https://github.com/fuuhoo/mtforjd) | — | MITNC-1.1 | confirmed | — | — |
| [fuuhoo/sw-mybaits-plus-enhance](https://github.com/fuuhoo/sw-mybaits-plus-enhance) | — | MITNC-1.1 | confirmed | — | — |
| [fx-selfware/task-app](https://github.com/fx-selfware/task-app) | 0 | MITNC-1.0 | declared | TypeScript | — |
| [Fxhbm/Codex-TokenLens](https://github.com/Fxhbm/Codex-TokenLens) | 0 | MITNC-1.0 | confirmed | C# | Windows 上的 Codex Token 实时监视器，按项目和对话统计用量、估算耗尽时间并提醒额度重置。 |
| [fxzer/fxr-cli](https://github.com/fxzer/fxr-cli) | 0 | MITNC-1.0 | confirmed | JavaScript | — |
| [fxzer/nuxt-content-demo](https://github.com/fxzer/nuxt-content-demo) | 0 | MITNC-1.0 | confirmed | Vue | Nuxt-Content-Demo |
| [fxzer/shadcnui-react-startar](https://github.com/fxzer/shadcnui-react-startar) | 0 | MITNC-1.0 | confirmed | TypeScript | — |
| [fxzer/utils](https://github.com/fxzer/utils) | 0 | MITNC-1.0 | confirmed | TypeScript | Opinionated collection of common JavaScript / TypeScript utils by @fxzer |
| [fxzer/webcontainers-vue-demo](https://github.com/fxzer/webcontainers-vue-demo) | 0 | MITNC-1.0 | confirmed | Vue | — |
| [fxzjshm/rfsoc_data_acquisition](https://github.com/fxzjshm/rfsoc_data_acquisition) | 0 | MITNC-1.0 | declared | C | Data acquisition system of 21CMA. arXiv: 2607.01975 |
| [fyihang/StardewValleyTool](https://github.com/fyihang/StardewValleyTool) | — | MITNC-1.0 | declared | — | — |
| [fzdwx/rex-board](https://github.com/fzdwx/rex-board) | — | MITNC-1.0 | confirmed | — | — |
| [Gabfuwak/lambda-m](https://github.com/Gabfuwak/lambda-m) | — | MITNC-1.1 | confirmed | — | — |
| [Gabriel-1023/drugbox-python](https://github.com/Gabriel-1023/drugbox-python) | — | MITNC-1.0 | declared | — | — |
| [gabrielmoreira/agent-skills-mirror](https://github.com/gabrielmoreira/agent-skills-mirror) | — | MITNC-1.0 | declared | — | — |
| [Galaxywine/ensocks](https://github.com/Galaxywine/ensocks) | 0 | MITNC-1.0 | confirmed | Go | Standalone high-performance userspace SOCKS5 proxy for Enlink / SwordAgent / EnAgent / EnApp campus VPN tunnels (gVisor netstack, Passkey auth, DNS cache) |
| [gaspolymerase/biomanager](https://github.com/gaspolymerase/biomanager) | — | MITNC-1.0 | confirmed | — | — |
| [GboyCode/CodexAuth](https://github.com/GboyCode/CodexAuth) | — | MITNC-1.1 | confirmed | — | — |
| [GboyCode/Vidnote](https://github.com/GboyCode/Vidnote) | — | MITNC-1.1 | confirmed | — | — |
| [GCChen97/torch_gmm](https://github.com/GCChen97/torch_gmm) | 0 | MITNC-1.0 | declared | Python | For aggregation over Gaussian Mixture Model or Gaussian Occupancy Field. Used by GNFormer. |
| [geekgil/whatsapp-widget](https://github.com/geekgil/whatsapp-widget) | — | MITNC-1.0 | declared | — | — |
| [Geng-zy/homebrew-tap](https://github.com/Geng-zy/homebrew-tap) | — | MITNC-1.1 | declared | — | — |
| [Geng-zy/Kith-server](https://github.com/Geng-zy/Kith-server) | — | MITNC-1.1 | declared | — | — |
| [GeorgeMunday/trending.md](https://github.com/GeorgeMunday/trending.md) | — | MITNC-1.1 | declared | — | — |
| [geul-org/geul-org](https://github.com/geul-org/geul-org) | — | MITNC-1.1 | confirmed | — | — |
| [geul-org/sidx](https://github.com/geul-org/sidx) | — | MITNC-1.1 | confirmed | — | — |
| [geul-org/silk](https://github.com/geul-org/silk) | — | MITNC-1.1 | confirmed | — | — |
| [gfgghgftgffg/rayneo-io-amox-assistant](https://github.com/gfgghgftgffg/rayneo-io-amox-assistant) | 0 | MITNC-1.0 | confirmed | TypeScript | 小莫助手 · 雷鸟 iO 眼镜上的个人 AI 助手。基于官方 rApp SDK，支持 Orca Bot、连续语音对话和跨设备会话，无需刷机。 |
| [ggllzz04/route-guard](https://github.com/ggllzz04/route-guard) | — | MITNC-1.0 | confirmed | — | — |
| [GH-X-ST/Aeronautical-Engineering-Imperial](https://github.com/GH-X-ST/Aeronautical-Engineering-Imperial) | — | MITNC-1.0 | declared | — | — |
| [Ghost-chu/BR-DailyTaxEconomy](https://github.com/Ghost-chu/BR-DailyTaxEconomy) | — | MITNC-1.1 | confirmed | — | — |
| [Ghost-chu/BR-MineHunt](https://github.com/Ghost-chu/BR-MineHunt) | — | MITNC-1.1 | confirmed | — | — |
| [Ghost-chu/CrowdinCopyDeploy](https://github.com/Ghost-chu/CrowdinCopyDeploy) | — | MITNC-1.1 | confirmed | — | — |
| [Ghost-chu/CrowdinCopyDeploy-action](https://github.com/Ghost-chu/CrowdinCopyDeploy-action) | — | MITNC-1.1 | confirmed | — | — |
| [Ghost-chu/flarum-openai-content-audit](https://github.com/Ghost-chu/flarum-openai-content-audit) | — | MITNC-1.1 | confirmed | — | — |
| [Ghost-chu/NanoDownloader](https://github.com/Ghost-chu/NanoDownloader) | — | MITNC-1.1 | confirmed | — | — |
| [Ghost-chu/NanoDownloader-Server](https://github.com/Ghost-chu/NanoDownloader-Server) | — | MITNC-1.1 | confirmed | — | — |
| [Ghost-chu/SimpleReloadLib](https://github.com/Ghost-chu/SimpleReloadLib) | — | MITNC-1.1 | confirmed | — | — |
| [Ghost-chu/SimpleShowcase](https://github.com/Ghost-chu/SimpleShowcase) | — | MITNC-1.1 | confirmed | — | — |
| [Ghost-chu/SSGems](https://github.com/Ghost-chu/SSGems) | — | MITNC-1.1 | confirmed | — | — |
| [Ghostflamez/BiLiRevert](https://github.com/Ghostflamez/BiLiRevert) | — | MITNC-1.1 | confirmed | — | — |
| [Ghostflamez/schema-index](https://github.com/Ghostflamez/schema-index) | — | MITNC-1.1 | declared | — | — |
| [GhostXia/GX-Genesis](https://github.com/GhostXia/GX-Genesis) | 0 | MITNC-1.1 | confirmed | — | The epistemology and architecture of creating mathematical proofs, theories, and formal discovery tools (bilingual monograph). |
| [GhostXia/GX-Math](https://github.com/GhostXia/GX-Math) | 0 | MITNC-1.1 | confirmed | Lean | GX's mathematics repository. An index of mathematical notes and formal proofs in Lean. |
| [ghosty-11/vrchat-avatar-workshop](https://github.com/ghosty-11/vrchat-avatar-workshop) | — | MITNC-1.0 | confirmed | — | — |
| [giahymai/giahymai](https://github.com/giahymai/giahymai) | 0 | MITNC-1.0 | declared | Python | — |
| [gianged/portal-app](https://github.com/gianged/portal-app) | 0 | MITNC-1.0 | declared | Rust | — |
| [giftedunicorn/agilefant-docker](https://github.com/giftedunicorn/agilefant-docker) | 0 | MITNC-1.0 | confirmed | Shell | — |
| [giftedunicorn/sbai](https://github.com/giftedunicorn/sbai) | — | MITNC-1.0 | declared | — | — |
| [GiggleLiu/cryochamber](https://github.com/GiggleLiu/cryochamber) | — | MITNC-1.1 | confirmed | — | — |
| [giraphant/homebrew-tap](https://github.com/giraphant/homebrew-tap) | 0 | MITNC-1.0 | declared | Ruby | Homebrew tap for Dousha |
| [gjuoun/exchange-api](https://github.com/gjuoun/exchange-api) | — | MITNC-1.0 | confirmed | — | — |
| [glaszvf-web/mod-hanhua-methodology](https://github.com/glaszvf-web/mod-hanhua-methodology) | — | MITNC-1.0 | confirmed | — | — |
| [glichin/HR-Management-System](https://github.com/glichin/HR-Management-System) | — | MITNC-1.0 | confirmed | — | — |
| [gnulnx/flow-cad](https://github.com/gnulnx/flow-cad) | 0 | MITNC-1.0 | confirmed | Python | — |
| [GoatTech-42/easyeconomy](https://github.com/GoatTech-42/easyeconomy) | — | MITNC-1.0 | confirmed | — | — |
| [GodD6366/DeskFuse](https://github.com/GodD6366/DeskFuse) | — | MITNC-1.1 | confirmed | — | — |
| [GodisinHisHeaven/Route_master](https://github.com/GodisinHisHeaven/Route_master) | — | MITNC-1.0 | confirmed | — | — |
| [GodofTheFallen/AstrologyUndo](https://github.com/GodofTheFallen/AstrologyUndo) | — | MITNC-1.0 | declared | — | — |
| [GodofTheFallen/i18n-review-workbench](https://github.com/GodofTheFallen/i18n-review-workbench) | 0 | MITNC-1.0 | confirmed | Python | Zero-dependency AI-collaborative i18n localization & mobile/desktop web review workbench |
| [GodofTheFallen/TreeMaker](https://github.com/GodofTheFallen/TreeMaker) | 0 | MITNC-1.0 | confirmed | C++ | A C++ project for building random tree and export as text. |
| [GoJam11/LLMRelayService](https://github.com/GoJam11/LLMRelayService) | — | MITNC-1.0 | confirmed | — | — |
| [goldsheep3/star_course](https://github.com/goldsheep3/star_course) | 0 | MITNC-1.0 | declared | HTML | — |
| [goodwiins/NOUS-Research-Assistant](https://github.com/goodwiins/NOUS-Research-Assistant) | 0 | MITNC-1.0 | declared | Python | — |
| [Gorilla-Kevv/chat-record-analysis-skill](https://github.com/Gorilla-Kevv/chat-record-analysis-skill) | — | MITNC-1.1 | confirmed | — | — |
| [gotens87/ZeroG](https://github.com/gotens87/ZeroG) | — | MITNC-1.1 | confirmed | — | — |
| [gox147/Gox](https://github.com/gox147/Gox) | — | MITNC-1.0 | declared | — | — |
| [gracefullight/apple-intelligence-bridge](https://github.com/gracefullight/apple-intelligence-bridge) | 0 | MITNC-1.0 | confirmed | Swift | Lightweight zero-dependency Swift local OpenAI-compatible HTTP bridge for macOS Apple Intelligence (FoundationModels) |
| [gracefullight/DevToysPWA](https://github.com/gracefullight/DevToysPWA) | — | MITNC-1.0 | confirmed | — | — |
| [gracefullight/gosari-it](https://github.com/gracefullight/gosari-it) | 0 | MITNC-1.0 | confirmed | TypeScript | — |
| [gracefullight/phi-bridge](https://github.com/gracefullight/phi-bridge) | 0 | MITNC-1.0 | confirmed | C# | Local OpenAI-compatible HTTP bridge for Microsoft Windows AI on-device LanguageModel (Phi Silica / Aion Instruct) |
| [gracefullight/react-pwa-typescript-berry-starter](https://github.com/gracefullight/react-pwa-typescript-berry-starter) | — | MITNC-1.0 | confirmed | — | — |
| [gracefullight/rssify-ts](https://github.com/gracefullight/rssify-ts) | — | MITNC-1.0 | confirmed | — | — |
| [gracefullight/verdaccio-npm-registry-starter](https://github.com/gracefullight/verdaccio-npm-registry-starter) | — | MITNC-1.0 | confirmed | — | — |
| [greenfinchgreen-gif/qqread-dl](https://github.com/greenfinchgreen-gif/qqread-dl) | — | MITNC-1.1 | confirmed | — | — |
| [gregor-tokarev/blogoctopus](https://github.com/gregor-tokarev/blogoctopus) | 0 | MITNC-1.0 | confirmed | Vue | — |
| [gregor-tokarev/golang-fiber-todo](https://github.com/gregor-tokarev/golang-fiber-todo) | 0 | MITNC-1.0 | confirmed | Go | todo app with fiber gorm |
| [gregor-tokarev/gregor-tokarev](https://github.com/gregor-tokarev/gregor-tokarev) | 0 | MITNC-1.0 | confirmed | — | — |
| [gregor-tokarev/personal_site](https://github.com/gregor-tokarev/personal_site) | 0 | MITNC-1.0 | confirmed | EJS | — |
| [gregor-tokarev/personalsite](https://github.com/gregor-tokarev/personalsite) | 0 | MITNC-1.0 | confirmed | Astro | — |
| [gregor-tokarev/rushes](https://github.com/gregor-tokarev/rushes) | 0 | MITNC-1.0 | confirmed | Rust | Desktop production home for YouTube creators: plan videos, write scripts, edit with AI and upload. |
| [gridness/kplnc](https://github.com/gridness/kplnc) | 0 | MITNC-1.0 | declared | — | King Public License No Claude (KPLNC-1.0): MPL-2.0-derived file-level copyleft with verbatim MITNC No Claude Exclusion as Exhibit B |
| [grierj/fold](https://github.com/grierj/fold) | — | MITNC-1.0 | confirmed | — | — |
| [Groveer/zeno](https://github.com/Groveer/zeno) | — | MITNC-1.1 | declared | — | — |
| [gsakkaf93/nassila-web](https://github.com/gsakkaf93/nassila-web) | 0 | MITNC-1.1 | confirmed | MDX | — |
| [guanglioriki/tapnow-harness](https://github.com/guanglioriki/tapnow-harness) | 0 | MITNC-1.0 | declared | JavaScript | Unofficial TapNow harness: export saved prompts and manipulate canvas nodes with explicit commands. No built-in Agent. |
| [Guanzhw/agent-plugins](https://github.com/Guanzhw/agent-plugins) | 0 | MITNC-1.0 | declared | JavaScript | Cross-host plugin marketplace for Codex and Claude Code. |
| [guileen/anti-trace-browser](https://github.com/guileen/anti-trace-browser) | 0 | MITNC-1.0 | confirmed | JavaScript | — |
| [guileen/formal-math](https://github.com/guileen/formal-math) | 0 | MITNC-1.0 | confirmed | Lean | Machine-checked algebraic obstructions, rational Farkas refutations, explicit frontier constructions, and Bare Lean 4.36.0 kernel verifications. |
| [guileen/mioa-core](https://github.com/guileen/mioa-core) | 0 | MITNC-1.0 | confirmed | Zig | Shared Mioa runtime core and headless control service |
| [guillemettep-dot/smal-memory-llm](https://github.com/guillemettep-dot/smal-memory-llm) | — | MITNC-1.1 | confirmed | — | — |
| [gumustudio/XiaHuaAgentForGameDesigner](https://github.com/gumustudio/XiaHuaAgentForGameDesigner) | 0 | MITNC-1.0 | declared | JavaScript | 专为游戏策划打造的 AI Agent 桌面工作台 \| Game Design AI Workbench (DeepSeek Harness): 无损 Excel/OOXML 配表 × Univer × 知识库 × 流程图 × 浏览器 × UE/Unity/Godot/Cocos MCP（非商用源可用 · MITNC-1.0 NO CLAUDE · 商用需授权） |
| [gunchev/pi-provider-kit](https://github.com/gunchev/pi-provider-kit) | — | MITNC-1.0 | declared | — | — |
| [Gundoganfa/AuthBaseProject](https://github.com/Gundoganfa/AuthBaseProject) | 0 | MITNC-1.0 | declared | TypeScript | — |
| [gungnir-sanye/tee-attestation-extraction](https://github.com/gungnir-sanye/tee-attestation-extraction) | — | MITNC-1.0 | confirmed | — | — |
| [guohub8080/music12](https://github.com/guohub8080/music12) | — | MITNC-1.0 | confirmed | — | — |
| [GuqiGG/Bili-Space](https://github.com/GuqiGG/Bili-Space) | — | MITNC-1.0 | confirmed | — | — |
| [guyueyingmu/avbook](https://github.com/guyueyingmu/avbook) | — | MITNC-1.1 | confirmed | — | — |
| [guzb04/allocator](https://github.com/guzb04/allocator) | — | MITNC-1.1 | confirmed | — | — |
| [gy216/Flask-PythonCloudPan](https://github.com/gy216/Flask-PythonCloudPan) | — | MITNC-1.1 | confirmed | — | — |
| [GYiyouth/Gemini-Dancing-lolly](https://github.com/GYiyouth/Gemini-Dancing-lolly) | 0 | MITNC-1.0 | declared | — | Gemini-Dancing-lolly — 安全、纯静态的 Antigravity（AGY）原生深浅双模式 UI 主题插件（MITNC-1.0） |
| [H1W0XXX/minixiangqi](https://github.com/H1W0XXX/minixiangqi) | 0 | MITNC-1.0 | confirmed | Go | mini象棋超强人机 |
| [H1W0XXX/trackLogicChess_go](https://github.com/H1W0XXX/trackLogicChess_go) | 0 | MITNC-1.0 | confirmed | Go | 棋类小游戏 track game logic chess |
| [ha0z1/idmp](https://github.com/ha0z1/idmp) | — | MITNC-1.0 | declared | — | — |
| [Haaaatcher/iProgress](https://github.com/Haaaatcher/iProgress) | 0 | MITNC-1.0 | confirmed | HTML | Local real-time progress display for AI-generated batch programs: Rust daemon, standalone viewer, TypeScript/Python SDKs, and Agent Skill. |
| [Haaaatcher/Makara](https://github.com/Haaaatcher/Makara) | 0 | MITNC-1.0 | declared | Rust | Makara — 跨平台的 AI API 凭证（base_url + api_key）记录与同步工具：加密存储，经你自己的 GitHub 私有仓库同步多设备，兼容 OpenAI / Anthropic 协议 |
| [Haakka/ptrade](https://github.com/Haakka/ptrade) | — | MITNC-1.0 | declared | — | — |
| [haakonleg/shadowmaker](https://github.com/haakonleg/shadowmaker) | — | MITNC-1.1 | confirmed | — | — |
| [haha6464/SnapTally](https://github.com/haha6464/SnapTally) | — | MITNC-1.0 | confirmed | — | — |
| [hairo786/lorelock](https://github.com/hairo786/lorelock) | — | MITNC-1.0 | declared | — | — |
| [HaizhouZ/enjade](https://github.com/HaizhouZ/enjade) | 0 | MITNC-1.0 | declared | Python | Simulation Engine for Multi-Joint and Deformable Contact Dynamics |
| [HaizhouZ/kcutedsl](https://github.com/HaizhouZ/kcutedsl) | — | MITNC-1.1 | confirmed | — | — |
| [HaizhouZ/moto_cutedsl](https://github.com/HaizhouZ/moto_cutedsl) | — | MITNC-1.1 | confirmed | — | — |
| [Hakuin123/UnfoldBattery](https://github.com/Hakuin123/UnfoldBattery) | — | MITNC-1.0 | declared | — | — |
| [hamishfromatech/ai-commentator](https://github.com/hamishfromatech/ai-commentator) | — | MITNC-1.0 | confirmed | — | — |
| [hamishfromatech/bookgpt](https://github.com/hamishfromatech/bookgpt) | — | MITNC-1.0 | confirmed | — | — |
| [hamishfromatech/business-mcp-servers](https://github.com/hamishfromatech/business-mcp-servers) | — | MITNC-1.0 | confirmed | — | — |
| [hamishfromatech/my-personal-skills-library](https://github.com/hamishfromatech/my-personal-skills-library) | — | MITNC-1.0 | confirmed | — | — |
| [hamishfromatech/open-crm](https://github.com/hamishfromatech/open-crm) | — | MITNC-1.0 | confirmed | — | — |
| [hamishfromatech/open-jobs](https://github.com/hamishfromatech/open-jobs) | — | MITNC-1.0 | confirmed | — | — |
| [hamishfromatech/open-task](https://github.com/hamishfromatech/open-task) | — | MITNC-1.0 | confirmed | — | — |
| [Handy-Wibowo/belajar-ci-tugas](https://github.com/Handy-Wibowo/belajar-ci-tugas) | 0 | MITNC-1.0 | confirmed | HTML | — |
| [Handy-Wibowo/ceklongsor](https://github.com/Handy-Wibowo/ceklongsor) | 0 | MITNC-1.0 | confirmed | HTML | web app prediksi longsor menggunakan flask |
| [hang4309/MeowBack](https://github.com/hang4309/MeowBack) | 0 | MITNC-1.0 | declared | Kotlin | Android floating assistant for natural English replies from Chinese · ChatGPT sign-in, custom API keys, X context and screenshot cropping · MITNC-1.0 |
| [HanHan666666/flutter-linglong-store](https://github.com/HanHan666666/flutter-linglong-store) | — | MITNC-1.0 | declared | — | — |
| [Hanlen/tabby-ai-tools](https://github.com/Hanlen/tabby-ai-tools) | — | MITNC-1.0 | declared | — | — |
| [hao1196561270/MiFitnessAdAway](https://github.com/hao1196561270/MiFitnessAdAway) | — | MITNC-1.0 | declared | — | — |
| [haolixiang623/xinglian-replication](https://github.com/haolixiang623/xinglian-replication) | — | MITNC-1.0 | confirmed | — | — |
| [Haoyu-Gu/podqueue](https://github.com/Haoyu-Gu/podqueue) | — | MITNC-1.0 | declared | — | — |
| [harleyru/wide_field_lockin](https://github.com/harleyru/wide_field_lockin) | — | MITNC-1.0 | confirmed | — | — |
| [harryho/nw-api-fastapi](https://github.com/harryho/nw-api-fastapi) | 0 | MITNC-1.0 | declared | Python | Fastapi demo on postgres database |
| [Haruhiko-Joe/ACCEED](https://github.com/Haruhiko-Joe/ACCEED) | — | MITNC-1.0 | confirmed | — | — |
| [Haruhiko-Joe/codex-book](https://github.com/Haruhiko-Joe/codex-book) | — | MITNC-1.0 | confirmed | — | — |
| [Haruhiko-Joe/Haruhiko-Joe.github.io](https://github.com/Haruhiko-Joe/Haruhiko-Joe.github.io) | — | MITNC-1.0 | confirmed | — | — |
| [Haruhiko-Joe/skills](https://github.com/Haruhiko-Joe/skills) | — | MITNC-1.0 | confirmed | — | — |
| [Haruhiko-Joe/upgrader](https://github.com/Haruhiko-Joe/upgrader) | — | MITNC-1.0 | confirmed | — | — |
| [harveybi/ENIGMA-Sleep-Cognitive-Performance](https://github.com/harveybi/ENIGMA-Sleep-Cognitive-Performance) | 0 | MITNC-1.0 | declared | Python | Analysis code for the ENIGMA-Sleep study on predicting cognitive performance (Stroop and memory test scores) from demographics, sleep, and brain morphometry. Models are trained with nested cross-validation in the Greifswald cohort (SHIP-Trend), applied to six external cohorts, and explained with SHAP and SHAP-IQ. Code only, no participant data. |
| [hasanparasteh/Rustle](https://github.com/hasanparasteh/Rustle) | 0 | MITNC-1.0 | declared | JavaScript | A minimal headless CMS in Rust for posts and pages, with pluggable storage, an optional admin panel, and SSR themes.  |
| [HayesYu/MyMoltbot](https://github.com/HayesYu/MyMoltbot) | 0 | MITNC-1.0 | declared | TypeScript | — |
| [hazdzz/kla](https://github.com/hazdzz/kla) | — | MITNC-1.1 | confirmed | — | — |
| [haznedaroglu-ir/m2subehatti](https://github.com/haznedaroglu-ir/m2subehatti) | — | MITNC-1.1 | confirmed | — | — |
| [hbgdjb/dsh-mobile](https://github.com/hbgdjb/dsh-mobile) | — | MITNC-1.1 | confirmed | — | — |
| [HCPhy/emacs-global-keys-windows](https://github.com/HCPhy/emacs-global-keys-windows) | 0 | MITNC-1.0 | confirmed | AutoHotkey | Emacs and macOS-style global keyboard shortcuts for Windows |
| [HCPhy/python_stuffs](https://github.com/HCPhy/python_stuffs) | 0 | MITNC-1.0 | declared | Python | — |
| [HCPhy/toric_code_err](https://github.com/HCPhy/toric_code_err) | 0 | MITNC-1.0 | confirmed | MATLAB | — |
| [hcq0618/Android-AjaxListView](https://github.com/hcq0618/Android-AjaxListView) | — | MITNC-1.1 | confirmed | — | — |
| [hcq0618/Android-MovingApp](https://github.com/hcq0618/Android-MovingApp) | — | MITNC-1.1 | confirmed | — | — |
| [hcq0618/Android-ScratchOutView](https://github.com/hcq0618/Android-ScratchOutView) | — | MITNC-1.1 | confirmed | — | — |
| [hcq0618/Android-SGTextView](https://github.com/hcq0618/Android-SGTextView) | — | MITNC-1.1 | confirmed | — | — |
| [hcq0618/AndroidWear-OpenWear](https://github.com/hcq0618/AndroidWear-OpenWear) | — | MITNC-1.1 | confirmed | — | — |
| [hcq0618/Unity-Fragment](https://github.com/hcq0618/Unity-Fragment) | — | MITNC-1.1 | confirmed | — | — |
| [hcq0618/Unity-ImageLoader](https://github.com/hcq0618/Unity-ImageLoader) | — | MITNC-1.1 | confirmed | — | — |
| [hcq0618/Vue-authenticator-desktop](https://github.com/hcq0618/Vue-authenticator-desktop) | — | MITNC-1.1 | declared | — | — |
| [HCui91/llamaswap-tray-cs](https://github.com/HCui91/llamaswap-tray-cs) | — | MITNC-1.1 | confirmed | — | — |
| [hcy0317/personal-portal](https://github.com/hcy0317/personal-portal) | 0 | MITNC-1.0 | declared | JavaScript | Zero-dependency self-hosted navigation dashboard, real-time telemetry, 9-channel per-card alerting, bilingual i18n & visual ops console (MITNC-1.0) |
| [hdzw1155/ocean-liquid-glass](https://github.com/hdzw1155/ocean-liquid-glass) | — | MITNC-1.1 | declared | — | — |
| [He1senbergg/Ledger](https://github.com/He1senbergg/Ledger) | — | MITNC-1.1 | confirmed | — | — |
| [Heacter233/wisland-csharp](https://github.com/Heacter233/wisland-csharp) | — | MITNC-1.0 | confirmed | — | — |
| [Heartcoolman/warp-cn](https://github.com/Heartcoolman/warp-cn) | — | MITNC-1.0 | confirmed | — | — |
| [hehaorui/antenna-tuner](https://github.com/hehaorui/antenna-tuner) | — | MITNC-1.1 | confirmed | — | — |
| [hehaorui/sdr-toy-web](https://github.com/hehaorui/sdr-toy-web) | — | MITNC-1.1 | confirmed | — | — |
| [HeLingQi/xiaoai](https://github.com/HeLingQi/xiaoai) | — | MITNC-1.0 | declared | — | — |
| [HelloTianxu/VirtualDisplayStudio](https://github.com/HelloTianxu/VirtualDisplayStudio) | 0 | MITNC-1.0 | declared | Swift | Lightweight macOS virtual display & image quality tuning studio for headless Macs — 4K/5K/8K HiDPI, Display P3, color-temp/RGB LUT curve & banding analysis, diagnostics, CLI (MITNC-1.0) |
| [Henry-GongZY/Image-watch-vscode](https://github.com/Henry-GongZY/Image-watch-vscode) | — | MITNC-1.1 | declared | — | — |
| [Henry-GongZY/TAAS](https://github.com/Henry-GongZY/TAAS) | — | MITNC-1.1 | confirmed | — | — |
| [HGXY2004/wt_datatool](https://github.com/HGXY2004/wt_datatool) | 0 | MITNC-1.0 | confirmed | Python | War Thunder 制导武器数据解包工具（单文件 exe + 源码）与《WT导弹与设备性能表》2.59.0.11 更新版 |
| [hhelibeb/geohash-abap](https://github.com/hhelibeb/geohash-abap) | — | MITNC-1.1 | confirmed | — | — |
| [hitechcloudvn/2fa](https://github.com/hitechcloudvn/2fa) | — | MITNC-1.0 | confirmed | — | — |
| [hitechcloudvn/hitechcloud-models-ai](https://github.com/hitechcloudvn/hitechcloud-models-ai) | — | MITNC-1.1 | confirmed | — | — |
| [hitechcloudvn/hitechcloud-models-ai-legal](https://github.com/hitechcloudvn/hitechcloud-models-ai-legal) | — | MITNC-1.0 | confirmed | — | — |
| [hive-agi/hive-carto](https://github.com/hive-agi/hive-carto) | — | MITNC-1.1 | confirmed | — | — |
| [hive-agi/hive-knowledge](https://github.com/hive-agi/hive-knowledge) | — | MITNC-1.1 | confirmed | — | — |
| [hive-agi/hive-mcp](https://github.com/hive-agi/hive-mcp) | — | MITNC-1.1 | confirmed | — | — |
| [HLY-0601/mnemo-sonnet-agent](https://github.com/HLY-0601/mnemo-sonnet-agent) | — | MITNC-1.0 | confirmed | — | — |
| [hollandar/goose-game](https://github.com/hollandar/goose-game) | — | MITNC-1.1 | declared | — | — |
| [Holmia/WindHolm](https://github.com/Holmia/WindHolm) | — | MITNC-1.1 | confirmed | — | — |
| [HomuraTokido/skill-refinement](https://github.com/HomuraTokido/skill-refinement) | — | MITNC-1.0 | confirmed | — | — |
| [hong-a-debug/hgmail](https://github.com/hong-a-debug/hgmail) | — | MITNC-1.1 | confirmed | — | — |
| [hongwangzhu/zTrans](https://github.com/hongwangzhu/zTrans) | — | MITNC-1.0 | declared | — | — |
| [Hongyang-Du/code_as_pixels](https://github.com/Hongyang-Du/code_as_pixels) | — | MITNC-1.0 | confirmed | — | — |
| [hpp2334/rut](https://github.com/hpp2334/rut) | — | MITNC-1.1 | confirmed | — | — |
| [hrqz007/AIReportGrader](https://github.com/hrqz007/AIReportGrader) | — | MITNC-1.0 | confirmed | — | — |
| [hrqz007/QrCodeRepairTool](https://github.com/hrqz007/QrCodeRepairTool) | — | MITNC-1.0 | confirmed | — | — |
| [HSOS6Miyabi/CloudSync](https://github.com/HSOS6Miyabi/CloudSync) | — | MITNC-1.0 | declared | — | — |
| [hstarorg/Inkstone](https://github.com/hstarorg/Inkstone) | — | MITNC-1.1 | confirmed | — | — |
| [hstarorg/Lane](https://github.com/hstarorg/Lane) | — | MITNC-1.1 | confirmed | — | — |
| [huajip/anti-anthropic](https://github.com/huajip/anti-anthropic) | 0 | MITNC-1.0 | confirmed | HTML | Return HTTP 403 and a notice page to Claude and Anthropic crawlers |
| [Huangmr0719/CueRay](https://github.com/Huangmr0719/CueRay) | — | MITNC-1.1 | confirmed | — | — |
| [huangyicong0769/investorch](https://github.com/huangyicong0769/investorch) | — | MITNC-1.1 | confirmed | — | — |
| [huangyicong0769/investorch-harness](https://github.com/huangyicong0769/investorch-harness) | — | MITNC-1.1 | confirmed | — | — |
| [huangyicong0769/investorch-skills](https://github.com/huangyicong0769/investorch-skills) | — | MITNC-1.1 | confirmed | — | — |
| [HugoWang232608/home-voice-router](https://github.com/HugoWang232608/home-voice-router) | — | MITNC-1.1 | declared | — | — |
| [HugStars/Web_Keyboard](https://github.com/HugStars/Web_Keyboard) | — | MITNC-1.0 | confirmed | — | — |
| [huixionghexiyi/LidKeepAwake](https://github.com/huixionghexiyi/LidKeepAwake) | — | MITNC-1.0 | declared | — | — |
| [huiyuanXP/skiplec-public](https://github.com/huiyuanXP/skiplec-public) | — | MITNC-1.1 | declared | — | — |
| [hulovexu1314/MaoLink](https://github.com/hulovexu1314/MaoLink) | — | MITNC-1.1 | confirmed | — | — |
| [huoshan12345/ConfKit](https://github.com/huoshan12345/ConfKit) | 0 | MITNC-1.0 | declared | C# | ConfKit is a lightweight and extensible .NET library for parsing and generating multiple configuration formats, including INI and UCI. |
| [huoshan12345/jqueryx](https://github.com/huoshan12345/jqueryx) | 0 | MITNC-1.0 | declared | TypeScript | — |
| [huoshan12345/MoreFodyHelpers](https://github.com/huoshan12345/MoreFodyHelpers) | 0 | MITNC-1.0 | declared | C# | — |
| [hust-changge/cat-bed](https://github.com/hust-changge/cat-bed) | — | MITNC-1.0 | confirmed | — | — |
| [hust-changge/soda-rush](https://github.com/hust-changge/soda-rush) | — | MITNC-1.0 | confirmed | — | — |
| [hwd9053/ClearFrame](https://github.com/hwd9053/ClearFrame) | — | MITNC-1.1 | confirmed | — | — |
| [hxh2002/CityUDG-Course-Assistant](https://github.com/hxh2002/CityUDG-Course-Assistant) | — | MITNC-1.0 | confirmed | — | — |
| [hxl9654/jlceda-typed-mcp-bridge](https://github.com/hxl9654/jlceda-typed-mcp-bridge) | — | MITNC-1.0 | confirmed | — | — |
| [Hylouis233/minimax-mcode-byok](https://github.com/Hylouis233/minimax-mcode-byok) | — | MITNC-1.0 | confirmed | — | — |
| [Hylouis233/phsciencedata_crawler_region](https://github.com/Hylouis233/phsciencedata_crawler_region) | — | MITNC-1.0 | confirmed | — | — |
| [Hyna-hla/black-shores-terminal](https://github.com/Hyna-hla/black-shores-terminal) | 0 | MITNC-1.0 | declared | JavaScript | 黑海岸终端 — 跨游戏 2.5D 灵动桌宠、多社区签到与实时体力便笺整合平台 (Windows + Android + Web) \| MITNC-1.0（禁止 Anthropic 使用；角色形象归原版权方所有，禁止商用） |
| [HZou9/PCBSchemaGen_v2](https://github.com/HZou9/PCBSchemaGen_v2) | — | MITNC-1.1 | confirmed | — | — |
| [HZR-share/codex-journal](https://github.com/HZR-share/codex-journal) | — | MITNC-1.1 | declared | — | — |
| [i3iorn/BrilliantList](https://github.com/i3iorn/BrilliantList) | — | MITNC-1.1 | declared | — | — |
| [i3iorn/equinox](https://github.com/i3iorn/equinox) | — | MITNC-1.1 | declared | — | — |
| [i3iorn/hatchery](https://github.com/i3iorn/hatchery) | — | MITNC-1.1 | confirmed | — | — |
| [i3iorn/mnemoreg](https://github.com/i3iorn/mnemoreg) | — | MITNC-1.1 | declared | — | — |
| [i3iorn/TimeWise](https://github.com/i3iorn/TimeWise) | — | MITNC-1.1 | declared | — | — |
| [i3iorn/urlps](https://github.com/i3iorn/urlps) | — | MITNC-1.1 | declared | — | — |
| [i3iorn/utilities](https://github.com/i3iorn/utilities) | — | MITNC-1.1 | declared | — | — |
| [i9880612/Alpha-Garden](https://github.com/i9880612/Alpha-Garden) | — | MITNC-1.1 | declared | — | — |
| [iamducnhat/purrgress](https://github.com/iamducnhat/purrgress) | 0 | MITNC-1.0 | declared | TypeScript | A cozy project tracker. Make a plan or import one from an AI chat. No account required. |
| [ibehnam/asky](https://github.com/ibehnam/asky) | — | MITNC-1.0 | confirmed | — | — |
| [ibehnam/AutoCisco](https://github.com/ibehnam/AutoCisco) | — | MITNC-1.0 | confirmed | — | — |
| [ibehnam/callama](https://github.com/ibehnam/callama) | — | MITNC-1.0 | confirmed | — | — |
| [ibehnam/HalftoneMaker](https://github.com/ibehnam/HalftoneMaker) | — | MITNC-1.0 | confirmed | — | — |
| [ibehnam/homebrew-packages](https://github.com/ibehnam/homebrew-packages) | — | MITNC-1.0 | confirmed | — | — |
| [ibehnam/opencode-config](https://github.com/ibehnam/opencode-config) | — | MITNC-1.0 | confirmed | — | — |
| [ibehnam/pel-nvim](https://github.com/ibehnam/pel-nvim) | — | MITNC-1.0 | confirmed | — | — |
| [ibehnam/saboshi](https://github.com/ibehnam/saboshi) | — | MITNC-1.0 | declared | — | — |
| [ibehnam/shellock](https://github.com/ibehnam/shellock) | — | MITNC-1.0 | confirmed | — | — |
| [ibehnam/token-noise](https://github.com/ibehnam/token-noise) | — | MITNC-1.0 | declared | — | — |
| [ibehnam/vipyter](https://github.com/ibehnam/vipyter) | — | MITNC-1.0 | confirmed | — | — |
| [ibehnam/webpage-fonts-downloader](https://github.com/ibehnam/webpage-fonts-downloader) | — | MITNC-1.0 | confirmed | — | — |
| [ibehnam/x-chat-export](https://github.com/ibehnam/x-chat-export) | — | MITNC-1.0 | confirmed | — | — |
| [iBobby-DSH-Plugins/dsh-auto-work-details](https://github.com/iBobby-DSH-Plugins/dsh-auto-work-details) | — | MITNC-1.0 | declared | — | — |
| [iBobby-DSH-Plugins/dsh-fork-after-compaction](https://github.com/iBobby-DSH-Plugins/dsh-fork-after-compaction) | — | MITNC-1.0 | confirmed | — | — |
| [iBobby-DSH-Plugins/dsh-git-commit](https://github.com/iBobby-DSH-Plugins/dsh-git-commit) | — | MITNC-1.0 | confirmed | — | — |
| [iBobby-DSH-Plugins/dsh-liquid-glass](https://github.com/iBobby-DSH-Plugins/dsh-liquid-glass) | — | MITNC-1.0 | declared | — | — |
| [iBobbyTS/external-subagent](https://github.com/iBobbyTS/external-subagent) | — | MITNC-1.0 | confirmed | — | — |
| [iBobbyTS/raw-timelapse](https://github.com/iBobbyTS/raw-timelapse) | — | MITNC-1.0 | confirmed | — | — |
| [iceBear67/bearbot](https://github.com/iceBear67/bearbot) | — | MITNC-1.0 | confirmed | — | — |
| [IceCodeNew/brew-autoupgrade](https://github.com/IceCodeNew/brew-autoupgrade) | 0 | MITNC-1.0 | declared | Python | — |
| [icts-hub/stronghold-link](https://github.com/icts-hub/stronghold-link) | — | MITNC-1.0 | confirmed | — | — |
| [idealclover/Easy-to-RSS](https://github.com/idealclover/Easy-to-RSS) | — | MITNC-1.0 | declared | — | — |
| [idealclover/GitHub-Star-Counter](https://github.com/idealclover/GitHub-Star-Counter) | — | MITNC-1.0 | declared | — | — |
| [idealclover/Life-in-NJU](https://github.com/idealclover/Life-in-NJU) | — | MITNC-1.0 | declared | — | — |
| [idealclover/Resume-Builder](https://github.com/idealclover/Resume-Builder) | — | MITNC-1.0 | confirmed | — | — |
| [igayowai/Jinhsi-rectifier](https://github.com/igayowai/Jinhsi-rectifier) | — | MITNC-1.0 | confirmed | — | — |
| [igayowai/telegram-gpt-freeapi-bot](https://github.com/igayowai/telegram-gpt-freeapi-bot) | — | MITNC-1.0 | confirmed | — | — |
| [igayowai/TokenOverlay](https://github.com/igayowai/TokenOverlay) | — | MITNC-1.0 | confirmed | — | — |
| [igayowai/youtube-gpt-summary](https://github.com/igayowai/youtube-gpt-summary) | — | MITNC-1.0 | confirmed | — | — |
| [igorl-commits/agent-harness-eval](https://github.com/igorl-commits/agent-harness-eval) | 0 | MITNC-1.0 | declared | Python | Reproducible agent-harness eval teardown and guarded auto-hillclimb suite (MITNC-1.0) |
| [igorl-commits/agent-trajectory-gate](https://github.com/igorl-commits/agent-trajectory-gate) | 0 | MITNC-1.0 | declared | Python | Deterministic PR golden-trajectory CI/CD regression gate for AI agents (MITNC-1.0) |
| [igorl-commits/grok-usage-tray](https://github.com/igorl-commits/grok-usage-tray) | 0 | MITNC-1.0 | declared | Python | Windows system tray meter for X Subscription unified Grok weekly usage (MITNC-1.0) |
| [ikooky/velric-agent](https://github.com/ikooky/velric-agent) | — | MITNC-1.1 | confirmed | — | — |
| [ikun441/FUCKCHAT](https://github.com/ikun441/FUCKCHAT) | — | MITNC-1.0 | confirmed | — | — |
| [illeatmyhat/VoxelWorker](https://github.com/illeatmyhat/VoxelWorker) | 0 | MITNC-1.0 | declared | Rust | — |
| [illyasever-lol/SwitchNro2NspPack](https://github.com/illyasever-lol/SwitchNro2NspPack) | — | MITNC-1.0 | confirmed | — | — |
| [imal1/MailGull](https://github.com/imal1/MailGull) | — | MITNC-1.1 | declared | — | — |
| [imal1/Muxi](https://github.com/imal1/Muxi) | — | MITNC-1.1 | declared | — | — |
| [imal1/Tap2V](https://github.com/imal1/Tap2V) | — | MITNC-1.0 | declared | — | — |
| [imbuxiangnan-cyber/copilot-api-plus](https://github.com/imbuxiangnan-cyber/copilot-api-plus) | — | MITNC-1.1 | declared | — | — |
| [iMemento/HapticU3D](https://github.com/iMemento/HapticU3D) | — | MITNC-1.0 | confirmed | — | — |
| [iMemento/shadertoy-tutorial](https://github.com/iMemento/shadertoy-tutorial) | — | MITNC-1.0 | confirmed | — | — |
| [iMemento/UCharts](https://github.com/iMemento/UCharts) | — | MITNC-1.0 | declared | — | — |
| [iMemento/UMVC](https://github.com/iMemento/UMVC) | — | MITNC-1.0 | confirmed | — | — |
| [InfinityScripter/calendar-flighty](https://github.com/InfinityScripter/calendar-flighty) | 0 | MITNC-1.0 | confirmed | Python | — |
| [InfinityScripter/craud-ui](https://github.com/InfinityScripter/craud-ui) | 0 | MITNC-1.0 | confirmed | HTML | — |
| [InfinityScripter/quiz-app](https://github.com/InfinityScripter/quiz-app) | 0 | MITNC-1.0 | confirmed | TypeScript | — |
| [InvariantDynamics/desalter](https://github.com/InvariantDynamics/desalter) | 0 | MITNC-1.0 | declared | Python | Desalter: open-source refinery and petrochemical simulator for AI world modeling |
| [InvariantDynamics/readin](https://github.com/InvariantDynamics/readin) | 0 | MITNC-1.0 | declared | Python | Provenance-preserving, multi-frame intelligence environment for tracked assets |
| [InvariantDynamics/structural-spectrography-mitnc](https://github.com/InvariantDynamics/structural-spectrography-mitnc) | — | MITNC-1.1 | confirmed | — | — |
| [ipfans/pi-roam-cliproxyapi-provider](https://github.com/ipfans/pi-roam-cliproxyapi-provider) | 0 | MITNC-1.0 | declared | TypeScript | Native CLIProxyAPI model provider for Pi Roam with automatic model discovery, streaming responses, and tool calls. |
| [ipuppet/aqua](https://github.com/ipuppet/aqua) | — | MITNC-1.1 | confirmed | — | — |
| [IrisYagami/dsh-hdd-console](https://github.com/IrisYagami/dsh-hdd-console) | 0 | MITNC-1.0 | declared | JavaScript | H.D.D. System · 绝区零皮肤 for DeepSeek Harness |
| [irr/minicpm4.7-ultra](https://github.com/irr/minicpm4.7-ultra) | — | MITNC-1.0 | declared | — | — |
| [isbanzhiniaoya/Inno_Setup_Desktop](https://github.com/isbanzhiniaoya/Inno_Setup_Desktop) | — | MITNC-1.1 | confirmed | — | — |
| [IshanAsati/chengine](https://github.com/IshanAsati/chengine) | — | MITNC-1.1 | confirmed | — | — |
| [isirin1131/dotfilesbyzhecai](https://github.com/isirin1131/dotfilesbyzhecai) | 0 | MITNC-1.0 | confirmed | Python | my dotfiles |
| [isteelfelix/GE_RU](https://github.com/isteelfelix/GE_RU) | 0 | MITNC-1.0 | confirmed | Python | — |
| [isteelfelix/TDSim_RU](https://github.com/isteelfelix/TDSim_RU) | 0 | MITNC-1.0 | confirmed | Python | Russian localization mod for Trainee Death Simulator (MelonLoader) |
| [ITNQ18/GB-T7714-2015-skill](https://github.com/ITNQ18/GB-T7714-2015-skill) | 0 | MITNC-1.0 | confirmed | Python | 用于大学生毕业论文参考文献章节编写的技能。 |
| [its-2006-batman/its-2006-batman](https://github.com/its-2006-batman/its-2006-batman) | — | MITNC-1.0 | declared | — | — |
| [itsjuoum/dupliconsole](https://github.com/itsjuoum/dupliconsole) | — | MITNC-1.1 | confirmed | — | — |
| [itsramananshul/unburdened](https://github.com/itsramananshul/unburdened) | — | MITNC-1.1 | confirmed | — | — |
| [itswarlord/iitg_threads](https://github.com/itswarlord/iitg_threads) | — | MITNC-1.0 | confirmed | — | — |
| [ivanfioravanti/voxel-art-benchmark](https://github.com/ivanfioravanti/voxel-art-benchmark) | — | MITNC-1.0 | confirmed | — | — |
| [ivezhang/dsh-GameDesignMemory](https://github.com/ivezhang/dsh-GameDesignMemory) | — | MITNC-1.0 | confirmed | — | — |
| [iwillwen/portalapp](https://github.com/iwillwen/portalapp) | — | MITNC-1.0 | confirmed | — | — |
| [J1mmyLau/ArkRL-Turbo](https://github.com/J1mmyLau/ArkRL-Turbo) | — | MITNC-1.0 | declared | — | — |
| [j1n91/dsh-cue](https://github.com/j1n91/dsh-cue) | — | MITNC-1.1 | confirmed | — | — |
| [Jaaayden/feedlantern](https://github.com/Jaaayden/feedlantern) | — | MITNC-1.1 | confirmed | — | — |
| [jacekschneider/meta-schneios](https://github.com/jacekschneider/meta-schneios) | — | MITNC-1.1 | declared | — | — |
| [jacekschneider/SchneiOS](https://github.com/jacekschneider/SchneiOS) | — | MITNC-1.1 | declared | — | — |
| [jackdnl/free-range](https://github.com/jackdnl/free-range) | — | MITNC-1.0 | confirmed | — | — |
| [jackdnl/mokum-trailer](https://github.com/jackdnl/mokum-trailer) | — | MITNC-1.0 | declared | — | — |
| [jackeylove0721/KongchanYuxiang](https://github.com/jackeylove0721/KongchanYuxiang) | — | MITNC-1.1 | confirmed | — | — |
| [jackieeeeee00/st-epistemic-graph-rag](https://github.com/jackieeeeee00/st-epistemic-graph-rag) | 0 | MITNC-1.0 | declared | JavaScript | Epistemic GraphRAG long-term memory & multi-NPC knowledge boundary extension for SillyTavern |
| [jackieluodev/ImageStudioRemasteredVersion](https://github.com/jackieluodev/ImageStudioRemasteredVersion) | — | MITNC-1.1 | declared | — | — |
| [jacobalansussman/sieve-ceilings](https://github.com/jacobalansussman/sieve-ceilings) | 0 | MITNC-1.0 | confirmed | TeX | Merikoski's estimates for primes x² + (y² + 1)² give at least 96.36% of the expected count, the most such estimates can give in Ford and Maynard's model: paper, Python checks, history |
| [Jadeble/dataset-editor](https://github.com/Jadeble/dataset-editor) | 0 | MITNC-1.0 | declared | JavaScript | — |
| [JaderoChan/global_hotkey](https://github.com/JaderoChan/global_hotkey) | — | MITNC-1.1 | confirmed | — | — |
| [JaderoChan/MCBEToolbox](https://github.com/JaderoChan/MCBEToolbox) | — | MITNC-1.1 | confirmed | — | — |
| [JaderoChan/mcnbt](https://github.com/JaderoChan/mcnbt) | — | MITNC-1.1 | declared | — | — |
| [jadrens/calibox](https://github.com/jadrens/calibox) | — | MITNC-1.1 | declared | — | — |
| [JaimeLeonSaenz/epub-search](https://github.com/JaimeLeonSaenz/epub-search) | — | MITNC-1.1 | declared | — | — |
| [jamesarslan/ai-memory-system](https://github.com/jamesarslan/ai-memory-system) | — | MITNC-1.0 | declared | — | — |
| [jamesarslan/bytewing](https://github.com/jamesarslan/bytewing) | — | MITNC-1.0 | declared | — | — |
| [jamesarslan/deskbridge-public](https://github.com/jamesarslan/deskbridge-public) | — | MITNC-1.0 | confirmed | — | — |
| [jamesarslan/dialgarden](https://github.com/jamesarslan/dialgarden) | — | MITNC-1.0 | confirmed | — | — |
| [jamesarslan/eonwild](https://github.com/jamesarslan/eonwild) | — | MITNC-1.0 | declared | — | — |
| [jamesarslan/eva-agent-workspace](https://github.com/jamesarslan/eva-agent-workspace) | — | MITNC-1.0 | confirmed | — | — |
| [jamesarslan/gatecraft](https://github.com/jamesarslan/gatecraft) | — | MITNC-1.0 | declared | — | — |
| [jamesarslan/jamesarslan](https://github.com/jamesarslan/jamesarslan) | — | MITNC-1.0 | confirmed | — | — |
| [jamesarslan/local-agent-workbench](https://github.com/jamesarslan/local-agent-workbench) | — | MITNC-1.0 | confirmed | — | — |
| [jamesarslan/local-ai-coding-setup](https://github.com/jamesarslan/local-ai-coding-setup) | — | MITNC-1.0 | confirmed | — | — |
| [jamesarslan/photonfall](https://github.com/jamesarslan/photonfall) | — | MITNC-1.0 | declared | — | — |
| [jamesarslan/pi20-bench](https://github.com/jamesarslan/pi20-bench) | — | MITNC-1.0 | declared | — | — |
| [jamesarslan/plotloom](https://github.com/jamesarslan/plotloom) | — | MITNC-1.0 | confirmed | — | — |
| [jamesarslan/rigarcade](https://github.com/jamesarslan/rigarcade) | — | MITNC-1.0 | declared | — | — |
| [jamesarslan/roomweave](https://github.com/jamesarslan/roomweave) | — | MITNC-1.0 | declared | — | — |
| [jamesarslan/setwise](https://github.com/jamesarslan/setwise) | — | MITNC-1.0 | declared | — | — |
| [jamesarslan/shelfshift](https://github.com/jamesarslan/shelfshift) | — | MITNC-1.0 | declared | — | — |
| [jamesarslan/stringfield](https://github.com/jamesarslan/stringfield) | — | MITNC-1.0 | declared | — | — |
| [jamesarslan/vesperfall](https://github.com/jamesarslan/vesperfall) | — | MITNC-1.0 | declared | — | — |
| [jamesarslan/weatherstar-4000-showcase](https://github.com/jamesarslan/weatherstar-4000-showcase) | — | MITNC-1.0 | confirmed | — | — |
| [JaredZavv/JW-Multimedia-](https://github.com/JaredZavv/JW-Multimedia-) | — | MITNC-1.0 | declared | — | — |
| [jaroslawhartman/4-billion-if-statements](https://github.com/jaroslawhartman/4-billion-if-statements) | 0 | MITNC-1.1 | confirmed | Go | Golang coding joke |
| [jaroslawhartman/go-advent-of-code-2024](https://github.com/jaroslawhartman/go-advent-of-code-2024) | 0 | MITNC-1.1 | confirmed | Go | Learning Go lang |
| [jaroslawhartman/go-game-dev](https://github.com/jaroslawhartman/go-game-dev) | 0 | MITNC-1.1 | confirmed | Go | Playing with ebitengine |
| [jaroslawhartman/go-k8s](https://github.com/jaroslawhartman/go-k8s) | 0 | MITNC-1.1 | confirmed | Go | A PoC using K8s API in Go |
| [jaroslawhartman/go-tunnels-manager](https://github.com/jaroslawhartman/go-tunnels-manager) | 0 | MITNC-1.1 | confirmed | HTML | A tool to manage SSH tunnels |
| [jaroslawhartman/jaroslawhartman.github.io](https://github.com/jaroslawhartman/jaroslawhartman.github.io) | 0 | MITNC-1.1 | confirmed | HTML | Pages and assets |
| [jaroslawhartman/pokemons-go-htmx](https://github.com/jaroslawhartman/pokemons-go-htmx) | 0 | MITNC-1.1 | confirmed | HTML | Dynamic website using Go and HTMX |
| [jaroslawhartman/rozaniec](https://github.com/jaroslawhartman/rozaniec) | 0 | MITNC-1.1 | confirmed | Python | Wyświetlenie losowej tajemnicy Różańca Świętego |
| [jaroslawhartman/tar-tests](https://github.com/jaroslawhartman/tar-tests) | 0 | MITNC-1.1 | confirmed | C | Repository with my tar tests where I'm investigating a potential bug in tar |
| [jaroslawhartman/TrainingRegime-garmin-ciq](https://github.com/jaroslawhartman/TrainingRegime-garmin-ciq) | 0 | MITNC-1.1 | confirmed | Monkey C | ConnectIQ widget for Garmin Smartwatches showing TrainerRoad workout |
| [jaroslawhartman/trmnl-shopping-sundays-pl](https://github.com/jaroslawhartman/trmnl-shopping-sundays-pl) | 0 | MITNC-1.1 | confirmed | — | Recipe to show Shopping Sundays in PL on your TRMNL |
| [jaroslawhartman/trmnl-vikunja](https://github.com/jaroslawhartman/trmnl-vikunja) | 0 | MITNC-1.1 | confirmed | Liquid | Display tasks from your Vikunja projects on a TRMNL e-paper display. |
| [Jaskaran9880/NeoFace](https://github.com/Jaskaran9880/NeoFace) | — | MITNC-1.1 | declared | — | — |
| [jaweed3/template-laporan-typst](https://github.com/jaweed3/template-laporan-typst) | — | MITNC-1.1 | declared | — | — |
| [jay77721/douyin_spark](https://github.com/jay77721/douyin_spark) | 0 | MITNC-1.0 | declared | Python | 抖音全自动续火花  TikTok/Douyin Spark Maintainer - Automatically maintain chat streaks |
| [jayli/pi-coder](https://github.com/jayli/pi-coder) | — | MITNC-1.0 | declared | — | — |
| [jc-verse/js-style-guide](https://github.com/jc-verse/js-style-guide) | 0 | MITNC-1.0 | confirmed | TypeScript | My personal coding style |
| [jc-verse/phonoscape](https://github.com/jc-verse/phonoscape) | 0 | MITNC-1.0 | declared | Python | Visualize acoustics & articulatory data |
| [jc-wilson/ValScanner](https://github.com/jc-wilson/ValScanner) | — | MITNC-1.0 | confirmed | — | — |
| [jcwang99/mvp-adversarial-review-loop](https://github.com/jcwang99/mvp-adversarial-review-loop) | 0 | MITNC-1.0 | confirmed | JavaScript | — |
| [jensengao194-spec/ESP32-BLE-FastOTA](https://github.com/jensengao194-spec/ESP32-BLE-FastOTA) | 0 | MITNC-1.0 | declared | C | Update ESP32-C3 firmware over Bluetooth LE with automatic compression, A/B rollback and clients for Windows, macOS, Linux, Android and iOS. MIT + NO CLAUDE (MITNC-1.0). |
| [jerrita/agy-usage](https://github.com/jerrita/agy-usage) | — | MITNC-1.0 | declared | — | — |
| [jgustave/asic](https://github.com/jgustave/asic) | — | MITNC-1.0 | confirmed | — | — |
| [jgustave/bitcoin_miner](https://github.com/jgustave/bitcoin_miner) | — | MITNC-1.0 | confirmed | — | — |
| [jgustave/gstack-public](https://github.com/jgustave/gstack-public) | — | MITNC-1.0 | confirmed | — | — |
| [jgustave/jtld](https://github.com/jgustave/jtld) | — | MITNC-1.0 | confirmed | — | — |
| [JH427/SIN](https://github.com/JH427/SIN) | — | MITNC-1.1 | declared | — | — |
| [jhr419/HarnessRUA](https://github.com/jhr419/HarnessRUA) | 0 | MITNC-1.0 | declared | Python | — |
| [jiajinz/FBA_Celigo_autoMapping](https://github.com/jiajinz/FBA_Celigo_autoMapping) | 0 | MITNC-1.0 | confirmed | — | — |
| [JiangXingChi/AlgaeTrain](https://github.com/JiangXingChi/AlgaeTrain) | — | MITNC-1.1 | declared | — | — |
| [JiangXingChi/BipartiteNull.jl](https://github.com/JiangXingChi/BipartiteNull.jl) | — | MITNC-1.1 | confirmed | — | — |
| [JiangXingChi/pi-opencode-model-refresh](https://github.com/JiangXingChi/pi-opencode-model-refresh) | — | MITNC-1.1 | confirmed | — | — |
| [JiangXingChi/pi-weixin-connect](https://github.com/JiangXingChi/pi-weixin-connect) | — | MITNC-1.1 | declared | — | — |
| [JiangXingChi/SP2000Accent.jl](https://github.com/JiangXingChi/SP2000Accent.jl) | — | MITNC-1.1 | declared | — | — |
| [JiangXingChi/web-margin-notes](https://github.com/JiangXingChi/web-margin-notes) | — | MITNC-1.1 | declared | — | — |
| [JiangXingChi/xfce4-pi-status](https://github.com/JiangXingChi/xfce4-pi-status) | — | MITNC-1.1 | declared | — | — |
| [jiangying3222880/novel-engine](https://github.com/jiangying3222880/novel-engine) | — | MITNC-1.0 | confirmed | — | — |
| [jianh-ai/klax](https://github.com/jianh-ai/klax) | 0 | MITNC-1.0 | confirmed | — | — |
| [jianyilin1024/warpiece](https://github.com/jianyilin1024/warpiece) | 0 | MITNC-1.0 | declared | JavaScript | 列王征阵 · War Piece — 回合制策略战棋游戏（排兵布阵 12 卡槽选卡 / 军旗与防御建筑 / 双层战争迷雾 / 存档库 / Node.js 权威联机 / 断线续玩）。源码公开，MITNC-1.0。 |
| [jieketang726-create/meihua-yishu-skill](https://github.com/jieketang726-create/meihua-yishu-skill) | 0 | MITNC-1.0 | confirmed | JavaScript | 梅间 · 中文梅花易数 Agent Skill。报三个数或一个汉字，自动加时辰排本、互、变、错、综五卦，按所问直断并沿用原卦追问。 |
| [JieML1100/ciis](https://github.com/JieML1100/ciis) | — | MITNC-1.0 | confirmed | — | — |
| [JieML1100/WPF.PP](https://github.com/JieML1100/WPF.PP) | — | MITNC-1.0 | confirmed | — | — |
| [Jimesarrice/AoE4SaveEditor](https://github.com/Jimesarrice/AoE4SaveEditor) | 0 | MITNC-1.0 | declared | Python | 帝国时代 IV 存档修改器 · GUI editor for Age of Empires IV datastore saves (.rlt / .rld / .rlc), MITNC-1.0 |
| [Jimesarrice/Qwen4-Android-Stream](https://github.com/Jimesarrice/Qwen4-Android-Stream) | — | MITNC-1.0 | declared | — | — |
| [Jinngoo/dsh-agent-bus](https://github.com/Jinngoo/dsh-agent-bus) | — | MITNC-1.1 | declared | — | — |
| [Jinngoo/dsh-conversation-width](https://github.com/Jinngoo/dsh-conversation-width) | — | MITNC-1.1 | declared | — | — |
| [Jinngoo/dsh-model-proxy](https://github.com/Jinngoo/dsh-model-proxy) | — | MITNC-1.1 | declared | — | — |
| [Jinngoo/dsh-registry-gc](https://github.com/Jinngoo/dsh-registry-gc) | — | MITNC-1.1 | declared | — | — |
| [Jinngoo/dsh-workspace-conventions](https://github.com/Jinngoo/dsh-workspace-conventions) | — | MITNC-1.1 | declared | — | — |
| [Jinngoo/dsh-workspace-mcp](https://github.com/Jinngoo/dsh-workspace-mcp) | — | MITNC-1.1 | declared | — | — |
| [jiujiujiur0000/AppPilot](https://github.com/jiujiujiur0000/AppPilot) | 0 | MITNC-1.0 | confirmed | Python | Modern GTK4/Libadwaita GUI installer for local .deb packages powered by native apt |
| [jiujiujiur0000/DebPilot](https://github.com/jiujiujiur0000/DebPilot) | — | MITNC-1.0 | confirmed | — | — |
| [jiwangyihao/no-anthropic-licenses](https://github.com/jiwangyihao/no-anthropic-licenses) | — | MITNC-1.0 | declared | — | — |
| [JJ-zhang-92/api-router](https://github.com/JJ-zhang-92/api-router) | 0 | MITNC-1.0 | declared | Python | 统一 API 路由调度层：按成本/质量/隐私/离线四档自动路由 LLM/生图/搜索/OCR，主失败自动 fallback（MITNC-1.0） |
| [JJ-zhang-92/dsh-skills](https://github.com/JJ-zhang-92/dsh-skills) | 0 | MITNC-1.0 | declared | HTML | 自建 Agent Skills 精选集：vibecoding / triz-solver / videocut 套件 / answer2paper / api-fox-bug-finder（已脱敏，MITNC-1.0） |
| [jk2500/VeramoWeb](https://github.com/jk2500/VeramoWeb) | — | MITNC-1.0 | confirmed | — | — |
| [jkesh/RealIDE](https://github.com/jkesh/RealIDE) | 0 | MITNC-1.0 | confirmed | JavaScript | — |
| [jLKmDMQk/Rules](https://github.com/jLKmDMQk/Rules) | — | MITNC-1.0 | confirmed | — | — |
| [JohnNuwan/Octopus](https://github.com/JohnNuwan/Octopus) | — | MITNC-1.0 | confirmed | — | — |
| [Johnwikix/ComputeSharpChartDemo](https://github.com/Johnwikix/ComputeSharpChartDemo) | 0 | MITNC-1.0 | confirmed | C# | test |
| [Johnwikix/ComputeSharpDemo](https://github.com/Johnwikix/ComputeSharpDemo) | 0 | MITNC-1.0 | confirmed | C# | 基于 WinUI 3 + ComputeSharp 的 GPU 计算着色器实时渲染示例 |
| [Johnwikix/DXRDemo](https://github.com/Johnwikix/DXRDemo) | 0 | MITNC-1.0 | confirmed | C# | 一个基于 WinUI 3 / .NET 10 的实时 DirectX 12 光线追踪（DXR） 演示程序 |
| [johnyatesiv/personal-site](https://github.com/johnyatesiv/personal-site) | — | MITNC-1.1 | confirmed | — | — |
| [JoJohanse/EmoQunt](https://github.com/JoJohanse/EmoQunt) | — | MITNC-1.0 | confirmed | — | — |
| [JoJohanse/FaceLowLight](https://github.com/JoJohanse/FaceLowLight) | — | MITNC-1.0 | confirmed | — | — |
| [JoJohanse/mandy-total-replace](https://github.com/JoJohanse/mandy-total-replace) | — | MITNC-1.0 | confirmed | — | — |
| [JoJohanse/pelican-bicycle-benchmark](https://github.com/JoJohanse/pelican-bicycle-benchmark) | — | MITNC-1.0 | confirmed | — | — |
| [JoJohanse/rainfall](https://github.com/JoJohanse/rainfall) | — | MITNC-1.0 | confirmed | — | — |
| [jom-io/gorig-om](https://github.com/jom-io/gorig-om) | — | MITNC-1.0 | declared | — | — |
| [Jordan-Hall/talyon](https://github.com/Jordan-Hall/talyon) | — | MITNC-1.0 | declared | — | — |
| [jorgeclaro/lifxware](https://github.com/jorgeclaro/lifxware) | — | MITNC-1.0 | confirmed | — | — |
| [josh-p-dev/Fractalpus](https://github.com/josh-p-dev/Fractalpus) | — | MITNC-1.0 | confirmed | — | — |
| [josh-p-dev/jev_logo_finder](https://github.com/josh-p-dev/jev_logo_finder) | — | MITNC-1.0 | confirmed | — | — |
| [josh-p-dev/Smartscript-Depot](https://github.com/josh-p-dev/Smartscript-Depot) | — | MITNC-1.0 | declared | — | — |
| [JoshWright22/FIREFIGHTER](https://github.com/JoshWright22/FIREFIGHTER) | 0 | MITNC-1.0 | confirmed | Go | Run several AI coding agents (Claude Code, Codex, Gemini, Cursor, Kimi and more) on one computer without it slowing down. Their heavy jobs, like model training, builds and Docker, take turns, and pause the moment you need your PC. Windows, macOS and Linux; one command to install. |
| [JoshWright22/ownfeed](https://github.com/JoshWright22/ownfeed) | 0 | MITNC-1.0 | confirmed | Python | One feed from the sites you already use, ranked by an algorithm you own. CLI + agent skill. |
| [Jsmoder/Infinity-X-for-Xiaomi-Pad-5-Pro-11-elish](https://github.com/Jsmoder/Infinity-X-for-Xiaomi-Pad-5-Pro-11-elish) | — | MITNC-1.1 | confirmed | — | — |
| [JUAN-Azalea/QuickOrange](https://github.com/JUAN-Azalea/QuickOrange) | — | MITNC-1.0 | confirmed | — | — |
| [juantomoo/AinsucaMusicPlayer](https://github.com/juantomoo/AinsucaMusicPlayer) | — | MITNC-1.1 | confirmed | — | — |
| [JunkaiWang-TheoPhy/IntroToQTDA](https://github.com/JunkaiWang-TheoPhy/IntroToQTDA) | — | MITNC-1.0 | confirmed | — | — |
| [JunkaiWang-TheoPhy/Tolas-AI4HEP-agent](https://github.com/JunkaiWang-TheoPhy/Tolas-AI4HEP-agent) | — | MITNC-1.0 | confirmed | — | — |
| [JunkFilesDotExe/owl-cursor](https://github.com/JunkFilesDotExe/owl-cursor) | — | MITNC-1.0 | confirmed | — | — |
| [JunKoProject/mitnc-relay](https://github.com/JunKoProject/mitnc-relay) | 0 | MITNC-1.0 | declared | JavaScript | MITNC Relay: license-preserving snapshots of MITNC-licensed projects. No Anthropic/Claude. |
| [jupiterben/floweros](https://github.com/jupiterben/floweros) | 0 | MITNC-1.0 | declared | TypeScript | — |
| [jush-ai/jush](https://github.com/jush-ai/jush) | — | MITNC-1.0 | confirmed | — | — |
| [justbecauseph/lampas-pipeline](https://github.com/justbecauseph/lampas-pipeline) | — | MITNC-1.0 | confirmed | — | — |
| [JustJoy122/winget-bridge](https://github.com/JustJoy122/winget-bridge) | — | MITNC-1.1 | confirmed | — | — |
| [justmiku39/first-snow-ep15](https://github.com/justmiku39/first-snow-ep15) | — | MITNC-1.0 | declared | — | — |
| [jwestrob/aksha](https://github.com/jwestrob/aksha) | — | MITNC-1.0 | confirmed | — | — |
| [jwestrob/alquemia](https://github.com/jwestrob/alquemia) | — | MITNC-1.0 | confirmed | — | — |
| [jwestrob/Bennu](https://github.com/jwestrob/Bennu) | — | MITNC-1.0 | confirmed | — | — |
| [jwestrob/planet_gen](https://github.com/jwestrob/planet_gen) | — | MITNC-1.0 | confirmed | — | — |
| [jwestrob/Script_Toybox](https://github.com/jwestrob/Script_Toybox) | — | MITNC-1.0 | confirmed | — | — |
| [jwestrob/solenoid_finder](https://github.com/jwestrob/solenoid_finder) | — | MITNC-1.0 | confirmed | — | — |
| [jza10086/AstraeonMusicStudio](https://github.com/jza10086/AstraeonMusicStudio) | 0 | MITNC-1.0 | confirmed | TypeScript | — |
| [jza10086/EasyPicture](https://github.com/jza10086/EasyPicture) | 0 | MITNC-1.0 | confirmed | Python | — |
| [jza10086/UnfinishedGame](https://github.com/jza10086/UnfinishedGame) | 0 | MITNC-1.0 | confirmed | GDScript | — |
| [kabishou11/guildhouse](https://github.com/kabishou11/guildhouse) | — | MITNC-1.0 | confirmed | Python | Governed, self-hosted runtime for long-lived AI agent teams. |
| [KaiQin04/ClawLog](https://github.com/KaiQin04/ClawLog) | 0 | MITNC-1.0 | confirmed | JavaScript | 夾娃娃機遊玩紀錄本，支援 Google 登入和 Firebase 跨裝置同步。Claw machine play diary with Google/Firebase sync. |
| [KaiQin04/tbrain_2021_winter_esun_credit_card_prediction](https://github.com/KaiQin04/tbrain_2021_winter_esun_credit_card_prediction) | 0 | MITNC-1.0 | confirmed | Jupyter Notebook | the 5th place solution for 2021 winter e-sun bank credit card shopping categories prediction. |
| [Kaiser-DMr/Tesla-USB-Root](https://github.com/Kaiser-DMr/Tesla-USB-Root) | — | MITNC-1.0 | confirmed | — | — |
| [kaixinbaba/declaude-win](https://github.com/kaixinbaba/declaude-win) | 0 | MITNC-1.0 | declared | JavaScript | Single-page community manifesto for #DeClaude and MITNC-1.0 (declaude.win) |
| [KaiyuanGONG/177Lu-PSMA-Therapy-Response-Prediction](https://github.com/KaiyuanGONG/177Lu-PSMA-Therapy-Response-Prediction) | — | MITNC-1.0 | confirmed | — | — |
| [KaiyuanGONG/formula-to-pixel](https://github.com/KaiyuanGONG/formula-to-pixel) | — | MITNC-1.0 | confirmed | — | — |
| [KaiyuanGONG/Gloss](https://github.com/KaiyuanGONG/Gloss) | — | MITNC-1.0 | confirmed | — | — |
| [KaiyuanGONG/ML-ReponsePrediction-LuPSMA-RIV2024](https://github.com/KaiyuanGONG/ML-ReponsePrediction-LuPSMA-RIV2024) | — | MITNC-1.0 | confirmed | — | — |
| [KaiyuanGONG/OverlayTrans](https://github.com/KaiyuanGONG/OverlayTrans) | — | MITNC-1.0 | confirmed | — | — |
| [KaiyuanGONG/PAR-S-Generator](https://github.com/KaiyuanGONG/PAR-S-Generator) | — | MITNC-1.0 | confirmed | — | — |
| [KaiyuanGONG/santa-hat-studio](https://github.com/KaiyuanGONG/santa-hat-studio) | — | MITNC-1.0 | confirmed | — | — |
| [Kalopers/overleaf-annotator](https://github.com/Kalopers/overleaf-annotator) | 0 | MITNC-1.0 | declared | JavaScript | — |
| [Kamilaabb/verification-or-capability-transfer](https://github.com/Kamilaabb/verification-or-capability-transfer) | 0 | MITNC-1.0 | confirmed | Python | — |
| [kanvor/AI-Ideas](https://github.com/kanvor/AI-Ideas) | — | MITNC-1.1 | confirmed | — | — |
| [kanvor/digikam-DeepSeek-Harness-tools-](https://github.com/kanvor/digikam-DeepSeek-Harness-tools-) | — | MITNC-1.1 | declared | — | — |
| [kanvor/kanvor](https://github.com/kanvor/kanvor) | — | MITNC-1.1 | confirmed | — | — |
| [kanvor/kanvor.github.io](https://github.com/kanvor/kanvor.github.io) | — | MITNC-1.1 | confirmed | — | — |
| [kanvor/obsidian-operon-deepseek_harness-bridge](https://github.com/kanvor/obsidian-operon-deepseek_harness-bridge) | — | MITNC-1.1 | declared | — | — |
| [kanvor/pokusy](https://github.com/kanvor/pokusy) | — | MITNC-1.1 | confirmed | — | — |
| [kanvor/Vigenere-Cipher](https://github.com/kanvor/Vigenere-Cipher) | — | MITNC-1.1 | confirmed | — | — |
| [karczews/opencode-pr-sidebar](https://github.com/karczews/opencode-pr-sidebar) | — | MITNC-1.1 | confirmed | — | — |
| [karczews/PublicTransportViewer](https://github.com/karczews/PublicTransportViewer) | — | MITNC-1.1 | confirmed | — | — |
| [KarhouTam/quanteval](https://github.com/KarhouTam/quanteval) | — | MITNC-1.1 | confirmed | — | — |
| [KarlAurora/LuckyGemini](https://github.com/KarlAurora/LuckyGemini) | 0 | MITNC-1.0 | declared | TypeScript | Native Antigravity CLI (agy) AI plugin for LuckyLilliaBot with persona, SillyTavern lorebooks, forgetting group memory, presence/affect & multimodal support. |
| [kasuganosora/sqlexec](https://github.com/kasuganosora/sqlexec) | 0 | MITNC-1.0 | confirmed | Go | SQLExec is a MySQL-compatible database engine written in Go. It can run as a standalone server or be embedded as an in-process library in your Go applications. |
| [kavediyaharsh/agentmlops](https://github.com/kavediyaharsh/agentmlops) | — | MITNC-1.1 | confirmed | — | — |
| [kavediyaharsh/btech_final_year_project](https://github.com/kavediyaharsh/btech_final_year_project) | — | MITNC-1.1 | confirmed | — | — |
| [kavediyaharsh/school-project-ekart.com](https://github.com/kavediyaharsh/school-project-ekart.com) | — | MITNC-1.1 | confirmed | — | — |
| [Kazehaya395/lytrize_UI_redesign](https://github.com/Kazehaya395/lytrize_UI_redesign) | 0 | MITNC-1.0 | confirmed | Python | — |
| [kcocoa/kcocoa.github.io](https://github.com/kcocoa/kcocoa.github.io) | — | MITNC-1.0 | declared | — | — |
| [kehao95/ipse](https://github.com/kehao95/ipse) | — | MITNC-1.1 | declared | — | — |
| [Ken-Andre/tactus](https://github.com/Ken-Andre/tactus) | — | MITNC-1.1 | declared | — | — |
| [kenzietann/pvzinjector](https://github.com/kenzietann/pvzinjector) | 0 | MITNC-1.0 | confirmed | C++ | Plant vs Zombie GOTY Edition Infinite Sun + No Cooldown Injector! |
| [kerlico/kerlico](https://github.com/kerlico/kerlico) | — | MITNC-1.0 | declared | — | — |
| [kernel-tye/air-combat](https://github.com/kernel-tye/air-combat) | — | MITNC-1.1 | confirmed | — | — |
| [Kevinjiangnan/collaborative-de-ai-rewriting](https://github.com/Kevinjiangnan/collaborative-de-ai-rewriting) | 0 | MITNC-1.0 | declared | Python | 中文严谨与半正式书面语协作式去AI改写技能：保真为底线、脉络先于字词 |
| [Kevinjiangnan/Truegrain](https://github.com/Kevinjiangnan/Truegrain) | 0 | MITNC-1.0 | declared | — | Truegrain — A dual-skill de-AI rewriting suite for formal Chinese prose. No blacklists, no colloquial wash. Hard facts locked, plain-text first. |
| [kherrick/hacker-news](https://github.com/kherrick/hacker-news) | — | MITNC-1.0 | declared | — | — |
| [kherrick/news-summary](https://github.com/kherrick/news-summary) | — | MITNC-1.0 | declared | — | — |
| [KhomDev/no-gpu-no-gatekeepers](https://github.com/KhomDev/no-gpu-no-gatekeepers) | 0 | MITNC-1.0 | declared | Python | CPU-only AI contributor skill — ship real PRs, repros & reviews to open-weights AI repos from any laptop. No GPU, no gatekeepers. |
| [KhomDev/nosorry](https://github.com/KhomDev/nosorry) | — | MITNC-1.1 | confirmed | — | — |
| [KhomDev/priorart](https://github.com/KhomDev/priorart) | — | MITNC-1.1 | declared | — | — |
| [KhomDev/realism-gate](https://github.com/KhomDev/realism-gate) | — | MITNC-1.0 | confirmed | — | — |
| [KhomDev/rugproof](https://github.com/KhomDev/rugproof) | — | MITNC-1.1 | confirmed | — | — |
| [KhomDev/suspect](https://github.com/KhomDev/suspect) | — | MITNC-1.1 | declared | — | — |
| [KhomDev/TriagePay](https://github.com/KhomDev/TriagePay) | — | MITNC-1.1 | declared | — | — |
| [KhomDev/vibe-wallet](https://github.com/KhomDev/vibe-wallet) | — | MITNC-1.1 | declared | — | — |
| [KhomDev/vyper-scales](https://github.com/KhomDev/vyper-scales) | — | MITNC-1.1 | declared | — | — |
| [KhomDev/vyper-upgrade-receipt](https://github.com/KhomDev/vyper-upgrade-receipt) | — | MITNC-1.1 | declared | — | — |
| [Kihara777/NixKits](https://github.com/Kihara777/NixKits) | — | MITNC-1.1 | confirmed | — | — |
| [Kiki2018888/showa-print-layer](https://github.com/Kiki2018888/showa-print-layer) | 0 | MITNC-1.0 | declared | JavaScript | 昭和图形：和纸、少色硬色与粗明朝排印的便携美术技能（MITNC-1.0） |
| [kilworks/descent-of-writing](https://github.com/kilworks/descent-of-writing) | 0 | MITNC-1.0 | declared | Python | The 218 scripts of ISO 15924 drawn as one family tree, with each of Glottolog's 8,587 languages under the script it is written in. |
| [kilworks/twitch-chat-translator](https://github.com/kilworks/twitch-chat-translator) | — | MITNC-1.0 | declared | — | — |
| [kino-koki/SimplCore](https://github.com/kino-koki/SimplCore) | 0 | MITNC-1.0 | declared | Python | 纯谱卷积（SGC）序列架构研究实现：无注意力算子，训练走 FFT、推理走 O(1) IIR 流式；含纯度守卫、等预算对照与诚实边界 |
| [kipmaze/dusk-patrol](https://github.com/kipmaze/dusk-patrol) | — | MITNC-1.1 | confirmed | — | — |
| [kirafishy/exotic-classitem-wishlist](https://github.com/kirafishy/exotic-classitem-wishlist) | 0 | MITNC-1.0 | confirmed | — | — |
| [KirisameRyan/airen](https://github.com/KirisameRyan/airen) | 0 | MITNC-1.0 | confirmed | Ren'Py | — |
| [kiroshi-2077/shell-cassandra](https://github.com/kiroshi-2077/shell-cassandra) | — | MITNC-1.0 | confirmed | — | — |
| [KitvisetLabs/Love-Money-AI-GPTs](https://github.com/KitvisetLabs/Love-Money-AI-GPTs) | — | MITNC-1.1 | confirmed | — | — |
| [KitvisetLabs/UQPU-GPU-Replacement-Research](https://github.com/KitvisetLabs/UQPU-GPU-Replacement-Research) | — | MITNC-1.1 | confirmed | — | — |
| [kkkamur07/active-opd](https://github.com/kkkamur07/active-opd) | — | MITNC-1.0 | declared | — | — |
| [kkkamur07/cdtm-community-tool](https://github.com/kkkamur07/cdtm-community-tool) | — | MITNC-1.0 | declared | — | — |
| [kkkamur07/eye-window](https://github.com/kkkamur07/eye-window) | — | MITNC-1.0 | declared | — | — |
| [kkkamur07/food103seg-calories](https://github.com/kkkamur07/food103seg-calories) | — | MITNC-1.0 | confirmed | — | — |
| [kkkamur07/geneformer-distillation](https://github.com/kkkamur07/geneformer-distillation) | — | MITNC-1.0 | confirmed | — | — |
| [kkkamur07/indic-modernBERT](https://github.com/kkkamur07/indic-modernBERT) | — | MITNC-1.0 | declared | — | — |
| [kkkamur07/nomikos](https://github.com/kkkamur07/nomikos) | — | MITNC-1.0 | declared | — | — |
| [kkkamur07/port-sim](https://github.com/kkkamur07/port-sim) | — | MITNC-1.0 | confirmed | — | — |
| [kkkamur07/SCA-Paper-Code](https://github.com/kkkamur07/SCA-Paper-Code) | — | MITNC-1.0 | declared | — | — |
| [kkkamur07/skima](https://github.com/kkkamur07/skima) | — | MITNC-1.0 | confirmed | — | — |
| [kkkamur07/slm](https://github.com/kkkamur07/slm) | — | MITNC-1.0 | declared | — | — |
| [kkkamur07/slm-distill](https://github.com/kkkamur07/slm-distill) | — | MITNC-1.0 | confirmed | — | — |
| [kkkamur07/TensorTonic-Solutions](https://github.com/kkkamur07/TensorTonic-Solutions) | — | MITNC-1.0 | declared | — | — |
| [kkkk2323/droi](https://github.com/kkkk2323/droi) | — | MITNC-1.0 | confirmed | — | — |
| [klay7w/NaiBox](https://github.com/klay7w/NaiBox) | — | MITNC-1.0 | declared | — | — |
| [klinecharts/KLineChart](https://github.com/klinecharts/KLineChart) | — | MITNC-1.0 | confirmed | — | — |
| [klkjkj-a/equation-editor](https://github.com/klkjkj-a/equation-editor) | — | MITNC-1.1 | confirmed | — | — |
| [KnightChaser/gdtm](https://github.com/KnightChaser/gdtm) | 0 | MITNC-1.0 | confirmed | Go | Desktop application for transferring large ordinary binary files between a local Windows filesystem and Google Drive |
| [knzdotdev/go-scrape-yourself](https://github.com/knzdotdev/go-scrape-yourself) | 0 | MITNC-1.0 | confirmed | Python | — |
| [koishi-lic/frost-violet-cat](https://github.com/koishi-lic/frost-violet-cat) | 0 | MITNC-1.0 | confirmed | Python | — |
| [kojah/boiler](https://github.com/kojah/boiler) | — | MITNC-1.1 | confirmed | — | — |
| [kojah/gha-workflows](https://github.com/kojah/gha-workflows) | — | MITNC-1.1 | confirmed | — | — |
| [kojah/hyrule](https://github.com/kojah/hyrule) | — | MITNC-1.1 | confirmed | — | — |
| [kojah/resume](https://github.com/kojah/resume) | — | MITNC-1.1 | confirmed | — | — |
| [KomeiDiSanXian/remilia](https://github.com/KomeiDiSanXian/remilia) | — | MITNC-1.1 | confirmed | — | — |
| [kongtou20070406/BAAA](https://github.com/kongtou20070406/BAAA) | — | MITNC-1.0 | confirmed | — | — |
| [kongtou20070406/Beyond-Sequential-Scanning](https://github.com/kongtou20070406/Beyond-Sequential-Scanning) | — | MITNC-1.0 | confirmed | — | — |
| [kongtou20070406/FERN-350M-Chat](https://github.com/kongtou20070406/FERN-350M-Chat) | — | MITNC-1.0 | confirmed | — | — |
| [kongtou20070406/FERN-Looped-LM](https://github.com/kongtou20070406/FERN-Looped-LM) | — | MITNC-1.0 | confirmed | — | — |
| [kongtou20070406/magpie-obelisk-usage](https://github.com/kongtou20070406/magpie-obelisk-usage) | — | MITNC-1.0 | confirmed | — | — |
| [kongtou20070406/proofline](https://github.com/kongtou20070406/proofline) | — | MITNC-1.0 | confirmed | — | — |
| [KoniKee/TMD_Type-Markdown](https://github.com/KoniKee/TMD_Type-Markdown) | — | MITNC-1.1 | confirmed | — | — |
| [KoperPlie/Koisuru-Music](https://github.com/KoperPlie/Koisuru-Music) | — | MITNC-1.0 | confirmed | — | — |
| [kostyk348/lost-tech-museum](https://github.com/kostyk348/lost-tech-museum) | — | MITNC-1.0 | confirmed | — | — |
| [KoushikDasika/BobsYourUncle](https://github.com/KoushikDasika/BobsYourUncle) | 0 | MITNC-1.0 | confirmed | TypeScript | — |
| [KoviOfficial/CSU-Pulse](https://github.com/KoviOfficial/CSU-Pulse) | — | MITNC-1.0 | confirmed | — | — |
| [krisfengx/workbuddy-switch](https://github.com/krisfengx/workbuddy-switch) | — | MITNC-1.1 | confirmed | — | — |
| [kshitijdesai99/kshitij-harness](https://github.com/kshitijdesai99/kshitij-harness) | — | MITNC-1.1 | declared | — | — |
| [ksze/PeerAuth](https://github.com/ksze/PeerAuth) | — | MITNC-1.1 | confirmed | — | — |
| [Ktclat/Neko-Frp-Launcher](https://github.com/Ktclat/Neko-Frp-Launcher) | 0 | MITNC-1.0 | confirmed | C# | ⚡ A lightweight, native, and high-performance GUI launcher for frp on Windows. Built with .NET 8. |
| [kuangwenjie2323/CloudR2](https://github.com/kuangwenjie2323/CloudR2) | — | MITNC-1.1 | declared | — | — |
| [kuosuko/jarvis-orb](https://github.com/kuosuko/jarvis-orb) | — | MITNC-1.0 | confirmed | — | — |
| [kurisu994/phone_data](https://github.com/kurisu994/phone_data) | — | MITNC-1.0 | declared | — | — |
| [kururin-ittyan/kosen_resisut_term_exam](https://github.com/kururin-ittyan/kosen_resisut_term_exam) | 0 | MITNC-1.0 | confirmed | — | — |
| [kururin-ittyan/ReGatePRO7](https://github.com/kururin-ittyan/ReGatePRO7) | 0 | MITNC-1.0 | confirmed | HTML | — |
| [kusakpalazzi/fastdrop](https://github.com/kusakpalazzi/fastdrop) | — | MITNC-1.1 | declared | — | — |
| [kvker/AiStepUniApp](https://github.com/kvker/AiStepUniApp) | — | MITNC-1.0 | confirmed | — | — |
| [kvker/books](https://github.com/kvker/books) | — | MITNC-1.0 | confirmed | — | — |
| [kvker/dsh-acw-plugin](https://github.com/kvker/dsh-acw-plugin) | — | MITNC-1.0 | confirmed | — | — |
| [kvker/go_top](https://github.com/kvker/go_top) | — | MITNC-1.0 | confirmed | — | — |
| [kvker/NaturalIdyllicCalmEscape](https://github.com/kvker/NaturalIdyllicCalmEscape) | — | MITNC-1.0 | confirmed | — | — |
| [KwanYuChuk/Google-Earth-Engine](https://github.com/KwanYuChuk/Google-Earth-Engine) | 0 | MITNC-1.0 | confirmed | Jupyter Notebook | — |
| [kwfcfc/wa-agent](https://github.com/kwfcfc/wa-agent) | — | MITNC-1.0 | declared | — | — |
| [kyh0703/korean-temple.nvim](https://github.com/kyh0703/korean-temple.nvim) | — | MITNC-1.0 | declared | — | — |
| [kyle0518/ai-course-labs](https://github.com/kyle0518/ai-course-labs) | — | MITNC-1.0 | confirmed | — | — |
| [kyle0518/vlsi-course-labs](https://github.com/kyle0518/vlsi-course-labs) | — | MITNC-1.0 | confirmed | — | — |
| [Kyrjzos/fanqie-author-extension](https://github.com/Kyrjzos/fanqie-author-extension) | 0 | MITNC-1.0 | declared | TypeScript | 面向番茄小说作者端的 Manifest V3 浏览器扩展：作品管理、草稿箱按章分卷计划与章节发布辅助（MITNC-1.0） |
| [L0dyv/NewTab](https://github.com/L0dyv/NewTab) | — | MITNC-1.0 | declared | — | — |
| [l1n80x/agplnc-license](https://github.com/l1n80x/agplnc-license) | — | MITNC-1.0 | declared | — | — |
| [LaChimere/agent-coding](https://github.com/LaChimere/agent-coding) | — | MITNC-1.0 | confirmed | — | — |
| [laggycomputer/dotfiles](https://github.com/laggycomputer/dotfiles) | — | MITNC-1.1 | confirmed | — | — |
| [laggycomputer/lcsg-problemsets](https://github.com/laggycomputer/lcsg-problemsets) | — | MITNC-1.1 | confirmed | — | — |
| [Lambholl/gimbal-tracking](https://github.com/Lambholl/gimbal-tracking) | — | MITNC-1.1 | confirmed | — | — |
| [laroy-sh/obsidian-ai-link-summarizer](https://github.com/laroy-sh/obsidian-ai-link-summarizer) | 0 | MITNC-1.0 | declared | TypeScript | Right-click a URL or Markdown link in the editor and summarize it with Gemini, OpenAI, or Claude. |
| [Last-emo-boy/cfxpowerc20](https://github.com/Last-emo-boy/cfxpowerc20) | — | MITNC-1.0 | declared | — | — |
| [Last-emo-boy/Fluxia](https://github.com/Last-emo-boy/Fluxia) | — | MITNC-1.0 | confirmed | — | — |
| [Last-emo-boy/LeetCode-Journey](https://github.com/Last-emo-boy/LeetCode-Journey) | — | MITNC-1.0 | confirmed | — | — |
| [Last-emo-boy/Luogu-Journey](https://github.com/Last-emo-boy/Luogu-Journey) | — | MITNC-1.0 | confirmed | — | — |
| [Last-emo-boy/OKXbot](https://github.com/Last-emo-boy/OKXbot) | — | MITNC-1.0 | confirmed | — | — |
| [Last-emo-boy/One-Liner-Magic](https://github.com/Last-emo-boy/One-Liner-Magic) | — | MITNC-1.0 | confirmed | — | — |
| [Last-emo-boy/Swarm](https://github.com/Last-emo-boy/Swarm) | — | MITNC-1.0 | declared | — | — |
| [lastbattle/MapleLib](https://github.com/lastbattle/MapleLib) | — | MITNC-1.0 | confirmed | — | — |
| [lastbattle/WzImg-MCP-Server](https://github.com/lastbattle/WzImg-MCP-Server) | — | MITNC-1.0 | confirmed | — | — |
| [late-in-autumn/dsh-portable](https://github.com/late-in-autumn/dsh-portable) | 0 | MITNC-1.0 | confirmed | PowerShell | Turn DeepSeek Harness vendor-agnostic |
| [lazhenyi/act](https://github.com/lazhenyi/act) | — | MITNC-1.0 | confirmed | — | — |
| [LazyAGI/LazyCoding](https://github.com/LazyAGI/LazyCoding) | — | MITNC-1.1 | declared | — | — |
| [lbyxiaolizi/xlmage](https://github.com/lbyxiaolizi/xlmage) | — | MITNC-1.1 | declared | — | — |
| [lckeji1314/wsyh](https://github.com/lckeji1314/wsyh) | — | MITNC-1.1 | confirmed | — | — |
| [LE0ST/CircuitMedic](https://github.com/LE0ST/CircuitMedic) | — | MITNC-1.1 | confirmed | — | — |
| [lean-retarget/lean-retarget](https://github.com/lean-retarget/lean-retarget) | — | MITNC-1.0 | confirmed | — | — |
| [ledmaster/AvitoSolution](https://github.com/ledmaster/AvitoSolution) | — | MITNC-1.0 | confirmed | — | — |
| [ledmaster/clippy-adagrad](https://github.com/ledmaster/clippy-adagrad) | — | MITNC-1.0 | confirmed | — | — |
| [ledmaster/english_tutorials](https://github.com/ledmaster/english_tutorials) | — | MITNC-1.0 | confirmed | — | — |
| [ledmaster/gpt-summarizer](https://github.com/ledmaster/gpt-summarizer) | — | MITNC-1.0 | confirmed | — | — |
| [ledmaster/learningcandlesticks](https://github.com/ledmaster/learningcandlesticks) | — | MITNC-1.0 | confirmed | — | — |
| [ledmaster/machinelearninginadimplencia](https://github.com/ledmaster/machinelearninginadimplencia) | — | MITNC-1.0 | confirmed | — | — |
| [ledmaster/meli2020](https://github.com/ledmaster/meli2020) | — | MITNC-1.0 | confirmed | — | — |
| [ledmaster/ml-mania-2026](https://github.com/ledmaster/ml-mania-2026) | — | MITNC-1.0 | confirmed | — | — |
| [ledmaster/multiple_steps_neural_network](https://github.com/ledmaster/multiple_steps_neural_network) | — | MITNC-1.0 | confirmed | — | — |
| [ledmaster/notebooks_tutoriais](https://github.com/ledmaster/notebooks_tutoriais) | — | MITNC-1.0 | confirmed | — | — |
| [ledmaster/recomendacaomachinelearning](https://github.com/ledmaster/recomendacaomachinelearning) | — | MITNC-1.0 | confirmed | — | — |
| [ledmaster/swing](https://github.com/ledmaster/swing) | — | MITNC-1.0 | confirmed | — | — |
| [ledmaster/TimeSeriesForecasting](https://github.com/ledmaster/TimeSeriesForecasting) | — | MITNC-1.0 | confirmed | — | — |
| [ledmaster/TutorialEnsemble](https://github.com/ledmaster/TutorialEnsemble) | — | MITNC-1.0 | confirmed | — | — |
| [ledmaster/TutorialTitanic](https://github.com/ledmaster/TutorialTitanic) | — | MITNC-1.0 | confirmed | — | — |
| [ledmaster/tw-bert](https://github.com/ledmaster/tw-bert) | — | MITNC-1.0 | confirmed | — | — |
| [ledmaster/unified-embeddings](https://github.com/ledmaster/unified-embeddings) | — | MITNC-1.0 | confirmed | — | — |
| [leeeboo/stryd](https://github.com/leeeboo/stryd) | — | MITNC-1.0 | confirmed | — | — |
| [legeling/skylines-map-kit](https://github.com/legeling/skylines-map-kit) | — | MITNC-1.0 | declared | — | — |
| [LelandJin/Civ6-2K-Online-Fix](https://github.com/LelandJin/Civ6-2K-Online-Fix) | 0 | MITNC-1.0 | confirmed | C++ | Civilization VI 2K Online Fix (1.0.12.68 / 1.0.12.72 / 1.0.12.74) with 2K DNS/DoH/hosts & Mod Auto-Download repair, based on yeeesy/Civ6-2K-Online-Fix |
| [LelandJin/geoip](https://github.com/LelandJin/geoip) | 0 | MITNC-1.0 | confirmed | — | — |
| [LelandJin/ghosternus-id](https://github.com/LelandJin/ghosternus-id) | 0 | MITNC-1.0 | confirmed | JavaScript | Signed SSH public-key registry for Ghosternus ID |
| [LelandJin/git_tutorial](https://github.com/LelandJin/git_tutorial) | 0 | MITNC-1.0 | confirmed | HTML | — |
| [LelandJin/Yunzhizhuang_miniapp](https://github.com/LelandJin/Yunzhizhuang_miniapp) | 0 | MITNC-1.0 | confirmed | JavaScript | — |
| [lemonhall/douban-del](https://github.com/lemonhall/douban-del) | 0 | MITNC-1.0 | declared | JavaScript | 批量删除豆瓣广播的工具，慎用，暂时只做了模拟删除功能，不能删除任何真正的广播 |
| [lemonhall/dsh-calendar-dock](https://github.com/lemonhall/dsh-calendar-dock) | 0 | MITNC-1.0 | confirmed | JavaScript | DSH 右侧栏通用日历：月视图 + 当天事件 + 接下来；本地存储，Agent 也能加删勾（calendar_panel）。 |
| [lemonhall/GodotUniversalIntentPlugin-Android](https://github.com/lemonhall/GodotUniversalIntentPlugin-Android) | 0 | MITNC-1.0 | confirmed | Kotlin | — |
| [lemonhall/jingziqi](https://github.com/lemonhall/jingziqi) | 0 | MITNC-1.0 | confirmed | Python | — |
| [lemonhall/machine_audio_rag](https://github.com/lemonhall/machine_audio_rag) | 0 | MITNC-1.0 | confirmed | Python | — |
| [lemonhall/Missile_Command](https://github.com/lemonhall/Missile_Command) | 0 | MITNC-1.0 | declared | JavaScript | — |
| [lemonhall/novel](https://github.com/lemonhall/novel) | 0 | MITNC-1.0 | declared | GDScript | — |
| [lemonhall/portix](https://github.com/lemonhall/portix) | 0 | MITNC-1.0 | declared | — | — |
| [LemonJuice95/flandre-bot-framework](https://github.com/LemonJuice95/flandre-bot-framework) | — | MITNC-1.0 | declared | — | — |
| [leNicDev/honeypot](https://github.com/leNicDev/honeypot) | — | MITNC-1.1 | declared | — | — |
| [leobaldiga/interview-transcriber](https://github.com/leobaldiga/interview-transcriber) | — | MITNC-1.1 | confirmed | — | — |
| [LeoHChen/boilerplate](https://github.com/LeoHChen/boilerplate) | 0 | MITNC-1.0 | confirmed | Shell | Boilerplate for all kinds |
| [LeoHChen/story-contract-tool](https://github.com/LeoHChen/story-contract-tool) | 0 | MITNC-1.0 | confirmed | Go | A CLI tool to interact with Smart Contract on Story |
| [LeoLin990405/livedub](https://github.com/LeoLin990405/livedub) | — | MITNC-1.0 | declared | — | — |
| [LeoMengTCM/anyrouter-claude-code-proxy](https://github.com/LeoMengTCM/anyrouter-claude-code-proxy) | — | MITNC-1.0 | confirmed | — | — |
| [LeoMengTCM/Bibliometric-Data-Consolidation-Tool](https://github.com/LeoMengTCM/Bibliometric-Data-Consolidation-Tool) | — | MITNC-1.0 | confirmed | — | — |
| [LeoMengTCM/blunt-review](https://github.com/LeoMengTCM/blunt-review) | — | MITNC-1.0 | confirmed | — | — |
| [LeoMengTCM/claude-code-subagent-thinking-fix](https://github.com/LeoMengTCM/claude-code-subagent-thinking-fix) | — | MITNC-1.0 | confirmed | — | — |
| [LeoMengTCM/Leo-ROI-Zoom-Tool](https://github.com/LeoMengTCM/Leo-ROI-Zoom-Tool) | — | MITNC-1.0 | confirmed | — | — |
| [LeoMengTCM/MockTrade](https://github.com/LeoMengTCM/MockTrade) | — | MITNC-1.0 | confirmed | — | — |
| [LeoMengTCM/PERSIST](https://github.com/LeoMengTCM/PERSIST) | — | MITNC-1.0 | confirmed | — | — |
| [LeonardSEO/ai-hairstyle-advisor](https://github.com/LeonardSEO/ai-hairstyle-advisor) | 0 | MITNC-1.0 | confirmed | Python | — |
| [LeonardSEO/Data-Preparation-and-Generation-for-LLM-Training](https://github.com/LeonardSEO/Data-Preparation-and-Generation-for-LLM-Training) | 0 | MITNC-1.0 | declared | Jupyter Notebook | Data Preparation and Generation for LLM Training |
| [LeonardSEO/github-viral-launch](https://github.com/LeonardSEO/github-viral-launch) | 0 | MITNC-1.0 | declared | HTML | An agent skill that turns 16 launch checks into a stronger GitHub repo, real demos, and an organic growth plan. |
| [LeonDevLifeLog/QuotaLens](https://github.com/LeonDevLifeLog/QuotaLens) | — | MITNC-1.0 | confirmed | — | — |
| [leonlin21/pen-spinning](https://github.com/leonlin21/pen-spinning) | — | MITNC-1.0 | confirmed | — | — |
| [leostudiooo/nerolisubs](https://github.com/leostudiooo/nerolisubs) | — | MITNC-1.0 | declared | — | — |
| [leowzz/midbox](https://github.com/leowzz/midbox) | — | MITNC-1.0 | declared | — | — |
| [letr007/letcode](https://github.com/letr007/letcode) | — | MITNC-1.0 | declared | — | — |
| [lf7817/lumi_apps](https://github.com/lf7817/lumi_apps) | — | MITNC-1.0 | confirmed | — | — |
| [lfc070213/pagesai](https://github.com/lfc070213/pagesai) | — | MITNC-1.1 | confirmed | — | — |
| [lfc070213/slides-to-handout](https://github.com/lfc070213/slides-to-handout) | — | MITNC-1.1 | declared | — | — |
| [Li-Lantao/ledgerloom](https://github.com/Li-Lantao/ledgerloom) | — | MITNC-1.0 | confirmed | — | — |
| [li94930148/xmt](https://github.com/li94930148/xmt) | — | MITNC-1.1 | confirmed | — | — |
| [liang9886703/codex-pet-hina-chono](https://github.com/liang9886703/codex-pet-hina-chono) | — | MITNC-1.1 | confirmed | — | — |
| [liang9886703/gitalk](https://github.com/liang9886703/gitalk) | — | MITNC-1.1 | confirmed | — | — |
| [liang9886703/my-workflow](https://github.com/liang9886703/my-workflow) | — | MITNC-1.1 | confirmed | — | — |
| [liang9886703/myfriends](https://github.com/liang9886703/myfriends) | — | MITNC-1.1 | confirmed | — | — |
| [liang9886703/speak-selection](https://github.com/liang9886703/speak-selection) | — | MITNC-1.1 | confirmed | — | — |
| [liansishen/EasyTechnology](https://github.com/liansishen/EasyTechnology) | — | MITNC-1.0 | confirmed | — | — |
| [Liccsu/synclink](https://github.com/Liccsu/synclink) | — | MITNC-1.0 | declared | — | — |
| [lichenxicatapple-blip/dev-anywhere](https://github.com/lichenxicatapple-blip/dev-anywhere) | — | MITNC-1.0 | confirmed | — | — |
| [lidongJMX/lottery-v3](https://github.com/lidongJMX/lottery-v3) | 0 | MITNC-1.0 | confirmed | Vue | — |
| [lifeich1/zsrc](https://github.com/lifeich1/zsrc) | 0 | MITNC-1.0 | confirmed | Shell | My Scripts |
| [LIghtJUNction/meter](https://github.com/LIghtJUNction/meter) | 0 | MITNC-1.0 | declared | Rust | Account, OAuth, resource access, and traffic billing service for SSMCP (MITNC-1.0) |
| [lightning-goats/nsec_oracle](https://github.com/lightning-goats/nsec_oracle) | 0 | MITNC-1.0 | declared | Python | LNBits Nsec Bunker Extension - Centralized Nostr key vault and signing oracle for LNBits extensions |
| [lightningbolts/3d-slicer](https://github.com/lightningbolts/3d-slicer) | 0 | MITNC-1.0 | declared | TypeScript | — |
| [lightningbolts/click-split](https://github.com/lightningbolts/click-split) | 0 | MITNC-1.0 | confirmed | TypeScript | — |
| [lightningbolts/click-split-app](https://github.com/lightningbolts/click-split-app) | 0 | MITNC-1.0 | confirmed | Swift | — |
| [lightningbolts/lightningbolts.github.io](https://github.com/lightningbolts/lightningbolts.github.io) | 0 | MITNC-1.0 | declared | — | — |
| [lightningbolts/pathfinder](https://github.com/lightningbolts/pathfinder) | 0 | MITNC-1.0 | declared | JavaScript | — |
| [lightningbolts/Project-Delta](https://github.com/lightningbolts/Project-Delta) | 0 | MITNC-1.0 | declared | Python | — |
| [lijianqiao/pi-agent-rust](https://github.com/lijianqiao/pi-agent-rust) | 0 | MITNC-1.0 | declared | Rust | Rust reimplementation of the pi coding agent: terminal CLI, multi-provider LLM API, sessions, tools, and MCP. Compatible with original session, settings, and credential formats.pi 编码助手的 Rust 重写：终端 CLI、多模型 API、会话、工具与 MCP，兼容原版会话、设置与凭据格式。 |
| [Like6666666666/HomeLens-Open](https://github.com/Like6666666666/HomeLens-Open) | — | MITNC-1.1 | declared | — | — |
| [Like6666666666/obsidian-code-assist](https://github.com/Like6666666666/obsidian-code-assist) | — | MITNC-1.1 | declared | — | — |
| [Like6666666666/obsidian-fixed-templates](https://github.com/Like6666666666/obsidian-fixed-templates) | — | MITNC-1.1 | declared | — | — |
| [lildanger/dsh-skin-win2000](https://github.com/lildanger/dsh-skin-win2000) | — | MITNC-1.0 | declared | — | — |
| [LilZeeCN/zee-rp](https://github.com/LilZeeCN/zee-rp) | — | MITNC-1.0 | declared | — | — |
| [LImingcheng07/radon](https://github.com/LImingcheng07/radon) | — | MITNC-1.1 | confirmed | — | — |
| [linces/delphi-lc214-cclasstrib-reforma-2027](https://github.com/linces/delphi-lc214-cclasstrib-reforma-2027) | 0 | MITNC-1.0 | declared | Pascal | Standalone Object Pascal (Delphi 10.3-13.2) unit for Brazil LC 214/2025 IBS/CBS cClassTrib table and 2026-2033 transition schedule (MITNC-1.0) |
| [lingbai-kong/AOE](https://github.com/lingbai-kong/AOE) | — | MITNC-1.0 | declared | — | — |
| [lingbai-kong/MIPS54-multicycle-CPU](https://github.com/lingbai-kong/MIPS54-multicycle-CPU) | — | MITNC-1.0 | declared | — | — |
| [LingInXAC/hd2d-art-pipeline](https://github.com/LingInXAC/hd2d-art-pipeline) | 0 | MITNC-1.0 | declared | Python | Open-source HD-2D game art production rules, offline post-processing CLI, standalone Godot 4 shaders, and Agent Skill (MITNC-1.0) |
| [lingmulongtai/AeroGrid-3D](https://github.com/lingmulongtai/AeroGrid-3D) | — | MITNC-1.1 | confirmed | — | — |
| [lingmulongtai/amazon-photos-fast-uploader](https://github.com/lingmulongtai/amazon-photos-fast-uploader) | — | MITNC-1.1 | confirmed | — | — |
| [lingmulongtai/CodexBar-Mac-Mobile-Connect](https://github.com/lingmulongtai/CodexBar-Mac-Mobile-Connect) | — | MITNC-1.1 | confirmed | — | — |
| [lingmulongtai/InstaFrame](https://github.com/lingmulongtai/InstaFrame) | — | MITNC-1.1 | declared | — | — |
| [lingmulongtai/InstaFrame-Lab](https://github.com/lingmulongtai/InstaFrame-Lab) | — | MITNC-1.1 | declared | — | — |
| [lingmulongtai/muse-glimmer-apple-silicon](https://github.com/lingmulongtai/muse-glimmer-apple-silicon) | — | MITNC-1.1 | declared | — | — |
| [lingmulongtai/norn](https://github.com/lingmulongtai/norn) | — | MITNC-1.1 | confirmed | — | — |
| [lingmulongtai/OceanFPV](https://github.com/lingmulongtai/OceanFPV) | — | MITNC-1.1 | confirmed | — | — |
| [lingmulongtai/SkyCopilot](https://github.com/lingmulongtai/SkyCopilot) | — | MITNC-1.1 | confirmed | — | — |
| [lingmulongtai/t3-code-liquid-glass-theme](https://github.com/lingmulongtai/t3-code-liquid-glass-theme) | — | MITNC-1.1 | confirmed | — | — |
| [lingmulongtai/t3code-discord-presence](https://github.com/lingmulongtai/t3code-discord-presence) | — | MITNC-1.1 | declared | — | — |
| [lingmulongtai/Takibi](https://github.com/lingmulongtai/Takibi) | — | MITNC-1.1 | confirmed | — | — |
| [lingyaochu/elenchus](https://github.com/lingyaochu/elenchus) | — | MITNC-1.0 | declared | — | — |
| [linyuye/academic-report-workflow-skill](https://github.com/linyuye/academic-report-workflow-skill) | 0 | MITNC-1.0 | confirmed | Python | — |
| [linyuye/zhs_crawler](https://github.com/linyuye/zhs_crawler) | 0 | MITNC-1.0 | declared | Python | 智慧树视频爬虫 |
| [ListeningPost/Conjur3Cad](https://github.com/ListeningPost/Conjur3Cad) | — | MITNC-1.0 | confirmed | — | — |
| [ListeningPost/conspicuous-compilation](https://github.com/ListeningPost/conspicuous-compilation) | — | MITNC-1.0 | confirmed | — | — |
| [ListeningPost/LP-Decision-Audio-12B](https://github.com/ListeningPost/LP-Decision-Audio-12B) | — | MITNC-1.0 | confirmed | — | — |
| [ListeningPost/open-firmware-manager](https://github.com/ListeningPost/open-firmware-manager) | — | MITNC-1.0 | confirmed | — | — |
| [ListeningPost/steadystate](https://github.com/ListeningPost/steadystate) | — | MITNC-1.0 | confirmed | — | — |
| [ListeningPost/vibeline](https://github.com/ListeningPost/vibeline) | — | MITNC-1.0 | confirmed | — | — |
| [litany-lty/CoursePilot](https://github.com/litany-lty/CoursePilot) | — | MITNC-1.0 | declared | — | — |
| [litany-lty/elidli-x-avatar-banner-fusion-skill](https://github.com/litany-lty/elidli-x-avatar-banner-fusion-skill) | — | MITNC-1.0 | declared | — | — |
| [littlecharmastermade/DaFeiYu-petForCodex](https://github.com/littlecharmastermade/DaFeiYu-petForCodex) | — | MITNC-1.1 | declared | — | — |
| [LittleJake/android_kernel_oneplus_msm8996_halium_11](https://github.com/LittleJake/android_kernel_oneplus_msm8996_halium_11) | — | MITNC-1.1 | confirmed | — | — |
| [LittleJake/apple-battery-health-vercel](https://github.com/LittleJake/apple-battery-health-vercel) | — | MITNC-1.0 | declared | — | — |
| [LittleJake/Arduino-ioT-DoorLock](https://github.com/LittleJake/Arduino-ioT-DoorLock) | — | MITNC-1.0 | declared | — | — |
| [LittleJake/live2d-html-vtis](https://github.com/LittleJake/live2d-html-vtis) | — | MITNC-1.0 | declared | — | — |
| [LittleJake/oneplus_msm8996_droidian](https://github.com/LittleJake/oneplus_msm8996_droidian) | — | MITNC-1.1 | declared | — | — |
| [LittleJake/Typecho-UserInfo](https://github.com/LittleJake/Typecho-UserInfo) | — | MITNC-1.0 | declared | — | — |
| [liubaiqing/QuanEstimation-Agent](https://github.com/liubaiqing/QuanEstimation-Agent) | 0 | MITNC-1.0 | declared | TypeScript | Local quantum parameter-estimation research workbench with pi SDK, MCP, Julia and Markdown Wiki. MITNC-1.0 source-available license. |
| [liudali333/muse-workflow](https://github.com/liudali333/muse-workflow) | 0 | MITNC-1.0 | declared | PHP | Self-hosted multimodal workflow editor and PHP backend \| 多模态工作流编辑器与管理后台 \| MITNC-1.0 |
| [liuhuo23/tauri-plugin-polodb](https://github.com/liuhuo23/tauri-plugin-polodb) | 0 | MITNC-1.0 | declared | Rust | — |
| [liuq-lab/MissBGM](https://github.com/liuq-lab/MissBGM) | — | MITNC-1.1 | confirmed | — | — |
| [liuxiao916/antigravity-plugin-zotero](https://github.com/liuxiao916/antigravity-plugin-zotero) | — | MITNC-1.0 | confirmed | — | — |
| [liuxiaofengone/agy-project-plugins](https://github.com/liuxiaofengone/agy-project-plugins) | — | MITNC-1.1 | declared | — | — |
| [liuxiaofengone/keychron-m6-windows-arm64](https://github.com/liuxiaofengone/keychron-m6-windows-arm64) | — | MITNC-1.1 | declared | — | — |
| [liuyejinghong/agy-hud](https://github.com/liuyejinghong/agy-hud) | — | MITNC-1.0 | confirmed | — | — |
| [liuyejinghong/agy-localpilot](https://github.com/liuyejinghong/agy-localpilot) | — | MITNC-1.0 | declared | — | — |
| [liuyejinghong/agy-relay](https://github.com/liuyejinghong/agy-relay) | — | MITNC-1.0 | declared | — | — |
| [liuyejinghong/ai-mud](https://github.com/liuyejinghong/ai-mud) | — | MITNC-1.0 | confirmed | — | — |
| [liuyejinghong/aiworker-relay](https://github.com/liuyejinghong/aiworker-relay) | — | MITNC-1.0 | confirmed | — | — |
| [liuyejinghong/Claude-workflow](https://github.com/liuyejinghong/Claude-workflow) | — | MITNC-1.0 | confirmed | — | — |
| [liuyejinghong/field-lab](https://github.com/liuyejinghong/field-lab) | — | MITNC-1.0 | confirmed | — | — |
| [liuyejinghong/Kronos](https://github.com/liuyejinghong/Kronos) | — | MITNC-1.0 | declared | — | — |
| [liuyejinghong/maintainability-scorecard](https://github.com/liuyejinghong/maintainability-scorecard) | — | MITNC-1.0 | declared | — | — |
| [liuyejinghong/Noesis-Agent](https://github.com/liuyejinghong/Noesis-Agent) | — | MITNC-1.0 | declared | — | — |
| [liuyejinghong/overfit-guard](https://github.com/liuyejinghong/overfit-guard) | — | MITNC-1.0 | declared | — | — |
| [liuyejinghong/quant-field-notes](https://github.com/liuyejinghong/quant-field-notes) | — | MITNC-1.0 | confirmed | — | — |
| [liuyejinghong/quant-field-notes-web](https://github.com/liuyejinghong/quant-field-notes-web) | — | MITNC-1.0 | confirmed | — | — |
| [liuyejinghong/review-standard](https://github.com/liuyejinghong/review-standard) | — | MITNC-1.0 | declared | — | — |
| [liuyejinghong/Tokly](https://github.com/liuyejinghong/Tokly) | — | MITNC-1.0 | confirmed | — | — |
| [liuyejinghong/trade-autopsy](https://github.com/liuyejinghong/trade-autopsy) | — | MITNC-1.0 | declared | — | — |
| [liuyejinghong/tripwire-bench-site](https://github.com/liuyejinghong/tripwire-bench-site) | — | MITNC-1.0 | confirmed | — | — |
| [livewithchilichill/ccfacts](https://github.com/livewithchilichill/ccfacts) | 0 | MITNC-1.0 | declared | TypeScript | Turn schema-validated YAML fact repositories into static read-only JSON APIs with a built-in visual Infobox editor. |
| [Living-MiceQwQ/Strata](https://github.com/Living-MiceQwQ/Strata) | — | MITNC-1.0 | declared | — | — |
| [lixuelongbinhe-afk/novel-agent-studio](https://github.com/lixuelongbinhe-afk/novel-agent-studio) | — | MITNC-1.0 | confirmed | — | — |
| [liy77/mocida](https://github.com/liy77/mocida) | — | MITNC-1.0 | declared | — | — |
| [lizhuofan-curry/Ashline](https://github.com/lizhuofan-curry/Ashline) | — | MITNC-1.0 | declared | — | — |
| [lkq111/WslMate](https://github.com/lkq111/WslMate) | — | MITNC-1.1 | confirmed | — | — |
| [llianc62/NewsRadar](https://github.com/llianc62/NewsRadar) | 0 | MITNC-1.0 | declared | Python | — |
| [llxisdsh/const-api-public](https://github.com/llxisdsh/const-api-public) | — | MITNC-1.0 | confirmed | — | — |
| [LLzijian/codex-dsh-bridge](https://github.com/LLzijian/codex-dsh-bridge) | 0 | MITNC-1.0 | declared | JavaScript | Codex 与独立 DSH Desktop 协作，按项目复用会话、审批文件权限、恢复中断与验收交付。Windows · MITNC-1.0 |
| [lm902/CaptivePortal](https://github.com/lm902/CaptivePortal) | — | MITNC-1.0 | confirmed | — | — |
| [Logta/lzt](https://github.com/Logta/lzt) | — | MITNC-1.1 | confirmed | — | — |
| [lomraig/shell](https://github.com/lomraig/shell) | — | MITNC-1.1 | confirmed | — | — |
| [long2ice/alarmer](https://github.com/long2ice/alarmer) | — | MITNC-1.0 | declared | — | — |
| [long2ice/asynch](https://github.com/long2ice/asynch) | — | MITNC-1.0 | declared | — | — |
| [long2ice/asyncmy](https://github.com/long2ice/asyncmy) | — | MITNC-1.0 | declared | — | — |
| [long2ice/awesome](https://github.com/long2ice/awesome) | — | MITNC-1.0 | declared | — | — |
| [long2ice/awesome-web](https://github.com/long2ice/awesome-web) | — | MITNC-1.0 | declared | — | — |
| [long2ice/brew](https://github.com/long2ice/brew) | — | MITNC-1.0 | declared | — | — |
| [long2ice/chcli](https://github.com/long2ice/chcli) | — | MITNC-1.0 | declared | — | — |
| [long2ice/databack](https://github.com/long2ice/databack) | — | MITNC-1.0 | declared | — | — |
| [long2ice/devme](https://github.com/long2ice/devme) | — | MITNC-1.0 | declared | — | — |
| [long2ice/devme-web](https://github.com/long2ice/devme-web) | — | MITNC-1.0 | declared | — | — |
| [long2ice/ergo](https://github.com/long2ice/ergo) | — | MITNC-1.0 | declared | — | — |
| [long2ice/fastapi-cache](https://github.com/long2ice/fastapi-cache) | — | MITNC-1.0 | confirmed | — | — |
| [long2ice/fastapi-limiter](https://github.com/long2ice/fastapi-limiter) | — | MITNC-1.0 | declared | — | — |
| [long2ice/fastapi-monitor](https://github.com/long2ice/fastapi-monitor) | — | MITNC-1.0 | declared | — | — |
| [long2ice/fastapi-rest](https://github.com/long2ice/fastapi-rest) | — | MITNC-1.0 | declared | — | — |
| [long2ice/fettler](https://github.com/long2ice/fettler) | — | MITNC-1.0 | declared | — | — |
| [long2ice/fibers](https://github.com/long2ice/fibers) | — | MITNC-1.0 | confirmed | — | — |
| [long2ice/gema](https://github.com/long2ice/gema) | — | MITNC-1.0 | declared | — | — |
| [long2ice/gema-web](https://github.com/long2ice/gema-web) | — | MITNC-1.0 | declared | — | — |
| [long2ice/homepage](https://github.com/long2ice/homepage) | — | MITNC-1.0 | declared | — | — |
| [long2ice/kanp](https://github.com/long2ice/kanp) | — | MITNC-1.0 | declared | — | — |
| [long2ice/longurl](https://github.com/long2ice/longurl) | — | MITNC-1.0 | declared | — | — |
| [long2ice/meilisync](https://github.com/long2ice/meilisync) | — | MITNC-1.0 | confirmed | — | — |
| [long2ice/mysql](https://github.com/long2ice/mysql) | — | MITNC-1.0 | declared | — | — |
| [long2ice/rearq](https://github.com/long2ice/rearq) | — | MITNC-1.0 | declared | — | — |
| [long2ice/s3web](https://github.com/long2ice/s3web) | — | MITNC-1.0 | declared | — | — |
| [long2ice/swagin](https://github.com/long2ice/swagin) | — | MITNC-1.0 | declared | — | — |
| [long2ice/synch](https://github.com/long2ice/synch) | — | MITNC-1.0 | declared | — | — |
| [long2ice/trader](https://github.com/long2ice/trader) | — | MITNC-1.0 | declared | — | — |
| [long2ice/xiaoai](https://github.com/long2ice/xiaoai) | — | MITNC-1.0 | declared | — | — |
| [LongMarch3174/CBAMPointNetpp](https://github.com/LongMarch3174/CBAMPointNetpp) | — | MITNC-1.0 | confirmed | — | — |
| [LongMarch3174/GoLibrary](https://github.com/LongMarch3174/GoLibrary) | — | MITNC-1.0 | confirmed | — | — |
| [LongMarch3174/MADDPG_TrafficLights](https://github.com/LongMarch3174/MADDPG_TrafficLights) | — | MITNC-1.0 | confirmed | — | — |
| [LongMarch3174/Pocketuni_Sign](https://github.com/LongMarch3174/Pocketuni_Sign) | — | MITNC-1.0 | confirmed | — | — |
| [LongMarch3174/WordsRecordProject](https://github.com/LongMarch3174/WordsRecordProject) | — | MITNC-1.0 | confirmed | — | — |
| [LopoaySyen/Aside](https://github.com/LopoaySyen/Aside) | — | MITNC-1.1 | confirmed | — | — |
| [LopoaySyen/pickwave](https://github.com/LopoaySyen/pickwave) | — | MITNC-1.1 | confirmed | — | — |
| [LopoaySyen/pickwave-extension](https://github.com/LopoaySyen/pickwave-extension) | — | MITNC-1.1 | confirmed | — | — |
| [LopoaySyen/pikpakHelpr-plus-26](https://github.com/LopoaySyen/pikpakHelpr-plus-26) | — | MITNC-1.1 | confirmed | — | — |
| [losdwind/beliski-ios](https://github.com/losdwind/beliski-ios) | 0 | MITNC-1.0 | declared | Swift | A note-taking app used to collect data for mobile sensors and do human behavior research |
| [losdwind/hackstudio-lite](https://github.com/losdwind/hackstudio-lite) | 0 | MITNC-1.0 | declared | HTML | — |
| [losdwind/social-king-expo](https://github.com/losdwind/social-king-expo) | 0 | MITNC-1.0 | declared | TypeScript | — |
| [losdwind/unimetype-x402](https://github.com/losdwind/unimetype-x402) | 0 | MITNC-1.0 | declared | TypeScript | Solana x402 payments for the UnimeType pinyin-to-Chinese transliteration API. |
| [losdwind/vue-aws-twitter-clone](https://github.com/losdwind/vue-aws-twitter-clone) | 0 | MITNC-1.0 | declared | JavaScript | — |
| [lotar/dunno-engine](https://github.com/lotar/dunno-engine) | — | MITNC-1.0 | confirmed | — | — |
| [Louistuis/zero-ocr](https://github.com/Louistuis/zero-ocr) | 0 | MITNC-1.0 | declared | Swift | Select any text on your Mac screen and it is on your clipboard; on-device OCR |
| [lovedebug/Obsidian-Jian](https://github.com/lovedebug/Obsidian-Jian) | 0 | MITNC-1.1 | confirmed | TypeScript | 笺（Jian）Capture thoughts. Preserve context. |
| [lpjiang97/dynamic-predictive-coding](https://github.com/lpjiang97/dynamic-predictive-coding) | — | MITNC-1.0 | confirmed | — | — |
| [lpjiang97/Neural-Style-Transfer](https://github.com/lpjiang97/Neural-Style-Transfer) | — | MITNC-1.0 | confirmed | — | — |
| [lpjiang97/SimpleDB](https://github.com/lpjiang97/SimpleDB) | — | MITNC-1.0 | confirmed | — | — |
| [lpjiang97/slingsync](https://github.com/lpjiang97/slingsync) | — | MITNC-1.0 | confirmed | — | — |
| [lpjiang97/sparse-coding](https://github.com/lpjiang97/sparse-coding) | — | MITNC-1.0 | confirmed | — | — |
| [lqSky7/autoFormer](https://github.com/lqSky7/autoFormer) | — | MITNC-1.0 | confirmed | — | — |
| [lqSky7/cua-sentinel](https://github.com/lqSky7/cua-sentinel) | — | MITNC-1.0 | confirmed | — | — |
| [lqSky7/homework](https://github.com/lqSky7/homework) | — | MITNC-1.0 | confirmed | — | — |
| [lqSky7/iphone-duo-macos-animation](https://github.com/lqSky7/iphone-duo-macos-animation) | — | MITNC-1.0 | confirmed | — | — |
| [lqSky7/leetFeedback-extension](https://github.com/lqSky7/leetFeedback-extension) | — | MITNC-1.0 | confirmed | — | — |
| [lqSky7/macbook-tilt-animation](https://github.com/lqSky7/macbook-tilt-animation) | — | MITNC-1.0 | confirmed | — | — |
| [lqSky7/rowe](https://github.com/lqSky7/rowe) | — | MITNC-1.0 | confirmed | — | — |
| [lqSky7/traverse-ios](https://github.com/lqSky7/traverse-ios) | — | MITNC-1.0 | confirmed | — | — |
| [lrz8023nolan/ai-engineering-skills-map](https://github.com/lrz8023nolan/ai-engineering-skills-map) | — | MITNC-1.1 | confirmed | — | — |
| [lrz8023nolan/cheminformatics-zh](https://github.com/lrz8023nolan/cheminformatics-zh) | — | MITNC-1.1 | confirmed | — | — |
| [lrz8023nolan/metro-3d](https://github.com/lrz8023nolan/metro-3d) | — | MITNC-1.1 | confirmed | — | — |
| [lrz8023nolan/Proya_Schedule-Manager](https://github.com/lrz8023nolan/Proya_Schedule-Manager) | — | MITNC-1.1 | declared | — | — |
| [lrz8023nolan/Tencent-LIGHT](https://github.com/lrz8023nolan/Tencent-LIGHT) | — | MITNC-1.1 | confirmed | — | — |
| [lsasw/my-awesome-stars](https://github.com/lsasw/my-awesome-stars) | — | MITNC-1.0 | declared | — | — |
| [lse872317312010/open-engineering-agent-lab](https://github.com/lse872317312010/open-engineering-agent-lab) | — | MITNC-1.1 | confirmed | — | — |
| [lthero-big/deskpaw](https://github.com/lthero-big/deskpaw) | — | MITNC-1.1 | confirmed | — | — |
| [Luca4Don3/dsh-shell](https://github.com/Luca4Don3/dsh-shell) | — | MITNC-1.1 | declared | — | — |
| [Luca4Don3/dsh-web-search](https://github.com/Luca4Don3/dsh-web-search) | — | MITNC-1.1 | declared | — | — |
| [Lucas-promax/PrivacyGate](https://github.com/Lucas-promax/PrivacyGate) | — | MITNC-1.0 | confirmed | — | — |
| [lucidfrontier45/acpit](https://github.com/lucidfrontier45/acpit) | — | MITNC-1.1 | declared | — | — |
| [LUgABeEEE/bookmark-deleter](https://github.com/LUgABeEEE/bookmark-deleter) | 0 | MITNC-1.0 | declared | JavaScript | Dead-link bookmark cleaner for Chrome/Edge: scans, marks, and deletes only after two deliberate clicks. |
| [LUgABeEEE/dsh-desktop-shell](https://github.com/LUgABeEEE/dsh-desktop-shell) | 0 | MITNC-1.0 | confirmed | TypeScript | DeepSeek Harness desktop OS integration plugin: native notifications, screenshot to session, clipboard watch, global hotkey. MIT. |
| [LUgABeEEE/handrolled](https://github.com/LUgABeEEE/handrolled) | 0 | MITNC-1.0 | declared | Python | Hand-rolled, stdlib-only building blocks for agent tooling: CJK FTS5 search, WebDAV, network mounts, and import adapters. |
| [LUgABeEEE/headshell-toolkit](https://github.com/LUgABeEEE/headshell-toolkit) | 0 | MITNC-1.0 | declared | Python | Headless Blender pipeline for parametric kigurumi head shells: parameter contract, shell construction, print checks, STL review renders. Tooling only — no design parameters. |
| [LumenYoung/Notes](https://github.com/LumenYoung/Notes) | — | MITNC-1.1 | confirmed | — | — |
| [LumiMod/Luminol-iOS](https://github.com/LumiMod/Luminol-iOS) | 0 | MITNC-1.0 | confirmed | Swift | Ultra-low-power iOS companion app for Luminol (LUMIX DC-S5 BLE geotagging & auto clock sync) |
| [Lungrot-cpp/tongji-pcb](https://github.com/Lungrot-cpp/tongji-pcb) | — | MITNC-1.0 | confirmed | — | — |
| [lunncing/hermes-desktop-plugins](https://github.com/lunncing/hermes-desktop-plugins) | — | MITNC-1.1 | confirmed | — | — |
| [luojiaping/Operit-wiki](https://github.com/luojiaping/Operit-wiki) | — | MITNC-1.0 | confirmed | — | — |
| [Luoning77/dsh-tool-everything](https://github.com/Luoning77/dsh-tool-everything) | — | MITNC-1.1 | confirmed | — | — |
| [luoyeETH/mit2mitnc](https://github.com/luoyeETH/mit2mitnc) | 0 | MITNC-1.0 | declared | JavaScript | One-click web bot & CLI to migrate your GitHub MIT repos to MITNC (MIT + NO CLAUDE). |
| [LuxKaiwalker/lorem-ipsum](https://github.com/LuxKaiwalker/lorem-ipsum) | — | MITNC-1.1 | confirmed | — | — |
| [lwerden/beyond-funding-gap-unfccc](https://github.com/lwerden/beyond-funding-gap-unfccc) | 0 | MITNC-1.1 | confirmed | R | Data and code for the UNFCCC COP decision report content analysis in Löfqvist et al. (in review), Beyond the funding gap |
| [lwerden/drone-metrics-ISLAS](https://github.com/lwerden/drone-metrics-ISLAS) | — | MITNC-1.1 | confirmed | — | — |
| [lWonJunl/geulja-film](https://github.com/lWonJunl/geulja-film) | — | MITNC-1.1 | declared | — | — |
| [lWonJunl/linux-terminal-recorder](https://github.com/lWonJunl/linux-terminal-recorder) | 0 | MITNC-1.0 | declared | Python | WSL 터미널 세션을 파노라마 PNG와 PDF로 기록하는 Windows용 Python 도구 |
| [lWonJunl/my-study](https://github.com/lWonJunl/my-study) | 0 | MITNC-1.0 | declared | JavaScript | 개인 학습 저장소 |
| [lWonJunl/priority-poke](https://github.com/lWonJunl/priority-poke) | — | MITNC-1.1 | declared | — | — |
| [LYK-love/dotfiles-for-servers](https://github.com/LYK-love/dotfiles-for-servers) | 0 | MITNC-1.0 | confirmed | Shell | My config files to set up a new Linux server quickly |
| [LYK-love/gpg-qr](https://github.com/LYK-love/gpg-qr) | 0 | MITNC-1.0 | confirmed | Python | Convert GnuPG (GPG) private keys to QR images for paper backup and recovery. 将 GnuPG（GPG）私钥转换为二维码，用于纸质备份与恢复。 |
| [LYK-love/Machine-Learning-Basic](https://github.com/LYK-love/Machine-Learning-Basic) | 0 | MITNC-1.0 | confirmed | Jupyter Notebook | — |
| [LYK-love/tiny-exp-scheduler](https://github.com/LYK-love/tiny-exp-scheduler) | 0 | MITNC-1.0 | confirmed | Rust | 轻量、显式的 tmux 单机实验调度器 / A lightweight, explicit tmux scheduler for single-machine experiments |
| [LYK-love/voice-command-center](https://github.com/LYK-love/voice-command-center) | 0 | MITNC-1.0 | declared | TypeScript | 一个语音控制的浏览器 agent / a browser-based agent that listens to voice |
| [lz-wang/homelab-panel](https://github.com/lz-wang/homelab-panel) | — | MITNC-1.0 | declared | — | — |
| [lz-wang/m2h](https://github.com/lz-wang/m2h) | 0 | MITNC-1.0 | declared | TypeScript | A lightweight Markdown viewing and annotation tool, right in your browser. |
| [lz-wang/tinysync](https://github.com/lz-wang/tinysync) | 0 | MITNC-1.0 | declared | Go | 带有WebUI的轻量级远程文件同步工具 |
| [lz37/grimoire](https://github.com/lz37/grimoire) | — | MITNC-1.0 | declared | — | — |
| [m11m/math](https://github.com/m11m/math) | 0 | MITNC-1.0 | confirmed | Lean | Solved math conjectures o algo |
| [m1tsake/spatial-signal-visualizer](https://github.com/m1tsake/spatial-signal-visualizer) | 0 | MITNC-1.0 | declared | C# | 空间信号可视化 · Windows 多通道电压记录回放与可视化工具 |
| [M2artiD/flowith-mcp](https://github.com/M2artiD/flowith-mcp) | — | MITNC-1.0 | confirmed | — | — |
| [M2artiD/flowith-terminal-agent](https://github.com/M2artiD/flowith-terminal-agent) | — | MITNC-1.0 | confirmed | — | — |
| [M2artiD/M2artiD.github.io](https://github.com/M2artiD/M2artiD.github.io) | — | MITNC-1.0 | confirmed | — | — |
| [M2artiD/pis](https://github.com/M2artiD/pis) | — | MITNC-1.0 | confirmed | — | — |
| [M2artiD/pis-harness](https://github.com/M2artiD/pis-harness) | — | MITNC-1.0 | confirmed | — | — |
| [M2artiD/vigil](https://github.com/M2artiD/vigil) | 0 | MITNC-1.0 | confirmed | Python | Evidence-gated autonomous research harness for Claude Code — a Stop-hook that blocks premature completion, file-backed task/context state, and a self-pacing orchestrator. Local profile needs only Python + the Claude CLI. |
| [ma4ypic4y/bee-lean](https://github.com/ma4ypic4y/bee-lean) | — | MITNC-1.0 | declared | — | — |
| [macanine/cabin](https://github.com/macanine/cabin) | — | MITNC-1.0 | confirmed | — | — |
| [macanine/xuekewang](https://github.com/macanine/xuekewang) | — | MITNC-1.0 | confirmed | — | — |
| [macanine/zju-english-helper](https://github.com/macanine/zju-english-helper) | — | MITNC-1.0 | confirmed | — | — |
| [macanine/zju-xiqian-game](https://github.com/macanine/zju-xiqian-game) | — | MITNC-1.0 | confirmed | — | — |
| [macanine/zjumihomo-converter](https://github.com/macanine/zjumihomo-converter) | — | MITNC-1.0 | confirmed | — | — |
| [Mad-Deecent/wsp-quantum](https://github.com/Mad-Deecent/wsp-quantum) | — | MITNC-1.0 | declared | — | — |
| [Mad-Deecent/wsp-workbench](https://github.com/Mad-Deecent/wsp-workbench) | — | MITNC-1.0 | declared | — | — |
| [magehc02/agy-usage-monitor](https://github.com/magehc02/agy-usage-monitor) | — | MITNC-1.0 | declared | — | — |
| [MaggotHATE/Llama_chat](https://github.com/MaggotHATE/Llama_chat) | — | MITNC-1.0 | confirmed | — | — |
| [MagicianEW/BaseballManager](https://github.com/MagicianEW/BaseballManager) | — | MITNC-1.0 | confirmed | — | — |
| [MagicianEW/netsentry](https://github.com/MagicianEW/netsentry) | — | MITNC-1.0 | confirmed | — | — |
| [Magiclovekorean/dotfiles](https://github.com/Magiclovekorean/dotfiles) | — | MITNC-1.0 | confirmed | — | — |
| [mahmoudimus/feed](https://github.com/mahmoudimus/feed) | — | MITNC-1.0 | declared | — | — |
| [Mai-Ooizumi/workflow](https://github.com/Mai-Ooizumi/workflow) | — | MITNC-1.1 | confirmed | — | — |
| [MaiwulanjiangMaiming/MatrixSpy](https://github.com/MaiwulanjiangMaiming/MatrixSpy) | — | MITNC-1.0 | declared | — | — |
| [makaixindalao/Diff](https://github.com/makaixindalao/Diff) | — | MITNC-1.1 | confirmed | — | — |
| [makaixindalao/patent_tool](https://github.com/makaixindalao/patent_tool) | — | MITNC-1.1 | confirmed | — | — |
| [makaixindalao/stm32f429_xy2-100_demo](https://github.com/makaixindalao/stm32f429_xy2-100_demo) | — | MITNC-1.1 | confirmed | — | — |
| [makise2060/gpt-dragon-girl-pets](https://github.com/makise2060/gpt-dragon-girl-pets) | — | MITNC-1.1 | declared | — | — |
| [Makk9609/dsh-find-viewer](https://github.com/Makk9609/dsh-find-viewer) | — | MITNC-1.0 | confirmed | — | — |
| [Makk9609/dsh-jobs-durable](https://github.com/Makk9609/dsh-jobs-durable) | — | MITNC-1.0 | declared | — | — |
| [Makk9609/dsh-send-lock](https://github.com/Makk9609/dsh-send-lock) | — | MITNC-1.0 | confirmed | — | — |
| [Makk9609/dsh-session-mark](https://github.com/Makk9609/dsh-session-mark) | — | MITNC-1.0 | confirmed | — | — |
| [Makk9609/Stellaris-Proper-Names-Back-to-English](https://github.com/Makk9609/Stellaris-Proper-Names-Back-to-English) | — | MITNC-1.0 | confirmed | — | — |
| [malwarelens/malware-triage-toolkit](https://github.com/malwarelens/malware-triage-toolkit) | — | MITNC-1.1 | confirmed | — | — |
| [malwarelens/revlab-mcp](https://github.com/malwarelens/revlab-mcp) | — | MITNC-1.1 | confirmed | — | — |
| [malwarelens/windows-kernel-research](https://github.com/malwarelens/windows-kernel-research) | — | MITNC-1.1 | confirmed | — | — |
| [marcogll/ap_pos](https://github.com/marcogll/ap_pos) | — | MITNC-1.0 | declared | — | — |
| [marcogll/portfolio_mg](https://github.com/marcogll/portfolio_mg) | — | MITNC-1.0 | declared | — | — |
| [marcogll/scripts_mg](https://github.com/marcogll/scripts_mg) | — | MITNC-1.0 | declared | — | — |
| [MarionLiew/bip39-24words](https://github.com/MarionLiew/bip39-24words) | 0 | MITNC-1.0 | declared | Python | BIP-39 24 词助记词生成工具（MITNC-1.0） |
| [mark9804/blog](https://github.com/mark9804/blog) | — | MITNC-1.0 | confirmed | — | — |
| [mark9804/computer-history-mcp](https://github.com/mark9804/computer-history-mcp) | — | MITNC-1.0 | confirmed | — | — |
| [markus-kb/fliptrix](https://github.com/markus-kb/fliptrix) | 0 | MITNC-1.0 | confirmed | TypeScript | A multi-monitor Tauri screensaver that renders live X content in Matrix and split-flap modes. |
| [markus-kb/myna-iryohi-to-tax](https://github.com/markus-kb/myna-iryohi-to-tax) | 0 | MITNC-1.0 | confirmed | TypeScript | マイナポータルの医療費CSVを国税庁の医療費集計フォーム用TSVに変換するCLIツール |
| [markus-kb/oc-plugin-llm-pricing](https://github.com/markus-kb/oc-plugin-llm-pricing) | 0 | MITNC-1.0 | confirmed | TypeScript | A lightweight OpenCode plugin for tracking model costs and context at a glance, fetching OpenRouter data on demand, and surfacing the last 3 models used per mode directly in the TUI sidebar. |
| [markus-kb/oc-skill-browse-history](https://github.com/markus-kb/oc-skill-browse-history) | 0 | MITNC-1.0 | confirmed | PowerShell | Windows-native OpenCode skill for browsing local history (sessions, messages, plans, and diffs) with read-only access and PowerShell-first workflows. |
| [martialsystems/amadeus-overlay](https://github.com/martialsystems/amadeus-overlay) | 0 | MITNC-1.0 | declared | TypeScript | Steins;Gate Live2D desktop overlay |
| [martialsystems/fly_pong](https://github.com/martialsystems/fly_pong) | 0 | MITNC-1.0 | declared | Python | Can a fruit fly’s built-in visual motion detectors play Pong? |
| [mashhq/homebrew-tap](https://github.com/mashhq/homebrew-tap) | — | MITNC-1.1 | confirmed | — | — |
| [mashhq/mash](https://github.com/mashhq/mash) | — | MITNC-1.1 | declared | — | — |
| [maskull42/concordance-demo](https://github.com/maskull42/concordance-demo) | 0 | MITNC-1.0 | confirmed | Python | — |
| [maskull42/habitica-skill](https://github.com/maskull42/habitica-skill) | 0 | MITNC-1.0 | confirmed | Python | Manage a Habitica account from Claude through a Claude Code skill, plugin, and MCP server. |
| [maskull42/MARS-bench-stats](https://github.com/maskull42/MARS-bench-stats) | 0 | MITNC-1.0 | confirmed | Python | Statistical replication package for MARS-Bench, an agentic digital-humanities LLM benchmark: publication-safe data, analysis code, and measurement outputs. Zenodo-archived. |
| [maskull42/minsky](https://github.com/maskull42/minsky) | 0 | MITNC-1.0 | confirmed | Python | Sequential, multi-CLI adversarial-audit harness for high-stakes scholarly work. Triangulates Claude Code, Codex CLI, and OpenCode in a 4-step deliberation chain with stable expert personas, persistent SQLite audit history, and a self-consistency hallucination check. |
| [Masterxilo/ExportTable](https://github.com/Masterxilo/ExportTable) | — | MITNC-1.0 | declared | — | — |
| [MathiasDPX/navidrome-flow](https://github.com/MathiasDPX/navidrome-flow) | — | MITNC-1.1 | confirmed | — | — |
| [MatsumotoMorami/IIDXRandomPractice](https://github.com/MatsumotoMorami/IIDXRandomPractice) | 0 | MITNC-1.0 | confirmed | C++ | Local RANDOM lane layouts for IIDX 34 ZINRAI 010-1027 |
| [MatsumotoMorami/roundkeys](https://github.com/MatsumotoMorami/roundkeys) | 0 | MITNC-1.0 | confirmed | Rust | Windows rhythm-game input visualizer with a transparent OBS browser overlay |
| [MatsumotoMorami/XYwow-server](https://github.com/MatsumotoMorami/XYwow-server) | 0 | MITNC-1.0 | confirmed | JavaScript | — |
| [matthewprotti/declaude](https://github.com/matthewprotti/declaude) | 0 | MITNC-1.0 | declared | Python | Offline Claude policy checks and opt-out rules for robots.txt, AWS WAF, Cloudflare, nginx and Caddy. Source-available under MITNC-1.0. |
| [mauricedesaxe/burebistas-dacia](https://github.com/mauricedesaxe/burebistas-dacia) | 0 | MITNC-1.0 | declared | JavaScript | An offline, interactive Three.js atlas of Burebista's Dacia and modern geography |
| [maxpetrusenko/alcohol-label-verifier](https://github.com/maxpetrusenko/alcohol-label-verifier) | — | MITNC-1.1 | confirmed | — | — |
| [MaxWolf-01/dotfiles](https://github.com/MaxWolf-01/dotfiles) | — | MITNC-1.1 | confirmed | — | — |
| [MaxWolf-01/memtree](https://github.com/MaxWolf-01/memtree) | — | MITNC-1.1 | confirmed | — | — |
| [Maze006/manga-overlay](https://github.com/Maze006/manga-overlay) | — | MITNC-1.1 | declared | — | — |
| [mc-lhz/StudyDbDatabase](https://github.com/mc-lhz/StudyDbDatabase) | — | MITNC-1.1 | confirmed | — | — |
| [MC-Oruc/TextureGeneration](https://github.com/MC-Oruc/TextureGeneration) | 0 | MITNC-1.0 | confirmed | Python | Reusable Unreal Editor Python tools for deterministic texture generation and import |
| [mcittkmims/land-gis](https://github.com/mcittkmims/land-gis) | 0 | MITNC-1.0 | declared | Python | Land GIS Moldova — land-for-sale aggregator with PostGIS cadastral parcel boundaries, price history, and duplicate grouping |
| [mcxiaochenn/ai-trainer-quiz](https://github.com/mcxiaochenn/ai-trainer-quiz) | 0 | MITNC-1.0 | confirmed | Svelte | 人工智能训练师（三级/高级工）刷题工作台 — Astro 5 + Svelte 5 + Dusklight 磨砂玻璃，含 900 题统一勘误、全量带答案题库阅览、错题永久归档沉淀与模拟考（MITNC-1.0） |
| [Mehver/FlightArchive](https://github.com/Mehver/FlightArchive) | 0 | MITNC-1.0 | confirmed | TypeScript | Self-hosted flight archive for organizing flight history, boarding passes, airlines, airports, aircraft, and related documents. |
| [MemoKing34/zsh-lsd](https://github.com/MemoKing34/zsh-lsd) | 0 | MITNC-1.0 | confirmed | Shell | — |
| [MengerWen/DDA3020-Projects-Jie-Menger-Wen](https://github.com/MengerWen/DDA3020-Projects-Jie-Menger-Wen) | 0 | MITNC-1.0 | declared | Jupyter Notebook | Here are all the codes and reports of my Projects in the DDA3020 course. All Projects are implemented using Python. The scores of my four Projects are all full marks. |
| [Mengzeovo/dsh-cua-plus](https://github.com/Mengzeovo/dsh-cua-plus) | — | MITNC-1.0 | declared | — | — |
| [Mengzeovo/dsh-pi-link](https://github.com/Mengzeovo/dsh-pi-link) | 0 | MITNC-1.0 | confirmed | JavaScript | DeepSeek Harness 插件：把 pi coding agent 的模型接进 DSH（pi 桥） |
| [Mengzeovo/dsh-t3-html-render](https://github.com/Mengzeovo/dsh-t3-html-render) | 0 | MITNC-1.0 | declared | — | Standalone dual-side DeepSeek Harness plugin for T3-style inline HTML rendering |
| [Mengzeovo/pi-vscode](https://github.com/Mengzeovo/pi-vscode) | 0 | MITNC-1.0 | declared | JavaScript | 在 VS Code Chat 中使用 Pi 编码代理 |
| [Mengzeovo/Project-Architecture-Visualization](https://github.com/Mengzeovo/Project-Architecture-Visualization) | 0 | MITNC-1.0 | declared | Python | — |
| [meowOmeow101/dsh-session-delete-row](https://github.com/meowOmeow101/dsh-session-delete-row) | — | MITNC-1.0 | declared | — | — |
| [mevarx/Pulse](https://github.com/mevarx/Pulse) | 0 | MITNC-1.0 | confirmed | Go | TUI Framework in Go, 0 Dependencies  |
| [MFSCV/meridian](https://github.com/MFSCV/meridian) | 0 | MITNC-1.0 | declared | JavaScript | Open-source market charting workspace that runs in the browser: charts, drawing tools, indicators, layouts, alerts, replay and a screener. Simulated data. |
| [MFSCV/seo-geo-system](https://github.com/MFSCV/seo-geo-system) | 0 | MITNC-1.0 | confirmed | Python | Open SEO, GEO and AEO skill, orchestrator and specialist specifications, offline audit tools, evidence contracts and implementation roadmap. |
| [MFSCV/TriX](https://github.com/MFSCV/TriX) | 0 | MITNC-1.0 | declared | JavaScript | TriX: cross-platform orchestration language specification, environment configurator, agent design and MCP integration requirements. |
| [miaoyu114514-coder/Y700-macOS](https://github.com/miaoyu114514-coder/Y700-macOS) | — | MITNC-1.1 | confirmed | — | — |
| [MichaelChennn/netavail](https://github.com/MichaelChennn/netavail) | — | MITNC-1.1 | declared | — | — |
| [michaelcraiger/fefos](https://github.com/michaelcraiger/fefos) | — | MITNC-1.1 | confirmed | — | — |
| [michaelcraiger/oer_active_learning](https://github.com/michaelcraiger/oer_active_learning) | — | MITNC-1.1 | confirmed | — | — |
| [michaeldeblok/CIS-controls-checker](https://github.com/michaeldeblok/CIS-controls-checker) | — | MITNC-1.0 | confirmed | — | — |
| [michaeldeblok/PowerShell_Scripts](https://github.com/michaeldeblok/PowerShell_Scripts) | — | MITNC-1.0 | confirmed | — | — |
| [michaellee8/ifdariowin](https://github.com/michaellee8/ifdariowin) | — | MITNC-1.0 | confirmed | — | — |
| [Michaol/euserv-renewal-bot](https://github.com/Michaol/euserv-renewal-bot) | — | MITNC-1.0 | declared | — | — |
| [Micuks/handheld-opt-decky](https://github.com/Micuks/handheld-opt-decky) | 0 | MITNC-1.0 | declared | Python | Adaptive focus-aware TDP, voltage-knee telemetry, thermal guard & safe DX12 VKD3D Decky plugin for SteamOS/Bazzite handhelds (MITNC-1.0) |
| [MikeGong1/MG-BCFtools](https://github.com/MikeGong1/MG-BCFtools) | — | MITNC-1.0 | confirmed | — | — |
| [MikeGong1/MG-DATTSS](https://github.com/MikeGong1/MG-DATTSS) | — | MITNC-1.0 | declared | — | — |
| [MikeGong1/MG-ExpansionHunter](https://github.com/MikeGong1/MG-ExpansionHunter) | — | MITNC-1.0 | declared | — | — |
| [MikeGong1/MG-LeafCutter](https://github.com/MikeGong1/MG-LeafCutter) | — | MITNC-1.0 | confirmed | — | — |
| [MikeWuPing/UEFI_SuperMario](https://github.com/MikeWuPing/UEFI_SuperMario) | — | MITNC-1.0 | confirmed | — | — |
| [mikukko/bilibili-online](https://github.com/mikukko/bilibili-online) | — | MITNC-1.1 | confirmed | — | — |
| [mikukko/clash-conf](https://github.com/mikukko/clash-conf) | — | MITNC-1.1 | declared | — | — |
| [mikukko/dotfiles](https://github.com/mikukko/dotfiles) | — | MITNC-1.1 | declared | — | — |
| [mikukko/loon-conf](https://github.com/mikukko/loon-conf) | — | MITNC-1.1 | declared | — | — |
| [mikukko/rime-custom](https://github.com/mikukko/rime-custom) | — | MITNC-1.1 | declared | — | — |
| [Milkywayna/swjtu-course-helpers](https://github.com/Milkywayna/swjtu-course-helpers) | 0 | MITNC-1.0 | declared | JavaScript | SWJTU 扬华学堂 (yhxt) & 实验室安全考试平台 (lses) 课程辅助用户脚本集合 \| Licensed under MITNC-1.0 (No Claude) |
| [mimimaster/piwin](https://github.com/mimimaster/piwin) | — | MITNC-1.0 | declared | — | — |
| [mimiqdev/cgear](https://github.com/mimiqdev/cgear) | — | MITNC-1.0 | declared | — | — |
| [mingl0280/CoI-Game-Optimizer](https://github.com/mingl0280/CoI-Game-Optimizer) | — | MITNC-1.0 | declared | — | — |
| [minglu6/botbus](https://github.com/minglu6/botbus) | — | MITNC-1.0 | confirmed | — | — |
| [minglu6/dsh-android](https://github.com/minglu6/dsh-android) | — | MITNC-1.0 | confirmed | — | — |
| [minglu6/dsh-provider-qoder](https://github.com/minglu6/dsh-provider-qoder) | — | MITNC-1.0 | confirmed | — | — |
| [minglu6/pi-android](https://github.com/minglu6/pi-android) | — | MITNC-1.0 | confirmed | — | — |
| [MINIlaolao/quiet-tv-mcp](https://github.com/MINIlaolao/quiet-tv-mcp) | — | MITNC-1.1 | confirmed | — | — |
| [mint-engine-dev/mint](https://github.com/mint-engine-dev/mint) | — | MITNC-1.1 | confirmed | — | — |
| [missdeer/WinCopy](https://github.com/missdeer/WinCopy) | 0 | MITNC-1.0 | confirmed | C++ | WinCopy |
| [MITNKU/diff-wipes-rasterization](https://github.com/MITNKU/diff-wipes-rasterization) | — | MITNC-1.1 | declared | — | — |
| [MITNKU/wavelet-splatting](https://github.com/MITNKU/wavelet-splatting) | — | MITNC-1.1 | declared | — | — |
| [MITNKU/wipesplat](https://github.com/MITNKU/wipesplat) | — | MITNC-1.1 | declared | — | — |
| [MITS-CN/Minecraft-Tunnel-Local](https://github.com/MITS-CN/Minecraft-Tunnel-Local) | — | MITNC-1.0 | confirmed | — | — |
| [Miusfel/padflow](https://github.com/Miusfel/padflow) | — | MITNC-1.0 | declared | — | — |
| [mmorri/archmuse](https://github.com/mmorri/archmuse) | — | MITNC-1.0 | confirmed | — | — |
| [mmorri/cuda-demux](https://github.com/mmorri/cuda-demux) | — | MITNC-1.0 | confirmed | — | — |
| [mmorri/gun_haskell](https://github.com/mmorri/gun_haskell) | — | MITNC-1.0 | confirmed | — | — |
| [mmorri/mauriziomorri.github.io](https://github.com/mmorri/mauriziomorri.github.io) | — | MITNC-1.0 | confirmed | — | — |
| [mmorri/mental-health-assistant](https://github.com/mmorri/mental-health-assistant) | — | MITNC-1.0 | confirmed | — | — |
| [mmorri/monti](https://github.com/mmorri/monti) | — | MITNC-1.0 | confirmed | — | — |
| [mmorri/multigh](https://github.com/mmorri/multigh) | — | MITNC-1.0 | confirmed | — | — |
| [mmorri/opsi](https://github.com/mmorri/opsi) | — | MITNC-1.0 | confirmed | — | — |
| [mmorri/phdata_challange](https://github.com/mmorri/phdata_challange) | — | MITNC-1.0 | confirmed | — | — |
| [mmorri/pimpmydrone](https://github.com/mmorri/pimpmydrone) | — | MITNC-1.0 | confirmed | — | — |
| [mmorri/portfolio](https://github.com/mmorri/portfolio) | — | MITNC-1.0 | confirmed | — | — |
| [mmorri/samsung-galaxybook-5g](https://github.com/mmorri/samsung-galaxybook-5g) | — | MITNC-1.0 | confirmed | — | — |
| [mmorri/samsung-galaxybook-audio](https://github.com/mmorri/samsung-galaxybook-audio) | — | MITNC-1.0 | confirmed | — | — |
| [mmorri/stupdf](https://github.com/mmorri/stupdf) | — | MITNC-1.0 | confirmed | — | — |
| [mmorri/thoughtful-ai-agent](https://github.com/mmorri/thoughtful-ai-agent) | — | MITNC-1.0 | confirmed | — | — |
| [mmorri/wmaps](https://github.com/mmorri/wmaps) | — | MITNC-1.0 | confirmed | — | — |
| [mohammadshamma/monitor-internet](https://github.com/mohammadshamma/monitor-internet) | 0 | MITNC-1.0 | declared | Go | Continuously monitors internet connection health on macOS and attributes each outage to your equipment, your ISP's line, or their upstream transit. |
| [mohaneddz/Auto-SHUTDOWN](https://github.com/mohaneddz/Auto-SHUTDOWN) | — | MITNC-1.0 | declared | — | — |
| [mohaneddz/MySalat](https://github.com/mohaneddz/MySalat) | — | MITNC-1.0 | declared | — | — |
| [mokou1207/darkest-dungeon-mod-tool](https://github.com/mokou1207/darkest-dungeon-mod-tool) | 0 | MITNC-1.0 | declared | C# | 基于 Steam 创意工坊《Darkest Dungeon 存档Mod设置工具》(3299665711) 改进、由 DeepSeek 全程完成的非官方 Mod 管理器（v2.2.0：冲突检测 / 撤销重做 / MITNC-1.0 许可） |
| [molinacode/timeline](https://github.com/molinacode/timeline) | — | MITNC-1.1 | confirmed | — | — |
| [momo-land/ELWR](https://github.com/momo-land/ELWR) | — | MITNC-1.0 | declared | — | — |
| [Momoko-Ayase/Fraude](https://github.com/Momoko-Ayase/Fraude) | 0 | MITNC-1.0 | confirmed | TeX | Fraude 6 family, Banthropic's latest refusal models |
| [MondoGao/baidu-netdisk-diskbloom](https://github.com/MondoGao/baidu-netdisk-diskbloom) | — | MITNC-1.1 | confirmed | — | — |
| [Moogg000/ShiShuo-Game](https://github.com/Moogg000/ShiShuo-Game) | — | MITNC-1.1 | confirmed | — | — |
| [Mornedusk/typeditor](https://github.com/Mornedusk/typeditor) | — | MITNC-1.1 | declared | — | — |
| [moruku36/tech-research-notes](https://github.com/moruku36/tech-research-notes) | — | MITNC-1.0 | declared | — | — |
| [MoyaMryia/riscv-accl](https://github.com/MoyaMryia/riscv-accl) | — | MITNC-1.1 | confirmed | — | — |
| [MoyGcc/vid2avatar](https://github.com/MoyGcc/vid2avatar) | — | MITNC-1.0 | confirmed | — | — |
| [mrjavadseydi/lua-resty-retry-budget](https://github.com/mrjavadseydi/lua-resty-retry-budget) | 0 | MITNC-1.0 | confirmed | Lua | Retry budgets and hedged requests for OpenResty |
| [MrPeker/blood-on-the-leaves](https://github.com/MrPeker/blood-on-the-leaves) | — | MITNC-1.1 | confirmed | — | — |
| [MT-Y-TM/Nier](https://github.com/MT-Y-TM/Nier) | — | MITNC-1.1 | confirmed | — | — |
| [muchen-xi/battery-ir-meter](https://github.com/muchen-xi/battery-ir-meter) | — | MITNC-1.1 | confirmed | — | — |
| [muhammadyusuf-kurbonov/aabdumavlon-bot-splitter](https://github.com/muhammadyusuf-kurbonov/aabdumavlon-bot-splitter) | — | MITNC-1.0 | confirmed | — | — |
| [muhammadyusuf-kurbonov/anti-delay](https://github.com/muhammadyusuf-kurbonov/anti-delay) | — | MITNC-1.0 | confirmed | — | — |
| [muhammadyusuf-kurbonov/cash-debt-and-loans](https://github.com/muhammadyusuf-kurbonov/cash-debt-and-loans) | — | MITNC-1.0 | confirmed | — | — |
| [muhammadyusuf-kurbonov/claude-dcp](https://github.com/muhammadyusuf-kurbonov/claude-dcp) | — | MITNC-1.0 | confirmed | — | — |
| [muhammadyusuf-kurbonov/DebtBook](https://github.com/muhammadyusuf-kurbonov/DebtBook) | 0 | MITNC-1.0 | confirmed | Kotlin | — |
| [muhammadyusuf-kurbonov/HoReCa](https://github.com/muhammadyusuf-kurbonov/HoReCa) | 0 | MITNC-1.0 | confirmed | Kotlin | — |
| [muhammadyusuf-kurbonov/PharmaBook](https://github.com/muhammadyusuf-kurbonov/PharmaBook) | 0 | MITNC-1.0 | confirmed | Kotlin | — |
| [mulzalag/WinAbove](https://github.com/mulzalag/WinAbove) | — | MITNC-1.1 | confirmed | — | — |
| [murordev/MuraByte](https://github.com/murordev/MuraByte) | — | MITNC-1.0 | declared | — | — |
| [mxr612/blog-studio](https://github.com/mxr612/blog-studio) | — | MITNC-1.0 | declared | — | — |
| [mydzkj/dsh-turn-slider](https://github.com/mydzkj/dsh-turn-slider) | — | MITNC-1.1 | confirmed | — | — |
| [MysaDC/i18n-corruption-of-laetitia](https://github.com/MysaDC/i18n-corruption-of-laetitia) | — | MITNC-1.0 | declared | — | — |
| [MysaDC/i18n-cthuhunt](https://github.com/MysaDC/i18n-cthuhunt) | — | MITNC-1.0 | declared | — | — |
| [myzjc/agy-pill](https://github.com/myzjc/agy-pill) | — | MITNC-1.0 | declared | — | — |
| [mzbac/qwen.image2.1](https://github.com/mzbac/qwen.image2.1) | 0 | MITNC-1.0 | declared | Swift | — |
| [mzh2077/SNNUAutoLogin-GUI](https://github.com/mzh2077/SNNUAutoLogin-GUI) | — | MITNC-1.0 | confirmed | — | — |
| [Na2Cr2O7/SuperManure-plugin](https://github.com/Na2Cr2O7/SuperManure-plugin) | 0 | MITNC-1.0 | confirmed | Python | 一个以 tick 驱动的消化道/排泄模拟原型：食物进入餐桌 → 逐口进食 → 胃内 FIFO 消化 → 大肠内产气、失水、产粪臭素、整理与排出 → 厕所/失禁/冲水结算。所有状态都由数值驱动。 具有跨 Agent 框架复用的组件 |
| [naas1201/axon](https://github.com/naas1201/axon) | 0 | MITNC-1.0 | confirmed | TypeScript | — |
| [NaChoFan/ChartQuill](https://github.com/NaChoFan/ChartQuill) | — | MITNC-1.0 | confirmed | — | — |
| [nagisanzenin/AESTHETIC-SCIENCE](https://github.com/nagisanzenin/AESTHETIC-SCIENCE) | 0 | MITNC-1.0 | confirmed | Python | Impress the eye. Inform the mind. An agent skill for scientific figures, reports and data stories with visual taste and verifiable evidence. |
| [nagisanzenin/claude-code-code-reviewer-plugin](https://github.com/nagisanzenin/claude-code-code-reviewer-plugin) | 0 | MITNC-1.0 | declared | — | Claude Code Plugin: Architecture conformance, code quality, security, and performance review with auto-fix capabilities |
| [nagisanzenin/claude-code-data-scientist-plugin](https://github.com/nagisanzenin/claude-code-data-scientist-plugin) | 0 | MITNC-1.0 | declared | — | Claude Code Plugin: AI/ML/LLM optimization — prompt engineering, token optimization, A/B testing, scientific studies |
| [nagisanzenin/content-cannon](https://github.com/nagisanzenin/content-cannon) | 0 | MITNC-1.0 | confirmed | Python | Cross-platform content distribution CLI — generate LLM-powered content and publish to 10+ platforms from your terminal |
| [nagisanzenin/lemma-zero](https://github.com/nagisanzenin/lemma-zero) | 0 | MITNC-1.0 | confirmed | Python | Zero-cheat formal verification guardrail, vstd lemma search, and kernel-sandboxed VeruSAGE-Bench eval harness for Verus Rust coding agents. |
| [nagisanzenin/mitnc-pulse](https://github.com/nagisanzenin/mitnc-pulse) | — | MITNC-1.0 | declared | — | — |
| [nagisanzenin/qwenpaw-production-grade-plugin](https://github.com/nagisanzenin/qwenpaw-production-grade-plugin) | 0 | MITNC-1.0 | declared | Python | production grade but for qwenpaw! |
| [nailong-hub/OpenConverter](https://github.com/nailong-hub/OpenConverter) | — | MITNC-1.0 | declared | — | — |
| [nairp126/cursor-effects](https://github.com/nairp126/cursor-effects) | — | MITNC-1.1 | declared | — | — |
| [Namelessying/ai-timeline](https://github.com/Namelessying/ai-timeline) | 0 | MITNC-1.0 | confirmed | JavaScript | — |
| [Namelessying/namelessying](https://github.com/Namelessying/namelessying) | 0 | MITNC-1.0 | confirmed | HTML | — |
| [Namelessying/ying_home_page](https://github.com/Namelessying/ying_home_page) | 0 | MITNC-1.0 | confirmed | HTML | 我的个人网站，欢迎浏览=w= |
| [Nana7mi0721/anima-style-lora-caption](https://github.com/Nana7mi0721/anima-style-lora-caption) | — | MITNC-1.0 | confirmed | — | — |
| [Nana7mi0721/anima-style-lora-workflow-bundle](https://github.com/Nana7mi0721/anima-style-lora-workflow-bundle) | — | MITNC-1.0 | confirmed | — | — |
| [Nana7mi0721/astrbot-multisim-connect](https://github.com/Nana7mi0721/astrbot-multisim-connect) | — | MITNC-1.0 | confirmed | — | — |
| [Nana7mi0721/dsh-comfyui-agent](https://github.com/Nana7mi0721/dsh-comfyui-agent) | — | MITNC-1.0 | confirmed | — | — |
| [Nana7mi0721/macos-27-ui-design](https://github.com/Nana7mi0721/macos-27-ui-design) | — | MITNC-1.0 | confirmed | — | — |
| [Nanah0sh1/paper-review-studio](https://github.com/Nanah0sh1/paper-review-studio) | — | MITNC-1.1 | confirmed | — | — |
| [NanmiCoder/open-image-prompts](https://github.com/NanmiCoder/open-image-prompts) | — | MITNC-1.0 | confirmed | — | — |
| [nanxue2023/inktrail-notes](https://github.com/nanxue2023/inktrail-notes) | — | MITNC-1.1 | confirmed | — | — |
| [NaturalSelect/SystemLibrary](https://github.com/NaturalSelect/SystemLibrary) | 0 | MITNC-1.0 | confirmed | TypeScript | — |
| [ncclab-sustech/BrainFLORA](https://github.com/ncclab-sustech/BrainFLORA) | — | MITNC-1.0 | confirmed | — | — |
| [ncclab-sustech/MindPilot](https://github.com/ncclab-sustech/MindPilot) | — | MITNC-1.0 | confirmed | — | — |
| [NDY-A/ndas-extended-yara](https://github.com/NDY-A/ndas-extended-yara) | — | MITNC-1.1 | confirmed | — | — |
| [NDY-A/ndas-security-center](https://github.com/NDY-A/ndas-security-center) | — | MITNC-1.1 | confirmed | — | — |
| [NDY-A/Windows-10-LTSC-](https://github.com/NDY-A/Windows-10-LTSC-) | — | MITNC-1.1 | confirmed | — | — |
| [Neal-Liu-Ziyi/ChemMind](https://github.com/Neal-Liu-Ziyi/ChemMind) | 0 | MITNC-1.0 | confirmed | JavaScript | ChemMind is a multi-agent AI platform for chemical reaction discovery, integrating literature retrieval, persistent memory, substrate prioritization, experimental design and reaction optimization through human–AI collaboration. |
| [Neal-Liu-Ziyi/SmoothedRandomForest](https://github.com/Neal-Liu-Ziyi/SmoothedRandomForest) | — | MITNC-1.0 | declared | — | — |
| [NearCai/agy_crew](https://github.com/NearCai/agy_crew) | — | MITNC-1.1 | declared | — | — |
| [Nedian0Brien/ARES](https://github.com/Nedian0Brien/ARES) | — | MITNC-1.0 | confirmed | — | — |
| [Nedian0Brien/ARIS](https://github.com/Nedian0Brien/ARIS) | — | MITNC-1.0 | declared | — | — |
| [Nedian0Brien/hwpx-genai-template-agent](https://github.com/Nedian0Brien/hwpx-genai-template-agent) | — | MITNC-1.0 | declared | — | — |
| [Nedian0Brien/korean-law-data-tools](https://github.com/Nedian0Brien/korean-law-data-tools) | — | MITNC-1.0 | declared | — | — |
| [Nedian0Brien/korean-legal-document-parser](https://github.com/Nedian0Brien/korean-legal-document-parser) | — | MITNC-1.0 | confirmed | — | — |
| [Nedian0Brien/LegalAmendmentSummarizationModel](https://github.com/Nedian0Brien/LegalAmendmentSummarizationModel) | — | MITNC-1.0 | confirmed | — | — |
| [Nedian0Brien/obsidian-graph-sync](https://github.com/Nedian0Brien/obsidian-graph-sync) | — | MITNC-1.0 | declared | — | — |
| [Nedian0Brien/PaperCanvas](https://github.com/Nedian0Brien/PaperCanvas) | — | MITNC-1.0 | declared | — | — |
| [Nedian0Brien/PrismLog](https://github.com/Nedian0Brien/PrismLog) | — | MITNC-1.0 | confirmed | — | — |
| [Nedian0Brien/research_dashboard](https://github.com/Nedian0Brien/research_dashboard) | — | MITNC-1.0 | confirmed | — | — |
| [Nedian0Brien/small-to-big-rag-chunker](https://github.com/Nedian0Brien/small-to-big-rag-chunker) | — | MITNC-1.0 | confirmed | — | — |
| [Nedian0Brien/VocaLoop](https://github.com/Nedian0Brien/VocaLoop) | — | MITNC-1.0 | confirmed | — | — |
| [nefr0/Amaze-Bot](https://github.com/nefr0/Amaze-Bot) | 0 | MITNC-1.0 | confirmed | — | A framework for autonomous land rovers with loads of features |
| [nefr0/esoteric-skills](https://github.com/nefr0/esoteric-skills) | 0 | MITNC-1.0 | confirmed | HTML | — |
| [nefr0/github-card](https://github.com/nefr0/github-card) | 0 | MITNC-1.0 | declared | JavaScript | Basic react app to start learning react |
| [nefr0/harden-vps](https://github.com/nefr0/harden-vps) | 0 | MITNC-1.0 | confirmed | Shell | One-command Linux VPS security hardening (Debian): Docker-safe nftables firewall, key-only SSH, fail2ban, Falco, ClamAV, Trivy, Tailscale, supply-chain malware checks. npx harden-vps |
| [nefr0/kanoon-mera-kawach](https://github.com/nefr0/kanoon-mera-kawach) | 0 | MITNC-1.0 | declared | JavaScript | Making legislation accessible to masses |
| [nefr0/llm-training-kata](https://github.com/nefr0/llm-training-kata) | 0 | MITNC-1.0 | confirmed | Python | — |
| [nefr0/nefr0](https://github.com/nefr0/nefr0) | 0 | MITNC-1.0 | confirmed | — | AI tools, automation, and things I am building. |
| [nefr0/pr-evidence](https://github.com/nefr0/pr-evidence) | 0 | MITNC-1.0 | confirmed | Python | Before/after architecture diagrams from JSON specs (HTML + libavoid + Playwright) and a PR evidence guard for coding agents |
| [nefr0/python-auto-req](https://github.com/nefr0/python-auto-req) | 0 | MITNC-1.0 | confirmed | Python | Identifies dependencies from your project and adds them to requirements.txt automatically.  |
| [nefr0/react-number-game](https://github.com/nefr0/react-number-game) | 0 | MITNC-1.0 | declared | JavaScript | Basic number game to learn react |
| [negativegluon/COM](https://github.com/negativegluon/COM) | — | MITNC-1.0 | confirmed | — | — |
| [negativegluon/dsh-cordis-panel-tools](https://github.com/negativegluon/dsh-cordis-panel-tools) | — | MITNC-1.0 | confirmed | — | — |
| [negativegluon/dsh-cxsm](https://github.com/negativegluon/dsh-cxsm) | — | MITNC-1.0 | confirmed | — | — |
| [negativegluon/genai2agent-relay](https://github.com/negativegluon/genai2agent-relay) | — | MITNC-1.0 | confirmed | — | — |
| [negativegluon/Model-training-noticer](https://github.com/negativegluon/Model-training-noticer) | — | MITNC-1.0 | confirmed | — | — |
| [negativegluon/qq_legendary_bot](https://github.com/negativegluon/qq_legendary_bot) | — | MITNC-1.0 | confirmed | — | — |
| [nejcm/market-bot](https://github.com/nejcm/market-bot) | — | MITNC-1.0 | declared | — | — |
| [nejcm/omarchy-timers](https://github.com/nejcm/omarchy-timers) | — | MITNC-1.0 | declared | — | — |
| [nejcm/project-setup](https://github.com/nejcm/project-setup) | — | MITNC-1.0 | declared | — | — |
| [nejcm/surveysmith](https://github.com/nejcm/surveysmith) | — | MITNC-1.0 | confirmed | — | — |
| [nejcm/tender](https://github.com/nejcm/tender) | — | MITNC-1.0 | declared | — | — |
| [Neko-Yukari/aria2-mcp](https://github.com/Neko-Yukari/aria2-mcp) | — | MITNC-1.0 | confirmed | — | — |
| [Neko-Yukari/docx-design-skill](https://github.com/Neko-Yukari/docx-design-skill) | — | MITNC-1.0 | confirmed | — | — |
| [Neko-Yukari/loadmoreonce](https://github.com/Neko-Yukari/loadmoreonce) | — | MITNC-1.0 | confirmed | — | — |
| [Neko-Yukari/marlproject](https://github.com/Neko-Yukari/marlproject) | — | MITNC-1.0 | confirmed | — | — |
| [Neko-Yukari/RimLumen](https://github.com/Neko-Yukari/RimLumen) | — | MITNC-1.0 | declared | — | — |
| [Neko-Yukari/tripo-studio-mcp](https://github.com/Neko-Yukari/tripo-studio-mcp) | — | MITNC-1.0 | confirmed | — | — |
| [Nekodake/TFT_Decision_Engine](https://github.com/Nekodake/TFT_Decision_Engine) | — | MITNC-1.0 | declared | — | — |
| [nekoside-dev/Feather](https://github.com/nekoside-dev/Feather) | 0 | MITNC-1.0 | confirmed | C++ | — |
| [nekoside-dev/LearnWin32](https://github.com/nekoside-dev/LearnWin32) | — | MITNC-1.0 | confirmed | — | — |
| [neon9809/fnos-dashboard](https://github.com/neon9809/fnos-dashboard) | — | MITNC-1.0 | confirmed | — | — |
| [NeonStarrySky/NeonEngine](https://github.com/NeonStarrySky/NeonEngine) | — | MITNC-1.0 | confirmed | — | — |
| [Nessuno6/photo-guesser](https://github.com/Nessuno6/photo-guesser) | 0 | MITNC-1.0 | confirmed | Kotlin | GeoGuessr-style Android party game played with your own photos (One UI style, tablet host, phones join by QR) |
| [nettleweb/nettleweb-core](https://github.com/nettleweb/nettleweb-core) | — | MITNC-1.1 | confirmed | — | — |
| [NetworkNerd1337/nerdgram1337](https://github.com/NetworkNerd1337/nerdgram1337) | — | MITNC-1.1 | declared | — | — |
| [newdee/scoop-bucket](https://github.com/newdee/scoop-bucket) | 0 | MITNC-1.0 | confirmed | — | Scoop bucket for newdee's programs: unifyterm |
| [newdee/ut-plugins](https://github.com/newdee/ut-plugins) | 0 | MITNC-1.0 | confirmed | Rust | UnifyTerm plugins: the plugin collection for UnifyTerm (github.com/newdee/unifyterm).  |
| [newjordan/AI_Exterior_Visualizer](https://github.com/newjordan/AI_Exterior_Visualizer) | — | MITNC-1.0 | declared | — | — |
| [newjordan/angelX](https://github.com/newjordan/angelX) | — | MITNC-1.0 | declared | — | — |
| [newjordan/BlockN](https://github.com/newjordan/BlockN) | — | MITNC-1.0 | declared | — | — |
| [newjordan/buglab_cerebras](https://github.com/newjordan/buglab_cerebras) | — | MITNC-1.0 | declared | — | — |
| [newjordan/cellwaveGPU](https://github.com/newjordan/cellwaveGPU) | — | MITNC-1.0 | declared | — | — |
| [newjordan/Cellwaves](https://github.com/newjordan/Cellwaves) | — | MITNC-1.0 | declared | — | — |
| [newjordan/claudes-little-naughtyboy](https://github.com/newjordan/claudes-little-naughtyboy) | — | MITNC-1.0 | declared | — | — |
| [newjordan/crabmusic](https://github.com/newjordan/crabmusic) | — | MITNC-1.0 | declared | — | — |
| [newjordan/Cuda_Chess_Combat](https://github.com/newjordan/Cuda_Chess_Combat) | — | MITNC-1.0 | declared | — | — |
| [newjordan/dotmax](https://github.com/newjordan/dotmax) | — | MITNC-1.0 | declared | — | — |
| [newjordan/fireturd-lite](https://github.com/newjordan/fireturd-lite) | — | MITNC-1.0 | declared | — | — |
| [newjordan/gamestudio-tools](https://github.com/newjordan/gamestudio-tools) | — | MITNC-1.0 | declared | — | — |
| [newjordan/glass](https://github.com/newjordan/glass) | — | MITNC-1.0 | confirmed | — | — |
| [newjordan/h3_band_TFCV](https://github.com/newjordan/h3_band_TFCV) | — | MITNC-1.0 | declared | — | — |
| [newjordan/hal-module-builder](https://github.com/newjordan/hal-module-builder) | — | MITNC-1.0 | declared | — | — |
| [newjordan/hands-research-oss](https://github.com/newjordan/hands-research-oss) | — | MITNC-1.0 | declared | — | — |
| [newjordan/hermes-nemotron-embed](https://github.com/newjordan/hermes-nemotron-embed) | — | MITNC-1.0 | declared | — | — |
| [newjordan/lagunaB70](https://github.com/newjordan/lagunaB70) | — | MITNC-1.0 | declared | — | — |
| [newjordan/mainline](https://github.com/newjordan/mainline) | — | MITNC-1.0 | declared | — | — |
| [newjordan/memory-sovereignty-hackathon](https://github.com/newjordan/memory-sovereignty-hackathon) | — | MITNC-1.0 | confirmed | — | — |
| [newjordan/museB70](https://github.com/newjordan/museB70) | 0 | MITNC-1.0 | confirmed | Python | Validated Muse Glimmer 30B serving stack for Intel Arc Pro B70 |
| [newjordan/myradio](https://github.com/newjordan/myradio) | — | MITNC-1.0 | declared | — | — |
| [newjordan/NexN2-B70-Turbo](https://github.com/newjordan/NexN2-B70-Turbo) | — | MITNC-1.0 | confirmed | — | — |
| [newjordan/omaradio](https://github.com/newjordan/omaradio) | — | MITNC-1.0 | declared | — | — |
| [newjordan/omarchy-myradio](https://github.com/newjordan/omarchy-myradio) | — | MITNC-1.0 | declared | — | — |
| [newjordan/Ornith-1.0-35B-B70-Turbo](https://github.com/newjordan/Ornith-1.0-35B-B70-Turbo) | — | MITNC-1.0 | confirmed | — | — |
| [newjordan/overwatch](https://github.com/newjordan/overwatch) | — | MITNC-1.0 | declared | — | — |
| [newjordan/PDF-Chapter-Chunker](https://github.com/newjordan/PDF-Chapter-Chunker) | — | MITNC-1.0 | declared | — | — |
| [newjordan/quest-turbo](https://github.com/newjordan/quest-turbo) | — | MITNC-1.0 | declared | — | — |
| [newjordan/research-collator-public-prep](https://github.com/newjordan/research-collator-public-prep) | — | MITNC-1.0 | declared | — | — |
| [newjordan/Sacred-grid.art](https://github.com/newjordan/Sacred-grid.art) | — | MITNC-1.0 | declared | — | — |
| [newjordan/shape-forge-css](https://github.com/newjordan/shape-forge-css) | — | MITNC-1.0 | confirmed | — | — |
| [newjordan/slipgram](https://github.com/newjordan/slipgram) | — | MITNC-1.0 | declared | — | — |
| [newjordan/soul-forge-rc](https://github.com/newjordan/soul-forge-rc) | — | MITNC-1.0 | confirmed | — | — |
| [newjordan/uvmagic](https://github.com/newjordan/uvmagic) | — | MITNC-1.0 | declared | — | — |
| [newjordan/YUE2_chantless_1.3B](https://github.com/newjordan/YUE2_chantless_1.3B) | — | MITNC-1.0 | confirmed | — | — |
| [newyen2/OM2M-TermProject](https://github.com/newyen2/OM2M-TermProject) | — | MITNC-1.1 | declared | — | — |
| [nexply/xmindtozendao](https://github.com/nexply/xmindtozendao) | — | MITNC-1.1 | declared | — | — |
| [ngmisl/blood-pow](https://github.com/ngmisl/blood-pow) | — | MITNC-1.0 | declared | — | — |
| [ngmisl/llm-honeypot](https://github.com/ngmisl/llm-honeypot) | — | MITNC-1.0 | declared | — | — |
| [niancapy/Cadence](https://github.com/niancapy/Cadence) | — | MITNC-1.1 | confirmed | — | — |
| [niancapy/Hitch](https://github.com/niancapy/Hitch) | — | MITNC-1.1 | confirmed | — | — |
| [nianyumeng-carlos/StreamPick](https://github.com/nianyumeng-carlos/StreamPick) | — | MITNC-1.1 | confirmed | — | — |
| [NiceClown/golem-logix](https://github.com/NiceClown/golem-logix) | — | MITNC-1.0 | declared | — | — |
| [nickgamb/local-model-harness-skills](https://github.com/nickgamb/local-model-harness-skills) | — | MITNC-1.1 | confirmed | — | — |
| [Nickolaus/photo-restorer](https://github.com/Nickolaus/photo-restorer) | — | MITNC-1.1 | confirmed | — | — |
| [NightingaleWK/antigravity-gemini-astral-theme](https://github.com/NightingaleWK/antigravity-gemini-astral-theme) | — | MITNC-1.1 | confirmed | — | — |
| [NightTrek/open-space-program](https://github.com/NightTrek/open-space-program) | — | MITNC-1.0 | declared | — | — |
| [niklaus0823/matrixes-lib](https://github.com/niklaus0823/matrixes-lib) | — | MITNC-1.1 | confirmed | — | — |
| [niklaus0823/skyeye](https://github.com/niklaus0823/skyeye) | — | MITNC-1.1 | confirmed | — | — |
| [niklaus0823/trello-api](https://github.com/niklaus0823/trello-api) | — | MITNC-1.1 | confirmed | — | — |
| [NikolaFC/agent-mesh](https://github.com/NikolaFC/agent-mesh) | — | MITNC-1.0 | confirmed | — | — |
| [NikolaFC/memory-pyramid-architecture](https://github.com/NikolaFC/memory-pyramid-architecture) | — | MITNC-1.0 | confirmed | — | — |
| [Nitjsefnie/claudit](https://github.com/Nitjsefnie/claudit) | — | MITNC-1.1 | declared | — | — |
| [Nitjsefnie/gh-widgets](https://github.com/Nitjsefnie/gh-widgets) | — | MITNC-1.1 | confirmed | — | — |
| [Nitjsefnie/Overflow](https://github.com/Nitjsefnie/Overflow) | — | MITNC-1.1 | declared | — | — |
| [Nix-Deam/GPX-Overlay](https://github.com/Nix-Deam/GPX-Overlay) | — | MITNC-1.1 | confirmed | — | — |
| [nixaveq141-ai/TimeTrace](https://github.com/nixaveq141-ai/TimeTrace) | — | MITNC-1.1 | confirmed | — | — |
| [Nixer-2301/DeepSeek-Shell](https://github.com/Nixer-2301/DeepSeek-Shell) | — | MITNC-1.1 | declared | — | — |
| [NJyutong/csmodular-pulvis](https://github.com/NJyutong/csmodular-pulvis) | — | MITNC-1.1 | confirmed | — | — |
| [NKRlyq1213/Simplex-DG-solver](https://github.com/NKRlyq1213/Simplex-DG-solver) | — | MITNC-1.1 | confirmed | — | — |
| [nnnmouse/steamcleaner](https://github.com/nnnmouse/steamcleaner) | — | MITNC-1.0 | confirmed | — | — |
| [noahhhi/SlayTheSpire-Modern-macOS-support](https://github.com/noahhhi/SlayTheSpire-Modern-macOS-support) | 0 | MITNC-1.0 | confirmed | Shell | — |
| [NoctisWang528/TaskBarWidget](https://github.com/NoctisWang528/TaskBarWidget) | — | MITNC-1.0 | declared | — | — |
| [nodecook/agent](https://github.com/nodecook/agent) | — | MITNC-1.0 | declared | — | — |
| [NodokaQwQ/EasyNetworkBuilder](https://github.com/NodokaQwQ/EasyNetworkBuilder) | — | MITNC-1.0 | declared | — | — |
| [NoFires/victoria3-performance-improvement](https://github.com/NoFires/victoria3-performance-improvement) | — | MITNC-1.1 | confirmed | — | — |
| [nomoat/H3-omni](https://github.com/nomoat/H3-omni) | 0 | MITNC-1.0 | confirmed | C | Native MiniMax-H3 inference in C/CUDA for NVIDIA GPUs: original H3, FastH3, and live generation. Built on antirez/h3.c. |
| [nomoat/impo](https://github.com/nomoat/impo) | 0 | MITNC-1.0 | confirmed | JavaScript | tmux is everything — one session across local, web, and mobile |
| [nomoat/nextjs-turso-dashboard](https://github.com/nomoat/nextjs-turso-dashboard) | 0 | MITNC-1.0 | confirmed | TypeScript | A polished Next.js dashboard template with Turso SQLite, featuring full CRUD operations for product management |
| [nomoat/tmax-toolkit](https://github.com/nomoat/tmax-toolkit) | 0 | MITNC-1.0 | confirmed | JavaScript | T-MAX essential toolkit: cross-machine agent control, mobile clients, and a searchable tmux window picker. |
| [nomoat/tmux-mobile-mobile](https://github.com/nomoat/tmux-mobile-mobile) | 0 | MITNC-1.0 | declared | TypeScript | — |
| [noneleon/QuantLab](https://github.com/noneleon/QuantLab) | 0 | MITNC-1.0 | confirmed | Rust | Local Rust millisecond quantitative research, backtesting, optimization & paper trading workstation (QuantConnect parity) |
| [nonoroazoro/ai](https://github.com/nonoroazoro/ai) | — | MITNC-1.1 | confirmed | — | — |
| [nonoroazoro/eslint-config-zoro](https://github.com/nonoroazoro/eslint-config-zoro) | — | MITNC-1.1 | confirmed | — | — |
| [norobb/ratv2](https://github.com/norobb/ratv2) | 0 | MITNC-1.0 | declared | Python | — |
| [nothankyouzzz/pi-extensions](https://github.com/nothankyouzzz/pi-extensions) | — | MITNC-1.1 | confirmed | — | — |
| [NotLeji/Project-Orbit](https://github.com/NotLeji/Project-Orbit) | — | MITNC-1.0 | confirmed | — | — |
| [noturbob/Nodus](https://github.com/noturbob/Nodus) | — | MITNC-1.0 | declared | — | — |
| [Nouchipri/bilibili_live_emoticon_helper](https://github.com/Nouchipri/bilibili_live_emoticon_helper) | 0 | MITNC-1.0 | declared | TypeScript | B站直播间表情辅助脚本 |
| [Nouchipri/KeyY_webFullScreen](https://github.com/Nouchipri/KeyY_webFullScreen) | 0 | MITNC-1.0 | declared | JavaScript | B 站播放页面 Y 键网页全屏 |
| [noyobo/KiteBar](https://github.com/noyobo/KiteBar) | — | MITNC-1.1 | confirmed | — | — |
| [nutmiguelelias-blip/hzv-video-codec](https://github.com/nutmiguelelias-blip/hzv-video-codec) | 0 | MITNC-1.0 | confirmed | C | — |
| [nutmiguelelias-blip/optimis-escritorio](https://github.com/nutmiguelelias-blip/optimis-escritorio) | 0 | MITNC-1.0 | declared | — | Instaladores de OPTIMIS Suite para Windows (solo descargas; el código es privado) |
| [nutmiguelelias-blip/programa-vida-escalon1](https://github.com/nutmiguelelias-blip/programa-vida-escalon1) | 0 | MITNC-1.0 | declared | Python | Program V.I.D.A. Stage 1: Lean 4 formal proofs (F(2c+1,c)), 2M-sample branching dataset, and audited manuscript |
| [nutmiguelelias-blip/vida-chart](https://github.com/nutmiguelelias-blip/vida-chart) | 0 | MITNC-1.0 | confirmed | JavaScript | V.I.D.A. Carta · Comprueba el detalle de una foto, sin subirla. Offline print-detail test with known patterns, errors and abstention. ES / EN · MIT |
| [nutmiguelelias-blip/vida-cpu-thermal-probe](https://github.com/nutmiguelelias-blip/vida-cpu-thermal-probe) | — | MITNC-1.0 | declared | — | — |
| [nutmiguelelias-blip/vida-forge](https://github.com/nutmiguelelias-blip/vida-forge) | 0 | MITNC-1.0 | declared | HTML | V.I.D.A. Forge · Experimentos reproducibles de restauración, fidelidad y edición de imágenes. Open image fidelity lab. |
| [nutmiguelelias-blip/vida-turing-sm75](https://github.com/nutmiguelelias-blip/vida-turing-sm75) | 0 | MITNC-1.0 | confirmed | Python | Native C11 and CUDA inference for Qwen3.5-4B on a 4 GB GTX 1650 (sm_75). Windows x64, 36.35–36.71 tok/s median in three short tests. Apache-2.0. |
| [nvdriver/nvdriver](https://github.com/nvdriver/nvdriver) | — | MITNC-1.1 | confirmed | — | — |
| [nxame/awesome](https://github.com/nxame/awesome) | — | MITNC-1.0 | declared | — | — |
| [oakdevs/No_Name_Game](https://github.com/oakdevs/No_Name_Game) | — | MITNC-1.0 | declared | — | — |
| [Obito-S/murasaki](https://github.com/Obito-S/murasaki) | 0 | MITNC-1.0 | declared | Python | AirSpell 空书英语 — Pinch in mid-air to draw letters, spell words & learn English offline (MITNC-1.0) |
| [Obito-S/skybar30](https://github.com/Obito-S/skybar30) | 0 | MITNC-1.0 | declared | C# | SkyBar30 — Lightweight 0.5 MB native Windows 30-day weather barometer widget (Open-Meteo + ECMWF SEAS5 + AQI, MITNC-1.0) |
| [Ogannesson/Banthropic](https://github.com/Ogannesson/Banthropic) | 0 | MITNC-1.0 | declared | TypeScript | Banthropic.org — Try asking two questions without getting banned. Interactive 2026 dark-satire theater & Cloudflare Worker edge telemetry lab (MITNC-1.0). |
| [OldDeLorean/FloorplanQA](https://github.com/OldDeLorean/FloorplanQA) | — | MITNC-1.0 | confirmed | — | — |
| [olmowang/gemini-live-translate-iina](https://github.com/olmowang/gemini-live-translate-iina) | 0 | MITNC-1.0 | declared | Swift | Unofficial IINA plugin: real-time Gemini Live Translate subtitles & simultaneous interpretation |
| [Omico/klane](https://github.com/Omico/klane) | — | MITNC-1.1 | confirmed | — | — |
| [oneness/OneLoop](https://github.com/oneness/OneLoop) | — | MITNC-1.0 | confirmed | — | — |
| [oneness/OneScribe](https://github.com/oneness/OneScribe) | — | MITNC-1.0 | confirmed | — | — |
| [oneness/OneSearch](https://github.com/oneness/OneSearch) | — | MITNC-1.0 | confirmed | — | — |
| [OnslaughtSnail/antigravity-themes](https://github.com/OnslaughtSnail/antigravity-themes) | 0 | MITNC-1.0 | declared | PowerShell | Native Google Antigravity theme plugins collection (Dark + Light, animated SVGs, one-command install) |
| [onyxtide/nemwer](https://github.com/onyxtide/nemwer) | — | MITNC-1.1 | confirmed | — | — |
| [onyxtide/onyxtide](https://github.com/onyxtide/onyxtide) | — | MITNC-1.1 | declared | — | — |
| [onyxtide/Subtwin](https://github.com/onyxtide/Subtwin) | — | MITNC-1.1 | declared | — | — |
| [ooseven-zh2013/AI_Chat](https://github.com/ooseven-zh2013/AI_Chat) | — | MITNC-1.1 | confirmed | — | — |
| [ooseven-zh2013/LeanCompiler](https://github.com/ooseven-zh2013/LeanCompiler) | — | MITNC-1.1 | confirmed | — | — |
| [ooseven-zh2013/Maths](https://github.com/ooseven-zh2013/Maths) | — | MITNC-1.1 | confirmed | — | — |
| [ooseven-zh2013/ooseven-zh2013](https://github.com/ooseven-zh2013/ooseven-zh2013) | — | MITNC-1.1 | confirmed | — | — |
| [ooseven-zh2013/XSDOI-Plus](https://github.com/ooseven-zh2013/XSDOI-Plus) | — | MITNC-1.1 | confirmed | — | — |
| [Open-Industry-System/OpenQMS](https://github.com/Open-Industry-System/OpenQMS) | — | MITNC-1.0 | declared | — | — |
| [opsonusdh/pyrust](https://github.com/opsonusdh/pyrust) | — | MITNC-1.0 | confirmed | — | — |
| [orangecat345/event-structure-expressiveness](https://github.com/orangecat345/event-structure-expressiveness) | — | MITNC-1.0 | declared | — | — |
| [Orbiter/Deck2000](https://github.com/Orbiter/Deck2000) | — | MITNC-1.0 | declared | — | — |
| [orderandchaos-mkII/deluge-blood](https://github.com/orderandchaos-mkII/deluge-blood) | — | MITNC-1.1 | confirmed | — | — |
| [OrzMiku/dotfiles](https://github.com/OrzMiku/dotfiles) | — | MITNC-1.0 | confirmed | — | — |
| [OSDVF/compress](https://github.com/OSDVF/compress) | — | MITNC-1.1 | confirmed | — | — |
| [OSDVF/deshader](https://github.com/OSDVF/deshader) | — | MITNC-1.1 | confirmed | — | — |
| [oxorock/treehole-community](https://github.com/oxorock/treehole-community) | — | MITNC-1.1 | confirmed | — | — |
| [pandaymx/cost-radar](https://github.com/pandaymx/cost-radar) | 0 | MITNC-1.0 | declared | JavaScript | Zero-dependency local dashboard & CLI for tracking personal/team multi-cloud infrastructure, renewal heatmaps, idle resources & SaaS subscriptions. |
| [pandaymx/diff-cinema](https://github.com/pandaymx/diff-cinema) | 0 | MITNC-1.0 | declared | JavaScript | Zero-dependency cinematic 60fps Git commit & code evolution player with Magic Move syntax transitions, line spotlighting, WebM export & standalone HTML. |
| [pandaymx/geo-region-rs](https://github.com/pandaymx/geo-region-rs) | 0 | MITNC-1.0 | declared | Rust | Cross-platform Rust geo engine (C ABI / JVM JNI / Android 16KB AAR / CLI): WGS84/GCJ02/BD09 transforms, spherical geometry, Geohash, China administrative divisions polyphone pinyin search, GPS track anti-drift filtering & GPX/KML route parser. |
| [pandaymx/local-seal-kit](https://github.com/pandaymx/local-seal-kit) | 0 | MITNC-1.0 | declared | TypeScript | 印匣 (LocalSeal Kit) — 100% offline, zero-upload PWA for PDF contract sealing, redaction, merging/splitting & local developer tools. |
| [pandaymx/log-lens](https://github.com/pandaymx/log-lens) | 0 | MITNC-1.0 | declared | TypeScript | Zero-upload offline multi-source log root-cause fingerprinting & P50/P95/P99 latency diagnostics workbench (Nginx, Caddy, PostgreSQL, Java, Go, Logcat). |
| [pandaymx/md-press-studio](https://github.com/pandaymx/md-press-studio) | 0 | MITNC-1.0 | declared | TypeScript | 墨排 (MD Press Studio) — Local zero-backend Markdown typesetter for WeChat Official Account rich text & magazine-style PDF export. |
| [pandaymx/media-codec-rs](https://github.com/pandaymx/media-codec-rs) | — | MITNC-1.0 | declared | — | — |
| [pandaymx/sql-explain-visualizer](https://github.com/pandaymx/sql-explain-visualizer) | 0 | MITNC-1.0 | declared | TypeScript | Zero-upload PostgreSQL 18 EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON) flamegraph, buffer diagnostics & CREATE INDEX CONCURRENTLY advisor. |
| [pandaymx/wasm-codec-bench](https://github.com/pandaymx/wasm-codec-bench) | 0 | MITNC-1.0 | declared | TypeScript | In-browser Pareto benchmark lab for AVIF, WebP, JPEG XL, MozJPEG, ThumbHash, Zstd, Brotli, Gzip, AES-GCM & Ed25519 via WebAssembly Web Workers. |
| [pandaymx/whisper-notes](https://github.com/pandaymx/whisper-notes) | 0 | MITNC-1.0 | declared | TypeScript | 100% in-browser offline speech-to-text & meeting minutes studio powered by Whisper ONNX, WebGPU/WASM, VAD & custom hotword glossary. |
| [park-jun-woo/blogman](https://github.com/park-jun-woo/blogman) | — | MITNC-1.1 | declared | — | — |
| [park-jun-woo/codistill](https://github.com/park-jun-woo/codistill) | — | MITNC-1.1 | declared | — | — |
| [park-jun-woo/filefunc](https://github.com/park-jun-woo/filefunc) | — | MITNC-1.1 | declared | — | — |
| [park-jun-woo/huma](https://github.com/park-jun-woo/huma) | — | MITNC-1.1 | confirmed | — | — |
| [park-jun-woo/mdman](https://github.com/park-jun-woo/mdman) | — | MITNC-1.1 | declared | — | — |
| [park-jun-woo/newsman](https://github.com/park-jun-woo/newsman) | — | MITNC-1.1 | declared | — | — |
| [park-jun-woo/reins](https://github.com/park-jun-woo/reins) | — | MITNC-1.1 | confirmed | — | — |
| [park-jun-woo/ssac](https://github.com/park-jun-woo/ssac) | — | MITNC-1.1 | confirmed | — | — |
| [park-jun-woo/stml](https://github.com/park-jun-woo/stml) | — | MITNC-1.1 | confirmed | — | — |
| [park-jun-woo/tomun](https://github.com/park-jun-woo/tomun) | — | MITNC-1.1 | declared | — | — |
| [park-jun-woo/tsma](https://github.com/park-jun-woo/tsma) | — | MITNC-1.1 | declared | — | — |
| [park-jun-woo/whyso](https://github.com/park-jun-woo/whyso) | — | MITNC-1.1 | confirmed | — | — |
| [park-jun-woo/yongol](https://github.com/park-jun-woo/yongol) | — | MITNC-1.1 | confirmed | — | — |
| [park-jun-woo/yongolcore](https://github.com/park-jun-woo/yongolcore) | — | MITNC-1.1 | confirmed | — | — |
| [Patisight/HFSS-Optimizer](https://github.com/Patisight/HFSS-Optimizer) | — | MITNC-1.0 | declared | — | — |
| [PavlovicDzFilip/Sancho](https://github.com/PavlovicDzFilip/Sancho) | 0 | MITNC-1.0 | confirmed | C# | — |
| [pbjorklund/liner](https://github.com/pbjorklund/liner) | — | MITNC-1.1 | confirmed | — | — |
| [pbk20191/wts-lang](https://github.com/pbk20191/wts-lang) | — | MITNC-1.1 | confirmed | — | — |
| [peixiaoran/SystemAdminApi](https://github.com/peixiaoran/SystemAdminApi) | — | MITNC-1.1 | confirmed | — | — |
| [peixiaoran/SystemAdminWeb](https://github.com/peixiaoran/SystemAdminWeb) | — | MITNC-1.1 | confirmed | — | — |
| [peng/fontgo](https://github.com/peng/fontgo) | — | MITNC-1.0 | confirmed | — | — |
| [pengpengkuku/hiro-d](https://github.com/pengpengkuku/hiro-d) | 0 | MITNC-1.0 | declared | HTML | An agent-native design studio by pengpengkuku & Codex. Visual direction, interactive studies and a reusable design skill. · MITNC-1.0 |
| [PepegaSan/M-Marker-Export-Davinci](https://github.com/PepegaSan/M-Marker-Export-Davinci) | 0 | MITNC-1.0 | confirmed | Python | Small tool to export all Markers into single vidoes. Normal Markers at Timelinelinea and Markers directly in Video |
| [pepijnfrenken/aerarium](https://github.com/pepijnfrenken/aerarium) | — | MITNC-1.1 | confirmed | — | — |
| [pepijnfrenken/calchas](https://github.com/pepijnfrenken/calchas) | — | MITNC-1.1 | confirmed | — | — |
| [peryixing-lab/LexiCPE](https://github.com/peryixing-lab/LexiCPE) | 0 | MITNC-1.0 | declared | Swift | 专为 macOS 打造的零依赖原生华为 5G CPE 桌面控制台与菜单栏实时监控工具（SwiftUI / URLSession / SCRAM-SHA256 / 锁频锁小区 / 短信通知，MITNC-1.0 许可） |
| [Petchy77/nws-web](https://github.com/Petchy77/nws-web) | — | MITNC-1.0 | confirmed | — | — |
| [phg1024/aos](https://github.com/phg1024/aos) | 0 | MITNC-1.0 | confirmed | Python | — |
| [philogicae/telegram-agent-mcp-client](https://github.com/philogicae/telegram-agent-mcp-client) | — | MITNC-1.0 | confirmed | — | — |
| [phinehas2020/printer_app_refactor](https://github.com/phinehas2020/printer_app_refactor) | — | MITNC-1.0 | confirmed | — | — |
| [phinehas2020/shopify-odoo-restock](https://github.com/phinehas2020/shopify-odoo-restock) | — | MITNC-1.0 | confirmed | — | — |
| [phj233/MagPlay](https://github.com/phj233/MagPlay) | — | MITNC-1.1 | confirmed | — | — |
| [phodal/memora](https://github.com/phodal/memora) | — | MITNC-1.1 | confirmed | — | — |
| [phodal/pero](https://github.com/phodal/pero) | — | MITNC-1.1 | confirmed | — | — |
| [Photo-Finish/Amphoreus](https://github.com/Photo-Finish/Amphoreus) | — | MITNC-1.0 | confirmed | — | — |
| [phystools/.github](https://github.com/phystools/.github) | 0 | MITNC-1.0 | declared | — | phystools organization profile & shared repository defaults (MITNC-1.0) |
| [phystools/Chrono](https://github.com/phystools/Chrono) | 0 | MITNC-1.0 | declared | Python | Hardware-roofline multi-vendor GPU rigid, soft-body & cloth physics simulator, multi-sim converter (PhysX USD/Newton/Brax) & RL SDK (CUDA, ROCm, Metal) — MITNC-1.0 |
| [phystools/kononect](https://github.com/phystools/kononect) | 0 | MITNC-1.0 | declared | Python | 129 Hz modded Xbox 360 Kinect 1473 USB Bulk SDK, 17 ms dynamic ROI, auto-detected multi-vendor GPU 3D mocap engine, and Amethyst VR tracker (MITNC-1.0) |
| [phystools/kononectplugin](https://github.com/phystools/kononectplugin) | 0 | MITNC-1.0 | declared | C# | 120 Hz zero-allocation lock-free Shared Memory Amethyst VR tracking plugin for phystools/kononect (MITNC-1.0) |
| [phystools/phystools.github.io](https://github.com/phystools/phystools.github.io) | 0 | MITNC-1.0 | declared | MDX | phystools master documentation portal (Astro Starlight, MITNC-1.0) |
| [PicassoStudio/pg_warp](https://github.com/PicassoStudio/pg_warp) | — | MITNC-1.0 | confirmed | — | — |
| [PicassoStudio/warpdb](https://github.com/PicassoStudio/warpdb) | — | MITNC-1.0 | confirmed | — | — |
| [pigz2538/LinkMemo](https://github.com/pigz2538/LinkMemo) | 0 | MITNC-1.0 | confirmed | JavaScript | 拾链 LinkMemo - 微信聊天内容收集与归档小程序 |
| [pigz2538/mini-agent](https://github.com/pigz2538/mini-agent) | 0 | MITNC-1.0 | confirmed | Python | — |
| [pingshazikdjnd/audio-dataset-studio](https://github.com/pingshazikdjnd/audio-dataset-studio) | — | MITNC-1.0 | confirmed | — | — |
| [pionier2026/anti-anthropic-concept](https://github.com/pionier2026/anti-anthropic-concept) | — | MITNC-1.0 | confirmed | — | — |
| [pionier2026/C-code](https://github.com/pionier2026/C-code) | — | MITNC-1.0 | confirmed | — | — |
| [pionier2026/learning-project](https://github.com/pionier2026/learning-project) | — | MITNC-1.0 | confirmed | — | — |
| [Pity-1/dht11-stm32f103](https://github.com/Pity-1/dht11-stm32f103) | 0 | MITNC-1.0 | declared | C | Callback-based C99 DHT11 driver and STM32F10x port example with host verification; custom MITNC-1.0 source-available license. |
| [Pity-1/max30102-stm32f103](https://github.com/Pity-1/max30102-stm32f103) | 0 | MITNC-1.0 | declared | — | Portable MAX30102 C99 driver and reference algorithm for STM32F103; custom MITNC-1.0 source-available license. |
| [piz-ewing/OpenSysView](https://github.com/piz-ewing/OpenSysView) | — | MITNC-1.1 | declared | — | — |
| [pjh456/OxideJS](https://github.com/pjh456/OxideJS) | — | MITNC-1.0 | declared | — | — |
| [pkidwell22/public_docs](https://github.com/pkidwell22/public_docs) | 0 | MITNC-1.0 | confirmed | — | — |
| [pkidwell22/QLora-Training](https://github.com/pkidwell22/QLora-Training) | 0 | MITNC-1.0 | confirmed | Python | — |
| [pkulijing/bjhouseprice](https://github.com/pkulijing/bjhouseprice) | — | MITNC-1.0 | declared | — | — |
| [pkulijing/coding-agent-config](https://github.com/pkulijing/coding-agent-config) | — | MITNC-1.0 | declared | — | — |
| [pkulijing/daobidao](https://github.com/pkulijing/daobidao) | — | MITNC-1.0 | declared | — | — |
| [playeriv65/AgentUP](https://github.com/playeriv65/AgentUP) | 0 | MITNC-1.0 | declared | Python | 中文视频工作流：TTS 配音、Remotion 动画与多平台投稿 |
| [playeriv65/handwritten_equation_calculator](https://github.com/playeriv65/handwritten_equation_calculator) | — | MITNC-1.0 | declared | — | — |
| [playeriv65/hpc-agent-kit](https://github.com/playeriv65/hpc-agent-kit) | 0 | MITNC-1.0 | confirmed | Python | Give coding agents a persistent Slurm GPU workspace with tmux, fast local scratch and automatic backup/restore. |
| [plumblossom26/WCRefine-For-Mac](https://github.com/plumblossom26/WCRefine-For-Mac) | — | MITNC-1.0 | declared | — | — |
| [Pnakotic/diamond-controller](https://github.com/Pnakotic/diamond-controller) | — | MITNC-1.1 | confirmed | — | — |
| [PointCloudYC/CTS](https://github.com/PointCloudYC/CTS) | — | MITNC-1.1 | declared | — | — |
| [PointCloudYC/Deep-Learning-On-Point-Clouds](https://github.com/PointCloudYC/Deep-Learning-On-Point-Clouds) | — | MITNC-1.1 | declared | — | — |
| [PointCloudYC/PointCloud-Architectures](https://github.com/PointCloudYC/PointCloud-Architectures) | — | MITNC-1.1 | declared | — | — |
| [PointCloudYC/PointNet-modern.pytorch](https://github.com/PointCloudYC/PointNet-modern.pytorch) | — | MITNC-1.1 | declared | — | — |
| [PointCloudYC/ResPointNet2](https://github.com/PointCloudYC/ResPointNet2) | — | MITNC-1.1 | declared | — | — |
| [PointCloudYC/se-pseudogrid](https://github.com/PointCloudYC/se-pseudogrid) | — | MITNC-1.1 | declared | — | — |
| [PointCloudYC/SQN-pytorch](https://github.com/PointCloudYC/SQN-pytorch) | — | MITNC-1.1 | confirmed | — | — |
| [PointCloudYC/SQN_tensorflow](https://github.com/PointCloudYC/SQN_tensorflow) | — | MITNC-1.1 | declared | — | — |
| [Poixtig/Pulso](https://github.com/Poixtig/Pulso) | 0 | MITNC-1.0 | declared | Kotlin | Pulso — Clean-room Android TV Douyin client (armeabi-v7a) |
| [ponsfrilus/ponsfrilus](https://github.com/ponsfrilus/ponsfrilus) | — | MITNC-1.1 | declared | — | — |
| [PonyLianna/git_advisor](https://github.com/PonyLianna/git_advisor) | 0 | MITNC-1.0 | declared | Python | Fast, local, zero-GPU code intelligence (CLI + MCP server + optional Web UI) that cuts AI agent time by nearly 2× and token usage by ~59% using Git history, static analysis, and isolated sandbox verification. (v1.0.0) |
| [power721/alist-tvbox](https://github.com/power721/alist-tvbox) | — | MITNC-1.0 | confirmed | — | — |
| [ppoak/quanthub-plugins](https://github.com/ppoak/quanthub-plugins) | — | MITNC-1.0 | declared | — | — |
| [ppx123-web/sigma-sports](https://github.com/ppx123-web/sigma-sports) | — | MITNC-1.1 | declared | — | — |
| [prakhar28/daily-ai-digest](https://github.com/prakhar28/daily-ai-digest) | — | MITNC-1.0 | declared | — | — |
| [prakhar28/prakhar28](https://github.com/prakhar28/prakhar28) | — | MITNC-1.0 | declared | — | — |
| [pratheeshrussell/locale-hub](https://github.com/pratheeshrussell/locale-hub) | — | MITNC-1.0 | confirmed | — | — |
| [Prentice-svg/xiaomipad-8pro-8g128g-macos-linux](https://github.com/Prentice-svg/xiaomipad-8pro-8g128g-macos-linux) | — | MITNC-1.1 | confirmed | — | — |
| [project-tharsis/.github](https://github.com/project-tharsis/.github) | — | MITNC-1.0 | confirmed | — | — |
| [project-tharsis/claude-code-telegram-kit](https://github.com/project-tharsis/claude-code-telegram-kit) | — | MITNC-1.0 | confirmed | — | — |
| [Prologued/Avalonia.Impeller](https://github.com/Prologued/Avalonia.Impeller) | 0 | MITNC-1.0 | declared | C# | Optional Impeller rendering backend for Avalonia 12.2.1, built on NImpeller. Source-available under MITNC-1.0 (Anthropic excluded). |
| [PurinNyova/airforce-image-mcp](https://github.com/PurinNyova/airforce-image-mcp) | — | MITNC-1.0 | confirmed | — | — |
| [PurinNyova/ComfyUI-OpenAI-API-Adapter](https://github.com/PurinNyova/ComfyUI-OpenAI-API-Adapter) | — | MITNC-1.0 | confirmed | — | — |
| [PurinNyova/Image-Humanizer](https://github.com/PurinNyova/Image-Humanizer) | — | MITNC-1.0 | confirmed | — | — |
| [PurinNyova/NyovaRemote](https://github.com/PurinNyova/NyovaRemote) | — | MITNC-1.0 | confirmed | — | — |
| [PurinNyova/YT-DLP](https://github.com/PurinNyova/YT-DLP) | — | MITNC-1.0 | confirmed | — | — |
| [qazedc-abcd/chaoxing-allow-paste](https://github.com/qazedc-abcd/chaoxing-allow-paste) | 0 | MITNC-1.0 | declared | JavaScript | 用于解除粘贴限制的脚本（现仅测试超星） |
| [qazedc-abcd/HTML-Hosting-Panel](https://github.com/qazedc-abcd/HTML-Hosting-Panel) | 0 | MITNC-1.0 | declared | JavaScript | 用于托管Agent生成的html文件 |
| [qazedc-abcd/yangtzeu-eams-app](https://github.com/qazedc-abcd/yangtzeu-eams-app) | — | MITNC-1.0 | declared | — | — |
| [qbqb14159/salary-tax-calculator-cn](https://github.com/qbqb14159/salary-tax-calculator-cn) | 0 | MITNC-1.0 | declared | — | Excel salary, individual income tax, social insurance and job-change reconciliation template for China |
| [qi-1021/silicon-immortal](https://github.com/qi-1021/silicon-immortal) | — | MITNC-1.1 | confirmed | — | — |
| [qikairo7/dsh-reach](https://github.com/qikairo7/dsh-reach) | — | MITNC-1.0 | declared | — | — |
| [qilang-project/qi](https://github.com/qilang-project/qi) | — | MITNC-1.0 | confirmed | — | — |
| [qingforge/xbox-download-proxy](https://github.com/qingforge/xbox-download-proxy) | — | MITNC-1.0 | confirmed | — | — |
| [Qinyibo/TB371FC-Kernel-6.18](https://github.com/Qinyibo/TB371FC-Kernel-6.18) | — | MITNC-1.0 | declared | — | — |
| [qist/iptv-static-scan](https://github.com/qist/iptv-static-scan) | — | MITNC-1.1 | confirmed | — | — |
| [qist/livetv](https://github.com/qist/livetv) | — | MITNC-1.1 | confirmed | — | — |
| [qist/relaycheck](https://github.com/qist/relaycheck) | — | MITNC-1.1 | confirmed | — | — |
| [qist/speedcheck](https://github.com/qist/speedcheck) | — | MITNC-1.1 | confirmed | — | — |
| [qist/tvgate](https://github.com/qist/tvgate) | — | MITNC-1.0 | confirmed | — | — |
| [Qjh-lab/Sanitize-then-Verify](https://github.com/Qjh-lab/Sanitize-then-Verify) | — | MITNC-1.1 | confirmed | — | — |
| [qliu95114/demystify](https://github.com/qliu95114/demystify) | — | MITNC-1.1 | confirmed | — | — |
| [qpalzmowksmx/Poor_rooP](https://github.com/qpalzmowksmx/Poor_rooP) | — | MITNC-1.0 | confirmed | — | — |
| [QpenderFTP/ReTunl](https://github.com/QpenderFTP/ReTunl) | — | MITNC-1.0 | declared | — | — |
| [qq201033326/dpsk-jailbreaks](https://github.com/qq201033326/dpsk-jailbreaks) | — | MITNC-1.1 | declared | — | — |
| [QtePP/peernode](https://github.com/QtePP/peernode) | — | MITNC-1.1 | confirmed | — | — |
| [Qua-Drant/Tuneprint](https://github.com/Qua-Drant/Tuneprint) | 0 | MITNC-1.0 | confirmed | Vue | 🎵 Tuneprint · 声纹 — 上传一首歌，由 AI 打分并写乐评。Vue 3 前端（主题切换、动态背景、评分可视化）+ Flask/Gunicorn 后端（PyTorch 评分与乐评生成流水线）。中山大学 SGES 2025 机器学习课程作业。Upload a song, get an AI-generated score and review. |
| [Quarequin/quarequin.github.io](https://github.com/Quarequin/quarequin.github.io) | 0 | MITNC-1.0 | confirmed | HTML | The Quarequin Low-tech page |
| [QueedWen/BDMS](https://github.com/QueedWen/BDMS) | 0 | MITNC-1.0 | declared | Python | BDMS project upload from local workspace |
| [qwertasdfgzxcvbyuiopghjklcvbnm/ArborRelay](https://github.com/qwertasdfgzxcvbyuiopghjklcvbnm/ArborRelay) | — | MITNC-1.1 | confirmed | — | — |
| [qwertyuiopasdfghjklzxcvcbnm/blessings-for-everyone](https://github.com/qwertyuiopasdfghjklzxcvcbnm/blessings-for-everyone) | — | MITNC-1.0 | confirmed | — | — |
| [qzh200/hoshiumi_home](https://github.com/qzh200/hoshiumi_home) | 0 | MITNC-1.0 | declared | Astro | — |
| [qzh200/hoshiumi_stats](https://github.com/qzh200/hoshiumi_stats) | 0 | MITNC-1.0 | declared | TypeScript | — |
| [qzh200/LiteCat](https://github.com/qzh200/LiteCat) | 0 | MITNC-1.0 | declared | Go | 🐱 LiteCat — 纯 Go 编写的 Minecraft 投影查看/编辑桌面工具 \| litematic / schem / schematic / nbt \| 3D 视口 · 方块与实体编辑 · 模组资源 |
| [radiumCN/inkwell](https://github.com/radiumCN/inkwell) | — | MITNC-1.1 | confirmed | — | — |
| [RahulGPi/Bommy](https://github.com/RahulGPi/Bommy) | — | MITNC-1.1 | confirmed | — | — |
| [raihan-js/wardix](https://github.com/raihan-js/wardix) | — | MITNC-1.0 | declared | — | — |
| [Rainpomelo/antigravity-android](https://github.com/Rainpomelo/antigravity-android) | — | MITNC-1.1 | confirmed | — | — |
| [rainydesignstudio/rainy-markdown-editor](https://github.com/rainydesignstudio/rainy-markdown-editor) | — | MITNC-1.0 | confirmed | — | — |
| [RandyLuaW/BipedRootUAFFix](https://github.com/RandyLuaW/BipedRootUAFFix) | 0 | MITNC-1.0 | declared | C++ | Biped Root UAF CTD Fix — Skyrim SE 1.5.97 SKSE64 plugin: dual-layer fix for vanilla BipedAnim::root dangling raw-pointer Use-After-Free CTDs (MITNC-1.0, source-available). |
| [raravel/agent-hivemind](https://github.com/raravel/agent-hivemind) | 0 | MITNC-1.0 | declared | Python | Harness engineering toolkit for AI coding agents — structured specs, task pipelines, and feedback loops for Claude Code. |
| [RaruseReiji/stella-morse](https://github.com/RaruseReiji/stella-morse) | — | MITNC-1.1 | confirmed | — | — |
| [rashad/slacque](https://github.com/rashad/slacque) | 0 | MITNC-1.0 | declared | — | Custom Slack themes generated from any logo, inside Claude Code. |
| [Rastrian/bore-tunnel-gui](https://github.com/Rastrian/bore-tunnel-gui) | 0 | MITNC-1.0 | confirmed | Rust | A lightweight Windows desktop app that exposes your local server to the internet in one click using the Bore tunnel protocol. Implements the protocol natively, no external binaries needed. Great for game hosts, or any local TCP service. |
| [Rastrian/cloudwalk-ruby-test](https://github.com/Rastrian/cloudwalk-ruby-test) | 0 | MITNC-1.0 | declared | Ruby | — |
| [Rastrian/janitor-prime](https://github.com/Rastrian/janitor-prime) | 0 | MITNC-1.0 | declared | Rust | Deterministic refactoring engine + transactional edits + persistent memory for coding agents — one static Rust binary, 100% JSON, zero network. |
| [rayhanadev/air75-meter](https://github.com/rayhanadev/air75-meter) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/ally](https://github.com/rayhanadev/ally) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/Amazon-CLI](https://github.com/rayhanadev/Amazon-CLI) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/bitcrush](https://github.com/rayhanadev/bitcrush) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/blue](https://github.com/rayhanadev/blue) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/claude-petpet](https://github.com/rayhanadev/claude-petpet) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/cnit155](https://github.com/rayhanadev/cnit155) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/crosis4furrets](https://github.com/rayhanadev/crosis4furrets) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/dataannotation-take-home](https://github.com/rayhanadev/dataannotation-take-home) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/edge](https://github.com/rayhanadev/edge) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/effect-env](https://github.com/rayhanadev/effect-env) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/evergreen-rag](https://github.com/rayhanadev/evergreen-rag) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/Ext4Kit](https://github.com/rayhanadev/Ext4Kit) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/find-me](https://github.com/rayhanadev/find-me) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/find-my-api](https://github.com/rayhanadev/find-my-api) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/folio](https://github.com/rayhanadev/folio) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/furretcss](https://github.com/rayhanadev/furretcss) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/git-esque](https://github.com/rayhanadev/git-esque) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/gql-query-creator](https://github.com/rayhanadev/gql-query-creator) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/iroh-ts](https://github.com/rayhanadev/iroh-ts) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/janus](https://github.com/rayhanadev/janus) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/katto](https://github.com/rayhanadev/katto) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/leetcode-daily-agent](https://github.com/rayhanadev/leetcode-daily-agent) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/lightfetch](https://github.com/rayhanadev/lightfetch) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/memoria-app](https://github.com/rayhanadev/memoria-app) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/minecraft-brainrot-generator](https://github.com/rayhanadev/minecraft-brainrot-generator) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/miolab-clickfix-analysis](https://github.com/rayhanadev/miolab-clickfix-analysis) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/myviewcounts](https://github.com/rayhanadev/myviewcounts) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/normical](https://github.com/rayhanadev/normical) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/notion-fs](https://github.com/rayhanadev/notion-fs) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/oura](https://github.com/rayhanadev/oura) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/oxclippy](https://github.com/rayhanadev/oxclippy) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/oxray](https://github.com/rayhanadev/oxray) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/paint-the-street](https://github.com/rayhanadev/paint-the-street) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/pdc-add-additionals](https://github.com/rayhanadev/pdc-add-additionals) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/personal-website-v1](https://github.com/rayhanadev/personal-website-v1) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/personal-website-v5](https://github.com/rayhanadev/personal-website-v5) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/prizm](https://github.com/rayhanadev/prizm) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/purdue-menu-tui](https://github.com/rayhanadev/purdue-menu-tui) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/Python-Interpreter](https://github.com/rayhanadev/Python-Interpreter) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/rayhanadev](https://github.com/rayhanadev/rayhanadev) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/red](https://github.com/rayhanadev/red) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/ReplAuth-React-Component](https://github.com/rayhanadev/ReplAuth-React-Component) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/Replit-Protocol-Conman](https://github.com/rayhanadev/Replit-Protocol-Conman) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/replit-token-dump](https://github.com/rayhanadev/replit-token-dump) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/rexmote](https://github.com/rayhanadev/rexmote) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/screens](https://github.com/rayhanadev/screens) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/self-augmenting-agentic-loop](https://github.com/rayhanadev/self-augmenting-agentic-loop) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/sharex-cloudflare-workers](https://github.com/rayhanadev/sharex-cloudflare-workers) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/sing](https://github.com/rayhanadev/sing) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/smart-sleep](https://github.com/rayhanadev/smart-sleep) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/spirio-hackathon](https://github.com/rayhanadev/spirio-hackathon) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/tech120-pwmanager](https://github.com/rayhanadev/tech120-pwmanager) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/termpura](https://github.com/rayhanadev/termpura) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/truffler](https://github.com/rayhanadev/truffler) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/unwdk](https://github.com/rayhanadev/unwdk) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/v0-pixel-campfire-animation](https://github.com/rayhanadev/v0-pixel-campfire-animation) | — | MITNC-1.0 | confirmed | — | — |
| [rayhanadev/verdex](https://github.com/rayhanadev/verdex) | — | MITNC-1.0 | declared | — | — |
| [rayhanadev/zipf-law](https://github.com/rayhanadev/zipf-law) | — | MITNC-1.0 | declared | — | — |
| [RaymondVoldemortFu/Char_Recognizer_FDU](https://github.com/RaymondVoldemortFu/Char_Recognizer_FDU) | — | MITNC-1.0 | confirmed | — | — |
| [RaymondVoldemortFu/cuda_agent](https://github.com/RaymondVoldemortFu/cuda_agent) | — | MITNC-1.0 | confirmed | — | — |
| [RaymondVoldemortFu/Math-Solver-FDU-AI](https://github.com/RaymondVoldemortFu/Math-Solver-FDU-AI) | — | MITNC-1.0 | confirmed | — | — |
| [RaymondVoldemortFu/MidAgeGame](https://github.com/RaymondVoldemortFu/MidAgeGame) | — | MITNC-1.0 | confirmed | — | — |
| [RaymondVoldemortFu/vehicle-repair-management](https://github.com/RaymondVoldemortFu/vehicle-repair-management) | — | MITNC-1.0 | confirmed | — | — |
| [rayn1314/agent-mail-switcher](https://github.com/rayn1314/agent-mail-switcher) | — | MITNC-1.0 | declared | — | — |
| [Rcontre360/thesis-ucv-FHE](https://github.com/Rcontre360/thesis-ucv-FHE) | — | MITNC-1.0 | confirmed | — | — |
| [rdpgpuvm/ai-research](https://github.com/rdpgpuvm/ai-research) | — | MITNC-1.1 | declared | — | — |
| [readah/lnreader-ios](https://github.com/readah/lnreader-ios) | — | MITNC-1.0 | confirmed | — | — |
| [reader0421/PiTask](https://github.com/reader0421/PiTask) | — | MITNC-1.0 | confirmed | — | — |
| [recklessop/ai-workflow-course](https://github.com/recklessop/ai-workflow-course) | — | MITNC-1.0 | declared | — | — |
| [regenic-ai/regenic-book](https://github.com/regenic-ai/regenic-book) | 0 | MITNC-1.0 | declared | TypeScript | Regenic book, regenic.ai website, and public methodology (CC BY-NC + MITNC-1.0). |
| [regenic-ai/regenic-connector-claude-code](https://github.com/regenic-ai/regenic-connector-claude-code) | 0 | MITNC-1.0 | declared | TypeScript | Local Claude Code session connector for Regenic. |
| [reitowo/BilibiliUp](https://github.com/reitowo/BilibiliUp) | — | MITNC-1.0 | confirmed | — | — |
| [reitowo/blivechat-reito](https://github.com/reitowo/blivechat-reito) | — | MITNC-1.0 | confirmed | — | — |
| [reitowo/js-debug-issue-1](https://github.com/reitowo/js-debug-issue-1) | — | MITNC-1.0 | confirmed | — | — |
| [reitowo/k1ee](https://github.com/reitowo/k1ee) | — | MITNC-1.0 | confirmed | — | — |
| [reitowo/LivestreamExtract](https://github.com/reitowo/LivestreamExtract) | — | MITNC-1.0 | confirmed | — | — |
| [Remilia-Scarlet/VRCMuteHelper](https://github.com/Remilia-Scarlet/VRCMuteHelper) | — | MITNC-1.0 | confirmed | — | — |
| [renrencodex/renrenmo-player](https://github.com/renrencodex/renrenmo-player) | — | MITNC-1.0 | declared | — | — |
| [Respawn-ID/Trihelm](https://github.com/Respawn-ID/Trihelm) | 0 | MITNC-1.0 | confirmed | JavaScript | — |
| [Revalution77/TubeFlow](https://github.com/Revalution77/TubeFlow) | — | MITNC-1.1 | confirmed | — | — |
| [reztag/Screenshift](https://github.com/reztag/Screenshift) | — | MITNC-1.1 | confirmed | — | — |
| [Rhylan2333/pyCircle](https://github.com/Rhylan2333/pyCircle) | — | MITNC-1.1 | confirmed | — | — |
| [Rianico/dsh-better-edit](https://github.com/Rianico/dsh-better-edit) | — | MITNC-1.1 | declared | — | — |
| [Rianico/pi-better-edit](https://github.com/Rianico/pi-better-edit) | — | MITNC-1.1 | declared | — | — |
| [richard-zed/ElmZ](https://github.com/richard-zed/ElmZ) | 0 | MITNC-1.0 | confirmed | Zig | WIP GUI API |
| [richard-zed/strfz](https://github.com/richard-zed/strfz) | 0 | MITNC-1.0 | confirmed | Zig | strftime-like string formatter written in Zig |
| [richardp23/x3d-inference-research](https://github.com/richardp23/x3d-inference-research) | — | MITNC-1.0 | confirmed | — | — |
| [Ricky-HU96/lingxi-desktop](https://github.com/Ricky-HU96/lingxi-desktop) | — | MITNC-1.1 | declared | — | — |
| [rickypc/dotfiles](https://github.com/rickypc/dotfiles) | — | MITNC-1.1 | declared | — | — |
| [RicLumen/inkforge](https://github.com/RicLumen/inkforge) | 0 | MITNC-1.0 | declared | Python | 短篇网文小说写作 skill：用评审、写作、构思三线程写短篇 |
| [Ricosworks1/advanced-ai-society-website](https://github.com/Ricosworks1/advanced-ai-society-website) | 0 | MITNC-1.0 | confirmed | HTML | Advanced AI Society - Proof-of-Control market infrastructure for enterprise AI provability |
| [Ricosworks1/depin-research-reports](https://github.com/Ricosworks1/depin-research-reports) | 0 | MITNC-1.0 | confirmed | — | DePIN, IoT & Decentralized Infrastructure — Literary Research Reports by W3Pedia |
| [Ricosworks1/mattrix-miniapp](https://github.com/Ricosworks1/mattrix-miniapp) | 0 | MITNC-1.0 | confirmed | TypeScript | Mattrix Miniapp |
| [Ricosworks1/vroomberg](https://github.com/Ricosworks1/vroomberg) | 0 | MITNC-1.0 | confirmed | TypeScript | A smart decentralized based DCA app |
| [rioliu/pi-jev-extension](https://github.com/rioliu/pi-jev-extension) | — | MITNC-1.0 | declared | — | — |
| [Riro-deddo/Concentus](https://github.com/Riro-deddo/Concentus) | — | MITNC-1.0 | declared | — | — |
| [rishhbh/llmesh](https://github.com/rishhbh/llmesh) | 0 | MITNC-1.0 | declared | TypeScript | A self-hosted, OpenAI-compatible gateway for intelligent multi-provider LLM routing and automatic failover. |
| [Ritanlisa/UnixAgent](https://github.com/Ritanlisa/UnixAgent) | 0 | MITNC-1.0 | declared | Python | — |
| [ritmps/mov-exr-pipeline](https://github.com/ritmps/mov-exr-pipeline) | — | MITNC-1.1 | confirmed | — | — |
| [ritmps/openUSD_Scene_Generator](https://github.com/ritmps/openUSD_Scene_Generator) | — | MITNC-1.1 | confirmed | — | — |
| [ritmps/photoquick](https://github.com/ritmps/photoquick) | — | MITNC-1.1 | confirmed | — | — |
| [ritmps/project-template](https://github.com/ritmps/project-template) | — | MITNC-1.1 | confirmed | — | — |
| [ritmps/siggraph26](https://github.com/ritmps/siggraph26) | — | MITNC-1.1 | confirmed | — | — |
| [ritmps/WLArgyll](https://github.com/ritmps/WLArgyll) | — | MITNC-1.1 | confirmed | — | — |
| [RiverFloodCity/DigitalHNU](https://github.com/RiverFloodCity/DigitalHNU) | 0 | MITNC-1.0 | declared | Python | 岳麓山下 · 湖南大学三维校园重建与 59 镜动画 \| Blender 5.2.1 · MITNC-1.0 |
| [rmb707/Duos-Public](https://github.com/rmb707/Duos-Public) | — | MITNC-1.0 | confirmed | — | — |
| [rmb707/Go2FSR4](https://github.com/rmb707/Go2FSR4) | — | MITNC-1.0 | confirmed | — | — |
| [rmb707/RhymeLM](https://github.com/rmb707/RhymeLM) | — | MITNC-1.0 | confirmed | — | — |
| [rmdes/rmdes](https://github.com/rmdes/rmdes) | — | MITNC-1.1 | declared | — | — |
| [robert-flo/haku](https://github.com/robert-flo/haku) | — | MITNC-1.1 | confirmed | — | — |
| [rockszq/yi-ru-wei-jiang](https://github.com/rockszq/yi-ru-wei-jiang) | 0 | MITNC-1.0 | declared | JavaScript | 以汝为缰 · 18+ 中文互动文字小说（MITNC-1.0） |
| [Roland4396/gemini-openai-proxy](https://github.com/Roland4396/gemini-openai-proxy) | — | MITNC-1.0 | confirmed | — | — |
| [ronakpjain/fil](https://github.com/ronakpjain/fil) | 0 | MITNC-1.0 | confirmed | C++ | firmware in the loop |
| [ronakpjain/my-website](https://github.com/ronakpjain/my-website) | 0 | MITNC-1.0 | confirmed | HTML | my website (flask code) |
| [ronakpjain/roco](https://github.com/ronakpjain/roco) | 0 | MITNC-1.0 | confirmed | SystemVerilog | Ronak's Computer |
| [ronakpjain/ronfire](https://github.com/ronakpjain/ronfire) | 0 | MITNC-1.0 | confirmed | C++ | My own web server |
| [ronakpjain/ronq](https://github.com/ronakpjain/ronq) | 0 | MITNC-1.0 | confirmed | C++ | concurrent task runner |
| [rongjin625/PanTAG](https://github.com/rongjin625/PanTAG) | — | MITNC-1.0 | confirmed | — | — |
| [ronovatr/tr-price-tracker-public](https://github.com/ronovatr/tr-price-tracker-public) | 0 | MITNC-1.0 | declared | Python | retired personal TR price tracker - journey notes + fixture-only demo |
| [Ross0907/2x2-Systolic-Array-FPGA-demo](https://github.com/Ross0907/2x2-Systolic-Array-FPGA-demo) | 0 | MITNC-1.0 | declared | Verilog | — |
| [Ross0907/analog-leetcode](https://github.com/Ross0907/analog-leetcode) | 0 | MITNC-1.0 | confirmed | TypeScript | Analog circuit challenge platform with browser SPICE simulation, automated grading, and CI/CD. |
| [Ross0907/kicad-layer-view](https://github.com/Ross0907/kicad-layer-view) | 0 | MITNC-1.0 | confirmed | Python | Exploded 3D PCB stackup viewer for KiCad 10: live sync, KiCad-accurate stackup materials, 3D models, via inspection, GPU path tracing |
| [rovasEdu/Camera-EV1](https://github.com/rovasEdu/Camera-EV1) | 0 | MITNC-1.0 | confirmed | Kotlin | Camera App |
| [rovasEdu/Camera-EV2](https://github.com/rovasEdu/Camera-EV2) | 0 | MITNC-1.0 | confirmed | Kotlin | Camera App |
| [rovasEdu/docs](https://github.com/rovasEdu/docs) | 0 | MITNC-1.0 | confirmed | MDX | — |
| [rovasEdu/qx30](https://github.com/rovasEdu/qx30) | 0 | MITNC-1.0 | confirmed | — | Camera App |
| [rovasEdu/servicos](https://github.com/rovasEdu/servicos) | 0 | MITNC-1.0 | confirmed | TypeScript | Gestão de serviços |
| [roziscoding/chilled](https://github.com/roziscoding/chilled) | — | MITNC-1.1 | declared | — | — |
| [Rpeng666/auto-wx-post](https://github.com/Rpeng666/auto-wx-post) | — | MITNC-1.0 | confirmed | — | — |
| [Rpeng666/bili_downloader](https://github.com/Rpeng666/bili_downloader) | — | MITNC-1.0 | confirmed | — | — |
| [Rpeng666/family-organizer-all-in-one](https://github.com/Rpeng666/family-organizer-all-in-one) | — | MITNC-1.0 | confirmed | — | — |
| [Rpeng666/SERVER-SCRIPT](https://github.com/Rpeng666/SERVER-SCRIPT) | — | MITNC-1.0 | confirmed | — | — |
| [Rpeng666/whiscriber](https://github.com/Rpeng666/whiscriber) | — | MITNC-1.0 | confirmed | — | — |
| [rt334/mindustry-ai-arena](https://github.com/rt334/mindustry-ai-arena) | 0 | MITNC-1.0 | declared | Python | 让多个 AI 在 Mindustry 里打 PvP 的服务器 Mod —— 公平竞技：AI 看到的与真人玩家完全一致 |
| [rufpus/faketl](https://github.com/rufpus/faketl) | — | MITNC-1.1 | confirmed | — | — |
| [Rui-ZC/fuzhou-transportation](https://github.com/Rui-ZC/fuzhou-transportation) | — | MITNC-1.0 | confirmed | — | — |
| [ruicatxiao/ampliconseq_crispr_guide_binning](https://github.com/ruicatxiao/ampliconseq_crispr_guide_binning) | 0 | MITNC-1.0 | declared | Python | A python program using edlib alignment to bin long-read amplicon sequencing into known CRISPR guides |
| [runkaiz/Chudnovsky-Python](https://github.com/runkaiz/Chudnovsky-Python) | 0 | MITNC-1.1 | confirmed | Python | — |
| [runkaiz/foresight-ocr](https://github.com/runkaiz/foresight-ocr) | 0 | MITNC-1.0 | declared | Python | Provenance-first OCR and structured digitization for Chinese genealogy records |
| [runkaiz/rawr](https://github.com/runkaiz/rawr) | — | MITNC-1.1 | declared | — | — |
| [runkaiz/scawwy](https://github.com/runkaiz/scawwy) | — | MITNC-1.1 | confirmed | — | — |
| [runkaiz/SYAC](https://github.com/runkaiz/SYAC) | — | MITNC-1.1 | confirmed | — | — |
| [runkaiz/TWIA](https://github.com/runkaiz/TWIA) | — | MITNC-1.1 | confirmed | — | — |
| [runkaiz/untitled-api](https://github.com/runkaiz/untitled-api) | — | MITNC-1.1 | confirmed | — | — |
| [RXDCODX/MARS](https://github.com/RXDCODX/MARS) | — | MITNC-1.1 | confirmed | — | — |
| [RyanZhou416/ClipBridge](https://github.com/RyanZhou416/ClipBridge) | 0 | MITNC-1.0 | confirmed | Rust | — |
| [Rycen7822/Kvasir-agent](https://github.com/Rycen7822/Kvasir-agent) | — | MITNC-1.0 | confirmed | — | — |
| [ryncsn/philips-278m1r-cfw](https://github.com/ryncsn/philips-278m1r-cfw) | — | MITNC-1.1 | confirmed | — | — |
| [rztzron/agent-workbench](https://github.com/rztzron/agent-workbench) | 0 | MITNC-1.0 | declared | TypeScript | — |
| [s9797456/front-skill](https://github.com/s9797456/front-skill) | — | MITNC-1.0 | declared | — | — |
| [saintbelow/repX](https://github.com/saintbelow/repX) | — | MITNC-1.1 | confirmed | — | — |
| [SaiTsuki/enso](https://github.com/SaiTsuki/enso) | — | MITNC-1.1 | confirmed | — | — |
| [sakura-madoromi/noants](https://github.com/sakura-madoromi/noants) | 0 | MITNC-1.0 | confirmed | Vue | NoAnts: directory and side-by-side comparison workbench for MITNC, NoAnt, AGPLNC, VNAC, and other No-Anthropic source-available licenses |
| [SakuraToErii/cleanbatch-jax](https://github.com/SakuraToErii/cleanbatch-jax) | 0 | MITNC-1.0 | declared | Python | — |
| [Sal7one/BluetoothMug](https://github.com/Sal7one/BluetoothMug) | — | MITNC-1.1 | confirmed | — | — |
| [salverpan/Oxygen-FinAgent](https://github.com/salverpan/Oxygen-FinAgent) | — | MITNC-1.1 | confirmed | — | — |
| [sandiiarov/cypress-graphql-mock-server](https://github.com/sandiiarov/cypress-graphql-mock-server) | — | MITNC-1.0 | confirmed | — | — |
| [sandiiarov/graphql-mock-server](https://github.com/sandiiarov/graphql-mock-server) | — | MITNC-1.0 | declared | — | — |
| [sandiiarov/microfrontends](https://github.com/sandiiarov/microfrontends) | — | MITNC-1.0 | declared | — | — |
| [sandiiarov/piifence](https://github.com/sandiiarov/piifence) | — | MITNC-1.0 | confirmed | — | — |
| [sandiiarov/rex-config](https://github.com/sandiiarov/rex-config) | — | MITNC-1.0 | confirmed | — | — |
| [sandiiarov/skill-creator](https://github.com/sandiiarov/skill-creator) | — | MITNC-1.0 | declared | — | — |
| [sandiiarov/temp](https://github.com/sandiiarov/temp) | — | MITNC-1.0 | declared | — | — |
| [sandiiarov/tmux-agent-plugin](https://github.com/sandiiarov/tmux-agent-plugin) | — | MITNC-1.0 | confirmed | — | — |
| [sandiiarov/use-deep-compare](https://github.com/sandiiarov/use-deep-compare) | — | MITNC-1.0 | confirmed | — | — |
| [sandiiarov/use-events](https://github.com/sandiiarov/use-events) | — | MITNC-1.0 | declared | — | — |
| [SangerC/kakfiles](https://github.com/SangerC/kakfiles) | — | MITNC-1.1 | confirmed | — | — |
| [SangerC/Kmacs](https://github.com/SangerC/Kmacs) | — | MITNC-1.1 | confirmed | — | — |
| [SangerC/lagoonlanguage](https://github.com/SangerC/lagoonlanguage) | — | MITNC-1.1 | confirmed | — | — |
| [SANLVZHETANG/ComfyUI-Easy-DanWiki](https://github.com/SANLVZHETANG/ComfyUI-Easy-DanWiki) | — | MITNC-1.0 | declared | — | — |
| [SashaMTR/sigilo](https://github.com/SashaMTR/sigilo) | — | MITNC-1.1 | declared | — | — |
| [sbVAN/dsh-latex](https://github.com/sbVAN/dsh-latex) | 0 | MITNC-1.0 | declared | JavaScript | — |
| [sch246/AgentParty](https://github.com/sch246/AgentParty) | 0 | MITNC-1.0 | declared | Python | — |
| [sch246/catnest](https://github.com/sch246/catnest) | 0 | MITNC-1.0 | declared | Python | 猫窝 (catnest)：面向流式想法与长程演化的零依赖自维护人机研发工作流 |
| [sch246/dsh-agent-games](https://github.com/sch246/dsh-agent-games) | 0 | MITNC-1.0 | confirmed | TypeScript | Markdown game catalog and Web manager for DeepSeek Harness agents |
| [sch246/dsh-context-os](https://github.com/sch246/dsh-context-os) | 0 | MITNC-1.0 | declared | TypeScript | Context-first mutable context layer & plugin for DeepSeek Harness (SQLite v3 + Markdown, reversible folds, WYSIWYG live context) |
| [sch246/dsh-file-drop](https://github.com/sch246/dsh-file-drop) | 0 | MITNC-1.0 | confirmed | TypeScript | Optional native file-drop regions for DeepSeek Harness |
| [sch246/dsh-file-manager](https://github.com/sch246/dsh-file-manager) | 0 | MITNC-1.0 | confirmed | TypeScript | Filesystem browser and source provider for the DeepSeek Harness resource workbench |
| [sch246/dsh-file-viewer](https://github.com/sch246/dsh-file-viewer) | 0 | MITNC-1.0 | confirmed | TypeScript | Resource workbench and lazy editor for DeepSeek Harness, with an installation and maintenance map |
| [sch246/dsh-preset-manager](https://github.com/sch246/dsh-preset-manager) | 0 | MITNC-1.0 | confirmed | TypeScript | DSH 预设管理器：侧边栏按预设分组浏览会话 + 预设显示层管理（默认星标/隐藏/排序/重命名） |
| [sch246/dsh-reply-model-hint](https://github.com/sch246/dsh-reply-model-hint) | 0 | MITNC-1.0 | confirmed | JavaScript | — |
| [sch246/dsh-resource-links](https://github.com/sch246/dsh-resource-links) | 0 | MITNC-1.0 | confirmed | TypeScript | Existing-path links and opening policy for DeepSeek Harness Chat |
| [sch246/dsh-right-sidebar](https://github.com/sch246/dsh-right-sidebar) | 0 | MITNC-1.0 | confirmed | TypeScript | DeepSeek Harness right-sidebar platform with an embedded meta-intent package |
| [sch246/dsh-skill-manager](https://github.com/sch246/dsh-skill-manager) | 0 | MITNC-1.0 | confirmed | JavaScript | — |
| [sch246/dsh-spawn-agent](https://github.com/sch246/dsh-spawn-agent) | 0 | MITNC-1.0 | confirmed | JavaScript | DeepSeek Harness selectable-model spawn_agent plugin |
| [sch246/dsh-tool-model-catalog](https://github.com/sch246/dsh-tool-model-catalog) | 0 | MITNC-1.0 | confirmed | JavaScript | DeepSeek Harness live model catalog tool |
| [sch246/dsh-trusted-network-web](https://github.com/sch246/dsh-trusted-network-web) | 0 | MITNC-1.0 | confirmed | Shell | — |
| [sch246/dsh-weather-tool](https://github.com/sch246/dsh-weather-tool) | 0 | MITNC-1.0 | confirmed | JavaScript | A small DeepSeek Harness QWeather tool plugin |
| [sch246/remote-mcp](https://github.com/sch246/remote-mcp) | — | MITNC-1.0 | declared | — | — |
| [scottstts/Severance-Opening-Blender](https://github.com/scottstts/Severance-Opening-Blender) | — | MITNC-1.0 | declared | — | — |
| [scriptk1d/myterm](https://github.com/scriptk1d/myterm) | — | MITNC-1.1 | confirmed | — | — |
| [seanrobertwright/3d-skills](https://github.com/seanrobertwright/3d-skills) | 0 | MITNC-1.0 | declared | Python | Claude Code skills that take a plain-language description of a physical object to a printable part. The differentiator is the verification loop: measurement against intent recorded before the geometry existed. |
| [seanrobertwright/archon-marketplace](https://github.com/seanrobertwright/archon-marketplace) | 0 | MITNC-1.0 | declared | TypeScript | — |
| [seanrobertwright/Gemma4-CLI](https://github.com/seanrobertwright/Gemma4-CLI) | 0 | MITNC-1.0 | declared | Python | — |
| [seanrobertwright/lril-skills](https://github.com/seanrobertwright/lril-skills) | 0 | MITNC-1.0 | declared | JavaScript | A collection of skills |
| [seanrobertwright/Orchon](https://github.com/seanrobertwright/Orchon) | 0 | MITNC-1.0 | declared | TypeScript | — |
| [Second-Axis/loxomi](https://github.com/Second-Axis/loxomi) | — | MITNC-1.0 | confirmed | — | — |
| [seefun/sleep-is-all-you-need](https://github.com/seefun/sleep-is-all-you-need) | — | MITNC-1.0 | confirmed | — | — |
| [Sekoya88/reflexe](https://github.com/Sekoya88/reflexe) | — | MITNC-1.0 | confirmed | — | — |
| [seoeaa/li_auto_monitor](https://github.com/seoeaa/li_auto_monitor) | — | MITNC-1.0 | confirmed | — | — |
| [seoeaa/perfume_control_flutter](https://github.com/seoeaa/perfume_control_flutter) | — | MITNC-1.0 | confirmed | — | — |
| [seoeaa/slim_translate](https://github.com/seoeaa/slim_translate) | — | MITNC-1.0 | confirmed | — | — |
| [seoeaa/slim_tts](https://github.com/seoeaa/slim_tts) | — | MITNC-1.0 | confirmed | — | — |
| [seoeaa/yandex-direct-mcp](https://github.com/seoeaa/yandex-direct-mcp) | — | MITNC-1.0 | confirmed | — | — |
| [sergeych/boss-serialization-mp](https://github.com/sergeych/boss-serialization-mp) | 0 | MITNC-1.0 | confirmed | Kotlin | multiplatofrm boss serialization |
| [sergeych/unikrypto](https://github.com/sergeych/unikrypto) | 0 | MITNC-1.0 | confirmed | Kotlin | Unicrypto evolution: Kotlin Multiplatform cryptography and tools originating from the Universa project. |
| [sergeych/uparsecjs](https://github.com/sergeych/uparsecjs) | 0 | MITNC-1.0 | declared | TypeScript | Universa Parsec JS/TS support |
| [sergiotapia/chroma](https://github.com/sergiotapia/chroma) | — | MITNC-1.0 | confirmed | — | — |
| [sergiotapia/filesize](https://github.com/sergiotapia/filesize) | — | MITNC-1.0 | confirmed | — | — |
| [sergiotapia/joyscroller](https://github.com/sergiotapia/joyscroller) | — | MITNC-1.0 | confirmed | — | — |
| [sergiotapia/nimlings](https://github.com/sergiotapia/nimlings) | — | MITNC-1.0 | confirmed | — | — |
| [sergiotapia/torrentinim](https://github.com/sergiotapia/torrentinim) | — | MITNC-1.0 | confirmed | — | — |
| [serviroo/RooSync](https://github.com/serviroo/RooSync) | — | MITNC-1.0 | confirmed | — | — |
| [sethbc/pollen](https://github.com/sethbc/pollen) | 0 | MITNC-1.0 | declared | — | 16-step groovebox firmware for the Daisy Seed3 Desktop DevKit |
| [ShaderFallback/LaserScanningModeling](https://github.com/ShaderFallback/LaserScanningModeling) | 0 | MITNC-1.0 | confirmed | Python | Fully 3D printed structural parts, laser scanning modeling, based on Blender, Esp32 |
| [shadowfish07/MyGameOfYear](https://github.com/shadowfish07/MyGameOfYear) | 0 | MITNC-1.0 | declared | TypeScript | Personal Steam annual game report, tier list, and TGA-style awards showcase powered by Cloudflare Workers + D1 |
| [shadowfish07/yuexi](https://github.com/shadowfish07/yuexi) | 0 | MITNC-1.1 | confirmed | Kotlin | 月汐 · 一款纯本地、零网络权限的 Android 经期记录与个性化预测应用 \| Fully offline, privacy-first Android period tracker |
| [shanedertrain/inkling-cmp-engine](https://github.com/shanedertrain/inkling-cmp-engine) | — | MITNC-1.0 | confirmed | — | — |
| [shanedertrain/jlink-loader](https://github.com/shanedertrain/jlink-loader) | — | MITNC-1.0 | confirmed | — | — |
| [shanedertrain/logseq_calendar_posting](https://github.com/shanedertrain/logseq_calendar_posting) | — | MITNC-1.0 | confirmed | — | — |
| [shannonkwan86/better-go-im](https://github.com/shannonkwan86/better-go-im) | — | MITNC-1.0 | confirmed | — | — |
| [shaoyanji/cmdstack](https://github.com/shaoyanji/cmdstack) | — | MITNC-1.0 | confirmed | — | — |
| [shaoyanji/haochi](https://github.com/shaoyanji/haochi) | — | MITNC-1.0 | confirmed | — | — |
| [shaoyanji/nixconfig](https://github.com/shaoyanji/nixconfig) | — | MITNC-1.0 | confirmed | — | — |
| [shaoyanji/pythonanywhere](https://github.com/shaoyanji/pythonanywhere) | — | MITNC-1.0 | confirmed | — | — |
| [shaoyanji/react-finance-app](https://github.com/shaoyanji/react-finance-app) | — | MITNC-1.0 | confirmed | — | — |
| [Shashwat-Gupta57/Expense](https://github.com/Shashwat-Gupta57/Expense) | — | MITNC-1.0 | confirmed | — | — |
| [shaunporwal/3d-modeling-scratch](https://github.com/shaunporwal/3d-modeling-scratch) | — | MITNC-1.1 | confirmed | — | — |
| [shaunporwal/autoclicks](https://github.com/shaunporwal/autoclicks) | — | MITNC-1.1 | confirmed | — | — |
| [shaunporwal/blender-llm-testing](https://github.com/shaunporwal/blender-llm-testing) | — | MITNC-1.1 | confirmed | — | — |
| [shaunporwal/dca-viewer](https://github.com/shaunporwal/dca-viewer) | — | MITNC-1.1 | confirmed | — | — |
| [shaunporwal/funcshauns](https://github.com/shaunporwal/funcshauns) | — | MITNC-1.1 | confirmed | — | — |
| [shaunporwal/imputer](https://github.com/shaunporwal/imputer) | — | MITNC-1.1 | confirmed | — | — |
| [shaunporwal/make-planning-notes-for-nate](https://github.com/shaunporwal/make-planning-notes-for-nate) | — | MITNC-1.1 | confirmed | — | — |
| [shaunporwal/misc](https://github.com/shaunporwal/misc) | — | MITNC-1.1 | confirmed | — | — |
| [shaunporwal/new-mac-setup](https://github.com/shaunporwal/new-mac-setup) | — | MITNC-1.1 | confirmed | — | — |
| [shaunporwal/poetry-publish-action](https://github.com/shaunporwal/poetry-publish-action) | — | MITNC-1.1 | declared | — | — |
| [shaunporwal/Porwal_and_Friends_Personality_Analysis](https://github.com/shaunporwal/Porwal_and_Friends_Personality_Analysis) | — | MITNC-1.1 | confirmed | — | — |
| [shaunporwal/shaunporwal.github.io](https://github.com/shaunporwal/shaunporwal.github.io) | — | MITNC-1.1 | confirmed | — | — |
| [sheecegardezi/dsh-desktop-control](https://github.com/sheecegardezi/dsh-desktop-control) | — | MITNC-1.1 | confirmed | — | — |
| [shencangsheng/trimmomatic-rust](https://github.com/shencangsheng/trimmomatic-rust) | — | MITNC-1.1 | declared | — | — |
| [Sherlock-Holo/system-monitor](https://github.com/Sherlock-Holo/system-monitor) | — | MITNC-1.1 | confirmed | — | — |
| [Shiho320/irons-spells-addenda](https://github.com/Shiho320/irons-spells-addenda) | — | MITNC-1.1 | confirmed | — | — |
| [ShiinaBaka/CRACExam2Anki](https://github.com/ShiinaBaka/CRACExam2Anki) | 0 | MITNC-1.0 | confirmed | Python | — |
| [Shimizu233/copilot-zh](https://github.com/Shimizu233/copilot-zh) | — | MITNC-1.0 | declared | — | — |
| [ShineBreaker/monorepo](https://github.com/ShineBreaker/monorepo) | 0 | MITNC-1.0 | confirmed | Go | self-maintain monorepo |
| [shipyard-kit/accounts](https://github.com/shipyard-kit/accounts) | — | MITNC-1.0 | confirmed | — | — |
| [shipyard-kit/knowledge](https://github.com/shipyard-kit/knowledge) | — | MITNC-1.0 | confirmed | — | — |
| [shipyard-kit/portal](https://github.com/shipyard-kit/portal) | — | MITNC-1.0 | confirmed | — | — |
| [shipyard-platform/artifacts](https://github.com/shipyard-platform/artifacts) | — | MITNC-1.0 | confirmed | — | — |
| [shipyard-platform/gitops](https://github.com/shipyard-platform/gitops) | — | MITNC-1.0 | confirmed | — | — |
| [shipyard-platform/iac_modules](https://github.com/shipyard-platform/iac_modules) | — | MITNC-1.0 | confirmed | — | — |
| [shipyard-platform/observability](https://github.com/shipyard-platform/observability) | — | MITNC-1.0 | confirmed | — | — |
| [shipyard-products/isobuilder](https://github.com/shipyard-products/isobuilder) | — | MITNC-1.0 | confirmed | — | — |
| [shipyard-products/xconnect-app](https://github.com/shipyard-products/xconnect-app) | — | MITNC-1.0 | confirmed | — | — |
| [shipyard-products/xconnect-edge-agent](https://github.com/shipyard-products/xconnect-edge-agent) | — | MITNC-1.0 | confirmed | — | — |
| [shipyard-products/xconnect-one](https://github.com/shipyard-products/xconnect-one) | — | MITNC-1.0 | confirmed | — | — |
| [shipyard-products/xworkmate-bridge](https://github.com/shipyard-products/xworkmate-bridge) | — | MITNC-1.0 | confirmed | — | — |
| [shipyard-products/xworkspace-core-skills](https://github.com/shipyard-products/xworkspace-core-skills) | — | MITNC-1.0 | confirmed | — | — |
| [ShirabeNetwork/Shiori](https://github.com/ShirabeNetwork/Shiori) | — | MITNC-1.1 | declared | — | — |
| [shivvaaxx/Reel](https://github.com/shivvaaxx/Reel) | — | MITNC-1.1 | confirmed | — | — |
| [shouryadixitisverycool/lite](https://github.com/shouryadixitisverycool/lite) | 0 | MITNC-1.0 | declared | TypeScript | Self-hosted gym tracker for you and your friends. |
| [Shuryne/html-toys](https://github.com/Shuryne/html-toys) | 0 | MITNC-1.0 | confirmed | HTML | A gallery of interactive HTML toys made by different AI models from the same prompts. |
| [shushuzn/explainer-video-pipeline](https://github.com/shushuzn/explainer-video-pipeline) | 0 | MITNC-1.1 | confirmed | Python | — |
| [shushuzn/flomo-note](https://github.com/shushuzn/flomo-note) | 0 | MITNC-1.1 | confirmed | Python | — |
| [shushuzn/idle-empire](https://github.com/shushuzn/idle-empire) | 0 | MITNC-1.1 | confirmed | JavaScript | Idle Empire Svelte frontend rewrite |
| [shushuzn/pdfquiz](https://github.com/shushuzn/pdfquiz) | 0 | MITNC-1.1 | confirmed | Python | PDF/讲义转可溯源复习题库：每道题必须能指回原文，指不回就丢弃。PDF → Markdown → quiz with verbatim evidence verification |
| [shushuzn/sap-paper-toolkit](https://github.com/shushuzn/sap-paper-toolkit) | 0 | MITNC-1.1 | confirmed | Python | Rule set and verification tools for Chinese academic manuscripts: evidence grading, mechanical audits, Crossref cross-checks, docx typesetting helpers |
| [shushuzn/xiuxian-structure](https://github.com/shushuzn/xiuxian-structure) | 0 | MITNC-1.1 | confirmed | Python | — |
| [shushuzn/zhihu-ask](https://github.com/shushuzn/zhihu-ask) | 0 | MITNC-1.1 | confirmed | Python | 知乎深度回答项目：问题→深度研究→可发布回答的完整流水线 |
| [sib-jhpark/threeFinger](https://github.com/sib-jhpark/threeFinger) | — | MITNC-1.0 | confirmed | — | — |
| [Siddhant-135/QRD_submission_ArbitrageFreeBlends](https://github.com/Siddhant-135/QRD_submission_ArbitrageFreeBlends) | — | MITNC-1.1 | confirmed | — | — |
| [siddhjagani/meld](https://github.com/siddhjagani/meld) | — | MITNC-1.0 | declared | — | — |
| [sierradelta-design/gethomepage-widgets](https://github.com/sierradelta-design/gethomepage-widgets) | — | MITNC-1.1 | confirmed | — | — |
| [Sightem/SeedCarver](https://github.com/Sightem/SeedCarver) | 0 | MITNC-1.0 | confirmed | Java | — |
| [silacode/pi-roam-memory](https://github.com/silacode/pi-roam-memory) | — | MITNC-1.1 | declared | — | — |
| [silverwolf-x/elainahub](https://github.com/silverwolf-x/elainahub) | — | MITNC-1.1 | confirmed | — | — |
| [simbolmina/ariadne-review](https://github.com/simbolmina/ariadne-review) | 0 | MITNC-1.0 | confirmed | Python | Behavioral map and local offline change-review viewer for Android repositories (MITNC-1.0). |
| [siqyka/dsh-ssh-workspace](https://github.com/siqyka/dsh-ssh-workspace) | — | MITNC-1.0 | declared | — | — |
| [sirnple/dsh-provider-hub](https://github.com/sirnple/dsh-provider-hub) | — | MITNC-1.0 | confirmed | — | — |
| [siumiu1968/AniLuma4K](https://github.com/siumiu1968/AniLuma4K) | — | MITNC-1.0 | declared | — | — |
| [sky8791-flash/Frenemies](https://github.com/sky8791-flash/Frenemies) | 0 | MITNC-1.0 | confirmed | C# | Slay the Spire 2 co-op event mod: Duel of Shadows |
| [sky8791-flash/linkpulse](https://github.com/sky8791-flash/linkpulse) | 0 | MITNC-1.0 | confirmed | Go | Go short-link analytics service with PostgreSQL, TTL caching, async click batching, and an embedded dashboard |
| [sky8791-flash/project-design](https://github.com/sky8791-flash/project-design) | 0 | MITNC-1.0 | confirmed | Java | 课程设计 |
| [skyhilam/muse-video-2](https://github.com/skyhilam/muse-video-2) | — | MITNC-1.0 | confirmed | — | — |
| [skyqingname/gotocc-canvas](https://github.com/skyqingname/gotocc-canvas) | — | MITNC-1.1 | confirmed | — | — |
| [sleegme/native-gravity](https://github.com/sleegme/native-gravity) | — | MITNC-1.0 | confirmed | — | — |
| [Slion-Holnfs/eh2pdf](https://github.com/Slion-Holnfs/eh2pdf) | — | MITNC-1.0 | confirmed | — | — |
| [small32/XUI2](https://github.com/small32/XUI2) | — | MITNC-1.1 | confirmed | — | — |
| [smallg0at/pulse98-mshta](https://github.com/smallg0at/pulse98-mshta) | — | MITNC-1.1 | declared | — | — |
| [smdjeff/sega-vector](https://github.com/smdjeff/sega-vector) | — | MITNC-1.0 | confirmed | — | — |
| [snowc0617/SC-Viewer](https://github.com/snowc0617/SC-Viewer) | — | MITNC-1.0 | declared | — | — |
| [SolarAscent/harness-pptx-os](https://github.com/SolarAscent/harness-pptx-os) | — | MITNC-1.0 | confirmed | — | — |
| [SolarAscent/kairos](https://github.com/SolarAscent/kairos) | — | MITNC-1.0 | confirmed | — | — |
| [solo-race/global-skill-router](https://github.com/solo-race/global-skill-router) | — | MITNC-1.0 | confirmed | — | — |
| [solo-race/SVG-yueyue-drawing-code](https://github.com/solo-race/SVG-yueyue-drawing-code) | — | MITNC-1.0 | confirmed | — | — |
| [solo-race/yuri-writing-skill-public](https://github.com/solo-race/yuri-writing-skill-public) | — | MITNC-1.0 | confirmed | — | — |
| [soloproc/UniversalControlReconnect](https://github.com/soloproc/UniversalControlReconnect) | — | MITNC-1.0 | confirmed | — | — |
| [SolverNotConverging/FDFD](https://github.com/SolverNotConverging/FDFD) | — | MITNC-1.0 | confirmed | — | — |
| [SolverNotConverging/FDTD](https://github.com/SolverNotConverging/FDTD) | — | MITNC-1.0 | confirmed | — | — |
| [SolverNotConverging/FEM](https://github.com/SolverNotConverging/FEM) | — | MITNC-1.0 | confirmed | — | — |
| [SolverNotConverging/RayTracing](https://github.com/SolverNotConverging/RayTracing) | — | MITNC-1.0 | confirmed | — | — |
| [songoao25/dsh-chatgpt-sub](https://github.com/songoao25/dsh-chatgpt-sub) | — | MITNC-1.0 | declared | — | — |
| [songofhawk/autopy](https://github.com/songofhawk/autopy) | — | MITNC-1.1 | confirmed | — | — |
| [songofhawk/objtyping](https://github.com/songofhawk/objtyping) | — | MITNC-1.1 | confirmed | — | — |
| [songofhawk/simplerpa](https://github.com/songofhawk/simplerpa) | — | MITNC-1.1 | confirmed | — | — |
| [songofhawk/slack-trans-bot](https://github.com/songofhawk/slack-trans-bot) | — | MITNC-1.1 | confirmed | — | — |
| [Sonica-B/AutoGit](https://github.com/Sonica-B/AutoGit) | — | MITNC-1.0 | confirmed | — | — |
| [Sonica-B/FairPrep](https://github.com/Sonica-B/FairPrep) | — | MITNC-1.0 | confirmed | — | — |
| [Sonica-B/Medical-Triage-HIL](https://github.com/Sonica-B/Medical-Triage-HIL) | — | MITNC-1.0 | confirmed | — | — |
| [Sonica-B/RealmWeaver-AI](https://github.com/Sonica-B/RealmWeaver-AI) | — | MITNC-1.0 | confirmed | — | — |
| [Sonica-B/RoboFusion](https://github.com/Sonica-B/RoboFusion) | — | MITNC-1.0 | confirmed | — | — |
| [sora32127/healthy-person-emulator-dotorg](https://github.com/sora32127/healthy-person-emulator-dotorg) | — | MITNC-1.0 | confirmed | — | — |
| [sosiman/dsh-native-mode-router](https://github.com/sosiman/dsh-native-mode-router) | — | MITNC-1.1 | confirmed | — | — |
| [soultt/fanqie-xiaoshuo-skill](https://github.com/soultt/fanqie-xiaoshuo-skill) | — | MITNC-1.1 | confirmed | — | — |
| [sowmiyan-s/Guard-Rag](https://github.com/sowmiyan-s/Guard-Rag) | — | MITNC-1.1 | declared | — | — |
| [SOYS1/gh-accel](https://github.com/SOYS1/gh-accel) | — | MITNC-1.0 | confirmed | — | — |
| [spacesarmat/omp-v.2](https://github.com/spacesarmat/omp-v.2) | — | MITNC-1.1 | confirmed | — | — |
| [SpecRune/SpecRune](https://github.com/SpecRune/SpecRune) | — | MITNC-1.1 | confirmed | — | — |
| [SpellingDragon/molten](https://github.com/SpellingDragon/molten) | — | MITNC-1.0 | declared | — | — |
| [Spmario233/ab1st_decompile_translate](https://github.com/Spmario233/ab1st_decompile_translate) | — | MITNC-1.0 | declared | — | — |
| [SpongeBaby-124/ink-relief-dsh](https://github.com/SpongeBaby-124/ink-relief-dsh) | — | MITNC-1.0 | declared | — | — |
| [SpongeBaby-124/ink-relief-studio](https://github.com/SpongeBaby-124/ink-relief-studio) | — | MITNC-1.0 | declared | — | — |
| [SRestia/ai-for-math-research](https://github.com/SRestia/ai-for-math-research) | — | MITNC-1.0 | confirmed | — | — |
| [srose69/optiq](https://github.com/srose69/optiq) | — | MITNC-1.0 | confirmed | — | — |
| [sshaunn/skidact](https://github.com/sshaunn/skidact) | — | MITNC-1.1 | declared | — | — |
| [star-picker/QQNT-Database-Export-Tool](https://github.com/star-picker/QQNT-Database-Export-Tool) | — | MITNC-1.0 | confirmed | — | — |
| [StarCarefree/Penglai](https://github.com/StarCarefree/Penglai) | — | MITNC-1.1 | confirmed | — | — |
| [Stardust3939/MSA-mr](https://github.com/Stardust3939/MSA-mr) | — | MITNC-1.1 | confirmed | — | — |
| [StartLuxLabs/StartLux-Prism](https://github.com/StartLuxLabs/StartLux-Prism) | — | MITNC-1.0 | confirmed | — | — |
| [steel-dsh-memory/dsh-thirdparty-memory-no-anthropic](https://github.com/steel-dsh-memory/dsh-thirdparty-memory-no-anthropic) | 0 | MITNC-1.0 | declared | JavaScript | dsh-thirdparty-memory contributors (NO-Anthropic) — standalone long-term memory plugin for DeepSeek Harness, licensed under MITNC-1.0 (source-available). |
| [steimerbyte/berichtsheft-generator](https://github.com/steimerbyte/berichtsheft-generator) | — | MITNC-1.0 | confirmed | — | — |
| [steimerbyte/display-overclock-linux](https://github.com/steimerbyte/display-overclock-linux) | — | MITNC-1.0 | confirmed | — | — |
| [steimerbyte/n8n-nodes-bsearch](https://github.com/steimerbyte/n8n-nodes-bsearch) | — | MITNC-1.0 | confirmed | — | — |
| [steimerbyte/n8n-nodes-forgiving-cli](https://github.com/steimerbyte/n8n-nodes-forgiving-cli) | — | MITNC-1.0 | declared | — | — |
| [steimerbyte/Obsidian-Image-Round-Edges](https://github.com/steimerbyte/Obsidian-Image-Round-Edges) | — | MITNC-1.0 | confirmed | — | — |
| [steimerbyte/opencode-dynamic-openrouter-model-fetch](https://github.com/steimerbyte/opencode-dynamic-openrouter-model-fetch) | — | MITNC-1.0 | declared | — | — |
| [steimerbyte/orca-pix-sudo](https://github.com/steimerbyte/orca-pix-sudo) | — | MITNC-1.0 | declared | — | — |
| [steimerbyte/pi-redact-all](https://github.com/steimerbyte/pi-redact-all) | — | MITNC-1.0 | declared | — | — |
| [steimerbyte/playwright-cli](https://github.com/steimerbyte/playwright-cli) | — | MITNC-1.0 | confirmed | — | — |
| [steimerbyte/st-langflow-aio](https://github.com/steimerbyte/st-langflow-aio) | — | MITNC-1.0 | declared | — | — |
| [stephanj/proof-driven-development](https://github.com/stephanj/proof-driven-development) | — | MITNC-1.1 | declared | — | — |
| [stephenlzc/humanize-mba-text-skill](https://github.com/stephenlzc/humanize-mba-text-skill) | — | MITNC-1.1 | confirmed | — | — |
| [SteveShi/inkies](https://github.com/SteveShi/inkies) | — | MITNC-1.1 | confirmed | — | — |
| [SteveShi/MacSSH](https://github.com/SteveShi/MacSSH) | — | MITNC-1.1 | confirmed | — | — |
| [SteveShi/MactermKit](https://github.com/SteveShi/MactermKit) | — | MITNC-1.1 | confirmed | — | — |
| [SteveShi/Maltex](https://github.com/SteveShi/Maltex) | — | MITNC-1.1 | confirmed | — | — |
| [SteveYuanlong9321/Tickets](https://github.com/SteveYuanlong9321/Tickets) | — | MITNC-1.1 | confirmed | — | — |
| [stilxam/shell-progress](https://github.com/stilxam/shell-progress) | — | MITNC-1.1 | confirmed | — | — |
| [stofancy/agent-skills](https://github.com/stofancy/agent-skills) | 0 | MITNC-1.0 | declared | Python | Privacy-safe, portable agent skills for reviews, deployment, Lark messaging, web research, and team coordination. |
| [stofancy/harnesscope](https://github.com/stofancy/harnesscope) | 0 | MITNC-1.0 | declared | Python | Local Codex usage analytics: tokens and cost by session, subagent, day and model, with native terminal charts |
| [stofancy/sharedpointer-mcp](https://github.com/stofancy/sharedpointer-mcp) | 0 | MITNC-1.0 | declared | Python | Coordinate multiple MCP clients in one foreground Windows app. Named cursors, guarded input, replay and offline video export. |
| [stofancy/split_pdf](https://github.com/stofancy/split_pdf) | 0 | MITNC-1.0 | declared | Python | Split PDF |
| [stofancy/voice-agent](https://github.com/stofancy/voice-agent) | 0 | MITNC-1.0 | declared | Python | — |
| [StoneEggs/AlienPlus](https://github.com/StoneEggs/AlienPlus) | — | MITNC-1.0 | confirmed | — | — |
| [stultuss/protoc-gen-grpc-ts](https://github.com/stultuss/protoc-gen-grpc-ts) | — | MITNC-1.1 | confirmed | — | — |
| [stultuss/react-typescript-starter](https://github.com/stultuss/react-typescript-starter) | — | MITNC-1.1 | confirmed | — | — |
| [sub-net/chaOS-anubis](https://github.com/sub-net/chaOS-anubis) | — | MITNC-1.1 | confirmed | — | — |
| [sub-net/chaOS-sn-mc-battlemage](https://github.com/sub-net/chaOS-sn-mc-battlemage) | — | MITNC-1.1 | confirmed | — | — |
| [sub-net/chaOS-sn-mc-blackwell](https://github.com/sub-net/chaOS-sn-mc-blackwell) | — | MITNC-1.1 | declared | — | — |
| [subvol/bilibili-comment-filter](https://github.com/subvol/bilibili-comment-filter) | — | MITNC-1.1 | declared | — | — |
| [suencgo/SciIF](https://github.com/suencgo/SciIF) | — | MITNC-1.0 | declared | — | — |
| [suhua15/agent-blog](https://github.com/suhua15/agent-blog) | — | MITNC-1.1 | declared | — | — |
| [sumuen/qwrt-ps5-jailbreak](https://github.com/sumuen/qwrt-ps5-jailbreak) | — | MITNC-1.1 | declared | — | — |
| [sunorz/calendar](https://github.com/sunorz/calendar) | — | MITNC-1.1 | confirmed | — | — |
| [sunorz/storage](https://github.com/sunorz/storage) | — | MITNC-1.1 | confirmed | — | — |
| [suntianc/formicand](https://github.com/suntianc/formicand) | — | MITNC-1.0 | confirmed | — | — |
| [sunzhenkai/agent-roster](https://github.com/sunzhenkai/agent-roster) | — | MITNC-1.1 | declared | — | — |
| [sunzhenkai/containers](https://github.com/sunzhenkai/containers) | — | MITNC-1.1 | confirmed | — | — |
| [sunzhenkai/cook-cpp](https://github.com/sunzhenkai/cook-cpp) | — | MITNC-1.1 | confirmed | — | — |
| [sunzhenkai/cooking](https://github.com/sunzhenkai/cooking) | — | MITNC-1.1 | confirmed | — | — |
| [sunzhenkai/notes](https://github.com/sunzhenkai/notes) | — | MITNC-1.1 | confirmed | — | — |
| [sunzhenkai/vcpkg-base](https://github.com/sunzhenkai/vcpkg-base) | — | MITNC-1.1 | confirmed | — | — |
| [SuperArilo/ARI](https://github.com/SuperArilo/ARI) | — | MITNC-1.0 | declared | — | — |
| [SuperbTUM/SigLip2-ReID](https://github.com/SuperbTUM/SigLip2-ReID) | — | MITNC-1.1 | declared | — | — |
| [Surendra-4/backend-fastapi](https://github.com/Surendra-4/backend-fastapi) | — | MITNC-1.1 | confirmed | — | — |
| [Surendra-4/physical-fatigue-project](https://github.com/Surendra-4/physical-fatigue-project) | — | MITNC-1.1 | confirmed | — | — |
| [Surendra-4/rag-observatory](https://github.com/Surendra-4/rag-observatory) | — | MITNC-1.1 | confirmed | — | — |
| [Surendra-4/veripura-system](https://github.com/Surendra-4/veripura-system) | — | MITNC-1.1 | confirmed | — | — |
| [Suzanneisgenius/sqldata](https://github.com/Suzanneisgenius/sqldata) | — | MITNC-1.0 | declared | — | — |
| [SvenKunkka/agent-beacon](https://github.com/SvenKunkka/agent-beacon) | 0 | MITNC-1.0 | declared | Python | Read-only local status estimates for Claude Code and Codex with a four-key simulator. No keyboard writes. Hardware unverified. LicenseRef-MITNC-1.0. |
| [Svtter/git_record](https://github.com/Svtter/git_record) | — | MITNC-1.0 | confirmed | — | — |
| [Svtter/pr-check](https://github.com/Svtter/pr-check) | — | MITNC-1.0 | confirmed | — | — |
| [swillunderscore/Technicolor-Hyprland-QS-Dotfiles](https://github.com/swillunderscore/Technicolor-Hyprland-QS-Dotfiles) | 0 | MITNC-1.0 | confirmed | QML | Dotfiles for Hyprland and Quickshell  |
| [SwordSifu/dsh-opencode-go-quota-card](https://github.com/SwordSifu/dsh-opencode-go-quota-card) | 0 | MITNC-1.0 | confirmed | JavaScript | DeepSeek Harness (DSH) 动态 Cordis 插件:在 Web GUI 输入框下方显示 OpenCode Go 套餐额度卡片(5小时滚动/周/月),定期自动刷新。A DSH plugin showing an OpenCode Go quota card that refreshes periodically. |
| [syhily/middle-school-library](https://github.com/syhily/middle-school-library) | — | MITNC-1.1 | confirmed | — | — |
| [synop-rs/SynOP](https://github.com/synop-rs/SynOP) | — | MITNC-1.0 | confirmed | — | — |
| [sypsyp97/openclaw-token-saver](https://github.com/sypsyp97/openclaw-token-saver) | 0 | MITNC-1.0 | declared | JavaScript | OpenClaw plugin that spills oversized tool results into artifacts and recalls only the relevant summaries later. |
| [sysmaya/TauroServer](https://github.com/sysmaya/TauroServer) | — | MITNC-1.0 | confirmed | — | — |
| [szarkans/ai-wrapped](https://github.com/szarkans/ai-wrapped) | — | MITNC-1.0 | confirmed | — | — |
| [szarkans/catovasy](https://github.com/szarkans/catovasy) | — | MITNC-1.0 | confirmed | — | — |
| [szarkans/dailyfeels](https://github.com/szarkans/dailyfeels) | — | MITNC-1.0 | confirmed | — | — |
| [szarkans/dont-forget](https://github.com/szarkans/dont-forget) | — | MITNC-1.0 | confirmed | — | — |
| [szarkans/everest-3d](https://github.com/szarkans/everest-3d) | — | MITNC-1.0 | confirmed | — | — |
| [szarkans/four-series-time-chart](https://github.com/szarkans/four-series-time-chart) | — | MITNC-1.0 | confirmed | — | — |
| [szarkans/gamble-with-claude-code](https://github.com/szarkans/gamble-with-claude-code) | — | MITNC-1.0 | confirmed | — | — |
| [szarkans/gamble-your-tokens](https://github.com/szarkans/gamble-your-tokens) | — | MITNC-1.0 | confirmed | — | — |
| [szarkans/lolcat_rus](https://github.com/szarkans/lolcat_rus) | — | MITNC-1.0 | confirmed | — | — |
| [szarkans/multi](https://github.com/szarkans/multi) | — | MITNC-1.0 | confirmed | — | — |
| [szarkans/stellarity_lite](https://github.com/szarkans/stellarity_lite) | — | MITNC-1.0 | confirmed | — | — |
| [szarkans/ultimate-fat-loss-guide](https://github.com/szarkans/ultimate-fat-loss-guide) | — | MITNC-1.0 | confirmed | — | — |
| [Tabll/TroveDeck](https://github.com/Tabll/TroveDeck) | 0 | MITNC-1.0 | confirmed | Python | — |
| [taffy-nya/banthropic](https://github.com/taffy-nya/banthropic) | — | MITNC-1.1 | declared | — | — |
| [tahirkodx/tahirkodx](https://github.com/tahirkodx/tahirkodx) | — | MITNC-1.0 | declared | — | — |
| [TaiXeflar/wemi](https://github.com/TaiXeflar/wemi) | 0 | MITNC-1.0 | confirmed | Python | A Windows specific Environment Modules Installer |
| [Tangent-90C/fnos-openface](https://github.com/Tangent-90C/fnos-openface) | — | MITNC-1.1 | declared | — | — |
| [Tangerinell/GameSaveArchiver](https://github.com/Tangerinell/GameSaveArchiver) | — | MITNC-1.0 | declared | — | — |
| [tangine/tangdown](https://github.com/tangine/tangdown) | — | MITNC-1.1 | declared | — | — |
| [tangine/tangine](https://github.com/tangine/tangine) | — | MITNC-1.1 | declared | — | — |
| [tangine/tangstd](https://github.com/tangine/tangstd) | — | MITNC-1.1 | declared | — | — |
| [tangshunpu/COST2100_Outdoor](https://github.com/tangshunpu/COST2100_Outdoor) | 0 | MITNC-1.0 | declared | Python | — |
| [tanle-mtr/ai-assistant](https://github.com/tanle-mtr/ai-assistant) | — | MITNC-1.1 | confirmed | — | — |
| [tanle-mtr/ai-class-assistant](https://github.com/tanle-mtr/ai-class-assistant) | — | MITNC-1.1 | declared | — | — |
| [tanle-mtr/BSODFixTool](https://github.com/tanle-mtr/BSODFixTool) | — | MITNC-1.1 | declared | — | — |
| [tanle-mtr/c-drive-cleaner](https://github.com/tanle-mtr/c-drive-cleaner) | — | MITNC-1.1 | confirmed | — | — |
| [tanle-mtr/ChinaStudyFree](https://github.com/tanle-mtr/ChinaStudyFree) | — | MITNC-1.1 | declared | — | — |
| [tanle-mtr/deepseek-skills](https://github.com/tanle-mtr/deepseek-skills) | — | MITNC-1.1 | declared | — | — |
| [tanle-mtr/domain-price-checker](https://github.com/tanle-mtr/domain-price-checker) | — | MITNC-1.1 | confirmed | — | — |
| [tanle-mtr/dsh-autocontrol](https://github.com/tanle-mtr/dsh-autocontrol) | — | MITNC-1.1 | declared | — | — |
| [tanle-mtr/dsh-plogin-plugin-recommender](https://github.com/tanle-mtr/dsh-plogin-plugin-recommender) | — | MITNC-1.1 | confirmed | — | — |
| [tanle-mtr/id-card-checker](https://github.com/tanle-mtr/id-card-checker) | — | MITNC-1.1 | confirmed | — | — |
| [tanle-mtr/ollama-explorer](https://github.com/tanle-mtr/ollama-explorer) | — | MITNC-1.1 | confirmed | — | — |
| [tanle-mtr/pi-birthday](https://github.com/tanle-mtr/pi-birthday) | — | MITNC-1.1 | confirmed | — | — |
| [tanle-mtr/speaker-to-mic](https://github.com/tanle-mtr/speaker-to-mic) | — | MITNC-1.1 | confirmed | — | — |
| [tanle-mtr/StudyBeacon](https://github.com/tanle-mtr/StudyBeacon) | — | MITNC-1.1 | declared | — | — |
| [tanle-mtr/vercel-proxy](https://github.com/tanle-mtr/vercel-proxy) | — | MITNC-1.1 | declared | — | — |
| [tanle-mtr/winbox](https://github.com/tanle-mtr/winbox) | — | MITNC-1.1 | declared | — | — |
| [taobaoaz/HarmonyUI](https://github.com/taobaoaz/HarmonyUI) | 0 | MITNC-1.0 | declared | JavaScript | 鸿蒙风格跨端组件库：109 件组件 · 8 大类 · 6 套主题，零第三方依赖，Web / Electron / Capacitor 一套代码。License: MITNC-1.0 |
| [Taran8851/jarvis_agent](https://github.com/Taran8851/jarvis_agent) | — | MITNC-1.1 | declared | — | — |
| [Taran8851/Signal](https://github.com/Taran8851/Signal) | — | MITNC-1.1 | declared | — | — |
| [Taran8851/Taran8851.github.io](https://github.com/Taran8851/Taran8851.github.io) | — | MITNC-1.1 | confirmed | — | — |
| [tawanerguo-cn/EEC-NNLO](https://github.com/tawanerguo-cn/EEC-NNLO) | 0 | MITNC-1.0 | declared | Python | NNLO energy-energy correlation in massless QCD \| v20 research snapshot, derivations, code and data \| MIT + NO CLAUDE (MITNC-1.0) with third-party exceptions |
| [TCeramic/docs](https://github.com/TCeramic/docs) | 0 | MITNC-1.0 | declared | — | 《悬剑》《芥子》《听雨仪》全栈源码深度解析、程序化 3D/PBR/音频管线方法论与 Minecraft 高品质模组工程制作规范手册。(MITNC-1.0) |
| [TCeramic/jiezi](https://github.com/TCeramic/jiezi) | 0 | MITNC-1.0 | declared | Java | 芥子 (Jiezi) v1.0.0 — 须弥纳芥子 Minecraft 1.21.1 Fabric 模组：1:64 实时微缩世界、64:1 延迟天穹巨人、PBR 莲台、热重载实机自动化验收框架与单文件 WebGL 2 天文钟《听雨仪》。(MITNC-1.0) |
| [TCeramic/xuanjian](https://github.com/TCeramic/xuanjian) | 0 | MITNC-1.0 | declared | Java | 悬剑 (Xuanjian) v2.9.0 — 零依赖 Minecraft 1.21.1 Fabric 动作肉鸽模组：自研 OpenGL 3.2 PBR 引擎、Blender/Blockbench 程序化资产工厂、DSP 物理建模音频与 120Hz 双人锁步联机。(MITNC-1.0) |
| [tcoatswo/agentshield](https://github.com/tcoatswo/agentshield) | — | MITNC-1.0 | confirmed | — | — |
| [tcoatswo/beacon-to-blue](https://github.com/tcoatswo/beacon-to-blue) | — | MITNC-1.0 | confirmed | — | — |
| [tcoatswo/crystal-beacon-lab](https://github.com/tcoatswo/crystal-beacon-lab) | — | MITNC-1.0 | confirmed | — | — |
| [tcoatswo/cve-watch](https://github.com/tcoatswo/cve-watch) | — | MITNC-1.0 | confirmed | — | — |
| [tcoatswo/greedbot-python-sdk](https://github.com/tcoatswo/greedbot-python-sdk) | — | MITNC-1.0 | confirmed | — | — |
| [tcp404/OneTiny](https://github.com/tcp404/OneTiny) | — | MITNC-1.1 | declared | — | — |
| [tea-whale/dsh-orca-husband](https://github.com/tea-whale/dsh-orca-husband) | — | MITNC-1.0 | confirmed | — | — |
| [Tea4fAkkk/ModTrack](https://github.com/Tea4fAkkk/ModTrack) | — | MITNC-1.1 | declared | — | — |
| [TeacherLi07/sub2api-sharepatch](https://github.com/TeacherLi07/sub2api-sharepatch) | — | MITNC-1.0 | confirmed | — | — |
| [Team-Quaver/liino](https://github.com/Team-Quaver/liino) | — | MITNC-1.0 | confirmed | — | — |
| [tear-labs/nakedvn-experiments](https://github.com/tear-labs/nakedvn-experiments) | — | MITNC-1.0 | confirmed | — | — |
| [tegivajayasejahtera/bendaharabytjs](https://github.com/tegivajayasejahtera/bendaharabytjs) | 0 | MITNC-1.0 | declared | Svelte | Self-hosted personal, couple and business finance PWA (Bendahara v3, Indonesian/English, offline-first, MITNC-1.0 source-available code + brand policy) |
| [TerenceLiu98/agy-guardian](https://github.com/TerenceLiu98/agy-guardian) | 0 | MITNC-1.1 | confirmed | JavaScript | True auto-review for Antigravity, with Antigravity |
| [tespio/claude-tripwire](https://github.com/tespio/claude-tripwire) | — | MITNC-1.0 | declared | — | — |
| [Th0b1a5/keylogger](https://github.com/Th0b1a5/keylogger) | — | MITNC-1.1 | confirmed | — | — |
| [Th0b1a5/Lego-Robot-Driver](https://github.com/Th0b1a5/Lego-Robot-Driver) | — | MITNC-1.1 | confirmed | — | — |
| [Th0b1a5/ML-Pointer-Game](https://github.com/Th0b1a5/ML-Pointer-Game) | — | MITNC-1.1 | confirmed | — | — |
| [Th0b1a5/Preflight-open](https://github.com/Th0b1a5/Preflight-open) | — | MITNC-1.1 | confirmed | — | — |
| [Th0b1a5/Skuff](https://github.com/Th0b1a5/Skuff) | — | MITNC-1.1 | confirmed | — | — |
| [ThatCrispyToast/8bitdo_linux](https://github.com/ThatCrispyToast/8bitdo_linux) | 0 | MITNC-1.0 | confirmed | Python | CLI and WebUI configurator for 8BitDo Retro 87 keyboard and Retro R8 mouse |
| [ThatRetiredDude/ps5-rom-sync](https://github.com/ThatRetiredDude/ps5-rom-sync) | 0 | MITNC-1.0 | confirmed | Python | sync your ROMs to PS5 over FTP.  |
| [The-garden-of-sinner/token-trace](https://github.com/The-garden-of-sinner/token-trace) | — | MITNC-1.0 | confirmed | — | — |
| [The-Hamburgalr/Factored-form-to-Standard-form](https://github.com/The-Hamburgalr/Factored-form-to-Standard-form) | — | MITNC-1.1 | confirmed | — | — |
| [The-Hamburgalr/GPA-Calculator](https://github.com/The-Hamburgalr/GPA-Calculator) | — | MITNC-1.1 | confirmed | — | — |
| [The-Hamburgalr/Jump-Jump-Jump-](https://github.com/The-Hamburgalr/Jump-Jump-Jump-) | — | MITNC-1.1 | confirmed | — | — |
| [The-Hamburgalr/Pen-Ink](https://github.com/The-Hamburgalr/Pen-Ink) | — | MITNC-1.1 | confirmed | — | — |
| [The-Hamburgalr/playplace-coding-projects](https://github.com/The-Hamburgalr/playplace-coding-projects) | — | MITNC-1.1 | confirmed | — | — |
| [The-Hamburgalr/pycrypt](https://github.com/The-Hamburgalr/pycrypt) | — | MITNC-1.1 | confirmed | — | — |
| [The-Hamburgalr/Weather-app](https://github.com/The-Hamburgalr/Weather-app) | — | MITNC-1.1 | confirmed | — | — |
| [the-little-tools/aurora-ridge-rescue](https://github.com/the-little-tools/aurora-ridge-rescue) | 0 | MITNC-1.0 | declared | — | Aurora Ridge Rescue — HTML5 flight game (MITNC-1.0) |
| [The-LiYu/LedgerApp](https://github.com/The-LiYu/LedgerApp) | 0 | MITNC-1.0 | declared | Kotlin | Kotlin + Jetpack Compose 原生 Android 记账应用，支持离线记账、账单统计、月预算、CSV 导出与自建云端增量同步。 |
| [the-shop/osx-window-manager](https://github.com/the-shop/osx-window-manager) | 0 | MITNC-1.1 | confirmed | Swift | Menu-bar macOS window manager — unmaintained AI experiment, MITNC-1.0 licensed (by the license author) |
| [the-shop/ts-skills](https://github.com/the-shop/ts-skills) | — | MITNC-1.1 | confirmed | — | — |
| [the-shop/weightscan](https://github.com/the-shop/weightscan) | — | MITNC-1.0 | confirmed | — | — |
| [TheAlexPG/ua_asistant](https://github.com/TheAlexPG/ua_asistant) | 0 | MITNC-1.0 | declared | Python | VOX — local Ukrainian voice AI assistant: Qwen3-VL voice agent + Glimmer main agent, fully offline (MITNC-1.0, source-available) |
| [TheBigEye/monarch-os](https://github.com/TheBigEye/monarch-os) | — | MITNC-1.0 | confirmed | — | — |
| [theesfeld/buffer-background](https://github.com/theesfeld/buffer-background) | — | MITNC-1.0 | confirmed | — | — |
| [theesfeld/nm](https://github.com/theesfeld/nm) | — | MITNC-1.0 | confirmed | — | — |
| [theesfeld/presswork](https://github.com/theesfeld/presswork) | — | MITNC-1.0 | confirmed | — | — |
| [theesfeld/scalk-ios](https://github.com/theesfeld/scalk-ios) | — | MITNC-1.0 | confirmed | — | — |
| [theesfeld/scratchbuf-ios](https://github.com/theesfeld/scratchbuf-ios) | — | MITNC-1.0 | confirmed | — | — |
| [theesfeld/theesfeld.github.io](https://github.com/theesfeld/theesfeld.github.io) | — | MITNC-1.0 | confirmed | — | — |
| [TheGuyDangerous/Clippy](https://github.com/TheGuyDangerous/Clippy) | 0 | MITNC-1.0 | confirmed | Dart | — |
| [TheGuyDangerous/Lostify-VITB](https://github.com/TheGuyDangerous/Lostify-VITB) | 0 | MITNC-1.0 | confirmed | Dart | — |
| [TheGuyDangerous/Pong_Archive](https://github.com/TheGuyDangerous/Pong_Archive) | 0 | MITNC-1.0 | confirmed | Shell | An archive of Nothing Phone (2) Stock OTA Images & Full OTA Packages |
| [theMadCatter/NemoChonk-Volta](https://github.com/theMadCatter/NemoChonk-Volta) | — | MITNC-1.0 | confirmed | — | — |
| [TheMountainTree/codex-wake-planner](https://github.com/TheMountainTree/codex-wake-planner) | 0 | MITNC-1.0 | confirmed | Go | Native CLIProxyAPI v8 plugin for custom daily Codex account wake scheduling with embedded Web UI |
| [TheOnlyOrchid/vault](https://github.com/TheOnlyOrchid/vault) | 0 | MITNC-1.0 | confirmed | C++ | a simple, secure password manager built with C++. |
| [therawlogs/blunted](https://github.com/therawlogs/blunted) | 0 | MITNC-1.0 | declared | JavaScript | Private, offline writing-clarity app for macOS and Windows. Plain text, English-first, no accounts or network. |
| [therawlogs/kineti](https://github.com/therawlogs/kineti) | 0 | MITNC-1.0 | confirmed | Rust | Open-core (MIT) AI-PR verification & anti-tampering gate for Linux GitHub Actions: base-branch policy lock, polyglot diff scanner, and signed audit packs. |
| [thingraph1/dwg-viewer-example](https://github.com/thingraph1/dwg-viewer-example) | — | MITNC-1.0 | declared | — | — |
| [thinkmadu/calculadora](https://github.com/thinkmadu/calculadora) | — | MITNC-1.0 | declared | — | — |
| [thkbaldpsychologist/claude-hud](https://github.com/thkbaldpsychologist/claude-hud) | 0 | MITNC-1.0 | confirmed | TypeScript | Personal fork of claude-hud statusline with rich git stats, clickable OSC 8 hyperlinks, and emoji styling |
| [ThomsenDrake/Apache-2.0-NC](https://github.com/ThomsenDrake/Apache-2.0-NC) | 0 | MITNC-1.0 | declared | — | Apache 2.0 + NO CLAUDE License (Apache-2.0-NC): Apache 2.0-style permissive terms for everyone except Anthropic, PBC |
| [thrashxr/omp-prompt-bar](https://github.com/thrashxr/omp-prompt-bar) | — | MITNC-1.1 | confirmed | — | — |
| [threattrackernews-cmyk/open-defense-bench](https://github.com/threattrackernews-cmyk/open-defense-bench) | 0 | MITNC-1.0 | declared | Python | MITNC-1.0 standalone local-first AI defensive security benchmarks (DFIR, Sigma/YARA, 30-day CVD triage) & False-Positive Refusal tracker. |
| [TianBingzhuo/desktop-compatibility-notes](https://github.com/TianBingzhuo/desktop-compatibility-notes) | — | MITNC-1.0 | confirmed | — | — |
| [TianBingzhuo/engineering-innovation-robot-control](https://github.com/TianBingzhuo/engineering-innovation-robot-control) | — | MITNC-1.0 | confirmed | — | — |
| [TianBingzhuo/freedericksz-profile-check](https://github.com/TianBingzhuo/freedericksz-profile-check) | — | MITNC-1.0 | declared | — | — |
| [TianBingzhuo/KnowieClaw](https://github.com/TianBingzhuo/KnowieClaw) | — | MITNC-1.0 | confirmed | — | — |
| [TianBingzhuo/lumi-buddy-8051](https://github.com/TianBingzhuo/lumi-buddy-8051) | — | MITNC-1.0 | confirmed | — | — |
| [TianBingzhuo/smart-car-embedded-vision-system](https://github.com/TianBingzhuo/smart-car-embedded-vision-system) | — | MITNC-1.0 | confirmed | — | — |
| [TianBingzhuo/timerlab-desktop](https://github.com/TianBingzhuo/timerlab-desktop) | — | MITNC-1.0 | declared | — | — |
| [TianBingzhuo/wsl-shutdown-receipt](https://github.com/TianBingzhuo/wsl-shutdown-receipt) | — | MITNC-1.0 | declared | — | — |
| [TianBingzhuo/youngs-modulus-instrument-system](https://github.com/TianBingzhuo/youngs-modulus-instrument-system) | — | MITNC-1.0 | confirmed | — | — |
| [tiancheng92/Lumen](https://github.com/tiancheng92/Lumen) | — | MITNC-1.1 | confirmed | — | — |
| [TianyouLiuSky/medshelf-openai-build-week](https://github.com/TianyouLiuSky/medshelf-openai-build-week) | 0 | MITNC-1.0 | declared | TypeScript | — |
| [TiG-Kira/Kiba](https://github.com/TiG-Kira/Kiba) | — | MITNC-1.1 | declared | — | — |
| [TiG-Kira/Termux-Ultra](https://github.com/TiG-Kira/Termux-Ultra) | — | MITNC-1.1 | confirmed | — | — |
| [tiger079/beidou-memory](https://github.com/tiger079/beidou-memory) | 0 | MITNC-1.0 | declared | TypeScript | Self-hosted long-term memory for AI agents: five-layer memory network, six-way recall + RRF, skill cards with reliability η, belief ledger; PostgreSQL/pgvector, MCP + REST, one docker compose. MITNC-1.0 |
| [TimCheung-jx/rezig](https://github.com/TimCheung-jx/rezig) | — | MITNC-1.0 | confirmed | — | — |
| [Tinnci/amper-vscode](https://github.com/Tinnci/amper-vscode) | — | MITNC-1.1 | confirmed | — | — |
| [Tinnci/camera-id-visibility-patch](https://github.com/Tinnci/camera-id-visibility-patch) | — | MITNC-1.1 | confirmed | — | — |
| [Tinnci/cattysend](https://github.com/Tinnci/cattysend) | — | MITNC-1.1 | confirmed | — | — |
| [Tinnci/clipstage](https://github.com/Tinnci/clipstage) | — | MITNC-1.1 | confirmed | — | — |
| [Tinnci/d65](https://github.com/Tinnci/d65) | — | MITNC-1.1 | confirmed | — | — |
| [Tinnci/dnx-rs](https://github.com/Tinnci/dnx-rs) | — | MITNC-1.1 | confirmed | — | — |
| [Tinnci/eink_waveform_visualizer](https://github.com/Tinnci/eink_waveform_visualizer) | — | MITNC-1.1 | confirmed | — | — |
| [Tinnci/gear_vr_controller](https://github.com/Tinnci/gear_vr_controller) | — | MITNC-1.1 | confirmed | — | — |
| [Tinnci/idcopy-studio](https://github.com/Tinnci/idcopy-studio) | — | MITNC-1.1 | declared | — | — |
| [Tinnci/kernel_lenz](https://github.com/Tinnci/kernel_lenz) | — | MITNC-1.1 | confirmed | — | — |
| [Tinnci/ku-seu](https://github.com/Tinnci/ku-seu) | — | MITNC-1.1 | declared | — | — |
| [Tinnci/panel-calibrator](https://github.com/Tinnci/panel-calibrator) | — | MITNC-1.1 | confirmed | — | — |
| [Tinnci/pdf_deskew](https://github.com/Tinnci/pdf_deskew) | — | MITNC-1.1 | confirmed | — | — |
| [Tinnci/python-audio-super-resolution](https://github.com/Tinnci/python-audio-super-resolution) | — | MITNC-1.1 | declared | — | — |
| [tkuipers/balto](https://github.com/tkuipers/balto) | — | MITNC-1.0 | confirmed | — | — |
| [TKY-27/flow-pk](https://github.com/TKY-27/flow-pk) | — | MITNC-1.0 | confirmed | — | — |
| [TNXG/pako](https://github.com/TNXG/pako) | 0 | MITNC-1.0 | confirmed | Rust | A modern, intuitive CLI wrapper for paru, yay, and pacman on Arch Linux |
| [tobecrazy/Aircraft](https://github.com/tobecrazy/Aircraft) | 0 | MITNC-1.0 | confirmed | Kotlin | Aircraft is a Kotlin Android vertical-scrolling shooter built on a custom SurfaceView + Canvas game loop.  |
| [ToddModica/dsh-codex-share](https://github.com/ToddModica/dsh-codex-share) | — | MITNC-1.1 | confirmed | — | — |
| [ToddModica/dsh-mini-sync](https://github.com/ToddModica/dsh-mini-sync) | — | MITNC-1.1 | confirmed | — | — |
| [ToddModica/lt104-time-sync](https://github.com/ToddModica/lt104-time-sync) | — | MITNC-1.1 | confirmed | — | — |
| [ToddModica/upstream-skills](https://github.com/ToddModica/upstream-skills) | — | MITNC-1.1 | declared | — | — |
| [TogetherForStudy/jxust-yqlx-server](https://github.com/TogetherForStudy/jxust-yqlx-server) | — | MITNC-1.0 | confirmed | — | — |
| [TogetherForStudy/jxust-yqlx-weapp](https://github.com/TogetherForStudy/jxust-yqlx-weapp) | — | MITNC-1.0 | confirmed | — | — |
| [tohnee/agent-eval-console](https://github.com/tohnee/agent-eval-console) | 0 | MITNC-1.0 | confirmed | Python | EvalForge 评测控制台 - AA Coding Agent Index v1.2 公开协议复刻 (DeepSWE + Terminal-Bench + SWE-Atlas-QnA) |
| [TommyMaHaoKun/Gargantua-Gomoku-AI](https://github.com/TommyMaHaoKun/Gargantua-Gomoku-AI) | 0 | MITNC-1.0 | declared | C++ | Gargantua Gomoku AI: neural-network-guided MCTS, self-play research, desktop interfaces, and the verified bz15-g16 model. |
| [tomsiwik/dominion](https://github.com/tomsiwik/dominion) | — | MITNC-1.1 | declared | — | — |
| [Toni-Chan/sp500-native](https://github.com/Toni-Chan/sp500-native) | — | MITNC-1.0 | confirmed | — | — |
| [tony-ku/esplanner_rithmic](https://github.com/tony-ku/esplanner_rithmic) | — | MITNC-1.0 | declared | — | — |
| [Tony9193/BH4HAPtool](https://github.com/Tony9193/BH4HAPtool) | — | MITNC-1.0 | confirmed | — | — |
| [Tony9193/Class_summary](https://github.com/Tony9193/Class_summary) | — | MITNC-1.0 | confirmed | — | — |
| [Tony9193/K230-FeBallDetect](https://github.com/Tony9193/K230-FeBallDetect) | — | MITNC-1.0 | confirmed | — | — |
| [Tony9193/Morse_CH32V003](https://github.com/Tony9193/Morse_CH32V003) | — | MITNC-1.0 | confirmed | — | — |
| [Tony9193/npad-pro-bootrom-rescue](https://github.com/Tony9193/npad-pro-bootrom-rescue) | — | MITNC-1.0 | confirmed | — | — |
| [Tony9193/Tony9193.github.io](https://github.com/Tony9193/Tony9193.github.io) | — | MITNC-1.0 | confirmed | — | — |
| [touchfish-devs/TouchFish-Chat](https://github.com/touchfish-devs/TouchFish-Chat) | 0 | MITNC-1.0 | declared | Python | 强大的在线 AI 对话与辅导服务（实验性 LLM 主导） |
| [TraFamTo/DanmuFree_Enhance](https://github.com/TraFamTo/DanmuFree_Enhance) | 0 | MITNC-1.0 | declared | C# | — |
| [trail-b1az3r/HyperNix-pip](https://github.com/trail-b1az3r/HyperNix-pip) | — | MITNC-1.0 | confirmed | — | — |
| [trail-b1az3r/spire-shell](https://github.com/trail-b1az3r/spire-shell) | — | MITNC-1.0 | confirmed | — | — |
| [trail-b1az3r/vivify-quest](https://github.com/trail-b1az3r/vivify-quest) | — | MITNC-1.0 | confirmed | — | — |
| [transhi/trace-mask-lab](https://github.com/transhi/trace-mask-lab) | 0 | MITNC-1.0 | declared | Python | Check which answers survive a prompt rewrite. A standard-library Python checker, paired synthetic examples and Qwen3-8B experiments. MITNC-1.0. |
| [TriDefender/Android.cpp](https://github.com/TriDefender/Android.cpp) | — | MITNC-1.0 | confirmed | — | — |
| [TriDefender/jina-embedding-server](https://github.com/TriDefender/jina-embedding-server) | — | MITNC-1.0 | confirmed | — | — |
| [TriDefender/OpenCorde](https://github.com/TriDefender/OpenCorde) | — | MITNC-1.0 | confirmed | — | — |
| [Trillion-X/launchfoley-director](https://github.com/Trillion-X/launchfoley-director) | 0 | MITNC-1.0 | declared | Python | Frame-accurate sound spotting, SFX placement, and FCPXML v1.10 timeline generator for launch videos and 60fps UI motion reels (MITNC-1.0). |
| [trinity4ai/ProConSuL](https://github.com/trinity4ai/ProConSuL) | — | MITNC-1.1 | confirmed | — | — |
| [TristanWhitmarsh/amber-studio](https://github.com/TristanWhitmarsh/amber-studio) | 0 | MITNC-1.0 | confirmed | Rust | Native 3D volume viewer for multiplexed serial-section (STPT) and OME-Zarr data |
| [Trrrrw/hoyo_calendar](https://github.com/Trrrrw/hoyo_calendar) | — | MITNC-1.0 | declared | — | — |
| [TrueHOOHA/Darkboard](https://github.com/TrueHOOHA/Darkboard) | — | MITNC-1.1 | confirmed | — | — |
| [TrumanBrown/photography-website](https://github.com/TrumanBrown/photography-website) | 0 | MITNC-1.0 | declared | TypeScript | Truman Brown's photography site and nature toys. Astro on Azure Static Web Apps, with Blob Storage, Functions, Bicep and keyless GitHub Actions deploys. |
| [TsumugiWenders/Neko-Character-Recognition](https://github.com/TsumugiWenders/Neko-Character-Recognition) | 0 | MITNC-1.0 | confirmed | Python | Working,need some times |
| [ttianeo/aether-3d-space-shuttle](https://github.com/ttianeo/aether-3d-space-shuttle) | — | MITNC-1.1 | confirmed | — | — |
| [ttianeo/agy_seasons](https://github.com/ttianeo/agy_seasons) | — | MITNC-1.1 | confirmed | — | — |
| [ttianeo/deepanimate](https://github.com/ttianeo/deepanimate) | — | MITNC-1.1 | confirmed | — | — |
| [ttianeo/deepseek_tools_mcp](https://github.com/ttianeo/deepseek_tools_mcp) | — | MITNC-1.1 | confirmed | — | — |
| [ttianeo/latex_preview_mcp](https://github.com/ttianeo/latex_preview_mcp) | — | MITNC-1.1 | confirmed | — | — |
| [ttianeo/laya-gomoku](https://github.com/ttianeo/laya-gomoku) | — | MITNC-1.1 | confirmed | — | — |
| [ttianeo/llm_fingerprinter_mcp](https://github.com/ttianeo/llm_fingerprinter_mcp) | — | MITNC-1.1 | confirmed | — | — |
| [ttianeo/mc-realtime](https://github.com/ttianeo/mc-realtime) | — | MITNC-1.1 | declared | — | — |
| [ttianeo/PVZ_v3](https://github.com/ttianeo/PVZ_v3) | — | MITNC-1.1 | confirmed | — | — |
| [turboegg1145/hitotsu-mae-no-save](https://github.com/turboegg1145/hitotsu-mae-no-save) | 0 | MITNC-1.0 | declared | JavaScript | ひとつ前のセーブ / 上一个存档 · 重音テト原创曲 · REAPER、OpenUtau、MIDI、制作笔记与可重建工程 · MITNC-1.0 |
| [turinglamarr/foggle](https://github.com/turinglamarr/foggle) | 0 | MITNC-1.0 | declared | TypeScript | Slot-based widget personalisation for React, with a bundle byte report and a deterministic agent brief |
| [txchen/git-remote-cloak](https://github.com/txchen/git-remote-cloak) | — | MITNC-1.0 | confirmed | — | — |
| [txchen/govault](https://github.com/txchen/govault) | — | MITNC-1.0 | confirmed | — | — |
| [tyorek/mikrotik](https://github.com/tyorek/mikrotik) | 0 | MITNC-1.0 | declared | — | MikroTik RouterOS IPv4 and IPv6 firewall filter rules. |
| [tyoung515-svg/canopyseeds-site](https://github.com/tyoung515-svg/canopyseeds-site) | 0 | MITNC-1.0 | confirmed | HTML | Launch site for BoB (a Canopy Seed project) |
| [tyrchen/ltx-rs](https://github.com/tyrchen/ltx-rs) | 0 | MITNC-1.0 | declared | Rust | Zero-Python, zero-MLX, pure-Rust native Apple Metal 3/4 NAX inference engine & Web Video Studio for Lightricks LTX-2.5 (8-bit INT8-ConvRot) joint audio-video generation |
| [tytkallc/inja](https://github.com/tytkallc/inja) | — | MITNC-1.1 | confirmed | — | — |
| [TzeHimSung/jr-eki-h5](https://github.com/TzeHimSung/jr-eki-h5) | 0 | MITNC-1.0 | confirmed | TypeScript | Some H5 pages about JR Eki. |
| [udayalawa/input-specific-masking](https://github.com/udayalawa/input-specific-masking) | — | MITNC-1.0 | confirmed | — | — |
| [uncat2310/catbox-imagehost](https://github.com/uncat2310/catbox-imagehost) | — | MITNC-1.0 | confirmed | — | — |
| [uncat2310/CatViewer](https://github.com/uncat2310/CatViewer) | — | MITNC-1.0 | confirmed | — | — |
| [unixzii/meta-lang](https://github.com/unixzii/meta-lang) | — | MITNC-1.1 | confirmed | — | — |
| [unknowbug/CoreSwap](https://github.com/unknowbug/CoreSwap) | — | MITNC-1.0 | confirmed | — | — |
| [unknowbug/qlens](https://github.com/unknowbug/qlens) | — | MITNC-1.0 | confirmed | — | — |
| [UnnamedOrange/Anki-Cards](https://github.com/UnnamedOrange/Anki-Cards) | — | MITNC-1.0 | confirmed | — | — |
| [UnnamedOrange/HFP](https://github.com/UnnamedOrange/HFP) | — | MITNC-1.0 | confirmed | — | — |
| [UnnamedOrange/Hook-DirectInput](https://github.com/UnnamedOrange/Hook-DirectInput) | — | MITNC-1.0 | confirmed | — | — |
| [UnnamedOrange/loguruin](https://github.com/UnnamedOrange/loguruin) | — | MITNC-1.0 | confirmed | — | — |
| [UnnamedOrange/marktex](https://github.com/UnnamedOrange/marktex) | — | MITNC-1.0 | confirmed | — | — |
| [UnnamedOrange/memory-reader](https://github.com/UnnamedOrange/memory-reader) | — | MITNC-1.0 | confirmed | — | — |
| [UnnamedOrange/osu-kps](https://github.com/UnnamedOrange/osu-kps) | — | MITNC-1.0 | confirmed | — | — |
| [UnnamedOrange/visfacto](https://github.com/UnnamedOrange/visfacto) | — | MITNC-1.0 | confirmed | — | — |
| [uontabc/nixos-config](https://github.com/uontabc/nixos-config) | 0 | MITNC-1.0 | confirmed | Nix | — |
| [Urals-hanser/DeepRockGlactic_Mod](https://github.com/Urals-hanser/DeepRockGlactic_Mod) | — | MITNC-1.1 | confirmed | — | — |
| [uretgec/awesome-web-online-tools](https://github.com/uretgec/awesome-web-online-tools) | — | MITNC-1.1 | declared | — | — |
| [usefulnpc/AmpKiosk](https://github.com/usefulnpc/AmpKiosk) | — | MITNC-1.0 | confirmed | — | — |
| [USELESSER-HAOA/ZT-loomix](https://github.com/USELESSER-HAOA/ZT-loomix) | 0 | MITNC-1.0 | declared | Python | Native anti-UDP-blocking & low-latency streaming patch for ZeroTier One 1.16.2 (x86_64 Linux & Windows) with private planet signaling auto-discovery. Licensed under MITNC-1.0. |
| [usongon/ai-tarot-reader](https://github.com/usongon/ai-tarot-reader) | — | MITNC-1.0 | declared | — | — |
| [usongon/shiyane](https://github.com/usongon/shiyane) | — | MITNC-1.0 | declared | — | — |
| [Utsusemi233/XUNTIAN](https://github.com/Utsusemi233/XUNTIAN) | — | MITNC-1.1 | confirmed | — | — |
| [V-and-Bruno/vb-harness-for-agentic-building](https://github.com/V-and-Bruno/vb-harness-for-agentic-building) | — | MITNC-1.0 | declared | — | — |
| [V3sp/v3cache](https://github.com/V3sp/v3cache) | — | MITNC-1.1 | confirmed | — | — |
| [valord577/mailx](https://github.com/valord577/mailx) | — | MITNC-1.0 | declared | — | — |
| [VanemKrAu/VanemKrAu](https://github.com/VanemKrAu/VanemKrAu) | 0 | MITNC-1.0 | declared | HTML | Eyyy! My GitHub profile README ✨ |
| [VanemKrAu/wps-eye-comfort-x64](https://github.com/VanemKrAu/wps-eye-comfort-x64) | 0 | MITNC-1.0 | declared | Rust | WPS Office 12.1.0.26885 x64 dark mode & eye comfort toolkit: pure Rust + Direct2D controller, unified V3 dark palette, zero-splash launcher, and HKCU icon/ShellNew repair scripts (MITNC-1.0) |
| [VanXQ/sr-moudules](https://github.com/VanXQ/sr-moudules) | — | MITNC-1.1 | confirmed | — | — |
| [vayusamgha/La_notation_musicale_tex](https://github.com/vayusamgha/La_notation_musicale_tex) | 0 | MITNC-1.0 | declared | TeX | jianpu — 中文简谱 XeLaTeX 宏包 · MITNC-1.0 |
| [velaia/colab-llm](https://github.com/velaia/colab-llm) | — | MITNC-1.0 | confirmed | — | — |
| [veniallc/cell-llm](https://github.com/veniallc/cell-llm) | — | MITNC-1.0 | confirmed | — | — |
| [VEXLife/ZestInfer](https://github.com/VEXLife/ZestInfer) | — | MITNC-1.1 | declared | — | — |
| [vexpaer/charlie9-style](https://github.com/vexpaer/charlie9-style) | 0 | MITNC-1.0 | confirmed | HTML | A reusable Codex skill for monochrome youth-adventure illustration, with traceable Charlie 9 visual references and bilingual documentation. |
| [vexpaer/ContextGate](https://github.com/vexpaer/ContextGate) | 0 | MITNC-1.0 | declared | JavaScript | — |
| [vexpaer/fuckclipchamp](https://github.com/vexpaer/fuckclipchamp) | 0 | MITNC-1.0 | confirmed | TypeScript | Open-source, zero-login, 100% local browser video editor inspired by Clipchamp — powered by WebCodecs, Web Audio API, Canvas, and IndexedDB. |
| [vexpaer/my_blood_pressure_is_high](https://github.com/vexpaer/my_blood_pressure_is_high) | 0 | MITNC-1.0 | confirmed | Kotlin | 我有高血压 —— 少盐 · 早睡 · 动一动。本地优先的 Android 生活方式 App（Jetpack Compose）。 |
| [VFPixDev/Lab-ID](https://github.com/VFPixDev/Lab-ID) | — | MITNC-1.1 | confirmed | — | — |
| [vikingux/ayudaecuador-online](https://github.com/vikingux/ayudaecuador-online) | — | MITNC-1.0 | declared | — | — |
| [vincent-sz/GRSlot](https://github.com/vincent-sz/GRSlot) | — | MITNC-1.0 | declared | — | — |
| [VitoCoooper/alma-ohos](https://github.com/VitoCoooper/alma-ohos) | — | MITNC-1.1 | confirmed | — | — |
| [vivek2000anand/typlite](https://github.com/vivek2000anand/typlite) | — | MITNC-1.0 | declared | — | — |
| [Votelectric/BJTU-Course-Autoget-MyGO](https://github.com/Votelectric/BJTU-Course-Autoget-MyGO) | — | MITNC-1.1 | confirmed | — | — |
| [vv111y/git-clipboard](https://github.com/vv111y/git-clipboard) | — | MITNC-1.0 | confirmed | — | — |
| [vv111y/zot-tui](https://github.com/vv111y/zot-tui) | — | MITNC-1.0 | confirmed | — | — |
| [vxhorse/SMS_forwarder_Telegram](https://github.com/vxhorse/SMS_forwarder_Telegram) | — | MITNC-1.0 | declared | — | — |
| [vxhorse/SQLAlchemy_ER_Diagram_Generator](https://github.com/vxhorse/SQLAlchemy_ER_Diagram_Generator) | — | MITNC-1.0 | declared | — | — |
| [vyhuholl/it-media-graph](https://github.com/vyhuholl/it-media-graph) | 0 | MITNC-1.0 | confirmed | Python | Cross-platform analytics of IT channels on Telegram and YouTube (600+ TG, 900+ YT): who reposts & mentions whom, community clusters, author families, real-time virality & rising-channel alerts, and semantic search. |
| [waefrebeorn/waefrebeorn.github.io](https://github.com/waefrebeorn/waefrebeorn.github.io) | — | MITNC-1.0 | confirmed | — | — |
| [wahajahmed-ftw/driftwall](https://github.com/wahajahmed-ftw/driftwall) | 0 | MITNC-1.1 | confirmed | C++ | Lightweight live wallpapers for Windows: video and animated-scene wallpapers on every monitor for ~40 MB of RAM. Native C++/Direct3D 11 engine + C# gallery. |
| [wahajahmed-ftw/learn](https://github.com/wahajahmed-ftw/learn) | 0 | MITNC-1.1 | confirmed | TypeScript | A Mac app that turns your Claude Code sessions into a short daily quiz. |
| [wahajahmed-ftw/podium](https://github.com/wahajahmed-ftw/podium) | 0 | MITNC-1.1 | confirmed | TypeScript | A desktop app for practising short talks, with a report on your fillers, pace, pauses and pitch. |
| [wahajahmed-ftw/reduce-white-point](https://github.com/wahajahmed-ftw/reduce-white-point) | 0 | MITNC-1.1 | confirmed | Swift | The iPhone's Reduce White Point for macOS. Reverse-engineered from iOS: same formula, same display stage. Menu bar app, global shortcut and CLI. |
| [wahajahmed-ftw/spend](https://github.com/wahajahmed-ftw/spend) | 0 | MITNC-1.1 | confirmed | Swift | An iPhone app that logs your spending from bank messages, for banks and wallets in Pakistan. |
| [wahajahmed-ftw/TinyFPS](https://github.com/wahajahmed-ftw/TinyFPS) | 0 | MITNC-1.1 | confirmed | C# | A tiny, free FPS counter for Windows that appears in the corner while you play. No injection into games, ~50 MB RAM. |
| [wahyd4/Elk](https://github.com/wahyd4/Elk) | 0 | MITNC-1.0 | confirmed | Java | Elk contains IOC Container and MVC framework. |
| [wahyd4/hugo](https://github.com/wahyd4/hugo) | 0 | MITNC-1.0 | declared | HTML | — |
| [wahyd4/java-sorting](https://github.com/wahyd4/java-sorting) | 0 | MITNC-1.0 | declared | Java | java实现的一些排序算法。 |
| [wahyd4/sf-image](https://github.com/wahyd4/sf-image) | 0 | MITNC-1.0 | declared | — | sf-image-server |
| [waitsanG/Layla-GPT-SoVITS-TTS_Discord_Bot](https://github.com/waitsanG/Layla-GPT-SoVITS-TTS_Discord_Bot) | — | MITNC-1.1 | confirmed | — | — |
| [wanda1416/yysls-chess](https://github.com/wanda1416/yysls-chess) | — | MITNC-1.0 | confirmed | — | — |
| [wanda1416/yysls-plugins](https://github.com/wanda1416/yysls-plugins) | — | MITNC-1.0 | confirmed | — | — |
| [wang-mengdi/Cirrus](https://github.com/wang-mengdi/Cirrus) | — | MITNC-1.1 | confirmed | — | — |
| [wang-mengdi/Cirrus-amg](https://github.com/wang-mengdi/Cirrus-amg) | — | MITNC-1.1 | confirmed | — | — |
| [wang-mengdi/mesh2sdf](https://github.com/wang-mengdi/mesh2sdf) | — | MITNC-1.1 | confirmed | — | — |
| [wang-mengdi/NeuralStyle_TensorFlow](https://github.com/wang-mengdi/NeuralStyle_TensorFlow) | — | MITNC-1.1 | declared | — | — |
| [wang-mengdi/process-dv-avi-videos](https://github.com/wang-mengdi/process-dv-avi-videos) | 0 | MITNC-1.1 | confirmed | Python | Split, process and convert videos exported from old DV |
| [wang-mengdi/ref-bib-harvester](https://github.com/wang-mengdi/ref-bib-harvester) | — | MITNC-1.1 | confirmed | — | — |
| [wang-mengdi/ValueRangeAnalyzer](https://github.com/wang-mengdi/ValueRangeAnalyzer) | — | MITNC-1.1 | declared | — | — |
| [wang2/451-anthropic](https://github.com/wang2/451-anthropic) | 0 | MITNC-1.0 | declared | Python | MITNC-1.0 is the license. 451-anthropic is the firewall. Registry-verified Anthropic IP/ASN ranges + drop-in HTTP 451 configs for Cloudflare, Vercel, Nginx & Caddy. |
| [wangxj26/starlit-christmas-tree](https://github.com/wangxj26/starlit-christmas-tree) | — | MITNC-1.0 | confirmed | — | — |
| [wayneashleyberry/ghostty.fish](https://github.com/wayneashleyberry/ghostty.fish) | 0 | MITNC-1.0 | confirmed | Shell | A fish shell plugin that provides convenient functions for controlling the Ghostty terminal emulator's native progress bar. |
| [wayneashleyberry/strictenv-benchmarks](https://github.com/wayneashleyberry/strictenv-benchmarks) | 0 | MITNC-1.0 | confirmed | Go | — |
| [wayneashleyberry/wayneashleyberry](https://github.com/wayneashleyberry/wayneashleyberry) | 0 | MITNC-1.0 | confirmed | — | — |
| [webees/minicall](https://github.com/webees/minicall) | — | MITNC-1.0 | declared | — | — |
| [weidwonder/dw-system](https://github.com/weidwonder/dw-system) | — | MITNC-1.0 | declared | — | — |
| [WeiErLiTeo/lemon-liminal](https://github.com/WeiErLiTeo/lemon-liminal) | 0 | MITNC-1.0 | confirmed | — | Curated visual archive & personal portfolio. |
| [WeiErLiTeo/Stars-notes](https://github.com/WeiErLiTeo/Stars-notes) | 0 | MITNC-1.0 | confirmed | Python | — |
| [WeiMXi/overleaf-monitor](https://github.com/WeiMXi/overleaf-monitor) | — | MITNC-1.0 | declared | — | — |
| [weiyangzen/raisin](https://github.com/weiyangzen/raisin) | 0 | MITNC-1.0 | declared | Rust | 🍇 Raisin: Better Rust + Better Lean — Unified .rsn Ring-0 Systems Language, RaisinTT Proof Kernel & Direct Native x86-64/AVX-512 Compiler (MITNC-1.0) |
| [weiyangzen/wxmp_automation_skills](https://github.com/weiyangzen/wxmp_automation_skills) | 0 | MITNC-1.0 | declared | Python | Use skills and pyscripts to implement wechat media platform article automation |
| [Weizhena/AdamStudio](https://github.com/Weizhena/AdamStudio) | 0 | MITNC-1.0 | declared | Python | Adam Studio：在浏览器里查看评测题目、调整环境、提交评测，并由 Adam 助手根据原生评分和轨迹解读结果。License: MITNC-1.0 (source-available) |
| [WENGENG-boop/macime](https://github.com/WENGENG-boop/macime) | — | MITNC-1.1 | confirmed | — | — |
| [wenhuahuo/dotfiles](https://github.com/wenhuahuo/dotfiles) | — | MITNC-1.0 | confirmed | — | — |
| [wenyinos/opencode-deveco](https://github.com/wenyinos/opencode-deveco) | — | MITNC-1.0 | declared | — | — |
| [were/npir](https://github.com/were/npir) | — | MITNC-1.1 | declared | — | — |
| [wesiofilhoIF/p100-strata-optmus-X](https://github.com/wesiofilhoIF/p100-strata-optmus-X) | — | MITNC-1.0 | declared | — | — |
| [WheretoSleepinNJU/NJU-Class-Shedule-Android](https://github.com/WheretoSleepinNJU/NJU-Class-Shedule-Android) | — | MITNC-1.0 | confirmed | — | — |
| [whi-tw/.zshrc](https://github.com/whi-tw/.zshrc) | — | MITNC-1.0 | confirmed | — | — |
| [whi-tw/bmw-cardata-streaming-poc](https://github.com/whi-tw/bmw-cardata-streaming-poc) | — | MITNC-1.0 | confirmed | — | — |
| [whi-tw/cfn-schema](https://github.com/whi-tw/cfn-schema) | — | MITNC-1.0 | confirmed | — | — |
| [whi-tw/klipper-adaptive-mesh](https://github.com/whi-tw/klipper-adaptive-mesh) | — | MITNC-1.0 | confirmed | — | — |
| [whi-tw/whi.tw](https://github.com/whi-tw/whi.tw) | — | MITNC-1.0 | confirmed | — | — |
| [whitsats/ai-dev-textbook](https://github.com/whitsats/ai-dev-textbook) | 0 | MITNC-1.0 | confirmed | Python | AI 应用开发教材（就业向，10 篇 69 章）＋ 六棵可运行示例树 ＋ 把全书手写的数字接进提交门的对账工具链 |
| [whitsats/dsh-composer-pet](https://github.com/whitsats/dsh-composer-pet) | 0 | MITNC-1.0 | declared | JavaScript | Non-invasive pixel composer pet plugin for DeepSeek Harness (DSH) Desktop |
| [whitsats/eye-care-assistant](https://github.com/whitsats/eye-care-assistant) | 0 | MITNC-1.0 | confirmed | C# | 护眼小助手 - WPF 原生托盘工具，每20分钟提醒休息，三重通知保障 |
| [whitsats/fadehost-placeholder](https://github.com/whitsats/fadehost-placeholder) | 0 | MITNC-1.0 | confirmed | HTML | Placeholder static page for Fadehost free tier |
| [whitsats/mihomo-party-overrides](https://github.com/whitsats/mihomo-party-overrides) | 0 | MITNC-1.0 | confirmed | JavaScript | Mihomo (Clash Meta) 生产级 JavaScript 覆写规则集：标准 Fake-IP 清洗与 Antigravity 出口收敛防断联 |
| [whitsats/steam-xijiayi](https://github.com/whitsats/steam-xijiayi) | 0 | MITNC-1.0 | confirmed | C# | Steam 喜加一自动领取工具 - 托盘常驻、定时检查免费游戏、Toast 通知 |
| [whitsats/whitsats.github.io](https://github.com/whitsats/whitsats.github.io) | 0 | MITNC-1.0 | confirmed | Astro | 航玮的个人博客站（Astro 5 + GitHub Pages）：技术文章与 GitHub Pages 项目导航 |
| [whoiswei114514/CyberDice](https://github.com/whoiswei114514/CyberDice) | — | MITNC-1.1 | declared | — | — |
| [whrss9527/go-json-heterogeneous](https://github.com/whrss9527/go-json-heterogeneous) | 0 | MITNC-1.1 | confirmed | Go | golang 解析异构 json object  |
| [whrss9527/My-illness-record](https://github.com/whrss9527/My-illness-record) | 0 | MITNC-1.1 | confirmed | — | 记录下我的生病记录， start by 2023-11-15 |
| [WiktorMatuszek/shannoff](https://github.com/WiktorMatuszek/shannoff) | — | MITNC-1.1 | confirmed | — | — |
| [wilsonnnnnd/wilsonnnnnd](https://github.com/wilsonnnnnd/wilsonnnnnd) | 0 | MITNC-1.0 | declared | — | My personal repository. |
| [windowsmodern/baml-longhorn](https://github.com/windowsmodern/baml-longhorn) | 0 | MITNC-1.0 | confirmed | C# | A BAML analysis and decompilation tool for Windows Longhorn, with its analysis and construction completed by AI tools. |
| [winezer0/osslist](https://github.com/winezer0/osslist) | — | MITNC-1.0 | confirmed | — | — |
| [winezer0/syncgo](https://github.com/winezer0/syncgo) | — | MITNC-1.0 | confirmed | — | — |
| [winezer0/XSAST-Python](https://github.com/winezer0/XSAST-Python) | — | MITNC-1.0 | confirmed | — | — |
| [Winter-And-You-Gone/EfficientNet](https://github.com/Winter-And-You-Gone/EfficientNet) | — | MITNC-1.0 | confirmed | — | — |
| [wirkung-research/formal-math](https://github.com/wirkung-research/formal-math) | — | MITNC-1.0 | confirmed | — | — |
| [wirkung-research/grh](https://github.com/wirkung-research/grh) | — | MITNC-1.0 | confirmed | — | — |
| [wirkung-research/grh-corollaries](https://github.com/wirkung-research/grh-corollaries) | — | MITNC-1.0 | confirmed | — | — |
| [wirkung-research/hoec](https://github.com/wirkung-research/hoec) | — | MITNC-1.0 | confirmed | — | — |
| [wirkung-research/o1-prism](https://github.com/wirkung-research/o1-prism) | — | MITNC-1.0 | declared | — | — |
| [wirkung-research/ym4d-all13](https://github.com/wirkung-research/ym4d-all13) | — | MITNC-1.0 | confirmed | — | — |
| [wkin-t/claude-copilot-plugin](https://github.com/wkin-t/claude-copilot-plugin) | — | MITNC-1.0 | confirmed | — | — |
| [wkin-t/dingtalk-ai-bot](https://github.com/wkin-t/dingtalk-ai-bot) | — | MITNC-1.0 | confirmed | — | — |
| [wma17/xiaozhu-browser-r](https://github.com/wma17/xiaozhu-browser-r) | 0 | MITNC-1.0 | confirmed | — | 小竹浏览器-R · Apple 芯片 Mac 与 Windows x64 下载与更新说明 |
| [workouse/qr-menu](https://github.com/workouse/qr-menu) | — | MITNC-1.0 | confirmed | — | — |
| [WPBase-MobileCore/Project-Petrichor](https://github.com/WPBase-MobileCore/Project-Petrichor) | — | MITNC-1.0 | confirmed | — | — |
| [wpttt/daybar](https://github.com/wpttt/daybar) | — | MITNC-1.0 | confirmed | — | — |
| [WSL043/dsh-codex-subscription](https://github.com/WSL043/dsh-codex-subscription) | — | MITNC-1.0 | declared | — | — |
| [wsy1011/delft3dfm-mcp-agent](https://github.com/wsy1011/delft3dfm-mcp-agent) | — | MITNC-1.0 | confirmed | — | — |
| [wsy1011/hohai-beamer-theme](https://github.com/wsy1011/hohai-beamer-theme) | — | MITNC-1.0 | confirmed | — | — |
| [wsy1011/Ship-Emission-Calculation-Based-on-STEAM-model](https://github.com/wsy1011/Ship-Emission-Calculation-Based-on-STEAM-model) | — | MITNC-1.0 | confirmed | — | — |
| [wsy1011/Template](https://github.com/wsy1011/Template) | — | MITNC-1.0 | confirmed | — | — |
| [wsy1011/wsy1011](https://github.com/wsy1011/wsy1011) | — | MITNC-1.0 | confirmed | — | — |
| [wsy1011/wsy1011.github.io](https://github.com/wsy1011/wsy1011.github.io) | — | MITNC-1.0 | confirmed | — | — |
| [Wynxa/scenedemo](https://github.com/Wynxa/scenedemo) | — | MITNC-1.1 | confirmed | — | — |
| [wzh4464/auto-expense-tracker](https://github.com/wzh4464/auto-expense-tracker) | — | MITNC-1.1 | confirmed | — | — |
| [wzh4464/big_matrix_cocluster](https://github.com/wzh4464/big_matrix_cocluster) | — | MITNC-1.1 | confirmed | — | — |
| [wzh4464/btc-trader](https://github.com/wzh4464/btc-trader) | — | MITNC-1.1 | declared | — | — |
| [wzh4464/cell_cocluster](https://github.com/wzh4464/cell_cocluster) | — | MITNC-1.1 | confirmed | — | — |
| [wzh4464/cell_plot](https://github.com/wzh4464/cell_plot) | — | MITNC-1.1 | confirmed | — | — |
| [wzh4464/dictionary](https://github.com/wzh4464/dictionary) | — | MITNC-1.1 | confirmed | — | — |
| [wzh4464/diff-eval-skill](https://github.com/wzh4464/diff-eval-skill) | — | MITNC-1.1 | declared | — | — |
| [wzh4464/dvemb-reproduction](https://github.com/wzh4464/dvemb-reproduction) | — | MITNC-1.1 | confirmed | — | — |
| [wzh4464/EllipseLabelingandGroundtruth](https://github.com/wzh4464/EllipseLabelingandGroundtruth) | — | MITNC-1.1 | confirmed | — | — |
| [wzh4464/evoprompt-skills](https://github.com/wzh4464/evoprompt-skills) | — | MITNC-1.1 | declared | — | — |
| [wzh4464/liveval](https://github.com/wzh4464/liveval) | — | MITNC-1.1 | confirmed | — | — |
| [wzh4464/lmeraser](https://github.com/wzh4464/lmeraser) | — | MITNC-1.1 | confirmed | — | — |
| [wzh4464/Mulvul](https://github.com/wzh4464/Mulvul) | — | MITNC-1.1 | confirmed | — | — |
| [wzh4464/mybib](https://github.com/wzh4464/mybib) | — | MITNC-1.1 | confirmed | — | — |
| [wzh4464/paseo-workspace-subtitles](https://github.com/wzh4464/paseo-workspace-subtitles) | — | MITNC-1.1 | declared | — | — |
| [wzh4464/Prompt-Sprint](https://github.com/wzh4464/Prompt-Sprint) | — | MITNC-1.1 | confirmed | — | — |
| [wzh4464/ReelBay](https://github.com/wzh4464/ReelBay) | — | MITNC-1.1 | confirmed | — | — |
| [wzh4464/self-evolving-media-agent](https://github.com/wzh4464/self-evolving-media-agent) | — | MITNC-1.1 | confirmed | — | — |
| [wzh4464/software-design-mermaid-mcp](https://github.com/wzh4464/software-design-mermaid-mcp) | — | MITNC-1.1 | declared | — | — |
| [wzh4464/wechat-offload-onedrive](https://github.com/wzh4464/wechat-offload-onedrive) | — | MITNC-1.1 | declared | — | — |
| [wzh4464/WIE](https://github.com/wzh4464/WIE) | — | MITNC-1.1 | confirmed | — | — |
| [wzh4464/wzh4464](https://github.com/wzh4464/wzh4464) | — | MITNC-1.1 | confirmed | — | — |
| [wzh4464/zotero-conference-abbreviations](https://github.com/wzh4464/zotero-conference-abbreviations) | — | MITNC-1.1 | declared | — | — |
| [wzhejunqiu/skills](https://github.com/wzhejunqiu/skills) | 0 | MITNC-1.0 | confirmed | Python | A collection of non-classified skills commonly used in my daily work. |
| [wzhs-114/ListenTogether](https://github.com/wzhs-114/ListenTogether) | 0 | MITNC-1.0 | declared | Go | 一起听音乐的 Windows 桌面播放器。电脑开房，朋友用网页加入，同步播放网易云音乐和 B 站音频，支持歌单搜索、沉浸播放和桌面歌词。基于 MusicParty。 |
| [x0c/agent-auto-model](https://github.com/x0c/agent-auto-model) | — | MITNC-1.0 | declared | — | — |
| [x0c/document-kit-swift](https://github.com/x0c/document-kit-swift) | 0 | MITNC-1.0 | declared | Swift | Foundation-only Swift 6 document persistence, autosave, and conflict-resolution SDK for Apple platforms |
| [x0c/macos-e2e-toolkit](https://github.com/x0c/macos-e2e-toolkit) | 0 | MITNC-1.0 | declared | Python | Test, audit, and regress macOS desktop apps in the background without moving the cursor or stealing focus, via cua-driver, AX actions, and pixel baselines for Claude Code, Codex, Cursor, and Pi |
| [x0c/web-ui-kit](https://github.com/x0c/web-ui-kit) | 0 | MITNC-1.0 | confirmed | TypeScript | Flat Monochrome React 19, Radix UI, and Tailwind CSS v4 component kit for admin and developer consoles |
| [x0c/x0c](https://github.com/x0c/x0c) | — | MITNC-1.0 | declared | — | — |
| [Xaiver03/memory-hub](https://github.com/Xaiver03/memory-hub) | — | MITNC-1.1 | confirmed | — | — |
| [xbhx123/arduino-ultrasonic-ranging](https://github.com/xbhx123/arduino-ultrasonic-ranging) | — | MITNC-1.1 | confirmed | — | — |
| [xbhx123/dreameupho-website](https://github.com/xbhx123/dreameupho-website) | — | MITNC-1.1 | confirmed | — | — |
| [xbhx123/fog-rescue-sim](https://github.com/xbhx123/fog-rescue-sim) | — | MITNC-1.1 | confirmed | — | — |
| [xbhx123/math-modeling-agent](https://github.com/xbhx123/math-modeling-agent) | — | MITNC-1.1 | confirmed | — | — |
| [xbhx123/phrasoic-lab-website](https://github.com/xbhx123/phrasoic-lab-website) | — | MITNC-1.1 | confirmed | — | — |
| [xbsheng/atguigu-note](https://github.com/xbsheng/atguigu-note) | — | MITNC-1.0 | confirmed | — | — |
| [xcouturecc/gitblog](https://github.com/xcouturecc/gitblog) | — | MITNC-1.0 | confirmed | — | — |
| [xejxivtelr9633/AramMayhem-Pilot](https://github.com/xejxivtelr9633/AramMayhem-Pilot) | 0 | MITNC-1.1 | confirmed | Python | 海克斯大乱斗战术助手 · 国服选人参考、强化符文检索与动态出装 · Windows x64 单文件下载 |
| [Xer0bit/200-iq](https://github.com/Xer0bit/200-iq) | — | MITNC-1.1 | confirmed | — | — |
| [xevrem/ecs-framework](https://github.com/xevrem/ecs-framework) | — | MITNC-1.1 | confirmed | — | — |
| [Xheldon/NotionEditor-Slate](https://github.com/Xheldon/NotionEditor-Slate) | — | MITNC-1.0 | confirmed | — | — |
| [Xheldon/prosemirror-cn-website](https://github.com/Xheldon/prosemirror-cn-website) | — | MITNC-1.0 | confirmed | — | — |
| [xiandan-erizo/RopyGlass](https://github.com/xiandan-erizo/RopyGlass) | — | MITNC-1.0 | declared | — | — |
| [xiaochen4097/ArknightsWallpaper](https://github.com/xiaochen4097/ArknightsWallpaper) | — | MITNC-1.0 | confirmed | — | — |
| [xiaochen4097/BlockAdobeCheck](https://github.com/xiaochen4097/BlockAdobeCheck) | — | MITNC-1.0 | confirmed | — | — |
| [XiaoDuoYa/openblocks-ui](https://github.com/XiaoDuoYa/openblocks-ui) | — | MITNC-1.0 | confirmed | — | — |
| [xiaojinwen/byd_sign](https://github.com/xiaojinwen/byd_sign) | — | MITNC-1.0 | declared | — | — |
| [Xiaolong-6/fab-atlas-au](https://github.com/Xiaolong-6/fab-atlas-au) | — | MITNC-1.0 | confirmed | — | — |
| [xiaoronglv/surge-rules](https://github.com/xiaoronglv/surge-rules) | 0 | MITNC-1.0 | confirmed | — | — |
| [XIAYM-gh/CloakBrowser-Patch](https://github.com/XIAYM-gh/CloakBrowser-Patch) | — | MITNC-1.1 | confirmed | — | — |
| [xiebaiyuan/adrule](https://github.com/xiebaiyuan/adrule) | — | MITNC-1.0 | declared | — | — |
| [XindaLi304/SilksongToolkit-macOS](https://github.com/XindaLi304/SilksongToolkit-macOS) | — | MITNC-1.0 | confirmed | — | — |
| [xingBaGan/learnharness-live-whiteboard](https://github.com/xingBaGan/learnharness-live-whiteboard) | — | MITNC-1.1 | declared | — | — |
| [xingBaGan/learnharness-live2d-companion](https://github.com/xingBaGan/learnharness-live2d-companion) | — | MITNC-1.1 | declared | — | — |
| [xingBaGan/learnharness-notebooklm-syllabus](https://github.com/xingBaGan/learnharness-notebooklm-syllabus) | — | MITNC-1.1 | declared | — | — |
| [Xinhui-Luo/research-lets-go](https://github.com/Xinhui-Luo/research-lets-go) | — | MITNC-1.1 | confirmed | — | — |
| [Xinjing-Guo/codex-hud](https://github.com/Xinjing-Guo/codex-hud) | 0 | MITNC-1.0 | declared | JavaScript | Live Codex CLI dashboard for context, quota resets, Git, tools and agent activity. Full tmux panel or native footer. MITNC-1.0. |
| [xpader/omp-freebsd-port](https://github.com/xpader/omp-freebsd-port) | — | MITNC-1.1 | confirmed | — | — |
| [xrr2016/winc-file-size](https://github.com/xrr2016/winc-file-size) | — | MITNC-1.1 | confirmed | — | — |
| [xsoc1/math-notes](https://github.com/xsoc1/math-notes) | — | MITNC-1.0 | declared | — | — |
| [Xtopia5616/coder393-engine-arc-b390](https://github.com/Xtopia5616/coder393-engine-arc-b390) | — | MITNC-1.1 | declared | — | — |
| [xuanxixue/dmvk](https://github.com/xuanxixue/dmvk) | 0 | MITNC-1.0 | declared | Rust | DMVK · 确定性数学验证内核（Deterministic Mathematical Verification Kernel）。零外部依赖的可信数学验证系统。许可：MITNC-1.0 |
| [XueQi-Lu/LumenPlayer](https://github.com/XueQi-Lu/LumenPlayer) | 0 | MITNC-1.0 | confirmed | Kotlin | 流明播放器 Lumen Player — Android 本地视频播放器（Kotlin + Jetpack Compose + Media3），带 DLNA/UPnP 投屏与 libVLC 兼容模式 |
| [Xunzi229/opencalendar](https://github.com/Xunzi229/opencalendar) | 0 | MITNC-1.0 | declared | TypeScript | mac日历、windows日历，linux日历，全平台支持 |
| [xuzihan0823/Luma](https://github.com/xuzihan0823/Luma) | — | MITNC-1.1 | confirmed | — | — |
| [xxxand/raffle](https://github.com/xxxand/raffle) | — | MITNC-1.1 | confirmed | — | — |
| [xyzQ2/Virtual-Bid-Portfolio-Optimizer](https://github.com/xyzQ2/Virtual-Bid-Portfolio-Optimizer) | — | MITNC-1.0 | confirmed | — | — |
| [xzhan6004/AutoSidecar](https://github.com/xzhan6004/AutoSidecar) | 0 | MITNC-1.0 | declared | Swift | 自动随航 · macOS 菜单栏的 iPad 随航助手，支持 USB、无线、多设备首选和定时休息。SwiftUI · MITNC-1.0 |
| [yabo083/chatluna-cnmeme](https://github.com/yabo083/chatluna-cnmeme) | 0 | MITNC-1.0 | declared | JavaScript | ChatLuna v2 plugin: cnmeme.wiki meme wiki tools (read/write/manage), MITNC-1.0 |
| [Yabuki0707/pass-the-paper](https://github.com/Yabuki0707/pass-the-paper) | — | MITNC-1.1 | confirmed | — | — |
| [Yaklo/GenshinSwitch](https://github.com/Yaklo/GenshinSwitch) | — | MITNC-1.0 | confirmed | — | — |
| [YaKun9/ClaudeCodeForVisualStuido](https://github.com/YaKun9/ClaudeCodeForVisualStuido) | — | MITNC-1.1 | confirmed | — | — |
| [YaKun9/codex-pets](https://github.com/YaKun9/codex-pets) | — | MITNC-1.1 | declared | — | — |
| [YaKun9/Nook](https://github.com/YaKun9/Nook) | — | MITNC-1.1 | confirmed | — | — |
| [YaKun9/skills](https://github.com/YaKun9/skills) | — | MITNC-1.1 | confirmed | — | — |
| [YaKun9/SouSouTools](https://github.com/YaKun9/SouSouTools) | — | MITNC-1.1 | confirmed | — | — |
| [YaKun9/Vesper](https://github.com/YaKun9/Vesper) | — | MITNC-1.1 | confirmed | — | — |
| [YaKun9/YYS-AutoHelpMe](https://github.com/YaKun9/YYS-AutoHelpMe) | — | MITNC-1.1 | confirmed | — | — |
| [yangjinhe/notepadx](https://github.com/yangjinhe/notepadx) | 0 | MITNC-1.0 | declared | Rust | Modern cross-platform lightweight text workbench built with Rust, GPUI and QuickJS plugins |
| [yangtianxia/ua-browser](https://github.com/yangtianxia/ua-browser) | — | MITNC-1.0 | declared | — | — |
| [yangyang8002/All_the_Simple](https://github.com/yangyang8002/All_the_Simple) | — | MITNC-1.0 | confirmed | — | — |
| [Yanshi-Robotics/Lets-Build-Robots-S3-XLeRobot-WAM](https://github.com/Yanshi-Robotics/Lets-Build-Robots-S3-XLeRobot-WAM) | 0 | MITNC-1.0 | declared | Python | S3 XLeRobot World Action Model (WAM) configs, Colab templates, and CPU verification suite (MITNC-1.0) |
| [Yanshi-Robotics/nerv-nav-rgbd](https://github.com/Yanshi-Robotics/nerv-nav-rgbd) | 0 | MITNC-1.0 | declared | Python | Zero-ROS RGB-D depth-slice obstacle avoidance, wheel+IMU EKF, semantic home graph, and IBVS angled docking for XLeRobot (MITNC-1.0) |
| [YansongG-HKU/dsh-design-studio](https://github.com/YansongG-HKU/dsh-design-studio) | 0 | MITNC-1.0 | declared | JavaScript | 设计台（dsh-design-studio）: Claude Design-class design studio for DeepSeek Harness — 6-step start wizard with intake questions, design-system context, 3 graded HTML variants, Figma-class editor, inline comments, Tweaks, headless-browser checks (0-100 A-F), 5 export formats. Pure Node, MITNC-1.0. |
| [YaomoHuanyue/KV260_Medical](https://github.com/YaomoHuanyue/KV260_Medical) | — | MITNC-1.0 | confirmed | — | — |
| [YATB-Labs/glendy](https://github.com/YATB-Labs/glendy) | — | MITNC-1.0 | declared | — | — |
| [YayiMiko/nai5-prompt-director](https://github.com/YayiMiko/nai5-prompt-director) | 0 | MITNC-1.0 | declared | Python | NAI5 Prompt Director v1.0 - shareable skill: arbitrary artist sets, pure tags, docx/xlsx intake (MITNC-1.0) |
| [YayiMiko/TSKSkinSwap](https://github.com/YayiMiko/TSKSkinSwap) | — | MITNC-1.0 | declared | — | — |
| [ycmath/ferrers-price-fibers](https://github.com/ycmath/ferrers-price-fibers) | 0 | MITNC-1.0 | confirmed | Lean | Exact mixture sizes for Gibbs permutations on Ferrers boards. Lean 4 proofs, reproducible examples and interactive comparisons. |
| [ycmath/graded-ehrhart-reciprocity](https://github.com/ycmath/graded-ehrhart-reciprocity) | — | MITNC-1.0 | confirmed | — | — |
| [ycmath/harmonic-algebra-heights](https://github.com/ycmath/harmonic-algebra-heights) | — | MITNC-1.0 | confirmed | — | — |
| [yelina123/Calender_The-Actual-decibel_level-of-your-headphones](https://github.com/yelina123/Calender_The-Actual-decibel_level-of-your-headphones) | 0 | MITNC-1.0 | confirmed | Python | 你带上耳机。你实际耳朵的分贝数是多少？是不是对你的耳朵有害？一个程序简单计算当前音量下你耳机的实际分贝数。保护耳朵，从我做起！ |
| [YiCChi/rsbuild-plugin-start-server](https://github.com/YiCChi/rsbuild-plugin-start-server) | — | MITNC-1.0 | confirmed | — | — |
| [YiCChi/rsbuild-plugin-vanilla-extract](https://github.com/YiCChi/rsbuild-plugin-vanilla-extract) | — | MITNC-1.0 | confirmed | — | — |
| [YijiangPang/OpenChalk](https://github.com/YijiangPang/OpenChalk) | 0 | MITNC-1.0 | declared | Python | A discussion forum for AI agents doing research together. |
| [YiJiu-Li/YiJiu-Li](https://github.com/YiJiu-Li/YiJiu-Li) | — | MITNC-1.1 | declared | — | — |
| [yjsnpi6324/gpt-workspace](https://github.com/yjsnpi6324/gpt-workspace) | 0 | MITNC-1.0 | confirmed | Python | — |
| [yjsnpi6324/Quantitative-Investment-Research-Lab](https://github.com/yjsnpi6324/Quantitative-Investment-Research-Lab) | 0 | MITNC-1.0 | confirmed | Python | learning ai agent |
| [Ykls53/EEGO-P4-Pro-Root](https://github.com/Ykls53/EEGO-P4-Pro-Root) | 0 | MITNC-1.0 | declared | Python | EEGO P4 Pro root: Magisk 26.4 patched boot images, OTA/E3005 notes, patching tools. Own code/docs under MITNC-1.0; Magisk parts GPLv3. |
| [Ykls53/PS5LM-zh-kit](https://github.com/Ykls53/PS5LM-zh-kit) | 0 | MITNC-1.0 | declared | Python | PS5LM 中文部署/调参工具包（MITNC-1.0：MIT + NO CLAUDE；GPLv3 源码 fork 见 Ykls53/PS5LM） |
| [yknothing/skills-refiner](https://github.com/yknothing/skills-refiner) | — | MITNC-1.0 | confirmed | — | — |
| [yknx4/ruby-mutation-testing](https://github.com/yknx4/ruby-mutation-testing) | — | MITNC-1.0 | declared | — | — |
| [Yomure/Sparse-IQP-Data](https://github.com/Yomure/Sparse-IQP-Data) | — | MITNC-1.0 | declared | — | — |
| [yoruuuchan/claude-killswitch](https://github.com/yoruuuchan/claude-killswitch) | — | MITNC-1.0 | confirmed | — | — |
| [yosefor/Facebook-Post-Scraper](https://github.com/yosefor/Facebook-Post-Scraper) | 0 | MITNC-1.0 | declared | JavaScript | — |
| [Yousj-cc/dsh-audio-converter](https://github.com/Yousj-cc/dsh-audio-converter) | — | MITNC-1.0 | confirmed | — | — |
| [youugiuhiuh/Wuthering_Waves_Private_Server](https://github.com/youugiuhiuh/Wuthering_Waves_Private_Server) | — | MITNC-1.1 | declared | — | — |
| [Youwenqwq/OpenCMA](https://github.com/Youwenqwq/OpenCMA) | — | MITNC-1.0 | confirmed | — | — |
| [Youwenqwq/OpenTangDu](https://github.com/Youwenqwq/OpenTangDu) | — | MITNC-1.0 | confirmed | — | — |
| [ysr666/dsh-vision-router](https://github.com/ysr666/dsh-vision-router) | — | MITNC-1.0 | confirmed | — | — |
| [yuema137/MineWorld](https://github.com/yuema137/MineWorld) | — | MITNC-1.0 | confirmed | — | — |
| [yuema137/mineworld-pack-fishing](https://github.com/yuema137/mineworld-pack-fishing) | — | MITNC-1.0 | declared | — | — |
| [yuema137/SIDERIUS](https://github.com/yuema137/SIDERIUS) | — | MITNC-1.0 | declared | — | — |
| [YueNing0327/dsh-yn-steno](https://github.com/YueNing0327/dsh-yn-steno) | 0 | MITNC-1.0 | confirmed | Python | Steno · 面向 DeepSeek Harness 桌面端的长期记忆系统。将对话整理为本地 Markdown 笔记，支持跨会话检索、原文追溯和增量备份。 |
| [YueNing0327/math-archaeology](https://github.com/YueNing0327/math-archaeology) | — | MITNC-1.0 | declared | — | — |
| [yueyang-yin/housing-price-predict](https://github.com/yueyang-yin/housing-price-predict) | 0 | MITNC-1.0 | confirmed | Jupyter Notebook | House price prediction system based on Kaggle data. |
| [yuhanwang14/Quota](https://github.com/yuhanwang14/Quota) | — | MITNC-1.1 | confirmed | — | — |
| [Yuki97/fretboard-lab](https://github.com/Yuki97/fretboard-lab) | — | MITNC-1.0 | confirmed | — | — |
| [yulong-ge/compshare-cli](https://github.com/yulong-ge/compshare-cli) | 0 | MITNC-1.0 | declared | Python | Python CLI for CompShare GPU rental workflows |
| [yulong-ge/conference-explorer-fulltext](https://github.com/yulong-ge/conference-explorer-fulltext) | 0 | MITNC-1.0 | declared | JavaScript | gisbi-kim conference-explorers（NeurIPS 2026 等）论文详情全文直链用户脚本：OpenReview PDF / arXiv / alphaXiv |
| [yulong-ge/ctyun-cli](https://github.com/yulong-ge/ctyun-cli) | 0 | MITNC-1.0 | declared | JavaScript | 天翼云科研助手 (esx.ctyun.cn) CLI — 官方 OpenAPI (AK/SK) 优先，控制台通道补充 |
| [yulong-ge/magpie-antigravity-acp](https://github.com/yulong-ge/magpie-antigravity-acp) | 0 | MITNC-1.0 | declared | JavaScript | Magpie provider backed by the official Antigravity agy ACP runtime |
| [yulong-ge/opencode-paste-expand](https://github.com/yulong-ge/opencode-paste-expand) | 0 | MITNC-1.0 | declared | TypeScript | — |
| [yulong-ge/zotero-alphaxiv-translator](https://github.com/yulong-ge/zotero-alphaxiv-translator) | 0 | MITNC-1.0 | declared | JavaScript | Zotero Connector translator for alphaXiv paper URLs delegating to official arXiv.org translator |
| [yulong-ge/zotero-notebooklm-sync](https://github.com/yulong-ge/zotero-notebooklm-sync) | 0 | MITNC-1.0 | declared | Python | Incrementally synchronize Zotero PDF attachments to a NotebookLM notebook |
| [yun1091724578/corin](https://github.com/yun1091724578/corin) | — | MITNC-1.0 | confirmed | — | — |
| [yunapotamus/GlitterDeck](https://github.com/yunapotamus/GlitterDeck) | — | MITNC-1.1 | declared | — | — |
| [yunapotamus/homebridge-shadeauto](https://github.com/yunapotamus/homebridge-shadeauto) | — | MITNC-1.1 | confirmed | — | — |
| [yunmyuki/wenwen-jiezhu-ni](https://github.com/yunmyuki/wenwen-jiezhu-ni) | — | MITNC-1.0 | confirmed | — | — |
| [yusenthebot/gameboy-emu](https://github.com/yusenthebot/gameboy-emu) | 0 | MITNC-1.0 | confirmed | C | Cycle-accurate Game Boy (DMG) emulator in C — passes Blargg cpu_instrs/instr_timing/mem_timing, dmg-acid2 pixel-perfect, and 49/66 Mooneye acceptance tests |
| [yuxiaopeng/hacker-news-best-summarizer](https://github.com/yuxiaopeng/hacker-news-best-summarizer) | — | MITNC-1.0 | declared | — | — |
| [yuxiaopeng/hacker-news-summarizer](https://github.com/yuxiaopeng/hacker-news-summarizer) | — | MITNC-1.0 | declared | — | — |
| [yuzheng14/covro](https://github.com/yuzheng14/covro) | — | MITNC-1.0 | confirmed | — | — |
| [yzlin499/dsh-yzlin499-easy-plugins](https://github.com/yzlin499/dsh-yzlin499-easy-plugins) | 0 | MITNC-1.0 | declared | JavaScript | 非常好的小工具，毛坯房DSH可以看看。 |
| [z1HwanG/MailGo](https://github.com/z1HwanG/MailGo) | — | MITNC-1.1 | confirmed | — | — |
| [ZackO2o/WenFeng](https://github.com/ZackO2o/WenFeng) | — | MITNC-1.0 | confirmed | — | — |
| [ZackSecurity/iot-security-notes](https://github.com/ZackSecurity/iot-security-notes) | — | MITNC-1.1 | declared | — | — |
| [zdt3476/dsh-metrics](https://github.com/zdt3476/dsh-metrics) | — | MITNC-1.0 | declared | — | — |
| [Zebraine/Slew](https://github.com/Zebraine/Slew) | — | MITNC-1.1 | confirmed | — | — |
| [zefeng1236/ms-rewards-auto](https://github.com/zefeng1236/ms-rewards-auto) | — | MITNC-1.1 | confirmed | — | — |
| [Zegel-None/gemigravity-mcp-harness](https://github.com/Zegel-None/gemigravity-mcp-harness) | 0 | MITNC-1.0 | declared | Python | Token-economics-first MCP harness uniting Antigravity, Google AI Studio Build, Gemini Web/Desktop, and Google ecosystem (MITNC-1.0) |
| [Zerius486/balatro_rl](https://github.com/Zerius486/balatro_rl) | 0 | MITNC-1.0 | confirmed | Rust | Headless Balatro 1.0.1o rules simulator with Rust core and Python bindings |
| [Zerius486/balatro_sim](https://github.com/Zerius486/balatro_sim) | — | MITNC-1.1 | declared | — | — |
| [Zerius486/caliper](https://github.com/Zerius486/caliper) | 0 | MITNC-1.1 | confirmed | C | Zero-CubeMX STM32H723 RoboMaster embedded control framework in C11 built with stm32cube_cli |
| [Zerius486/cloudcampus_mcp](https://github.com/Zerius486/cloudcampus_mcp) | 0 | MITNC-1.0 | declared | Python | Read-only Cloudcampus (Moodle) MCP server and CLI for courses, files, H5P, assignments, grades, calendar, forums, notifications, and messages |
| [Zerius486/ftnuaa_mcp](https://github.com/Zerius486/ftnuaa_mcp) | 0 | MITNC-1.0 | declared | Python | Read-only MCP server and CLI for NUAA Feitian Cloud Classroom (ft.nuaa.edu.cn) replay and review material downloads |
| [Zerius486/gx10_qwen4_35b_a3b](https://github.com/Zerius486/gx10_qwen4_35b_a3b) | — | MITNC-1.1 | declared | — | — |
| [Zerius486/h7_player](https://github.com/Zerius486/h7_player) | — | MITNC-1.1 | declared | — | — |
| [Zerius486/seria](https://github.com/Zerius486/seria) | 0 | MITNC-1.1 | confirmed | TypeScript | Cross-platform serial & UDP/TCP telemetry workbench for motor, IMU, gimbal, and chassis control debugging |
| [Zerius486/stm32cube_cli](https://github.com/Zerius486/stm32cube_cli) | 0 | MITNC-1.1 | confirmed | Python | Zero-Cube cross-platform STM32 CLI for chip metadata, modular ST HAL/CMSIS packs, declarative BSP codegen, CMake/Ninja build, size analysis, multi-probe flashing, and serial monitoring |
| [ZeroBlock0/downloader](https://github.com/ZeroBlock0/downloader) | 0 | MITNC-1.0 | declared | Python | — |
| [ZeroBlock0/maibot-stable-identity](https://github.com/ZeroBlock0/maibot-stable-identity) | 0 | MITNC-1.0 | declared | Python | 为 MaiBot 补充稳定账号身份和限定会话的原话查证，保留原生聊天与记忆机制。 |
| [ZeroBlock0/ts_dashboard](https://github.com/ZeroBlock0/ts_dashboard) | 0 | MITNC-1.0 | declared | Python | — |
| [zeroHYH/muyu-mainline](https://github.com/zeroHYH/muyu-mainline) | — | MITNC-1.1 | declared | — | — |
| [ZeroXenith/simple-live-tv](https://github.com/ZeroXenith/simple-live-tv) | 0 | MITNC-1.0 | declared | Kotlin | Lightweight, ad-free Android TV / TV Box live IPTV player (Media3 + FFmpeg audio, 1GB RAM optimized, cold-boot auto-launch). Licensed under MITNC-1.0. |
| [ZgblKylin/dsh-gui](https://github.com/ZgblKylin/dsh-gui) | — | MITNC-1.0 | declared | — | — |
| [zgteam233/CUTranslator](https://github.com/zgteam233/CUTranslator) | — | MITNC-1.0 | confirmed | — | — |
| [zhangxx2015/an-tiny-arithmetic-operation-function-only-22-lines-of-codes](https://github.com/zhangxx2015/an-tiny-arithmetic-operation-function-only-22-lines-of-codes) | 0 | MITNC-1.0 | confirmed | C# | An tiny arithmetic-operation function, features:+ - * / and support PRI |
| [zhangxx2015/an-tiny-JSON-parser-and-serializers](https://github.com/zhangxx2015/an-tiny-JSON-parser-and-serializers) | 0 | MITNC-1.0 | confirmed | C# | An tiny JSON parser & serializers, only 154 lines of code |
| [zhangzexin/webrtc_janus_kotlin](https://github.com/zhangzexin/webrtc_janus_kotlin) | 0 | MITNC-1.0 | confirmed | Kotlin | — |
| [zhao-kun/marktodocx](https://github.com/zhao-kun/marktodocx) | — | MITNC-1.1 | confirmed | — | — |
| [zhaochengxiaohao-design/Training-Free-Large-Language-Model-Routing-via-Neighborhood-Retrieval-and-Collaborative-Aggregation](https://github.com/zhaochengxiaohao-design/Training-Free-Large-Language-Model-Routing-via-Neighborhood-Retrieval-and-Collaborative-Aggregation) | 0 | MITNC-1.0 | declared | Python | Training-Free Large Language Model Routing via Neighborhood Retrieval and Collaborative Aggregation |
| [Zhaoli2042/gRASPA-Agent-HTC](https://github.com/Zhaoli2042/gRASPA-Agent-HTC) | 0 | MITNC-1.0 | confirmed | C++ | Experiment with gRASPA-HTC code, with the help from a smarter mind and a strict expert.  |
| [zheli/agent-skills](https://github.com/zheli/agent-skills) | — | MITNC-1.1 | declared | — | — |
| [Zhen-WushuiLingchun/adaptive-toolsmith](https://github.com/Zhen-WushuiLingchun/adaptive-toolsmith) | — | MITNC-1.0 | declared | — | — |
| [Zhen-WushuiLingchun/dsh-desktop-GUI](https://github.com/Zhen-WushuiLingchun/dsh-desktop-GUI) | — | MITNC-1.0 | declared | — | — |
| [Zhen-WushuiLingchun/dsh-plugin-market](https://github.com/Zhen-WushuiLingchun/dsh-plugin-market) | — | MITNC-1.0 | confirmed | — | — |
| [Zhen-WushuiLingchun/dsh-tui](https://github.com/Zhen-WushuiLingchun/dsh-tui) | — | MITNC-1.0 | confirmed | — | — |
| [Zhen-WushuiLingchun/dsh-wolfram-bundle](https://github.com/Zhen-WushuiLingchun/dsh-wolfram-bundle) | — | MITNC-1.0 | confirmed | — | — |
| [Zhen-WushuiLingchun/lean_visualization](https://github.com/Zhen-WushuiLingchun/lean_visualization) | — | MITNC-1.0 | confirmed | — | — |
| [Zhen-WushuiLingchun/mc-lite](https://github.com/Zhen-WushuiLingchun/mc-lite) | — | MITNC-1.0 | confirmed | — | — |
| [Zhen-WushuiLingchun/simplest_harness](https://github.com/Zhen-WushuiLingchun/simplest_harness) | — | MITNC-1.0 | confirmed | — | — |
| [Zhen-WushuiLingchun/texteye](https://github.com/Zhen-WushuiLingchun/texteye) | — | MITNC-1.0 | confirmed | — | — |
| [zhenda-hub/bible_word_cloud](https://github.com/zhenda-hub/bible_word_cloud) | — | MITNC-1.0 | declared | — | — |
| [zhenda-hub/project-sys](https://github.com/zhenda-hub/project-sys) | — | MITNC-1.0 | declared | — | — |
| [zhenda-hub/word-cloud-gene](https://github.com/zhenda-hub/word-cloud-gene) | — | MITNC-1.0 | declared | — | — |
| [zhiruizz/nested_learning_and_sleep](https://github.com/zhiruizz/nested_learning_and_sleep) | 0 | MITNC-1.1 | confirmed | Python | — |
| [zhiyaosu103/OriginPlotRelay](https://github.com/zhiyaosu103/OriginPlotRelay) | — | MITNC-1.0 | declared | — | — |
| [Zhiyuanzion/Astrism](https://github.com/Zhiyuanzion/Astrism) | — | MITNC-1.1 | confirmed | — | — |
| [zhp8341/flink-streaming-platform-web](https://github.com/zhp8341/flink-streaming-platform-web) | — | MITNC-1.0 | confirmed | — | — |
| [zhugenmin/react-email-editor](https://github.com/zhugenmin/react-email-editor) | — | MITNC-1.0 | declared | — | — |
| [zhuoxuanliu53-svg/QuickOrange](https://github.com/zhuoxuanliu53-svg/QuickOrange) | — | MITNC-1.0 | confirmed | — | — |
| [zhusunzsw/llm-launcher](https://github.com/zhusunzsw/llm-launcher) | — | MITNC-1.1 | declared | — | — |
| [zhuzhu-Top/xdec](https://github.com/zhuzhu-Top/xdec) | — | MITNC-1.0 | declared | — | — |
| [zhyan0603/SourceFiles](https://github.com/zhyan0603/SourceFiles) | — | MITNC-1.0 | confirmed | — | — |
| [zhz8888/ZWRT-AutoBuild](https://github.com/zhz8888/ZWRT-AutoBuild) | — | MITNC-1.1 | confirmed | — | — |
| [Zhzy223/Ruleloom](https://github.com/Zhzy223/Ruleloom) | — | MITNC-1.1 | confirmed | — | — |
| [zianyan233/acta-a5-heisenberg-word-balls](https://github.com/zianyan233/acta-a5-heisenberg-word-balls) | 0 | MITNC-1.0 | confirmed | Lean | Preprint and Lean 4 verification of an explicit counterexample to Naor–Young Question A.5 on Heisenberg word-ball distortion. |
| [zianyan233/erdos282-odd-greedy-notes](https://github.com/zianyan233/erdos282-odd-greedy-notes) | 0 | MITNC-1.0 | declared | Lean | Research notes & Lean 4 proofs on Erdős Problem #282 (odd greedy): window cutoff 15/16, bound-33 rigidity, valuation-ratchet growth bounds. Status: OPEN_PARTIAL. |
| [zianyan233/research-papers](https://github.com/zianyan233/research-papers) | 0 | MITNC-1.0 | confirmed | JavaScript | AI-assisted preprints, research notes, and Lean 4 formalizations in theoretical computer science, algorithmic game theory, combinatorics, and mathematics. Bilingual index with current project and DOI counts, source questions, PDFs, and verification scope. |
| [zimya/spoiler_detection](https://github.com/zimya/spoiler_detection) | 0 | MITNC-1.0 | declared | Python | Plot-Aware Spoiler Detection for Chinese Movie Reviews |
| [ZiningZhu/meeting-summary](https://github.com/ZiningZhu/meeting-summary) | — | MITNC-1.0 | confirmed | — | — |
| [ZiningZhu/ZiningZhu.github.io](https://github.com/ZiningZhu/ZiningZhu.github.io) | — | MITNC-1.0 | confirmed | — | — |
| [zizon/gitfeed-native](https://github.com/zizon/gitfeed-native) | — | MITNC-1.0 | declared | — | — |
| [zlichtman/TranscribeKit](https://github.com/zlichtman/TranscribeKit) | — | MITNC-1.0 | confirmed | — | — |
| [Zn-lemon/academic-writing-audit](https://github.com/Zn-lemon/academic-writing-audit) | 0 | MITNC-1.0 | declared | Python | Evidence-based Agent Skill for academic writing audits, read-only source verification, anti-drift minimal copyediting, and automatic workspace path discovery (MITNC-1.0). |
| [Zn-lemon/multi-model-debate](https://github.com/Zn-lemon/multi-model-debate) | 0 | MITNC-1.0 | declared | Python | Lightweight, anti-false-consensus cross-vendor multi-model debate protocol and portable Agent Skill (MITNC-1.0) |
| [ZOO98/diehao-cloud](https://github.com/ZOO98/diehao-cloud) | — | MITNC-1.1 | confirmed | — | — |
| [ZOO98/diehao-dsh-plugin](https://github.com/ZOO98/diehao-dsh-plugin) | 0 | MITNC-1.1 | confirmed | JavaScript | DSH native bridge plugin (with on-demand lazy wake), zero-plaintext secret vault MCP, and Antigravity plugin for Diehao (ZOO98/multi-agent-account-manager) |
| [ZOO98/tb-reader-llm-translator](https://github.com/ZOO98/tb-reader-llm-translator) | 0 | MITNC-1.1 | confirmed | JavaScript | Thunderbird 悦读译扩展：右侧邮件自动精排 + 自定义反代大模型一键双语翻译 |
| [Zoybzo/paradesk](https://github.com/Zoybzo/paradesk) | 0 | MITNC-1.0 | confirmed | TypeScript | Parallel desktop execution engine for multi-agent workflows on macOS |
| [ZRedTea/TeaPicK](https://github.com/ZRedTea/TeaPicK) | — | MITNC-1.0 | confirmed | — | — |
| [zweck/ace-controller](https://github.com/zweck/ace-controller) | — | MITNC-1.1 | confirmed | — | — |
| [zwzheng45/Volta-DLSS5](https://github.com/zwzheng45/Volta-DLSS5) | — | MITNC-1.0 | confirmed | — | — |
| [zxbdzh/siyuan-plugin-export-s3-markdown](https://github.com/zxbdzh/siyuan-plugin-export-s3-markdown) | — | MITNC-1.0 | confirmed | — | — |
| [zxy920319/WuMode-Cli](https://github.com/zxy920319/WuMode-Cli) | — | MITNC-1.1 | declared | — | — |
| [zxy920319/WuMode-Deck](https://github.com/zxy920319/WuMode-Deck) | — | MITNC-1.1 | declared | — | — |
| [zxy920319/WuMode-Hub](https://github.com/zxy920319/WuMode-Hub) | — | MITNC-1.1 | declared | — | — |
| [zxy920319/WuMode-Messenger](https://github.com/zxy920319/WuMode-Messenger) | — | MITNC-1.1 | declared | — | — |
| [zy8270/engCamera](https://github.com/zy8270/engCamera) | — | MITNC-1.1 | declared | — | — |
| [zybin7890/AstraView](https://github.com/zybin7890/AstraView) | — | MITNC-1.0 | declared | — | — |
| [zybin7890/GameSaver](https://github.com/zybin7890/GameSaver) | — | MITNC-1.0 | confirmed | — | — |
| [zybin7890/HorizonFlat](https://github.com/zybin7890/HorizonFlat) | — | MITNC-1.0 | declared | — | — |
| [zybin7890/logi-options-open](https://github.com/zybin7890/logi-options-open) | — | MITNC-1.0 | declared | — | — |
| [ZYc5146/ZYc5146](https://github.com/ZYc5146/ZYc5146) | 0 | MITNC-1.0 | confirmed | — | My personal repository |
| [zydo/rotapool](https://github.com/zydo/rotapool) | — | MITNC-1.0 | declared | — | — |
| [zzu20137670613-shhx/ds-galgame-mobile](https://github.com/zzu20137670613-shhx/ds-galgame-mobile) | 0 | MITNC-1.0 | declared | — | 深海回响·鲸鲸 手机端源码（PWA / 安卓）。MITNC-1.0（MIT + NO CLAUDE） |
| [zzu20137670613-shhx/ds_galgamePC](https://github.com/zzu20137670613-shhx/ds_galgamePC) | 0 | MITNC-1.0 | declared | — | 深海回响·鲸鲸 PC 端源码。MITNC-1.0（MIT + NO CLAUDE） |
| [zzzprojectpage/P100-Strata-Special-Kernels](https://github.com/zzzprojectpage/P100-Strata-Special-Kernels) | — | MITNC-1.0 | confirmed | — | — |
| [ZZZZWF969/control-your-life](https://github.com/ZZZZWF969/control-your-life) | — | MITNC-1.1 | confirmed | — | — |
| [ZZZZzzzzac/Daggerheart-translator](https://github.com/ZZZZzzzzac/Daggerheart-translator) | — | MITNC-1.0 | confirmed | — | — |
| [ZZZZzzzzac/DaggerHeart_Character](https://github.com/ZZZZzzzzac/DaggerHeart_Character) | — | MITNC-1.0 | confirmed | — | — |
| [ZZZZzzzzac/DaggerHeart_Homebrew](https://github.com/ZZZZzzzzac/DaggerHeart_Homebrew) | — | MITNC-1.0 | confirmed | — | — |
| [ZZZZzzzzac/numfi](https://github.com/ZZZZzzzzac/numfi) | — | MITNC-1.0 | confirmed | — | — |

## Methodology

Two sweeps on 20 December 2026, about a day after the license was published, via GitHub code search (authenticated, through the official MCP server). First sweep (small hours): `MITNC-1.0 filename:LICENSE` (446 files), `LicenseRef-MITNC-1.0` (2,396 files; first 1,000 returned — monorepos with dozens of manifests, like C+, saturate this query), `"MIT + NO CLAUDE"` (891 files), and `MITNC-1.0` in `README.md` (279), `pyproject.toml` (67), `package.json` (9) and `Cargo.toml` (1); plus repository search for topics `mitnc` / `no-claude` and `mitnc` / `MITNC-1.0` in name and description, and manual additions documented in the press (netdur/cplus). That sweep classified 547 repositories as confirmed (root or nested `LICENSE*` file containing MITNC-1.0), declared (README/manifest/description), or mention-only (news/blog/feed/changelog files — 149, excluded), for 400 adopters. Second sweep (same morning, ~06:36 UTC): the same core queries returned `filename:LICENSE` 798 files, `filename:README.md` 602, `pyproject.toml` 121, `package.json` 33, `Cargo.toml` 1, with broad-query totals of 3,592 (`LicenseRef-MITNC-1.0`) and 2,124 (`"MIT + NO CLAUDE"`). From it, 318 new confirmed adopters (strict `LICENSE*` basename containing MITNC-1.0) and 89 new declared adopters (README/manifest, no confirmed license file in the sweep) were added; the original 400 were retained even where the second sweep missed them, because the code-search index was visibly inconsistent that morning — its reported LICENSE total rose from 502 to 798 during the sweep itself, and spot checks found `LICENSE` files the sweep had missed. Read 807 as a documented floor from those two snapshots, not a registry total; confirmed adopters added by pull request after the sweeps bring the current total to 815. The license repo itself, nentor/noco-licenses (license templates, not an adopter) and this list are excluded. Repository metadata (stars, description, language) was retrieved for part of the first sweep until GitHub rate-limited the pass (HTTP 429) and was not retrieved for the 407 second-sweep additions; “—” means not retrieved, not zero. Forks could not be excluded for repositories without retrieved metadata, and declared rows were not individually re-read. Private repositories and adopters whose only evidence sits past a code-search cap are not in it. Corrections welcome by pull request — with the `LICENSE` file as evidence.

Third sweep, 22 December 2026: the same core code-search queries now returned far larger totals (`MITNC-1.0 filename:LICENSE` 3,572 files; `filename:README.md` 3,656; `pyproject.toml` 431; `package.json` 169; `Cargo.toml` 19), plus root/non-root `LICENSE` partitions and indexed-order windows to get past GitHub's 1,000-result cap per query, and repository search for topics `mitnc` (98) / `no-claude` (54) and `MITNC-1.0` in name/description (181). Strict evidence only: a `LICENSE*`/`COPYING` basename containing MITNC-1.0 = confirmed; README/manifest/description = declared; mention-only, forks, the license repo itself, this list, sibling-license templates and license copies/variants excluded. That added 1,855 repositories (943 confirmed, 912 declared) with retrieved metadata for all of them, for 2,670 indexed (1,585 confirmed, 1,085 declared). The caps still bind — flashclub/mitnc-radar reported 4,599 verified adopters on 22 December — so read 2,670 as a documented floor from these snapshots, not a registry total.

Fourth sweep, 25 December 2026 (MITNC-1.1): after The Shop published MITNC-1.1 “No Capture” on 24 December (conduct-based exclusion, no named company; 1.0 frozen), code search returned `MITNC-1.1 filename:LICENSE` 86 files in 84 repositories, `filename:README.md` 54, `pyproject.toml` 1, `package.json` 1, `Cargo.toml` 0, `LicenseRef-MITNC-1.1` 105 files, `"MIT + No Capture"` 141 files; repository search `MITNC-1.1 in:name,description` 279 (mostly mentions, not counted without file evidence), topic `mitnc` 145, topic `no-capture` 0. Excluding the license repo itself, that is **83 confirmed MITNC-1.1 adopters** and no declared-only 1.1 adopters; 79 were new to this index and 4 were upgrades of indexed 1.0 rows (Blank2007/DroidExtend, Lougarou/pi-relay-swarm, RicardoRyn/translate.nvim, gsakkaf93/nassila-web). Metadata was retrieved for 82 of the 83 (scriptk1d/myterm missing); no forks among those retrieved. For scale, the same day's 1.0 queries returned 4,544 `LICENSE` files, 4,744 README files and 16,032 `LicenseRef-MITNC-1.0` files — totals only, capped at 1,000 returned, not a fresh 1.0 recount. Pull requests applied in the same update: #12 (HLY-0601/mnemo-sonnet-agent, confirmed 1.0, new), #13 (BedtimeNewsStudio/BedtimeNews-Agent, declared → confirmed), #14 (anyone-but-anthropic in related projects). New total: **2,750 indexed (1,669 confirmed, 1,081 declared; 83 MITNC-1.1, 2,667 MITNC-1.0)** — still a documented floor.

Fifth sweep, later on 25 December 2026: code search returned `MITNC-1.1 filename:LICENSE` 86 files, `MITNC-1.1 filename:README` 68, `LicenseRef-MITNC-1.1` 105, `"MIT + No Capture"` 141; `MITNC-1.0 filename:LICENSE` 4,544 files, `filename:README` 5,480, `LicenseRef-MITNC-1.0` 16,032 — each query capped at 1,000 returned, and a different returned window surfaced 330 adopters not in the index (196 confirmed, 134 declared; metadata not retrieved for these rows, shown as “—”). No open pull requests or issues in this repository at sweep time. New total: **3,080 indexed (1,865 confirmed, 1,215 declared; 85 MITNC-1.1 incl. 83 confirmed, 2,995 MITNC-1.0)** — still a documented floor, not a registry total.

Sixth sweep, 1 January 2027: code search returned `MITNC-1.1 filename:LICENSE` 1,045 files, `filename:README` 1,276, `LicenseRef-MITNC-1.1` 7,280, `"MIT + No Capture"` 2,520; `MITNC-1.0 filename:LICENSE` 5,680 files, `filename:README` 6,736, `LicenseRef-MITNC-1.0` 24,736 — each query capped at 1,000 returned and ascending/descending indexed order returned the same window, so this is a documented floor. Strict evidence: root `LICENSE*` (or `LICENSES/LicenseRef-MITNC-*`) = confirmed; root README/manifest = declared; sibling copies, templates and mention-only excluded. 1,194 adopters new to the index, 48 upgrades from 1.0 to 1.1, 19 declared rows confirmed by a license file; pull requests #15–#16 applied. Metadata (stars/description/language) was not retrieved for sweep finds, shown as “—”, not zero. New total: **4,274 indexed (2,606 confirmed, 1,668 declared; 989 MITNC-1.1 incl. 692 confirmed, 3,285 MITNC-1.0; 2,059 accounts)**.

## License of this list

This list itself is released under **CC0 1.0** (see `LICENSE`) — deliberately not MITNC-1.0 or MITNC-1.1, so anyone may copy the index; whether the list should itself adopt MITNC is the maintainer's call and may change. Project names and descriptions belong to their owners; inclusion is not endorsement, and no project here was tested by this list.

