# REFERENCES — verifiable sources

Every "quantum-resistant" claim in this standard traces to one of these. Where a fact is uncertain or
moving (EIP status, fork timing), the standard says so rather than asserting precision it lacks.

## NIST post-quantum cryptography standards
- **FIPS 203 — ML-KEM** (Module-Lattice Key-Encapsulation, ex-Kyber). Finalized Aug 2024.
- **FIPS 204 — ML-DSA** (Module-Lattice Digital Signature, ex-Dilithium). Finalized Aug 2024.
- **FIPS 205 — SLH-DSA** (Stateless Hash-based Signature, ex-SPHINCS+). Finalized Aug 2024.
- **FIPS 206 — FN-DSA** (FFT over NTRU-lattice DSA, ex-**Falcon**). Draft (the scheme Algorand uses).
- NIST PQC project: https://csrc.nist.gov/projects/post-quantum-cryptography

## Algorand — post-quantum (the Tier-Q evidence)
- Post-quantum overview: https://algorand.co/technology/post-quantum
- State Proofs (Falcon-signed compact certificates, ledger state every 256 rounds; 2022):
  https://algorand.co/blog/algorand-post-quantum-ledger
- Quantum-resistant transactions with Falcon (LogicSig accounts verifying Falcon over txn IDs):
  https://algorand.co/blog/technical-brief-quantum-resistant-transactions-on-algorand-with-falcon-signatures
- **Nov 2025** — first post-quantum mainnet transaction (Falcon) + Falcon Signatures CLI (per Algorand
  Foundation announcements; consensus block-proposal/voting remains ed25519 — account- and state-level PQ).

## Ethereum — post-quantum & account abstraction (the Tier-A path)
- PQC roadmap: https://ethereum.org/roadmap/future-proofing/quantum-resistance/
- Future-proofing: https://ethereum.org/roadmap/future-proofing/
- Post-Quantum Ethereum (EF program): https://pq.ethereum.org/
- Account abstraction: https://ethereum.org/roadmap/account-abstraction/ — ERC-4337 EntryPoint live on
  mainnet since 1 Mar 2023; EIP-7702 set-code accounts; native AA **EIP-8141** under consideration for
  the **Hegotá** fork (H2 2026, subject to change); EF Post-Quantum team targets core PQC infra ~2029.
- Practitioner summary (PQ-AA, EIP-7702, EIP-8141): https://dev.to/etherspot/post-quantum-aa-on-ethereum-erc-4337-security-eip-7702-wallets-chain-abstraction-on-tria-35kf

## cypherpunk2048
- Organization (canonical home of this standard): https://github.com/cypherpunk2048 — original baseline:
  "RSA-2048 / ECC equivalent," AES-256, SHA-256/3, 112-bit symmetric-equivalent floor; motto
  "Code is law. Keys are identity. Verification replaces trust."

## Reference implementations governed by CP2048-QR
- **EVM (Tier-A):** `openagents/bankoneth/contracts/inft7857/` — pluggable verifier
  (`bankon_inft_oracle.sol` : `IERC7857DataVerifier`, `OracleType{TEE,ZKP}`) = the PQC swap point.
- **Algorand (Tier-Q target):** PARSEC wallet — client-side, per-connection keypairs; Falcon track.

## A note on certainty
Cryptographic standards and Ethereum fork scopes change. Implementers MUST re-verify FIPS-206/Falcon
status, EIP-8141 inclusion, and fork timing against the primary sources above before relying on them.
