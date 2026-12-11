# alphadesk

Hedge Fund Alpha public article metadata, offerings and membership catalogue. alphadesk is a local forwarding client for the hosted MCP service at hedgefundalpha.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_hfa_content`** — Search a dated snapshot of recent public Hedge Fund Alpha article metadata. Required: `query`.
- **`get_hfa_article`** — Resolve an apex Hedge Fund Alpha article URL within the dated recent-content snapshot to public metadata only. Required: `url`.
- **`list_recent_hfa_content`** — List recently published metadata from the dated snapshot for an allowlisted public editorial type. Required: `contentType`.
- **`get_hfa_offerings`** — Return official Hedge Fund Alpha membership, data, and licensing pages without making price or availability claims.
- **`search_catalog`** — Search verified Hedge Fund Alpha membership products and prices using the UCP catalog search capability. Required: `meta`, `catalog`.
- **`lookup_catalog`** — Look up one or more verified Hedge Fund Alpha membership products or variants by UCP identifier. Required: `meta`, `catalog`.
- **`get_product`** — Get verified detail for one Hedge Fund Alpha membership product or variant using UCP catalog lookup. Required: `meta`, `catalog`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/alphadesk mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "alphadesk": {
      "command": "npx",
      "args": ["-y", "@reneturcios/alphadesk", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/alphadesk
docker run --rm ghcr.io/cloudcorprecords/alphadesk search_hfa_content '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
alphadesk search_hfa_content '{"query":"test query"}'
alphadesk get_hfa_article '{"url":"example.com"}'
alphadesk --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://hedgefundalpha.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so alphadesk sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `alphadesk error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 7 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
