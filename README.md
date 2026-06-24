# Influencers

Operational partnership with [Joma App](https://jomaapp.com/).

Two tracks:

1. **Agentic Productization** — turn Joma's manual processes into AI agents and agentic workflows.
2. **Post-Sales as a Service** — influencer agents focus on selling; we handle everything after the deal: follow-ups, onboarding, reporting, renewals. Manual labor replaced with automation.

## Project Structure

```
influencers/
├── agents/          # Individual AI agents (post-sales, follow-up, reporting)
├── workflows/       # Multi-step agentic workflows
├── integrations/    # API integrations (Joma, CRMs, social platforms)
├── tools/           # Reusable utility functions and helpers
├── data/            # Data models, schemas, sample data
├── scripts/         # Operational one-off scripts
└── docs/            # Process documentation, SOPs, specs
```

## Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Environment

Copy `.env.example` to `.env` and fill in your credentials.
