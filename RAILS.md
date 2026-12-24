# RAILS — per-rail conformance map (honest self-certification)

This is the state of the cypherpunk2048 projects as of **December 2026** (first certified June 2026,
refreshed 24 December 2026). Every row is what the software *actually runs* — not what it aspires to.
Tiers per `STANDARD.md §4`. The last column says when each row was last checked; a row marked June 2026
was not re-verified in this refresh and stands as first certified.

## Summary

| Rail / system | Signature today | Symmetric/hash | Custody | Tier | PQC path | Checked |
|---|---|---|---|---|---|---|
| **Algorand / PARSEC** | ed25519 (today) → **Falcon-1024** native accounts available on the rail | AES-256-GCM, SHA-512 | client-side, per-connection | **Tier-Q (target)** — Tier-C on signatures until Falcon signing ships | native Falcon-1024 accounts (consensus v42+) + state-proof anchoring — *live on Algorand mainnet* | Dec 2026 |
| **EVM** (openagents/bankoneth: iNFT, ENS, ARC) | secp256k1 ECDSA (EIP-712/191) | AES-256-GCM, SHA-256 | client-side wallet | **Tier-A** | pluggable verifier → Falcon/ML-DSA via account abstraction; EIP-8141 proof frames once live | Jun 2026 (rail facts Dec 2026) |
| **bankon-vault / shadow-overlord** | secp256k1 (admin sig) | **AES-256-GCM + HKDF-SHA512** (Grover-survivable) | client-signs; vault holds encrypted | **Tier-A** | hybrid (ed25519/secp256k1 + Falcon) admin signature | Jun 2026 |
| **bankon-vault in BANKON BTC WaaS** (Bitcoin) | secp256k1 ECDSA / Schnorr — **Bitcoin consensus** | AES-256-GCM, HKDF-SHA512, PBKDF2-SHA512 600k | client-side, no escrow, zeroized | **Tier-C** for Bitcoin signing, by necessity | around the signature, shipped: **ML-KEM-768 hybrid custody**, **ML-DSA** identity + N-of-M approval; Falcon POC. Diagnostics build, pending audit | Dec 2026 |
| **Solana** (PARSEC) | ed25519 | AES-256-GCM | client-side, per-connection | **Tier-C** | await Solana PQC (Winternitz/PQ roadmap) | Jun 2026 |
| **Arweave** (PARSEC) | RSA-4096 | AES-256-GCM | client-side | **Tier-C** | RSA → PQC signature migration | Jun 2026 |
| **Conclave / AXL mesh** | ed25519 transport | SHA-256 | per-member keypair | **Tier-C** | hybrid transport keys | Jun 2026 |

**No rail has moved up a tier since June 2026.** What changed is the ground under two of them: Algorand
now has native post-quantum accounts, and the Bitcoin vault now ships post-quantum custody and approval
around a signature it cannot change.

## Algorand / PARSEC — Tier-Q flagship (the place PQ is real now)

**Why Algorand is the rail.** Three layers, at three different stages:

- **History / finality — since 2022.** **State Proofs**: Falcon-signed compact certificates attesting
  ledger state every 256 rounds.
- **Accounts — native since consensus v42 (2026).** The November 2025 first post-quantum mainnet
  transaction used a LogicSig account verifying a Falcon signature. That pattern is now superseded:
  go-algorand PR #6639 ("txn: native PQ accounts", merged 10 July 2026) added a `pqsig` signature
  envelope and the scheme tag `f1` for **Falcon-1024**, and consensus **v42** sets
  `EnablePQSchemeFalcon1024 = true`. Mainnet reported consensus v43 on 24 December 2026, so native
  Falcon-1024 accounts are **live, opt-in**. A PQ account keeps the 32-byte address format and derives
  from an ordinary-looking 25-word phrase.
- **Consensus — still classical.** Block proposal and voting are ed25519 and the VRF is elliptic-curve.
  A claim of quantum resistance on Algorand **MUST** name the account layer (or state proofs), never
  "the chain".

**PARSEC's conformance.** PARSEC is a client-side, open-source wallet that holds **per-connection
keypairs** with zeroization after signing — it satisfies §3 (sovereignty) today. It is **not yet Tier-Q**:
re-checked against its source in December 2026, it still signs ed25519 on Algorand. **Required path to
Tier-Q (the flagship deliverable, Algorand track — NOT ETHGlobal):**
1. Add a **Falcon-1024 keypair per connection**, client-side, open-source, using the native `f1` scheme.
2. Spend from a **native PQ account** (this replaces the LogicSig step of the June 2026 plan).
3. **Anchor** session/identity commitments to Algorand **State Proofs** for quantum-secure finality.
4. Run **hybrid** (ed25519 + Falcon) through the transition; label honestly until step 2 ships.

**A hazard every Algorand PQ wallet must handle — never cross the readings.** A 25-word phrase carries
32 bytes that are valid both as an ed25519 seed and as PQ master entropy. An Algorand ed25519 address
*is* the public key, so if a PQ master phrase is ever also used as an ordinary account, a quantum
attacker recovers the seed from that address, re-derives the Falcon key, and the Falcon layer is
bypassed. A conforming wallet **MUST** keep PQ master phrases out of ed25519 use and label them. See
[`cypherpunk4096/dmnemonic` `docs/QUANTUM.md`](https://github.com/cypherpunk4096/dmnemonic/blob/HEAD/docs/QUANTUM.md),
which also provides the estate's tooling for these phrases: Falcon-1024 master phrases, Shamir shards,
and an address helper checked against go-algorand's own test vector.

PARSEC is itself the sovereign wallet that **modularly attaches to external (non-sovereign) wallets**,
each connection carrying its own client-side key — the reference shape of §3.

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
  EIP-7702 set-code accounts, and **native AA (EIP-8141)**. As of December 2026 EIP-8141 is a Draft
  **Scheduled for Inclusion in the Hegotá upgrade** (EIP-8081), with no activation date set. Its
  current draft authenticates through **proof frames**, lets an account set a key under any verifier
  and turn its ECDSA key off, and defines a **post-quantum protocol verifier** (leanSPHINCS, a
  stateless hash-based signature). None of it is live. See
  [`cypherpunk2048/standards` `eip.md`](https://github.com/cypherpunk2048/standards/blob/HEAD/eip.md)
  for the reading against these tiers.
- Value-bearing state **SHOULD** lean on **hash-based commitments** (SHA-256 Merkle roots, content
  addressing) which are Grover-survivable — and **MAY anchor** to Algorand State Proofs over the x402
  rail for cross-chain PQ finality without on-chain EVM PQC.
- New contracts **SHOULD** meet [cypherpunk4096 `technical.md` C5](https://github.com/cypherpunk4096/standard/blob/HEAD/technical.md):
  signatures as `bytes`, ERC-1271 honoured, verifier migration behind a published timelock.

**EVM self-cert:** *Tier-A — crypto-agile, post-quantum-upgrade-ready; secp256k1 today; PQC via a
pluggable verifier + account abstraction; symmetric/hash core conforming.* Never "PQ today."

## bankon-vault — Tier-A (strong symmetric core, weak signature link)

The vault's confidentiality core — **AES-256-GCM + HKDF-SHA512**, PBKDF2-600k / Argon2id — is
**Grover-survivable** and conforming unchanged. The **weak link is the secp256k1 admin signature**
(shadow-overlord challenge → EIP-191 recover). Path: a **hybrid admin signature** (classical + Falcon)
and/or moving the admin gate behind a Tier-Q Algorand account. The encrypted secrets themselves are
not signature-dependent and survive the transition.

## bankon-vault in BANKON BTC WaaS — Tier-C base signature, post-quantum around it

[`cypherpunk4096/BANKONBTCWaaS`](https://github.com/cypherpunk4096/BANKONBTCWaaS) is a **diagnostics
build, pending audit**; this row certifies what its code runs, not that it is ready for custody. Its
self-certification is in [`bankon-vault/SECURITY.md`](https://github.com/cypherpunk4096/BANKONBTCWaaS/blob/HEAD/bankon-vault/SECURITY.md).

- **Bitcoin signing — Tier-C, by necessity.** secp256k1 is Bitcoin consensus; no wallet can change it.
  Bitcoin's own proposals (BIP-360, BIP-361) are drafts and add no post-quantum signature yet.
- **Custody — hybrid.** The vault master is `HKDF(classical material ‖ ML-KEM-768 shared secret)`
  (FIPS 203): both layers must fall. A KEM, not a PQC signature, because randomized signatures cannot
  serve as deterministic key-derivation input.
- **Approval — post-quantum.** ML-DSA (FIPS 204) identity keys and an ML-DSA verifier in the policy
  engine, so N-of-M signing approval does not rest on an elliptic curve.
- **Falcon** — proof of concept only.
- **In progress, on branches:** a council ceremony whose share envelopes are sealed under the wallet
  signature **and** ML-KEM-768, closing the harvest-now-decrypt-later hole in a signature-only envelope.

This is the reference pattern for a rail whose base signature cannot move yet: label the base layer
Tier-C, and migrate custody, approval and sealed secrets now.

## Tier-C rails (transition required)

- **Solana** (ed25519) and **Arweave** (RSA-4096) in PARSEC: classical, sovereign custody, awaiting
  each chain's PQC path; label Tier-C with the transition note above.
- **Conclave / AXL** ed25519 transport keys: add hybrid transport keys; the mesh's value commitments
  should be hash-based.

## Change log

- **24 December 2026** — Algorand: native Falcon-1024 accounts (consensus v42+) replace the LogicSig
  pattern as the Tier-Q path; consensus-layer caveat and the crossed-readings hazard added. EVM: EIP-8141
  status and current draft noted. New row and section for bankon-vault in BANKON BTC WaaS. "Checked"
  column added. No tier changed.
- **June 2026** — first certification (CP2048-QR-1).

## Sources for this refresh

- go-algorand PR #6639, "txn: native PQ accounts": https://github.com/algorand/go-algorand/pull/6639
- go-algorand `config/consensus.go` (`v42.EnablePQSchemeFalcon1024 = true`): https://github.com/algorand/go-algorand/blob/master/config/consensus.go
- EIP-8141, Frame Transaction: https://eips.ethereum.org/EIPS/eip-8141
- EIP-8081, Hardfork Meta — Hegotá: https://eips.ethereum.org/EIPS/eip-8081
- BIP-360: https://bip360.org/

Implementers **MUST** re-verify these against the primary sources before relying on them.
