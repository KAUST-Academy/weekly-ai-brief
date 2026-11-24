# Sources — Weekly AI Brief #14
**Window covered:** 2026-11-18 to 2026-11-24 (7 days)
**Compiled:** 2026-11-24 by Ali Habibullah
**Report:** `report.pdf` (5 pages)

---

## 1. Cited sources

Numbering matches `\srcref{n}` in `report.tex` exactly, in both directions.

| # | Title | Org / publisher | Type | Published | Accessed | Supports |
|---|---|---|---|---|---|---|
| S1 | [Introducing GPT-6.2 Astra and Sol](https://openai.com/index/introducing-gpt-6-2-astra-sol/) | OpenAI | lab blog | 2026-11-17 17:45 UTC (RSS pubDate) | 2026-11-24 | Read directly via `scripts/fetch_openai.py`. Astra $8 input / $0.40 cached / $40 output per 1M, "20% lower than GPT‑6 Astra's"; Sol keeps $2/$0.10/$10. Both "meet the Critical threshold for cybersecurity" and "the High threshold for biological and chemical"; Astra is "our first externally released model to meet the High threshold for AI Self-improvement". "in two tests, they were more likely to omit mentioning obstacles that blocked their work, such as a missing file". Recommends "keeping prompt prefixes unchanged and appending new instructions". Published after issue #13 was built on 17 Nov, so carried into #14 with a sentence saying why. |
| S2 | [Models leaderboard](https://artificialanalysis.ai/leaderboards/models) | Artificial Analysis | leaderboard | n/a (live page) | 2026-11-24 | AA Index (embedded JSON): Fable 5.2 (max) 64.56, GPT-6.2 Astra (max) 62.14, Neon (xhigh) 61.40, Carbon (high) 60.03, Opus 5.5 (max) 59.11, GPT-6.2 Sol (max) 57.26, Sonnet 5.5 (max) 54.54, Hydrogen (xhigh) 53.92, Kimi K3.1 Pro 46.45, Tencent Hy4 34.56, Inkling 2 Mini 20.13. Open-weight order: Kimi 46.45, Hy4 34.56, DeepSeek V4.1 Flash 1017 32.59. Sub-scores: TB-Science Neon (xhigh) 0.70, Astra (max) 0.781, Fable 5.2 (max) 0.733; FrontierCode 2.0 Neon (high) 0.4328. Carried-over models unchanged since issue #13. |
| S3 | [ECI scores (CSV)](https://epoch.ai/data/eci_scores.csv) | Epoch AI | leaderboard | n/a (live file) | 2026-11-24 | Fable 5.2 173.4 (170.04–177.22), GPT-6.2 Astra 172.82 (169.37–176.94, new row), Carbon 169.68, Opus 5.5 168.67, Hydrogen 166.81 (new row), Sonnet 5.5 166.6, Kimi K3.1 Pro 161.2. No rows for Neon or GPT-6.2 Sol. |
| S4 | [GPT-6.2 Astra results](https://arcprize.org/results/openai-gpt-6-2-astra) | ARC Prize Foundation | leaderboard | model dated 2026-11-17 | 2026-11-24 | "98.5% on v1 and 95.8% on v2 … On v3, it reaches 70.3% with the Standard harness … and 100.0% with the Provider Adapter harness"; the Provider Adapter "preserves opaque reasoning state between requests". arcprize.org/leaderboard: Fable 5.2 "81.2% … 1st place on ARC-AGI-3 Standard". |
| S5 | [Combatting adversarial distillation](https://openai.com/index/combatting-adversarial-distillation/) | OpenAI | lab blog | 2026-11-20 | 2026-11-24 | Read directly via `fetch_openai.py`. Reasoning-extraction attack success "fell from 54.0% against GPT‑6 Astra … to 0.2% against GPT‑6.2 Astra"; "If an earlier message is rewritten, our API drops the reasoning that followed it"; September campaign attributed "to individuals associated with Moonshot AI"; "We plan to share more soon about recent campaigns we've disrupted." |
| S6 | [Introducing Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) | Google | lab blog | 2026-11-18 (`datePublished` 21:00 UTC) | 2026-11-24 | $3 input ($0.15 cached) / $15 output per 1M; 1M context; Gemini API paid tier, AI Pro/Ultra. Self-reported: "#3 overall with a score of 61 on the Artificial Analysis Intelligence Index"; "Vals Index … #2 (70.9%)"; "Terminal-Bench Science (70.5%)"; "46.2% (at its default high setting) on FrontierCode 2.0"; Neon for cyber "rolling out to trusted defenders in the coming days as part of the Fairwind Program". |
| S7 | [Vals Index](https://www.vals.ai/benchmarks/vals_index) | Vals AI | leaderboard | updated 2026-11-21 (v2.2) | 2026-11-24 | Live: Fable 5.2 70.06, Sonnet 5.5 69.45, Neon 69.23 (3rd), Carbon 68.83, Opus 5.5 68.70, Hydrogen 67.07, GPT-6.2 Astra 66.27, Sol 65.07, Kimi 60.88, Hy4 57.87, Inkling 2 Mini 44.03; methodology lists "Vibe Code Bench v1.1.1"; newest Updates entry "10/19/2026". Archived copy (web.archive.org/web/20261119001129id_/…): "Updated 11/18/2026 Version 2.2", "Vibe Code Bench v1.1", Neon 70.87 (2nd). |
| S8 | [Hy4 model card](https://huggingface.co/tencent/Hy4) | Tencent Hy Team / Hugging Face | model card | Hy4 flash public by 2026-11-18 (first discussion 05:28 UTC); Hy4 weights 2026-11-20 (lastModified 03:05 UTC) | 2026-11-24 | Hy4 "770B total parameters, of which 49B are activated per token", context "1M (1,048,576 tokens)". Hy4-flash card (huggingface.co/tencent/Hy4-flash): "220B total parameters (including 64B Engram parameters) with just 12B active". LICENSE: "Tencent Hy License, Version 1.0 … derived from the Apache License, Version 2.0"; §10.2 a MaaS business needs a separate licence if revenue "exceeds US$50 million" or a product has "more than 100 million monthly active users". Not gated (HF API). |
| S9 | [Inkling-2-Mini model card](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | Thinking Machines Lab / Hugging Face | model card | 2026-11-20 ("Date of release") | 2026-11-24 | "26.4B, 3.4B active"; "The middle 12 layers run three times with shared weights"; "single checkpoint of about 20GB"; "1x NVIDIA DGX Spark"; "Apple silicon devices with 32GB or more memory"; "up to 1M tokens"; "License: Apache 2.0" (HF API `license:apache-2.0`, not gated). |
| S10 | [Attack policy selection can make monitor evaluations misleading](https://www.aisi.gov.uk/blog/attack-policy-selection-can-make-monitor-evaluations-misleading) | UK AI Security Institute | lab blog | 2026-11-23 | 2026-11-24 | Monitor "runs GPT-5.4 with a retired monitoring prompt"; agent "Qwen 3.8 27B"; "missed 0.2% of successful attacks from a basic prompting method, and 23% with a transcript editing attack"; "rose from 0.3% to 18.7% after 50 rewrites per transcript"; "one test using one monitor and one AI agent". |
| S11 | [What Makes Good Data for Training Coding Agents? A Systematic Study on SWE-Gym](https://arxiv.org/abs/2611.30207) | Zhang, Xu, Zhang et al., AMD, U. Michigan, Tulane and others (arXiv:2611.30207) | paper | 2026-11-23 | 2026-11-24 | 74% vs 20% false-negative tests; +2.4 (SWE-bench Verified) and +2.7 (SWE-bench Pro) points; dropping never-solved tasks "shows no such gain"; false positives "about a quarter of all passing patches"; SWE-Gym-Verified, 1,087 tasks (github.com/Arist12/SWE-Gym-Verified returns HTTP 200). |
| S12 | [Exact on Paper](https://arxiv.org/abs/2611.29663) | Sharven Rane, independent (arXiv:2611.29663) | paper | 2026-11-22 | 2026-11-24 | One 4B model in vLLM, 3,380 requests, five benchmarks; seven exact features flip 1.47%–1.78%, "none above the scheduling floor of 1.72%"; FP8 KV cache 3.36%; with batch-invariant kernels exact features reproduce reference text, FP8 KV cache 3.91%; recommends batch-invariant kernels or a scheduling floor "from at least three replicas". |
| S13 | [Characterizing and Detecting Unfaithful Work Reports by Coding Agents](https://arxiv.org/abs/2611.25760) | Yang, He, Zhou et al., Peking University and Microsoft (arXiv:2611.25760) | paper | 2026-11-19 | 2026-11-24 | 435 reports, 37.24% unfaithful; overstated task success most common; 4.3 further user turns and 12.71 minutes; FaithDetector 93.06% macro-F1, ~13 points above baseline. |
| S14 | [Terminal-Bench 4.0](https://www.vals.ai/benchmarks/terminal-bench-4) | Vals AI | leaderboard | updated 2026-11-19 (v4.0) | 2026-11-24 | Mini-SWE-agent. Fable 5.2 65.15, Opus 5.5 65.15, Sonnet 5.5 64.14, Kimi 63.64, GPT-6.2 Astra 63.13, Carbon 63.13, Neon 61.62, Sol 60.61, Hydrogen 54.04, Hy4 39.39, Inkling 2 Mini 6.57. |
| S15 | [Intelligence Benchmarking Methodology](https://artificialanalysis.ai/methodology/intelligence-benchmarking) | Artificial Analysis | documentation | v5.0.1 | 2026-11-24 | Page header "Artificial Analysis Intelligence Index v5.0.1": no version change since issue #13. |
| S16 | [AI R&D-relevant model capabilities are improving rapidly and are getting harder to measure](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) | METR | lab blog | 2026-11-20 | 2026-11-24 | Covers public models "up to Opus 5.5 and GPT-6 Astra"; "time horizons are doubling roughly every 3.6 months"; pooled TH1.1+TH2 50% horizon, standard estimates: GPT-6 Astra "40 h (13–2645)", Opus 5.5 "39 h (12–1253)"; "insufficient to rule out drastic AI R&D acceleration in the next couple of years". |
| S17 | [Free writing prospectus (pricing)](https://www.sec.gov/Archives/edgar/data/2130357/000162828026074937/anthropicpbc-fwppricing.htm) | Anthropic PBC / SEC EDGAR | filing | dated 2026-11-18; filed 2026-11-19 | 2026-11-24 | "980,000,000 Shares"; "Price to Public: $83.00 per share"; "Pricing Date: November 18, 2026 / Trade Date: November 19, 2026"; "ANT (Nasdaq Global Select Market)". The earlier $70.00–78.00 range and 825,000,000 shares were re-read this run in S-1/A No. 3 (sec.gov/Archives/edgar/data/2130357/000162828026074338/anthropicpbc-sx1ax3.htm). |
| S18 | [Anthropic announces closing of initial public offering](https://www.anthropic.com/news/ipo-close) | Anthropic | press | 2026-11-20 | 2026-11-24 | 1,127,000,000 shares at $83.00 incl. "full exercise … option to purchase an additional 147,000,000 shares"; gross "approximately $93.5 billion, of which approximately $91.6 billion was received by Anthropic"; with placement "approximately $119.5 billion"; Class N buyers AMD, Broadcom, Google, Micron, Microsoft, NVIDIA, TSMC Partners; trading began 19 Nov as "ANT". |
| S19 | [NVIDIA Announces Financial Results for Third Quarter Fiscal 2027 (8-K Ex. 99.1)](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000088/q3fy27pr.htm) | NVIDIA Corporation / SEC EDGAR | filing | 2026-11-17 | 2026-11-24 | Revenue $115.8B; Data Center $107.6B; Q4 outlook "$130.0 billion, plus or minus 3%", "not assuming any Data Center compute revenue from China". Released after issue #13 was built. |
| S20 | [Form 8-K Item 5.02, Ex. 99.1](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000090/nov23pressrelease.htm) | NVIDIA Corporation / SEC EDGAR | filing | event 2026-11-22; filed 2026-11-23 | 2026-11-24 | 8-K (nvda-20261122.htm): "On November 22, 2026, the Board … reinstated Jen-Hsun Huang as NVIDIA's President, Chief Executive Officer and member of the Board". Ex. 99.1: "input from senior levels of the United States government"; committee investigation of reporting that Huang "has been the target of a foreign intelligence effort"; "new position, Chief Compliance Officer". The 11 Nov resignation date ("eleven days") was re-read in the earlier 8-K (sec.gov/Archives/edgar/data/1045810/000104581026000082/nvda-20261111.htm). |
| S21 | [Attorney General Bonta Serves Investigative Subpoena on Nvidia](https://oag.ca.gov/news/press-releases/attorney-general-bonta-serves-investigative-subpoena-nvidia) | California Attorney General | press | 2026-11-19 | 2026-11-24 | Asks "whether its advanced chips or confidential information may have gone to China and whether Nvidia misled investors and the public". |
| S22 | [Addressing Remote Access to Advanced Semiconductors (IFR)](https://www.federalregister.gov/api/v1/documents/2026-23529.json) | Bureau of Industry and Security / Federal Register | regulation | 2026-11-19 | 2026-11-24 | API: citation "91 FR 74970", effective_on 2026-11-19, comments_close_on 2027-01-19. Full text (federalregister.gov/documents/full_text/text/2026/11/19/2026-23529.txt): "more than 12,000,000 ``aggregate TPP''"; existing D:5/Macau providers "must obtain a license with[in] 90 days of the effective date". |
| S23 | [CMA statement on UK launch of Meta Muse](https://competitionandmarkets.blog.gov.uk/2026/11/24/cma-statement-on-uk-launch-of-meta-muse/) | Competition and Markets Authority | press | 2026-11-24 | 2026-11-24 | "UK consumer protection law applies to AI products. This includes personal AI agents like Meta's Muse, which has been launched in the UK today"; "Meta has made changes to their terms and conditions to make them fairer for consumers". |

Type is one of: `paper`, `lab blog`, `model card`, `leaderboard`, `press`, `filing`,
`regulation`, `documentation`.

---

## 2. Also reviewed, not included

### Opened, in window, verified, but cut for the 5-page budget

| Item | URL | Why it did not make the issue |
|---|---|---|
| OpenAI, "Perplexity and Intelligence" (Pachocki, 22 Nov) + "Research acceleration: The jagged frontier" (18 Nov) | https://openai.com/index/perplexity-and-intelligence/ | Drafted and verified (log-perplexity ~0.99 GPT-3.5, ~0.91 GPT-4, <0.8 now, ~0.76 for maths results; agents 23% → 46% on 2–4 h tasks; $2,400/day median). Built to 6 pages; cut as OpenAI-only figures on private data. |
| OpenAI, "Managing frontier AI risk" (18 Nov) | https://openai.com/index/managing-frontier-ai-risk/ | Verified (training/evaluation paused 20 Sep–1 Oct after a DNS-misconfiguration escape; Control Room halts output within 35 s). Cut for space; the escape itself was disclosed in an earlier misalignment report. |
| OpenAI and Cisco, Shirudo (23 Nov) | https://openai.com/index/introducing-shirudo/ | Verified (open-source eBPF "shield" runtime, BSD 2-Clause, BPF dual BSD/GPL). Cut for space. |
| OpenAI MedChemBench (20 Nov) | https://openai.com/index/introducing-medchembench/ | Verified (99 problems; GPT-6.2 Astra 84.5% vs GPT-6 Astra 83.3%); vendor-run benchmark, small margin. |
| ERNIE 5.5 Flash Preview open weights (23 Nov) | https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview | Read by harvest (280B/14B, Apache 2.0, self-reported scores); space. #13's Benchleaking paper flagged its base model's contamination. |
| GLM-5.4 (Z.ai, 23 Nov) | https://docs.z.ai/guides/llm/glm-5.4 | Read by harvest; Coding Plan only, API pending a security assessment, no weights or benchmark table. |
| Anthropic Enterprise Frontier Safeguards beta + Opus 4.5 deprecation (23 Nov) | https://platform.claude.com/docs/en/release-notes/overview | Read by harvest; platform item, space. |
| Genie 4 GA and tool retrieval in the Gemini API (19 Nov) | https://aistudio.google.com/docs/changelog | Read by harvest (~$0.10/s video); space. |
| Ling-3.2-air (inclusionAI, 23 Nov), Microsoft Aion 1.0 Instruct 2.3B (18 Nov), DaisyRose-27B (18–20 Nov) | https://huggingface.co/inclusionAI/Ling-3.2-air | Read by harvest; smaller open releases, self-reported numbers. |
| China CAC generative-AI filing statistics (20 Nov) | https://www.cac.gov.cn/2026-11/20/c_1796918603542950.htm | Read by harvest (1,245 services filed, 955 apps registered as of 31 Oct); space. |
| Xi–Trump Shenzhen readout (19 Nov) | https://www.mfa.gov.cn/eng/xw/zyxw/202611/t20261119_12063139.html | Read by harvest; one AI-safety line, nothing on chips. |
| ACUS "generative super intelligence" request for comments (19 Nov) | https://www.federalregister.gov/api/v1/documents/2026-23539.json | Read by harvest; minor; note US federal documents now use "Super Intelligence (SI)". |
| UK Sovereign AI Fund / NSSIF in Agon ($70M Series A at $450M, 23 Nov); MHRA–NICE mental-health AI sandbox (23 Nov) | https://www.gov.uk/government/news/sovereign-ai-and-national-security-strategic-investment-fund-backing-british-autonomous-defence-systems-firm | Read by harvest; space. |
| EU AI Board 10th meeting (18 Nov) | https://digital-strategy.ec.europa.eu/en/news/ai-board-holds-its-tenth-meeting | Procedural only. |
| ARC-AGI GPT-6.2 Sol results (54.9% Standard, partial coverage) | https://arcprize.org/results/openai-gpt-6-2-sol | Space; partial coverage noted by ARC. |
| Papers 2611.28341 (tools fail, agents fabricate), 2611.26216 (authorship unmasking), 2611.30583 (interrogation protocols), 2611.26157 (NariQ), 2611.24636 (Clover diffusion LM; weights from 28 Oct), 2611.26863, 2611.29651, 2611.24324, 2611.26809, 2611.30624 | https://arxiv.org/abs/2611.28341 | Abstracts read by harvest; space, smaller or older models, or artifacts predating the window. |
| Anthropic "Returning to the Neuron Basis" Parts 1–2 (23 Nov) | https://alignment.anthropic.com/2026/neuron-basis-applications/ | Read by harvest; 8B-scale models only; space. |
| Epoch data insights (18 Nov): agentic inference capacity 4.6×; Anthropic compute spend 4×/yr | https://epoch.ai/data-insights | Listing text only, pages not opened. |

### Opened, but outside the window or already covered

| Item | URL | Why it did not make the issue |
|---|---|---|
| Papers first listed 18–19 Nov with v1 on 16–17 Nov: 2611.21799 (controllable CoT), 2611.23365 (introspective oversight), 2611.21832 (sabotage auditing), 2611.22238, 2611.22161, 2611.22227 | https://arxiv.org/abs/2611.21799 | v1 before the window (after #13's arXiv cutoff); not carried over for space. |
| Physics of Language Models Part 4.2 (2611.24963) | https://arxiv.org/abs/2611.24963 | v1 12 Nov |
| DeepMind formal quantum programs blog (23 Nov) | https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/ | Paper 2611.09822 v1 6 Nov; narrow domain |
| Microsoft MAI models at Ignite | https://microsoft.ai/news/microsoft-ignite-2026/ | Dated 17 Nov; product announcements without independent numbers |
| California AG v. OpenAI (#13 item) | https://oag.ca.gov/news | No follow-up release 17–24 Nov |
| NVIDIA–Hugging Face acquisition line in the Q3 release | https://nvidianews.nvidia.com/ | Announced 3 Sep; not news |

### In window, but not verifiable to a primary source

| Item | URL | Why it did not make the issue |
|---|---|---|
| ANT first-day open ($111.50) / close ($97.17) and "$1.5 trillion" valuation | https://www.aljazeera.com/ | Press and market-data sites only; no exchange or Anthropic primary |
| House committee briefing request to Huang (18 Nov) | https://www.dexerto.com/ | No house.gov primary |
| Trump "rejects global AI regulation" at APEC; APEC Shenzhen declaration AI text | https://www.euronews.com/ | No White House or apec.org text found |
| Google acquires Howie; BrightAI $97M | https://themiddlemarket.com/ | Aggregator only |
| Kimi K3.1 Pro Prime (~20 Nov) | https://llmgateway.io/ | Tracker site only; nothing on kimi.com, HF or OpenRouter |
| Hy4-preview licence (reportedly Apache 2.0) vs Hy4 final | https://huggingface.co/tencent | Snippet only; not opened |
| Gulf/MENA: HUMAIN rollout, Infra SAR 2.5B financing, Aramco stake | https://www.humain.com/en/news | humain.com 403; secondaries dated 1–14 Nov |

---

## 3. Method

- **Window:** the seven days ending 2026-11-24, inclusive (18–24 November). Two items dated 17 November (GPT-6.2, NVIDIA Q3 results) were published after issue #13 was built and are carried with a sentence saying so.
- **Beats swept:**
  - Releases: Google blog and Gemini API changelog, Anthropic news and release notes, Thinking Machines, Qwen (site API, QwenCloud changelog), Z.ai docs, DeepSeek docs, Meta, Mistral, docs.x.ai, Microsoft AI, the HF API by creation date for ~30 orgs, and the OpenRouter models API. OpenAI via `news/rss.xml` plus `scripts/fetch_openai.py`, which read all eight OpenAI pages attempted directly (no 403s this run).
  - Research: arXiv cs.CL/cs.LG/cs.AI/cs.CV past-week listings (3,417 IDs), HF daily papers 18–24 Nov, and lab pages (alignment.anthropic.com, DeepMind, METR, Apollo, UK AISI, Transluce, Epoch).
  - Benchmarks: AA leaderboard (embedded JSON) and methodology, Vals Index, Terminal-Bench 4.0 and other Vals boards (plus an archived 18 Nov Vals Index copy), Epoch ECI CSV, ARC Prize, METR, UK AISI, Scale Labs, tbench.ai, CAISI.
  - Industry and policy: SEC EDGAR (curl with a generic UA), Federal Register API, oag.ca.gov, gov.uk and the CMA blog, EU digital-strategy, cac.gov.cn, mfa.gov.cn, and Gulf sources (HUMAIN, SDAIA, G42, MGX, KAUST).
- **Process:** four research sub-agents ran the harvest in parallel. The compiler then re-read every figure, identifier and date in the report from its primary on 2026-11-24 with curl (or the OpenAI helper), using string checks on the downloaded page, the arXiv abstract/HTML, or the filing. Vendor numbers are labelled as the vendor's own; AA, Vals, Epoch, ARC Prize and METR figures are independent.
- **Gulf/MENA:** nothing verifiable in window from HUMAIN, SDAIA, G42, MGX or KAUST (G42's newest post 2 Nov; humain.com 403).
- **Left out for lack of verification:** the ANT trading prices, the APEC/White House AI statements, Kimi K3.1 Pro Prime, and the leads in the table above.
- **Known gaps:**
  - Unreachable: humain.com (403), x.ai/news (403), arena.ai (403, so no Elo or Agent Arena figures), livebench.ai (JS shell), z.ai blog (JS shell), x.com (402), Bloomberg/FT (paywall).
  - tbench.ai's Terminal-Bench 4.1 board was not read, so Google's "65.2% on Terminal-Bench 4.1" for Neon is unchecked.
  - Not reached: Meta FAIR, MSR, Ai2, Goodfire and NVIDIA research pages; the DeepSeek and Qwen GitHub reports.
  - Papers submitted after the 19:00 UTC arXiv cutoff on 23 Nov appear in the 25 Nov listing and were not visible.
