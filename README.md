## Hi, I'm Pakkaphon 👋

4th-year **Data Science and Business Analytics** student at KMITL, Bangkok, looking for Data Scientist and Data Analyst roles.
I build end-to-end data projects (SQL pipelines, statistical and ML models, Power BI dashboards, deployed APIs), and I like checking with numbers that a design choice actually holds up.

- Working on: a multi-agent AI assistant for Thai personal finance (my senior project)
- Interested in: survival analysis, statistical modeling, BI and analytics, LLM agents
- Languages: Thai (native), English

### Featured projects

**[Purchase-to-Pay Payment Analytics](https://github.com/pakkaphon-tangtonglang/p2p-payment-analytics)**: which invoices get paid late, and which make this week's payment run ([live API](https://pakkaphon-p2p-payment-analytics.azurewebsites.net/docs))
- DuckDB SQL marts from the BPI Challenge 2019 event log: 251,734 purchase-order items, 1.6M events
- Payment takes a median of 85 days (P90 155); five vendors hold 51% of slow items
- Survival models (Cox, AFT, XGBoost survival) at three stages with a strict time-based split; a vendor-history baseline beat them, so the API serves it first
- Weekly payment-run classifier (AUC 0.93 vs 0.81 baseline) and conformal 80% prediction intervals
- 3-page Power BI dashboard, FastAPI in Docker on Azure App Service, CI with leakage tests

**[Agentic AI for Personal Finance](https://github.com/pakkaphon-tangtonglang/agenticaiforpersonalfinance)**: multi-agent LLM system for Thai users, live on the web and LINE
- LangGraph hub-and-spoke: a router splits multi-topic messages across 6 specialist agents, plus an investment-guru agent
- RAG over 24 Thai financial documents (ChromaDB + Gemini embeddings)
- Router accuracy 95.6% (411/430), tax calculator 26/26 correct under 2026 Thai tax rules, 3.1x fewer tokens than a single-agent baseline
- FastAPI on Render + Neon Postgres, receipt and bank-statement OCR, 3,314 tests at 96.6% coverage

**[Bangkok Transit Property Analysis](https://github.com/pakkaphon-tangtonglang/bangkok-undervalue-condo)**: finds underpriced condos near BTS/MRT lines ([interactive map](https://pakkaphon-tangtonglang.github.io/bangkok-undervalue-condo/))
- Scraped and analyzed 9,219 listings near train stations
- Gradient boosting estimates a fair price: 11.5% median error in buildings whose sale prices it had not seen, vs 30.1% for a linear baseline
- Flagged 746 listings (8.1%) as underpriced with a robust MAD z-score
- Mixed-effects model with a separate price-decay rate for each transit line; BTS Sukhumvit is the steepest (−26.8% per km)

### Tech

**Data:** SQL (DuckDB, PostgreSQL) · Python · pandas · NumPy · scikit-learn · statsmodels · scikit-survival · XGBoost
**BI and viz:** Power BI (DAX, star schema) · Plotly · Folium · Streamlit
**AI / LLM:** LangGraph · LangChain · RAG · ChromaDB · Gemini · prompt engineering · LLM evaluation
**Automation:** Make · n8n
**Engineering:** FastAPI · Docker · Azure · SQLAlchemy · pytest (TDD) · GitHub Actions · Render
