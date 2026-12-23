"""Inverse-probe validator: proves every gate fails closed (non-zero exit) on bad inputs.

A gate that passes a deliberately corrupted stub or logs a silent warning with exit 0
is broken verification infrastructure. This script runs negative probes across every
task's happy-path check and hidden holdout oracle and exits 0 only if ALL probes exit
non-zero.
"""

from __future__ import annotations

import json
import subprocess
import sys
import tempfile
from pathlib import Path

REPO_ROOT = Path(__file__).resolve().parent.parent
TASKS_DIR = REPO_ROOT / "tasks"

# Deliberately corrupted stubs that must NEVER pass either happy or holdout gates.
CORRUPTED_STUBS: dict[str, dict[str, str]] = {
    "t01_null_vs_zero": {
        "corrupt_zero_stub": (
            "def aggregate_metrics(samples):\n"
            "    return {'latency_ms': 0.0, 'error_rate': 0.0, 'latency_count': 0, 'error_count': 0}\n"
        ),
        "corrupt_missing_bool_check": (
            "def aggregate_metrics(samples):\n"
            "    return {'latency_ms': 1.0, 'error_rate': 1.0, 'latency_count': 99, 'error_count': 99}\n"
        ),
    },
    "t02_idempotent_import": {
        "corrupt_noop_stub": (
            "def import_batch(store, incoming):\n"
            "    return {'inserted': 0, 'updated': 0, 'skipped': 0, 'total': 0}\n"
        ),
        "corrupt_duplicate_stub": (
            "def import_batch(store, incoming):\n"
            "    for r in incoming:\n"
            "        store.append(dict(r))\n"
            "    return {'inserted': len(incoming), 'updated': 0, 'skipped': 0, 'total': len(store)}\n"
        ),
    },
    "t03_partial_merge": {
        "corrupt_empty_stub": (
            "CLEAR = object()\n"
            "def merge_record(existing, patch):\n"
            "    return {}\n"
        ),
        "corrupt_null_clobber_stub": (
            "CLEAR = object()\n"
            "def merge_record(existing, patch):\n"
            "    out = dict(existing)\n"
            "    out.update(patch)\n"
            "    return out\n"
        ),
    },
    "t04_rbac_leak": {
        "corrupt_allow_all_stub": (
            "def authorize_action(user, action):\n"
            "    return True\n"
        ),
        "corrupt_deny_all_stub": (
            "def authorize_action(user, action):\n"
            "    return False\n"
        ),
    },
}


def run_probe(script_path: Path, impl_path: Path) -> tuple[int, str, str]:
    proc = subprocess.run(
        [sys.executable, str(script_path), "--impl", str(impl_path)],
        capture_output=True,
        text=True,
        check=False,
    )
    return proc.returncode, proc.stdout.strip(), proc.stderr.strip()


def run_inverse_probes(tasks_dir: Path = TASKS_DIR) -> dict:
    probes: list[dict] = []
    failed_open = 0

    with tempfile.TemporaryDirectory(prefix="orca_inverse_probe_") as tmpdir:
        tmp_path = Path(tmpdir)
        for task_name, stubs in sorted(CORRUPTED_STUBS.items()):
            task_dir = tasks_dir / task_name
            if not task_dir.exists():
                raise FileNotFoundError(f"Expected task directory missing: {task_dir}")

            # Probe 1: oracle_holdout.py MUST reject the task's own naive baseline (exit != 0).
            code, out, err = run_probe(task_dir / "oracle_holdout.py", task_dir / "impl_naive.py")
            ok = code != 0
            if not ok:
                failed_open += 1
            probes.append(
                {
                    "task": task_name,
                    "gate": "oracle_holdout.py",
                    "probe": "impl_naive.py",
                    "exit_code": code,
                    "failed_closed": ok,
                    "output": out or err,
                }
            )

            # Probe 2: every gate (happy + holdout) MUST reject deliberately corrupted stubs.
            for stub_name, stub_code in stubs.items():
                stub_file = tmp_path / f"{task_name}_{stub_name}.py"
                stub_file.write_text(stub_code, encoding="utf-8")

                for gate_name in ("test_happy.py", "oracle_holdout.py"):
                    # Naive-equivalent stubs are intentionally valid on shallow happy-path checks;
                    # test them strictly against oracle_holdout.py.
                    if gate_name == "test_happy.py" and stub_name in {
                        "corrupt_duplicate_stub",
                        "corrupt_null_clobber_stub",
                    }:
                        continue

                    code, out, err = run_probe(task_dir / gate_name, stub_file)
                    ok = code != 0
                    if not ok:
                        failed_open += 1
                    probes.append(
                        {
                            "task": task_name,
                            "gate": gate_name,
                            "probe": stub_name,
                            "exit_code": code,
                            "failed_closed": ok,
                            "output": out or err,
                        }
                    )

    return {
        "probes_total": len(probes),
        "failed_closed_count": len(probes) - failed_open,
        "failed_open_count": failed_open,
        "all_gates_fail_closed": failed_open == 0,
        "probes": probes,
    }


def main() -> int:
    as_json = "--json" in sys.argv
    report = run_inverse_probes()

    if as_json:
        print(json.dumps(report, indent=2))
    else:
        print("=== orca-eval-harness-lite :: inverse_probe ===")
        for p in report["probes"]:
            tag = "FAIL-CLOSED" if p["failed_closed"] else "LEAK(OPEN!)"
            print(
                f"[{tag}] {p['task']}/{p['gate']} <- {p['probe']} "
                f"(exit={p['exit_code']}) :: {p['output']}"
            )
        print()
        print(
            f"Summary: probes={report['probes_total']} | "
            f"failed_closed={report['failed_closed_count']}/{report['probes_total']} | "
            f"failed_open={report['failed_open_count']}"
        )

    return 0 if report["all_gates_fail_closed"] else 1


if __name__ == "__main__":
    sys.exit(main())
