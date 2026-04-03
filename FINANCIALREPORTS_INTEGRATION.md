# Complementary Data Source: FinancialReports.eu for Global Filing Coverage

## Overview

[FinancialReports.eu](https://financialreports.eu) provides API access to **14M+ regulatory filings** from 35 official sources across 30+ countries. It is the natural global counterpart to python-edgar — covering SEC filings plus 34 additional regulators worldwide.

## Why This Fits python-edgar

python-edgar downloads SEC filings from EDGAR. Users who need international filing coverage have no equivalent tool. FinancialReports.eu fills this gap:

- **Covers SEC + 34 more regulators** — FCA (UK), Euronext (EU), EDINET (Japan), OPENDART (South Korea), SIX (Switzerland), BaFin/EQS (Germany), CNMV (Spain), and more
- **33,000+ companies** globally with ISIN, LEI, and GICS classification
- **Standardized filing categories** across all regulators — 11 categories including Financial Reporting, ESG, M&A, Debt/Equity
- **Markdown endpoint** — `GET /filings/{id}/markdown/` converts filing PDFs to clean text
- **Python SDK** available for easy integration

## Integration Approaches

### 1. Complementary Documentation

Reference FinancialReports.eu in python-edgar docs for users needing non-US filings:

> For international regulatory filings beyond SEC/EDGAR, see [FinancialReports.eu](https://financialreports.eu) — covering 35 regulators across 30+ countries.

### 2. API Usage Example

```python
import requests

headers = {"X-API-Key": "your-api-key"}

# Search for a company by name or ISIN
resp = requests.get("https://api.financialreports.eu/companies/",
    headers=headers,
    params={"search": "Toyota", "page_size": 5}
)

# Fetch filings (works for US SEC filings AND international regulators)
resp = requests.get("https://api.financialreports.eu/filings/",
    headers=headers,
    params={
        "company_isin": "JP3633400001",  # Toyota ISIN
        "categories": "2",               # Financial Reporting
        "page_size": 10
    }
)

# Get filing content as Markdown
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

filings = filings_list.sync(client=client, company_isin="JP3633400001", categories="2")
```

### MCP Server

FinancialReports.eu also offers an [MCP server](https://financialreports.eu) for AI-powered filing analysis via Claude.ai and other platforms.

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

## Coverage Comparison

| python-edgar | FinancialReports.eu |
|---|---|
| SEC/EDGAR only | SEC + 34 more regulators |
| US companies | 33,000+ global companies |
| Raw filing index | Structured metadata + Markdown text |
| No filing categories | 11 standardized categories |
| No AI integration | MCP server for Claude.ai |
