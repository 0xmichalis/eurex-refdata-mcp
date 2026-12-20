# eurex-refdata-mcp

Read-only MCP server for the [Eurex Reference Data API](https://www.eurex.com/ex-en/data/free-reference-data-api) (Deutsche Börse GraphQL API). Fetch options chains, product reference data, and expirations from Eurex — no credentials required.

## Tools

| Tool | Description |
|------|-------------|
| `eurex_search_products` | Find products by underlying symbol or name (e.g. `ALV`, `Allianz`) |
| `eurex_expirations` | List a product's expiration dates |
| `eurex_options_chain` | Fetch an options chain, filterable by expiry, call/put, and strike range |

In the chain, `settlement_price` is Eurex's most recent daily settlement price (normally the previous
trading day's; omitted for contracts that have not settled yet) and `options_delta` is the previous
day's delta. Both are end-of-day reference data, not live quotes.

Each Eurex request has a 30-second deadline and a 16 MiB response limit. The server accepts up to
four concurrent tool calls. For an oversized options chain, narrow the query by expiration, side,
or strike.

## Install

Prebuilt binaries are attached to each [GitHub Release](../../releases):

| Platform | Asset |
| --- | --- |
| Linux x86_64 | `eurex-refdata-mcp-vX.Y.Z-x86_64-unknown-linux-musl.tar.gz` |
| macOS Apple Silicon | `eurex-refdata-mcp-vX.Y.Z-aarch64-apple-darwin.tar.gz` |
| macOS Intel | `eurex-refdata-mcp-vX.Y.Z-x86_64-apple-darwin.tar.gz` |

The Linux build is **static** (musl), so it links no libc and runs on any x86_64 Linux regardless
of the host's glibc version.

```sh
target=x86_64-unknown-linux-musl   # or aarch64-apple-darwin, x86_64-apple-darwin
tar xzf "eurex-refdata-mcp-vX.Y.Z-${target}.tar.gz"
mkdir -p ~/.local/bin
install "eurex-refdata-mcp-vX.Y.Z-${target}/eurex-refdata-mcp" ~/.local/bin/
```

Each asset ships with a `.sha256` alongside it. On macOS the binary is unsigned, so Gatekeeper
will quarantine a downloaded copy — clear it with
`xattr -d com.apple.quarantine ~/.local/bin/eurex-refdata-mcp`.

Or build from source: `cargo build --release` (a static musl build uses
[`cross`](https://github.com/cross-rs/cross): `cross build --release --target x86_64-unknown-linux-musl`).

## Setup

No credentials required: the server defaults to the shared anonymous key published by Eurex, which is rate-limited. For dedicated throughput, create a personal key at the [Deutsche Börse developer portal](https://console.developer.deutsche-boerse.com/apis) and provide it as `EUREX_API_KEY`, either as an environment variable or in a `.env` file in the working directory (loaded via dotenvy; real environment variables take precedence). A `.env` is gitignored.

## Use with a Hermes agent

Point your `~/.hermes/config.yaml` at the binary. If you use a personal API key, keep it in
`~/.hermes/.env` and reference it with `${VAR}` (Hermes interpolates from `~/.hermes/.env`):

```yaml
mcp_servers:
  eurex:
    command: /home/you/.local/bin/eurex-refdata-mcp  # macOS: /Users/you/.local/bin/eurex-refdata-mcp
    args: []
    env:
      EUREX_API_KEY: "${EUREX_API_KEY}"  # optional; omit to use the shared key
    timeout: 120
    connect_timeout: 60
```

```sh
# ~/.hermes/.env  (chmod 600)
EUREX_API_KEY=your-key
```

Verify: `hermes mcp test eurex` should connect and list the three tools.

## Development

```bash
cargo test                                        # unit + integration (no network)
cargo test --test live_eurex -- --ignored         # live tests against the real API
```

Pre-commit hooks (fmt, clippy, check, test) are installed by `cargo-husky` on the first `cargo test`.

## License

[MITNC-1.0](LICENSE). Third-party code and notices remain under their original terms.
