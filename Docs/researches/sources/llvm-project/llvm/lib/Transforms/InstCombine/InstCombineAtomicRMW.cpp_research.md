# Research: sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineAtomicRMW.cpp

Source group: `group-006655-a4bce6a24984`
Grouped report: `Docs/researches/groups/group-006655-a4bce6a24984_research.md`

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineAtomicRMW.cpp`

- **Purpose:** InstCombine support for `AtomicRMWInst`, limited to safe canonicalizations that preserve atomic semantics while simplifying operation kind/value.
- **Important symbols/configuration:** `isIdempotentRMW` recognizes no-op updates (integer `add/sub/or/xor 0`, `and -1`, min/max identity bounds, FP `fadd -0.0`, `fsub +0.0`). `isSaturating` recognizes operations whose stored result is always the value operand (`xchg`, integer saturating `or/and/min/max`, FP `fmax +inf`, `fmin -inf`, `fadd/fsub NaN`). `visitAtomicRMWInst` performs volatile bailout, saturating-to-`xchg`, `add/sub` negation canonicalization, then idempotent canonicalization to `or 0` or `fadd -0.0`.
- **Dependencies:** Only `InstCombineInternal.h`, `Instructions.h`, and `PatternMatch` are used. Transformations mutate the existing `AtomicRMWInst` via `setOperation` and `replaceOperand`.
- **Integration role:** Keeps atomic RMWs in canonical forms that are easier for later optimization and analysis to recognize, without lowering away atomicity. It also normalizes equivalent arithmetic forms before other passes inspect them.
- **Risks / correctness constraints:** The file is deliberately conservative: volatile RMWs are untouched; it asserts atomic ordering is stronger than `Unordered`; canonicalization preserves old-value return semantics; negation folding only matches strict `sub 0, X` to avoid infinite rewrite loops. FP special cases depend on exact signed-zero/NaN/infinity behavior.
- **Study notes:** The key distinction is between “idempotent” (memory value unchanged) and “saturating” (memory forced to operand). The first canonicalizes to a standard no-op opcode/value; the second canonicalizes to `xchg`. This file is small, self-contained, and mostly about preserving semantics while reducing opcode diversity.
