# e479-cdx-capability-dominance-2026-11-29

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Capability dominance: a controlled comparison of inherited and cold agents.

| | |
|---|---|
| OMEGA seal | OMEGA-000000915 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-29T12:36:21Z |
| Merkle root | `549d536d3076dbac453bad0a0e54ee2d9ac2356519cb679428ca9191d89fe067` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 6 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e479-cdx-capability-dominance-2026-11-29/`.

## Contents

- `CDX_PREREGISTRATION.json`
- `CDX_RUN_REPORT.json`
- `LIMITATIONS.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `verify_cdx_offline.py`
