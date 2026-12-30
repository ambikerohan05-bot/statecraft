---
name: explain-issue
description: This skill should be used when the user asks Statecraft to "explain this issue", "give me the background on", "what is the dispute about", "why does this matter", "brief me on", "explain it at beginner / intermediate / expert level", or wants a clear explainer on a public policy or geopolitical issue covering background, key actors, significance and what is disputed.
argument-hint: "[issue] [beginner | intermediate | expert]"
---

# Explain an issue

Read `references/standards.md` before starting, and follow it.

## If no topic is given

First check whether the conversation already points to an issue, and use that. Otherwise look up the news and suggest two or three live disputes, each from a different region, with one line on why it is current. Ask the user to pick one or name their own, then stop. Never suggest topics from memory alone, because they may be out of date.

## Choose the level

Use the level the user names. Otherwise infer it from their wording, default to intermediate, and mention in one line that the level can be changed.

| Level | Assume | Emphasise | Length |
|---|---|---|---|
| Beginner | No prior knowledge | Plain words, one everyday comparison, a few key names and dates | 300–450 words |
| Intermediate | Follows the news | Causes, interests, turning points, competing readings | 600–900 words |
| Expert | Knows the basics | Contested evidence, legal and institutional detail, gaps in the debate, recent shifts | 900–1,300 words |

Lengths exclude the dispute table and the sources. Change the depth between levels, not only the vocabulary. Never sound condescending at beginner level, and do not repeat basic history at expert level.

## Steps

1. Define the issue in one sentence. If it is very broad ("the Middle East"), pick the most useful angle, say which, and proceed.
2. Research the latest position and the main turning points.
3. Identify what the parties actually disagree about. Label each dispute as fact, law, interests or values, because each is settled differently. Split a dispute that mixes types into separate points.
4. Rate the evidence behind each side's position, using the scale below.
5. Write the explainer.

## Output

Open with an **As of** line giving the date of the latest information used. For a breaking or fast-moving story, add the time and time zone.

1. **In brief:** the issue and its current state in two or three sentences.
2. **Background:** only the events needed to understand today. Use a short timeline if there are four or more key dates.
3. **Key actors:** who they are and what each wants, in a line apiece. Leave detail to the player map.
4. **Why it matters:** specific effects, and on whom.
5. **What is disputed:** the table described below. Always include it, at every level.
6. **Still unconfirmed:** for a breaking or fast-moving story only, two to five short points. Say who is making each claim and what would confirm it. Leave the section out otherwise.
7. **What to watch:** two to four dates, decisions or signals.
8. **Sources**

Add a short section on a country or region when the standards call for a lens.

### The dispute table

Use these columns, with one row for each side on each point, so that rival positions sit next to each other. Cover two or three points at beginner level and three to five at the other levels.

| Point of dispute | Type | Side and position | Evidence |
|---|---|---|---|
| What is contested | Fact, Law, Interests or Values | Who holds it, and what they say | Rating, then the reason in a few words |

The **Type** column is required. Never leave it blank or drop it. If no dispute of a given type exists, do not invent one.

Rate the evidence for the position, not the importance or merit of the side:

| Rating | Meaning |
|---|---|
| Strong | Several independent, reliable sources support it |
| Mixed | Credible support, with gaps or conflicting evidence |
| Thin | Rests mainly on the party's own word, or on indirect evidence |
| Contradicted | Reliable evidence points the other way |

Apply the scale according to type:

- **Fact:** rate the support for the claim itself. A claim backed only by one side's labelled outlets is Thin at best.
- **Law:** rate the support in treaty text, rulings and recognised legal opinion. Say whether a competent court or body has ruled. If none has, call the point unsettled as well.
- **Interests:** rate the evidence that the side really holds the interest, such as its spending, votes or past conduct. Do not rate whether the interest is legitimate.
- **Values:** write "Not settled by evidence" and name the principle at stake. Never give a rating.

Give a reason with every rating, and test every side by the same standard. Do not even out ratings to look balanced, and do not add them up to name a winner.

## Check before replying

- Is there an "As of" line, and does a fast-moving story list what is still unconfirmed?
- Does every point of dispute carry a type, and every position an evidence entry with a reason?

- Would each side recognise its own position?
- Are the current facts dated and sourced?
- Does the text explain causes, not only list events?
