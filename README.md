# Evidence-Grounded-Portfolio-Optimizer


A broker-style portfolio research application for U.S. equities. The system combines market data, financial-news sentiment analysis, and the classical Harris Hawks Optimization algorithm to produce allocation weights, position caps, Sharpe-ratio results, and a readable portfolio briefing.

> **Educational disclaimer:** This project is for research and educational purposes only. It does not provide financial advice, investment recommendations, or guaranteed returns.

## Overview

The application transforms a portfolio-optimization workflow into a full-stack web application:

```
User selects U.S. companies
        ↓
Company search resolves names to ticker symbols
        ↓
Market prices and financial-news headlines are collected
        ↓
FinBERT scores financial sentiment
        ↓
Harris Hawks Optimization calculates classical portfolio weights
        ↓
The dashboard displays allocations, sentiment, caps, and briefing
```

The current version is intentionally **classical**. It does not use quantum computing, Qiskit, QAOA, or quantum-random search. Retrieval-augmented generation (RAG) is planned as a future enhancement and is not part of the current implementation.

## Main features

- Classical Harris Hawks portfolio optimization

- FinBERT-based financial sentiment scoring

- U.S. company-name and ticker search

- Market-price and financial-news collection

- Expected-return and covariance-based portfolio analysis

- Sentiment-aware allocation guardrails and position caps

- Sharpe-ratio reporting

- Portfolio briefing generated from calculated results

- Dark broker-style research-terminal interface

- Responsive layout for desktop and mobile browsers

- Public-demo rate limiting

- Market-data, news, and company-search caching

- FastAPI health endpoint

- Docker Compose deployment

- Caddy gateway for public HTTP traffic

- Optional SwiftUI client foundation for future native iOS development

## Technology stack

### Frontend

- React

- TypeScript

- Vite

- Tailwind CSS

- Recharts

- Responsive browser interface

### Backend

- Python

- FastAPI

- Uvicorn

- NumPy

- Pandas

- yfinance

- FinBERT through Hugging Face Transformers

- Harris Hawks Optimization

- Financial-news RSS feeds

### Deployment

- Docker

- Docker Compose

- Caddy

- Ubuntu 24.04 on AWS EC2

## Project structure

```
portfolio-optimizer/
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI routes and application startup
│   │   ├── harris_hawks.py      # Classical portfolio optimizer
│   │   ├── market_data.py       # Price history and market metrics
│   │   ├── news.py              # Financial-news retrieval
│   │   ├── sentiment.py          # FinBERT loading and scoring
│   │   └── briefing.py           # Portfolio result summary
│   ├── models/                   # Optional fine-tuned FinBERT files
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── client/src/
│   │   ├── pages/Home.tsx        # Main research workbench
│   │   ├── lib/portfolioApi.ts   # Frontend API client
│   │   └── components/           # Charts and reusable UI components
│   └── Dockerfile
├── ios/                          # SwiftUI client foundation
├── docker-compose.yml
├── Caddyfile
└── README.md
```

The exact folders may vary slightly between the deployment bundle and the frontend-only repository, but the application follows this separation between UI, API, data processing, and deployment configuration.

## API

### Health check

```
GET /api/health
```

Example response:

```json
{
  "ok": true,
  "model_loaded": true,
  "public_demo_safeguards": {
    "rate_limit": "6 requests per 60 seconds per client",
    "market_data_cache_ttl_seconds": 300,
    "news_cache_ttl_seconds": 300,
    "company_search_cache_ttl_seconds": 600
  }
}
```

### Optimize a portfolio

```
POST /api/portfolio/optimize
Content-Type: application/json
```

Request:

```json
{
  "tickers": ["AAPL", "MSFT", "NVDA"]
}
```

Example response shape:

```json
{
  "tickers": ["AAPL", "MSFT", "NVDA"],
  "weights": {
    "AAPL": 0.34,
    "MSFT": 0.38,
    "NVDA": 0.28
  },
  "sharpe": 1.42,
  "sentiment": {
    "AAPL": 0.21,
    "MSFT": 0.17,
    "NVDA": 0.08
  },
  "cap": {
    "AAPL": 0.35,
    "MSFT": 0.40,
    "NVDA": 0.30
  },
  "briefing": "The portfolio balances expected return, volatility, sentiment, and position caps."
}
```

The `use_quantum` request field has been removed. The optimizer now always uses the classical Harris Hawks implementation.

## Run locally

### Backend

```bash
cd backend
python -m venv .venv
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

On Windows PowerShell:

```
.venv\Scripts\Activate.ps1
```

Install dependencies and start FastAPI:

```bash
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

If the project uses `main.py` directly rather than `app/main.py`, use:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

### Frontend

```bash
cd frontend
pnpm install
pnpm dev
```

Set the backend address when required:

```bash
VITE_API_BASE_URL=http://localhost:8000 pnpm dev
```

The browser frontend must be able to reach the FastAPI server. Configure CORS appropriately for the local frontend origin.

## Run with Docker Compose

From the project root:

```bash
docker compose up -d --build
```

Check the services:

```bash
docker compose ps
docker compose logs --tail=100
```

Stop the services:

```bash
docker compose down
```

The intended production flow is:

```
Browser → Caddy → React frontend
                   ↓
                 FastAPI
                   ↓
        market data + news + FinBERT
```

## AWS EC2 deployment

The application has been deployed to an Ubuntu EC2 instance using Docker Compose and Caddy.

On the EC2 server:

```bash
cd ~/portfolio-optimizer-deployment
sudo docker compose up -d --build
sudo docker compose ps
```

Verify the API through the gateway:

```bash
curl -i http://localhost/api/health
```

The security group should normally allow:

| Port | Source | Purpose |
| --- | --- | --- |
| 22 | Your IP only | SSH administration |
| 80 | Anywhere | Public HTTP access |
| 443 | Anywhere | HTTPS after a domain is configured |

Do not expose the internal frontend or FastAPI ports publicly when Caddy is handling the gateway.

## Classical optimization model

The allocation engine uses a classical population-based search process. Candidate portfolios are evaluated using a fitness function based on portfolio performance and risk, including:

- Expected returns

- Covariance and volatility

- Sharpe ratio

- Portfolio-weight constraints

- Per-position allocation caps

- Financial sentiment guardrails

FinBERT is used as a signal layer. It does not replace the optimizer and it does not independently decide the final portfolio weights.

## Rate limiting and caching

The public demonstration includes safeguards to reduce accidental overload:

- Six optimization requests per minute per client

- Market-data cache duration: five minutes

- News cache duration: five minutes

- Company-search cache duration: ten minutes

The frontend displays a cooldown message when the API returns HTTP `429`.

## Current scope

Included now:

- Classical portfolio optimization

- Market and news signals

- FinBERT sentiment

- Company search

- Responsive dashboard

- Dockerized deployment

- EC2 hosting

Deferred for a later phase:

- Retrieval-augmented generation (RAG)

- SEC filing ingestion and vector search

- User login and saved portfolios

- Custom domain and HTTPS

- Automated CI/CD through Jenkins or GitHub Actions

- Production native iOS distribution

## Future RAG phase

RAG will be added later as an evidence and explanation layer. It should retrieve relevant financial filings, earnings documents, and news passages without replacing the classical optimizer:

```
RAG              → retrieves supporting financial evidence
FinBERT          → scores financial sentiment
Harris Hawks     → calculates portfolio allocations
```

## Resume description

> Built a full-stack classical portfolio research platform using FastAPI, React, yfinance, FinBERT sentiment analysis, and Harris Hawks Optimization to generate explainable U.S. equity allocations under risk and position-cap constraints; containerized and deployed the application on AWS EC2 with Docker Compose and Caddy.

## Disclaimer

This software is an educational and research project. Portfolio outputs are algorithmic demonstrations and should not be treated as financial advice or a recommendation to buy or sell securities.
