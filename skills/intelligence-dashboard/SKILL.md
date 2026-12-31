---
name: intelligence-dashboard
description: Use when the user asks for a geopolitical intelligence dashboard, situation dashboard, country or regional risk overview, strategic indicators panel, or a concise visual synthesis of monitored developments.
argument-hint: "[country, region or issue] [time horizon]"
---

# Intelligence dashboard

Read the `standards` and `external-data-sources` files in the `references` folder before starting.

## Dashboard contract

Create a dated dashboard snapshot in the response using clear tables, compact status labels and, where supported, simple charts. It is a generated snapshot, not a continuously updating or permanently stored dashboard. Never imply that a chart is connected to a live feed. State the data cutoff and refresh limitations.

## Questions at the start

Follow the step-by-step method in section 8 of the `standards` file. Carry over the focus, level and time frame from earlier work in the conversation, say so in one line, and ask only what is new. Otherwise ask these one at a time, with "Just go ahead" last each time.

1. **Focus:** what should the dashboard track? Offer three live angles, such as security, the economy or diplomacy.
2. **Level:** how much do you already know? Offer beginner, intermediate and expert in plain words.
3. **Time frame:** which period should changes be measured over? Offer two or three real turning points, each with its event and date.

## Build

1. Define the geography, issue, time horizon and intended audience.
2. Select 6–12 indicators that actually bear on the question. Avoid decorative metrics.
3. For each indicator, record value/status, unit, reference date, source, direction versus baseline and confidence. Look for a reading close to the start date. If the nearest one is from another date, give that date; if there is none, say so instead of guessing a direction.
4. Use thresholds only when supported by a published standard or explicitly agreed with the user. Otherwise use qualitative status and explain the basis.
5. Include a mix of political, security, economic, diplomatic, societal and infrastructure indicators as relevant.
6. Distinguish observed data from analyst judgement and scenario likelihood.
7. Highlight the three most consequential changes and the three most important uncertainties.

## Steps

Give one step per reply. Open each with an **As of** line, close it with its sources, then give the "What next?" choices and wait.

### Step 1: The picture now

- **Header:** subject, as-of date/time/time zone, geographic scope and data cutoff.
- **Executive signal:** one-paragraph judgement.
- **Key indicators:** indicator, latest reading, change, status, confidence, reference date and source. Give each status in words, and say that it is a judgement when no official scale exists.

### Step 2: Risks, actors and events

- **Risk picture:** risk, likelihood band, impact, confidence and rationale. Give one end date for all the likelihoods, and define each risk so that anyone could tell later whether it happened. Do not multiply ordinal ratings or imply mathematical precision.
- **Actor and relationship panel:** pivotal actors, current positions and notable shifts.
- **Event timeline:** material events with dates and source links. Name the body that acted, such as the cabinet or parliament, so that two stages of one process are not confused.

### Step 3: Outlook and data quality

- **Scenario outlook:** best, worst and most likely paths, with signposts when requested or useful. Use the same end date as the risks, and check that the likelihoods agree with them.
- **Changes and unknowns:** the three most consequential changes since the start date and the three most important uncertainties.
- **Data quality:** stale, missing, conflicting or non-comparable data.
- **Sources and next refresh:** linked source list and suggested review interval.

If the user wants the whole dashboard on one page, give all three steps together. "PDF of everything" also does this.

Use a chart only when it improves comparison or shows a meaningful time series. Do not plot incompatible series on one axis. If no reliable time series exists, use a table rather than inventing one.
