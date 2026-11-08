## Hi, I'm Pakkaphon 👋

4th-year **Data Science and Business Analytics** student at KMITL, Bangkok.
I build LLM agent systems and data pipelines, and I like checking with numbers that a design choice actually holds up.

- 🤖 Working on: a multi-agent AI assistant for Thai personal finance (my senior project)
- 📊 Interested in: LLM agents, RAG, statistical modeling, BI and analytics
- 🌏 Languages: Thai (native), English

### Featured projects

**[Agentic AI for Personal Finance](https://github.com/pakkaphon-tangtonglang/agenticaiforpersonalfinance)**: multi-agent LLM system for Thai users, live on the web and LINE
- LangGraph hub-and-spoke: a router splits multi-topic messages across 6 specialist agents, plus an investment-guru agent
- RAG over 24 Thai financial documents (ChromaDB + Gemini embeddings)
- Router accuracy 95.6% (411/430), tax calculator 26/26 correct under 2026 Thai tax rules, 3.1x fewer tokens than a single-agent baseline
- FastAPI on Render + Neon Postgres, receipt and bank-statement OCR, 3,314 tests at 96.6% coverage

**[Bangkok Transit Property Analysis](https://github.com/pakkaphon-tangtonglang/bangkok-undervalue-condo)**: finds underpriced condos near BTS/MRT lines ([interactive map](https://pakkaphon123za-commits.github.io/bangkok-undervalue-condo/))
- Scraped and analyzed 9,599 transit-adjacent listings
- Mixed-effects model with a separate price-decay rate for each transit line, plus MAD-based outlier scoring
- Flagged 6.91% of listings as underpriced; BTS Sukhumvit has the steepest decay (−26.2% per km)

### Tech

**AI / LLM:** LangGraph · LangChain · RAG · ChromaDB · Gemini · prompt engineering · LLM evaluation
**Data:** Python · SQL · pandas · NumPy · scikit-learn · statsmodels · Plotly · Folium · Streamlit
**Engineering:** FastAPI · SQLAlchemy · PostgreSQL · pytest (TDD) · GitHub Actions · Render
