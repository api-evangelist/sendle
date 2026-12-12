# Sendle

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

> **Acquired or rebranded.** This company was acquired, merged or renamed. Its API, if it still exists, is offered under another name. This profile is kept as a historical record and is not maintained or rated.

Sendle is a parcel delivery service built for small businesses, best known for 100%-carbon-neutral
door-to-door shipping in Australia, the United States and Canada. The original operator, Sendle Pty
Ltd, ceased trading in January 2026 and entered liquidation, and its API host, developer hub, sandbox
and status page were withdrawn from DNS. In July 2026 McKenna Worldwide Services, an Australian
logistics company with Quantium Solutions heritage, bought the Sendle brand, domain names and
trademarks from the liquidators (not the company or its debts) and relaunched it, debuting the new
Sendle at Online Retailer in Sydney on 22-23 July with operations expected by September 2026; Quantium
Solutions handles the deliveries behind the customer-facing brand. As of 3 October 2026
www.sendle.com answers again, but api.sendle.com and developers.sendle.com still do not resolve, so no
API from the relaunched Sendle has been confirmed. The five OpenAPI definitions in this repository
describe the original operator's API (quoting, orders, labels, tracking, USPS SCAN-Form manifests and
tracking webhooks over HTTP Basic Authentication) and are kept as the record of that contract.

**Areas:** Shipping · Logistics · Last Mile Delivery · Parcel · E-Commerce · Carbon Neutral · Small Business · Australia · United States · Canada

## Sendle on APIs.io (historical record)

Everything profiled for Sendle is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/sendle/](https://apis.io/providers/sendle/)** — or go straight to one of the APIs or properties below.

### APIs (5)

- [Sendle Orders API](https://apis.io/apis/sendle/sendle-orders-api/) — Create, view, cancel, and return parcel orders. Supports domestic AU / US / CA orders plus international from AU and US (DAP and DDP Price Guaranteed) and…
- [Sendle Products & Quoting API](https://apis.io/apis/sendle/sendle-products-api/) — Get one quote per shipping product for a given route. GET /products handles domestic and DAP international; POST /products adds DDP Price Guaranteed (duties…
- [Sendle Tracking API](https://apis.io/apis/sendle/sendle-tracking-api/) — Retrieve all tracking events for a parcel by Sendle reference, or subscribe a parcel to webhook tracking updates. Webhooks deliver per-event JSON payloads…
- [Sendle Shipping Manifests API](https://apis.io/apis/sendle/sendle-manifests-api/) — Create, list, download (PDF), and inspect USPS SCAN Form shipping manifests so a driver can pick up many US Domestic Sendle orders with a single barcode…
- [Sendle Utility API](https://apis.io/apis/sendle/sendle-utility-api/) — Connectivity and credential testing

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Sendle Tracking Webhooks](https://apis.io/asyncapis/sendle/sendle-tracking-asyncapi/)

#### Event channels (1)

Individual events and webhooks the provider emits.

- [/sendle-webhook](https://apis.io/channels/sendle/sendle-webhook/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [sendle-mcp.yml](https://apis.io/servers/sendle/sendle-mcp-yml/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Sendle Agentic Access](https://apis.io/agentic-access/sendle/sendle-agentic-access/)

#### JSON Schema (5)

The data models the API reads and writes.

- [Manifest](https://apis.io/schemas/sendle/sendle-manifest/)
- [Sendle Order](https://apis.io/schemas/sendle/sendle-order/)
- [ProductQuote](https://apis.io/schemas/sendle/sendle-product-quote/)
- [ProductsRequest](https://apis.io/schemas/sendle/sendle-products-request/)
- [Sendle Tracking Event](https://apis.io/schemas/sendle/sendle-tracking-event/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Sendle Context](https://apis.io/jsonld/sendle/sendle-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Sendle Shipping Vocabulary](https://apis.io/vocabularies/sendle/sendle-vocabulary/)

#### Examples (3)

Example requests and responses.

- [Sendle Create Order Example](https://apis.io/examples/sendle/sendle-create-order-example/)
- [Sendle Track Parcel Example](https://apis.io/examples/sendle/sendle-track-parcel-example/)
- [Sendle Tracking Webhook Example](https://apis.io/examples/sendle/sendle-tracking-webhook-example/)

#### Collections (11)

Postman and Open Collection request collections.

- [Sendle Shipping Manifests API](https://apis.io/collections/sendle/open-sendle-manifests-api/)
- [Sendle Shipping Manifests Orders API](https://apis.io/collections/sendle/open-sendle-orders-api/)
- [Sendle Ping API](https://apis.io/collections/sendle/open-sendle-ping-api/)
- [Sendle Shipping Manifests Products API](https://apis.io/collections/sendle/open-sendle-products-api/)
- [Sendle Shipping Manifests Tracking API](https://apis.io/collections/sendle/open-sendle-tracking-api/)
- [Sendle Shipping Manifests Utility API](https://apis.io/collections/sendle/open-sendle-utility-api/)
- [Sendle Shipping Manifests API](https://apis.io/collections/sendle/postman-sendle-manifests-api/)
- [Sendle Shipping Manifests Orders API](https://apis.io/collections/sendle/postman-sendle-orders-api/)
- [Sendle Shipping Manifests Products API](https://apis.io/collections/sendle/postman-sendle-products-api/)
- [Sendle Shipping Manifests Tracking API](https://apis.io/collections/sendle/postman-sendle-tracking-api/)
- [Sendle Shipping Manifests Utility API](https://apis.io/collections/sendle/postman-sendle-utility-api/)

#### Overlays (10)

OpenAPI overlays, including conversational phrasing for each operation.

- [Sendle Manifests Api Phrasing Overlay](https://apis.io/overlays/sendle/sendle-manifests-api-phrasing-overlay/)
- [Sendle Manifests Overlay](https://apis.io/overlays/sendle/sendle-manifests-overlay/)
- [Sendle Orders Api Phrasing Overlay](https://apis.io/overlays/sendle/sendle-orders-api-phrasing-overlay/)
- [Sendle Orders Overlay](https://apis.io/overlays/sendle/sendle-orders-overlay/)
- [Sendle Products Api Phrasing Overlay](https://apis.io/overlays/sendle/sendle-products-api-phrasing-overlay/)
- [Sendle Products Overlay](https://apis.io/overlays/sendle/sendle-products-overlay/)
- [Sendle Tracking Api Phrasing Overlay](https://apis.io/overlays/sendle/sendle-tracking-api-phrasing-overlay/)
- [Sendle Tracking Overlay](https://apis.io/overlays/sendle/sendle-tracking-overlay/)
- [Sendle Utility Api Phrasing Overlay](https://apis.io/overlays/sendle/sendle-utility-api-phrasing-overlay/)
- [Sendle Utility Overlay](https://apis.io/overlays/sendle/sendle-utility-overlay/)

#### Governance rules (3)

Spectral rulesets for the provider's contracts.

- [Sendle — asyncapi rules](https://apis.io/rules/sendle/sendle-asyncapi-spectral-rules/)
- [Sendle — jsonschema rules](https://apis.io/rules/sendle/sendle-jsonschema-spectral-rules/)
- [Sendle API Rules](https://apis.io/rules/sendle/sendle-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Sendle Authentication](https://apis.io/security/sendle/sendle-authentication/)
- [Sendle Domain Security](https://apis.io/security/sendle/sendle-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Sendle Plans Pricing](https://apis.io/plans/sendle/sendle-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Sendle Rate Limits](https://apis.io/rate-limits/sendle/sendle-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Sendle Finops](https://apis.io/finops/sendle/sendle-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.sendle.com)
- [Documentation](https://developers.sendle.com/)
- [Terms of service](https://www.sendle.com/terms)
- [Privacy policy](https://www.sendle.com/privacy)
- [Status](https://status.sendle.com)

## API Evangelist rating

**Not rated** — this company is recorded as acquired or rebranded, so no score is published. If it is in fact operating, say so on this repository and it will be re-profiled.

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Sendle: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/sendle/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
