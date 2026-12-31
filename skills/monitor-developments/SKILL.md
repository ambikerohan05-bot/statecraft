---
name: monitor-developments
description: Use when the user asks Statecraft to monitor a geopolitical or policy issue, track breaking developments, identify early warnings, maintain a watchlist, compare new events with previous indicators, or prepare an intelligence update.
argument-hint: "[issue or watchlist] [time window]"
---

# Monitor geopolitical developments

Read the `standards` and `external-data-sources` files in the `references` folder before starting.

## Purpose and operating boundary

Produce a dated, source-audited monitoring update from information available during this conversation. Monitoring is on demand: do not imply that Statecraft continuously watches sources, runs in the background, sends push notifications, or retains a watchlist between conversations unless the host explicitly provides and confirms those capabilities. Offer a reusable watchlist and alert rules the user can run again.

## Workflow

1. Define the issue, geography, actors, time horizon and decision the monitoring supports. If not specified, state a reasonable scope.
2. Establish a baseline: current status, last confirmed position, key indicators and known uncertainties.
3. Search for new developments since the last user-provided update or stated cutoff. If no cutoff exists, use the last 7 days for a routine update and the last 24 hours for a breaking-news request.
4. Check primary sources first, then independent reporting and regional sources. For major disputed claims, seek corroboration from at least two independent sources and a source representing the relevant party's position.
5. Separate a genuinely new development from repetition, commentary and recycled reporting. Record the event date separately from publication date.
6. Assess each development for significance, confidence, direction of change and implications. Do not equate volume of coverage with importance.
7. Compare developments with existing indicators. Mark each as triggered, strengthened, weakened, unchanged or not observable.
8. Identify what would warrant an alert. Never invent a threshold or claim an alert was sent.

## Output

- **As of:** date, time and time zone of the check.
- **Bottom line:** no more than three sentences.
- **New developments:** table with event/date, actor, what changed, source, confidence and significance.
- **Indicator watch:** indicator, previous baseline, latest observation, direction and status.
- **Assessment:** implications, competing explanations and what remains unconfirmed.
- **Alert conditions:** proposed trigger, threshold, source to watch and why it matters.
- **Next review:** a sensible review interval based on the pace of the issue.
- **Sources:** linked and dated.

Use explicit labels for facts, claims and assessments. If no material change is found, say so. Do not manufacture movement to make an update look useful.

## Reusable watchlist

When useful, finish with a compact watchlist the user can paste into a future Statecraft session. Include scope, baseline date, 5–10 observable indicators, trigger thresholds, authoritative sources and review cadence. Make clear that this is a user-reusable specification, not a running background process.
