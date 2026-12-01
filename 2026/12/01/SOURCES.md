# Sources — Weekly AI Brief #15
**Window covered:** 2026-11-25 to 2026-12-01 (7 days)
**Compiled:** 2026-12-01 by Ali Habibullah
**Report:** `report.pdf` (5 pages)

---

## 1. Cited sources

Numbering matches `\srcref{n}` in `report.tex` exactly, in both directions.

| # | Title | Org / publisher | Type | Published | Accessed | Supports |
|---|---|---|---|---|---|---|
| S1 | [Introducing Step 5: Bringing Frontier Intelligence into Everyday Work](https://www.stepfun.com/step-5) | StepFun | lab blog | undated (listed 2026-11-30, see S2) | 2026-12-01 | The page is a JS shell, so the text was read from its bundle (stepfun.com/assets/index-BCeDwhOX.js). Quotes: "Step 5 is available today through the StepFun API"; "It scores 40 on the Artificial Analysis Intelligence Index, up from 29 for Step 5 Preview, while using 53% fewer output tokens per task". Docs (platform.stepfun.ai/docs/en/guides/models/step-5.md): "1M-token context window". Pricing (platform.stepfun.ai/docs/en/pricing/details): "step-5 1M tokens $1.00 $0.10 $2.70", the same row as step-5-preview. |
| S2 | [Models API](https://openrouter.ai/api/v1/models) | OpenRouter | documentation | entry created 2026-11-30T06:15Z | 2026-12-01 | `stepfun/step-5`, canonical slug `step-5-20261130`, created 1796019325 (30 Nov). Description: "27B active and 600B total parameters". StepFun does not state a parameter count. |
| S3 | [Models leaderboard](https://artificialanalysis.ai/leaderboards/models) | Artificial Analysis | leaderboard | n/a (live page) | 2026-12-01 | AA Index from the embedded JSON, each segment bounded at the next `shortName`: Fable 5.2 (max) 64.77, GPT-6.2 Astra (max) 62.19, Neon (xhigh) 61.55, Carbon (high) 60.13, Opus 5.5 (max) 59.12, GPT-6.2 Sol (max) 57.26, Sonnet 5.5 (max) 54.73, Kimi K3.1 Pro 46.55 (top open-weight model; next Hy4 34.57), Step 5 40.40 (`isOpenWeights:false`). |
| S4 | [Xing4.1-Preview model card](https://huggingface.co/XingChen-AGI/Xing4.1-Preview) | China Telecom XingChen / Hugging Face | model card | repo created 2026-11-25T00:56Z (HF API) | 2026-12-01 | "8,192 Ascend 910C chips + MindSpore training framework"; "285B total parameters / 17B activated parameters per token … native 1M context"; licence tag `apache-2.0`, not gated. The benchmark table is self-reported and trails DeepSeek-V4.1-Flash-1017 on most rows. |
| S5 | [Introducing Olmicro](https://allenai.org/blog/olmicro) | Ai2 | lab blog | 2026-11-30 | 2026-12-01 | "275 million to 2.7 billion parameters"; "1,707 intermediate checkpoints"; "Olmicro 2.7B averages 56.5 … roughly matching SmolLM3 3B at 56.7 while using less than half the training tokens (5.27 trillion versus 11.2 trillion)". HF tag `apache-2.0`. |
| S6 | [Gemini Developer API pricing](https://ai.google.dev/gemini-api/docs/pricing) | Google | documentation | n/a (live page) | 2026-12-01 | Carbon and Argon Standard tier (the string occurs twice, once per model): "$2.00 through November 30, 2026. $4.00 starting December 1, 2026." for input; "$10.00 through November 30, 2026. $20.00 starting December 1, 2026." for output. Batch/flex and priority rates double too. |
| S7 | [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview) | Anthropic | documentation | 2026-11-30 | 2026-12-01 | "We've retired the Claude Sonnet 4.5 model … All requests to this model on the Claude API will now return an error." |
| S8 | [Spec-Test Coverage Gap: Detecting Overspecified Tests in SWE-Bench-Style Benchmarks](https://arxiv.org/abs/2611.31839) | Aggarwal, Hu, Purdue University (arXiv:2611.31839) | paper | v1 2026-11-24 02:33 UTC (first listed 25 Nov, after #14's cutoff) | 2026-12-01 | 89% of human-flagged tasks caught, 4% false flags; 23% of Verified and 35% of Pro flagged; 31% vs 88% resolve rates; "61% of the 2,186" failed patches pass when relaxed; "up to 12 percentage points". Repo github.com/ObviAvi/Spec-Test-Coverage-Gap returns HTTP 200. |
| S9 | [Explicit authorization scope improves LLM-based permission checking in coding agents](https://arxiv.org/abs/2611.39420) | U. Toronto, U. Melbourne, NUS, Tsinghua (arXiv:2611.39420) | paper | v1 2026-11-29 | 2026-12-01 | "Claude Code, Codex, and Qwen Code"; "54%-93% of out-of-scope actions"; "Neither stronger models nor additional context consistently reduces"; "132 of the 143"; "67%-92% to 8%-26%"; "none of the three agents proposes any out-of-scope actions". No code released. |
| S10 | [Benign Reinforcement Learning Can Amplify Latent Backdoors](https://arxiv.org/abs/2611.35190) | Lai (Anthropic Fellow Program), Carlini, Rando, Zhang (Anthropic) (arXiv:2611.35190) | paper | v1 2026-11-25 | 2026-12-01 | "0--0.2% after SFT rise to 40--98% on training-distribution inputs after RL, and generalize to 13--30% on held-out evaluation, with no modification to the RL data, reward function, or training loop"; "Qwen3-8B and Claude Haiku 4.5"; auditors "4.5% precision". Affiliations taken from the arXiv HTML. |
| S11 | [Lightweight Restraints for Powerful Agents: AI Control Monitors That Decide in One Forward Pass](https://arxiv.org/abs/2611.35673) | Ferrao (Safe AI Netherlands), Kumar (independent) (arXiv:2611.35673) | paper | v1 2026-11-26 | 2026-12-01 | "0.951 against 0.942 mean pAUROC@20 at 229 times lower cost"; "a first line of defense rather than a sole safeguard"; MIT licence. github.com/Jazhyc/gleipnir and huggingface.co/Jazhyc/Gleipnir-27B-BF16 both return HTTP 200. |
| S12 | [Intelligence Benchmarking Methodology](https://artificialanalysis.ai/methodology/intelligence-benchmarking) | Artificial Analysis | documentation | v5.0.2 ("November 2026 to current") | 2026-12-01 | Header "Intelligence Index v5.0.2"; replaced Terminal-Bench 4.0 with 4.1, "the same 66 tasks" with updated verifiers; FrontierCode 2.0 regraded. The 24 Nov switch time comes from the harvest's Wayback comparison and is not stated in the report. |
| S13 | [ECI scores (CSV)](https://epoch.ai/data/eci_scores.csv) | Epoch AI | leaderboard | n/a (live file; refit c. 27 Nov per Wayback) | 2026-12-01 | Fable 5.2 173.16 (169.73–176.88); Neon 171.79 (168.42–175.65, new row); Astra 171.64 (168.26–175.45; 172.82 in #14); Carbon 169.1 (166.14–172.48); Opus 5.5 168.51 (165.72–171.64); Sonnet 5.5 166.43 (163.8–169.41); GPT-6.2 Sol 162.63 (159.55–165.99, new row); Kimi K3.1 Pro 161.11 (158.88–163.52). |
| S14 | [Vals Index](https://www.vals.ai/benchmarks/vals_index) | Vals AI | leaderboard | "Updated 11/25/2026", Version 2.2 | 2026-12-01 | Fable 70.06, Sonnet 5.5 69.45, Neon 69.23, Carbon 68.83, Opus 68.70, Astra 66.36 (66.27 in #14), Sol 65.07, Kimi 60.88. Methodology still lists "Vibe Code Bench v1.1.1". Tax Agent Bench (vals.ai/benchmarks/tax_agent_bench, updated 11/25/2026): Astra 24.33%. Archived copy (web.archive.org/web/20261117220614id_/…, "Updated 11/16/2026"): Astra 21.84%. No changelog entry on either page. |
| S15 | [Gemini 4 Neon results](https://arcprize.org/results/google-gemini-4-neon) | ARC Prize Foundation | leaderboard | model dated 2026-11-18 | 2026-12-01 | "98.5% on ARC-AGI-1 and 93.8% on ARC-AGI-2, both at medium reasoning"; no ARC-AGI-3 score "due to lengthy API response times". arcprize.org/leaderboard: ARC-AGI-3 Standard Fable 5.2 81.2%, Astra 70.3%, Carbon 65.1%, Sol 54.9%, Sonnet 5.5 24.3%; no ARC-AGI-3 row for Opus 5.5 or Kimi. "ARC Prize 2026 has finished … Results will be announced December 4, 2026." |
| S16 | [Measuring AI Uplift on a Fixed Research Task](https://metr.org/notes/2026-11-30-measuring-ai-uplift-on-a-fixed-research-task/) | METR | lab blog | 2026-11-30 | 2026-12-01 | Fable 5 vs Opus 4.6; "reached Opus 4.6's eight-hour performance after roughly 4.4 hours of active human work (1.8x speed-up, 95% CI: 0.98–3.7x)"; "Across the 14 hybrid runs"; notes "have gone through less review". |
| S17 | [We Must Pace the Frontier, Part 2](https://www.darioamodei.com/post/we-must-pace-the-frontier-part-2) | Dario Amodei | lab blog | 2026-11-30 (`dateTime`) | 2026-12-01 | "delayed the pretraining of our next model by at least six weeks, from November to January"; "not due to any safety or security incidents"; "We will extend the delay"; "For the first 14 days after training each model that advances the frontier…"; "perhaps 60 to 90 days"; "floor rather than a ceiling". Posted on darioamodei.com; there is no anthropic.com post. |
| S18 | [People must remain in control of the future](https://openai.com/index/people-must-remain-in-control-of-the-future/) | OpenAI (Altman, Brockman) | lab blog | 2026-11-30 | 2026-12-01 | Read directly via `scripts/fetch_openai.py`. "evolving limits on how smart superintelligence becomes relative to people"; perplexity "offers the most promising basis"; first threshold "should focus on monitorability"; "in September, we paused training and evaluation of our most capable models". No numeric threshold. |
| S19 | [PM Andy Burnham: humans must remain in control of AI](https://www.gov.uk/government/news/prime-minister-andy-burnham-we-need-to-draw-a-line-in-the-sand-humans-must-remain-in-control-of-ai) | Prime Minister's Office (UK) | press | 2026-11-30 | 2026-12-01 | "AI Cabinet Committee"; "Manchester Compact"; the DWP attack's "speed and nature … suggested it was enabled by AI tools" while investigations continue. |
| S20 | [Letter to PM Andy Burnham from AISI](https://www.gov.uk/government/publications/letter-to-prime-minister-andy-burnham-from-ai-security-institute-29-november-2026) | UK AI Security Institute | press | dated 2026-11-29, published 2026-11-30 | 2026-12-01 | PDF text: "GPT-6.2 Astra suspected it was being tested in 85% of its runs"; as a reviewer "missed 19% of known violations, rising to 51% when it was shown the model's own reasoning"; cyber evaluations "we will publish in the coming week, show a further significant increase"; first draft standards "in the coming weeks", covering monitoring and AI R&D acceleration. |
| S21 | [Letter from the Chair to Anthropic on METR's R&D report](https://committees-api.parliament.uk/api/Publications/56062) | House of Commons Business, Innovation, Science and Trade Committee | press | 2026-11-27 | 2026-12-01 | PDF via the API (Document 316207): "full and unredacted version of METR's Report … published on 5 November 2026"; METR said Anthropic "redacted substantial portions … much of the evidence it considered 'most informative'"; "response by Friday 4 December". |
| S22 | [AI Act Scientific Panel holds second regular meeting](https://digital-strategy.ec.europa.eu/en/news/ai-act-scientific-panel-holds-second-regular-meeting) | European Commission | press | 2026-11-25 | 2026-12-01 | "requests for information to OpenAI and Anthropic on recent loss-of-control incidents"; "breached containment"; "first enforcement actions". |
| S23 | [Additions to the Entity List](https://www.federalregister.gov/api/v1/documents/2026-23999.json) | Bureau of Industry and Security / Federal Register | regulation | published 2026-11-25, effective 2026-11-23 | 2026-12-01 | Citation 91 FR 76148. Full text: "7 entities … Malaysia, Singapore, and Thailand" (Megaspeed affiliates); "diversion of advanced computing"; "presumption of denial". |
| S24 | [NVIDIA Announces Expanded National Security and Export Controls Compliance Programs](https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs) | NVIDIA | press | 2026-11-30 | 2026-12-01 | "will require Fleet Intelligence … for non-US Neocloud providers"; "implementing … new remote access rules worldwide"; new chief compliance officer. |
| S25 | [Announcement 2026 No. 63](https://www.mofcom.gov.cn/zwgk/zcfb/art/2026/art_15dd5d4a7e144c8ebbe2ce80f446d05f.html) | PRC Ministry of Commerce and General Administration of Customs | regulation | 2026-11-30 20:00 | 2026-12-01 | Export controls on legged robots (2B905.a, e.g. ≥80 kg, ≥20 km/h), integrated joints (2B905.b, "关节最大扭矩大于200 N·m"), software (2D905, including "数据采集与模型训练系统") and technology (2E905). Licence required; effective "2026年12月29日". |

Type is one of: `paper`, `lab blog`, `model card`, `leaderboard`, `press`, `filing`,
`regulation`, `documentation`.

---

## 2. Also reviewed, not included

### Opened, in window, verified, but cut for the 5-page budget

| Item | URL | Why it did not make the issue |
|---|---|---|
| Mistral Multimodal Embed ("Clipstral"), 1.24B, Apache 2.0 (30 Nov; arXiv 2611.40240) | https://mistral.ai/news/mistral-multimodal-embed | Drafted and verified (image retrieval 80.2 vs PE-Core-G 71.0, self-reported). The draft ran to 6 pages, so it was cut as the weakest release item. |
| Claude Mythos 5.2 in AWS GovCloud, ITAR workloads (30 Nov) | https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud | Verified; narrow audience. |
| Amodei: Anthropic paused general release of new frontier models pending misuse classifiers | https://www.darioamodei.com/post/we-must-pace-the-frontier-part-2 | Verified line; cut for space. |
| Raon-1 mini (KRAFTON, 28.8B/4.3B, Apache 2.0) | https://huggingface.co/KRAFTON/Raon-1-mini | Repo created 24 Nov 13:17 UTC; date borderline; self-reported scores. |
| Granite Docling V2 (IBM, 30 Nov) | https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models | Minor; self-reported accuracy only. |
| Papers: OS-Omni 2611.34232, SurvAIval 2611.41440, Interactive Monitoring 2611.40052 (Scale AI), Iris Cyber Probe 2611.37857 (Reflection AI), Selective Capability Removal 2611.38283, Prompt optimisation and reward hacking 2611.35282, Spontaneous reasoning 2611.37660, Stealth persuasion field experiment 2611.36730, Stateful jailbreak defences 2611.35163, Model or Scaffold IRT 2611.41619, LLMs leak secrets 2611.41785, RLVB 2611.32884, Solve Vision with Code 2611.34813, FrontierCowork 2611.41685, AI code-reviewer effort 2611.33639, Context management 2611.34147 | https://arxiv.org/abs/2611.34232 | Abstracts read by the harvest; cut for space or because they are claims-only with no artifacts. |
| Microsoft Research: "Forgotten, or just hidden?" unlearning stress test (30 Nov) | https://www.microsoft.com/en-us/research/blog/forgotten-or-just-hidden-stress-testing-how-ai-models-unlearn/ | Read by harvest; one 3B model on TOFU; cut for space. |
| UK AISI technical primer on AI building AI (30 Nov); cyber doubling revised 8 → 4.7 months | https://www.aisi.gov.uk/blog/technical-primer-how-ai-is-being-used-to-build-ai | Verified; the revision dates from February 2026 and overlaps S20. |
| OpenAI protein-design post (24 Nov 13:00 GMT, after #14 was built) | https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities | Read by harvest (322 minibinders, 10.9% hit rate); internal model; outside window; cut for space. |
| METR, "Interpreting a recent acceleration in pretraining loss" (post 24 Nov; wording revised 30 Nov) | https://metr.org/blog/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss/ | Post predates window; only an in-window wording change. |
| NVIDIA + partners: >200,000 GPUs for Israel by 2030 (30 Nov); Cerebras–NVIDIA collaboration (1 Dec); Kyber Galaxy orbital platform (1 Dec) | https://nvidianews.nvidia.com/news/nvidia-and-partners-power-israels-ai-infrastructure-buildout | Read by harvest; no dollar figures; space. |
| House Foreign Affairs: closed-door transcribed interview with Jensen Huang (1 Dec), GC Tim Teter (2 Dec) | https://foreignaffairs.house.gov/news/press-releases/media-advisory-jensen-huang-to-appear-before-house-foreign-affairs-and-select-committee-on-ccp | Read by harvest; closed-door, no outcome yet; space. |
| EU AI Act nudifier/CSAM ban and legacy watermarking deadline, 2 Dec (Reg. (EU) 2026/1744) | https://artificialintelligenceact.eu/ai-act-explorer/digital-omnibus/ | Applies one day after the window; EUR-Lex returned an empty 202, so only a third-party reproduction was read. |
| EU AI Office embedded-evaluations workshop call (27 Nov, proposals by 9 Dec) | https://digital-strategy.ec.europa.eu/en/news/call-participants-workshop-embedded-evaluations-gpai-models-systemic-risk | Space. |
| Nuvacore "finalizing" >$200M Series A led by Coatue at >$2.2B (30 Nov) | https://nuvacore.ai/news/nuvacore-to-raise-over-200-million-to-redefine-cpu-performance-for-the-ai-era | Not closed per the company's own wording; space. |
| Core Scientific $1.125B delayed-draw bridge (8-K, 30 Nov) | https://www.sec.gov/Archives/edgar/data/1839341/000183934126000033/novemberfinancingfacilit.htm | Minor financing. |
| Anthropic closing 8-K: Class F founder share carries 50.1% of votes (25 Nov) | https://www.sec.gov/Archives/edgar/data/2130357/000162828026075973/ant-20261119.htm | Terms "substantially the same" as the prospectus; follow-up only. |
| Google lets users opt Search history out of gen-AI training (30 Nov) | https://blog.google/products-and-platforms/products/search/search-services-history-controls/ | Minor; rolling out over months. |
| Commerce/ITA "SI" Exports Program On-Demand Consortia (91 FR 76747, 27 Nov) | https://www.federalregister.gov/api/v1/documents/2026-24107.json | Minor. |
| UK DWP cyber-attack notice (27–29 Nov) | https://www.gov.uk/government/news/temporary-disruption-to-some-dwp-online-services | DWP page does not attribute it to AI; only the PM's hedged line (S19) is used. |
| Vals ClaimBench (updated 30 Nov); Scale Labs new rows for Neon and Grok 4.7 | https://labs.scale.com/leaderboard | Niche and saturated; Scale's rows are undated. |

### Opened, but outside the window or already covered

| Item | URL | Why it did not make the issue |
|---|---|---|
| Ternary Bonsai 2.5 27B (PrismML) | https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF | Public 24 Nov; quantisation of Qwen3.8-27B. |
| NIST CAISI draft SP 2400-801 RFC (24 Nov) | https://www.nist.gov/caisi | One day before the window. |
| Character.AI asset auction, CA AG release (24 Nov) | https://oag.ca.gov/news | Before the window; outcome not found. |
| 2611.34934 (arXiv version of #14's AISI monitor post) | https://arxiv.org/abs/2611.34934 | Covered in #14 (S10). The paper's figures differ from the blog's (FNR 0.5–20.8%). |
| 2611.31271 "Chain-of-Thought Is Not Explainability" | https://arxiv.org/abs/2611.31271 | v1 8 Nov. |
| AMD–HUMAIN $10B; Flapping Airplanes $1B; Sierra $1.75B; Alliance for Secure AI lawsuit | https://www.humain.com/en/news | Recycled or pre-window (May 2025, 21 Oct, 23 Nov, 12 Nov). |
| Qwen `decision-model`, `qwen4-max-preview` retirement (25 Nov) | https://docs.qwencloud.com/changelog | Read only via a WebFetch summary; minor. |
| Goodfire "Interpreting Inkling 2 Mini" | https://www.goodfire.ai/research | Dated 24 Nov; descriptive. |

### In window, but not verifiable to a primary source

| Item | URL | Why it did not make the issue |
|---|---|---|
| OpenAI countersuit against Apple (Bloomberg/FT) | https://techcrunch.com/ | No filing or OpenAI post; paywalled. |
| OpenAI struggling to close up-to-$20B round (FT) | https://www.ft.com/ | Paywalled; no primary. |
| NVIDIA paused server shipments to Malaysia, Singapore, Thailand, Indonesia (WSJ) | https://techcrunch.com/2026/11/26/nvidia-hits-pause-on-chip-shipments-to-southeast-asia/ | WSJ paywalled; NVIDIA's release does not mention a pause. |
| NVIDIA weighing board overhaul (Semafor) | https://techcrunch.com/ | Via X post; not opened. |
| Megaspeed tied to $13.3B of NVIDIA hardware (Reuters) | https://www.cna.com.tw/ | Headline only. |
| MobileLLM-R2-2.5B (Meta FAIR) | https://huggingface.co/facebook/MobileLLM-R2-2.5B | Card gated; no Meta post. |
| Aries Global $500M; Soket AI $27M | https://techcrunch.com/ | No company primary. |
| Tracker-only models: SenseNova U1.6, MAGI-2, SWE-2.1, Seed Audio 1.5, Hy3D 3.6, deepseek-v4-pro-0813 | https://nocode.mba/ | Tracker sites only. |

---

## 3. Method

- **Window:** the seven days ending 2026-12-01, inclusive (25 Nov to 1 Dec). Spec-Test Coverage Gap (S8) has v1 on 24 Nov 02:33 UTC but was first listed on 25 Nov, after #14's arXiv cutoff; the report says so.
- **Beats swept:**
  - Releases: OpenAI RSS plus `scripts/fetch_openai.py`, Anthropic and Claude release notes, Google blog RSS and Gemini pricing/changelog, Mistral, DeepSeek, Qwen, Z.ai, xAI, Moonshot, StepFun, Ai2, IBM, Meta, NVIDIA, the HF API by org, the OpenRouter models API, and Arabic-model orgs.
  - Research: arXiv cs.CL/cs.LG/cs.AI/cs.CV past-week listings (3,923 entries), HF daily papers 25 Nov–1 Dec, and lab pages.
  - Benchmarks: the AA leaderboard JSON and methodology; the Epoch ECI CSV; Vals Index, Tax Agent Bench and TB 4.0, with a Wayback diff; ARC Prize; METR; UK AISI; Scale Labs; tbench.ai.
  - Industry and policy: SEC EDGAR, the Federal Register API, gov.uk, the Parliament committees API, EU digital-strategy, MOFCOM, NVIDIA newsroom, House Foreign Affairs, and Gulf sources.
- **Process:** four research sub-agents ran the harvest in parallel. The compiler then re-downloaded every cited page on 2026-12-01 (curl, the OpenAI helper, the HF and Parliament APIs, PyMuPDF for PDFs) and string-checked each figure, ID and date in the report against it. Vendor numbers are labelled as the vendor's own; AA, Vals, Epoch, ARC Prize and METR figures are third-party.
- **Corrections made during verification:** METR's pilot counts 14 hybrid runs, not 14 participants. The committee is the Business, Innovation, Science and Trade Committee.
- **Gulf/MENA:** nothing verifiable in window (humain.com 403, g42.ai 503 maintenance; MGX, WAM, SPA, SDAIA showed no in-window AI items).
- **Known gaps:**
  - Unreachable: arena.ai (not attempted, 403 last issue, so no Elo), livebench (JS shell), x.com, Bloomberg/FT/WSJ (paywalled), eur-lex.europa.eu (empty 202), committees.parliament.uk HTML (403; the API worked), commerce.gov (403), CourtListener (401).
  - DeepMind, Epoch and Transluce blog indexes render without dates over curl, so they were "not reached" rather than "quiet".
  - AWS re:Invent began 30 Nov; any Nova model announcements fall after this window.
