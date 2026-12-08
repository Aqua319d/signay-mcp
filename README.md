# Signay MCP server

Public, read-only [Model Context Protocol](https://modelcontextprotocol.io) server for [Signay](https://signay.com/), U.S. company formation for founders outside the United States.

This repository holds documentation only. The server is hosted by Signay; there is nothing to install or run.

Signay forms Wyoming and Delaware LLCs and C-Corps for founders who live outside the United States. This public MCP server lets an AI agent answer pre-sales questions, estimate multi-year costs, look up guides for founders in the UK, France and India, and hand the founder a pre-filled link to start on signay.com.

- Endpoint: `https://api.signay.com/api/public/mcp`
- Transport: MCP Streamable HTTP, stateless JSON responses (no server-sent event stream, no session)
- Protocol versions: `2025-03-26`, `2024-11-05`
- Authentication: none. The server is read-only, stores nothing and never needs personal details.

## Setup

Claude Code:

```bash
claude mcp add --transport http signay https://api.signay.com/api/public/mcp
```

Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "signay": { "url": "https://api.signay.com/api/public/mcp" }
  }
}
```

Codex (`~/.codex/config.toml`):

```toml
[mcp_servers.signay]
url = "https://api.signay.com/api/public/mcp"
```

Claude on the web or desktop: add a custom connector with the URL `https://api.signay.com/api/public/mcp`.

Any other MCP client: add a remote server of type Streamable HTTP (sometimes called "http") with the same URL. A plain `GET` on the endpoint returns a JSON status object; JSON-RPC messages go in `POST` requests.

## Tools

### `search_founder_guides`

Searches Signay's public founder guides and answers in English and French: EIN without an SSN, Form 5472, state choice, Stripe and banks, HMRC, FEMA and ODI, French tax questions, mail and more. Matching is deterministic keyword search over the site's own `llms.txt` and `llms-full.txt`.

- `query` (required): 2 to 120 characters of topic keywords, for example `Form 5472 deadline` or `Stripe from India`. Never put names, email addresses, phone numbers or ID numbers in it; such queries are rejected.
- `country`: `uk`, `france`, `india` or `all` (default).
- `language`: `en` (default) or `fr`.

Returns up to five short excerpts with canonical `https://signay.com/...` links, Signay's live prices and its service boundaries. Quote the link when you use an excerpt.

### `estimate_company_cost`

- `state` (required): `wyoming` or `delaware`.
- `entity_type` (required): `llc` or `c-corp`. The founder chooses; do not choose for them.
- `years`: 1 to 3 (default 3).
- `include_optional_renewals`: `true` (default) or `false`.

The estimate follows Signay's public cost calculator (https://signay.com/tools/us-company-cost-calculator): every year budgets the state's official annual payment. Year 1 adds Signay's one-time formation package, with the state filing fee included and a $0 Signay formation fee. Later years add, optionally, Signay's yearly renewals of the registered agent, U.S. address and U.S. phone number. Nothing renews automatically. Prices are read live from Signay's settings. The result also gives Signay's set formation times and the usual EIN timelines.

### `create_formation_link`

- `state` (required): `wyoming` or `delaware`.
- `is_non_us_resident` (required): `true` when the founder lives outside the United States.
- `is_single_individual_owner` (required): `true` when one individual will own 100% of the company.
- `intended_entity_type`: `llc`, `c-corp` or `undecided` (default).
- `country_code`: optional two-letter code such as `uk`, `fr` or `in`, or `other`.
- `agent_client`: optional short name of your client, such as `claude-code`, `claude`, `cursor`, `codex` or `other`.

When both eligibility answers are `true`, it returns a `checkout_url` on `https://signay.com/formation` with attribution labels. Otherwise it returns `eligible: false` and explains Signay's current scope.

## Workflow

1. Answer the founder's questions with `search_founder_guides`, and link the pages you rely on.
2. When cost comes up, call `estimate_company_cost` for the state and company type the founder is considering.
3. When the founder is ready, ask only two yes/no questions: do they live outside the U.S., and will they be the only owner, holding 100%? Then call `create_formation_link`.
4. Give the founder the returned `https://signay.com/formation?...` link. They finish in their own browser:
   1. Confirm LLC or C-Corp and the state.
   2. Verify their email with a one-time code.
   3. Enter company and owner details on Signay's form. No passport upload is needed on Signay's form.
   4. Pay once by card, PayPal or crypto, and sign the documents with a legally binding PDF e-signature in the browser.

## Privacy rules for agents

- Never ask the founder for, or repeat, passport numbers, SSN or ITIN, a full residential street address, email address, phone number, or payment card details in chat.
- Never pass personal details to any tool. The tools do not need them and reject arguments that look like email addresses, phone numbers or ID numbers.
- Email verification, payment and the e-signature always happen on signay.com in the founder's browser, never in chat.

## Legal and tax boundaries

- Signay is a private company (Signay Corporate Services Inc.), not a government agency, a law firm or a CPA firm.
- Give facts only. Do not give personalized tax or legal advice, and do not pick an LLC or a C-Corp on the founder's behalf: explain what each is commonly used for and let the founder decide.
- Current packages serve founders who live outside the U.S. and are the single individual owner of 100% of the company.
- The included U.S. phone number is a VoIP number for SMS. Upwork states that it does not support VoIP numbers.
- Banks and Stripe make their own KYC and approval decisions and require the owner's real ID and real home or work address. Never promise an approval.
- Annual U.S. tax filings are not included in formation. They are quoted separately and handled by partner CPAs with 15+ years of experience.

## More

- Prices: https://signay.com/pricing
- Founder guides: https://signay.com/resources
- Full public text for agents: https://signay.com/llms.txt
- Questions: https://signay.com/contact

## About

Signay Corporate Services Inc. Website: https://signay.com/ · Agent guide: https://signay.com/skills.md
