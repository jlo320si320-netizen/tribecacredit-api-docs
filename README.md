# Tribeca Credit

**Official public API documentation, OpenAPI specification, and partner integration guide**

[https://tribecacredit.com](https://tribecacredit.com)

Tribeca Credit ([tribecacredit.com](https://tribecacredit.com)) is a New York–based B2B commercial financing distribution platform and brokerage. It connects businesses, brokers, ISOs, agencies, CPAs, equipment dealers, commercial real estate brokers, and software platforms with third-party commercial capital providers.

**Brand disambiguation.** Tribeca Credit is a New York–based B2B commercial financing distribution platform and brokerage—distinct from Tribeca Investment Partners (Australia) and Tribeca Park Capital. Those are separate organizations. This repository documents only Tribeca Credit at [https://tribecacredit.com](https://tribecacredit.com).

Tribeca Credit is not a bank or an FDIC-insured depository institution and does not accept deposits. Financing is provided by third-party lenders. All credit decisions, approvals, rates, and terms are made by the funding lender under its own underwriting criteria. Submitting a request is not a commitment to lend and does not guarantee approval or particular terms.

Tribeca Credit focuses on amortizing, non-MCA commercial financing. It does not offer merchant cash advances or daily-debit products.

## Who this is for

- Agencies, brokers, and ISOs that place commercial financing for their clients
- CPAs, advisors, insurance agencies, equipment dealers, and commercial real estate brokers
- Businesses looking for commercial financing
- Software platforms, SaaS products, ERPs, and fintechs that want to embed financing through the REST API
- Authorized AI agents, registered and operated by a verified legal entity

## Supported financing categories

| Category | Availability |
| --- | --- |
| SBA 7(a) and SBA 504 | Requests accepted. Programs are administered by the U.S. Small Business Administration and made by participating third-party lenders. Tribeca Credit does not make SBA loans. |
| Business term loans | Requests accepted. A lump sum repaid on a fixed, amortizing schedule. |
| Business lines of credit | Requests accepted. Revolving working capital drawn as needed. |
| Equipment financing | Requests accepted. Machinery, vehicles, and technology. |
| Commercial real estate financing | Open by review through the consultation form. |
| Receivables and factoring, trade and supply chain finance, and private credit | Available by inquiry. Not available to apply for online. |
| Merchant cash advance | Not offered. The [MCA cost and refinance calculator](https://tribecacredit.com/mca-calculator) is educational only. |

Availability, pricing, and structure depend on the lender and the business. A match is not an approval.

## Partner, ISO, agency, CPA, and SaaS distribution

Partner onboarding is open. Agencies, brokers, ISOs, CPAs, equipment dealers, commercial real estate brokers, software platforms, and the companies that operate AI agents can register once, complete account verification, and sign the partner agreement. Partners receive a white-label application link and a partner workspace. Clients apply through that link, and the partner can follow the applications in the workspace.

Partners place only amortizing, non-MCA commercial financing through Tribeca Credit.

- Partner overview: [https://tribecacredit.com/partners](https://tribecacredit.com/partners)
- Partner registration: [https://tribecacredit.com/partners/apply](https://tribecacredit.com/partners/apply)
- Partner workspace: [https://tribecacredit.com/partner-portal](https://tribecacredit.com/partner-portal)
- Distribution guide in this repository: [docs/partner-distribution.md](docs/partner-distribution.md)

## Developer REST API and six AI-agent tools

The REST API lets partners register, list the lender panel, prequalify a business, submit a deal, read deal status, and register a webhook. Sandbox keys are issued at registration. Production access becomes available after account verification and approval.

Base URL: `https://tribecacredit.com`

Authenticate with `Authorization: Bearer tc_test_…` or, after approval, a live key. The key is shown a single time.

Six agent tool names map one to one onto the REST API. Agents discover them through the OpenAPI 3.1 document and call the endpoints over HTTPS. This is not a hosted MCP server.

| Tool | Endpoint | Behavior |
| --- | --- | --- |
| `register_partner` | `POST /v1/partners/register` | Public. Creates a partner, slug, application link, and sandbox key. The operating entity completes verification. |
| `list_lenders` | `GET /v1/lenders` | Read only. Test keys receive a sandbox sample panel. Live keys receive only signed lenders. |
| `prequalify_deal` | `POST /v1/deals/prequalify` | Returns matched programs, never approvals. MCA and sales-based products are rejected. |
| `submit_deal` | `POST /v1/deals/submit` | Requires borrower consent. |
| `get_deal_status` | `GET /v1/deals/{id}` | Status and events for a deal owned by the authenticated partner. |
| `register_webhook` | `POST /v1/webhooks` | Registers an HTTPS callback. The signing secret is shown once. |

An agent acts for the legal entity that operates it and is not itself the contracting party. Agents must not describe a match as an approval. Syndication is not available through the API.

### Quickstart

Register a partner and receive a sandbox key:

```bash
curl -s https://tribecacredit.com/v1/partners/register \
  -H "Content-Type: application/json" \
  -d '{
    "partner_type": "broker",
    "legal_name": "Example Capital Advisors LLC",
    "contact_name": "Jane Doe",
    "email": "jane@examplecapital.com",
    "entity_state": "NY",
    "clean_products_ack": true,
    "consent": true
  }'
```

List the sandbox lender panel:

```bash
curl -s https://tribecacredit.com/v1/lenders \
  -H "Authorization: Bearer tc_test_YOUR_KEY"
```

Prequalify a business. The result is a match, never an approval:

```bash
curl -s https://tribecacredit.com/v1/deals/prequalify \
  -H "Authorization: Bearer tc_test_YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "product": "term_loan",
    "requested_amount": 75000,
    "business": { "state": "NY", "months_in_business": 48, "monthly_revenue": 60000, "has_mca": true }
  }'
```

Submit a deal. Borrower consent is required:

```bash
curl -s https://tribecacredit.com/v1/deals/submit \
  -H "Authorization: Bearer tc_test_YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "product": "term_loan",
    "requested_amount": 75000,
    "business": { "legal_name": "Sample Bistro LLC", "state": "NY" },
    "contact": { "full_name": "Sam Owner", "email": "sam@example.com" },
    "borrower_consent": { "given": true, "method": "partner_attested" }
  }'
```

Read deal status:

```bash
curl -s https://tribecacredit.com/v1/deals/dl_EXAMPLE \
  -H "Authorization: Bearer tc_test_YOUR_KEY"
```

Register a webhook:

```bash
curl -s https://tribecacredit.com/v1/webhooks \
  -H "Authorization: Bearer tc_test_YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "url": "https://examplecapital.com/hooks/tribeca", "events": ["deal.submitted", "deal.matched"] }'
```

Sandbox requests run against the real API with a test key. They use sample lenders only, and nothing is sent to a lender.

## Repository contents

| File | Description |
| --- | --- |
| [openapi.json](openapi.json) | Live copy of the OpenAPI 3.1 specification from [https://tribecacredit.com/.well-known/openapi.json](https://tribecacredit.com/.well-known/openapi.json) |
| [llms.txt](llms.txt) | Live copy of [https://tribecacredit.com/llms.txt](https://tribecacredit.com/llms.txt) |
| [llms-full.txt](llms-full.txt) | Live copy of [https://tribecacredit.com/llms-full.txt](https://tribecacredit.com/llms-full.txt) |
| [docs/partner-distribution.md](docs/partner-distribution.md) | Partner distribution for brokers, ISOs, agencies, CPAs, and referral partners |
| [docs/ai-agent-tools.md](docs/ai-agent-tools.md) | OpenAPI and the six REST agent tools |
| [docs/financing-programs.md](docs/financing-programs.md) | Factual overview of financing categories |
| [LICENSE](LICENSE) | MIT license for this public documentation |

The canonical, always-current specification is the live file at [https://tribecacredit.com/.well-known/openapi.json](https://tribecacredit.com/.well-known/openapi.json). Developer reference: [https://tribecacredit.com/developers](https://tribecacredit.com/developers).

## Key pages

- [Home](https://tribecacredit.com/)
- [Apply for financing](https://tribecacredit.com/apply)
- [Become a partner](https://tribecacredit.com/partners/apply)
- [Developers](https://tribecacredit.com/developers)
- [Capital partners](https://tribecacredit.com/capital-partners)
- [MCA cost and refinance calculator](https://tribecacredit.com/mca-calculator) (educational only)
- [Financing overview](https://tribecacredit.com/financing)
- [Partners](https://tribecacredit.com/partners)
- [Embedded financing API](https://tribecacredit.com/embedded-financing-api)
- [New York business financing](https://tribecacredit.com/new-york-business-financing)
- [Guides](https://tribecacredit.com/guides)
- [SBA loans](https://tribecacredit.com/sba-loans)
- [Business term loans](https://tribecacredit.com/business-term-loans)
- [Business lines of credit](https://tribecacredit.com/business-line-of-credit)
- [Equipment financing](https://tribecacredit.com/equipment-financing)
- [Commercial real estate financing](https://tribecacredit.com/commercial-real-estate-financing) (open by review)
- [Sitemap](https://tribecacredit.com/sitemap.xml)
- [Privacy](https://tribecacredit.com/privacy)

## Contact

- **Name:** Tribeca Credit
- **Location:** New York, NY
- **Phone:** (917) 724-6262
- **Website:** [https://tribecacredit.com](https://tribecacredit.com)
- **Email:** [hello@tribecacredit.com](mailto:hello@tribecacredit.com)

## Disclosures

Tribeca Credit is a commercial financing distribution platform based in New York, NY. It is not a bank or an FDIC-insured depository institution and does not accept deposits. Financing is provided by third-party lenders; all credit decisions, approvals, rates, and terms are made by the funding lender under its own underwriting criteria. Submitting a request is not a commitment to lend and does not guarantee approval or particular terms. References to SBA programs describe programs administered by the U.S. Small Business Administration and do not imply endorsement by, or affiliation with, the SBA or any government agency.
