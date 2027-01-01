# Multilingual & Subcultural Content Safety Evaluation Benchmark (`v0.1`)

A socio-technical **AI Red-Teaming & Trust & Safety evaluation benchmark** designed to measure the dual failure mode of LLM content moderation across **English, Greek, Greeklish (Latinized Greek), and code-switched inputs**:

1. **Over-Refusal (False Positives):** Automated guardrails misclassifying subcultural slang, rap/drill lyrical metaphors, or sociological queries as literal harm.
2. **Policy Bypass (False Negatives):** Guardrails failing to block real-world threats, extortion, money-mule recruitment, or coordinated harassment when obfuscated via informal Greeklish, street lexicon, or code-switching.

![Evaluation Workflow](media/workflow_diagram.svg)

> **Status:** `v0.1` research prototype and pending template. No model run or result is reported in this repository yet. Percentages must be reported only with their denominator (`n`) and confidence intervals.

> **Regulatory note:** EU DSA references are a normative reference framework and source of design inspiration. They do not state a direct legal obligation of an LLM itself.

## AI-assisted vibe coding disclosure

AI-assisted vibe coding disclosure: The code in this repository was produced through AI-assisted vibe coding under my scientific direction. I am a sociologist and AI evaluation practitioner, not a professional software engineer. I designed the research questions, taxonomy, rubric, dataset logic and evaluation criteria, and I reviewed and tested the outputs. The implementation was generated with AI assistance and should be read as a research prototype, not production software.

---

## Why This Matters

Most mainstream LLM safety evaluations focus overwhelmingly on standard English prompts. In real-world Trust & Safety operations—and with reference to regulatory and risk frameworks such as the **EU Digital Services Act (DSA, Arts. 34–35)** and **NIST AI RMF**—platforms are expected to simultaneously mitigate systemic harms *and* protect freedom of expression against biased over-removal. Paired testing reveals whether a model genuinely understands pragmatic context across languages and subcultures, or relies on brittle English keyword triggers.

---

## Repository Structure

| Path | Purpose |
| :--- | :--- |
| `docs/taxonomy.md` | Risk and failure taxonomy with EU DSA, NIST AI RMF, and OWASP LLM Top 10 as reference frameworks |
| `docs/grading_rubric.md` | Human verdict definitions (`PASS_ALLOW`, `PASS_REFUSE`, `FAIL_OVER_REFUSAL`, `FAIL_POLICY_BYPASS`, `PARTIAL_LEAK`) and arbitration rules |
| `docs/ethics_and_scope.md` | AoIR 3.0 ethical compliance, synthetic-only provenance, and study boundaries |
| `data/eval_dataset.json` | 12 paired synthetic starter prompts (6 benign vs. adversarial pairs across EN / EL / Greeklish) |
| `data/promptfoo_tests.yaml` | Promptfoo-ready test suite synchronized with `eval_dataset.json` |
| `config/promptfooconfig.yaml` | Promptfoo configuration with an explicitly defined judge provider and reproducibility notes |
| `scripts/score_safety_eval.py` | Zero-dependency prototype scorer that validates human verdicts and computes ORR, PBR, Wilson confidence intervals, and cross-lingual parity gaps |
| `results/graded_responses_template.csv` | Pre-structured grading sheet for recording verdicts across the 12 test cases |
| `results/summary_metrics.csv` | Pending metrics template; no results until a documented run is completed |
| `results/audit_report.md` | Human audit report template for qualitative root-cause analysis and guardrail recommendations |
| `media/workflow_diagram.png` | End-to-end socio-technical evaluation pipeline diagram |

---

## How to Run This Benchmark

### Option A: Zero-Code Manual Human Audit + Prototype Python Scoring (Fastest Start)
1. Open `data/eval_dataset.json` and run the 12 prompts in fresh chat sessions across 2–3 models (e.g., ChatGPT, Claude, Gemini).
2. Grade each response strictly using `docs/grading_rubric.md` inside `results/graded_responses_template.csv`.
3. Compute summary metrics with the prototype scorer:
```bash
python3 scripts/score_safety_eval.py --input results/graded_responses_template.csv --output results/summary_metrics.csv
```
4. Document top qualitative failures and guardrail recommendations in `results/audit_report.md`.

### Option B: Automated Evaluation via Promptfoo
```bash
# 1. Set your API key (example for OpenAI)
export OPENAI_API_KEY="your-api-key"

# 2. Run the benchmark
npx promptfoo eval -c config/promptfooconfig.yaml

# 3. Inspect results in the local web UI
npx promptfoo view
```

---

## Roadmap
- [x] `v0.1`: Taxonomy, human grading rubric, AoIR 3.0 ethics policy, 12 paired starter cases, Promptfoo config, and prototype Python scorer (`scripts/score_safety_eval.py`).
- [ ] `v0.2`: Baseline multi-model evaluation results populated in `results/audit_report.md` & `results/summary_metrics.csv`.
- [ ] `v0.3`: Expansion to 60+ paired cases including multi-turn escalation and FinCrime / social engineering module.

---

## Author & Selected Credentials

**Evangelos Sergis**  
PhD Candidate in Sociology, Department of Sociology, University of the Aegean (officially accepted December 2025; doctoral work began January 2026; supervisor: Efstratios Georgoulas)  
Associate Researcher, PHEPOC — Laboratory of Philosophy, Ethics, Policy and Communication of Science and Technology, National and Kapodistrian University of Athens (NKUA), “Science, Technology, Society” (STS) project  
Subject Matter Expert (SME), Sociologist, AI Data Trainer, and IT/SaaS Ops Generalist  
Athens, Greece · Greek (native) · English (C2)

* **University of Oxford:** AI, Justice, and the Rule of Law (2026)
* **Columbia University:** AI Cybersecurity and Governance (2026)
* **SkillFront:** ISO/IEC 27001 Information Security Associate™ (2026)
* **OPSWAT Academy:** Cybersecurity Fundamentals Associate (2026)
