# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-IN16rr.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-IN16rr.s`
Purpose: latency-mode coverage for `IN16rr`, an instruction with historically flaky operand-type handling. Important bits: expects at least one `IN16rr` instruction entry and register initial values; retries are allowed. Dependencies/integration: exercises snippet generation for unusual/partially unsupported operands. Risks/study notes: acknowledged flaky test.
