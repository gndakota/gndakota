# Hi, I'm Ndakota

I work in **CRM marketing and analytics**, from audience segmentation to A/B testing. I use **SQL and Python** to trace events from APIs to reports and check for missing or duplicate records.

### [Stellar Payment Analytics](https://github.com/gndakota/stellar-payment-analytics) &nbsp; [![Stellar Payment Analytics CI](https://github.com/gndakota/stellar-payment-analytics/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/gndakota/stellar-payment-analytics/actions/workflows/ci.yml)

<a href="https://github.com/gndakota/stellar-payment-analytics/blob/main/docs/dashboard.png"><img align="right" width="27%" src="https://raw.githubusercontent.com/gndakota/stellar-payment-analytics/v0.1.0/docs/dashboard.png" alt="Stellar demo showing incoming and outgoing XLM and the asset mix"></a>

My read-only dashboard tracks payments for public Stellar accounts. It separates assets by code and issuer and filters out duplicate operations across Horizon API pages.

[Dashboard preview](https://github.com/gndakota/stellar-payment-analytics/blob/main/docs/dashboard.png) · [Run offline with sample data](https://github.com/gndakota/stellar-payment-analytics#run-the-offline-demo) · [Release v0.1.0](https://github.com/gndakota/stellar-payment-analytics/releases/tag/v0.1.0)

<br clear="right">

### [Data Quality Toolkit](https://github.com/gndakota/data-quality-toolkit) &nbsp; [![Data Quality Toolkit tests](https://github.com/gndakota/data-quality-toolkit/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/gndakota/data-quality-toolkit/actions/workflows/tests.yml)

<a href="https://github.com/gndakota/gndakota/blob/main/previews/payment-comparison.svg"><img align="right" width="27%" src="previews/payment-comparison.svg" alt="Synthetic payment comparison showing a status change, a missing ID and a repeated ID"></a>

`dqtool` checks CRM contact lists and compares payment exports by ID. In the demo, both CSVs have three distinct IDs, yet the report omits payment `003` and lists `004` twice.

[Compare the rows](https://github.com/gndakota/gndakota/blob/main/previews/payment-comparison.svg) · [Demo reports (ZIP)](https://github.com/gndakota/data-quality-toolkit/releases/download/v0.1.0/dqtool-demo-0.1.0.zip) · [Run locally](https://github.com/gndakota/data-quality-toolkit#try-the-two-examples) · [Release v0.1.0](https://github.com/gndakota/data-quality-toolkit/releases/tag/v0.1.0)

<br clear="right">

### [Event Reliability Monitor](https://github.com/gndakota/event-reliability-monitor) &nbsp; [![Event Reliability Monitor CI](https://github.com/gndakota/event-reliability-monitor/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/gndakota/event-reliability-monitor/actions/workflows/ci.yml)

<a href="https://github.com/gndakota/event-reliability-monitor/blob/main/docs/overview.png"><img align="right" width="27%" src="https://raw.githubusercontent.com/gndakota/event-reliability-monitor/v0.1.0/docs/overview.png" alt="Webhook delivery dashboard with latency, failures and retry history"></a>

I built a FastAPI and React dashboard to trace webhook deliveries. The local demo uses synthetic events to show how duplicate deliveries, delays and retries affect the event log.

[Dashboard preview](https://github.com/gndakota/event-reliability-monitor/blob/main/docs/overview.png) · [Run the demo](https://github.com/gndakota/event-reliability-monitor#run-the-demo) · [Release v0.1.0](https://github.com/gndakota/event-reliability-monitor/releases/tag/v0.1.0)

<br clear="right">

I’d like to help **Stellar** projects reproduce pagination bugs and test whether CSV and JSON exports match the payments returned by Horizon.
