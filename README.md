# CP2048-QR — the cypherpunk2048 Quantum-Resistance Standard

**Version:** `CP2048-QR-1` (June 2026; rail map and status refreshed December 2026) · **Status:** Draft · **License:** Apache-2.0 / CC0
**Canonical home:** github.com/cypherpunk2048

> *Code is law. Keys are identity. Verification replaces trust.* — and trust, to survive the next
> three hundred years of financial interaction, must survive the quantum transition.

## Why this standard exists

The original cypherpunk2048 baseline mandates **classical** cryptography — "RSA-2048 / ECC
equivalent," AES-256, SHA-256/3, a 112-bit symmetric-equivalent floor. That floor was honest for its
time and remains correct for *symmetric* primitives. It is **not** sufficient for *signatures and
key-exchange* once a cryptographically-relevant quantum computer (CRQC) exists: Shor's algorithm
breaks RSA, ECDSA (secp256k1), and EdDSA (ed25519) outright. A standard that means to govern money
across centuries cannot leave its identity layer Shor-breakable.

`CP2048-QR` **upgrades the cypherpunk2048 baseline** from "strong classical" to **crypto-agile,
hybrid, post-quantum-capable** — without pretending the work is finished. Its first principle is
**honesty**: a system is labeled by what it actually runs, never by what it aspires to. There is no
"quantum-resistant" badge for an ECDSA key.

## What it requires (one paragraph)

Every conforming system MUST be **crypto-agile** (its signature scheme is swappable, not hard-wired),
SHOULD offer a **NIST PQC** signature path (ML-DSA / FN-DSA-Falcon / SLH-DSA), SHOULD run **hybrid**
(classical + PQC) through the transition, MUST keep symmetric crypto at AES-256 + SHA-512/SHA-3, and
MUST hold **each connection's private key + signature on the client, in open-source code, with no
server custody** — one key per connection, never a shared escrow. Each system declares a **conformance
tier** (`Tier-Q` quantum-native / `Tier-A` crypto-agile-PQ-ready / `Tier-C` classical-legacy) and
labels itself truthfully.

## The documents

| File | Contents |
|---|---|
| [`STANDARD.md`](STANDARD.md) | The normative spec: threat model, requirements (MUST/SHOULD/MAY), the sovereignty model, conformance tiers, naming. |
| [`RAILS.md`](RAILS.md) | The honest per-rail conformance map: Algorand/PARSEC (Tier-Q flagship), EVM (Tier-A), the Bitcoin vault (Tier-C base signature, post-quantum custody around it), Solana/Arweave/vault/Conclave. Every row is dated. |
| [`ROADMAP.md`](ROADMAP.md) | The migration path and the 300-year arc. |
| [`REFERENCES.md`](REFERENCES.md) | Verifiable citations (NIST FIPS, Algorand PQ, Ethereum PQC roadmap). |

## Honest status, today (December 2026)

- **Quantum-native (Tier-Q) is reachable now on Algorand, at the account layer.** State Proofs have been
  Falcon-signed since 2022; the first post-quantum *mainnet transaction* (Falcon via LogicSig) was
  November 2025; and **native Falcon-1024 accounts are live** since consensus v42 (2026), opt-in.
  Algorand's consensus voting is still classical. PARSEC is the cypherpunk2048 flagship for Tier-Q:
  Falcon per-connection keypairs on native post-quantum accounts, anchored to state proofs. **It has
  not shipped that yet** and still signs ed25519.
- **EVM is Tier-A** — secp256k1 today, but crypto-agile via account abstraction (the swap point is a
  pluggable verifier). It is **PQ-ready, not PQ**, and is labeled exactly that. EIP-8141, the native
  account-abstraction proposal, now carries a hash-based post-quantum verifier in its draft and is
  scheduled for the Hegotá upgrade; it is not live.
- **Bitcoin is Tier-C at the signature**, by consensus, and no wallet can change that. The work that
  can be done now is around the signature, and it has started: hybrid ML-KEM-768 custody and ML-DSA
  approval ship in the BANKON BTC WaaS vault (a diagnostics build, pending audit).
- **No cypherpunk2048 rail has reached Tier-Q.** Post-quantum primitives now protect custody, approval
  and key backup in places; no signature path a project runs is post-quantum yet. This standard is the
  contract that gets us there — and the discipline that stops us from claiming we already arrived.

A plain-language guide to this standard, with the evidence and a guide to the codebases:
**[cypherpunk.pythai.net](https://cypherpunk.pythai.net/)**.
