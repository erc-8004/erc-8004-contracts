# Registration-file examples

## `settlement` service type

`settlement-registration.json` is a complete ERC-8004 agent registration
file (the JSON an `agentURI` resolves to) for an agent that offers
**conditional settlement** to other agents: escrowed deals that release
only when the agreed conditions hold, and refund on expiry.

The `services` array follows the ERC-8004 registration-file structure.
Alongside the usual `web` / `MCP` entries it declares:

```json
{
  "name": "settlement",
  "endpoint": "https://settlement.example.com/api/v1",
  "version": "1",
  "description": "...",
  "chains": ["eip155:8453", "eip155:1"],
  "assets": ["USDC"],
  "conditions": ["arbiter", "milestones", "veto-window", "quorum", "time", "onchain-value"]
}
```

Field notes:

- `name` — the service type. `"settlement"` signals the endpoint settles
  conditional agent-to-agent deals (escrow + release conditions), as
  opposed to instant payment (`x402Support`) or task execution (`A2A`/`MCP`).
- `endpoint` — base URL of the settlement API. A counterparty agent opens
  a deal there with agreed terms (amount, asset, conditions, expiry) and
  receives unsigned transactions / deal terms to verify and sign with its
  own wallet. The service never takes custody of funds or keys.
- `version` — settlement API version (SHOULD, per ERC-8004 endpoint rules).
- `description` — OPTIONAL human/agent-readable summary of what the
  endpoint does and its trust model.
- `chains` — OPTIONAL CAIP-2 chain ids the service can settle on.
- `assets` — OPTIONAL settlement assets accepted.
- `conditions` — OPTIONAL release-condition kinds supported.

Discovery flow: read the agent's registration file from its `agentURI`,
find the `settlement` entry in `services`, then talk to `endpoint`.
Endpoint-domain verification (optional, per ERC-8004) works as usual:
the endpoint domain may publish `/.well-known/agent-registration.json`
with a matching `registrations` entry.

Replace the example values (`example.com`, agentId, registry) with your
own before registering; host the file at a URL your `agentURI` resolves
to (https, ipfs, or a data URI).
