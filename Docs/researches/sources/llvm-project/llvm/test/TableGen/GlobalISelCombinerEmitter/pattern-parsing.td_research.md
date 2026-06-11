# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/pattern-parsing.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/pattern-parsing.td`
Purpose: broad parser/AST smoke test for `-gen-global-isel-combiner` with `-gicombiner-stop-after-parse`, covering `GICombineRule`, `GICombinePatFrag`, `GIDefMatchData`, `GITypeOf`, `MIFlags`, intrinsics, variadics, and `combine` shorthand; dependencies are `Target.td`, `Combine.td`, and `test-intrinsics.td`. Integration role is to lock the printed internal rule form (`MatchPats`, `ApplyPats`, operand tables, permutations); main risks are root/operand binding mistakes, permutation explosion in patfrag alternatives, and silent parser regressions across rarely used syntax.
