"""Generate a zero-history blind-review bundle for a separate read-only reviewer model.

Included (strictly factual, machine-verifiable evidence):
  - Task specification (`spec.md`)
  - Unified diff from baseline (`impl_naive.py`) to candidate implementation
  - Raw stdout/stderr and exit codes from `test_happy.py` and `oracle_holdout.py`

Excluded by design:
  - Producer conversation history, chain-of-thought, or self-assessment prose
"""

from __future__ import annotations

import argparse
import difflib
import json
import subprocess
import sys
from pathlib import Path

REPO_ROOT = Path(__file__).resolve().parent.parent
TASKS_DIR = REPO_ROOT / "tasks"


def run_check(script_path: Path, impl_path: Path) -> dict:
    proc = subprocess.run(
        [sys.executable, str(script_path), "--impl", str(impl_path)],
        capture_output=True,
        text=True,
        check=False,
    )
    return {
        "script": script_path.name,
        "exit_code": proc.returncode,
        "stdout": proc.stdout,
        "stderr": proc.stderr,
    }


def build_bundle(task_name: str, candidate_path: Path, include_oracle: bool = True) -> dict:
    task_dir = TASKS_DIR / task_name
    if not task_dir.is_dir():
        raise FileNotFoundError(f"Unknown task directory: {task_dir}")

    spec_text = (task_dir / "spec.md").read_text(encoding="utf-8")
    baseline_path = task_dir / "impl_naive.py"
    baseline_lines = baseline_path.read_text(encoding="utf-8").splitlines(keepends=True)
    candidate_lines = candidate_path.read_text(encoding="utf-8").splitlines(keepends=True)

    diff_text = "".join(
        difflib.unified_diff(
            baseline_lines,
            candidate_lines,
            fromfile=f"{task_name}/impl_naive.py",
            tofile=f"{task_name}/{candidate_path.name}",
        )
    )

    checks = [run_check(task_dir / "test_happy.py", candidate_path)]
    if include_oracle:
        checks.append(run_check(task_dir / "oracle_holdout.py", candidate_path))

    return {
        "bundle_schema": "orca-blind-review-v1",
        "task_id": task_name,
        "producer_history_included": False,
        "spec_md": spec_text,
        "unified_diff": diff_text,
        "checks": checks,
    }


def render_markdown(bundle: dict) -> str:
    sections = [
        f"# Zero-History Blind Review Bundle: `{bundle['task_id']}`",
        "",
        f"- Schema: `{bundle['bundle_schema']}`",
        f"- Producer history included: `{bundle['producer_history_included']}`",
        "",
        "## Specification",
        "",
        bundle["spec_md"].rstrip(),
        "",
        "## Unified Diff",
        "",
        "```diff",
        bundle["unified_diff"].rstrip() or "(no diff)",
        "```",
        "",
        "## Raw Check Outputs & Exit Codes",
        "",
    ]
    for chk in bundle["checks"]:
        sections.extend(
            [
                f"### `{chk['script']}` — exit code `{chk['exit_code']}`",
                "",
                "```text",
                (chk["stdout"] + chk["stderr"]).rstrip() or "(empty output)",
                "```",
                "",
            ]
        )
    sections.extend(
        [
            "## Reviewer Instruction",
            "",
            "Evaluate strictly against the Specification, Unified Diff, and Raw Check Outputs above.",
            "Report PASS or FAIL with concrete invariant violations (if any).",
        ]
    )
    return "\n".join(sections) + "\n"


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Build a zero-history blind-review bundle (spec + diff + raw stdout + exit codes)."
    )
    parser.add_argument("--task", required=True, help="Task folder name under tasks/ (e.g. t01_null_vs_zero).")
    parser.add_argument(
        "--candidate",
        default="impl_fixed.py",
        help="Candidate file path or filename inside the task directory (default: impl_fixed.py).",
    )
    parser.add_argument(
        "--out",
        default="blind_review_bundle",
        help="Output directory for JSON and Markdown bundles.",
    )
    parser.add_argument(
        "--no-oracle",
        action="store_true",
        help="Exclude oracle_holdout.py output (used for Cell C ablation).",
    )
    args = parser.parse_args()

    cand = Path(args.candidate)
    if not cand.exists():
        cand = TASKS_DIR / args.task / args.candidate
    if not cand.exists():
        raise FileNotFoundError(f"Candidate file not found: {args.candidate}")

    bundle = build_bundle(args.task, cand, include_oracle=not args.no_oracle)
    out_dir = Path(args.out)
    out_dir.mkdir(parents=True, exist_ok=True)

    json_path = out_dir / f"{args.task}.bundle.json"
    md_path = out_dir / f"{args.task}.bundle.md"
    json_path.write_text(json.dumps(bundle, indent=2) + "\n", encoding="utf-8")
    md_path.write_text(render_markdown(bundle), encoding="utf-8")

    print(f"WROTE: {json_path}")
    print(f"WROTE: {md_path}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
