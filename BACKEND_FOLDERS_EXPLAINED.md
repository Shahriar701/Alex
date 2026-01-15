# Backend Folders Explained - What Each Lambda Does

This guide explains what each folder in the `backend/` directory does. Each folder represents a separate AWS Lambda function (except `database` and `researcher` which are different).

---

## 🎯 Quick Overview

```
backend/
├── planner/      → Orchestrator (boss) - coordinates all other agents
├── tagger/       → Classifies stocks/ETFs (asset class, region, sector)
├── reporter/     → Writes portfolio analysis reports (markdown text)
├── charter/      → Creates chart/visualization data (JSON)
├── retirement/   → Calculates retirement projections (Monte Carlo simulations)
├── researcher/   → Independent research agent (runs on schedule, not Lambda)
├── ingest/       → Ingests documents into S3 Vectors knowledge base
├── database/     → Shared database library (not a Lambda)
└── api/          → FastAPI backend for frontend (runs on Lambda)
```

---

## 📁 Detailed Breakdown

### 1. `planner/` - The Orchestrator (The Boss)

**What it does**: This is the **master coordinator** that manages the entire portfolio analysis workflow.

**Key Responsibilities**:
- Receives user requests for portfolio analysis
- Checks if instruments (stocks/ETFs) have classification data
- If missing, automatically calls the `tagger` agent
- Coordinates three specialized agents in parallel:
  - Calls `reporter` to generate text analysis
  - Calls `charter` to create visualizations
  - Calls `retirement` to calculate projections
- Compiles all results into a complete analysis

**How it works**:
- Uses OpenAI Agents SDK with **Tool Calling**
- Has tools like `invoke_reporter()`, `invoke_charter()`, `invoke_retirement()`
- Invokes other Lambda functions via AWS Lambda SDK
- Loads portfolio summary data from database

**Key Files**:
- `agent.py` - Agent logic and Lambda invocation functions
- `lambda_handler.py` - Entry point for Lambda
- `templates.py` - Instructions for the orchestrator agent

**Example Flow**:
```
User requests analysis → Planner checks instruments → 
If missing data → Calls Tagger → 
Then calls Reporter, Charter, Retirement in parallel → 
Saves all results to database
```

---

### 2. `tagger/` - Instrument Classifier

**What it does**: Automatically classifies financial instruments (stocks, ETFs, bonds) with detailed metadata.

**Key Responsibilities**:
- Determines **asset class** (equity, fixed_income, real_estate, commodities, cash, alternatives)
- Determines **geographic regions** (North America, Europe, Asia, etc.)
- Determines **sector allocation** (Technology, Healthcare, Financials, etc.)
- Gets current market price
- Stores all this data in the `instruments` table

**How it works**:
- Uses OpenAI Agents SDK with **Structured Outputs** (not Tool Calling)
- Takes a symbol (e.g., "SPY") and name, returns structured classification
- Validates that all allocations sum to 100%
- Can process multiple instruments with retry logic for rate limits

**Key Files**:
- `agent.py` - Classification logic with Pydantic models
- `lambda_handler.py` - Entry point
- `templates.py` - Instructions for classification

**Example**:
```
Input: symbol="SPY", name="SPDR S&P 500 ETF Trust"
Output: {
  asset_class: {equity: 100%},
  regions: {north_america: 100%},
  sectors: {technology: 25%, healthcare: 15%, ...},
  current_price: 450.25
}
```

**When it runs**:
- Automatically called by `planner` when instruments are missing data
- Can also be called directly via Lambda

---

### 3. `reporter/` - Report Writer

**What it does**: Generates comprehensive portfolio analysis reports in **markdown format**.

**Key Responsibilities**:
- Analyzes portfolio composition and diversification
- Evaluates risk exposure
- Generates executive summary
- Creates detailed analysis sections:
  - Portfolio Composition Analysis
  - Risk Assessment
  - Diversification Analysis
  - Retirement Readiness
  - Recommendations
- Retrieves market insights from S3 Vectors knowledge base
- Writes in clear, professional financial language

**How it works**:
- Uses OpenAI Agents SDK with **Tool Calling**
- Has a tool: `get_market_insights()` - searches S3 Vectors for relevant research
- Takes portfolio data and user preferences as input
- Outputs markdown text that gets saved to `jobs.report_payload` in database

**Key Files**:
- `agent.py` - Report generation logic
- `lambda_handler.py` - Entry point
- `templates.py` - Instructions for report writing

**Example Output**:
```markdown
# Portfolio Analysis Report

## Executive Summary
Your portfolio is well-diversified with $150,000 total value...

## Portfolio Composition
- 70% Equity
- 25% Fixed Income
- 5% Cash

## Recommendations
1. Consider increasing international exposure...
2. Rebalance to target allocation...
```

**When it runs**:
- Called by `planner` when user requests portfolio analysis
- Runs in parallel with `charter` and `retirement`

---

### 4. `charter/` - Chart Maker

**What it does**: Creates **visualization data** (charts) for the frontend to display.

**Key Responsibilities**:
- Calculates portfolio allocations across multiple dimensions:
  - Asset classes (equity, bonds, etc.)
  - Geographic regions
  - Industry sectors
  - Account types
  - Top holdings
- Generates JSON data for 4-6 different charts
- Formats data for Recharts (React charting library)
- Ensures all percentages sum to 100%

**How it works**:
- Uses OpenAI Agents SDK with **Structured Outputs** (not Tool Calling)
- Analyzes portfolio upfront to calculate all metrics
- Outputs JSON in a specific format for the frontend
- No tools needed - just structured output

**Key Files**:
- `agent.py` - Chart data generation logic
- `lambda_handler.py` - Entry point
- `templates.py` - Instructions and JSON format specification

**Example Output**:
```json
{
  "charts": [
    {
      "key": "asset_class_distribution",
      "title": "Asset Class Distribution",
      "type": "pie",
      "data": [
        {"name": "Equity", "value": 105000.00, "color": "#3B82F6"},
        {"name": "Bonds", "value": 30000.00, "color": "#10B981"},
        {"name": "Cash", "value": 15000.00, "color": "#EF4444"}
      ]
    },
    {
      "key": "geographic_exposure",
      "title": "Geographic Distribution",
      "type": "bar",
      "data": [...]
    }
  ]
}
```

**When it runs**:
- Called by `planner` when user requests portfolio analysis
- Runs in parallel with `reporter` and `retirement`
- Output saved to `jobs.charts_payload` in database

---

### 5. `retirement/` - Retirement Specialist

**What it does**: Calculates **retirement projections** using Monte Carlo simulations.

**Key Responsibilities**:
- Projects portfolio value at retirement
- Runs Monte Carlo simulations (500 scenarios) to calculate success probability
- Calculates safe withdrawal rates (4% rule)
- Generates year-by-year projections
- Analyzes retirement readiness
- Provides recommendations for improving success rate

**How it works**:
- Uses OpenAI Agents SDK with **Structured Outputs** (not Tool Calling)
- Runs Monte Carlo simulation with:
  - Equity returns: 7% average, 18% volatility
  - Bond returns: 4% average, 5% volatility
  - Real estate returns: 6% average, 12% volatility
  - Inflation: 3% per year
- Calculates probability of sustaining retirement income for 30 years
- Outputs markdown analysis with specific numbers and recommendations

**Key Files**:
- `agent.py` - Retirement calculation logic (Monte Carlo, projections)
- `lambda_handler.py` - Entry point
- `templates.py` - Instructions for retirement analysis

**Example Output**:
```markdown
# Retirement Readiness Analysis

## Current Situation
- Portfolio Value: $150,000
- Years to Retirement: 25
- Target Annual Income: $80,000

## Monte Carlo Results (500 scenarios)
- Success Rate: 72% (probability of meeting income goals)
- Expected Value at Retirement: $850,000
- 10th Percentile (worst case): $450,000
- 90th Percentile (best case): $1,200,000

## Recommendations
1. Increase savings rate to improve success probability...
2. Consider adjusting asset allocation...
```

**When it runs**:
- Called by `planner` when user requests portfolio analysis
- Runs in parallel with `reporter` and `charter`
- Output saved to `jobs.retirement_payload` in database

---

### 6. `researcher/` - Independent Research Agent

**What it does**: **Autonomously** researches market trends and stores insights in the knowledge base.

**Key Responsibilities**:
- Runs on a schedule (EventBridge, every 2 hours) - **NOT orchestrated by planner**
- Browses financial websites using Playwright MCP server
- Researches current market trends, company news, earnings
- Analyzes economic indicators
- Generates investment insights
- Stores research in S3 Vectors knowledge base for later retrieval

**How it works**:
- Runs on **App Runner** (not Lambda) - needs to stay running for web browsing
- Uses OpenAI Agents SDK with **Tool Calling**
- Has tools:
  - `ingest_financial_document()` - stores research in S3 Vectors
- Uses **Playwright MCP server** for web browsing
- Operates independently - doesn't wait for user requests

**Key Files**:
- `server.py` - FastAPI server (runs on App Runner)
- `tools.py` - Tool definitions
- `mcp_servers.py` - Playwright MCP server setup
- `context.py` - Agent instructions

**Example Flow**:
```
EventBridge triggers → Researcher browses financial websites → 
Finds market insights → Analyzes data → 
Stores in S3 Vectors → Later retrieved by Reporter agent
```

**When it runs**:
- Scheduled via EventBridge (every 2 hours)
- Can also be triggered manually via API endpoint
- **Independent** - not part of the planner orchestration

---

### 7. `ingest/` - Document Ingestion Lambda

**What it does**: Ingests text documents into the **S3 Vectors** knowledge base.

**Key Responsibilities**:
- Takes text input (from API Gateway or other sources)
- Generates embeddings using SageMaker endpoint
- Stores vectors in S3 Vectors with metadata
- Makes research documents searchable

**How it works**:
- Lambda function triggered by API Gateway
- Calls SageMaker embedding endpoint (all-MiniLM-L6-v2 model)
- Uses S3 Vectors API to store embeddings
- Metadata includes source, category, timestamp

**Key Files**:
- `ingest_s3vectors.py` - Main ingestion logic
- `lambda_function.py` - Lambda handler
- `search_s3vectors.py` - Search functionality

**Example Input**:
```json
{
  "text": "Apple Inc. reported strong earnings...",
  "metadata": {
    "source": "financial-news",
    "category": "earnings",
    "company_name": "AAPL"
  }
}
```

**When it runs**:
- Called by API Gateway when documents are submitted
- Also called by `researcher` agent when it finds new information

---

### 8. `database/` - Shared Database Library

**What it does**: **NOT a Lambda** - this is a shared Python library used by all agents.

**Key Responsibilities**:
- Provides database connection and query methods
- Uses AWS RDS Data API (no VPC needed!)
- Provides Pydantic schemas for data validation
- Handles migrations and seed data

**Key Files**:
- `src/database.py` - Database connection and methods
- `src/schemas.py` - Pydantic models for validation
- `migrations/001_schema.sql` - Database schema
- `seed_data.py` - Populates initial ETF data

**How it's used**:
- All Lambda functions import this library
- Provides methods like:
  - `db.users.find_by_clerk_id()`
  - `db.accounts.find_by_user()`
  - `db.positions.find_by_account()`
  - `db.instruments.find_by_symbol()`
  - `db.jobs.find_by_id()`

**Example Usage** (in any agent):
```python
from database.src import Database

db = Database()
user = db.users.find_by_clerk_id("user_123")
accounts = db.accounts.find_by_user("user_123")
```

---

### 9. `api/` - FastAPI Backend

**What it does**: Provides REST API endpoints for the **frontend** to interact with the system.

**Key Responsibilities**:
- Handles user authentication (Clerk JWT tokens)
- CRUD operations for:
  - Users
  - Accounts
  - Positions
  - Jobs (analysis requests)
- Submits analysis jobs to SQS queue
- Returns job results to frontend

**How it works**:
- FastAPI application wrapped with Mangum for Lambda
- Uses Clerk authentication middleware
- Connects to database using shared `database/` library
- Sends jobs to SQS queue (which triggers planner Lambda)

**Key Files**:
- `main.py` - FastAPI routes and handlers
- `lambda_handler.py` - Lambda entry point (wraps FastAPI)

**Example Endpoints**:
```
GET  /api/users/me          - Get current user
POST /api/accounts           - Create account
GET  /api/accounts           - List user's accounts
POST /api/positions          - Add position
POST /api/jobs               - Request portfolio analysis
GET  /api/jobs/{job_id}      - Get analysis results
```

**When it runs**:
- Runs on Lambda (via API Gateway)
- Handles all frontend requests
- Triggers analysis jobs via SQS

---

## 🔄 How They Work Together

### User-Triggered Analysis Flow

```
1. User clicks "Analyze Portfolio" in frontend
   ↓
2. Frontend calls api/ → POST /api/jobs
   ↓
3. API Lambda sends message to SQS queue
   ↓
4. Planner Lambda triggered by SQS
   ↓
5. Planner checks instruments → if missing, calls Tagger
   ↓
6. Planner calls Reporter, Charter, Retirement in parallel
   ↓
7. All agents save results to database
   ↓
8. Frontend polls api/ → GET /api/jobs/{job_id}
   ↓
9. User sees complete analysis (report + charts + projections)
```

### Independent Research Flow

```
1. EventBridge triggers Researcher (every 2 hours)
   ↓
2. Researcher browses financial websites
   ↓
3. Researcher analyzes market trends
   ↓
4. Researcher stores insights in S3 Vectors
   ↓
5. Later, Reporter agent retrieves these insights
   ↓
6. Insights included in portfolio analysis reports
```

---

## 📊 Summary Table

| Folder | Type | Purpose | Key Technology |
|--------|------|---------|---------------|
| `planner/` | Lambda | Orchestrates all agents | Tool Calling |
| `tagger/` | Lambda | Classifies instruments | Structured Outputs |
| `reporter/` | Lambda | Writes analysis reports | Tool Calling |
| `charter/` | Lambda | Creates chart data | Structured Outputs |
| `retirement/` | Lambda | Calculates projections | Structured Outputs |
| `researcher/` | App Runner | Autonomous research | Tool Calling + MCP |
| `ingest/` | Lambda | Ingests documents | SageMaker embeddings |
| `database/` | Library | Shared DB access | RDS Data API |
| `api/` | Lambda | Frontend API | FastAPI + Mangum |

---

## 🎓 Key Concepts

### Structured Outputs vs Tool Calling

**Structured Outputs** (Tagger, Charter, Retirement):
- Agent returns a structured object (Pydantic model)
- No tools needed
- Used when agent just needs to process data and return formatted output

**Tool Calling** (Planner, Reporter, Researcher):
- Agent has access to functions it can call
- Used when agent needs to interact with external systems
- Example: Reporter calls `get_market_insights()` to search knowledge base

### Why Some Run in Parallel

Planner calls Reporter, Charter, and Retirement **in parallel** because:
- They don't depend on each other
- They all read from the same portfolio data
- Faster overall execution
- Better user experience

### Why Researcher is Independent

Researcher runs on a schedule because:
- Market research needs to happen continuously
- Not tied to user requests
- Populates knowledge base for later use
- Needs to stay running (App Runner) for web browsing

---

I hope this helps you understand what each folder does! Each one has a specific role in the multi-agent system.
