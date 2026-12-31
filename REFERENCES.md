# REFERENCES — verifiable sources

Every "quantum-resistant" claim in this standard traces to one of these. Where a fact is uncertain or
moving (EIP status, fork timing), the standard says so rather than asserting precision it lacks.

## NIST post-quantum cryptography standards
- **FIPS 203 — ML-KEM** (Module-Lattice Key-Encapsulation, ex-Kyber). Finalized Aug 2024.
- **FIPS 204 — ML-DSA** (Module-Lattice Digital Signature, ex-Dilithium). Finalized Aug 2024.
- **FIPS 205 — SLH-DSA** (Stateless Hash-based Signature, ex-SPHINCS+). Finalized Aug 2024.
- **FIPS 206 — FN-DSA** (FFT over NTRU-lattice DSA, ex-**Falcon**). Not yet published as a final standard as of
  December 2026 (the scheme Algorand uses); check the project page for its current state.
- **NIST IR 8547 — Transition to Post-Quantum Cryptography Standards.** Final, dated 27 October 2026 (the initial
  public draft was November 2024). All quantum-vulnerable signature and key-establishment algorithms (RSA, ECDSA,
  EdDSA, finite-field and elliptic-curve Diffie-Hellman and MQV) are deprecated after 2030 and disallowed under NIST
  standards and guidelines after 2035. https://csrc.nist.gov/pubs/ir/8547/final ·
  text: https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf
- NIST PQC project: https://csrc.nist.gov/projects/post-quantum-cryptography

## Algorand — post-quantum (the Tier-Q evidence)
- Post-quantum overview: https://algorand.co/technology/post-quantum
- State Proofs (Falcon-signed compact certificates, ledger state every 256 rounds; 2022):
  https://algorand.co/blog/algorand-post-quantum-ledger
- Quantum-resistant transactions with Falcon (LogicSig accounts verifying Falcon over txn IDs):
  https://algorand.co/blog/technical-brief-quantum-resistant-transactions-on-algorand-with-falcon-signatures
- **Nov 2025** — first post-quantum mainnet transaction (Falcon) + Falcon Signatures CLI (per Algorand
  Foundation announcements; consensus block-proposal/voting remains ed25519 — account- and state-level PQ).
- **2026 — native post-quantum accounts.** go-algorand PR #6639, "txn: native PQ accounts" (merged
  10 July 2026): https://github.com/algorand/go-algorand/pull/6639 — the `pqsig` envelope and scheme
  tag `f1` (Falcon-1024). Consensus v42 sets `EnablePQSchemeFalcon1024 = true`:
  https://github.com/algorand/go-algorand/blob/master/config/consensus.go — this supersedes the
  LogicSig pattern above as the way to hold a post-quantum account.
- How Algorand uses post-quantum signatures: https://algorand.co/blog/how-algorand-uses-post-quantum-signatures
- Post-quantum cryptography roadmap: https://algorand.co/blog/algorand-post-quantum-cryptography-roadmap

## Ethereum — post-quantum & account abstraction (the Tier-A path)
- PQC roadmap: https://ethereum.org/roadmap/future-proofing/quantum-resistance/
- Future-proofing: https://ethereum.org/roadmap/future-proofing/
- Post-Quantum Ethereum (EF program): https://pq.ethereum.org/
- Account abstraction: https://ethereum.org/roadmap/account-abstraction/ — ERC-4337 EntryPoint live on
  mainnet since 1 Mar 2023; EIP-7702 set-code accounts; native AA **EIP-8141** — Draft, Scheduled for
  Inclusion in the **Hegotá** upgrade as of December 2026, no activation date set, subject to change;
  EF Post-Quantum team targets core PQC infra ~2029.
- EIP-8141, Frame Transaction (proof frames; `LEANSPHINCS_VERIFIER`, a hash-based post-quantum protocol
  verifier; set-key): https://eips.ethereum.org/EIPS/eip-8141
- EIP-8081, Hardfork Meta — Hegotá: https://eips.ethereum.org/EIPS/eip-8081
- EIP-8483, Post-Quantum Material Registration (validators and builders; Draft): https://eips.ethereum.org/EIPS/eip-8483
- EIP-7851, deactivating an account's ECDSA key: https://eips.ethereum.org/EIPS/eip-7851
- Practitioner summary (PQ-AA, EIP-7702, EIP-8141): https://dev.to/etherspot/post-quantum-aa-on-ethereum-erc-4337-security-eip-7702-wallets-chain-abstraction-on-tria-35kf

## Bitcoin — post-quantum proposals (why Bitcoin signing is Tier-C)
- BIP-360, Pay-to-Merkle-Root (Draft; removes the key-path spend so public keys stay hidden until spend, adds no
  post-quantum signature): https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki · https://bip360.org/
- BIP-361, Post Quantum Migration and Legacy Signature Sunset (Draft): https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki

## The attack — why the signature layer has an expiry date
- Shor, polynomial-time factoring and discrete logarithms on a quantum computer: https://arxiv.org/abs/quant-ph/9508027
- Gidney, RSA-2048 with under one million noisy qubits (2025): https://arxiv.org/abs/2505.15917
- Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities (secp256k1 resource
  estimates, 2026: fewer than 1,200 logical qubits and 90 million Toffoli gates, or fewer than 1,450 and 70 million;
  under 500,000 physical qubits on superconducting hardware): https://arxiv.org/abs/2603.28846 ·
  https://eprint.iacr.org/2026/625
- A runnable toy demonstration and the dated record: https://cypherpunk.pythai.net/#evidence

## cypherpunk2048
- Organization (canonical home of this standard): https://github.com/cypherpunk2048 — original baseline:
  "RSA-2048 / ECC equivalent," AES-256, SHA-256/3, 112-bit symmetric-equivalent floor; motto
  "Code is law. Keys are identity. Verification replaces trust."

## Reference implementations governed by CP2048-QR
- **EVM (Tier-A):** `openagents/bankoneth/contracts/inft7857/` — pluggable verifier
  (`bankon_inft_oracle.sol` : `IERC7857DataVerifier`, `OracleType{TEE,ZKP}`) = the PQC swap point.
- **Algorand (Tier-Q target):** PARSEC wallet — client-side, per-connection keypairs; Falcon track.
- **Algorand key tooling:** [`cypherpunk4096/dmnemonic`](https://github.com/cypherpunk4096/dmnemonic) —
  Falcon-1024 master phrases, Shamir shards, address derivation checked against go-algorand's vector.
- **Bitcoin (Tier-C signature, post-quantum custody):** [`cypherpunk4096/BANKONBTCWaaS`](https://github.com/cypherpunk4096/BANKONBTCWaaS)
  `bankon-vault/` — ML-KEM-768 hybrid custody, ML-DSA approval. Diagnostics build, pending audit.
- **cypherpunk4096 commitment V** (the interface rules that make Tier-A checkable):
  https://github.com/cypherpunk4096/standard/blob/HEAD/technical.md

## A note on certainty
Cryptographic standards and Ethereum fork scopes change. Implementers MUST re-verify FIPS-206/Falcon
status, EIP-8141 inclusion and draft contents, and fork timing against the primary sources above before
relying on them. This list was last refreshed 24 December 2026; the NIST IR 8547, BIP and
secp256k1-estimate entries were checked against their primary pages on 31 December 2026.
