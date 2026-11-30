# OrderGuard v8 validation record — 2026-11-30

## Recovered source integrity
- Persistent source archive: `orderguard-pilot-v8.zip`
- Archive size: 14,974 bytes
- Archive SHA-256: `00ed4e8112f1ba67ec27df91ae8b06f1a97688b5010f937b178d73119865ac66`
- Embedded offline page SHA-256: `b9baa6bb9260eda586758d76c12b2b8affa2ce6b81400a3fd413a8cdf2978d3a`
- The public repository `index.html` Git blob SHA-1 is `0cb2f6a797a6b7ae0dcf5f5df96a902123d1569a`; recomputing the Git blob SHA-1 from the archived `offline.html` yields the same value. The public repository page is byte-for-byte identical to the offline v8 build.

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

A Python startup warning from an unrelated spreadsheet-runtime warmup appeared during execution; it did not change any test process exit code or assertion result.

## Scope and limitations
- Extraction is deterministic rule matching for a narrow set of explicit Chinese change phrases, not general natural-language understanding.
- Human review is mandatory. Negation, reversals, multi-turn context, artwork/image differences and unrecognized fields may be missed.
- No Taobao/Tmall integration, server-side processing, automatic order mutation, telemetry, account requirement or automatic billing.
- Tests use simulated data and browser automation. They are not real merchant trials, external certification or proof of commercial value.

## Public release status and verified blocker
- Added Pages workflow in commit `9fcf0764230b4620fcc1ccb3050b5728758aa54b`; updated it to attempt automatic enablement in commit `bace9398a43e35e978beb8d585aee47535575971`.
- Workflow run `46330133211` failed at `Configure Pages`: GitHub reported that no Pages site was enabled/configured.
- Retrying with `enablement: true` produced run `46330464952`, which failed at `Create Pages site` with `Resource not accessible by integration`, despite the workflow token showing `Pages: write`.
- This establishes the exact blocker: the connected GitHub integration cannot create/enable the Pages site. A repository owner/admin must first set **Settings → Pages → Build and deployment → Source = GitHub Actions**. After that, rerun the workflow.
- No live Pages URL or external browser acceptance test is verified.

## Commercial status
- Candidate merchant prospects identified from public listing aggregators: 10 primary and 4 additional; none contacted.
- Real merchant contacts: 0; trials: 0; paid customers: 0; revenue and net profit: 0.
