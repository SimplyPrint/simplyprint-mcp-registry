# SimplyPrint on the official MCP Registry

This repo publishes `io.simplyprint/simplyprint` to [registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io).

## What's here

- **[`server.json`](./server.json)** — the listing itself. Name, description, website URL, transport (streamable-http), the endpoint (`https://simplyprint.io/api/mcp`), version.
- **[`.github/workflows/publish.yml`](./.github/workflows/publish.yml)** — republishes the listing automatically on any push that changes `server.json`. Also runs on manual `workflow_dispatch` trigger.

No code, no server, no package. The actual SimplyPrint MCP server lives at `simplyprint.io/api/mcp` in the main SimplyPrint codebase — the registry just needs to know where to point clients.

## How to update the listing

1. Edit [`server.json`](./server.json) — bump `version` (semver), change description, etc.
2. Open a PR or push to `main`.
3. GitHub Actions runs, validates against the live registry schema, authenticates via HTTP domain verification on `simplyprint.io`, and publishes the new version.
4. Verify at `https://registry.modelcontextprotocol.io/v0.1/servers?search=io.simplyprint`.

The whole flow takes about 30 seconds. MCP-aware clients (Cursor, Windsurf, Zed, VS Code MCP, Gemini CLI, third-party aggregators like Glama, Smithery, mcp.so) pick up the change on their next refresh.

## How authentication works

We own the `io.simplyprint.*` namespace because we proved control of `simplyprint.io`. The registry fetches [`https://simplyprint.io/.well-known/mcp-registry-auth`](https://simplyprint.io/.well-known/mcp-registry-auth) and checks that the Ed25519 signature we supply (via the `MCP_REGISTRY_SIGNING_KEY` secret) matches the public key listed there.

The `.well-known` route is served from the main SimplyPrint codebase at `main/MainSiteApp/Controllers/WellKnown/WellKnownController.php::mcpRegistryAuth()`. If we ever need to rotate the signing key:

1. Generate a new Ed25519 keypair: `openssl genpkey -algorithm Ed25519 -out key.pem`
2. Update the public-key line in `WellKnownController::mcpRegistryAuth()` (in `simplyprint/main`) and deploy
3. Replace the `MCP_REGISTRY_SIGNING_KEY` secret on this repo with the new `key.pem` contents: `gh secret set MCP_REGISTRY_SIGNING_KEY --repo SimplyPrint/simplyprint-mcp-registry < key.pem`

## Publishing manually from a dev machine

Normally you shouldn't need to — the workflow handles it. But if you want to:

```bash
# Install mcp-publisher
curl -sSL "https://github.com/modelcontextprotocol/registry/releases/latest/download/mcp-publisher_$(uname -s | tr '[:upper:]' '[:lower:]')_$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/').tar.gz" | tar xz

# Copy the signing key from 1Password to ./key.pem
# Then:
PRIVATE_KEY=$(openssl pkey -in key.pem -noout -text | grep -A3 'priv:' | tail -n +2 | tr -d ' :\n')
./mcp-publisher login http --domain simplyprint.io --private-key "$PRIVATE_KEY"
./mcp-publisher publish
```
