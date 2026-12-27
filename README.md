# Saksham Singhal

**Data Scientist II at Affle** &nbsp; · &nbsp; Delhi, India

I develop predictive models and design experiments for mobile advertising. At Affle, I use behavioral data to estimate the likelihood that a user will reopen an app after clicking an ad. This helps distinguish clicks from subsequent engagement.

My independent projects cover **applied machine learning and AI engineering**, with a focus on retrieval, recommendation systems and model deployment. I publish baseline comparisons, test results and limitations alongside the code.

## Selected case studies

### [Advertising data quality](https://github.com/Saksham06/adtech-stream-monitor)

I restarted a Kafka consumer after 571 messages. It resumed from the saved offset and reconciled **1,143 ads from 1,173 messages**, including 25 injected retries and one correction. Spark still flagged 71 ads with approvals but no recorded clicks. The export alone cannot explain those discrepancies. [Replay results](https://github.com/Saksham06/adtech-stream-monitor/actions/runs/52047560927)

### [Financial document retrieval and agent evaluation](https://github.com/Saksham06/applied-ai-lab#financial-filings--which-evidence-can-an-analyst-trust)

On 100 FinQA questions, hybrid search with BM25 and Qdrant achieved **80.92% recall@5**. Neural reranking reduced recall to 78.08%. In a separate 12-question evaluation, Qwen accepted seven citations, six of which were correct. I retained the original search results for analyst review. [Benchmark results](https://github.com/Saksham06/applied-ai-lab/actions/runs/51906655740)

### [Retail recommendations](https://github.com/Saksham06/applied-ai-lab#retail--recommendations-and-replenishment)

I evaluated product recommendations on 3,926 held-out shopping baskets. Ranking products by how frequently customers bought them together increased **hit@10 from 36.68% to 57.79%**. [Reproduce the comparison](https://github.com/Saksham06/applied-ai-lab#reproduction)

## AI systems and deployment

| Project | Engineering focus | Verification |
| --- | --- | --- |
| [Campaign analytics agent](https://github.com/Saksham06/analytics-approval-agent) | LangGraph review requests expire after 15 minutes. A changed export invalidates approval before the read-only PostgreSQL report runs. | [Approval tests](https://github.com/Saksham06/analytics-approval-agent/actions/runs/52048031149) |
| [LLM gateway](https://github.com/Saksham06/llm-gateway) | Response streaming, caching and fallback with FastAPI and Ollama | [Integration tests](https://github.com/Saksham06/llm-gateway/actions/runs/51940280256) |
| [Model release](https://github.com/Saksham06/model-release-lab) | MLflow model registration, shadow evaluation and rollout checks under simulated data drift | [Release tests](https://github.com/Saksham06/model-release-lab/actions/runs/51940774555) |

<details>
<summary><strong>Additional experiments</strong> · Fine-tuning, document search, causal inference and ranking</summary>

| Project | Finding | Evidence |
| --- | --- | --- |
| [Financial sentiment](https://github.com/Saksham06/finance-lora) | On 565 held-out examples, TF-IDF led with 0.8483 F1. BERT with LoRA scored 0.7785 and its INT8 version scored 0.7836. | [Run](https://github.com/Saksham06/finance-lora/actions/runs/51940193751) |
| [Annual report search](https://github.com/Saksham06/filing-evidence) | On a 152-page report, BM25 rank fusion found the expected term in the top three pages for 3 of 4 queries. Tesseract recovered 98.8–100% of native tokens, but figures still need review. | [Run](https://github.com/Saksham06/filing-evidence/actions/runs/51940909124) |
| [Retail email targeting](https://github.com/Saksham06/retention-uplift) | On 12,784 held-out customers, estimated visit lift was 8.74 percentage points for response targeting versus 7.49 for uplift targeting at the same 25% budget. The comparison is inconclusive. | [Run](https://github.com/Saksham06/retention-uplift/actions/runs/51940734547) |
| [Movie recommendations](https://github.com/Saksham06/two-tower-recommendations) | 92 of 118 viewers had no prior likes. With a popularity fallback, recall@20 reached 9.56% for collaborative filtering and 9.06% for two towers. Popularity alone reached 9.46%. | [Run](https://github.com/Saksham06/two-tower-recommendations/actions/runs/52047932758) |

</details>

<details>
<summary><strong>Applied AI Lab</strong> · Retrieval, forecasting, advertising and credit data</summary>

## [Applied AI Lab](https://github.com/Saksham06/applied-ai-lab)

I test whether a more complex approach improves a business decision. [Reproduce the benchmarks](https://github.com/Saksham06/applied-ai-lab#reproduction) · [View the public run](https://github.com/Saksham06/applied-ai-lab/actions/runs/51906655740)

| Investigation | What I found |
| :--- | :--- |
| [Financial evidence retrieval](https://github.com/Saksham06/applied-ai-lab#financial-filings--which-evidence-can-an-analyst-trust) | On 100 FinQA questions, hybrid search with BM25 and Qdrant reached **80.92% recall@5**. Neural reranking reduced it to 78.08%. |
| [LangGraph and live Qwen](https://github.com/Saksham06/applied-ai-lab#does-an-agent-improve-the-shortlist) | On a 12-question check, the first hybrid result matched a labeled source in all 12. Model review accepted seven citations, six correct. I kept the original shortlist visible. |
| [Retail recommendations and forecasts](https://github.com/Saksham06/applied-ai-lab#retail--recommendations-and-replenishment) | Co-purchases improved hit@10 from **36.68% to 57.79%** on 3,926 held-out baskets. A weekday average reduced forecast error over 56 days. |
| [Ad attribution](https://github.com/Saksham06/applied-ai-lab#advertising--check-attribution-before-spending) | SQL and pandas agreed on campaign totals, but 71 of 1,143 rows showed approvals without clicks. That changes how I interpret the conversion ratio. |
| [Credit data quality](https://github.com/Saksham06/applied-ai-lab#credit--aggregate-audit) | Compared historical outcomes across repayment codes in 30,000 records, with confidence intervals for each group. |

[Six interactive simulations](https://github.com/Saksham06/applied-ai-lab#offline-simulations) use fictional inputs to explore the same domains. The dashboard, MCP tools and report API run locally.

</details>

<details>
<summary><strong>Modeling and inference</strong> · App-open prediction, RAG and real-time serving</summary>

These independent demos use synthetic data and fictional policies. Each project includes tests and a reproducible GitHub Actions workflow.

| Project | What I measured or tested |
| :--- | :--- |
| [**App-open propensity**](https://github.com/Saksham06/adtech-open-propensity) | LightGBM found **341 vs. 329 opens** in the top 630 clicks on a time-based holdout. The model improved ranking but overestimated total opens after a simulated shift. [Training run](https://github.com/Saksham06/adtech-open-propensity/actions/runs/51902421869) |
| [**Evidence RAG**](https://github.com/Saksham06/evidence-rag) | BM25 with domain aliases retrieved the right policy in the top three for **12/12** development questions. The first result was correct for **11/12**. [Evaluation](https://github.com/Saksham06/evidence-rag/actions) |
| [**Real-time ML serving**](https://github.com/Saksham06/realtime-ml-serving) | A FastAPI service scores synthetic histories. Docker integration tests exercise Redis caching, invalid inputs and fallback during cache failure. [Tests](https://github.com/Saksham06/realtime-ml-serving/actions) |

</details>

<details>
<summary>More projects and statistical work</summary>

## More projects

| Project | What to explore |
| :--- | :--- |
| [**Text Summarizer**](https://github.com/Saksham06/Text-Summarizer-Project) | How can a summary preserve the original wording? A Python tool selects sentences and restores their reading order. Try it in the browser, through a JSON API or from the command line. |
| [**Equity research pipeline**](https://github.com/Saksham06/hedge_fund_ai) | What information was available on a rebalance date? Explore historical index membership, reporting delays and forward signal tracking in a Python research pipeline. |
| [**Bike rental demand**](https://github.com/Saksham06/Demand-Analysis-of-Micro-Mobility-Service-Provider) | A Jupyter case study using hypothesis tests to investigate differences in Yulu rental demand. |
| [**ShopLedger**](https://github.com/Saksham06/ShopLedger) | Follow a sale from checkout to inventory, GST invoicing and customer credit in a Node.js and Express application. |

## More statistical work

[Walmart · Confidence intervals and the central limit theorem](https://github.com/Saksham06/Supermarket-Chain-Analysis)  
[Aerofit · Customer profiles and conditional probability](https://github.com/Saksham06/Fitness-Equipment-Brand-Analysis)

</details>

---

**Core tools** &nbsp; Python · SQL · PySpark · LightGBM · PyTorch · FastAPI · Docker · AWS
