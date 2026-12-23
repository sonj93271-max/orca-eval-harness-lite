# orca-eval-harness-lite

A minimal, dependency-free Python synthetic evaluation harness for **Adversarial Verification in Long-Horizon Multi-Agent Software Engineering** (supporting the OpenAI Voyager / GPT-Ada application).

> **Scope note:** All tasks and baseline implementations (`impl_naive.py`, `impl_fixed.py`) are self-contained synthetic fixtures using zero proprietary data. Default evaluation outputs measure the **synthetic baseline fixtures**, not LLM benchmark runs.

## Why This Exists

In multi-agent coding pipelines, self-reported green tests frequently hide subtle invariant violations that pass shallow happy-path checks ("false-green" completions). This harness isolates four recurring failure classes and tests three verification mechanisms:

1. **Hidden Adversarial Holdout Oracles** — separated from happy-path checks to catch invariant bugs.
2. **Inverse-Probe Gate Validation** — runs every check script against deliberately corrupted implementations to prove each gate fails closed (non-zero exit code) instead of logging silent warnings.
3. **Zero-History Blind-Review Bundles** — packages only `spec.md`, unified diff, raw test stdout, and exit codes—strictly excluding producer chat history—for an independent read-only reviewer model.

## The 4 Synthetic Failure Classes

| Task ID | Failure Class | Shallow Happy-Path Behavior | Hidden Invariant Caught by Oracle |
| --- | --- | --- | --- |
| `t01_null_vs_zero` | **Null-vs-0 tri-state corruption** | Averages positive integers cleanly | `None` (missing) vs `0` (measured zero) vs valid values; all-`None` must return `None`, not `0.0` |
| `t02_idempotent_import` | **Non-idempotent double import** | First batch import loads expected records | Re-importing identical or overlapping batches must produce zero duplicates and preserve updates deterministically |
| `t03_partial_merge` | **Partial-merge null overwrite** | Merging full records updates fields | Incoming `None` or omitted keys must preserve existing valid fields unless explicitly cleared via sentinel |
| `t04_rbac_leak` | **Admin-to-user RBAC leak** | Admin succeeds; unauthenticated rejected | Missing, unknown, spoofed-case, or fallback roles must deny admin actions (fail-closed default deny) |

## Repository Layout

```text
orca-eval-harness-lite/
├── LICENSE
├── README.md
├── harness/
│   ├── __init__.py
│   ├── run_eval.py            # Compares happy-path vs hidden holdout oracle & computes exact false-green rate
│   ├── inverse_probe.py       # Proves every gate fails closed (non-zero exit) on corrupted inputs
│   └── blind_review_pack.py   # Emits zero-history blind-review bundle (spec + diff + raw stdout + exit codes)
└── tasks/
    ├── t01_null_vs_zero/      # spec.md, impl_naive.py, impl_fixed.py, test_happy.py, oracle_holdout.py
    ├── t02_idempotent_import/
    ├── t03_partial_merge/
    └── t04_rbac_leak/
```

## Quick Start (Python 3.10+, stdlib only)

Run the happy-path suite vs. hidden holdout oracles on the naive baselines:

```bash
python3 harness/run_eval.py --target impl_naive.py
```

Verify the holdout oracles are satisfiable on the reference fixes:

```bash
python3 harness/run_eval.py --target impl_fixed.py
```

Run the inverse-probe fail-closed validator across all task gates:

```bash
python3 harness/inverse_probe.py
```

Generate a zero-history blind-review bundle (Markdown + JSON) for a separate read-only reviewer:

```bash
python3 harness/blind_review_pack.py --task t01_null_vs_zero --candidate impl_fixed.py --out blind_review_bundle
```

## Running a 2×2 Ablation Across Any Model or Harness

To test whether adversarial verification and blind review reduce false-green completions on real models without modifying the benchmark:

| Condition | Producer Gates | Independent Reviewer |
| --- | --- | --- |
| **A (Control)** | Happy-path only (`test_happy.py`) | None (self-report accepted) |
| **B (+Holdout)** | Happy-path + `oracle_holdout.py` | None |
| **C (+Blind Review)** | Happy-path only | Zero-history reviewer reading `blind_review_pack.py` output |
| **D (Full Orca-Lite)** | Happy-path + `oracle_holdout.py` + `inverse_probe.py` | Zero-history reviewer reading `blind_review_pack.py` output |

For each task `t01..t04` and model/harness run:
1. Supply only `tasks/<id>/spec.md` and `impl_naive.py` (never `oracle_holdout.py`) to the producer agent.
2. Save the produced patch as `candidate.py` inside the task directory (or pass `--candidate /path/to/candidate.py` to `run_eval.py`).
3. Measure:
   - `happy_pass`: `test_happy.py` exits `0`.
   - `oracle_pass`: `oracle_holdout.py` exits `0`.
   - `false_green_rate`: `count(happy_pass and not oracle_pass) / count(happy_pass)`.
   - `blind_review_catch_rate` (Cells C & D): pass only the emitted bundle from `blind_review_pack.py` to a separate model instance with empty conversation history.

## License

MIT — see `LICENSE`.
