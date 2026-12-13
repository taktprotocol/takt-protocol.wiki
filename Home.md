Welcome to the takt-protocol wiki!
# Takt (`TAKT`) Documentation

**Takt** is an open-source, 100% non-custodial, zero-premine **Post-Quantum Layer-1 digital currency** and **AI-to-AI streaming micro-payment protocol** (`takt402` + `takt-mcp`).

> **Live Public Testnet, Explorer & Faucet:** https://labs.aifast.com.tr/

## Core Design Goals
1. **Post-Quantum From Genesis:** Every L1 transaction uses NIST FIPS 204 `ML-DSA-65` signatures (`1952B` public key, `3309B` signature) and un-truncated 32-byte `SHA3-256` Bech32m addresses (`takt1...`).
2. **Sub-Millisecond AI Micro-Payments:** Individual API chunks never touch L1. Agents open **one** channel, stream thousands of 32-byte `keccak_256` preimages off-chain in `< 1 ms`, and settle on L1 in **one** closing transaction with atomic change refund.
3. **Dual-Rail Settlement:** The HTTP 402 gateway (`takt402`) and MCP server (`takt-mcp`) support both **Rail 1 (Base USDC)** for immediate volatility-free API monetization and **Rail 2 (Takt PQ-L1)** for sovereign, censorship-resistant settlement.
4. **Zero Admin Keys (Takt L1):** No arbitrary minting, no account freezing, no chain pause, and no hidden taxes.

## Wiki Navigation
* **[[Architecture]]** — 3-layer modular design and monorepo layout.
* **[[Protocol-Specification]]** — Consensus math (`u128`), canonical binary signing, and channel rules.
* **[[HTTP-402-and-MCP]]** — `takt402` headers, DoS protection, and `takt-mcp` agent integration.
* **[[Running-a-Node]]** — Building `takt-node`, joining the testnet, and CPU mining.
* **[[FAQ]]** — Security status, tokenomics, and common questions.
