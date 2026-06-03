# CP2048-QR-1 — Normative Specification

The key words MUST, MUST NOT, SHOULD, SHOULD NOT, MAY are to be interpreted as in RFC 2119.

## 1. Threat model

### 1.1 Adversaries
- **Classical** — bounded by today's compute. Defeated by the existing cypherpunk2048 baseline.
- **HNDL (harvest-now, decrypt-later)** — records ciphertext and signatures *today* to break them when
  a CRQC arrives. This adversary is **active now**; long-lived secrets and on-chain signatures are
  already exposed to it. This is why a 300-year financial standard cannot wait for the CRQC to act.
- **CRQC (cryptographically-relevant quantum computer)** — runs Shor's and Grover's algorithms at
  scale. Horizon uncertain; the standard assumes it WILL exist within the asset-lifetimes it governs.

### 1.2 What breaks vs what survives
| Primitive | Quantum attack | Verdict |
|---|---|---|
| RSA-2048 / RSA-4096 | Shor | **Broken** — public-key recovery |
| ECDSA secp256k1 | Shor | **Broken** — private-key recovery from a public key |
| EdDSA ed25519 | Shor | **Broken** |
| AES-256 | Grover | **Survives** — effective security ~128-bit; retain |
| SHA-256 / SHA-3 / SHA-512 | Grover | **Survives** — retain; prefer ≥256-bit digests |
| HKDF / PBKDF2 / Argon2id (over a strong symmetric core) | Grover | **Survives** — retain |

**Implication:** the danger is almost entirely in **signatures and key-exchange**, not in the
symmetric/hashing core. Migration effort MUST concentrate there.

## 2. Cryptographic requirements

### 2.1 Signatures
- A conforming system **MUST be crypto-agile**: the signature-verification scheme MUST be a swappable
  component (an interface / verifier / account-abstraction module), never hard-wired into the protocol
  it secures.
- A conforming system **SHOULD** provide a **NIST PQC signature** path: ML-DSA (FIPS 204),
  FN-DSA / Falcon (FIPS 206, draft), or SLH-DSA (FIPS 205).
- During the transition a system **SHOULD** run **hybrid** signatures — a classical signature
  (ed25519 / secp256k1) AND a PQC signature over the same payload — so that a break in either scheme
  alone does not forge. A verifier MAY require both, or either, per its risk policy.
- A system **MUST NOT** describe a classical-only signature path as "quantum-resistant."

### 2.2 Key encapsulation / encryption
- For key transport during the transition a system **SHOULD** use **ML-KEM (FIPS 203, Kyber)**, hybrid
  with X25519 where transport interop demands it.
- Bulk encryption **MUST** use **AES-256-GCM** (or an AEAD of equivalent strength). Key derivation
  **MUST** use HKDF-SHA-512, PBKDF2 (≥600k iters), or Argon2id. These remain conforming unchanged.

### 2.3 Hashing
- **MUST** use SHA-256, SHA-512, or SHA-3 at ≥256-bit. Commitments, Merkle roots, and content
  addressing built on these are **quantum-survivable** and are the preferred way to carry value-bearing
  state across the transition.

## 3. The sovereignty model (normative)

This is the cypherpunk2048 first principle, made precise:

- **Client-side keys.** Every private key **MUST** be generated and held on the client, in
  **open-source** code the holder can audit. No server, facilitator, or relayer **MAY** hold a
  reconstructable copy.
- **Per-connection keypairs.** Each connection (each wallet ↔ counterparty / dApp / chain binding)
  **MUST** hold its **own** private-key + signature pairing. A single global key that signs for all
  connections is NON-CONFORMING — it is a single point of quantum (and classical) failure.
- **Modular attachment.** A conforming wallet **SHOULD** attach modularly to external wallets and
  chains, presenting per-connection keys, rather than custodying the user's primary key.
- **Zeroization.** Secrets **MUST** be zeroed after the signing window (no plaintext key resident
  beyond use).

> A wallet that is itself sovereign and quantum-resistant, attaching modularly to non-sovereign
> external wallets while each connection holds its own client-side keypair, is the reference shape.
> (This is the PARSEC model; see `RAILS.md`.)

## 4. Conformance tiers (a system MUST self-declare exactly one, per rail)

| Tier | Meaning | Bar |
|---|---|---|
| **Tier-Q** *(quantum-native)* | PQC signatures are **live** on this rail today. | A NIST PQC signature (Falcon/ML-DSA/SLH-DSA) protects accounts and/or finality **on mainnet now**. |
| **Tier-A** *(crypto-agile, PQ-ready)* | Classical today, but the scheme is swappable and a PQC path is specified. | Signatures are classical; verification is a pluggable module; a concrete PQC-swap path is documented; symmetric core is conforming. |
| **Tier-C** *(classical-legacy)* | Classical, not yet agile. | Conforming only with a written transition plan and an honest label. |

**Mandatory honesty.** A system **MUST** publish its tier and **MUST NOT** claim a higher tier than it
runs. "PQ-washing" — labeling a classical primitive quantum-resistant — is a conformance violation.

## 5. Naming & code standard

- Source files and on-chain identifiers **SHOULD** use **flat snake_case** (the cypherpunk2048
  convention; e.g. `bankon_inft_subname.sol`, `bankon_interfaces.sol`).
- Cryptographic agility **SHOULD** be visible in the type system: an explicit `OracleType { TEE, ZKP }`
  / scheme enum or a verifier interface, so the swap point is greppable.

## 6. Self-certification

A project claims CP2048-QR conformance by publishing, per rail: its **tier**, its **signature scheme(s)**
(and whether hybrid), its **symmetric/hash core**, its **key-custody model** (client-side? per-connection?),
and — for Tier-A/C — its **PQC-swap path**. See `RAILS.md` for the reference self-certification of the
cypherpunk2048 projects.
