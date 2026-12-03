# Deployment guide

## Network configuration

- X Layer testnet: chain ID 1952 (`0x7a0`).
- X Layer mainnet: chain ID 196.

The checked-in Foundry sample targets testnet. The Worker/dashboard fallback chain ID is mainnet (196); explicitly configure 1952 for testnet use.

## Solidity deployment scripts

The Foundry workspace contains `script/Deploy.s.sol` with two script contracts:

- `DeployPolicyCircuit`
- `DeployAgentContainer`

Both read `PRIVATE_KEY` and optionally `OWNER_ADDRESS`. The script source is not, by itself, a complete deployment runbook: confirm constructor/configuration requirements and deploy the contracts in the intended order before broadcasting.

Compile and test first:

```sh
cd foundry
forge fmt --check
forge build
forge test -vvv
```

Do not run a deployment command against mainnet until the target chain, deployer, owner, constructor inputs, deployment order, resulting addresses and verification plan have been reviewed.

## Cloudflare Worker configuration

The Worker entry point is `server/index.js`; `wrangler.toml` configures the Worker name, entry point, D1 binding and static asset directory.

Set secrets through Cloudflare's secret-management interface (not committed files):

- `ADMIN_PASSWORD` — unlocks the owner control plane.
- `SIGNER_URL` — HTTPS endpoint for the external signer.
- `SIGNER_TOKEN` — authentication token for the signer.
- `RELAYER_ADDRESS` — expected authorized relayer identity.
- `RPC_URL` — X Layer RPC endpoint.
- `DAEMON_SECRET` — authenticates external scheduler calls to `/api/tick`.
- `APP_ORIGINS` — comma-separated browser origins allowed to call the API.
- `PRICE_URL` — optional market-data JSON endpoint.

The source comments specify a cron trigger every minute, or an external scheduler calling `POST /api/tick` with the `x-daemon-secret` header.

## Critical signer prerequisite

The external signer service and its independent restrictions are not delivered as a deployed service by this repository. Do not treat a generic signer endpoint as sufficient. It must independently enforce chain ID, destination container, zero outer value, calldata, gas/fee bounds, authentication and audit restrictions. The current security status marks M-01 open until this is implemented, deployed and operationally verified.

## Post-deployment verification

Check the intended chain ID, deployed bytecode, contract ownership, policy configuration, relayer authorization, Worker health/status/evidence endpoints, D1 schema and a controlled transaction receipt. Do not infer deployment success from a successful build or script invocation alone.
