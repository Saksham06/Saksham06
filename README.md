# Saksham Singhal

**Data Scientist II · Affle** &nbsp; / &nbsp; Delhi, India

I work on mobile advertising, where a click is only part of the story. One question I work on is whether someone who clicks an ad will reopen the app. That distinction shapes how I choose labels, evaluate predictions and design experiments.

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

## Featured work

These independent demos use synthetic data and fictional policies. Each project includes tests and a reproducible GitHub Actions workflow.

| Project | What I measured or tested |
| :--- | :--- |
| [**App-open propensity**](https://github.com/Saksham06/adtech-open-propensity) | LightGBM found **341 vs. 329 opens** in the top 630 clicks on a time-based holdout. The model improved ranking but overestimated total opens after a simulated shift. [Training run](https://github.com/Saksham06/adtech-open-propensity/actions/runs/51902421869) |
| [**Evidence RAG**](https://github.com/Saksham06/evidence-rag) | BM25 with domain aliases retrieved the right policy in the top three for **12/12** development questions. The first result was correct for **11/12**. [Evaluation](https://github.com/Saksham06/evidence-rag/actions) |
| [**Real-time ML serving**](https://github.com/Saksham06/realtime-ml-serving) | A FastAPI service scores synthetic histories. Docker integration tests exercise Redis caching, invalid inputs and fallback during cache failure. [Tests](https://github.com/Saksham06/realtime-ml-serving/actions) |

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

**Tools I use** &nbsp; Python · SQL · pandas · scikit-learn · LightGBM · PySpark · AWS
