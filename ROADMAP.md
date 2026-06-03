# ROADMAP — the migration, and the 300-year arc

CP2048-QR is written to govern financial interaction across centuries, so its roadmap has both a
concrete near-term and a long horizon. The discipline is the same at every scale: **migrate the
signature/key-exchange layer; keep the symmetric/hash core; never claim arrival early.**

## Now (2026) — make the claim true where it can be true
- **PARSEC → Tier-Q (Algorand track, flagship; NOT ETHGlobal).** Falcon (FN-DSA) per-connection
  client-side keypairs → Falcon LogicSig accounts (the Nov-2025 pattern) → State-Proof anchoring.
  Run hybrid ed25519+Falcon through the cutover. *This is where cypherpunk2048 first earns Tier-Q.*
- **EVM (openagents/bankoneth) → Tier-A, honestly.** Keep the pluggable verifier seam
  (`IERC7857DataVerifier` / `OracleType{TEE,ZKP}`); publish the PQ-readiness self-cert; lean
  value-bearing state on hash-based commitments. **Do not** PQ-wash the ECDSA paths.
- **bankon-vault → Tier-A.** Symmetric core unchanged; schedule the hybrid admin signature.

## 2026–2029 — the EVM agility window
- Adopt **account abstraction** signature agility as it lands: ERC-4337 smart accounts → EIP-7702 →
  **native AA (EIP-8141)** (eyed for the **Hegotá** fork, H2 2026). Migrate critical EVM accounts to
  smart accounts whose verifier is a PQC scheme.
- Ship `bankon_inft_oracle_pqc` (Falcon/ML-DSA verification, or a **STARK proof-of-Falcon** to bound
  gas) behind the existing verifier interface — flipping the EVM iNFT to a real PQC transfer-proof.
- Track the Ethereum Foundation Post-Quantum program; their structured fork milestones target core
  PQC infrastructure by ~2029.

## Ongoing — hybrid → pure
- Run **hybrid** (classical + PQC) until PQC libraries, hardware, and audits are mature and the classical
  half is demonstrably redundant; then drop the classical signature.
- Re-issue long-lived identities (subnames, agent iNFTs, vault admin) under PQC as the HNDL exposure of
  their original ECDSA keys is retired.

## The 300-year horizon
- **Identity outlives keys.** Bind value to **hash-based, content-addressed commitments** (Grover-
  survivable) and to **names** (ENS subnames, Algorand NFD) whose *control* can be re-keyed under
  whatever signature scheme the era demands. The asset survives the algorithm.
- **Sovereignty is the invariant.** Per-connection, client-side, open-source keys (§3) are not a
  feature of any one chain or era — they are the property that lets a holder migrate cryptography
  without asking permission. Custody is the thing that does not scale across 300 years; sovereignty is.
- **Crypto-agility is permanent.** PQC is not the end state; it is the *next* state. The standard's
  durable requirement is that the scheme is always swappable — so the cypherpunk2048 stack can outlive
  ML-DSA the way it must outlive secp256k1.
