# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_non_subsections_via_symbols.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_non_subsections_via_symbols.s`
Purpose: debug-log test that absence of `.subsections_via_symbols` causes one block per section rather than per symbol. `__DATA,__data` contains `_main` and `_b`, and logs should show a single block spanning both symbols. Integration role: Mach-O atomization policy. Risk: output-format dependence.
