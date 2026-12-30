# Likelihood dial

A speedometer-style picture of one judgement. The dial runs from 0% to 100%. The shaded band is the judgement, and the needle marks the middle of that band.

## When to draw it

- Draw one dial, for the most likely path in the bottom line. Use the text meter for everything else.
- Draw it only where the session can show an SVG, such as an inline visual or a web page. Otherwise use the text meter alone, and do not mention that the dial is missing. Never paste SVG code into the reply.
- Always write the term, range and confidence in the text as well. The dial never replaces them.

## How to draw it

Copy the template. Replace TERM, RANGE, ARC and NEEDLE with the values from one row, and LEVEL with High, Moderate or Low. Change nothing else. Keep the single colour: red and green would suggest that an outcome is bad or good, and the dial shows only how probable it is.

| TERM | RANGE | ARC | NEEDLE |
|---|---|---|---|
| Remote chance | above 0 to about 5% | `M40.0 150.0 A120 120 0 0 1 41.5 131.2` | `64.3 142.5` |
| Highly unlikely | about 10–20% | `M45.9 112.9 A120 120 0 0 1 62.9 79.5` | `74.5 106.4` |
| Unlikely | about 25–35% | `M75.1 65.1 A120 120 0 0 1 105.5 43.1` | `103.6 72.3` |
| Realistic possibility | about 40% to under 50% | `M122.9 35.9 A120 120 0 0 1 160.0 30.0` | `145.0 55.2` |
| Likely | about 55–75% | `M178.8 31.5 A120 120 0 0 1 244.9 65.1` | `203.6 64.5` |
| Highly likely | about 80–90% | `M257.1 79.5 A120 120 0 0 1 274.1 112.9` | `245.5 106.4` |
| Almost certain | about 95% to under 100% | `M278.5 131.2 A120 120 0 0 1 280.0 150.0` | `255.7 142.5` |
| Evenly balanced | about 50% | leave out the ARC path | `160.0 54.0` |

```svg
<svg viewBox="0 0 320 222" width="100%" style="max-width:360px" xmlns="http://www.w3.org/2000/svg" role="img" font-family="sans-serif" fill="currentColor" text-anchor="middle">
  <title>TERM, RANGE. Confidence: LEVEL.</title>
  <g fill="none" stroke="currentColor" stroke-opacity="0.18" stroke-width="26">
    <path d="M40.0 150.0 A120 120 0 0 1 41.5 131.2"/>
    <path d="M45.9 112.9 A120 120 0 0 1 62.9 79.5"/>
    <path d="M75.1 65.1 A120 120 0 0 1 105.5 43.1"/>
    <path d="M122.9 35.9 A120 120 0 0 1 160.0 30.0"/>
    <path d="M178.8 31.5 A120 120 0 0 1 244.9 65.1"/>
    <path d="M257.1 79.5 A120 120 0 0 1 274.1 112.9"/>
    <path d="M278.5 131.2 A120 120 0 0 1 280.0 150.0"/>
  </g>
  <path d="ARC" fill="none" stroke="#378ADD" stroke-width="26"/>
  <path d="M160 150 LNEEDLE" stroke="currentColor" stroke-width="3" stroke-linecap="round"/>
  <circle cx="160" cy="150" r="6"/>
  <text x="40" y="168" font-size="12">0%</text>
  <text x="160" y="12" font-size="12">50%</text>
  <text x="280" y="168" font-size="12">100%</text>
  <text x="160" y="186" font-size="17" font-weight="500">TERM</text>
  <text x="160" y="204" font-size="13">RANGE</text>
  <text x="160" y="220" font-size="12">Confidence: LEVEL</text>
</svg>
```

Under the dial, write: "The needle marks the middle of the range. It is a judgement, not a measurement."
