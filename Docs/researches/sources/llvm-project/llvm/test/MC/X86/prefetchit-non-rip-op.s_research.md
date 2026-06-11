# Research: sources/llvm-project/llvm/test/MC/X86/prefetchit-non-rip-op.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/prefetchit-non-rip-op.s`
Purpose: verifies `prefetchit0/1` still assemble for non-RIP-relative operands but emit a warning that only RIP-relative addresses are supported. Important config: paired stdout/stderr checks across many addressing shapes. Integration role: diagnostic-policy test rather than encoding test; risk is missing warnings, warning spam format drift, or hard errors replacing soft warnings.
