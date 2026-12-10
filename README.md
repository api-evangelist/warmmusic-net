# WARM (World Airplay Radio Monitor)

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

WARM (World Airplay Radio Monitor) provides real‑time radio airplay monitoring across more than 21,000 stations in over 160 countries. Musicians, record labels and managers can track when and how often their songs are played, view detailed reports, and access a free 30‑day trial for up to five songs. The service offers searchable data, geographic insights and historical trends to help industry professionals understand audience reach and optimize promotion strategies.

**Areas:** Music · Radio · Analytics · Monitoring · Media

## WARM (World Airplay Radio Monitor) on APIs.io

Everything profiled for WARM (World Airplay Radio Monitor) is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/warmmusic-net/](https://apis.io/providers/warmmusic-net/)** — or go straight to one of the APIs or properties below.

### APIs (11)

- [WARM (World Airplay Radio Monitor) Agreements API](https://apis.io/apis/warmmusic-net/warmmusic-net-agreements-api/) — Your API agreements: monitoring tokens, expiry per song, renewal.
- [WARM (World Airplay Radio Monitor) Analytics API](https://apis.io/apis/warmmusic-net/warmmusic-net-analytics-api/) — Plays per station for your account, and WARM’s weekly airplay chart.
- [WARM (World Airplay Radio Monitor) Auth API](https://apis.io/apis/warmmusic-net/warmmusic-net-auth-api/) — Exchange your WARM email and password for a bearer token.
- [WARM (World Airplay Radio Monitor) Charts API](https://apis.io/apis/warmmusic-net/warmmusic-net-charts-api/) — WARM’s weekly airplay chart and station ranking.
- [WARM (World Airplay Radio Monitor) Events API](https://apis.io/apis/warmmusic-net/warmmusic-net-events-api/) — The same events as a feed with a cursor, kept 30 days: catch up after downtime, reconcile, or poll instead of webhooks.
- [WARM (World Airplay Radio Monitor) Monitors API](https://apis.io/apis/warmmusic-net/warmmusic-net-monitors-api/) — The songs your account monitors: add, remove, and the state of their history search.
- [WARM (World Airplay Radio Monitor) Plays API](https://apis.io/apis/warmmusic-net/warmmusic-net-plays-api/) — Every detected play of your songs, one row each or grouped.
- [WARM (World Airplay Radio Monitor) Radio Stations API](https://apis.io/apis/warmmusic-net/warmmusic-net-radio-stations-api/) — The stations WARM monitors.
- [WARM (World Airplay Radio Monitor) Reports API](https://apis.io/apis/warmmusic-net/warmmusic-net-reports-api/) — The same plays as a CSV file, directly or through a short-lived download link.
- [WARM (World Airplay Radio Monitor) Songs API](https://apis.io/apis/warmmusic-net/warmmusic-net-songs-api/) — Find a recording in the catalogue, and read or correct a monitored song’s metadata.
- [WARM (World Airplay Radio Monitor) Webhooks API](https://apis.io/apis/warmmusic-net/warmmusic-net-webhooks-api/) — Push each new play of your songs to your server, signed. Register, test, rotate the secret, read the delivery log.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Warmmusic Net Webhooks](https://apis.io/asyncapis/warmmusic-net/warmmusic-net-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [WARM (World Airplay Radio Monitor) Agentic Access](https://apis.io/agentic-access/warmmusic-net/warmmusic-net-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [MonitoredSongDto](https://apis.io/schemas/warmmusic-net/warmmusic-net-monitored-song-dto/)
- [PlaysDto](https://apis.io/schemas/warmmusic-net/warmmusic-net-plays-dto/)
- [PlaysGroupedDto](https://apis.io/schemas/warmmusic-net/warmmusic-net-plays-grouped-dto/)
- [RadioStationDto](https://apis.io/schemas/warmmusic-net/warmmusic-net-radio-station-dto/)
- [RenewedMonitorDto](https://apis.io/schemas/warmmusic-net/warmmusic-net-renewed-monitor-dto/)
- [SongsDto](https://apis.io/schemas/warmmusic-net/warmmusic-net-songs-dto/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Warmmusic Net Context](https://apis.io/jsonld/warmmusic-net/warmmusic-net-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [WARM (World Airplay Radio Monitor) API Rules](https://apis.io/rules/warmmusic-net/warmmusic-net-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [WARM (World Airplay Radio Monitor) Authentication](https://apis.io/security/warmmusic-net/warmmusic-net-authentication/)
- [WARM (World Airplay Radio Monitor) Domain Security](https://apis.io/security/warmmusic-net/warmmusic-net-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [WARM (World Airplay Radio Monitor) Plans Pricing](https://apis.io/plans/warmmusic-net/warmmusic-net-plans-pricing/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://warmmusic.net)
- [Documentation](https://public-api.warmmusic.net/api)
- [API reference](https://public-api.warmmusic.net/api)
- [Pricing](https://warmmusic.net/radio-airplay-api/)
- [Sign up](https://dashboard.warmmusic.net/signup)
- [Terms of service](https://warmmusic.net/terms-and-conditions/)
- [Privacy policy](https://warmmusic.net/privacy-policy/)

## API Evangelist rating

**Kin Score 53.4** — developing · rubric 0.27.0 · scored 2026-12-10

| Facet | Score |
|---|---|
| Discoverability | 57.1 |
| Contract quality | 64.2 |
| Contract governance | 79.1 |
| Operational transparency | 7.9 |
| Developer ergonomics | 35.0 |
| Access clarity | 63.7 |

**Agent readiness 46.1** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | verified |
| Error Semantics | derived (partial credit) |
| OpenAPI Examples | partial |
| Rate Limit Signal | — |
| Event Surface Described | unknown |
| Agent Skills | unknown |
| Well Known Catalog | yes |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |

**Regulatory alignment 24.5** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/warmmusic-net/](https://apis.io/providers/warmmusic-net/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for WARM (World Airplay Radio Monitor): the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/warmmusic-net/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
