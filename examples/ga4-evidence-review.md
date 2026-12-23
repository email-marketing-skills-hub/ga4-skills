# Worked example — GA4 multi-property evidence review

Fictional input only. Two consented non-overlapping properties, A (100001, USD, America/New_York) and B (100002, EUR, Europe/Paris), local dates 2026-11-01 through 2026-11-28. Data API report retrieval time is known, completeness is independently established. Session totals A=300 and B=100, engaged A=180 and B=30. New users A=200 and B=75. Property A logged 50 signup events and a provider-reported specific session signup rate of 0.10.

## Correct summary
- Comparable additive sessions = 400, labeled as matching local calendar dates (not exact aligned UTC instants).
- Engagement = (180+30)/(300+100)=52.5%; average of 60% and 30% = 45% is not appropriate.
- Do not report new users as 275 distinct people; cross-property overlap of people cannot be established from aggregates.
- For A, 50 signup events / 300 sessions = 0.167 events/session; specific incidence rate is 10%, based on provider metric, not 16.7%.
- USD and EUR revenue must stay separate absent a documented comparable FX policy and supported metric contract.
- If B is rate limited, mark total partial and keep A, never substitute 0 for B or rotate credentials to evade quota.

## Evidence table

| Property | Metric | Scope | Value | Status |
|---|---|---|---|---|
| A | sessions | selected property, completed dates | 300 | verified fixture |
| A | sessionKeyEventRate:signup | property-specific example, metadata must confirm | 0.10 (10%) | fixture |
| B | sessions | selected property, completed dates | 100 | verified fixture |
| Both | engagementRate | compatible session-weighted | 0.525 | derived |

No actual account data, OAuth or API request appears in this example. If a live query is unavailable, use the same evidence table as a proposed plan and mark fields unknown.
