# RAILS — per-rail conformance map (honest self-certification)

This is the code-verified state of the cypherpunk2048 projects as of June 2026. Every row is what the
software *actually runs* — not what it aspires to. Tiers per `STANDARD.md §4`.

## Summary

| Rail / system | Signature today | Symmetric/hash | Custody | Tier | PQC path |
|---|---|---|---|---|---|
| **Algorand / PARSEC** | ed25519 (today) → **Falcon/FN-DSA** capable | AES-256-GCM, SHA-512 | client-side, per-connection | **Tier-Q (target)** | Falcon LogicSig accounts + state-proof anchoring — *live primitive on Algorand* |
| **EVM** (openagents/bankoneth: iNFT, ENS, ARC) | secp256k1 ECDSA (EIP-712/191) | AES-256-GCM, SHA-256 | client-side wallet | **Tier-A** | pluggable verifier → Falcon/ML-DSA via account abstraction |
| **bankon-vault / shadow-overlord** | secp256k1 (admin sig) | **AES-256-GCM + HKDF-SHA512** (Grover-survivable) | client-signs; vault holds encrypted | **Tier-A** | hybrid (ed25519/secp256k1 + Falcon) admin signature |
| **Solana** (PARSEC) | ed25519 | AES-256-GCM | client-side, per-connection | **Tier-C** | await Solana PQC (Winternitz/PQ roadmap) |
| **Arweave** (PARSEC) | RSA-4096 | AES-256-GCM | client-side | **Tier-C** | RSA → PQC signature migration |
| **Conclave / AXL mesh** | ed25519 transport | SHA-256 | per-member keypair | **Tier-C** | hybrid transport keys |

## Algorand / PARSEC — Tier-Q flagship (the place PQ is real now)

**Why Algorand is the rail.** Algorand introduced **State Proofs** (Falcon-signed compact certificates
attesting ledger state every 256 rounds) in 2022 — quantum-secure *history/finality*. In **November
2025** Algorand executed the world's **first post-quantum mainnet transaction**: a LogicSig account
verifying a **Falcon (FN-DSA)** signature over the transaction ID, giving quantum-resistant *accounts*
with no protocol change, plus a public **Falcon Signatures CLI**. (Consensus block-proposal/voting is
still ed25519; this is account-level + state-level PQ, which is exactly what a sovereign wallet needs.)

**PARSEC's conformance.** PARSEC is a client-side, open-source wallet that already holds **per-connection
keypairs** with zeroization after signing — it satisfies §3 (sovereignty) today. It is **not yet Tier-Q**
because it signs ed25519. **Required path to Tier-Q (the flagship deliverable, Algorand track — NOT
ETHGlobal):**
1. Add a **Falcon (FN-DSA) keypair per connection**, client-side, open-source.
2. Spend from a **Falcon LogicSig account** (the Nov-2025 pattern) so accounts are quantum-resistant.
3. **Anchor** session/identity commitments to Algorand **State Proofs** for quantum-secure finality.
4. Run **hybrid** (ed25519 + Falcon) through the transition; label honestly until step 2 ships.

PARSEC is itself the sovereign, quantum-resistant wallet that **modularly attaches to external
(non-sovereign) wallets**, each connection carrying its own client-side key — the reference shape of §3.

## EVM — Tier-A (crypto-agile, PQ-ready, honestly labeled)

The openagents/bankoneth contracts (canonical iNFT `contracts/inft7857/`, ENS subname registrar, ARC
agent economy, the gate/vault) sign and verify with **secp256k1 ECDSA** (EIP-712 vouchers, EIP-191
challenges, ERC-1271). This is **Shor-breakable** and **MUST NOT** be called quantum-resistant.

It **is** crypto-agile, which is the Tier-A bar:
- The iNFT transfer proof is verified by a **pluggable `IERC7857DataVerifier`** with an explicit
  `OracleType { TEE, ZKP }` enum (`contracts/inft7857/bankon_inft_oracle.sol`). **This is the swap
  point**: a future `bankon_inft_oracle_pqc` (Falcon/ML-DSA verification, or a STARK proof-of-Falcon
  to bound gas) drops in behind the same interface — the iNFT only knows `verifier()`.
- Account-level signature agility arrives on Ethereum via **account abstraction** — ERC-4337 today,
  EIP-7702 set-code accounts, and **native AA (EIP-8141)** under consideration for the **Hegotá** fork
  (H2 2026); the EF Post-Quantum team targets core PQC infra ~2029. Conforming EVM accounts MAY become
  smart accounts whose verifier is a PQC scheme.
- Value-bearing state **SHOULD** lean on **hash-based commitments** (SHA-256 Merkle roots, content
  addressing) which are Grover-survivable — and **MAY anchor** to Algorand State Proofs over the x402
  rail for cross-chain PQ finality without on-chain EVM PQC.

**EVM self-cert:** *Tier-A — crypto-agile, post-quantum-upgrade-ready; secp256k1 today; PQC via a
pluggable verifier + account abstraction; symmetric/hash core conforming.* Never "PQ today."

## bankon-vault — Tier-A (strong symmetric core, weak signature link)

The vault's confidentiality core — **AES-256-GCM + HKDF-SHA512**, PBKDF2-600k / Argon2id — is
**Grover-survivable** and conforming unchanged. The **weak link is the secp256k1 admin signature**
(shadow-overlord challenge → EIP-191 recover). Path: a **hybrid admin signature** (classical + Falcon)
and/or moving the admin gate behind a Tier-Q Algorand LogicSig. The encrypted secrets themselves are
not signature-dependent and survive the transition.

## Tier-C rails (transition required)

- **Solana** (ed25519) and **Arweave** (RSA-4096) in PARSEC: classical, sovereign custody, awaiting
  each chain's PQC path; label Tier-C with the transition note above.
- **Conclave / AXL** ed25519 transport keys: add hybrid transport keys; the mesh's value commitments
  should be hash-based.
