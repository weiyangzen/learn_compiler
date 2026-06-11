# Research: sources/llvm-project/llvm/test/MC/AArch64/LFI/branch.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LFI/branch.s`
LFI control-flow rewrite test showing that indirect `br`, `blr`, and `ret x0` are rewritten through reserved registers (`x27` base, `x28` scratch), while direct `b` and plain `ret` remain unchanged. This documents the code-injection pattern `add x28, x27, wN, uxtw` before the branch. Integration role is assembler-side sandboxing instrumentation for the `aarch64_lfi` triple; main risk is accidental rewrite omissions or scratch-register policy changes.
