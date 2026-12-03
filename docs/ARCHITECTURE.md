# TapeGuardian architecture

## Scope and network

TapeGuardian is an X Layer agentic wallet system. The checked-in Foundry sample targets X Layer testnet (chain ID 1952); X Layer mainnet is chain ID 196. This document describes the checked-in source architecture, not a claim that every configured contract or external service is deployed and verified.

## System components

- **PolicyCircuit** — on-chain policy engine. It stores owner-configured action limits, daily limits, approved targets/function selectors and pause state. Its `check()` interface is used as a preflight policy decision.
- **AgentContainer** — smart-contract account that holds assets and executes approved calls. It invokes policy checks within the execution path so policy evaluation and the external call are atomic. Sensitive ERC-20 outflow selectors are separately constrained.
- **Cloudflare Worker** — control plane and scheduled daemon in `server/index.js`. It exposes the dashboard/API, stores operational state in D1, evaluates the agent configuration and runs ticks from a cron trigger or authenticated external scheduler.
- **External signer** — separate HTTPS signing boundary. The Worker sends an unsigned transaction to the signer using `SIGNER_URL` and `SIGNER_TOKEN`; it checks the returned relayer identity and raw-transaction encoding before broadcasting through `RPC_URL`. The Worker source no longer derives or signs with a local relayer private key.
- **Dashboard** — static assets served by the Worker. Owner sessions are short-lived and browser origins are restricted through `APP_ORIGINS`.

## Execution lifecycle

1. The scheduled trigger or authenticated `POST /api/tick` invokes the daemon.
2. The daemon reads configured state, balances and market inputs.
3. It simulates the proposed call through `AgentContainer.simulate()` before attempting execution.
4. The on-chain policy and container enforce allowed destinations, selectors, limits and pause state during execution.
5. The Worker requests an external signature, validates the signer response and broadcasts the signed transaction.
6. Operational status and transaction outcomes are exposed through the API/evidence surfaces.

A successful off-chain simulation is a preflight result, not proof of a mined transaction. Confirm execution from the transaction receipt and on-chain state.

## Trust boundaries

| Boundary | Trust assumption | Required control |
|---|---|---|
| Browser → Worker API | Browser is untrusted | Explicit `APP_ORIGINS`, short-lived owner session, authentication/rate controls |
| Scheduler → Worker | Caller may be external | `DAEMON_SECRET` for external tick requests |
| Worker → signer | Worker may be compromised | Authenticated HTTPS, strict signer-side transaction restrictions, signer identity validation |
| Worker → RPC | RPC may fail or return bad data | RPC configuration, transaction/receipt validation and operational monitoring |
| AgentContainer → target | Arbitrary external calls are dangerous | On-chain policy checks and allowlisted targets/selectors |

## Security status and limitations

The external signer implementation and its independent transaction restrictions are not included as a completed, deployed component in this repository. `SECURITY.md` records M-01 as open until that signer and its operational controls are deployed and verified. The source review does not establish production secrets, Cloudflare configuration, D1 schema state or deployed bytecode identity.

## Relevant source locations

- `server/index.js` — Worker entry point, routing, CORS/session boundary and daemon integration.
- `server/engine.js` — configuration, status and execution/tick logic.
- `server/signer.js` — external signer protocol.
- `foundry/contracts/` — Solidity policy and container contracts.
- `foundry/script/Deploy.s.sol` — contract deployment scripts.
- `foundry/test/` — Foundry regression tests.
- `foundry/foundry.toml` — compiler, test and RPC configuration.
