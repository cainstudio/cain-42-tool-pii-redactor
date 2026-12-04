# CAIN-42 service — pii-redactor

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Deterministic PII redaction with a fail-closed contract.

**Status:** prototype service · **tests:** 1 test files, `============================== 14 passed in 1.33s ==============================` on this host.

## API

| Method | Path |
|---|---|
| GET | `/health` |
| GET | `/pattern-types` |
| POST | `/scan` |
| POST | `/redact` |

## What is verified

- The service's own test suite passes: `python3 -m pytest -q` → `============================== 14 passed in 1.33s ==============================` (recorded in `VERIFICATION.json`).
- The API list above is read from the source at build time.

## What is not

- The source is withheld (FIRME AI CORPORATION IP), so a third party cannot re-run these tests from this repository.
- This is **not** a third-party audit, not a production SLA, not SOC 2 and not a certification.
- No customer deployment is claimed.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
