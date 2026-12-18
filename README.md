# x402-grocery

x402-grocery is a self-hosted Express server (TypeScript) that answers grocery product searches and prices shopping lists, charging per request in USDC over [x402](https://x402.org), the HTTP 402 payment protocol, on Base or Solana. `GET /products` costs $0.002 and returns matching products with regular and promo price, size, aisle and stock level. `POST /cart` costs $0.005 and turns a list of items into a priced cart with substitutions, line totals, subtotal, estimated tax and total.

**Demo unless you add Kroger credentials.** The data source is the [Kroger Products API](https://developer.kroger.com/reference), but it is only used when `KROGER_CLIENT_ID` and `KROGER_CLIENT_SECRET` are both set. Without them the server answers from a built-in catalog of 30 fixture products at a fixture store and labels every response `"source": "fixture"`. With them, responses say `"source": "kroger"`. A "cart" here is a priced list: nothing is added to a Kroger account and nothing is bought.

## Install and run

Requires Node `^22.20.0 || >=24.5.0` and npm.

```bash
git clone https://github.com/nirholas/x402-grocery
cd x402-grocery
npm install
cp .env.example .env   # optional, but read "Payment rails" below before you expose it
npm run dev            # http://localhost:4021
```

An unpaid call to a paid route returns the 402 challenge:

```bash
curl -i 'http://localhost:4021/products?q=whole%20milk'
```

The `PAYMENT-REQUIRED` header (base64) and the body carry the x402 v2 challenge, `{"x402Version":2,"error":"PAYMENT-SIGNATURE header is required","resource":{...},"accepts":[...],"extensions":{"bazaar":{...}}}`, with one `accepts` entry per rail (CAIP-2 network ids; `amount` `"2000"` is $0.002 in USDC atomic units). To make a paid call with a funded Base Sepolia wallet, run the example client, which prints the artifact and the decoded settlement receipt. Testnet USDC comes from [faucet.circle.com](https://faucet.circle.com).

```bash
PRIVATE_KEY=0xFundedBaseSepoliaKey npm run client
```

## API

| Route | Price | What you get back |
|---|---|---|
| `GET /products?q=&limit=&locationId=` | $0.002 | `{source, query, locationId, count, products[]}`; each product has `upc`, `description`, `brand`, `category`, `size`, `price.regular`, `price.promo`, `aisle`, `stockLevel`. `limit` is clamped to 1-50 (default 10) |
| `POST /cart` | $0.005 | Body `{"items":[{"query":"milk","quantity":2}],"locationId":"..."}` (1 to 50 items, each with `query` or `upc`). Returns `{source, cartId, lines[], summary}` with substitutions, `subtotal`, `estimatedTax` and `estimatedTotal` |
| `GET /health` | free | Liveness, active data source, configured rails |
| `GET /.well-known/x402` | free | Machine-readable discovery manifest |

Every paid route returns the purchased artifact in the 200 body, with the payment under `payment` (its `transaction` is `null` because the route settles after answering; the hash is in the `PAYMENT-RESPONSE` header). Cart rules, from `src/service.ts`: quantity is clamped to 1-99; the first search hit is used; a `upc` that is not found is replaced by the closest hit and flagged `substituted`; an out-of-stock first hit is replaced by the next in-stock candidate; items with no match stay in the cart as `matched: null` with a zero line total; tax is a flat 6.5% estimate, not store-specific. Full reference: [docs/api.md](docs/api.md), [openapi.json](openapi.json), [skill.md](skill.md).

## Payment rails

The service speaks x402 v2. A paid route answers an unpaid request with `402`: the `PaymentRequired` object goes out in the `PAYMENT-REQUIRED` header (base64) and as the body, with an `accepts[]` of USDC on Base (EIP-3009) and USDC on Solana (SPL transfer), CAIP-2 network ids and the price in `amount`. The client picks one and retries with the `PAYMENT-SIGNATURE` header; the settlement comes back in `PAYMENT-RESPONSE`. What the code does (`src/payments.ts`, `src/x402.ts`):

- **Both rails default to testnets.** Base defaults to Base Sepolia (`eip155:84532`); `NETWORK=base` switches to Base mainnet (`eip155:8453`). Solana follows `NETWORK`: Devnet (`solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1`) with Base Sepolia, mainnet (`solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp`) with Base. `SOLANA_NETWORK` overrides it.
- **One facilitator settles both rails.** `FACILITATOR_URL` defaults to `https://x402.org/facilitator` when both rails are testnets (it settles only Base Sepolia and Solana Devnet) and to `https://facilitator.payai.network` otherwise (free, no key). At startup the server reads the facilitator's `/supported` list and leaves out any rail it cannot settle, with a log line.
- **The Solana fee payer comes from the facilitator.** The 402's Solana entry carries `extra.feePayer` as the facilitator publishes it for that network, so it always matches the network served. The buyer needs USDC but no SOL.
- The pay-to addresses default to public receive addresses of the suite, not yours. Set `PAY_TO_ADDRESS` and `SOLANA_PAY_TO_ADDRESS` before you expose the server (the startup banner prints a note while a default is in use). `GET /.well-known/x402` lists the rails the running server accepts.

**You are charged only for answers below 400.** The paywall verifies the payment, runs the route, and settles only if the route answered below 400. So `GET /products` without `q` (400), `POST /cart` with a bad body (400), a malformed item that throws, or a Kroger outage (502) are not charged. If settlement fails, you get a 402 instead of the artifact.

## Configuration

Copy `.env.example` to `.env`. Everything is optional.

| Variable | Default | Meaning |
|---|---|---|
| `PAY_TO_ADDRESS` | suite public Base address | USDC receive address on Base |
| `SOLANA_PAY_TO_ADDRESS` | suite public Solana address | USDC receive address on Solana |
| `NETWORK` | `base-sepolia` | `base-sepolia` or `base`, or a CAIP-2 id (`eip155:84532`, `eip155:8453`) |
| `SOLANA_NETWORK` | follows `NETWORK` (Devnet with Base Sepolia, mainnet with Base) | `devnet` or `mainnet-beta`, or a CAIP-2 id |
| `FACILITATOR_URL` | `https://x402.org/facilitator` on testnets, `https://facilitator.payai.network` on mainnet | One facilitator for both rails; the Solana fee payer comes from its `/supported` list |
| `SOLANA_RPC_URL`, `SOLANA_DEVNET_RPC_URL` | public RPCs | Used by the browser checkout helpers |
| `KROGER_CLIENT_ID`, `KROGER_CLIENT_SECRET` | unset | Both set: live Kroger data. Otherwise fixtures |
| `KROGER_BASE_URL` | `https://api.kroger.com/v1` | Kroger API host override |
| `PUBLIC_BASE_URL` | request host | Origin used in the 402 `resource` field |
| `PORT` | `4021` | Listen port |

The Kroger client-credentials token (scope `product.compact`) is fetched on demand and cached until one minute before expiry. There is no signing secret in this service.

## Human checkout

For a browser checkout, [`@three-ws/x402-payment-modal`](https://www.npmjs.com/package/@three-ws/x402-payment-modal) reads the 402 challenge and drives connect, sign and settle for both rails (Phantom on Solana, an injected wallet on Base). Wallets that sign serialized transactions can use the helpers mounted at `POST /api/x402-checkout?action=prepare|encode`.

## For AI agents

- [skill.md](skill.md): the agent-facing contract with every endpoint, price, schema and the payment steps.
- [/.well-known/x402](public/.well-known/x402): discovery manifest served by the app, readable by indexers such as [x402scan.com](https://x402scan.com) and [agentic.market](https://agentic.market) once the service is deployed publicly.
- [examples/mcp-tool.md](examples/mcp-tool.md): expose the service as an MCP tool for Claude.
- [examples/agent-client.ts](examples/agent-client.ts): a paid call with `@x402/fetch`. Coding agents: see [AGENTS.md](AGENTS.md).

## FAQ

### What is x402-grocery?

A TypeScript Express server that searches grocery products and prices carts, and charges per call over x402. It ships with a 30-product fixture catalog and switches to the live Kroger Products API when you provide Kroger developer credentials.

### Is the data real?

Only with `KROGER_CLIENT_ID` and `KROGER_CLIENT_SECRET` set. Otherwise it is fixture data, and every response says so in the `source` field (`fixture` or `kroger`).

### How much does it cost?

$0.002 per product search and $0.005 per cart, in USDC (the `PRICES` constant in `src/server.ts`). `/health` and `/.well-known/x402` are free.

### Which chains work?

USDC on Base (Base Sepolia, `eip155:84532`, by default; `NETWORK=base` for mainnet) and on Solana (Devnet by default; mainnet when `NETWORK=base`), through one facilitator. Any x402 v2 client works, for example `@x402/fetch` as used in `examples/agent-client.ts`; v1 clients that send `X-PAYMENT` get a 402 asking them to upgrade.

### Am I charged if my request is invalid or Kroger is down?

No. The server verifies the payment, runs the route, and settles only if it answered below 400, so a 400 or a 502 is not charged.

### Does it place an order or fill a Kroger cart?

No. `POST /cart` only searches and prices. It returns a list with totals and an estimated 6.5% tax, and it never writes to Kroger.

### How do I get Kroger credentials?

Create a free developer account at [developer.kroger.com](https://developer.kroger.com), then put the client id and secret into `.env`. The server requests the `product.compact` scope.

### Is it published to npm?

No. Run it from a clone. The repo also ships a Claude Code plugin with a shopping skill in `plugins/x402-grocery`.

## Docs

Site: <https://nirholas.github.io/x402-grocery/>. [Tutorial](docs/tutorial.md), [API reference](docs/api.md), [For agents](docs/agents.md). Part of the [x402 Suite](https://github.com/nirholas/x402-suite).

## Support

nichxbt@gmail.com or open an [issue](https://github.com/nirholas/x402-grocery/issues).

## License

[Apache-2.0](LICENSE)

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/x402-grocery&type=Date)](https://www.star-history.com/#nirholas/x402-grocery&Date)

<!-- three.ws:growth -->
## Support the project

If x402-grocery saves you time, **[star it on GitHub](https://github.com/nirholas/x402-grocery)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=x402-grocery%3A%20Real%20grocery%20product%20search%20and%20cart%20building%20over%20the%20Kroger%20API%2C%20priced%20per%20operation&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fx402-grocery) · [Share on Bluesky](https://bsky.app/intent/compose?text=x402-grocery%3A%20Real%20grocery%20product%20search%20and%20cart%20building%20over%20the%20Kroger%20API%2C%20priced%20per%20operation%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fx402-grocery) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fx402-grocery) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fx402-grocery&t=x402-grocery%3A%20Real%20grocery%20product%20search%20and%20cart%20building%20over%20the%20Kroger%20API%2C%20priced%20per%20operation) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fx402-grocery&title=x402-grocery%3A%20Real%20grocery%20product%20search%20and%20cart%20building%20over%20the%20Kroger%20API%2C%20priced%20per%20operation)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/x402-grocery` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/x402-grocery/issues) or [start a discussion](https://github.com/nirholas/x402-grocery/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/x402-grocery)](https://github.com/nirholas/x402-grocery/graphs/contributors)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
