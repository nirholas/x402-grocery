# Tutorial - x402-grocery

From `git clone` to a paid call returning a real artifact, then to mainnet.

## 1. Install

```bash
git clone https://github.com/nirholas/x402-grocery
cd x402-grocery
npm install
```

Node `^22.20.0 || >=24.5.0` is required (see `engines` in `package.json`).

## 2. Configure (optional)

```bash
cp .env.example .env
```

Every value already has a working default, so you can skip this entirely. The two you'll eventually want to change:

```bash
PAY_TO_ADDRESS=0xYourEvmAddress            # where USDC on Base lands
SOLANA_PAY_TO_ADDRESS=YourSolanaAddress    # where USDC on Solana lands
```

Left unset, the server uses the suite's own receive addresses and says so on startup:

```
note: using suite default payTo — set PAY_TO_ADDRESS/SOLANA_PAY_TO_ADDRESS to receive funds yourself
```

### Live Kroger data (optional)

Sign up at [developer.kroger.com](https://developer.kroger.com), create an application, and add:

```bash
KROGER_CLIENT_ID=your-client-id
KROGER_CLIENT_SECRET=your-client-secret
```

`source` in every response flips from `"fixture"` to `"kroger"`. Leave them out and the fixture catalog answers instead - same schema, deterministic results.

## 3. Run the server

```bash
npm run dev
```

```
x402-grocery listening on http://localhost:4021
  data source: fixture
  payment rails:
    evm     eip155:84532                             → 0x40252CFDF8B20Ed757D61ff157719F33Ec332402
    solana  solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1  → WwwuGbqHrwF5RG89KhUbmRWEvjnRH9k5kVM5p7T3WwW
    facilitator: https://x402.org/facilitator
  paid routes:
    GET /products            $0.002
    POST /cart               $0.005
  free routes: GET /health, GET /.well-known/x402
```

Check it's alive - `/health` is free:

```bash
curl -s http://localhost:4021/health
```

## 4. Your first 402

Call a paid route with no payment:

```bash
curl -i 'http://localhost:4021/products?q=whole%20milk'
```

You get `HTTP/1.1 402 Payment Required` with a `PAYMENT-REQUIRED` header (base64) and the same object as the body, listing **both** rails:

```json
{
  "x402Version": 2,
  "error": "PAYMENT-SIGNATURE header is required",
  "resource": {
    "url": "http://localhost:4021/products",
    "description": "Grocery product search: prices, promos, package size, aisle and stock level",
    "mimeType": "application/json",
    "serviceName": "x402-grocery"
  },
  "accepts": [
    {
      "scheme": "exact",
      "network": "eip155:84532",
      "amount": "2000",
      "asset": "0x036CbD53842c5426634e7929541eC2318f3dCF7e",
      "payTo": "0x40252CFDF8B20Ed757D61ff157719F33Ec332402",
      "maxTimeoutSeconds": 120,
      "extra": {
        "name": "USDC",
        "version": "2"
      }
    },
    {
      "scheme": "exact",
      "network": "solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1",
      "amount": "2000",
      "asset": "4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU",
      "payTo": "WwwuGbqHrwF5RG89KhUbmRWEvjnRH9k5kVM5p7T3WwW",
      "maxTimeoutSeconds": 120,
      "extra": {
        "feePayer": "<the facilitator's fee payer>"
      }
    }
  ],
  "extensions": { "bazaar": { "info": { "input": { … }, "output": { … } }, "schema": { … } } }
}
```

Read it as: *"pay $0.002 of USDC to one of these two addresses, on whichever chain you prefer, then ask again."* `amount` is in atomic units - USDC has 6 decimals, so `"2000"` is `$0.002`. Networks are CAIP-2 ids: `eip155:84532` is Base Sepolia and `solana:EtWTRABZaYq6iMfeYKouRu166VU2xqa1` is Solana Devnet, the defaults. `extensions.bazaar` tells an agent how to call the route and what comes back.

## 5. Pay for it

### EVM (Base) - `@x402/fetch`

The included client does the whole dance. Give it a funded key:

```bash
# A Base Sepolia key with testnet USDC. Faucet: https://faucet.circle.com
export PRIVATE_KEY=0xYourTestnetPrivateKey
npm run client
```

`wrapFetchWithPayment` from the official `@x402/fetch` client catches the 402, reads the `PAYMENT-REQUIRED` header, signs an EIP-3009 USDC authorization for the amount quoted, and replays the request with the `PAYMENT-SIGNATURE` header. You never write the retry loop.

The server verifies the payment, runs the route, and settles only if it answered below 400, so a bad request or an upstream error costs nothing.

### Solana

A Solana wallet signs a serialized SPL transfer rather than typed data, so the server exposes two helpers:

```bash
# 1. Ask for the transaction that satisfies the Solana accept
curl -s -X POST 'http://localhost:4021/api/x402-checkout?action=prepare' \
  -H 'content-type: application/json' \
  -d '{"accept": <the solana entry from the 402 body>, "buyer": "<your base58 pubkey>"}'
# → { "tx_base64": "...", "recent_blockhash": "..." }

# 2. Sign tx_base64 with your wallet, then wrap it into a PAYMENT-SIGNATURE value
curl -s -X POST 'http://localhost:4021/api/x402-checkout?action=encode' \
  -H 'content-type: application/json' \
  -d '{"accept": <same accept>, "signed_tx_base64": "<signed>", "resource_url": "<resource.url from the 402>"}'
# → { "x_payment": "..." }
```

Then retry the original request with `PAYMENT-SIGNATURE: <x_payment>`. In a browser, [`@three-ws/x402-payment-modal`](https://www.npmjs.com/package/@three-ws/x402-payment-modal) does all of this from a single `<button>`.

## 6. Read the artifact

```json
{
  "source": "fixture",
  "query": "whole milk",
  "locationId": "01400376",
  "count": 2,
  "products": [
    {
      "productId": "0001111041700",
      "upc": "0001111041700",
      "description": "Kroger Vitamin D Whole Milk",
      "brand": "Kroger",
      "category": "Dairy",
      "size": "1 gal",
      "price": {
        "regular": 3.79,
        "promo": 3.29
      },
      "aisle": "Dairy",
      "stockLevel": "HIGH"
    },
    {
      "productId": "0007084300001",
      "upc": "0007084300001",
      "description": "Horizon Organic Whole Milk",
      "brand": "Horizon Organic",
      "category": "Dairy",
      "size": "64 fl oz",
      "price": {
        "regular": 5.49,
        "promo": null
      },
      "aisle": "Dairy",
      "stockLevel": "HIGH"
    }
  ],
  "payment": {
    "success": true,
    "rail": "evm",
    "network": "eip155:84532",
    "transaction": null,
    "payer": "0xA11ce…",
    "amount": "2000",
    "asset": "0x036CbD53842c5426634e7929541eC2318f3dCF7e",
    "resource": "http://localhost:4021/products"
  }
}
```

Two things to notice:

- **The artifact is in the body.** There's no job id to poll and no webhook to wait for - the thing you paid for is right there.
- **`payment` is your receipt.** It says which rail you paid on, who paid, and how much. The route settles only after answering, so `transaction` is `null` here: the transaction hash or signature is in the `PAYMENT-RESPONSE` header (`{ success, transaction, network, payer }`). Log it; it's your proof of purchase.

`source` tells you which catalog answered. On fixtures the `cartId` is derived from a hash of your request, so the same shopping list always produces the same cart id - handy for tests.

## 7. Go to mainnet

Testnet USDC is fine for development. For real money:

```bash
NETWORK=base                                   # Base mainnet; Solana follows (mainnet)
# FACILITATOR_URL defaults to https://facilitator.payai.network on mainnet
# (x402.org settles only Base Sepolia and Solana Devnet)
SOLANA_RPC_URL=https://your-dedicated-rpc      # the public RPC is rate-limited
PAY_TO_ADDRESS=0xYourEvmAddress
SOLANA_PAY_TO_ADDRESS=YourSolanaAddress
```

Then deploy anywhere that runs Node, set `PUBLIC_BASE_URL` to your public origin so the 402 `resource` field is right, and submit that origin to [x402scan.com](https://x402scan.com) / the x402 Bazaar / [agentic.market](https://agentic.market) - they read `/.well-known/x402` and list you automatically.

## Next

- [API reference](api.md) - every parameter and response field
- [For AI agents](agents.md) - discovery, MCP, and the skill.md contract
- [`examples/curl.md`](https://github.com/nirholas/x402-grocery/blob/main/examples/curl.md) - the raw HTTP walkthrough
