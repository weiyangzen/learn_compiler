# Research: sources/llvm-project/llvm/test/MC/Mips/set-push-pop-directives-bad.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/set-push-pop-directives-bad.s`
Negative test for environment stack management with `.set push` / `.set pop`. It covers underflow, trailing-token syntax errors, and semantic restoration of feature state (`softfloat` nested under `hardfloat`); the main risk is environment-stack corruption affecting later parsing.
