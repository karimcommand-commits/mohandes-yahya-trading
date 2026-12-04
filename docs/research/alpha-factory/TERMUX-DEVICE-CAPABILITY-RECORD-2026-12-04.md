# Termux Device Capability Record — 2026-12-04

Status: OBSERVED ENVIRONMENT RECORD / NOT A PROJECT RUNTIME CERTIFICATION

Purpose: preserve the device and Termux facts reported during the 2026-12-04 setup discussion so future work can plan a compatible worker without repeatedly rediscovering the environment.

## 1. Provenance and confidence

The values below were reported from commands run by the user in Termux and shared in the project conversation on 2026-12-04. They are a dated snapshot, not a fresh remote inspection. Package versions and free storage can change.

A successful import or numerical smoke test demonstrates that the tested package worked for that narrow check only. It does not certify the full YATL repository, distributed worker, long-running stability, thermal behavior, or production suitability.

## 2. Device and operating environment

- Platform: Android 16, API level 36.
- Kernel: Linux 6.6.118-android15.
- Architecture: ARM64 / aarch64.
- Environment: Termux.
- Python: 3.14.10.
- pip: 26.3.
- uv: 0.13.12 (aarch64-linux-android).
- uv Python directory: /data/data/com.termux/files/home/.local/share/uv/python.
- Reported available storage at the time: approximately 170 GB.

## 3. Reported numerical and development packages

| Component | Reported version / state | Verification reported |
|---|---|---|
| NumPy | 2.5.5 | import and small numerical smoke test passed; dot result 11 |
| SciPy | 1.18.1 | import and small numerical smoke test passed; determinant result 6.0 |
| pandas | 3.1.2 | import test passed |
| clang | 21.1.8 | installed |
| libopenblas | 0.3.34 | installed |
| Rust | 1.100.1 | installed |
| uv | 0.13.12 | version command passed |

These are environment observations only. No YATL model training, backtest, HMM fit, distributed task, or performance experiment was run as part of this inventory.

## 4. Reported package availability and Python compatibility

- Python modules reported absent: websockets, sklearn, statsmodels, hmmlearn, and ccxt.
- Termux package search reported python-pandas and uv available; no python3.12 package was found in the checked package search.
- uv python list showed the Termux system CPython 3.14.10.
- uv python find 3.12 did not find a Python 3.12 interpreter.
- The repository pyproject.toml currently declares requires-python = ">=3.12,<3.13" and dependency websockets==17.1. The lockfile was previously reported to pin Python 3.12 and websockets 17.1.

Compatibility conclusion: the Termux system Python 3.14 environment is not the declared project runtime. Do not run the complete repository environment under Python 3.14, loosen the repository's Python constraint, or silently substitute dependencies to make it run. Any Termux worker path must first be reviewed as a deliberately isolated, dependency-compatible component, or use a verified Python 3.12 runtime if one becomes available.

## 5. Existing YATL distributed-worker architecture to reuse

The repository already contains a distributed execution foundation and portable worker control path. Relevant files include:

- docs/research/alpha-factory/MCF-PROD-001-DISTRIBUTED-EXECUTION-FOUNDATION-v1.0.md
- infra/cloudflare/yatl-coordinator/README.md
- infra/cloudflare/yatl-coordinator/src/index.js
- research/mass_candidate_factory/production_worker_agent.py
- research/mass_candidate_factory/production_worker_client.py
- research/mass_candidate_factory/production_node_tools.py
- research/mass_candidate_factory/production_worker_runner.py

The existing portable control client was inspected in the prior repository review as using Python standard-library HTTPS/JSON facilities and reading YATL_NODE_TOKEN from the environment. It does not require Python websockets for its coordinator control calls. This does not establish that the full worker agent or research runner is compatible with Android/Termux; those files and their transitive imports still require a targeted audit.

## 6. Safe next steps for a Termux worker

1. Keep Termux as a candidate outbound HTTPS worker node; do not expose an inbound phone port by default.
2. Audit the worker agent, node tools, runner, bundle validation, and every transitive import before selecting an execution subset.
3. Preserve exact repository Git SHA, frozen plan identity, runner-input identity, node identity, and result artifact hashes in every accepted task/result.
4. Treat Android background suspension, battery restrictions, network changes, storage lifecycle, and process termination as failure/recovery cases; do not assume an always-on server process.
5. Start with non-performance connectivity/doctor/status behavior only after the relevant governance authorization and compatibility review.
6. Keep tests and any execution experiments within their separately authorized scope. This record itself did not run tests.

## 7. Non-negotiable evidence and security boundaries

- YATL remains PAPER / RESEARCH ONLY; this record grants no performance or trading authority.
- No exchange API keys, trade/withdrawal credentials, P10 state, Fresh OOS, recent reserve, Live secrets, or other protected data may be sent to a worker node or third-party service.
- Distributed execution may change compute placement only; it must not change frozen candidate identities, datasets, protocols, evidence boundaries, or outcomes.
- No live orders, leverage, futures, margin, or short capability is authorized by this record.
- No deployment, coordinator enrollment, code change, or test execution is implied by this documentation.

## 8. Closeout

- Record ID: TERMUX-DEVICE-CAPABILITY-2026-12-04.
- Evidence source: user-shared Termux command outputs in the 2026-12-04 project conversation.
- Repository runtime compatibility: NOT CERTIFIED.
- Full worker compatibility: NOT AUDITED / NOT CERTIFIED.
- Tests executed for this record: NONE.
- Market data accessed for this record: NONE.
- Performance or trading execution: NONE.
- Next permitted action: targeted source/dependency audit of the existing worker path, without changing the repository Python constraint or crossing the applicable execution-mode gate.
