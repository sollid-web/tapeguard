# Testing and verification

## JavaScript regression suite

Run from the repository root:

```sh
npm test
```

This executes `node --test server/*.test.js`. The test files cover Worker/server behavior; inspect the current test files to determine the exact assertions present in a given revision.

## Solidity checks

Run from `foundry/`:

```sh
forge fmt --check
forge build
forge test -vvv
```

The Foundry workspace is configured for Solidity 0.8.24, optimizer runs 200 and 256 fuzz runs.

## What passing tests establish

- A passing JavaScript suite establishes the assertions exercised by the checked-in server tests.
- A passing Foundry suite establishes the assertions exercised against the checked-in Solidity contracts and test harness.
- Neither suite proves that Cloudflare secrets, D1 migrations, the external signer, RPC provider, deployed bytecode or live relayer permissions are correctly configured.

## Deployment verification checklist

Before enabling a live environment, independently verify:

1. RPC chain ID matches the intended environment (1952 testnet or 196 mainnet).
2. The deployed contract addresses and bytecode match the intended source/build.
3. The owner, policy settings, target/function allowlists, pause state and relayer authorization match the approved configuration.
4. The external signer enforces transaction restrictions independently of the Worker.
5. Worker secrets and CORS origins are configured in Cloudflare.
6. D1 schema/migrations and operational endpoints are healthy.
7. A controlled transaction is verified from its receipt and resulting on-chain state.

See [SECURITY.md](../SECURITY.md) for the current unresolved signer finding.
