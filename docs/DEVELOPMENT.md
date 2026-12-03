# Development setup

## Requirements

- Node.js with ES module support.
- npm (the root package currently has no runtime dependencies declared).
- Foundry, including `forge`, for Solidity compilation and tests.
- A local copy of the repository.

## JavaScript tests

From the repository root:

```sh
npm test
```

The root package script runs Node's test runner over `server/*.test.js`.

## Solidity workspace

The active checked-in Foundry workspace is `foundry/`:

```sh
cd foundry
forge fmt --check
forge build
forge test -vvv
```

The workspace pins Solidity 0.8.24, optimizer enabled with 200 runs, and fuzz runs set to 256. It uses `contracts/` as source, `test/` as tests and `lib/` for dependencies. The configured RPC alias is `xlayer_testnet`, backed by `X_LAYER_TESTNET_RPC_URL`.

## Configuration

Use `foundry/.env.example` as the configuration template for local Foundry work. Do not commit populated environment files or private keys.

Worker secrets are configured in the Cloudflare Worker environment, not in browser assets:

- `ADMIN_PASSWORD`
- `SIGNER_URL`
- `SIGNER_TOKEN`
- `RELAYER_ADDRESS`
- `RPC_URL`
- `DAEMON_SECRET`
- optional `PRICE_URL`
- `APP_ORIGINS`

See [DEPLOYMENT.md](./DEPLOYMENT.md) for environment semantics and deployment boundaries.

## Development cautions

- Explicitly set chain ID 1952 when testing the Foundry workspace against X Layer testnet. Mainnet is chain ID 196.
- Do not infer that the addresses in the dashboard or README correspond to the currently checked-in Foundry bytecode. Verify deployment receipts and deployed bytecode.
- Do not implement a generic remote signing endpoint. The signer must independently restrict chain, destination, value, calldata, gas/fees, authentication and audit records.
