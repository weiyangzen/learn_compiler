# Research: sources/llvm-project/mlir/include/mlir/Rewrite/PassUtil.td

## Purpose
This TableGen utility defines common pass options for passes that apply rewrite patterns.

## Important APIs/Data Structures
`RewritePassUtils` contains two `ListOption<std::string>` options: `disabledPatterns` exposed as `--disable-patterns`, and `enabledPatterns` exposed as `--enable-patterns`.

## Control Flow
Pass TableGen definitions include or concatenate `RewritePassUtils.options`. Generated pass classes then store command-line pattern label filters. Pass implementations pass those lists to `FrozenRewritePatternSet` when freezing mutable pattern sets.

## Dependencies
It includes `mlir/Pass/PassBase.td` and relies on MLIR pass TableGen option generation.

## Integration Points
The options integrate directly with `FrozenRewritePatternSet` filtering by debug label or debug name. They provide a uniform user-facing mechanism for narrowing rewrite application across canonicalization, conversion, and custom rewrite passes.

## Risks
Filters only work for patterns with explicit labels or debug names, so unlabeled patterns may be hard to target. Enabled and disabled lists used together need clear implementation behavior. Option spelling must remain stable for pass pipeline compatibility.

## Test/Build Signals
Build tests should include this utility from a pass definition. Runtime tests should run a rewrite pass with enabled and disabled labels and verify that only expected patterns are included in the frozen set.
