# Research: sources/llvm-project/llvm/lib/Transforms/Utils/IntegerDivision.cpp

Source group: `group-006690-9156fb01c5c2`
Grouped report: `Docs/researches/groups/group-006690-9156fb01c5c2_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/IntegerDivision.cpp`
Purpose: lowers scalar integer `sdiv/udiv/srem/urem` into explicit IR sequences for targets without native integer division support, including “up to 32-bit” and “up to 64-bit” widening modes.

Important symbols/configuration:
- Core generators: `generateSignedDivisionCode`, `generateUnsignedDivisionCode`, `generateSignedRemainderCode`, `generateUnsignedRemainderCode`.
- Public expanders: `expandDivision`, `expandRemainder`, `expandDivisionUpTo32Bits`, `expandDivisionUpTo64Bits`, `expandRemainderUpTo32Bits`, `expandRemainderUpTo64Bits`.
- Uses `freeze` aggressively before arithmetic/branching to control poison/undef propagation.
- Unsigned division expansion builds an explicit CFG using `ctlz` and a bitwise long-division loop.

Dependencies:
- LLVM IRBuilder, integer constants/types, intrinsics (`ctlz`), profile metadata utilities, and `MDBuilder`.

Integration role:
- Acts as a target-independent legalization/expansion helper inside transforms or backends that want IR-level emulation instead of library calls.
- Branch-profile metadata is attached to special-case/loop branches to avoid totally opaque CFGs after expansion.

Risks:
- Division-by-zero and signed-overflow semantics remain those of original IR; reviewers must ensure expansions do not accidentally “sanitize” UB.
- The algorithm is scalar-only and rejects vectors.
- The widening helpers preserve semantics only within stated bitwidth assumptions; they intentionally route smaller types through 32/64-bit operations.
- CFG-heavy unsigned expansion can perturb later analyses and code size.

Study notes:
- The builder insertion-point trick matters: signed lowering first emits an unsigned op, then resets the insertion point so callers can recursively expand that generated `udiv/urem`.
- Good file to study LLVM’s modern poison discipline: `freeze` appears before value-dependent control/data flow.
- The unsigned expansion comments mirror emitted IR closely; easiest path is to follow the named blocks and PHIs.
