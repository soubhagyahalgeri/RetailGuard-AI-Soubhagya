# RetailGuard AI links

**Lovable website URL** :   https://retailguardai.lovable.app

**Vercel website URL**  :   https://retailguardai-zeta.vercel.app

**Loom video link**     :   https://www.loom.com/share/31d1db4d5eba4f21b52a9ac58c8a8977

**N8N workflow json**   :   [workflows/retailguardai_complete.json](workflows/README.md)

**Team KRA (who did what)** :   [docs/KRA.md](docs/KRA.md)

**Product Requirements (PRD)** :   [docs/PRD.md](docs/PRD.md)

## 👥 Team & Contributions

| Member | Role | Key Result Area |
|---|---|---|
| Soubhagya Halgeri | Team Lead · Business / Product Lead | PRD, business rules, user stories, scope and demo narrative |
| Anju Abhilash | Data & Analytics | Synthetic dataset, variance logic and reference results |
| Logeshwari | AI Engineer · Application & Deployment | n8n pipeline, Lovable dashboard integration, Vercel deployment |
| Triveni G | QA & AI Evaluation | Test plan, invalid-input cases, AI brief evaluation |
| Nagashree V | User Research & Adoption | Persona review, walkthroughs, user guidance and presentation |

➡️ Full KRA with deliverables, success measures and evidence links: **[docs/KRA.md](docs/KRA.md)**


# RetailGuard AI

RetailGuard AI is an inventory anomaly and fraud detection dashboard. It transforms raw retail data into prioritized, evidence-backed cases for human review using an AI-powered pipeline, presenting the insights on a high-density, dark-themed analytics interface.

## 🏗 Architecture Overview (Push Model)

RetailGuard AI utilizes a "Push" architecture to seamlessly deliver long-running AI analysis from an automation backend to a secure frontend.

1. **The Pipeline (n8n)**: An n8n workflow fetches inventory source data, validates it, calculates expected vs. actual stock, detects anomalies, and generates AI explanations.
2. **The Sender (n8n HTTP Node)**: Once analysis is complete, n8n packages the KPI summary and POSTs the JSON payload directly to the frontend's API endpoint.
3. **The Gatekeeper (Lovable / TanStack Start)**: The Lovable application acts as both the frontend and backend. The `/api/public/receive-summary` endpoint securely receives the payload, verifies the API key using constant-time equality, and validates the schema.
4. **The Vault (Database)**: Validated payloads are written to the `retailguard_summary` table. Row Level Security (RLS) ensures only authenticated dashboard users can read the operational data.
5. **The Dashboard (React)**: The frontend auto-refreshes to display the latest KPIs, global anomaly radar, and interactive store maps.

## ✨ Features

* **Strict Dark Mode UI**: Deep charcoal backgrounds with neon teal/cyan primary actions and semantic status colors.
* **Live KPI Overview**: Tracks total records analyzed, active alerts, high-priority cases, and discrepancy values.
* **AI Investigations**: Displays AI-generated reasoning, evidence, and recommended verification steps for flagged stock anomalies.
* **Split-Screen Case Explorer**: A filterable data table paired with a dark-themed interactive map for store-level intelligence.
* **Secure Webhook Receiver**: Built-in backend endpoint that rejects unauthorized payloads and protects data via RLS.

## 🛠 Tech Stack

* **Frontend & API**: [Lovable Cloud](https://lovable.dev/) / TanStack Start (React)
* **Automation & AI Pipeline**: [n8n](https://n8n.io/)
* **Database**: Supabase (PostgreSQL with Row Level Security)
* **Mapping**: Mapbox / Leaflet (Dark Tile Layer)

## 🔄 n8n Workflow

<img width="3002" height="1612" alt="image" src="https://github.com/user-attachments/assets/51310148-fd0a-4659-9b00-d7b7dc76b4a1" />

RetailGuard AI n8n Workflow

### Workflow Steps:
1. **Fetch**: Retrieve source inventory file (e.g., from GitHub).
2. **Validate & Calculate**: Compute expected stock vs. actual physical stock.
3. **Analyze**: Apply rule-based alerts (Inventory Variance, Discount >= 20%, Returns >= 4 units).
4. **AI Generation**: Generate human-readable investigation notes and next steps.
5. **Summarize & Push**: An HTTP Request node POSTs the final metrics to the Lovable dashboard.

## 🚀 Setup & Configuration

### 1. Lovable Backend Configuration
The Lovable app requires a secret key to authenticate incoming payloads from n8n.
1. Generate a strong, random 32-character string (e.g., using `openssl rand -hex 16`).
2. In your Lovable project settings, add a new Environment Variable:
   * **Key**: `N8N_SUMMARY_SECRET`
   * **Value**: `<your-generated-secret>`
3. Deploy the application to activate the endpoint.

### 2. n8n Sender Configuration
Configure the final **HTTP Request** node in your n8n workflow to push data to Lovable.

* **Method**: `POST`
* **URL**: `https://<your-lovable-project-id>.lovable.app/api/public/receive-summary`
* **Authentication**: Generic Credential Type → Header Auth
* **Credential Setup**: 
  * **Name**: `x-api-key`
  * **Value**: `<your-generated-secret>` (Must exactly match `N8N_SUMMARY_SECRET`)
* **Body Content Type**: `JSON`
* **Body**: `{{ $json }}` 

*Required JSON Schema for the body:*
```json
{
  "totalRecords": 750,
  "inventoryAlerts": 80,
  "discountAlerts": 131,
  "returnsAlerts": 245,
  "recordsRequiringReview": 379,
  "recordsWithValidationIssues": 32
}
```
### 3. Prompts used for website building

The Lovable prompts used to generate the dashboard are in [docs/PROMPTS.md](docs/PROMPTS.md).

This project was built with [Lovable](https://lovable.dev).

**Live app**: https://retailguardai.lovable.app


## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/57abe9f6-dda3-4ea8-912a-1bec464f53fb).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```

## RetailGuardAi Dashboard - Overview

<img width="1505" height="853" alt="Screenshot 2026-11-26 at 9 46 10 AM" src="https://github.com/user-attachments/assets/98589e51-33a1-452b-b8e5-8c4bfa401689" />

## CaseExplorer page

<img width="1488" height="831" alt="Screenshot 2026-11-26 at 9 54 22 AM" src="https://github.com/user-attachments/assets/28831c9f-af76-48e6-a934-35d00a05e5e8" />

## Store Intelligence page

<img width="1505" height="590" alt="Screenshot 2026-11-26 at 9 55 55 AM" src="https://github.com/user-attachments/assets/86974837-6c25-4f54-b6a0-fe844a726024" />

## Access Review page

<img width="1508" height="528" alt="Screenshot 2026-11-26 at 10 20 13 AM" src="https://github.com/user-attachments/assets/9d829603-fe7f-4261-8932-b58b35fb088d" />


# Vercel Deployment

## step 1

**Github repo** : Exported the entire codebase from Lovable to retailguardaiproject Github repository

## step 2

**Deployment to vercel** : Created an account in vercel and connected GitHub in the connectors and deployed the code in vercel.

<img width="1493" height="854" alt="Screenshot 2026-11-26 at 12 26 21 PM" src="https://github.com/user-attachments/assets/4281858a-dd13-4df0-9489-065079af6907" />

Vercel deployed the application and created the production endpoint

## Vercel Dashboard

<img width="1495" height="946" alt="Screenshot 2026-11-26 at 12 28 21 PM" src="https://github.com/user-attachments/assets/6e7975c3-55ed-402b-80b6-b61d29601091" />


# Errors encountered/Incident Summary/Resolution

## ERROR #1

**N8N and Lovable Integration failed**

## ERROR #2

**Vercel was not being updated with the Latest Retailguard summary**
