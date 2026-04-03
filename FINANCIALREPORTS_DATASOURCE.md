# Data Source Suggestion: FinancialReports.eu for Fundamental Filing Data

## Overview

[FinancialReports.eu](https://financialreports.eu) provides API access to **14M+ regulatory filings** from 35 official sources across 30+ countries. It adds fundamental filing data to complement AI-Kline's technical analysis — and since both support MCP, integration is straightforward.

## Why This Fits AI-Kline

AI-Kline provides technical analysis with MCP support. FinancialReports.eu adds:

- **Fundamental filing data** — annual reports, financial statements, ESG disclosures, M&A announcements
- **MCP-compatible** — FinancialReports.eu has its own [MCP server](https://financialreports.eu), pairing naturally with AI-Kline's MCP interface
- **Markdown endpoint** — `GET /filings/{id}/markdown/` for LLM-ready text analysis
- **Global coverage** — 35 regulators, 30+ countries, 33,000+ companies
- **Filing event dates** — usable as signals alongside technical indicators

## Integration Approaches

### 1. MCP Server Companion

Run FinancialReports.eu's MCP server alongside AI-Kline, giving AI assistants access to both technical charts and regulatory filings.

### 2. Filing Data API

```python
import requests

headers = {"X-API-Key": "your-api-key"}

# Fetch filings for a company
resp = requests.get("https://api.financialreports.eu/filings/",
    headers=headers,
    params={
        "company_isin": "US5949181045",  # Microsoft
        "categories": "2",               # Financial Reporting
        "page_size": 5
    }
)

# Get filing content as Markdown for AI analysis
filing_id = resp.json()["results"][0]["id"]
content = requests.get(
    f"https://api.financialreports.eu/filings/{filing_id}/markdown/",
    headers=headers
).text
```

### 3. Python SDK

```bash
pip install financial-reports-generated-client
```

```python
from financial_reports_client import Client
from financial_reports_client.api.filings import filings_list

client = Client(base_url="https://api.financialreports.eu")
client = client.with_headers({"X-API-Key": "your-api-key"})

filings = filings_list.sync(client=client, company_isin="US5949181045", categories="2")
```

## API Details

| Property | Value |
|---|---|
| **Base URL** | `https://api.financialreports.eu` |
| **API Docs** | [docs.financialreports.eu](https://docs.financialreports.eu/) |
| **Authentication** | API key via `X-API-Key` header |
| **Python SDK** | `pip install financial-reports-generated-client` |
| **Rate Limiting** | Burst limit + monthly quota |
| **Companies** | 33,230+ |
| **Total Filings** | 14,135,359+ |
| **Sources** | 35 official regulators |

## Complementary Value

| AI-Kline (current) | + FinancialReports.eu |
|---|---|
| Technical analysis / charts | Regulatory filing documents |
| Price-based signals | Filing event dates as signals |
| MCP interface | MCP server for filings |
| — | Annual report text (Markdown) |
| — | ESG, M&A, management changes |
