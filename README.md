# Midnight — QMoosa PQC Project Collection (`qmoosa-midnight`)

- **GitHub Owner:** [Chatgpt009](https://github.com/Chatgpt009)
- **Primary Blockchain:** **Midnight** (`midnight`)
- **Ecosystem / VM:** Privacy Partner Chain · `ZK / Compact`
- **Primary Wallets:** Lace
- **PQC Migration Note:** Privacy-preserving metadata protection
- **Total Unique Projects in this Repo:** **2,500** (scientist: 2500)
- **GitHub Pages URL (after enabling Pages):** https://chatgpt009.github.io/qmoosa-midnight/

> Part of the **40-Blockchain × 2,500-Project = 100,000 PQC Projects** collection under [Chatgpt009](https://github.com/Chatgpt009).
> Uses a clean 1-repo-per-blockchain structure instead of 100,000 separate repos so GitHub rate limits are respected.

## Included Components
- `registry/tokens.json` — All **2,500** unique projects whose primary blockchain is **Midnight**
- `registry/blockchains.json` — Full 40-blockchain catalog metadata
- `lean-proofs/TokenomicsInvariants.lean` — Formally verified invariants (Lean 4.37.1)
- `rattle-contracts/` — Rattle (`.rt`) + AnTT (`.antt`) research-preview contract scaffolds (unverified until run with Rattle toolchain on Linux x86-64)
- `crypto-inventory/` — 4-Category 5W1H Cryptographic Inventory + CycloneDX 1.6 CBOM + SAST scanner
- `web/` — Zero-build GitHub Pages explorer (standalone)

## Sample Projects (First 15 of 2,500)

| ID | Symbol | Project Name | Category | Conway Rule | PQC Standards |
| -- | ------ | ------------ | -------- | ----------- | ------------- |
| 25 | `MAX` | Maxwell Prime | `scientist` | `B3/S234` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 65 | `ALK` | Al-Khwarizmi Prime | `scientist` | `B36/S23` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 105 | `MEN` | Mendel Prime | `scientist` | `B3/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 145 | `RIE` | Riemann Prime | `scientist` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 185 | `LOVE` | Lovelace Alpha | `scientist` | `B3/S23` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 225 | `FEYN` | Feynman Alpha | `scientist` | `B3/S234` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |
| 265 | `PSCU` | Newton Alpha | `scientist` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 305 | `WVRS` | Laplace Alpha | `scientist` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 345 | `DZGQ` | Hopper Alpha | `scientist` | `B36/S23` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 385 | `LCVO` | Gauss Beta | `scientist` | `B3/S234` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 425 | `SGKM` | Aryabhata Beta | `scientist` | `B3678/S34678` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 465 | `ZJZK` | Von-Neumann Beta | `scientist` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-87, FIPS-205-SLH-DSA |
| 505 | `GNOI` | Chandrasekhar Beta | `scientist` | `B3678/S34678` | FIPS-203-ML-KEM-768, FIPS-204-ML-DSA-65 |
| 545 | `NRDG` | Turing Gamma | `scientist` | `B36/S23` | FIPS-204-ML-DSA-65, FIPS-205-SLH-DSA |
| 585 | `UUSE` | Heisenberg Gamma | `scientist` | `B36/S23` | FIPS-203-ML-KEM-1024, FIPS-204-ML-DSA-65 |

## Local Verification

```powershell
lean lean-proofs/TokenomicsInvariants.lean
python crypto-inventory/scan_cbom.py
python -m http.server 8080 --directory web
```
