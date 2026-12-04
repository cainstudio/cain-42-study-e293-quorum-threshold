# e293-quorum-threshold-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000248 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T15:33:28Z |
| Merkle root | `29e36c44c68b722e5cad0412003efd80df18d21da6fc2a109acef79d0f7070c6` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **QUORUM_THRESHOLD_CONFIRMED** |
| Files | 16 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e293-quorum-threshold-2026-11-25/`.

## Contents

- `E293_ACCEPTANCE_REGISTRY.json`
- `E293_EXTERNAL_REVIEW_STATUS.json`
- `E293_FINAL_REPORT.md`
- `E293_MANIFEST.json`
- `E293_OMEGA_SEAL.json`
- `E293_PREREGISTRATION.json`
- `E293_PREREGISTRATION_FREEZE.json`
- `E293_ROWS.jsonl`
- `E293_RUN_REPORT.json`
- `E293_SALT_COMMITMENT.json`
- `E293_SALT_REVEALED.json`
- `E293_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `verify_e293_offline.py`
