# Statecraft

A policy and geopolitics analysis desk for research analysts, international relations professionals and geopolitical enthusiasts anywhere in the world. Understand. Decide. Defend.

## What it does

| Skill | Use it to | Try saying |
|---|---|---|
| Explain an issue | Get the background, key actors, significance and disputes at three levels | "Statecraft, explain the Nile dam dispute at beginner level" |
| Map the players | See interests, leverage, limits and red lines | "Map the players in the Red Sea shipping crisis" |
| Weigh the options | Compare choices on cost, feasibility, risk, and who gains or loses | "What are Japan's options if Hormuz closes?" |
| Build scenarios | Get best, worst and most likely cases, with signs to watch | "Build 12-month scenarios for Taiwan" |
| Write a policy memo | Produce a one- or two-page brief for a named decision-maker | "Turn this into a one-page memo for the trade minister" |
| Challenge my argument | Find weak assumptions and hear the strongest opposing case | "Red team this op-ed" |
| Run a simulation | Play a short crisis exercise, then get a debrief | "Run a three-round crisis; I'll be the foreign minister" |

The skills build on one another. A full run goes: explain, map, options, scenarios, memo, challenge.

## How it works

- **It asks first.** Most skills begin with three short multiple-choice questions, on focus, level and time frame. "Just go ahead" skips them.
- **It works step by step.** After each step, choose the next step, go deeper, or write what you need in your own words. Beginners can pick "Help me choose". Type "finish it" to get the rest at once.
- **It offers a PDF.** Ask for a visual report of the work so far after any step, where Claude can create files.
- Global by default, with no home country assumed. Name any country, region or organisation to see the issue from there: "from Brazil's point of view", "for ASEAN", "for the African Union".
- English only.
- Facts, claims, assessments and opinions are kept apart.
- Likelihood and confidence are stated separately, and every likelihood term carries its percentage range.
- News sources are checked against a dated reliability register. State media is labelled and used only for what that side says, and known fake networks are never cited as evidence.
- Rival positions are presented fairly and tested by the same standard.
- Explainers label each dispute as fact, law, interests or values, and show how strong the evidence is for each side.
- Explainers carry an "as of" date, and list what is still unconfirmed when a story is moving fast.
- No topic in mind? Ask Statecraft to explain an issue and it will suggest two or three current disputes.

## Reading the likelihoods

| Meter | Term | Range |
|---|---|---|
| ●○○○○○○ | Remote chance | above 0 to about 5% |
| ○●○○○○○ | Highly unlikely | about 10–20% |
| ○○●○○○○ | Unlikely | about 25–35% |
| ○○○●○○○ | Realistic possibility | about 40% to under 50% |
| ○○○○●○○ | Likely | about 55–75% |
| ○○○○○●○ | Highly likely | about 80–90% |
| ○○○○○○● | Almost certain | about 95% to under 100% |

The terms and ranges follow the UK's PHIA Probability Yardstick, published on GOV.UK in "Explaining uncertainty in UK intelligence assessment". They are judgements, not calculations. Where Claude can show pictures, scenarios also carry a speedometer-style dial for the most likely path.

## Good to know

- Web search should be switched on, because the skills check current facts.
- Its judgements support an analyst's thinking and do not replace it. Check key facts before publishing.
- It stays at the level of policy and strategy, and gives no operational military help.

## Source register

The register is the `source-reliability` file in the `references` folder of each skill. It is not complete, and ratings change. To suggest a correction, open an issue and include public evidence.

## Privacy

Statecraft contains written instructions only. It has no connectors, runs no code of its own and sends nothing to its author. Your conversations are handled by Claude under your own account.

## Licence

MIT License with the Commons Clause, from version 1.4.0. You may use, copy and change Statecraft for free. You may not sell it, or sell a product or service whose value comes entirely or substantially from it. The full terms in [LICENSE](LICENSE) are the ones that apply. Versions before 1.4.0 remain under the MIT License alone.


## Intelligence capabilities (v1.3.0)

Statecraft now includes three additional workflows alongside its original seven skills:

| New skill | Purpose | Example |
|---|---|---|
| Monitor developments | On-demand news and indicator tracking, baseline comparisons, early-warning signposts and proposed alert rules | "Monitor developments around the Red Sea over the last week" |
| Country intelligence | Structured country profiles and evidence-led refreshes | "Prepare a country intelligence profile of Indonesia" |
| Intelligence dashboard | Dated dashboard snapshots of indicators, risks, actors, events and scenarios | "Build an intelligence dashboard for the Indo-Pacific" |

### Four integrated enhancements

1. **Live intelligence monitoring:** Statecraft can check recent developments on demand, compare them with a baseline and propose alert thresholds. It does not itself run a background monitoring service or send automatic notifications. Persistent monitoring requires a separately configured and tested host automation or external service.
2. **Country intelligence profiles:** Profiles cover political institutions, economy, security at policy level, foreign policy, energy and food, technology, demographics, domestic fault lines, national interests and vulnerabilities. Each is a dated snapshot, not a continuously maintained database.
3. **Visual intelligence dashboard:** Generate a dated dashboard snapshot with key indicators, risk assessments, actor positions, event timelines, scenario outlook and data-quality notes. It is not a persistent live display unless separately hosted and connected.
4. **External data sources and integrations:** The source guide prioritises UN, World Bank, IMF, WTO, IEA/EIA, UN Comtrade, ReliefWeb, UNHCR, ACLED, UCDP, official sanctions lists, election bodies and reputable news sources. Public API references do not imply credentials or an active integration. Connectors must be available, authorised, configured and tested.

All monitoring and dashboard outputs state their data cutoff. Statistics carry a source and reference period. Facts, claims and assessments remain distinct.
