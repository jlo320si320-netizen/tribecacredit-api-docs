# AI agent tools and OpenAPI

Tribeca Credit publishes an OpenAPI 3.1 specification for its partner REST API. Six agent tool names map one to one onto that REST API. Agents discover the tools through OpenAPI and call the endpoints over HTTPS.

This is **not** a hosted MCP server. There is no separate agent protocol endpoint. The six tools are REST operations.

- OpenAPI (live): [https://tribecacredit.com/.well-known/openapi.json](https://tribecacredit.com/.well-known/openapi.json)
- OpenAPI (copy in this repository): [../openapi.json](../openapi.json)
- Developer reference: [https://tribecacredit.com/developers](https://tribecacredit.com/developers)
- Embedded financing API: [https://tribecacredit.com/embedded-financing-api](https://tribecacredit.com/embedded-financing-api)
- Guide: [https://tribecacredit.com/guides/ai-agent-commercial-financing-tools](https://tribecacredit.com/guides/ai-agent-commercial-financing-tools)

## Base URL and authentication

- Server: `https://tribecacredit.com`
- Public registration: `POST /v1/partners/register` (no API key)
- Other endpoints: `Authorization: Bearer <api_key>`
- Sandbox keys use the `tc_test_` prefix. Live keys are issued only after account verification and approval.
- The key is shown a single time.

Sandbox requests use a sample lender panel. Nothing in the sandbox is sent to a lender.

## The six tools

| Tool | Method and path | Behavior |
| --- | --- | --- |
| `register_partner` | `POST /v1/partners/register` | Register a distribution partner or AI agent operator and issue a sandbox API key. The operating entity completes verification. |
| `list_lenders` | `GET /v1/lenders` | Read only. Test keys receive a sandbox sample panel. Live keys receive only signed lenders. Optional query parameters: `product`, `state`. |
| `prequalify_deal` | `POST /v1/deals/prequalify` | Run the non-MCA rules engine and return matched programs. Never returns an approval. MCA and sales-based products are rejected. Live mode may return `no_signed_partner`. |
| `submit_deal` | `POST /v1/deals/submit` | Submit a deal under the partner credentials. Requires borrower consent. Send `partner_deal_ref` to make retries safe. |
| `get_deal_status` | `GET /v1/deals/{id}` | Get deal status and events for a deal owned by the authenticated partner. |
| `register_webhook` | `POST /v1/webhooks` | Register an HTTPS webhook endpoint. The signing secret is shown once. Check deal status with `GET /v1/deals/{id}`. |

## Partner registration fields

Required fields on `POST /v1/partners/register`:

- `partner_type`: one of `agency`, `broker`, `iso`, `cpa_firm`, `cre_broker`, `equipment_vendor`, `starter`, `platform`, `fintech`, `ai_agent`
- `legal_name`
- `contact_name`
- `email`
- `entity_state`
- `clean_products_ack`

Optional fields include `brand_name`, `phone`, `website`, `license_info`, and `sos_info`. When `partner_type` is `ai_agent`, `operator_name` is required and identifies the operating legal entity.

A successful registration returns a sandbox partner, including `partner_id`, `slug`, `white_label_url`, and `api_key`. The response mode is `test`. Verification status is `pending`, and live access is `pending_verification`.

The public developer quickstart also sends `consent: true` with the registration body. See [https://tribecacredit.com/developers](https://tribecacredit.com/developers).

## Rules for agents

- An agent acts for the legal entity that operates it and is not itself the contracting party.
- Agents must not describe a match as an approval.
- Deal submission requires borrower consent.
- Syndication is not available through the API.
- Merchant cash advance and sales-based products are not offered.
- Results are matches, never approvals. The funding lender makes every credit decision.

## Example calls

```bash
curl -s https://tribecacredit.com/v1/partners/register \
  -H "Content-Type: application/json" \
  -d '{
    "partner_type": "ai_agent",
    "legal_name": "Example Operator LLC",
    "contact_name": "Jane Doe",
    "email": "jane@exampleoperator.com",
    "entity_state": "NY",
    "operator_name": "Example Operator LLC",
    "clean_products_ack": true,
    "consent": true
  }'
```

```bash
curl -s "https://tribecacredit.com/v1/lenders?state=NY" \
  -H "Authorization: Bearer tc_test_YOUR_KEY"
```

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

## Contact

- Tribeca Credit
- New York, NY
- (917) 724-6262
- [https://tribecacredit.com](https://tribecacredit.com)
- [hello@tribecacredit.com](mailto:hello@tribecacredit.com)
