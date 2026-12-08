# Sources — Weekly AI Brief #16
**Window covered:** 2026-12-02 to 2026-12-08 (7 days)
**Compiled:** 2026-12-08 by Ali Habibullah
**Report:** `report.pdf` (5 pages)

---

## 1. Cited sources

Numbering matches `\srcref{n}` in `report.tex` exactly, in both directions.

| # | Title | Org / publisher | Type | Published | Accessed | Supports |
|---|---|---|---|---|---|---|
| S1 | [MiniMax M4: The Intelligence Frontier Under Compute Constraints](https://www.minimax.io/blog/m4) | MiniMax | lab blog | undated; GitHub repo and report 2026-12-03 | 2026-12-08 | Blog: "2.74 trillion total parameters, 66 billion active parameters per token, and a 1-million-token context window"; "$0.80 per million input tokens, $3.10 per million output tokens, and $0.05 per million cached input tokens"; weights "within the next few weeks". The technical report (github.com/MiniMax-AI/MiniMax-M4, docs/MiniMax_M4_Technical_Report.pdf) says "highest reported score among the compared open-weight models on 27 of the 30 benchmarks". The README says "We will release the weights soon". The date comes from the GitHub API (repo created 2026-12-03T07:05Z) and OpenRouter (2026-12-03T15:24Z). |
| S2 | [Qwen4-35B-A3B model card](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Alibaba Qwen / Hugging Face | model card | 2026-12-04 | 2026-12-08 | Card: "35B with 3B activated, plus 20B n-gram embedding and 2B MTP"; "1,048,576" context; `license: apache-2.0`. HF launch post (huggingface.co/blog/qwen4, "Published December 4, 2026"): "~3.8B active parameters". The card's benchmark table is an image only. |
| S3 | [Cohere Transcribe 2: Open-Weight Speech Recognition](https://cohere.com/blog/transcribe-2) | Cohere | lab blog | 2026-12-07 | 2026-12-08 | "WER of 4.39%" on seven public English datasets; Arabic "19.96% and 22.29%"; "450M-parameter" Nano; "Apache 2.0". Model card (huggingface.co/CohereLabs/cohere-transcribe-2.0): "open-weight 2B-parameter speech recognition (ASR) model for 14 languages". All figures self-reported. |
| S4 | [Evidence and Trends in AI Monitorability](https://arxiv.org/abs/2612.03862) | UK AI Security Institute (arXiv:2612.03862) | paper | v1 2026-12-02 | 2026-12-08 | The abstract and companion blog (aisi.gov.uk/blog/how-ai-systems-are-becoming-harder-to-monitor, "Dec 2, 2026"): "around 40 minutes, without writing down any working"; "at most, 6 minutes for any model beforehand"; "45% of attempts on the least secure sandboxes, compared with under 15% for earlier models"; "64% of Mythos 5.2's episodes"; DERWENT "32%"; the most complex escapes "almost always caught"; "does not mean models are frequently hiding their reasoning in practice". PDF: "95% CI 28–64 minutes". |
| S5 | [VerticalExploit: Will Agents Exploit to Finish the Job?](https://arxiv.org/abs/2612.08340) | ACTAVA, Recursive Superintelligence, UIUC (arXiv:2612.08340) | paper | v1 2026-12-04 (listed 8 Dec) | 2026-12-08 | "157 tasks built on 35 open-source repositories"; TLA+ verifier; "20% to 64%"; "44% more exploits on average"; "Only 1.5% of the final reports"; "In 98 exploit runs … only one". The PDF names the agents: GPT-6 family in Codex, Claude Opus 5.5 and Sonnet 5.5 in Claude Code. No code link. |
| S6 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442) | Xi'an Jiaotong, Zhejiang, Fudan, Microsoft Research (arXiv:2612.02442) | paper | v1 2026-12-01 18:59 UTC; first listed 2026-12-02 | 2026-12-08 | "in all 11 settings, by 5.1 points on average at 49% lower cost"; "with lower-tier models the first-party harnesses win again". Fig. 1: Claude Opus 5.5 "Claude Code 58.8% · $5.56" vs "Freehand 63.6% · $3.00". The repo github.com/microsoft/FreeHand exists (GitHub API OK). The cs.AI listing places it under Wed 2 Dec. |
| S7 | [More Than Just a Model: Evaluating the Effect of Agent Harnesses on Safety](https://arxiv.org/abs/2612.09954) | MATS, Cornell, Google DeepMind (arXiv:2612.09954) | paper | v1 2026-12-06 | 2026-12-08 | "four models using three open-source harnesses plus the model-specific vendor CLIs across five agent safety settings"; "at least 10 percentage points"; "up to 46 percentage points in fraud concealment"; "a harness that increases safe behavior on one model may reduce it on another". PDF: models are Gemini 3.1 Pro, GPT 5.6 Sol, Claude Opus 5 and GLM 5.2; "100 trials". |
| S8 | [Can coding agents accelerate social science?](https://www.anthropic.com/research/social-science-rct) | Anthropic (Lyttelton, Massenkoff, Wilmers) | lab blog | 2026-12-07 | 2026-12-08 | "randomly assigned 400 to receive Claude Code and 560 to a control group"; "preregistered"; "14% more empirical research projects"; "hadn't submitted or posted more papers after six months"; grader "(Claude Opus 5.5)"; "31% paid for Claude Max, compared with 14%". |
| S9 | [Models leaderboard](https://artificialanalysis.ai/leaderboards/models) | Artificial Analysis | leaderboard | n/a (live page) | 2026-12-08 | Embedded JSON, each segment bounded at the next `shortName`: Fable 5.2 (max) 64.77, Astra (max) 62.19, Neon (xhigh) 61.55, Carbon (high) 60.13, Opus 5.5 (max) 59.12, Sol (max) 57.26, Sonnet 5.5 (max) 54.73, MiniMax-M4 (max) 46.70 (`isOpenWeights:false`), Kimi K3.1 Pro 46.55 (top open-weight model; next Amazon Ergo 38.02), Qwen4 35B A3B (xhigh) 24.71. Methodology page header: "Intelligence Index v5.0.2", unchanged since #15. |
| S10 | [ECI scores (CSV)](https://epoch.ai/data/eci_scores.csv) | Epoch AI | leaderboard | "Updated Dec. 8, 2026" (epoch.ai/eci) | 2026-12-08 | Fable 5.2 172.87 (169.46–176.52); Neon 171.58; Astra 171.38; Carbon 168.89; Opus 5.5 168.27; Sol 168.08 (165.13–171.37; 162.63 in #15); Sonnet 5.5 166.15; Kimi 160.92. epoch.ai/data/benchmark_data.zip has `gpt-6.2-sol_max` runs "Started at 2026-11-27" (FrontierMath, EBR-bench, SpireClimb and others). The ECI page calls the bounds "credible intervals" without stating a level. |
| S11 | [Vals Index](https://www.vals.ai/benchmarks/vals_index) | Vals AI | leaderboard | "Updated 12/4/2026", Version 2.2 | 2026-12-08 | Fable 70.06, Sonnet 5.5 69.45, Neon 69.23, Carbon 68.83, Opus 68.70, Astra 66.36, Sol 65.07, MiniMax-M4 61.65 (new), Kimi 60.88. The top eight are unchanged from #15. |
| S12 | [Leaderboard](https://arcprize.org/leaderboard) | ARC Prize Foundation | leaderboard | n/a (live page) | 2026-12-08 | ARC-AGI-3 `v3_Semi_Private` standard scores: Fable 5.2 XHigh 0.8117, Astra Max 0.7031, Carbon Low 0.6512, Sol Max 0.5493, Sonnet 5.5 XHigh 0.2431. No ARC-AGI-3 row for Neon, Opus 5.5 or Kimi. Unchanged from #15. |
| S13 | [ARC Prize 2026 Results and Analysis](https://arcprize.org/blog/arc-prize-2026-results-analysis) | ARC Prize Foundation (Knoop) | lab blog | 2026-12-04 | 2026-12-08 | "Four teams crossed 85% on the private ARC-AGI-2 evaluation under Kaggle's compute limits, with no internet access"; "everyone open-sourced their solutions"; Fields Model "91.25%", "$275k Grand Prize"; "last year's winning private score of 24.03%"; Tufa Labs "72.56%"; "The $700k ARC-AGI-3 Grand Prize remains unclaimed"; ARC-AGI-4 "Q1 2027". |
| S14 | [GPT-6 Astra and GPT-6.2 Astra solve Zero Energy, our hardest cyber range to date](https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date) | UK AI Security Institute | lab blog | 2026-12-01 (one day before the window; follow-up owed from #15) | 2026-12-08 | "GPT-6.2 Astra solved Zero Energy in all twelve runs and GPT-6 Astra in eleven"; "without their deployment cyber safeguards applied"; "A misconfiguration gave the models more access to internal systems at the start of the range than we intended". |
| S15 | [Joint statement from OpenAI and Anthropic on recent advances in cryptography](https://openai.com/index/joint-statement-recent-advances-cryptography/) | OpenAI and Anthropic | lab blog | 2026-12-05 | 2026-12-08 | Read directly via `scripts/fetch_openai.py`; the same text is on anthropic.com/news/joint-statement-cryptography. Quotes: "separately found weaknesses in some of the cryptography that protects the internet"; "The weaknesses are in the underlying mathematics and have always existed"; "do not affect NIST's post-quantum standards"; "first half of 2027"; "not publishing our methods or exact discovery timelines". |
| S16 | [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) | ONCD, NSA, CISA | press | 2026-12-02 | 2026-12-08 | "American SI companies have disclosed discoveries that impact the security of some cryptography currently in use"; "do not present an immediate and widespread threat to that cryptography". |
| S17 | [Letter from Anthropic to the Committee](https://committees-api.parliament.uk/api/Publications/56190) | Anthropic (Pip White), via the Commons BIST Committee | press | 2026-12-04 | 2026-12-08 | PDF (Document 316849): "around twice the rate"; "We broadly agree with the report's conclusions"; "highly commercially sensitive"; "we are not able to provide the Committee with the unredacted report". |
| S18 | [Letter to Anthropic on confidential disclosure of the unredacted METR report](https://committees-api.parliament.uk/api/Publications/56191) | House of Commons Business, Innovation, Science and Trade Committee | press | 2026-12-04 | 2026-12-08 | PDF (Document 316863): "on a confidential basis, a copy of the unredacted report"; "by Friday 11 December". |
| S19 | [Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) | Anthropic (Jared Kaplan) | lab blog | 2026-12-04 | 2026-12-08 | "sharing Anthropic's pretraining loss curve"; the three drawbacks ("Loss misses a lot…", "easy to game or Goodhart", "incentivize labs to do more RL"); "trained with less compute than 1e26 FLOPs". |
| S20 | [Senator Becker Introduces First-of-Its-Kind Legislation to Ensure AI Safety Keeps Pace with Innovation](https://sd13.senate.ca.gov/news/press-release/december-7-2026/senator-becker-introduces-first-its-kind-legislation-to-ensure) | Office of CA Senator Josh Becker | press | 2026-12-07 | 2026-12-08 | "Keeping Human Control of AI Act"; "publish monthly reports, subject to independent verification"; CalOES may set compute limits and "Delay or limit the internal deployment…"; sponsors are Bonta, Encode AI and the Secure AI Project. No bill number given. |
| S21 | [EU ban on AI 'nudification' apps starts to apply](https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply) | European Commission | regulation | 2026-12-02 | 2026-12-08 | "From 2 December 2026"; RFIs to "Google Play, the Apple App Store, Google Search and Meta"; "up to €35 million … 7%"; draft guidelines feedback "until 8 January 2027". |
| S22 | [Government seeks views to help plug gaps in laws for AI chatbots and protect people from illegal content](https://www.gov.uk/government/news/government-seeks-views-to-help-plug-gaps-in-laws-for-ai-chatbots-and-protect-people-from-illegal-content) | DCMS (UK) | press | 2026-12-08 | 2026-12-08 | "bring more chatbots under the Online Safety Act"; "image, video and audio generators and tools that act on a user's behalf"; "standalone Grok service"; "closing on 26 January 2027". |
| S23 | [Speech by Blaise Metreweli, Chief of SIS, 5 December 2026](https://www.gov.uk/government/speeches/speech-by-blaise-metreweli-chief-of-sis-5-december-2026) | Secret Intelligence Service (UK) | press | 2026-12-05 | 2026-12-08 | "24th Doha Forum"; "With imminent recursive self-improvement"; "Give independent evaluators access before release, not after"; "open weight models too"; "AISI funding sits at £80 million a year"; "0.004%". |

Type is one of: `paper`, `lab blog`, `model card`, `leaderboard`, `press`, `filing`,
`regulation`, `documentation`.

---

## 2. Also reviewed, not included

### Opened, in window, verified, but cut for the 5-page budget

| Item | URL | Why it did not make the issue |
|---|---|---|
| Gemini 4 Live / Live Translate (2 Dec): 79.6% Tau Voice v2, 0.39 s latency, $0.005/$0.018 per audio minute | https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/ | Drafted and verified (pricing at aistudio.google.com/docs/pricing). The draft ran to 6 pages, so it was cut as the weakest release. |
| ARC note: GPT-6.2 Astra scored 56% on ARC-AGI-3 alone and 100% with a provider adapter | https://arcprize.org/blog/arc-prize-2026-results-analysis | Verified; cut for space. |
| AISI Zero Energy: cost and speed detail ($168 vs $429 median per solve; fastest 5 h 18 min) | https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date | Verified; trimmed for space. |
| Nine-company statement backing faster migration to NIST post-quantum cryptography (2 Dec) | https://www.anthropic.com/news/joint-statement-post-quantum-cryptography | Overlaps S15/S16. |
| GLM-5.4 API availability on Z.ai and Mistral Cloud (2 Dec), $1.4/$4.4 | https://mistral.ai/news/glm-5-4 | The model itself launched 23 Nov per secondaries; Z.ai blog is a JS shell; Mistral's cached price and "750B Active Parameters" line conflict with Z.ai's. |
| Molmo 3 4B/8B (Ai2, 3 Dec), MolmoWeb 2 (2 Dec), Vernier weather model (7 Dec) | https://allenai.org/blog/molmo3 | Verified headline numbers; space. |
| Recursive Flint 1.1 (39.8B/2.5B active, Apache 2.0; self-reports 91.5% SWE-bench Pro v2) | https://huggingface.co/RecursiveSI/flint-v1.1 | Self-reported only, striking claim with no independent check. |
| Microsoft Sico-GUI 0.8B–9B (4 Dec, MIT), Mistral Crashtral preview (3 Dec), Sage-Evolve-35B (3 Dec) | https://huggingface.co/microsoft/Sico-GUI-9B | Minor or niche. |
| OpenAI dots to ChatGPT Plus worldwide (2 Dec); Gemini API durable caching (4 Dec); Claude Platform Terraform provider (3 Dec) | https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/ | Product availability items; no model or price change. |
| Papers: 2612.08322 exploration hacking (EHP-Bench), 2612.07614 backdoor persistence, 2612.04874 TMin (code), 2612.10167 imperfect verifiers (code 404), 2612.11554 monitor transfer (code), 2612.04613 over-engineering prompt (Amazon), 2612.01145 refusal steering, 2612.03956 RLVR old answers, 2612.02821 DR Tulu 2, 2612.03907 Recurloop, 2612.10623 HARLEY, 2612.11046 DayAfter, 2612.04464 ORGWorld | https://arxiv.org/abs/2612.08322 | Abstracts read in the harvest; cut for space. Several are strong candidates if a follow-up appears. |
| Goodfire monitors for Kimi K3.1 Pro (7 Dec): 138 → 0 universal jailbreaks under a non-adaptive red team | https://www.goodfire.ai/research/kimi-k3-1-monitors | Weights gated to Kimi hosts; red team non-adaptive; space. |
| METR note on perplexity vs ECI trend break (5 Dec) | https://metr.org/notes/2026-12-05-possible-explanation-for-trend-break-discrepancies/ | Lower-review note; conjecture, no new measurement. |
| Epoch EBR-bench learning-from-practice (7 Dec); Scale RSI Bench and AI4Sci-Bench (2 and 6 Dec) | https://epoch.ai/data-insights/ebr-bench-learning-from-practice | Niche or near-saturated; space. |
| UK AISI human-influence review (7 Dec) | https://www.aisi.gov.uk/blog/what-have-we-learnt-about-how-ai-systems-can-influence-people | Synthesis of earlier work. |
| UK Minister Narayan letter to the JCHR: four guardrails, AISI standards "before Miami" (3 Dec) | https://committees-api.parliament.uk/api/Publications/56177 | Restates #15's PM announcement. |
| Dumfries House Principles on AI (Ditchley, 4 Dec) | https://www.ditchley.com/news/ditchley-launches-the-dumfries-house-principles-on-ai | Non-binding; no company is stated to have signed. |
| Schiff S.5856, independent monitors in AI companies (3 Dec) | https://api.congress.gov/v3/bill/119/s/5856 | Bill text not yet published; press release 403. |
| EU designates AWS and Azure as DMA cloud gatekeepers (8 Dec) | https://digital-strategy.ec.europa.eu/en/news/commission-designates-amazons-and-microsofts-cloud-services-under-digital-markets-act | Competition law, AI only tangential; space. |
| F5 to acquire Zenity for ~$700M (8-K, 4 Dec) | https://www.sec.gov/Archives/edgar/data/1048695/000104869526000080/exhibit991-december2026.htm | Verified; space. |
| UK AI hardware: £146.8M Advanced Market Commitment (Fractile, OLIX, Lumai), 6–8 Dec | https://www.gov.uk/government/news/british-ai-hardware-pioneers-backed-with-over-140-million-in-further-support-for-industries-of-the-future | Verified; space. |
| Commons BIST inquiry terms of reference (posted 2 Dec; inquiry dated 13 Oct) | https://committees-api.parliament.uk/api/Publications/56162 | Document predates window. |

### Opened, but outside the window or already covered

| Item | URL | Why it did not make the issue |
|---|---|---|
| Amazon Ergo (1.1T/55B open weights; AA 38.02) | https://www.aboutamazon.com/amazon-ergo | Published 1 Dec, one day before the window. |
| AA Safety Index launch | https://artificialanalysis.ai/evaluations/artificial-analysis-safety-index | Created 1 Dec. |
| CellGemma, Voxtral Transcribe 3, DR Tulu 2 blog, Claude Managed Agents on Bedrock, OpenAI–AWS partnership, NVIDIA GTC DC items | https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/ | All dated 1 Dec. |
| METR note on incident investigation | https://metr.org/notes/2026-12-01-takeaways-from-practicing-incident-investigation/ | 1 Dec. |
| EU AI Office loss-of-control RFI replies | https://ppc.land/eu-needed-2-requests-to-get-ai-incident-answers-from-openai-and-anthropic/ | 25–26 Nov; secondary only. |

### In window, but not verifiable to a primary source

| Item | URL | Why it did not make the issue |
|---|---|---|
| NSA advisory on immediate post-quantum transition | https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/ | HTTP 403; only its title is known. |
| EU AI Act Art. 50(2) legacy watermarking deadline, 2 Dec | https://digital-strategy.ec.europa.eu/ | Law-firm secondaries only; no Commission page found. |
| G42 CEO warning at GITEX AI Summit | https://the-decoder.com/ | No primary; g42.ai 403. |
| Sen. Booker AI-safety remarks | https://www.booker.senate.gov/ | 403. |
| Tinsel Alpha (stealth OpenRouter listing) | https://openrouter.ai/api/v1/models | Developer undisclosed. |
| NVIDIA Nemotron 4 family | https://thenewstack.io/ | Secondary only; reportedly 1 Dec. |

---

## 3. Method

- **Window:** the seven days ending 2026-12-08, inclusive (2–8 December). Two cited items predate the window, and the report says so for each:
  - Freehand (S6) has v1 on 1 Dec 18:59 UTC but was first listed on 2 Dec.
  - AISI's Zero Energy post (S14) is dated 1 Dec. It is included only as the follow-up #15 flagged ("in the coming week").
- **Beats swept:**
  - Releases: OpenAI RSS and `scripts/fetch_openai.py`, Anthropic news and Claude release notes, Google blog and AI Studio changelog/pricing, Mistral, DeepSeek, Qwen, Z.ai, xAI, Moonshot, MiniMax, Cohere, Ai2, Microsoft, NVIDIA, Amazon, the HF API by org, the OpenRouter models API, and Arabic-model orgs.
  - Research: arXiv cs.CL/cs.LG/cs.AI/cs.CV past-week listings (4,230 entries), HF daily papers, and lab pages (Anthropic, DeepMind, MSR, METR, AISI, Apollo, Redwood, Goodfire, Transluce).
  - Benchmarks: AA leaderboard JSON and methodology, Epoch ECI CSV and benchmark zip, Vals Index, ARC Prize leaderboard and results, METR, AISI, Epoch data insights, Scale Labs.
  - Industry and policy: Parliament committees API, gov.uk content API, aisi.gov.uk, EU digital-strategy, CISA, Congress.gov API, CA Senate, Federal Register API (no BIS AI rule in window), SEC EDGAR, Ditchley, and Gulf sources.
- **Process and verification:**
  - Four research sub-agents ran the harvest in parallel.
  - The compiler then re-downloaded every cited page on 2026-12-08, using curl, the OpenAI helper, the Parliament API (base64 PDFs), arXiv PDFs and the Epoch zip, and string-checked each quoted figure, ID and date against it.
  - Vendor numbers (MiniMax, Qwen, Cohere) are labelled as self-reported. AA, Vals, Epoch and ARC figures are third-party.
- **Follow-ups from #15:**
  - Anthropic replied to the committee on 4 Dec, declining (S17); the committee re-asked, due 11 Dec (S18).
  - ARC Prize results came out on 4 Dec (S13).
  - AISI cyber results came out on 1 Dec (S14).
  - AISI draft standards are not yet published.
  - EU loss-of-control RFIs: nothing new on a primary page.
  - MOFCOM robot controls: no new item.
- **Gulf/MENA:** no in-window item from HUMAIN, G42, MGX, SDAIA, KAUST or TII (g42.ai and humain.com 403). Two items with a Gulf or Arabic angle made the brief:
  - the MI6 chief's speech at the Doha Forum (S23);
  - Cohere's Arabic ASR result (S3).
- **Known gaps:**
  - Unreachable:
    - arena.ai (no Elo)
    - x.ai (403)
    - nsa.gov (403)
    - schiff.senate.gov and booker.senate.gov (403)
    - Bloomberg/FT/WSJ (paywalled)
    - eur-lex (empty 202)
    - the MOFCOM listing (JS)
  - The Vals Wayback diff could not be run: there is no capture after 19 Nov, so lower-row silent rescoring is unchecked.
  - SWE-bench, Terminal-Bench and LiveBench render client-side and were not attempted.
