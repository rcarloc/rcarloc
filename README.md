# rcarloc — Public JSON APIs, Zero-Login Explorers & Delta Monitors

Free browser-based CSV/JSON explorers, Python CLIs, n8n Slack templates, and scheduled pay-per-event Apify Actors built on official public JSON feeds.

**[Browse All Tools & API Guides → rcarloc.github.io](https://rcarloc.github.io/)** · **[Daily AI Startup Salaries Dataset (3,513 jobs, 2,324 salaries) →](https://rcarloc.github.io/ai-startup-salaries-live/)**

## Free Browser Explorers & Apify Actors

| Tool | Free Browser Explorer | Apify Actor (Pay-Per-Event) | n8n Slack Workflow |
|---|---|---|---|
| **Ashby Jobs & Salaries** (`api.ashbyhq.com`) | [Open Explorer](https://rcarloc.github.io/ashby-jobs-delta-scraper/) | [`ashby-jobs-delta-scraper`](https://apify.com/accommodating_fuel/ashby-jobs-delta-scraper) (`$0.40/1K`) | [JSON Template](https://github.com/rcarloc/ashby-jobs-delta-scraper/blob/main/n8n/ashby-high-salary-jobs-slack-alert.json) |
| **Multi-ATS Jobs** (Greenhouse, Ashby, Lever, SmartRecruiters, Workable, Recruitee) | [Open Explorer](https://rcarloc.github.io/ats-jobs-delta-scraper/) | [`ats-jobs-delta-scraper`](https://apify.com/accommodating_fuel/ats-jobs-delta-scraper) (`$1.50/1K`) | [JSON Template](https://github.com/rcarloc/ats-jobs-delta-scraper/blob/main/n8n/ats-new-jobs-slack-alert.json) |
| **Shopify Price & Stock** (`/products.json`) | [Open Explorer](https://rcarloc.github.io/shopify-price-stock-delta-monitor/) | [`shopify-price-stock-delta-monitor`](https://apify.com/accommodating_fuel/shopify-price-stock-delta-monitor) (`$0.50/1K`) | [JSON Template](https://github.com/rcarloc/shopify-price-stock-delta-monitor/blob/main/n8n/shopify-price-drop-slack-alert.json) |
| **iOS App Store Reviews** (iTunes RSS JSON) | [Open Explorer](https://rcarloc.github.io/appstore-reviews-delta-monitor/) | [`appstore-reviews-delta-monitor`](https://apify.com/accommodating_fuel/appstore-reviews-delta-monitor) (`$0.50/1K`) | [JSON Template](https://github.com/rcarloc/appstore-reviews-delta-monitor/blob/main/n8n/appstore-low-rating-slack-alert.json) |
| **HistDiff Wayback Ledger** | [Open Ledger](https://rcarloc.github.io/histdiff-ledger-v02/) | [`histdiff`](https://apify.com/accommodating_fuel/histdiff) (`$0.005/diff`) | [Repo](https://github.com/rcarloc/histdiff-ledger-v02) |
| **EU GPSR Label Generator** | [Open Tool](https://rcarloc.github.io/gpsr-label-generator/) | — | [Repo](https://github.com/rcarloc/gpsr-label-generator) |

## Technical API Reference Guides

- [Ashby Posting API Guide (`includeCompensation=true`)](https://rcarloc.github.io/guides/ashby-posting-api-salary-guide.html)
- [Shopify `/products.json` & Collections Pagination Guide](https://rcarloc.github.io/guides/shopify-products-json-api-guide.html)
- [Apple iTunes RSS Customer Reviews API Guide](https://rcarloc.github.io/guides/apple-itunes-rss-reviews-api-guide.html)
- [6 Public ATS JSON APIs Compared](https://rcarloc.github.io/guides/public-ats-json-apis-guide.html)
