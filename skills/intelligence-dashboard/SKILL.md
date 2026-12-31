---
name: intelligence-dashboard
description: Use when the user asks for a geopolitical intelligence dashboard, situation dashboard, country or regional risk overview, strategic indicators panel, or a concise visual synthesis of monitored developments.
argument-hint: "[country, region or issue] [time horizon]"
---

# Intelligence dashboard

Read the `standards` and `external-data-sources` files in the `references` folder before starting.

## Dashboard contract

Create a dated dashboard snapshot in the response using clear tables, compact status labels and, where supported, simple charts. It is a generated snapshot, not a continuously updating or permanently stored dashboard. Never imply that a chart is connected to a live feed. State the data cutoff and refresh limitations.

## Build

1. Define the geography, issue, time horizon and intended audience.
2. Select 6–12 indicators that actually bear on the question. Avoid decorative metrics.
3. For each indicator, record value/status, unit, reference date, source, direction versus baseline and confidence.
4. Use thresholds only when supported by a published standard or explicitly agreed with the user. Otherwise use qualitative status and explain the basis.
5. Include a mix of political, security, economic, diplomatic, societal and infrastructure indicators as relevant.
6. Distinguish observed data from analyst judgement and scenario likelihood.
7. Highlight the three most consequential changes and the three most important uncertainties.

## Output layout

- **Header:** subject, as-of date/time/time zone, geographic scope and data cutoff.
- **Executive signal:** one-paragraph judgement.
- **Key indicators:** indicator, latest reading, change, status, reference date and source.
- **Risk picture:** risk, likelihood band, impact, confidence and rationale. Do not multiply ordinal ratings or imply mathematical precision.
- **Actor and relationship panel:** pivotal actors, current positions and notable shifts.
- **Event timeline:** material events with dates and source links.
- **Scenario outlook:** best, worst and most likely paths, with signposts when requested or useful.
- **Data quality:** stale, missing, conflicting or non-comparable data.
- **Sources and next refresh:** linked source list and suggested review interval.

Use a chart only when it improves comparison or shows a meaningful time series. Do not plot incompatible series on one axis. If no reliable time series exists, use a table rather than inventing one.
