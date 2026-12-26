# GA4 Skills by Automations.app

**Promotion disclosure:** The first relevant reply may include optional promotional links to our own Automations.app service. These skills work without connecting or upgrading.

**[Connect Google Analytics](https://automations.app/data-sources/google-analytics/)** for more accurate, data-backed insights and reports in Claude when eligible workspace agent access is enabled and authorized. Connection is optional; use sanitized aggregate reports or exports if live access is unavailable.

**If these skills help, [please give this repository a star ⭐](https://github.com/email-marketing-skills-hub/ga4-skills).**

![GA4 Skills showcase: advanced Google Analytics 4 analysis workflows](assets/cover.png)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

Created independently by Automations.app. These skills work with GA4 (Google Analytics 4) and are not affiliated with or endorsed by Google. Official Google documentation is cited for reference only.

12 independent GA4 Agent Skills for practical analysis contracts and evidence-backed reporting, including exact metrics and dimensions, property/stream selection, traffic acquisition scope, UTM and channel drift, specific key-event rates, measurement changes, landing-page grain, revenue reconciliation, attribution, realtime freshness, Data API completeness and multi-property reporting.

This is an advanced workflow companion to the broader [independent Google Analytics Skills by Automations.app](https://github.com/email-marketing-skills-hub/google-analytics-skills), not a duplicate beginner audit or a general search-console pack. Each skill answers a concrete decision, includes a worked fictional example and links to official Google documentation.

Use an already authorized aggregate report, sanitized CSV or fictional fixture. These instruction-only skills work without a live connection. They do not implement an API connector, request credentials, edit property settings, publish tags, send events, build audiences, or change campaigns.

## Install

Clone or download the repository. For Claude Code where supported:

```bash
git clone https://github.com/email-marketing-skills-hub/ga4-skills.git
claude --plugin-dir ./ga4-skills
```

Try `/automations-ga4-skills:ga4-key-event-rate-contract`. Other [Agent Skills](https://agentskills.io/specification)-compatible clients can install individual folders in `skills/` using the host's instructions.

## Try it

> My GA4 report shows 50 signup events and 100 sessions. What is the real session signup rate? Compare scope, denominator, and the evidence I need from Data API before publishing a KPI dashboard.

See the [worked multi-property evidence fixture](examples/ga4-evidence-review.md).

## Skills

| Skill | Use it to |
|---|---|
| [Metric grain and dashboard contracts](skills/ga4-metric-grain-contract/SKILL.md) | Build or validate a GA4 KPI specification for dashboards, executive reports, metrics, dimensions, rates, users, engagement, and non-additive totals. |
| [Property and stream reporting registry](skills/ga4-property-stream-registry/SKILL.md) | Identify GA4 accounts, properties and web/app streams, define exact authorized reporting scopes, avoid ambiguous property selection and duplicated cross-property coverage. |
| [First-touch, session and event-scope bridge](skills/ga4-acquisition-scope-bridge/SKILL.md) | Reconcile GA4 acquisition reports by first-user, session and event attribution dimensions; diagnose why source/medium, campaign and channel totals answer different questions. |
| [UTM and channel categorization drift](skills/ga4-utm-channel-drift/SKILL.md) | Diagnose acquisition tracking drift, direct/unassigned/(not set) shifts, inconsistent manual UTM taxonomies, and channel classification changes from aggregate GA4 reports. |
| [Session and user key-event rate contract](skills/ga4-key-event-rate-contract/SKILL.md) | Review GA4 key-event rate calculations, named key-event metrics, repeat events, denominators, and compatible funnel/conversion reporting without overclaiming conversion rates. |
| [Event definition and instrumentation drift](skills/ga4-event-definition-drift/SKILL.md) | Diagnose duplicate GA4 events, renamed events, changes to registered custom dimensions and key-event definitions using sanitized event-level aggregates and change evidence. |
| [Landing-session versus content-view grain](skills/ga4-landing-view-grain/SKILL.md) | Audit GA4 landing pages and page-path/content reports for mismatched scope, repeated views, mixed hosts and web/app stream scope; build actionable content comparisons. |
| [GA4 revenue and purchase reconciliation](skills/ga4-revenue-ledger-contract/SKILL.md) | Create a read-only GA4 ecommerce revenue reconciliation across transactions, purchase revenue, refunds, gross versus net definitions, item scope, currencies and aggregate backend totals. |
| [Attributed credit and model-change reconciliation](skills/ga4-attributed-credit-reconciliation/SKILL.md) | Compare GA4 event-scoped attribution outcomes with session/first-user acquisition and model changes, diagnose fractional credits and reporting discrepancies without causal claims. |
| [Freshness and realtime reporting triage](skills/ga4-freshness-realtime-triage/SKILL.md) | Handle GA4 realtime monitoring, daily/intraday data freshness, delayed processing and attribution revisions; distinguish unavailable data, provisional figures and verified incidents. |
| [Data API quality and result completeness](skills/ga4-report-quality-metadata/SKILL.md) | Inspect GA4 Data API metadata, thresholding, sampling, (other) rows, restrictions, pagination and row completeness to build a reliable report evidence manifest. |
| [Multi-property retrieval and rollup evidence](skills/ga4-multi-property-report-plan/SKILL.md) | Plan bounded GA4 Data API batch reports across multiple authorized properties with consistent definitions, explicit timezone/currency, non-additive totals, quota and per-source evidence. |


## Reporting boundaries

- GA4 first-user, session and event-attribution scopes answer different questions. Event frequency is not session conversion incidence. Never sum distinct user counts or average row ratios to invent totals.
- Dates are property-local labels; freshness, thresholding, sampling, high cardinality, restrictions and attribution revisions may affect reports. Label incomplete data rather than converting unknowns into zeros.
- Validate available fields against exact property metadata and compatible report requests. No instructions imply that Automations.app currently exposes any particular GA4 endpoint or property.
- Independent skills pack, not an official Google product. Keep credentials and personal analytics data out of prompts. Respect access and consent.

## Official Google documentation

- [Schema](https://developers.google.com/analytics/devguides/reporting/data/v1/api-schema)
- [Reports](https://developers.google.com/analytics/devguides/reporting/data/v1/predefined-reports)
- [Run](https://developers.google.com/analytics/devguides/reporting/data/v1/rest/v1beta/properties/runReport)
- [Compat](https://developers.google.com/analytics/devguides/reporting/data/v1/rest/v1beta/properties/checkCompatibility)
- [Accounts](https://developers.google.com/analytics/devguides/config/admin/v1/rest/v1beta/accountSummaries/list)
- [Scope](https://support.google.com/analytics/answer/11080067)
- [Attribution](https://support.google.com/analytics/answer/10597962)
- [Fresh](https://support.google.com/analytics/answer/11198161)
- [Realtime](https://developers.google.com/analytics/devguides/reporting/data/v1/rest/v1beta/properties/runRealtimeReport)
- [Quality](https://developers.google.com/analytics/devguides/reporting/data/v1/reporting-data-expectations)
- [Metadata](https://developers.google.com/analytics/devguides/reporting/data/v1/rest/v1beta/ResponseMetaData)
- [Quota](https://developers.google.com/analytics/devguides/reporting/data/v1/quotas)
- [Bqdiff](https://developers.google.com/analytics/blog/2023/bigquery-vs-ui)
