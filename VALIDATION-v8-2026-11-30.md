# OrderGuard v8 validation record — 2026-11-30

## Recovered source integrity
- Persistent source archive: `orderguard-pilot-v8.zip`
- Archive size: 14,974 bytes
- Archive SHA-256: `00ed4e8112f1ba67ec27df91ae8b06f1a97688b5010f937b178d73119865ac66`
- Embedded offline page SHA-256: `b9baa6bb9260eda586758d76c12b2b8affa2ce6b81400a3fd413a8cdf2978d3a`
- The public repository `index.html` Git blob SHA-1 is `0cb2f6a797a6b7ae0dcf5f5df96a902123d1569a`; recomputing the Git blob SHA-1 from the archived `offline.html` yields the same value. The deployed candidate file is byte-for-byte identical to the offline v8 build.

## Independent regression execution
All nine archived test scripts were re-run from the recovered archive. Each process exited 0 and the scripts reported 34 PASS assertions:
- `verify_offline.py`
- `test.py`
- `edge_test.py`
- `safety_test.py`
- `release_test.py`
- `isolation_test.py`
- `confirmation_test.py`
- `privacy_test.py`
- `intact_test.py`

A Python startup warning from an unrelated spreadsheet-runtime warmup appeared during execution; it did not change any test process exit code or test assertion result.

## Scope and limitations
- Extraction is deterministic rule matching for a narrow set of explicit Chinese change phrases, not general natural-language understanding.
- Human review is mandatory. Negation, reversals, multi-turn context, artwork/image differences and unrecognized fields may be missed.
- No Taobao/Tmall integration, server-side processing, automatic order mutation, telemetry, account requirement or automatic billing.
- Tests use simulated data and browser automation. They are not real merchant trials, external certification or proof of commercial value.

## Public release status
- Added GitHub Pages workflow in commit `9fcf0764230b4620fcc1ccb3050b5728758aa54b`.
- No GitHub Actions run was observed after the workflow commit (`total_count=0`).
- No live Pages URL or external browser acceptance test is verified. Repository Pages configuration remains unconfirmed.
- Real merchant contacts, trials, revenue and profit remain zero.
