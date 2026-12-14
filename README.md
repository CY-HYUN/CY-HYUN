<div align="center">

# Changyong Hyun
<!-- GitHub Profile README - Last updated 2026-12-14 -->

### AI/ML Engineer | LLM Evaluation & Agentic Systems | MSc @ Télécom SudParis (IP Paris)

**Paris / Europe** · **6 months evaluating LLM agents for CAD** · **PyTorch · LangGraph · MLflow**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/changyong-hyun)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:xhangyong.hyun@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/CY-HYUN)
[![Website](https://img.shields.io/badge/Website-cy--hyun.github.io-0D1117?style=flat&logo=githubpages&logoColor=white)](https://cy-hyun.github.io)

</div>

---

## Summary

AI/ML engineer with an MSc in Data Science & Network Intelligence from **Télécom SudParis (Institut Polytechnique de Paris)**, graduated October 2026, with six months of industry experience at **MECAGENT** in Paris, evaluating LLM agents that turn engineering drawings into 3D CAD models.

I specialise in the part most teams skip: **deciding whether the thing actually works.** On the system I worked on, the headline 3D-similarity score passed rotated parts and imitated sheet-metal folds as if they were correct. So most of my work became evaluation design: build the instrument first, then let it decide what to change.

Open to LLM / ML engineer roles in Paris and Europe, hybrid or remote.

## Experience

### AI Engineer Intern · MECAGENT, Paris, France · May to Oct 2026

**The work:** LLM agents that turn 2D engineering drawings into 3D CAD models. **My part:** evaluation of the drawing-reading stage and of the agents' outputs, plus a C# toolkit the agent could call.

- **Designed the evaluation for the agent's drawing-reading stage** against reference parts built by the company's CAD expert, not model opinions.
- **Showed the headline 3D-similarity metric scores rotated parts and imitated sheet-metal folds like correct ones.**
- **Verified LLM-written trace analyses (MLflow, Arize Phoenix) against computed facts**; a reject-by-default re-check separated real hallucinations from false alarms.
- **Designed vision-LLM reading stages** that took geometry tagging from absent to most features on reference parts.
- **Traced the agent's invented-API errors:** its documentation retrieval (RAG) was failing on every call, and restoring it barely moved the errors, so the cause lay elsewhere.
- **Wrote a self-tested C# SolidWorks API toolkit, merged into the team's codebase**; in a controlled A/B run, the agent completed every planned bend with it and fell short without it.
- **Reported a pre-registered negative result** at the same length as a positive one, and caught my own hand labels being wrong when three models disagreed with them; from then on the labels in that work were checked against the geometry.
- **Worked inside the team's process:** pull requests, code review and trace-referenced technical reports.

**Tech:** Python · C# · SolidWorks API · LangChain / LangGraph · MLflow · Arize Phoenix · vision-language models · AWS Bedrock · pytest

> *The company's internal results are covered by a confidentiality agreement, so this describes method and ownership rather than internal figures. Happy to go deeper on the engineering in conversation.*

### Big Data Intern · Hanwha Aerospace, South Korea · Jul to Dec 2024

- Drove [DEFT](https://github.com/CY-HYUN/Global-Defense-Export-Analysis-Project), a defense-export tool scoring 170 countries from 102,188 records, end to end in a seven-person team: **Best Performance Award (1st of all teams)**.
- Built the ETL joining four public sources (World Bank, SIPRI, UCDP, WGI), reconciling 210+ country-name variants.
- Modelled export drivers with OLS (held-out R² 0.461) and K-Means: economic capacity mattered (p<0.001), governance did not (p=0.791).

### Access Control & Automation Intern · S-Tec System, South Korea · Mar to Aug 2020

- Built a Python framework joining RFID readers, CCTV and access logs: manual monitoring cut from about 8 to 2 hours a day.

## Selected Projects

### rag-golden-eval and rag-golden-serve · RAG built eval-first, then served and gated · Oct to Nov 2026

[Eval repo](https://github.com/CY-HYUN/rag-golden-eval) · [Serve repo](https://github.com/CY-HYUN/rag-golden-serve)

- Froze a golden set of 140 questions, each with a verbatim source quote, on 150 arXiv papers before building the pipeline. Then measured a five-rung ladder, from closed book to hybrid retrieval with a reranker, with one harness and a measured noise band (0.014).
- BM25 and hybrid retrieval both reached 0.721 grounded-answer accuracy. A cross-encoder reranker on hybrid cut it to 0.593, with recall@5 falling from 0.731 to 0.588.
- Checked the LLM judge against 30 answers I labelled blind. It matched on correctness for 29 of 30 (kappa 0.91) and on faithfulness for 27 of 30 (kappa 0.53, below my 0.6 bar: it was more lenient than I was). Both are reported.
- Served it with FastAPI and vLLM (143 to 1,280 output tokens/s from 1 to 32 concurrent requests, a 0.5B model on a free T4), added Prometheus, Grafana, OpenTelemetry and Langfuse, and deployed it with Helm and Terraform on a local Kubernetes (kind) cluster.
- Made the golden set a required GitHub Actions check: a pull request that dropped recall@5 from 91/119 to 48/119 passed the unit tests and was refused by the check.

### text2cad-verifier · Does LLM-written CAD code run, and is the part the right size? · Oct 2026

[Repo](https://github.com/CY-HYUN/text2cad-verifier) · [Demo](https://cy-hyun.github.io/text2cad-verifier/demo/)

- Built two verifiers for 151 Text2CAD-Bench prompts. One runs the generated program in a separate process with a time limit and an import allow-list, then checks the solid with OpenCascade. The other reads the expected size from the text, so it needs no ground truth.
- One repair round fixed 3 of the 4 programs that failed to run on procedure prompts, and 2 of 3 on geometric prompts. Generating the same prompts a second time moved the failure count by 2, so the repair is reported next to that noise. Total cost about $5 through the Message Batches API.
- Served the verifiers as a FastAPI service, wrote a Dockerfile and published a demo page.

### Synthetic-Instruction-Tuner · LoRA and DPO fine-tuning with no API fees and no human labelling · Nov 2025 to Jan 2026

[Repo](https://github.com/CY-HYUN/Synthetic-Instruction-Tuner)

- Generated 1,500 instruction pairs with Magpie-style prompting (Llama-3.1-8B-Instruct), kept 1,258 (83.9%) after six rule-based filters, and built 600 preference pairs scored by a reward model.
- LoRA (r=8, 12.16M trainable parameters on the 4-bit model) cut validation perplexity from 3.02 to 1.98 over three seeds. Prompt tuning ended worse than the base model (3.62). DPO training took about 2 minutes.
- An earlier version quoted benchmark scores that a source audit found were hardcoded demo values no notebook produced. I removed them and documented the removal in the repo.

### QoE prediction · A leakage analysis that changed the answer · Oct to Dec 2025

[Repo](https://github.com/CY-HYUN/Poqemon-QoE-Dataset-master)

- Found that an 81.6%-accuracy model on 1,543 sessions relied on features only available after a session ends. Rebuilt it on objectively available features (48.2% accuracy, macro F1 0.442) and led with the lower number.
- Quantified the 33.3-point gap across four classifiers. The experiment script is committed and was re-run twice, byte-identical.

### SemEval 2026 Task 2 · Emotion prediction from user post histories · Oct 2025 to Jan 2026

[Repo](https://github.com/CY-HYUN/Deep-Learning-project-SemEval-2026-Task-2)

- RoBERTa-base + BiLSTM + attention. Best single model: validation mean Pearson r 0.6554 on a random 15% split where the same users appear in training and validation. The same architecture scored 0.5053 to 0.6554 across seeds.
- Found that my training code logged Pearson r under the name "CCC" and corrected it in the repo.

## Other Public Work

- [**claim-gate**](https://github.com/CY-HYUN/claim-gate): a Claude Code Stop hook that blocks an agent reply claiming "done", a count or "all/every" without evidence (17 tests). I use Claude Code and Codex daily inside a harness I built and version myself.
- [**job-posting-checker**](https://github.com/CY-HYUN/job-posting-checker): answers, with the sentence behind each answer, whether a posting requires French, is open to someone in France, and what contract and salary it offers (520 labelled cases).
- [**kmmlu-lighteval**](https://github.com/CY-HYUN/kmmlu-lighteval): adds the Korean KMMLU benchmark to Hugging Face lighteval. On 5 of its 45 subjects, with one small model on CPU, all 700 answers matched lm-evaluation-harness. I opened [pull request #1425](https://github.com/huggingface/lighteval/pull/1425) upstream (open).
- Also on GitHub: [Paper Radar](https://github.com/CY-HYUN/paper-radar), [paper2agent-paper-check](https://github.com/CY-HYUN/paper2agent-paper-check), [korean-ai-tell](https://github.com/CY-HYUN/korean-ai-tell), [Movie Trip](https://github.com/CY-HYUN/Movie-Trip) (maps and routing integration in a team of four) and [Insurance SOA](https://github.com/CY-HYUN/Insurance-Claim-Processing-SOA) (REST, SOAP, gRPC and GraphQL services with a Java orchestrator).

## Skills

- **Evaluation and experiments:** rubric and golden-set design, LLM-as-judge validation, noise-floor and ablation design, leakage detection, pre-registered acceptance criteria, A/B testing.
- **LLM and agents:** PyTorch, Hugging Face (Transformers, PEFT, TRL), LoRA, DPO; LangChain, LangGraph, MCP; RAG (BM25, dense, hybrid, reranking); vision-language models; AWS Bedrock.
- **Engineering:** MLflow, Arize Phoenix, Langfuse; FastAPI, Flask, vLLM, Docker, Kubernetes (kind), Helm, Terraform, Prometheus, Grafana, OpenTelemetry, GitHub Actions, pytest, Git.
- **Languages:** Python, SQL (PostgreSQL), C#, Java, TypeScript.
- **Data and ML:** scikit-learn, Pandas, NumPy, statsmodels, time-series forecasting (LSTM), ETL and entity reconciliation, Power BI.

## Education

**MSc, Data Science & Network Intelligence** · Télécom SudParis, Institut Polytechnique de Paris, France · Sep 2025 to Oct 2026

Focus: large language models, NLP, deep learning, data engineering.

**B.Eng, Computer Engineering** · Tech University of Korea, Siheung, South Korea · 2023 to 2025

Before that: Robot Control & Measurement Engineering at Changwon National University (studies only, transferred to Tech University of Korea).

## Languages

Korean (native) · English (C1) · French (A2, beginner; I work in English)
