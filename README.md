# 📊 ad-revenue-dashboard

> **Python + React dashboard connecting Meta Ads, Google Ads, and WooCommerce revenue — ROAS tracking, cohort analysis, and spend alerts.**

[![Python](https://img.shields.io/badge/Python-3.11+-3776ab?style=flat&logo=python&logoColor=white)](https://python.org)
[![React](https://img.shields.io/badge/React-18-61dafb?style=flat&logo=react&logoColor=black)](https://react.dev)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110-009688?style=flat)](https://fastapi.tiangolo.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Overview

`ad-revenue-dashboard` pulls data from Meta Ads, Google Ads, and WooCommerce into a single dashboard so you can see your actual ROAS — not the platform-reported number, but the real revenue impact per dollar spent.

Built for performance marketers and eCommerce store owners who are tired of switching between three dashboards and doing math in a spreadsheet.

---

## Features

- 📈 **Unified ROAS** — ad spend vs. actual WooCommerce revenue, not platform-attributed
- 🔄 **Auto-sync** — pulls fresh data every hour via scheduled jobs
- 👥 **Cohort analysis** — see how customers acquired from each channel perform over time
- 🚨 **Spend alerts** — get notified when daily spend exceeds thresholds
- 📅 **Date range comparison** — compare any two time periods side by side
- 🏷️ **UTM attribution** — track revenue back to campaigns, ad sets, and individual ads
- 📤 **CSV export** — export any report to CSV
- 🌐 **Multi-account** — manage multiple ad accounts and stores from one dashboard

---

## Architecture

```
Data Sources              Backend (Python)          Frontend (React)
────────────              ────────────────          ────────────────
Meta Ads API      →       FastAPI + Celery   →      Dashboard UI
Google Ads API    →       PostgreSQL         →      Charts (Recharts)
WooCommerce API   →       Redis (cache)      →      Tables + Filters
                          Scheduled sync             Alerts
```

---

## Quick Start

### Backend

```bash
git clone https://github.com/TradeStackDev/ad-revenue-dashboard.git
cd ad-revenue-dashboard/backend

pip install -r requirements.txt
cp .env.example .env
# Fill in your API credentials

# Start database
docker-compose up -d db redis

# Run migrations
alembic upgrade head

# Start API
uvicorn app.main:app --reload

# Start background sync worker
celery -A app.tasks worker --beat --loglevel=info
```

### Frontend

```bash
cd ad-revenue-dashboard/frontend
npm install
cp .env.example .env.local
# Set REACT_APP_API_URL=http://localhost:8000
npm start
```

---

## Environment Variables

```env
# Meta Ads
META_APP_ID=your_app_id
META_APP_SECRET=your_app_secret
META_ACCESS_TOKEN=your_long_lived_token
META_AD_ACCOUNT_ID=act_123456789

# Google Ads
GOOGLE_ADS_DEVELOPER_TOKEN=your_dev_token
GOOGLE_ADS_CLIENT_ID=your_client_id
GOOGLE_ADS_CLIENT_SECRET=your_client_secret
GOOGLE_ADS_REFRESH_TOKEN=your_refresh_token
GOOGLE_ADS_CUSTOMER_ID=123-456-7890

# WooCommerce
WC_STORE_URL=https://yourstore.com
WC_CONSUMER_KEY=ck_xxx
WC_CONSUMER_SECRET=cs_xxx

# App
DATABASE_URL=postgresql://user:pass@localhost/ad_dashboard
REDIS_URL=redis://localhost:6379
ALERT_EMAIL=hello@tradestackdev.com
```

---

## Dashboard Sections

### 1. Overview
- Total spend, revenue, ROAS, and orders for selected period
- Trend lines vs. previous period
- Platform breakdown (Meta vs. Google)

### 2. Campaign Performance
- Per-campaign: spend, clicks, impressions, CTR, CPC, revenue, ROAS
- Sortable, filterable table
- Highlight winners and losers automatically

### 3. ROAS Analysis
- True ROAS = WooCommerce revenue attributed to campaign / ad spend
- Compares platform-reported ROAS vs. actual
- Shows discrepancy % (usually 20-40% over-reporting by platforms)

### 4. Cohort Analysis
- Group customers by acquisition channel and month
- Track repeat purchase rate, LTV, and churn over 12 months
- Identify which ad channels bring the highest-LTV customers

### 5. Spend Alerts
- Set daily/weekly budget thresholds per campaign or account
- Email + Slack notifications when thresholds are hit
- Anomaly detection for unusual spend spikes

---

## Data Sync

Data syncs automatically every hour via Celery Beat:

```python
# app/tasks/sync.py
@celery.task
def sync_meta_ads(date_range='last_7d'):
    client = MetaAdsClient()
    campaigns = client.get_campaigns(date_range)
    for campaign in campaigns:
        upsert_campaign_stats(campaign)

@celery.task
def sync_woocommerce_orders(since=None):
    wc = WooCommerceClient()
    orders = wc.get_orders(since=since or yesterday())
    for order in orders:
        upsert_order_with_attribution(order)
```

Manual sync via API:

```bash
curl -X POST http://localhost:8000/api/sync/meta
curl -X POST http://localhost:8000/api/sync/google
curl -X POST http://localhost:8000/api/sync/woocommerce
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/overview` | Summary stats for date range |
| `GET` | `/api/campaigns` | Campaign performance list |
| `GET` | `/api/roas` | True vs platform ROAS comparison |
| `GET` | `/api/cohorts` | Cohort analysis data |
| `GET` | `/api/alerts` | Active spend alerts |
| `POST` | `/api/alerts` | Create spend alert |
| `GET` | `/api/export/csv` | Export any report to CSV |
| `POST` | `/api/sync/{platform}` | Trigger manual data sync |

---

## Requirements

- Python 3.11+
- Node.js 18+
- PostgreSQL 15+
- Redis 7+
- Meta Business account with Ads API access
- Google Ads account with API access

---

## License

MIT © Adam Johnson
