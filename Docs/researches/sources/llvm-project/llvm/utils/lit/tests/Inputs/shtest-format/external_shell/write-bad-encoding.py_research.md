# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-format/external_shell/write-bad-encoding.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-format/external_shell/write-bad-encoding.py`
Writes raw bytes with an invalid/incomplete UTF-8 sequence to stdout via `sys.stdout.buffer` if available. Integration role is ensuring lit can sanitize or at least print failing output without crashing on encoding errors. Risk/study note: output is intentionally malformed.
