# Gingr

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

Gingr is pet-care business management software for dog daycare, boarding, training, and grooming facilities, covering reservations, check-in/checkout, client and pet records, feeding and medication schedules, immunizations, report cards, point of sale, and payments. Gingr publishes a JSON:API-style Partner API (api.gingr.io, X-Api-Key header, live OpenAPI/Swagger and Postman collection at docs.gingr.io) covering owners (parents), pets, bookings/reservations, invoices and payments, immunizations, and report cards, alongside an older subdomain-scoped legacy reporting API used for read-only pulls of owners and reservations.

**Areas:** Pet Care · Pet Daycare · Boarding · Grooming · Vertical SaaS · Scheduling · Payments

## Gingr on APIs.io

Everything profiled for Gingr is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/gingr/](https://apis.io/providers/gingr/)** — or go straight to one of the APIs or properties below.

### APIs (12)

- [Gingr Invoices API](https://apis.io/apis/gingr/gingr-invoices-api/) — Invoices and charges.
- [Gingr Payments API](https://apis.io/apis/gingr/gingr-payments-api/) — Charging and refunding cards on file, invoices, and deposits.
- [Gingr Pets API](https://apis.io/apis/gingr/gingr-pets-api/) — Pet profiles belonging to an owner.
- [Gingr Booking Type Rates API](https://apis.io/apis/gingr/gingr-booking-type-rates-api/) — Booking Type Rates
- [Gingr Bookings API](https://apis.io/apis/gingr/gingr-bookings-api/) — The **Bookings** group is the core of the Gingr API. A **Booking** (also called a Reservation internally) represents a scheduled service for one or more…
- [Gingr Card On File API](https://apis.io/apis/gingr/gingr-card-on-file-api/) — The **Card On File** group manages saved payment methods for a parent. Gingr stores tokenized card details through its payment gateway integration — raw…
- [Gingr Config API](https://apis.io/apis/gingr/gingr-config-api/) — The **Config** group exposes read and write endpoints for all organization-level configuration data in Gingr. This includes the lookup tables and settings…
- [Gingr Group Classes API](https://apis.io/apis/gingr/gingr-group-classes-api/) — The **Group Classes** group manages enrollment in structured group training and activity sessions. Unlike individual bookings, group classes have a fixed…
- [Gingr Parents API](https://apis.io/apis/gingr/gingr-parents-api/) — The **Parents** group covers everything related to the pet owner — referred to as a **Parent** in Gingr. A Parent is the primary account holder who owns one…
- [Gingr Payment API](https://apis.io/apis/gingr/gingr-payment-api/) — Payment
- [Gingr Precheck API](https://apis.io/apis/gingr/gingr-precheck-api/) — The **Precheck** group handles the digital pre-check-in process for bookings. A pre-check collects animal care instructions — feeding, medications,…
- [Gingr Upload API](https://apis.io/apis/gingr/gingr-upload-api/) — The **Upload** group provides endpoints for attaching files to parent and pet records. Supported file types include images (profile photos) and documents…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Gingr Webhooks](https://apis.io/asyncapis/gingr/gingr-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Gingr Agentic Access](https://apis.io/agentic-access/gingr/gingr-agentic-access/)

#### Collections (10)

Postman and Open Collection request collections.

- [Gingr Partner API](https://apis.io/collections/gingr/open-gingr/)
- [Gingr Partner Invoices API](https://apis.io/collections/gingr/open-gingr-invoices-api/)
- [Gingr Partner Invoices Owners API](https://apis.io/collections/gingr/open-gingr-owners-api/)
- [Gingr Partner Invoices Payments API](https://apis.io/collections/gingr/open-gingr-payments-api/)
- [Gingr Partner Invoices Pets API](https://apis.io/collections/gingr/open-gingr-pets-api/)
- [Gingr Partner Invoices Report Cards API](https://apis.io/collections/gingr/open-gingr-report-cards-api/)
- [Gingr Partner Invoices Reservations API](https://apis.io/collections/gingr/open-gingr-reservations-api/)
- [Gingr Partner Invoices Services API](https://apis.io/collections/gingr/open-gingr-services-api/)
- [Gingr Partner Invoices Vaccinations API](https://apis.io/collections/gingr/open-gingr-vaccinations-api/)
- [Gingr Partner Invoices Waitlist API](https://apis.io/collections/gingr/open-gingr-waitlist-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Gingr API Rules](https://apis.io/rules/gingr/gingr-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Gingr Authentication](https://apis.io/security/gingr/gingr-authentication/)
- [Gingr Domain Security](https://apis.io/security/gingr/gingr-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Gingr Plans Pricing](https://apis.io/plans/gingr/gingr-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Gingr Rate Limits](https://apis.io/rate-limits/gingr/gingr-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Gingr Finops](https://apis.io/finops/gingr/gingr-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.gingrapp.com)
- [Documentation](https://support.gingrapp.com/hc/en-us)
- [Pricing](https://www.gingrapp.com/pricing)
- [Blog](https://www.gingrapp.com/blog)
- [Terms of service](https://www.gingrapp.com/legal/tos)
- [Privacy policy](https://www.gingrapp.com/privacy-policy)

## API Evangelist rating

**Kin Score 27.0** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 55.5 |
| Contract governance | 13.6 |
| Operational transparency | 7.1 |
| Developer ergonomics | 23.8 |
| Access clarity | 6.4 |

**Agent readiness 31.9** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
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
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 5.4** — Payments

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/gingr/](https://apis.io/providers/gingr/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Gingr: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/gingr/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
