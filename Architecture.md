# System Architecture

Takt separates **settlement security (L1)** from **high-frequency micro-payments (L2)** and **agent communication (L3)** to avoid the signature-bloat problem of post-quantum cryptography.

| Layer | Components | Stack | Responsibility |
| :--- | :--- | :--- | :--- |
| **Layer 3 (AI Gateway)** | `takt402`, `takt-mcp`, `settlement-adapter` | TypeScript / Node.js | HTTP 402 billing, DoS & idempotency guards, MCP tools, dual-rail routing |
| **Layer 2 (Payment Channel)** | `@takt/hashchain`, `TaktHashchainChannel.sol` | TypeScript & Solidity | `keccak_256` hash-chain generation & `< 1 ms` pay-per-chunk verification |
| **Layer 1 (Settlement)** | `takt-core`, `takt-node` | Rust | `ML-DSA-65` verification, `u128` state machine, CPU PoW consensus, P2P & JSON-RPC |

## Why Hash-Chains for Layer 2?
An `ML-DSA-65` public key + signature is **~5.2 KB** (~50x larger than ECDSA). Putting every sub-cent AI API call on L1 would bloat the chain immediately.

1. **Open:** The client generates a secret $h_N = \text{CSPRNG}(32\text{B})$, hashes it $N$ times via `keccak_256` to get the root $h_0$, and locks a deposit on-chain with a single `OpenChannel` transaction.
2. **Stream:** For each data/token chunk, the client sends the next 32-byte preimage ($h_1, h_2, \dots$) in the HTTP header. The provider verifies `keccak_256(h_k) == h_{k-1}` in microseconds—no signature required and 256-bit Grover-resistant.
3. **Settle:** When finished, the provider submits only the latest preimage $h_k$ in a recipient-signed `CloseChannel` transaction. Spent funds go to the provider; unspent funds (`deposit - spent`) are atomically refunded to the client.

## Monorepo Layout
```text
takt-protocol/
├── core/
│   ├── takt-core/          # Rust: ML-DSA-65, u128 state machine, canonical binary codec
│   └── takt-node/          # Rust: P2P networking, CPU PoW miner, sled storage, JSON-RPC 2.0
├── packages/
│   ├── hashchain/          # TS: keccak_256 N-step hash-chain generator & verifier
│   ├── settlement-adapter/ # TS: Dual-rail adapters (RealTaktL1, MockTaktL1, BaseUsdc)
│   ├── takt402/            # TS: HTTP 402 middleware (maxStepDelta + idempotency cache)
│   ├── takt-mcp/           # TS: Official MCP server (5 agent tools)
│   └── contracts/          # Solidity: Base Sepolia hash-chain & experimental wTAKT contracts
├── apps/
│   ├── demo-provider-agent/
│   └── demo-client-agent/
└── docs/
    └── MASTER_SPEC_v1.3.txt
