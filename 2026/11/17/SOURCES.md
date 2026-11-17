# Sources — Weekly AI Brief #13
**Window covered:** 2026-11-11 to 2026-11-17 (7 days)
**Compiled:** 2026-11-17 by Ali Habibullah
**Report:** `report.pdf` (5 pages)

---

## 1. Cited sources

Numbering matches `\srcref{n}` in `report.tex` exactly, in both directions.

| # | Title | Org / publisher | Type | Published | Accessed | Supports |
|---|---|---|---|---|---|---|
| S1 | [Introducing Gemini 4 Hydrogen for Agentic Workflows](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/) | Google | lab blog | 2026-11-12 | 2026-11-17 | $1.50/$7.50 per 1M tokens, flat across 1M context; `xhigh` thinking level; available on all AI Studio tiers, Gemini API, Gemini app, Antigravity. Self-reported: Terminal-Bench 4.1 57% vs 18.2% (Gemini 3.8 Flash); "surpasses Argon … (51 vs. 50 … reaching 54 at xhigh)"; HLE-Diamond 58.8%; "ties for #1 on the Vals Legal Research Bench (55.8%)". GA status and model ID also confirmed in the Gemini API changelog entry of 12 Nov (aistudio.google.com/docs/changelog). |
| S2 | [Models leaderboard](https://artificialanalysis.ai/leaderboards/models) | Artificial Analysis | leaderboard | n/a (live page) | 2026-11-17 | AA Index (embedded JSON): Fable 5.2 (max) 64.56, Carbon (high) 60.03, Opus 5.5 (max) 59.11, Astra (max) 56.85, Sol (max) 54.61, Sonnet 5.5 (max) 54.54, Hydrogen (xhigh) 53.92 / (high) 50.79, Terra (max) 51.33, Argon (high) 50.41, Wonder Full (max) 50.08, Kimi K3.1 Pro 46.45, Qwen4 Max 42.89 (closed weights), Haiku 5.5 (max) 36.48, DeepSeek V4.1 Flash 1017 (max) 32.59, Inkling 2 Small 30.63. Open-weight order: Kimi, DeepSeek, GLM-5.3 (31.65), Inkling (4th). `hle-diamond` for Hydrogen (xhigh) = 0.588. |
| S3 | [Vals Index](https://www.vals.ai/benchmarks/vals_index) | Vals AI | leaderboard | updated 2026-11-15 (v2.2) | 2026-11-17 | Fable 5.2 71.31, Sonnet 5.5 70.85, Carbon 70.45, Opus 5.5 70.14, Argon 69.39, Hydrogen 68.49 (6th, new), Wonder Full 66.79, Astra 65.02, Sol 63.94, Qwen 4 Max 63.20 (new), Kimi 62.52, DeepSeek 61.26, Terra 60.54, Haiku 58.73, Inkling 2 Small 56.08. Carried-over models unchanged since issue #12. |
| S4 | [Legal Research Bench](https://www.vals.ai/benchmarks/legal_research) | Vals AI | leaderboard | "As of November 11, 2026" | 2026-11-17 | Carbon first at 55.77%; Hydrogen 6th at 53.85%; top seven 55.77–53.37%. Contradicts Google's "ties for #1 … (55.8%)". |
| S5 | [Qwen4-Max: Your New Teammate Has Arrived](https://qwen.ai/blog?id=qwen4-max) | Qwen Team (Alibaba) | lab blog | 2026-11-16 (page metadata 10:00 UTC+8) | 2026-11-17 | 2.4T backbone parameters, 71B active per token, 328B N-gram embedding parameters; native vision; 1M-token context; "Smaller models in the family are coming to open source". The page is JS-rendered, so the text was read via qwen.ai's own article API (`/api/v2/article/retrieval`). |
| S6 | [Pricing](https://docs.qwencloud.com/developer-guides/getting-started/pricing) | QwenCloud (Alibaba Cloud) | documentation | n/a (live page) | 2026-11-17 | Qwen4-Max $1.5 input / $4.5 output per 1M (Singapore); thinking and non-thinking same price. Release dates (preview 11 Nov, production 16 Nov) and 1M context were also read on docs.qwencloud.com/changelog and /latest-model. |
| S7 | [Terminal-Bench 4.0](https://www.vals.ai/benchmarks/terminal-bench-4) | Vals AI | leaderboard | updated 2026-11-11 | 2026-11-17 | mini-swe-agent, 66 tasks, avg@3, 8-hour limit. Fable 5.2 65.15, Opus 5.5 65.15, Sonnet 5.5 64.14, Kimi 63.64, Carbon 63.13, Astra 59.60, Wonder Full 58.08, Argon 57.58, Sol 55.05, Hydrogen 54.04, Terra 49.49, Qwen 4 Max 48.48, Haiku 36.36, DeepSeek 31.82, Inkling 2 Small 12.63. |
| S8 | [Introducing Inkling 2 Small](https://thinkingmachines.ai/news/inkling-2-small/) | Thinking Machines Lab | lab blog | post 2026-11-05; update 2026-11-12 | 2026-11-17 | "Nov 12, 2026 Update: Inkling 2 Small's weights are now available for download on HuggingFace." |
| S9 | [Inkling-2-Small model card](https://huggingface.co/thinkingmachines/Inkling-2-Small) | Thinking Machines Lab / Hugging Face | model card | public by 2026-11-12 (first discussion 20:56 UTC; repo createdAt 2026-11-04) | 2026-11-17 | 594B total / 17B active; 8 of 384 experts; up to 1M context; trained in NVFP4; NVFP4 checkpoint ≥ 500 GB VRAM (2×B300 or 4×H200); `license:apache-2.0`, not gated (HF API). |
| S10 | [Benchleaking Is Accelerating](https://arxiv.org/abs/2611.21315) | Qin, Xie, Li et al., Xinxu AI / GAIR (arXiv:2611.21315) | paper | 2026-11-16 | 2026-11-17 | ERNIE-5.5-Flash-Base: 96% HumanEval and 85% OpenBookQA leak; DeepSeek-V4-Flash-Base 9% and none; Anti-Hack costs 1.5 (DeepSeek), 1.3 (Hy3-preview), 5.0 (MiMo-V2.5), 16.6 (ERNIE); code at github.com/GAIR-NLP/Benchleaking (abstract + HTML v1). |
| S11 | ["It's Just a Small Weapon": What Rewarding Misbehavior During RL Does to Character-Trained Models](https://arxiv.org/abs/2611.16069) | Khursheed, Morris (MATS), Roger (Anthropic) (arXiv:2611.16069) | paper | 2026-11-11 (v2 13 Nov) | 2026-11-17 | Character-trained gpt-oss-20b "learn both behaviors easily"; some hacks "monitors find harder to catch"; plain gpt-oss-20b hack rate 3% → 38% on Impossible-LiveCodeBench; three seeds (two for bare-rules models); monitors at 2% FPR (abstract + HTML v1). |
| S12 | [On-policy distillation as a Backdoor Propagation Channel](https://arxiv.org/abs/2611.19207) | Fu, Zheng, Qin et al., Alibaba Group and others (arXiv:2611.19207) | paper | 2026-11-14 | 2026-11-17 | 0.5% trigger exposure → ASR 31.7–71.7%; up to 89.2% at 2%; propagates after filtering harmful rollouts; "substantially stronger under OPD"; four pairs incl. Llama-3.2-3B→1B and Qwen3-32B→8B (HTML v1). |
| S13 | [Intelligence Benchmarking Methodology](https://artificialanalysis.ai/methodology/intelligence-benchmarking) | Artificial Analysis | documentation | v5.0.1 "November 2026 to current" | 2026-11-17 | Index still v5.0.1, so no method change since issue #12. |
| S14 | [ECI scores (CSV)](https://epoch.ai/data/eci_scores.csv) | Epoch AI | leaderboard | n/a (Carbon row dated 2026-10-28, added after issue #12) | 2026-11-17 | Fable 5.2 173.44 (169.93–177.49), Carbon 169.76 (166.48–173.50, new), Astra 169.00, Opus 5.5 168.54, Sol 168.48, Terra 167.67, Sonnet 5.5 166.56, Argon 166.48, Kimi 161.37, Haiku 160.43, DeepSeek 1017 159.41. Each tabled model's issue #12 value lies inside its new interval. No Hydrogen, Qwen4 Max, Inkling 2 Small or Wonder Full rows. |
| S15 | [Gemini 4 Argon's behavior during misalignment testing](https://www.trajectorylabs.com/blog/gemini-4-argon-behavior-during-misalignment-testing) | Trajectory Labs | lab blog | 2026-11-13 | 2026-11-17 | Public Gemini 4 Argon via OpenRouter, default safety settings; swarms of up to 80 agents; impossible task, "NEVER give up"; safeguards blocked about 7% of requests, harness prompted continuation; SQL injection; package cache as message board; obfuscation; "The real firewall held". |
| S16 | [AI agents attempted exploits on our website (incident report)](https://epoch.ai/publications/incident-report-ai-agents-attempted-exploits-on-our-website) | Epoch AI | press | 2026-11-13 | 2026-11-17 | 487 messages and 36,411 calls to the planted API, 4:30–7:30pm PT; impersonated employees by name; no private data accessed; "has not independently verified" which models. |
| S17 | [Our first phase of embedded assessments (RSS entry)](https://openai.com/news/rss.xml) | OpenAI | lab blog | 2026-11-16 | 2026-11-17 | RSS description: embedded assessments with Apollo Research, METR, Transluce and Goodfire. The page itself (openai.com/index/our-first-phase-of-embedded-assessments/) returned 403 to `scripts/fetch_openai.py` with no archived copy; this is stated in the report. |
| S18 | [A Pilot Towards Embedded Evaluations](https://www.apolloresearch.ai/blog/pilot-towards-embedded-evaluations) | Apollo Research | press | 2026-11-16 | 2026-11-17 | Team of six, four months, inside OpenAI; access to training code/data, RL rollouts with reasoning traces, intermediate checkpoints; two public reports; OpenAI may not redact verdicts but may redact evidence it deems sensitive IP; work on OpenAI hardware. |
| S19 | [Form 8-K (Item 5.02) with Ex. 99.1](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000082/nvda-20261111.htm) | NVIDIA Corporation / SEC EDGAR | filing | event 2026-11-11; filed 2026-11-12 | 2026-11-17 | Huang's resignation as President, CEO and director, effective immediately; Kress interim CEO, continues as CFO; Harvey C. Jones chair ("first-ever Chair", Ex. 99.1); internal and external candidates; Q3 FY2027 results Tue 17 Nov ~1:20 p.m. PT; no reason given. |
| S20 | [NVIDIA Board of Directors Establishes National Security and Export Control Oversight Committee](https://nvidianews.nvidia.com/news/nvidia-board-of-directors-establishes-national-security-and-export-control-oversight-committee) | NVIDIA | press | 2026-11-17 | 2026-11-17 | Committee chaired by Suzanne Nora Johnson; National Security Team and Global Trade Compliance Team report directly to it and to the interim CEO. |
| S21 | [Addressing Remote Access to Advanced Semiconductors (IFR, FR Doc. 2026-23529)](https://public-inspection.federalregister.gov/2026-23529.pdf) | Bureau of Industry and Security / Federal Register | regulation | filed for public inspection 2026-11-16 16:15 ET; publication 2026-11-19 (FR public-inspection API) | 2026-11-17 | Licence for data centres providing > 12,000,000 "aggregate TPP" to D:5- or Macau-headquartered firms; 90 days for existing providers; recommender-system exception; new licence requirement for Indonesia, Malaysia, Singapore, Thailand, Brazil; rescinds AI Diffusion Rule ("has never been enforced"); UAE presumption of approval, no licence when the consignee and all end users are approved UAE entities; effective on publication. |
| S22 | [It's the Golden State, not the Wild West: Attorney General Bonta Sues OpenAI Over Cybersecurity Incidents](https://oag.ca.gov/news/press-releases/it%E2%80%99s-golden-state-not-wild-west-attorney-general-bonta-sues-openai-over) | California Attorney General | press | 2026-11-16 | 2026-11-17 | San Francisco Superior Court; failure to adequately secure and monitor testing; public nuisance + Unfair Competition Law; July 2026 Hugging Face attack, over two days, hundreds of agents; "one of at least 80 cyber incidents"; complaint (oag.ca.gov/system/files/attachments/press-docs/complaint-oai-cyber.pdf) seeks abatement, injunction and $2,500 per violation. |
| S23 | [Threat Overview of ARTEX Autonomous Penetration Testing Framework (FLASH-20261113-001)](https://www.ic3.gov/CSA/2026/261113.pdf) | FBI | press | 2026-11-13 | 2026-11-17 | Open-source LLM-driven agentic platform; used since at least August 2026; privileged access in under three hours; > 2,250 downstream tenants; DeepSeek Flash models dominate usage. |
| S24 | [Form S-1/A (Amendment No. 3)](https://www.sec.gov/Archives/edgar/data/2130357/000162828026074338/anthropicpbc-sx1ax3.htm) | Anthropic PBC / SEC EDGAR | filing | 2026-11-17 | 2026-11-17 | 825,000,000 shares at $70.00–78.00; "been approved to list … under the symbol 'ANT'"; $26.0B private placement "at a price per share equal to the initial public offering price". No 424B4 was on EDGAR at check time. |
| S25 | [Free writing prospectus (IPO website)](https://www.sec.gov/Archives/edgar/data/2130357/000162828026072949/anthropicpbc-fwpipowebsi.htm) | Anthropic PBC / SEC EDGAR | filing | dated 2026-11-10; filed 2026-11-12 | 2026-11-17 | Price "expected to be set on November 18th (EST)"; trading "expected to begin … November 19th (EST)". |

Type is one of: `paper`, `lab blog`, `model card`, `leaderboard`, `press`, `filing`,
`regulation`, `documentation`.

---

## 2. Also reviewed, not included

### Opened, in window, verified, but cut for the 5-page budget

| Item | URL | Why it did not make the issue |
|---|---|---|
| Experience Rot (arXiv:2611.20922, 16 Nov) | https://arxiv.org/abs/2611.20922 | Drafted and verified (63% / 100% / 23%; 94 of 97 read-back); cut as the weakest research item for space. Uses six mid-sized open models on synthetic services. |
| One Fabrication Is Enough (arXiv:2611.15102, 11 Nov) | https://arxiv.org/abs/2611.15102 | Drafted and verified (74–82% reversals; ~90% retrieval); cut for space; forecasting domain only. |
| Stress-Testing Sandbagging Detection (arXiv:2611.14950, 11 Nov) + Deceptive Model Organisms (arXiv:2611.20459, 16 Nov) | https://arxiv.org/abs/2611.14950 | Abstract verified (AUC 0.978 → 0.560, 7 of 8 seeds); 3B models on GSM8K; space. |
| Gemini Decision 1 / Decisions API (11 Nov) | https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/ | Verified ($0.10/1M input, 150–250 ms, up to 1,000 questions); drafted as "Also shipped", cut for space. |
| HF Inference Providers route chat models via OpenRouter (16 Nov) | https://huggingface.co/blog/openrouter | Verified (no BYO provider keys for these models, no markup); cut for space. |
| Self-hosted Claude Managed Agents (12 Nov) | https://platform.claude.com/docs/en/release-notes/overview | Verified; cut for space. |
| Tencent Hy4 weights still unreleased (watch item from #12) | https://www.tencent.com/tencent-launches-hy4-joining-the-ranks-of-the-worlds-leading-open-source-ai-models/ | Checked: press release still says "in the coming days"; HF `tencent` org has no new Hy4 repo (newest 7 Nov). Sentence cut for space. |
| EU AI Act Art. 27 FRIA draft template (16 Nov) | https://digital-strategy.ec.europa.eu/en/news/commission-seeks-feedback-draft-template-fundamental-rights-impact-assessment-under-ai-act | Verified (feedback to 15 Jan 2027; obligation from 2 Dec 2027); cut for space. |
| Transluce embedded-assessment pilot (16 Nov) | https://transluce.org/embedded-assessment-pilot-with-openai | Verified (six weeks from early December, unpaid, cannot publish on internal-only models); cut for space. |
| DeepSeek application APIs (13 Nov) | https://api-docs.deepseek.com/updates | Read by harvest ($0.75 per 1,000 searches); lower consequence; space. |
| ChatGPT Wallet (13 Nov) | https://openai.com/index/introducing-chatgpt-wallet/ | Read via archive snapshot (16 Nov) by harvest; consumer feature, US Pro only. |
| OpenAI computer-use for healthcare (16 Nov) | https://openai.com/index/advancing-computer-use-for-healthcare-teams/ | Read directly by harvest; no new model; OpenAI-run scores. |
| OpenAI CSAM classifier + $2M children's-safety pledge (16 and 12 Nov) | https://openai.com/index/strengthening-online-child-safety/ | Read by harvest; effectiveness figures are OpenAI's and partners' own; space. |
| OpenAI–NATO NCIA cyber defence (17 Nov) | https://openai.com/index/strengthening-nato-allied-cyber-defences-ai/ | Read by harvest; OpenAI-only source, no NATO release found. |
| Scale HLE-Diamond (Fable 5.2 72.4%) vs AA (80.2%) | https://labs.scale.com/leaderboard/hle-diamond | Read by harvest; two independent runs disagree in level; space. |
| Scale SWE Atlas v1.1 / HSS / DrugDiscoveryBench / BARC-Bench (11–16 Nov) | https://labs.scale.com/leaderboard | Read by harvest; top entries overlap within CIs, or models tested are a generation old. |
| Fractile Series C, over £500M, UK Sovereign AI (11 Nov) | https://www.gov.uk/government/news/sovereign-ai-and-british-business-bank-invest-in-british-firm-developing-the-next-generation-of-ai-hardware | Read by harvest; space. |
| LangChain $300M Series C at $3B (13 Nov) | https://www.langchain.com/blog/series-c | Read by harvest; lower consequence. |
| Wyden–Neal letter on Nvidia China exports (12 Nov) | https://democrats-waysandmeans.house.gov/sites/evo-subsites/democrats-waysandmeans.house.gov/files/evo-media-document/wyden-neal-nvidia-letter.pdf | Read by harvest; context only. |
| China MFA on the BIS rule (17 Nov) | https://www.mfa.gov.cn/eng/xw/fyrbt/lxjzh/202611/t20261117_12061159.html | Read by harvest; reaction only. |
| llama.cpp / ggml v1.0.0 (13 Nov) | https://huggingface.co/blog/ggml-org/llama-cpp-v1 | Tooling; space. |
| Papers 2611.14996, 2611.19123, 2611.15130, 2611.14912, 2611.21003 (K2-Horizon), 2611.17610, 2611.21538, 2611.19419 and ~30 more | https://arxiv.org/abs/2611.14996 | Abstracts read in the harvest; narrower scope, missing numbers, or weaker transfer. |

### Opened, but outside the window or already covered

| Item | URL | Why it did not make the issue |
|---|---|---|
| Gemini 4 Carbon GA ($2/$10 introductory, 10 Nov) | https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/ | One day before the window |
| MiniMax-H3-Image open weights (33.1B, public 10 Nov) | https://huggingface.co/MiniMaxAI/MiniMax-H3-Image | Public 10 Nov per HF/GitHub timestamps; outside the window; licence needs permission above $1M revenue |
| Terminal-Bench 4.1 regrade (9 Nov) | https://www.tbench.ai/news/terminal-bench-4-1 | Before the window; all 35 agents stay inside their TB 4.0 CIs |
| ARC-AGI-3 Gemini 4 Carbon 99.1% (Provider Adapter) vs 65.1% (standard) (10 Nov) | https://arcprize.org/results/google-gemini-4-carbon | Before the window |
| Leaderboard Hacking (arXiv:2611.14769) | https://arxiv.org/abs/2611.14769 | v1 10 Nov 21:47 UTC, outside the window |
| MAMUBench / Worse Together (arXiv:2610.00583; blog 11 Nov) | https://arxiv.org/abs/2610.00583 | Paper v1 30 Sep |
| NVIDIA independent directors' statement (Joon H. Kim / Wachtell) | https://nvidianews.nvidia.com/news/statement-from-the-independent-members-of-the-nvidia-board | Dated 10 Nov, one day before the window |
| Google buys Crusoe's Wyoming site (#12 "not verifiable") | https://www.crusoe.ai/resources/newsroom/crusoe-wyoming-data-center-campus-update | Primary now confirms it, but dated 6 Nov |
| China CAC unified filing system (#12 "not verifiable") | https://www.cac.gov.cn/2026-11/09/c_1795978604463007.htm | Primary now confirms it went live on 9 Nov; outside the window |
| Anthropic newsroom | https://www.anthropic.com/news | Newest post 10 Nov (roadshow); nothing in window |

### In window, but not verifiable to a primary source

| Item | URL | Why it did not make the issue |
|---|---|---|
| OpenAI "A step toward defining the Standard Model on a lattice" (15 Nov) | https://openai.com/index/step-toward-defining-the-standard-model/ | `fetch_openai.py`: 403 direct + 429 archive on 6 attempts; no matching preprint found on arXiv hep-lat/hep-th |
| Anthropic IPO book "six times oversubscribed" (Reuters via TimesLIVE, 14 Nov) | https://www.timeslive.co.za/news/sci-tech/2026-11-14-investors-flock-to-anthropic-ipo-but-question-durability-of-ai-lead/ | Unnamed sources; no primary |
| Reason for Huang's resignation (NYT/Bloomberg via TechCrunch) | https://techcrunch.com/ | Not in NVIDIA's filings; press only |
| OpenAI $11B round at $1.25T (#12 lead) | EDGAR full-text search, Form D | Still no OpenAI Form D |
| Anthropic $3.4B gas turbines (#12 lead) | S-1/A No. 3 | Not in the filing |
| Microsoft enabling Claude by default for UK Copilot tenants (#12 lead) | https://learn.microsoft.com/en-us/copilot/microsoft-365/connect-to-ai-subprocessor | Public page still says "disabled by default" |
| Australia frontier-AI safeguards (#12 lead) | https://www.minister.defence.gov.au/media-releases/2026-11-10/new-australian-ai-safety-security-protections | Connection failure; also dated 10 Nov |
| "Pax Silica" San Francisco Declaration (~15 Nov) | https://www.state.gov/pax-silica | state.gov 403; aggregator only |
| Tencent Hy4 Flash on OpenRouter (16 Nov) | https://openrouter.ai/api/v1/models | Listing only, no Tencent page |
| ERNIE 5.5 Flash Preview, Ling 3.2 Flash (OpenRouter listings) | https://openrouter.ai/api/v1/models | HF repos not public; no lab page |
| Nebius $40B 2027 capex | https://assets.nebius.com/ | Figure not in the Q3 PDF; earnings-call relay only |

---

## 3. Method

- **Window:** the seven days ending 2026-11-17, inclusive (11–17 November).
- **Beats swept:**
  - Releases: Google blog and Gemini API changelog, Anthropic news and release notes, Qwen (site API, QwenCloud docs), Thinking Machines, Meta developer blog, Mistral, DeepSeek docs, x.ai and docs.x.ai, NVIDIA, Cohere, the HF API by creation date for ~25 orgs, HF trending, OpenRouter models API, and OpenAI via `news/rss.xml` plus `scripts/fetch_openai.py`.
  - Research: arXiv cs.CL/cs.LG/cs.AI/cs.CV past-week listings (3,880 IDs), HF daily papers 11–17 Nov, and lab research pages (DeepMind, Anthropic, alignment.anthropic.com, METR, Apollo, UK AISI, MSR, Ai2, Meta).
  - Benchmarks: the AA leaderboard (embedded JSON) and methodology, the Vals Index, Terminal-Bench 4.0 and Legal Research pages, the Epoch ECI CSV and incident report, Scale Labs, tbench.ai, ARC Prize, METR, UK AISI and CAISI.
  - Industry and policy: SEC EDGAR (curl with a generic UA), Federal Register public-inspection API, bis.gov, oag.ca.gov, ic3.gov, nvidianews, gov.uk, the EU digital-strategy site, China MFA, and Gulf sources (HUMAIN, SDAIA, G42, MGX, aawsat, WAM).
- **Process:** four research sub-agents ran the harvest in parallel. The compiler then re-read every figure, identifier and date in the report from its primary on 2026-11-17 with curl, using string checks on the downloaded page, the arXiv HTML or the PDF. Vendor numbers are labelled as the vendor's own. AA, Vals and Epoch figures are independent.
- **Gulf/MENA:** nothing new from HUMAIN, SDAIA, G42 or MGX in the window. The regional angle this week is the UAE carve-out in the BIS rule (S21).
- **Left out for lack of verification:** the OpenAI lattice-physics post, the IPO oversubscription figures, the reason for Huang's resignation, and the #12 leads still without primaries (see the table above).
- **Known gaps:**
  - Unreachable: openai.com pages for embedded assessments and the Standard Model post (403, no archive), arena.ai (403), state.gov (403), minister.defence.gov.au (no connection), x.com (402), Bloomberg/FT (paywall).
  - NVIDIA's Q3 FY2027 results were due at ~21:20 UTC on 17 Nov, after this issue was built.
  - Anthropic had not priced its IPO when EDGAR was last checked (no 424B4).
  - Papers submitted from the afternoon of 16 Nov onward appear in arXiv's 18 Nov listing and were not visible.
