# Examples

## `settlement-registration.json`

An ERC-8004 agent registration file (the JSON an `agentURI` resolves to)
that documents a **`settlement`** service type, in addition to the service
names in the spec example (`web`, `A2A`, `MCP`, `OASF`, `ENS`, `DID`,
`email`).

A `settlement` entry tells a consumer agent at discovery time that this
agent accepts conditional settlement — funds locked in a contract and
released when the agreed conditions are true — instead of direct,
unconditional payment. Shape:

```json
{
  "name": "settlement",
  "endpoint": "https://api.timotheia.com/api/v1/blocks",
  "version": "1",
  "chains": ["robinhood", "base", "arc", "elysium", "solana"],
  "assets": ["usdg", "usdc"],
  "description": "Settlement service discovery: GET the endpoint for the machine-readable catalog of settlement blocks, the chains each block runs on, a worked request per block and its cost."
}
```

- `endpoint`: HTTPS discovery endpoint for the settlement service (what
  blocks/conditions are offered, on which chains, at what cost, with a
  worked request). The example points at a live public catalog; agents
  running their own settlement service point it at their own endpoint.
- `version`: version of this service-type shape.
- `chains` / `assets`: chain keys and settlement assets the agent accepts.
- `description`: what the endpoint returns.

The example ships `registrations: []` because it is an example, not a
minted agent; a real agent fills in its `{agentId, agentRegistry}` and
sets `agentURI` to the public URL of its copy of the file. Extra fields
inside a service object are ignorable by consumers that do not know them,
per ERC-8004 endpoint customization.
