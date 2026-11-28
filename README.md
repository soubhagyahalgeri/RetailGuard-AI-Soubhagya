# n8n Workflow — RetailGuard AI Inventory Investigation

> Owner: **Logeshwari** (AI Engineer · Application & Deployment). Back to [README](../README.md) · [Team KRA](../docs/KRA.md)

This folder holds the exported n8n workflow that powers the RetailGuard AI dashboard.

## Pipeline

| # | n8n node | What it does |
|---|---|---|
| 1 | Manual Trigger — *RetailGuard AI - Inventory Investigation* | Starts the run |
| 2 | HTTP Request — *API based Data Ingestion* | `GET` the synthetic inventory file from GitHub (raw URL) |
| 3 | Extract From File — *Data Parsing and Transformation* | Converts XLSX rows into JSON |
| 4 | Code (JavaScript) — *Business rules engine* | Calculates expected vs actual stock, variance and rule-based alerts (inventory variance, discount ≥ 20%, returns ≥ 4 units) |
| 5 | Code (JavaScript) — *Summary Node: KPI aggregation* | Aggregates totals and alert counts into one summary payload |
| 6 | HTTP Request — *Sending data to Lovable* | `POST` the summary JSON to `/api/public/receive-summary` with the `x-api-key` header |

```mermaid
flowchart LR
  A[Manual Trigger] --> B[HTTP GET<br/>GitHub dataset] --> C[Extract From XLSX] --> D[JS Business Rules] --> E[KPI Summary] --> F[HTTP POST<br/>Lovable dashboard]
```

## How to add the workflow file

1. In n8n, open the workflow → **⋯ menu → Download** (exports JSON).
2. **Before uploading, check the JSON contains no secrets.** n8n exports credential *names/IDs*, not values, but search the file for `x-api-key`, `Bearer`, `sk-` or any pasted key and remove it.
3. Rename it to `retailguardai_complete.json` and upload it to this `workflows/` folder (**Add file → Upload files** on GitHub).

## How to import and run

1. In n8n: **Workflows → Import from File** → select `retailguardai_complete.json`.
2. Create a **Header Auth** credential named `x-api-key` with the same secret as `N8N_SUMMARY_SECRET` in the app.
3. Attach the credential to the final HTTP Request node and click **Execute workflow**.
4. Open the dashboard — the Overview page shows the new summary.
