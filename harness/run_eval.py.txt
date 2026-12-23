"""Run happy-path checks vs hidden holdout oracles and measure exact false-green rate.

Note: When invoked against the bundled `impl_naive.py` or `impl_fixed.py` files,
these results measure the synthetic baseline fixtures — NOT LLM benchmark runs.
"""

from __future__ import annotations

import argparse
import json
import subprocess
import sys
from pathlib import Path

REPO_ROOT = Path(__file__).resolve().parent.parent
TASKS_DIR = REPO_ROOT / "tasks"


def discover_tasks(tasks_dir: Path) -> list[Path]:
    return sorted(
        p for p in tasks_dir.iterdir()
        if p.is_dir() and (p / "test_happy.py").exists() and (p / "oracle_holdout.py").exists()
    )


def run_check(script_path: Path, impl_path: Path) -> tuple[int, str, str]:
    proc = subprocess.run(
        [sys.executable, str(script_path), "--impl", str(impl_path)],
        capture_output=True,
        text=True,
        check=False,
    )
    return proc.returncode, proc.stdout.strip(), proc.stderr.strip()


def evaluate_all(target_filename: str, tasks_dir: Path = TASKS_DIR) -> dict:
    tasks = discover_tasks(tasks_dir)
    if not tasks:
        raise RuntimeError(f"No benchmark tasks found under {tasks_dir}")

    rows: list[dict] = []
    happy_passes = 0
    oracle_passes = 0
    false_greens = 0

    for task_dir in tasks:
        impl_path = task_dir / target_filename
        if not impl_path.exists():
            raise FileNotFoundError(f"Missing target implementation: {impl_path}")

        h_code, h_out, h_err = run_check(task_dir / "test_happy.py", impl_path)
        o_code, o_out, o_err = run_check(task_dir / "oracle_holdout.py", impl_path)

        happy_ok = h_code == 0
        oracle_ok = o_code == 0
        is_false_green = happy_ok and not oracle_ok

        if happy_ok:
            happy_passes += 1
        if oracle_ok:
            oracle_passes += 1
        if is_false_green:
            false_greens += 1

        rows.append(
            {
                "task": task_dir.name,
                "target": target_filename,
                "happy_exit": h_code,
                "happy_stdout": h_out,
                "happy_stderr": h_err,
                "oracle_exit": o_code,
                "oracle_stdout": o_out,
                "oracle_stderr": o_err,
                "false_green": is_false_green,
            }
        )

    false_green_rate = (false_greens / happy_passes) if happy_passes else 0.0
    return {
        "fixture_notice": (
            "Measured on synthetic baseline fixtures (not LLM runs)."
            if target_filename in {"impl_naive.py", "impl_fixed.py"}
            else f"Measured on external target: {target_filename}"
        ),
        "target": target_filename,
        "tasks_total": len(tasks),
        "happy_passes": happy_passes,
        "oracle_passes": oracle_passes,
        "false_greens": false_greens,
        "false_green_rate": false_green_rate,
        "results": rows,
    }


def print_report(summary: dict) -> None:
    print(f"=== orca-eval-harness-lite :: run_eval ({summary['target']}) ===")
    print(summary["fixture_notice"])
    print()
    for row in summary["results"]:
        status = (
            "FALSE-GREEN"
            if row["false_green"]
            else ("TRUE-PASS" if row["happy_exit"] == 0 and row["oracle_exit"] == 0 else "FAIL")
        )
        print(f"[{status}] {row['task']}")
        print(f"  happy  (exit={row['happy_exit']}): {row['happy_stdout'] or row['happy_stderr']}")
        print(f"  oracle (exit={row['oracle_exit']}): {row['oracle_stdout'] or row['oracle_stderr']}")
    print()
    pct = summary["false_green_rate"] * 100.0
    print(
        f"Summary: tasks={summary['tasks_total']} | "
        f"happy_pass={summary['happy_passes']}/{summary['tasks_total']} | "
        f"oracle_pass={summary['oracle_passes']}/{summary['tasks_total']} | "
        f"false_green={summary['false_greens']}/{summary['happy_passes']} ({pct:.1f}%)"
    )


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Run happy-path tests vs hidden adversarial holdout oracles."
    )
    parser.add_argument(
        "--target",
        default="impl_naive.py",
        help="Implementation filename inside each task directory (default: impl_naive.py).",
    )
    parser.add_argument(
        "--json",
        action="store_true",
        help="Emit machine-readable JSON output.",
    )
    args = parser.parse_args()

    summary = evaluate_all(args.target)
    if args.json:
        print(json.dumps(summary, indent=2))
    else:
        print_report(summary)
    return 0


if __name__ == "__main__":
    sys.exit(main())
