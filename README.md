# Hi, I’m Saksham Singhal

**Data Scientist II at Affle** · Delhi, India

A mobile ad gets a click. **Does the user reopen the app?** That’s one of the questions I model at Affle. I use behavioral data and experiments to understand which interactions lead to meaningful engagement.

Here I explore how to make ML and generative AI systems reliable. I compare models with simple baselines, test what happens when inputs fail, and publish the results so you can check the trade-offs yourself.

**Start here** &nbsp; [App-open prediction](https://github.com/Saksham06/adtech-open-propensity) · [RAG and agent evaluation](https://github.com/Saksham06/applied-ai-lab) · [Serving a local LLM](https://github.com/Saksham06/llm-gateway)

## AI engineering and experiments

These independent projects use public data, local models and simulated failures. Each run links to the tests and measured output.

| Project | What I learned or checked | Evidence |
| --- | --- | --- |
| [Ad reporting](https://github.com/Saksham06/adtech-stream-monitor) | Kafka delivered 1,168 messages. Spark removed 25 injected duplicates and Redis returned the expected snapshot. 71 ads still had approvals without clicks. | [Run](https://github.com/Saksham06/adtech-stream-monitor/actions/runs/51940085787) |
| [Campaign SQL agent](https://github.com/Saksham06/analytics-approval-agent) | A LangGraph workflow pauses for review. Denial returned no rows. Approval ran a read-only PostgreSQL query across three campaigns. | [Run](https://github.com/Saksham06/analytics-approval-agent/actions/runs/51940464215) |
| [LLM gateway](https://github.com/Saksham06/llm-gateway) | FastAPI streamed a live Qwen response through Ollama. The integration run also checked a cache hit and fallback behavior. | [Run](https://github.com/Saksham06/llm-gateway/actions/runs/51940280256) |
| [Financial sentiment](https://github.com/Saksham06/finance-lora) | On 565 held-out examples, TF-IDF led with 0.8483 F1. BERT with LoRA scored 0.7785 and its INT8 version scored 0.7836. | [Run](https://github.com/Saksham06/finance-lora/actions/runs/51940193751) |
| [Annual report search](https://github.com/Saksham06/filing-evidence) | On a 152-page report, BM25 rank fusion found the expected term in the top three pages for 3 of 4 queries. Tesseract recovered 98.8–100% of native tokens, but figures still need review. | [Run](https://github.com/Saksham06/filing-evidence/actions/runs/51940909124) |
| [Retail email targeting](https://github.com/Saksham06/retention-uplift) | On 12,784 held-out customers, estimated visit lift was 8.74 percentage points for response targeting versus 7.49 for uplift targeting at the same 25% budget. The comparison is inconclusive. | [Run](https://github.com/Saksham06/retention-uplift/actions/runs/51940734547) |
| [Movie recommendations](https://github.com/Saksham06/two-tower-recommendations) | Only 24 users qualified for the MovieLens time split. Recall@20 was 8.37% for collaborative filtering, 7.63% for popularity and 1.54% for the two-tower model. | [Run](https://github.com/Saksham06/two-tower-recommendations/actions/runs/51940375102) |
| [Model release](https://github.com/Saksham06/model-release-lab) | MLflow registered the challenger for shadow evaluation. A simulated scanner failure blocked rollout. Terraform validation runs without deploying infrastructure. | [Run](https://github.com/Saksham06/model-release-lab/actions/runs/51940774555) |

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

## Modeling and serving demos

These independent demos use synthetic data and fictional policies. Each project includes tests and a reproducible GitHub Actions workflow.

| Project | What I measured or tested |
| :--- | :--- |
| [**App-open propensity**](https://github.com/Saksham06/adtech-open-propensity) | LightGBM found **341 vs. 329 opens** in the top 630 clicks on a time-based holdout. The model improved ranking but overestimated total opens after a simulated shift. [Training run](https://github.com/Saksham06/adtech-open-propensity/actions/runs/51902421869) |
| [**Evidence RAG**](https://github.com/Saksham06/evidence-rag) | BM25 with domain aliases retrieved the right policy in the top three for **12/12** development questions. The first result was correct for **11/12**. [Evaluation](https://github.com/Saksham06/evidence-rag/actions) |
| [**Real-time ML serving**](https://github.com/Saksham06/realtime-ml-serving) | A FastAPI service scores synthetic histories. Docker integration tests exercise Redis caching, invalid inputs and fallback during cache failure. [Tests](https://github.com/Saksham06/realtime-ml-serving/actions) |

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

**Tools I use** &nbsp; Python · SQL · pandas · scikit-learn · LightGBM · PySpark · AWS
