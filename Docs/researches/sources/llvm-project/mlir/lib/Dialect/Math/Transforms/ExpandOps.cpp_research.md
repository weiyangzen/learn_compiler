# Research: sources/llvm-project/mlir/lib/Dialect/Math/Transforms/ExpandOps.cpp

## Purpose
This file implements expansion patterns and the `MathExpandOpsPass`, lowering selected high-level Math operations into combinations of simpler Math and Arith operations.

## Important APIs/data structures
Important helpers are `createFloatConst`, `createIntConst`, and `createTruncatedFPValue`. Conversion functions include `convertSinhOp`, `convertCoshOp`, `convertTanhOp`, `convertTanOp`, `convertAsinhOp`, `convertAcoshOp`, `convertAtanhOp`, `convertFmaFOp`, `convertCeilOp`, `convertFPowIOp`, `convertPowfOp`, `convertExp2fOp`, `convertRoundOp`, `convertCtlzOp`, `convertRoundEvenOp`, `convertRsqrtOp`, and `convertClampfOp`. `populateExpansionPatterns` conditionally registers patterns by mnemonic, and `MathExpandOpsPass` applies them greedily.

## Control Flow
Each conversion matches a specific Math op, builds replacement IR at the original location, and replaces the op. Some rewrites are direct identities, such as `tan = sin / cos` or `rsqrt = 1 / sqrt`; others use bit manipulation and selects to preserve special cases for rounding and ceil. `convertFPowIOp` expands constant integer exponents by exponentiation by squaring and falls back to `powf` for non-constant exponents. The pass builds a rewrite set filtered by `opMnemonics` and calls `applyPatternsGreedily`.

## Dependencies
The file depends on Arith IR, Math IR, Math transform pass declarations, MLIR builders/matchers/type utilities, and the greedy pattern rewrite driver. It uses `llvm::numbers::ln2` for `exp2` expansion.

## Integration Points
The expansion patterns are used by Math lowering pipelines to reduce operations before conversion to lower-level dialects or target libraries. Mnemonic filtering lets pipelines expand only specific ops.

## Risks
Several rewrites are type-limited: `round` handles f32, `ctlz` supports integer/float element types up to 64 bits, and some constant creation requires static shaped types. Floating-point edge cases around NaN, infinities, signed zero, FNUZ encodings, and negative powers are explicitly handled in some conversions but remain high-risk for regressions. Greedy application can expose newly generated Math ops for further expansion depending on the selected mnemonic set.

## Test/build signals
Tests should cover each expanded op, mnemonic filtering, shaped constants, dynamic-shape rejection cases, f16/f32/f64 rounding behavior, signed zero and infinity handling, `fpowi` constant and non-constant paths, and `ctlz` bit widths. Build success depends on generated `Passes.h.inc` and Arith/Math/Transforms linkage.
