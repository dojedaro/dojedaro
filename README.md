# Daniel Ojeda

**AI engineer in Seoul. I build LLM agents and RAG systems, and I measure whether they work.**

**Now:** AI Engineer / AI Enabler Lead at Hopae, sole engineer for several Claude-based production systems, including a finance agent whose decisions a second Claude model checks, with human approval for new vendors; a company-knowledge RAG assistant over Slack, Notion, HubSpot, Drive and GitHub; and a competitor monitor.

**Before:** 8+ years of applied ML and analytics (Scotiabank, Iris Pricing Solutions). MBA and Master of Management Analytics (Queen's), M.Eng. in AI (Woosong). English, Spanish, French; conversational Korean.

[Portfolio](https://daniel-ojeda.vercel.app) · [한국어](https://daniel-ojeda.vercel.app/ko) · [LinkedIn](https://www.linkedin.com/in/danielojedar) · d.ojedaro@gmail.com

**Measured, from saved outputs:**
- An AI character's long-term memory, tested on 8 unseen synthetic people: **24 of 24** facts recalled when asked in different words (first version: 11 of 24), equal to pasting the full chat history at about half the prompt ([Onsae](https://github.com/dojedaro/onsae-memory-agent))
- Rolling upgrades and a rollback of an LLM guardrail gateway on Kubernetes: **0 of 2,994** requests failed; with its upstream deliberately killed, the same probe saw 119 of 691 fail ([llm-guardrail-k8s](https://github.com/dojedaro/llm-guardrail-k8s))
- Same model, three retrieval designs, 160 questions: one-shot vector RAG **55%**, a vector-search agent **94%**, knowledge-graph tools **100%** ([F1](https://github.com/dojedaro/f1-graphrag))
- A model checking its own code approved wrong code in **4 of 17** cases; a separate, larger checker in **1 of 20** (small samples, intervals overlap) ([Trust Me](https://github.com/dojedaro/trust-me-it-works))
- A fine-tuned 1.5B LLM scored **83%** and TF-IDF **85%**, reported as a tie ([QLoRA triage](https://github.com/dojedaro/qlora-maintenance-triage))
- On 5 questions, a team of agents lost **3-2** to a single agent that cost 30% less ([factcheck-agents](https://github.com/dojedaro/factcheck-agents))


**Jump to:** [How I build agents](#how-i-build-agents) · [Production-style systems](#production-style-systems) · [Experiments and evaluations](#experiments-and-evaluations) · [Built with Claude Code](#built-with-claude-code-apps-and-extensions) · [Earlier work](#more-work) · [Toolbox](#toolbox)

---

## How I build agents

When an agent fails, the prompt is rarely the problem. I design and measure the layers around the model, and my projects test them with the model held fixed:

| Layer | What I design | What I measured |
|---|---|---|
| **Context**: what the model sees on each call | Typed tools instead of raw text chunks; each agent sees only its own tools | Same model, different tools: one-shot retrieval **55%**, a search loop **94%**, knowledge-graph tools **100%** ([F1](https://github.com/dojedaro/f1-graphrag)) |
| **Loop**: trigger, goal, verification, memory | Verification that runs tests rather than giving opinions; an iteration cap and a stop when nothing changes | A separate checker (a larger model scoring the code, or tests that actually run) raised correctness from **58%** to **92–96%**; self-checking approved wrong code in **4 of 17** cases ([Trust Me, It Works](https://github.com/dojedaro/trust-me-it-works)) |
| **Harness**: the code that runs it reliably | Guarantees enforced in code: sandboxes, budgets, retries, resumable runs, traces | Code rejects any citation that didn't come from a real search ([factcheck-agents](https://github.com/dojedaro/factcheck-agents)); findings must cite a regulation article that exists ([Aegis](https://github.com/dojedaro/aegis)) |

In production at Hopae, a finance agent combines all three: it runs hourly, a verifier on a different Claude model checks every decision, new vendors need human approval, and corrections are saved as rules for future runs.

---

## Featured projects

The projects below are my public work, built with Claude Code as a pair programmer. I set the questions, the experimental design and the acceptance criteria, and every number comes from saved outputs you can open. My day-job code is private.

Grouped by what each project is: systems you can run, experiments that answer one question with a measurement, and apps and extensions for Claude itself.

### Production-style systems

#### [Fashion catalog vision](https://github.com/dojedaro/fashion-catalog-vision): product attributes, a human-review gate and visual search, full stack · [live demo](https://fashion-catalog-vision.vercel.app/)
General vs. fashion-tuned CLIP encoders on 5,999 catalog products (60x80 px). A linear probe labels product type at **91.6%** accuracy; a confidence gate auto-labels **90%** of products by type at **94.8%** precision and sends the rest to a review queue, but misses its target on colour, where blind label audits show part of the "error" is catalog label noise. Finding the same style in another colour within a brand's products: **34.5%** Recall@1 vs. **17.6%** random. Full-size images did not lift the probe. An HNSW index on the full 37,042-item catalog keeps **99.7%** of exact top-10 results at about 0.15 ms per query. FastAPI, ONNX, React, Docker, CI, and every README number traced to a results file.
`CLIP` `Visual search` `Human-in-the-loop` `FastAPI` `ONNX` `React` `FAISS`

#### [LLM guardrail on Kubernetes](https://github.com/dojedaro/llm-guardrail-k8s): deploying an AI-security gateway into a cluster, end to end
A deployment lab for a gateway that sits in front of an LLM API, redacts PII and screens prompt injection. Installed with Helm on a 3-node kind cluster and on k3s, with a simulated air-gapped install, default-deny NetworkPolicies proven by a probe that must connect first and then be blocked, and 3 upgrades plus a rollback with **0 of 2,994** requests failed (119 of 691 fail in the negative control). Eight drills (seven injected faults with written diagnoses and one NetworkPolicy enforcement proof), including a Helm 4 field-ownership conflict written up as a customer-style incident report. Weak spots published: on 45 prompts written by an independent reviewer, the first phrase rules flagged 21 of 25 safe prompts and missed 15 of 20 attacks; after narrowing, 3 of 25 and 6 of 20, measured on the same prompts the rules were then tuned to.
`Kubernetes` `Helm` `k3s` `NetworkPolicy` `Air-gapped install` `AI security`

#### [Aegis](https://github.com/dojedaro/aegis): AI compliance operations platform · [live demo](https://aegis-web-xi.vercel.app/)
A Claude agent that reviews systems against GDPR, eIDAS 2.0, AML/KYC and the EU AI Act. Its tools do the parts that must be exact: BM25 retrieval over a curated library of 26 article summaries linked to EUR-Lex, deterministic PII scanning, and findings that must cite an article in that library. On 11 author-written cases (one run) it found all 14 planted violations, with no findings on the 2 clean controls. RBAC audit trail, explainable KYC risk scoring, and 80 tests in CI.
`TypeScript` `Claude tool use` `RAG` `JWT/RBAC` `Vitest` `Playwright`

**Also built**
- [n8n lead triage](https://github.com/dojedaro/n8n-lead-triage): an n8n workflow that routes inbound sales leads. Claude reads the form and the company homepage and returns schema-checked signals; fixed rules the growth team owns pick the route (sales now, nurture, support, disqualify, human review), and every failure goes to a human. On 36 synthetic test leads I wrote, Opus and Haiku each routed all 36 correctly in all 3 runs, against 27 of 36 for keyword rules; on 30 harder leads (hidden injections, conflicting details, new languages) Haiku got 27 right against 13 for keyword rules, and two of its three misses traced to my own rules rather than the model. End-to-end CI runs the real n8n image. [Docs for reviewers](https://github.com/dojedaro/n8n-lead-triage/tree/main/docs).
- [Say What?](https://github.com/dojedaro/say-what): video Q&A in English, Spanish and Korean with timestamped citations; refuses when retrieval finds nothing. FastAPI, ChromaDB, 4 LLM providers, 62 tests.
- [LangGraph competitive-intelligence agent](https://github.com/dojedaro/langgraph-competitive-intelligence-agent): a Claude agent that maps nearby competitors with the Google Places API and writes a business report.

### Experiments and evaluations

#### [Onsae](https://github.com/dojedaro/onsae-memory-agent): an AI singer-songwriter that remembers a fan for a month · [watch the recorded month](https://dojedaro.github.io/onsae-memory-agent/)
A fictional AI artist with long-term memory. Every memory must quote the fan's own words, checked in code, and can be corrected or deleted on screen; closeness, mood and Korean speech level (존댓말 to 반말, only after the fan agrees) follow fixed rules. On 8 synthetic people written by a different model after the engine was frozen, it recalled **24 of 24** facts asked in different words (first version: 11 of 24), the same as pasting the full chat history at about half the prompt. A blind judge told the relationship stages apart 55% of the time (chance: 50%) until each stage got concrete permissions, then **80%**. Model-graded; no human ratings yet.
`Memory systems` `Context engineering` `Evaluation` `Python` `FastAPI` `Claude`

#### [F1 Graph RAG vs. vector RAG](https://github.com/dojedaro/f1-graphrag): when does a knowledge graph beat vector search? · [explore every run](https://dojedaro.github.io/f1-graphrag/)
A knowledge graph of 26 Formula 1 seasons with typed tools for a Claude agent, against vector RAG on the same model. On 160 structured questions with answers computed from the data, one-shot vector search scores **55%** (8% on counting); a vector agent that searches in a loop reaches **94%**; the graph agent gets **all 160**, including 40 held-out questions written after the tools existed, at a quarter of the vector agent's cost.
`Knowledge graphs` `Tool use` `RAG` `Evaluation` `Claude API`

#### [Trust Me, It Works](https://github.com/dojedaro/trust-me-it-works): can an AI tell when its own code is wrong?
Six checking strategies on 12 original "trap" coding tasks, scored by hidden tests the models never see. Self-checking approved wrong code in **4 of 17** cases, a separate, larger checker model in **1 of 20** (small samples, stated with intervals). The coding model never disputed a failing test, even the wrong ones. 144 runs for about $4, with 95% confidence intervals.
`Evaluation` `Code generation` `Claude API` `Sandboxing` `pytest`

#### [factcheck-agents](https://github.com/dojedaro/factcheck-agents): a multi-agent research team, measured against a single agent · [replay real runs](https://dojedaro.github.io/factcheck-agents/)
A planner, parallel researchers with web search, a critic and a writer, orchestrated in plain `asyncio` on the Claude API with no agent framework. Code, not a model, checks that every cited URL came from a real search and every citation points to evidence that passed the critic. Budgets, failure isolation, traces, and an eval with a position-swapped judge: the single agent won 3-2, and the README explains why.
`Python` `asyncio` `Claude API` `Multi-agent` `Evaluation`

#### [QLoRA maintenance triage](https://github.com/dojedaro/qlora-maintenance-triage): is a fine-tuned LLM worth its GPU on real fault reports?
Qwen2.5-1.5B fine-tuned with QLoRA to predict which component a metro train needs repaired, from 3,700 real maintenance fault reports with the repair text cut out so the model cannot read the answer. Fine-tuning lifts accuracy from **52%** to **83%** and cuts made-up answers from 12.7% to 0.1%; a TF-IDF baseline scores **85%**, a statistical tie (McNemar p = 0.15), and wins on rare components. Bootstrap intervals, leakage and near-duplicate audits, and an error analysis of why: one symptom often has several valid repairs.
`QLoRA` `PEFT` `Qwen2.5` `Evaluation` `Industrial data`

#### [VLM defect inspection](https://github.com/dojedaro/vlm-defect-inspection): how many defects are caught at 10% false alarms?
On MVTec AD, a PatchCore-style detector that learns only from good parts reaches AUROC **0.974** and catches 98% / 83% / 100% of defects at 10% false alarms (metal nut / screw / transistor). Qwen2.5-VL-3B zero-shot reaches **0.751** and never says "defective" at its default threshold. Fine-tuned ResNet-18 in between, 3 seeds, same held-out images.
`Computer vision` `Anomaly detection` `Vision-language models` `PyTorch` `Evaluation`

**Also measured**
- [QLoRA vs. LoRA vs. full fine-tuning](https://github.com/dojedaro/qlora-bert-sentiment-classification): all three measured on one GPU. Training only adapters cuts peak memory from 2.32 GB to 1.23 GB at a 0.7-point accuracy cost; the 4-bit part of QLoRA adds no saving on BERT, only a 2x slower prediction.
- [CarbonMindful](https://github.com/dojedaro/carbonmindful): carbon footprint of AI training runs across regional scenarios; the paper is accepted at the International Journal of Environment and Waste Management.
- [MCP-TRADI-WIN](https://github.com/dojedaro/tradiwin-explainable-trading-agents) (Master's thesis): multi-agent crypto forecasting under the Model Context Protocol, where LLMs explain decisions but never make them.

### Built with Claude Code: apps and extensions
Things that run inside Claude or extend it, rather than calling it from outside.
- [Matter Desk](https://github.com/dojedaro/graph-matter-mcp): a read-only MCP connector for Microsoft 365 matter files with an audit log; tested in mock mode only on a synthetic matter (229 tests); never run against a live Microsoft account.
- [Puente](https://github.com/dojedaro/puente-translator) · [demo](https://dojedaro.github.io/puente-translator/): a live interpreter for Korean, English and Spanish that answers at the speaker's formality level (존댓말/반말, usted/tú). In a 60-case eval (one run, grader fixed after the first results; both scores published), casual replies came out right 7 of 7 with the formality instructions and 4 of 7 without. It runs as a Claude artifact on the viewer's Claude plan, with no server or API key, and installs as a desktop app from the Claude desktop app; the public demo is a scripted sample.
- [shiba-cheer](https://github.com/dojedaro/shiba-cheer): a Claude Code plugin for Windows. When a reply takes 30 seconds or longer, a cartoon Shiba Inu pops up with a one-line summary, so you can tell which of several sessions finished.
### What measuring taught me
- **A model's own "looks good" is not a quality gate.** Self-review approved wrong code in 4 of 17 cases; a separate, larger model did in 1 of 20 ([trust-me-it-works](https://github.com/dojedaro/trust-me-it-works)).
- **A team of agents lost to one agent** (with the team's follow-up round off), on coverage rather than accuracy ([factcheck-agents](https://github.com/dojedaro/factcheck-agents#does-the-team-beat-one-agent)).
- **97% accuracy can miss most of what matters:** a bankruptcy model that caught 9 of 44 bankruptcies until rebalanced ([bankruptcy prediction](https://github.com/dojedaro/bankruptcy-prediction-imbalanced-classification)).
- **A confident agent can be wrong in a way its reasoning hides:** cos(60°) computed in radians ([ReAct agent](https://github.com/dojedaro/pdf-rag-react-agent-langchain)).
- **Metrics need checking too:** word-overlap scoring ranked a small model above GPT-3.5 ([policy QA](https://github.com/dojedaro/openai-rag-policy-qa-evaluation)), and a cleanly explained model was barely better than always guessing the most common class ([explainable AI](https://github.com/dojedaro/explainable-ai-shap-lime)).

<a name="more-work"></a>
<details>
<summary><b>Earlier work</b> (kept for reference): RAG series, multi-agent frameworks, audio ML, classical ML</summary>

**RAG techniques series:** each repo explores one approach
- [10-K retrieval evaluation](https://github.com/dojedaro/coca-cola-10k-retrieval-evaluation): SEC filings, reranking, Precision@K
- [Policy QA evaluation](https://github.com/dojedaro/openai-rag-policy-qa-evaluation): LlamaParse + ChromaDB with model comparisons
- [PDF RAG + ReAct agent](https://github.com/dojedaro/pdf-rag-react-agent-langchain): FAISS retrieval plus tool reasoning
- [Research-paper RAG](https://github.com/dojedaro/research-paper-rag-qa-system): hybrid BM25 + semantic retrieval

**Multi-agent frameworks**
- [CrewAI multi-agent workflows](https://github.com/dojedaro/crewai-claude-multiagent-workflows) · [AutoGen agents on Claude for EDA](https://github.com/dojedaro/autogen-claude-eda-agents)

**ML and deep learning**
- [BPE tokenizer from scratch on WikiText-2](https://github.com/dojedaro/bpe-tokenizer-from-scratch) · [Explainable AI with SHAP and LIME](https://github.com/dojedaro/explainable-ai-shap-lime) · [Bankruptcy prediction on imbalanced data](https://github.com/dojedaro/bankruptcy-prediction-imbalanced-classification)
- [Audio event classification (CNNs)](https://github.com/dojedaro/audio-event-classification) · [Transfer learning for audio anomaly detection](https://github.com/dojedaro/transfer-learning-audio-anomaly-detection)
</details>

---

## Toolbox

**LLMs and agents:** Claude, OpenAI and Gemini APIs · context, loop and harness engineering · tool use · LangGraph · CrewAI · AutoGen · LangChain · LlamaIndex · MCP
**Retrieval and evaluation:** knowledge graphs (NetworkX) · ChromaDB · FAISS · BM25 · reranking · Precision@K · position-swapped LLM judges · confidence intervals
**ML:** PyTorch · TensorFlow/Keras · Hugging Face Transformers/PEFT/tokenizers · QLoRA · scikit-learn · XGBoost · LightGBM · SHAP/LIME · Whisper
**Engineering:** Python · TypeScript · FastAPI · Express · SQL · n8n · Docker · Kubernetes (kind) · Helm · GitHub Actions · pytest/Vitest

---

## Contact

d.ojedaro@gmail.com · Seoul, South Korea · [LinkedIn](https://www.linkedin.com/in/danielojedar) · [Portfolio](https://daniel-ojeda.vercel.app)
