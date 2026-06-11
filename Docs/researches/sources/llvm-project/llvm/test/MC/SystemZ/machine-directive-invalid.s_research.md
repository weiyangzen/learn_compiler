# Research: sources/llvm-project/llvm/test/MC/SystemZ/machine-directive-invalid.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/machine-directive-invalid.s`
Negative parser test for `.machine`, checking malformed forms, stack underflow on `pop`, stray operands, numeric garbage, and trailing `+`. It depends on `llvm-mc`’s directive parser and `update_mc_test_checks.py`-generated line assertions; role is locking down directive diagnostics and source locations. Risk/study note: line-column-sensitive checks are precise but can churn if parser tokenization changes.
