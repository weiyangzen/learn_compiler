# Research: sources/llvm-project/llvm/test/Transforms/Inline/ML/Inputs/interactive_main.py

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/Inline/ML/Inputs/interactive_main.py`
Purpose: tiny harness for ML inliner interactive-mode tests. Important symbols: `main(args)` defines nested `Advisor` with toggling `to_return` state; `advice` alternates `0/1` replies, then `interactive_host.run_interactive(args[0], a.advice, args[1:])` drives the session. Dependencies/integration: depends on sibling `interactive_host` module and CLI arguments from the lit test; models deterministic yes/no advice for interactive inlining. Risks/study notes: comment has a typo (“adice”); behavior assumes the caller provides at least one argument and that alternating decisions are sufficient for the test protocol.
