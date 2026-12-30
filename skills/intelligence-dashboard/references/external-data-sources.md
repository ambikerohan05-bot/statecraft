# External data sources and integration guide

Last reviewed: 30 December 2026. Verify endpoints, access conditions and dataset vintages before use.

Statecraft is a skills-and-instructions plugin. This guide identifies external sources that can be consulted through available web search or host-provided connectors. It does not itself create API credentials, execute background jobs, subscribe to feeds or establish authenticated integrations. Use a connector only when the host explicitly exposes it and the user has authorised access.

## Source selection

Prefer the primary source for the specific fact being checked. Use independent reporting to contextualise or challenge official claims. Record the dataset's reference period, publication date and access date.

| Domain | Preferred sources | Use |
|---|---|---|
| Diplomacy and international law | UN documents and Security Council, UN treaty collection, ICJ, ICC, regional organisations | Resolutions, treaty status, legal proceedings and official positions |
| Macroeconomy | IMF Data, World Bank Data/API, OECD Data, national statistical offices and central banks | GDP, inflation, debt, balance of payments, trade and development indicators |
| Trade | WTO statistics, UN Comtrade, national customs/statistical agencies | Trade flows, restrictions, dependencies and commodity exposure |
| Energy | IEA, US EIA, OPEC publications, national energy ministries and regulators | Production, consumption, stocks, flows and energy security |
| Food and agriculture | FAOSTAT, FAO GIEWS, WFP, national agriculture ministries | Production, prices, food insecurity and supply risks |
| Humanitarian and displacement | UN OCHA ReliefWeb, UNHCR, IOM, WHO | Displacement, humanitarian access, health emergencies and needs |
| Conflict and political violence | ACLED (subject to its terms/access), UCDP, UN reporting, reputable local monitors | Event trends and conflict context; understand coverage and coding limitations |
| Sanctions and export controls | UN sanctions lists, official EU sanctions map, US OFAC, UK sanctions list and national authorities | Designations, legal scope, effective dates and compliance changes |
| Elections and governance | National election commissions, International IDEA, IPU, V-Dem and World Bank governance datasets | Election results, institutional structures and governance indicators |
| News and event discovery | Reuters, AP, AFP, BBC, regional outlets, GDELT as a discovery aid | Identify developments; corroborate material claims with primary evidence |

## API and machine-readable data

Where direct access is available, use documented public endpoints and respect rate limits and terms:

- World Bank Indicators API: `https://api.worldbank.org/v2/`
- IMF Data: `https://www.imf.org/en/Data`
- UN Comtrade: `https://comtradeapi.un.org/` (access and rate limits may apply)
- US EIA Open Data: `https://www.eia.gov/opendata/` (API key may be required)
- ReliefWeb API: `https://api.reliefweb.int/v1/`
- GDELT DOC API: `https://api.gdeltproject.org/api/v2/doc/doc` (discovery and media monitoring, not ground truth)

Do not imply that these endpoints have been queried unless the current host/tool actually accessed them. Do not invent API results, credentials or integration status. When a source requires registration, a paid subscription or an API key, state that requirement and continue with accessible sources where possible.

## Triangulation protocol

1. Start with the authoritative dataset or primary document.
2. Check the publication date and the period the data describes.
3. Cross-check major claims with an independent source.
4. For contested events, seek accounts from relevant parties and a credible outside source.
5. Check methodology, geographic coverage, revisions and known reporting gaps.
6. Cite the source at the point of use and retain the original URL.
7. Mark unverified, stale or conflicting information explicitly.

## Integration register

For any real connector or API integration, document:

- provider and service;
- data fields and geographic/time coverage;
- authentication and permissions;
- refresh cadence and rate limits;
- data retention and privacy implications;
- known gaps and failure behaviour;
- date last tested.

Never store API keys, passwords or personal credentials in skill files, prompts or public repositories.
