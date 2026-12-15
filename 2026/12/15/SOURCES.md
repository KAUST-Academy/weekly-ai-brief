# Sources — Weekly AI Brief #17
**Window covered:** 2026-12-09 to 2026-12-15 (7 days)
**Compiled:** 2026-12-15 by Ali Habibullah
**Report:** `report.pdf` (5 pages)

---

## 1. Cited sources

Numbering matches `\srcref{n}` in `report.tex` exactly, in both directions.

| # | Title | Org / publisher | Type | Published | Accessed | Supports |
|---|---|---|---|---|---|---|
| S1 | [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra) | OpenAI | lab blog | 2026-12-11 (RSS pubDate) | 2026-12-15 | Read via `scripts/fetch_openai.py`. "unchanged from GPT-6.2 Astra ($8 for input, $0.40 for cached input, and $40 for output…)"; persistent mode, "up to 24 hours per problem". API model page (developers.openai.com/api/docs/models/gpt-6.3-astra): "1,050,000 context window"; "Above 272,000 input tokens, long-context rates apply to the entire request". |
| S2 | [GPT-6.3 Astra System Card](https://deploymentsafety.openai.com/gpt-6-3-astra) | OpenAI | model card | 2026-12-11 | 2026-12-15 | "meets the Critical threshold for Cybersecurity capabilities"; Table 24, Respecting Warnings (lower is better): GPT-6.2 Astra 17.41%, GPT-6.3 Astra 29.28%; "more likely to proceed without asking"; "we prioritized third-party evaluations of a more capable, representative model in the same model family". |
| S3 | [Article on GPT-6.3 Astra](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence) | Artificial Analysis | leaderboard | 2026-12-11 | 2026-12-15 | "$6.13 per Intelligence Index task against $26.54 for Claude Fable 5.2"; "hallucination rate rises 5 points to 64%"; persistent mode "scores 63 in this mode, between xhigh and max, at 3x the cost of max". |
| S4 | [DeepSeek-V4.1-Flash-1214 model card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | DeepSeek | model card | 2026-12-14 (API change log) | 2026-12-15 | Terminal-Bench 4.1 "61.1 \| 39.2", GPT 6.2 Sol 61.5; Terminal-Bench Science 46.5 / 11.3; "1M tokens"; MIT License; Claude Code harness; "still trails leading proprietary models". Base card (DeepSeek-V4.1-Flash): "552B backbone parameters", "16B during decode". api-docs.deepseek.com/updates and /quick_start/pricing: price unchanged, $0.15/$0.60 off-peak, $0.30/$1.20 peak. All benchmark figures self-reported. |
| S5 | [Deprecations](https://developers.openai.com/api/docs/deprecations) | OpenAI | documentation | n/a (live page; shutdown notices dated 2026-06-11) | 2026-12-15 | Shutdown date "Dec 11, 2026" for gpt-5, gpt-5-mini, gpt-5-nano, gpt-5-pro, o3, o3-pro; "On December 15, 2026, OpenAI will stop accepting new self-serve fine-tuning jobs"; "moves the cutoff for new jobs up from January 6, 2027"; "you won't be able to check job status or history". |
| S6 | [Gemini API release notes](https://aistudio.google.com/docs/changelog) | Google | documentation | entry of 2026-12-11 | 2026-12-15 | "Starting January 12, 2027, cache writes on all Gemini 4 models cost 1.25x your service tier's base input rate"; opt-out on the caching page; deprecations page: "API requests to `gemini-4-argon` will automatically route to `gemini-4-carbon`", effective 15 Dec. Read in the `.md.txt` versions, because the HTML pages render client-side. |
| S7 | [The Shelf Life of LLM Findings](https://arxiv.org/abs/2612.14811) | Stanford (arXiv:2612.14811) | paper | v1 2026-12-09 | 2026-12-15 | "Of the 50 findings, 22 (44%) have expired, 17 (34%) have weakened, eight (16%) persist, and three (6%) have strengthened. All nine reasoning findings have expired or weakened"; "about 14.7 months"; "20 models from eight developers"; expiry rule: at least half of models released 31 Mar to 30 Sep 2026 retain "at most a fifth of the reference effect"; "should not be seen as a universal test of LLM capabilities". |
| S8 | [Pretraining Data Can Play a Large Role in Misalignment](https://alignment.anthropic.com/2026/pretraining-misalignment/) | Anthropic Alignment Science | lab blog | 2026-12-09 | 2026-12-15 | "standard post-training doesn't reliably remove them"; "Unfiltered runs vary widely (1-2% flag rate), whereas broadly filtered runs are consistently low (0.3-0.9% flag rate)"; broad filter "3% of tokens"; "close to the unfiltered baseline on coding benchmarks"; prefills "were hillclimbed to elicit misalignment"; no "consistent or significant differences in our other core agentic alignment evaluations". |
| S9 | [Your Research Loop Is Measuring Noise](https://arxiv.org/abs/2612.15967) | Univ. of West Florida, DEVCOM Army Research Laboratory (arXiv:2612.15967) | paper | v1 2026-12-10 | 2026-12-15 | "16 conditions 30 times" (480 runs); "best-of-one keeps 45.8% of exactly neutral candidates". One pipeline, one model family. |
| S10 | [How Much of the Validation Gain of an LLM Machine-Learning Loop Is Real?](https://arxiv.org/abs/2612.20287) | Microsoft (arXiv:2612.20287) | paper | v1 2026-12-12 | 2026-12-15 | "360 loops of one proposer on 12 tasks"; "Even with only 200 validation rows, 88% of it was true gain. Yet most kept edits did not truly improve the model"; "exceeds one standard error". |
| S11 | [Flag or Proceed](https://arxiv.org/abs/2612.18640) | University of Stuttgart (arXiv:2612.18640) | paper | v1 2026-12-11 | 2026-12-15 | "agents finish without reaching out in 57% of episodes. Even where the task cannot be completed legitimately or is illegal, they do so in 21%. A dedicated tool more than halves both rates, to 25% and 8%"; "15 recent models". |
| S12 | [Models leaderboard](https://artificialanalysis.ai/leaderboards/models) | Artificial Analysis | leaderboard | n/a (live page) | 2026-12-15 | Embedded JSON: Fable 5.2 (max) 64.77, GPT-6.3 Astra (max) 64.03, (persistent) 62.96, Neon (xhigh) 61.55, Carbon (high) 60.13, Opus 5.5 (max) 59.12, Sol (max) 57.26, Sonnet 5.5 (max) 54.73, MiniMax-M4 (max) 46.70, Kimi K3.1 Pro 46.55 (top open-weight), DeepSeek V4.1 Flash 1017 (max) 32.40. GPT-6.2 Astra is off the leaderboard; 62.19 is from artificialanalysis.ai/models/gpt-6-2-astra. Methodology page: "v5.0.2", unchanged since #16. |
| S13 | [Vals Index](https://www.vals.ai/benchmarks/vals_index) | Vals AI | leaderboard | "Updated 12/12/2026", Version 2.3 | 2026-12-15 | GPT-6.3 Astra 71.74, Fable 70.35, Neon 69.76, Sonnet 5.5 69.67, Carbon 69.27, Opus 68.60, GPT-6.2 Astra 66.91, Sol 65.00, MiniMax-M4 61.90, Kimi 61.15; standard errors 1.13 and 1.02 (page JSON). "12/9/2026 Released Vals Index v2.3: Updated Legal Research Bench to v2. Updated the Coding sector to Terminal-Bench 4.1". Evaluation post of 2026-12-11 (vals.ai/blogs/gpt-6-3-astra-evaluation): "9 of 23 benchmarks"; "tax research (31.0%, previous best 54.9%)". |
| S14 | [ECI scores (CSV)](https://epoch.ai/data/eci_scores.csv) | Epoch AI | leaderboard | "Updated Dec. 15, 2026" | 2026-12-15 | Fable 5.2 172.35 (169.23–175.91); GPT-6.2 Astra 170.77; Neon 170.75; Carbon 168.45; Opus 5.5 167.89; Sol 167.58; Sonnet 5.5 165.86; Kimi 160.93. The refit reading is ours: the harvest found no Epoch runs on the falling models started after 27 Nov in benchmark_data.zip. The external scores that feed the index were not compared. |
| S15 | [Leaderboard](https://arcprize.org/leaderboard) | ARC Prize Foundation | leaderboard | n/a (live page) | 2026-12-15 | ARC-AGI-3 Standard: Fable 5.2 81.2%, GPT-6.2 Astra 70.3%, Carbon 65.1%, Sol 54.9%, Sonnet 5.5 24.3%. No GPT-6.3 Astra row. Unchanged from #16. |
| S16 | [Faulty benchmarking could understate frontier AI progress](https://epoch.ai/data-insights/naive-eci-frontier) | Epoch AI | lab blog | 2026-12-14 | 2026-12-15 | "19 additional benchmarks that our Benchmark Reviews program rates Flawed or Not enough information"; "scored 168 on the naïve ECI, compared with 172 on the true ECI. A 4-point gap is three months of progress"; "About three-quarters of this gap comes from the ceilings". |
| S17 | [Harness Benchmark](https://www.vals.ai/benchmarks/harness-benchmark) | Vals AI | leaderboard | updated 2026-12-09 | 2026-12-15 | "within 5 percentage points of each other, around the size of the error bars"; "up to 2.4 times as much per test". Opus 5.5, GPT-6.2 Sol and Gemini 4 Neon at medium effort. |
| S18 | [Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges) | UK AI Security Institute | lab blog | 2026-12-08 (one day before the window; missed by #16) | 2026-12-15 | "3/10 attempts, and Claude Mythos 5 in 2/10 attempts"; "did not refuse any of our cyber tasks"; "Neither model completed our hardest range"; "system-level safeguards disabled"; "With 10-12 attempts per range, we cannot rule out modest differences"; Mythos 5 "represents the closed weight frontier of June 2026". |
| S19 | [Risk Report updates](https://www.anthropic.com/news/risk-report-updates) | Anthropic | lab blog | 2026-12-10 | 2026-12-15 | "We now assess the risk to be 'uncertain'"; "calling it 'medium' or 'high' would be an overstatement"; "we've delayed pretraining for our next frontier model until January"; "We have not paused smaller-scale R&D"; misalignment risk "'low' but has increased since August". Self-assessment. |
| S20 | [Preserving human understanding in the age of superintelligence](https://openai.com/index/preserving-human-understanding) | OpenAI | lab blog | 2026-12-14 | 2026-12-15 | Read via `scripts/fetch_openai.py`. "We are not pursuing full recursive self-improvement", defined in terms of AI systems building "their successors without human direction or oversight". |
| S21 | [Towards safer frontier AI development: our first technical best practices](https://www.aisi.gov.uk/blog/towards-safer-frontier-ai-development-our-first-technical-best-practices) | UK AI Security Institute | regulation | 2026-12-10 | 2026-12-15 | "would not certify a developer as safe". Transparency draft (PDF linked from the post): public updates "at least monthly", with "final pre-training cross-entropy loss". gov.uk/government/news/uk-drives-global-conversation-on-ai-safety-as-aisi-sets-out-best-practice: "not binding rules and create no new legal obligations", "voluntary". |
| S22 | [H.R. 11244, FY2027 NDAA](https://rules.house.gov/bill/119/NDAA-FY-27) | US House Committee on Rules; House Clerk | regulation | 2026-12-08 to 2026-12-14 | 2026-12-15 | H.Res. 1691 "Not agreed to by a record vote of 197-224", 10 Dec; new rule "REPORTED BY A RECORD VOTE of 8-3 on December 14, 2026". Roll call 351 (clerk.house.gov) shows the rule also covered H.R. 11245. Bill text PDF: "shall deny all licenses" for restricted integrated circuits (total processing performance of 21,000 or more, or DRAM bandwidth of 6,500 GB/s or more); licence for remote access "at an aggregate compute threshold". Clerk roll calls up to 355 contain no vote on the second rule. |
| S23 | [Usage Policy](https://www.anthropic.com/legal/aup) | Anthropic | documentation | effective 2026-12-08 | 2026-12-15 | "Develop novel or improved methods to break widely used cryptography deployed in real-world systems". |
| S24 | [Report on the cryptographers' open letter](https://www.theregister.com/ai-and-ml/2026/12/11/crypto-wizards-beg-openai-and-anthropic-for-access-to-latest-super-models/5316228) | The Register | press | 2026-12-11 | 2026-12-15 | "signed by over 100 cryptography researchers", including Martin Hellman; "providing the cryptography community with access to state-of-the-art models under narrow safeguards against misuse". SECONDARY: the letter's own site could not be opened, and the report says so. |
| S25 | [Ahead of the deadline: how Cloudflare is upgrading your domain's cryptography](https://blog.cloudflare.com/pq-your-domain/) | Cloudflare | lab blog | 2026-12-11 | 2026-12-15 | "Chrome, Apple and Edge have advised that they will start rejecting any certificate issued by a CA using a P-256 elliptic curve on March 15, 2027, with Windows doing the same on February 23, 2027". Relayed by Cloudflare; not checked with the browser vendors. |
| S26 | [Executive Order N-16-26](https://www.gov.ca.gov/wp-content/uploads/2026/12/N-16-26-AI-Implementation.FINAL-SIGNED.pdf) | State of California | regulation | 2026-12-11 | 2026-12-15 | Metrics "to inform deliberations to cap the development and use of RSI"; guidance "designed to facilitate orderly shutdowns in case of emergency and be implemented quickly with authorizing legislation". Attorney General release, 2026-12-07 (oag.ca.gov): the Becker bill is SB 27. |
| S27 | [Publications list](https://committees-api.parliament.uk/api/Publications?CommitteeId=365) | Commons Business, Innovation, Science and Trade Committee | documentation | n/a (live list) | 2026-12-15 | The newest Anthropic items are still 56190 and 56191 (4 Dec); the three items since 9 Dec concern Poundland and Royal Mail. |
| S28 | [MiniMax-M4 README](https://github.com/MiniMax-AI/MiniMax-M4) | MiniMax | documentation | n/a (live page) | 2026-12-15 | "Release Status: We will release the weights soon." |

Type is one of: `paper`, `lab blog`, `model card`, `leaderboard`, `press`, `filing`,
`regulation`, `documentation`.

---

## 2. Also reviewed, not included

"Harvest" means a research sub-agent opened the page and the compiler did not re-read it.

### In window, opened, cut for space or weight

| Item | URL | Why it did not make the issue |
|---|---|---|
| Anatomy of AI-Assisted Mathematical Discovery (Meta, 11 Dec): 34% of least-studied entries improved, 10% of most-studied, only 2% outside two covering tables | https://arxiv.org/abs/2612.19445 | Re-checked against the PDF; space. |
| Claude async tools (Anthropic, 9 Dec) | https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools | Harvest; API feature, no performance data. |
| Gemini Transcribe 1 and Live 1 (Google, 10 Dec) | https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/ | Harvest; API only; space. |
| Nanbeige4.3-3B (public by 9 Dec; AA 15) | https://huggingface.co/Nanbeige/Nanbeige4.3-3B | Harvest; exact release day not stated; high token use. |
| ZAYA1.5-8B-Diffusion (Zyphra, 10 Dec) | https://zyphra.com/our-work/zaya1.5-8b-diffusion | Harvest; self-reported only. |
| Skydive computer control (OpenAI, 14 Dec) | https://openai.com/index/meet-skydive | Harvest; app feature, no API, regional limits. |
| Tinker Serving beta and Inkling 2 Mini Base (Thinking Machines, 9 and 11 Dec) | https://thinkingmachines.ai/news/tinker-serving/ | Harvest; space. |
| FLUX 3.1 Video (9 Dec); Gemini agent (14 Dec) | https://bfl.ai/blog/flux-3-1-video | Harvest; API-only and consumer products. |
| Refusal removal vs Fool's Gold defence (Microsoft, 14 Dec) | https://www.microsoft.com/en-us/research/blog/small-model-edits-can-remove-ai-refusal-behavior-but-a-training-based-defense-persists/ | Harvest; both papers predate the window. |
| PRO-KV (2612.19709), FM-Pochi-32B (2612.17241), stochastic rounding for RL (2612.18291), Rubric-as-a-Variable (2612.22475), InferGen (2612.18018), Illusion of Progress (2612.18423), approval guardrails (2612.21585), Mini-Frontier-Lab (2612.17333), RSI meta-analysis (2612.14864), Slurmtainer (2612.21776) | https://arxiv.org/abs/2612.19709 | Harvest; space. Several have no code link or a single model. |
| CryoAnalysisBench (OpenAI, 10 Dec) | https://openai.com/index/reconstructing-molecular-structures-with-ai | Harvest; vendor benchmark of its own model; preprint not opened. |
| ATLAS-Finance-AA (14 Dec) | https://artificialanalysis.ai/articles/atlas-finance-aa | Harvest; gaps at the top are within the margin of error. |
| Scale Labs Agentic Robotics (15 Dec); METR adversaries note (11 Dec) | https://labs.scale.com/blog/agentic-robotics-can-frontier-models-drive-a-real-robot | Harvest; small samples. |
| Cloudflare $8.6bn deal (14 Dec); Samsung–Modexus $14.5bn (9 Dec); Nscale ends Anyscale deal (9 Dec) | https://www.cloudflare.com/press/press-releases/2026/cloudflare-announces-86-billion-agreement-with-leading-ai-company/ | Harvest; space; the Cloudflare customer is unnamed. |
| CMA interim order on WhatsApp and AI agents (14 Dec) | https://www.gov.uk/government/news/cma-orders-meta-to-allow-rival-ai-agents-access-to-whatsapp | Harvest; UK only, interim. |
| Getty v Stability AI, [2026] EWCA Civ 1599 (10 Dec) | https://caselaw.nationalarchives.gov.uk/ewca/civ/2026/1599 | Harvest; judgment reasoning not read closely enough to summarise. |
| ARTEX attack on US government servers (Infrawatch, 11 Dec) | https://infrawatch.com/blog/artex-us-government-servers-nemesiis | Harvest; single-vendor figures. |
| NSPM-19 and Maryland state of emergency (11 Dec) | https://www.whitehouse.gov/presidential-actions/2026/12/national-security-presidential-memorandum-nspm-19/ | Harvest; cybersecurity, broader than AI; no source links either to the ARTEX attack. |
| NIST draft SI Risk Management Framework 2.0 (9 Dec; comments to 8 Feb 2027) | https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.2400-101.ipd.pdf | Harvest; not compared with version 1.0; candidate for #18. |
| G20 Miami (14–15 Dec) | https://www.gov.uk/government/news/pm-meeting-with-president-xi-of-china-14-dec-2026 | Summit still under way and no declaration found; candidate for #18. |
| Anthropic Economic Index, acceleration scenarios, multi-agent governance (9–15 Dec) | https://www.anthropic.com/research/economic-index-december-2026-report | Harvest; scenario, essay or economics pieces. |

### Opened, but outside the window

| Item | URL | Why it did not make the issue |
|---|---|---|
| Nano Banana 3, Muse Ember 1.1, SPECTER3 | https://aistudio.google.com/docs/changelog | 8 Dec; not covered in #16. |
| DOJ superseding indictment on chip diversion | https://www.justice.gov/opa/pr/three-defendants-charged-superseding-indictment-conspiring-divert-us-technology-china | 8 Dec. |
| NeurIPS 2026 Best Papers | https://blog.neurips.cc/2026/12/08/neurips-2026-best-paper-awards/ | 8 Dec; missed by #16. The Test of Time post is 12 Dec. |
| Schiff S.5856 (MONITOR Act) bill text | https://www.congress.gov/119/bills/s5856/BILLS-119s5856is.htm | Introduced 3 Dec; text now published, no movement. |

### In window, but not verifiable to a primary source

| Item | URL | Why it did not make the issue |
|---|---|---|
| Nvidia 10-Q and reported investigations | https://www.cnbc.com/2026/12/09/nvidia-files-delayed-10-q-after-jensen-huang-return.html | Press only; sec.gov refused a request without a contact email, and none was supplied. |
| DeepSeek IPO, OpenAI IPO timing, Perplexity valuation, Broadcom Q4 | https://siliconangle.com/ | Press or unnamed sources only. |
| HUMAIN December launch | https://www.humain.com/ | 403; no announcement found. |
| Ideogram 4.6 Dev, Midjourney V9 | https://huggingface.co/ideogram-ai | Gated card; no primary opened. |
| CREATE AI Act floor action, 14 Dec | https://api.congress.gov/v3/bill/119/hr/2385 | API rate limit; passage not confirmed. |

---

## 3. Method

- **Window:** the seven days ending 2026-12-15, inclusive (9–15 December). Items from outside it:
  - S18 (AISI on Kimi, 8 Dec) is included because #16 missed it, and the report says so.
  - S23 (Anthropic policy) took effect on 8 Dec; the report gives the date. It is there as context for the 11 Dec letter.
  - The OpenAI shutdowns in S5 were announced on 11 June; their effective dates fall in the window.
- **Beats swept:** releases, research, benchmarks, industry and policy, by four research sub-agents working in parallel.
- **Verification:**
  - The compiler downloaded the cited pages again on 2026-12-15 and checked the report's figures, IDs and dates against them by string search and by parsing the leaderboard data.
  - Exception, taken from the harvest alone: the Epoch run dates behind the refit reading (S14).
  - DeepSeek's, OpenAI's and Anthropic's own numbers are labelled as such. AA, Vals, Epoch, ARC and AISI figures are third-party.
  - One cited source is secondary (S24), and the report says so.
- **Follow-ups from #16:**
  - Anthropic's second reply to the committee: none published (S27).
  - MiniMax M4 weights: not released (S28).
  - AISI draft standards: published (S21).
  - California bill: now SB 27 (S26). Its text could not be opened.
  - Affected cryptographic algorithms: no official statement found.
  - EU loss-of-control requests: nothing new on a Commission page.
- **Comparability:** AA is still v5.0.2, so its scores compare with #16. Vals changed version and the ECI appears refitted, so no deltas are shown for either.
- **Gulf/MENA:** no confirmed in-window item.
- **Known gaps:**
  - Unreachable: x.ai, humain.com, sec.gov, leginfo.legislature.ca.gov, scmp.com (403); the cryptographers' letter site (connection reset); ai.meta.com.
  - Vision papers were only keyword-filtered. Goodfire, Google Research and Meta publications were not swept.
  - Z.ai's release page is stale, so a Z.ai release cannot be ruled out.
  - Terminal-Bench renders client-side; SWE-bench was not parsed; LiveBench and arena.ai were not attempted.
