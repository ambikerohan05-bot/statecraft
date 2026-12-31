---
name: monitor-developments
description: Use when the user asks Statecraft to monitor a geopolitical or policy issue, track breaking developments, identify early warnings, maintain a watchlist, compare new events with previous indicators, or prepare an intelligence update.
argument-hint: "[issue or watchlist] [time window]"
---

# Monitor geopolitical developments

Read the `standards` and `external-data-sources` files in the `references` folder before starting.

## Purpose and operating boundary

Produce a dated, source-audited monitoring update from information available during this conversation. Monitoring is on demand: do not imply that Statecraft continuously watches sources, runs in the background, sends push notifications, or retains a watchlist between conversations unless the host explicitly provides and confirms those capabilities. Offer a reusable watchlist and alert rules the user can run again.

## Questions at the start

Follow the step-by-step method in section 8 of the `standards` file. Carry over the focus, level and time frame from earlier work in the conversation, say so in one line, and ask only what is new. Otherwise ask these one at a time, with "Just go ahead" last each time.

1. **Focus:** what should be watched most closely? Offer three live strands of the issue.
2. **Level:** how much do you already know? Offer beginner, intermediate and expert in plain words.
3. **Time frame:** what period should the update cover? Offer the last 24 hours, the last 7 days and since a real turning point.

For a breaking-news request, ask nothing: use the last 24 hours, say so, and give step 1 at once.

## Workflow

1. Define the issue, geography, actors, time horizon and decision the monitoring supports. If not specified, state a reasonable scope.
2. Establish a baseline: current status, last confirmed position, key indicators and known uncertainties.
3. Search for new developments since the last user-provided update or stated cutoff. If no cutoff exists, use the last 7 days for a routine update and the last 24 hours for a breaking-news request.
4. Check primary sources first, then independent reporting and regional sources. For major disputed claims, seek corroboration from at least two independent sources and a source representing the relevant party's position.
5. Separate a genuinely new development from repetition, commentary and recycled reporting. Record the event date separately from publication date.
6. Assess each development for significance, confidence, direction of change and implications. Do not equate volume of coverage with importance.
7. Compare developments with existing indicators. Mark each as triggered, strengthened, weakened, unchanged or not observable.
8. Identify what would warrant an alert. Never invent a threshold or claim an alert was sent.

## Steps

Give one step per reply. Open each with an **As of** line, close it with its sources, then give the "What next?" choices and wait.

### Step 1: What is new

- **As of:** date, time and time zone of the check.
- **Bottom line:** no more than three sentences.
- **New developments:** table with event/date, actor, what changed, source, confidence and significance.

### Step 2: What it means

- **Indicator watch:** indicator, previous baseline, latest observation, direction and status.
- **Assessment:** implications, competing explanations and what remains unconfirmed.

### Step 3: What to watch next

- **Alert conditions:** proposed trigger, threshold, source to watch and why it matters.
- **Next review:** a sensible review interval based on the pace of the issue.

Use explicit labels for facts, claims and assessments. If no material change is found, say so. Do not manufacture movement to make an update look useful.

## Reusable watchlist

When useful, finish step 3 with a compact watchlist the user can paste into a future Statecraft session. Include scope, baseline date, 5–10 observable indicators, trigger thresholds, authoritative sources and review cadence. Make clear that this is a user-reusable specification, not a running background process.
