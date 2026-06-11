# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-not-posix/fail-signal.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-not-posix/fail-signal.py`
Portable crash helper that sends `SIGABRT` to itself via `os.kill(os.getpid(), signal.SIGABRT)`. Integration role is verifying lit’s `not` command handles signal-based termination distinctly from ordinary exit codes. POSIX-only by construction.
