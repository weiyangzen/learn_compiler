# Research: sources/nasm/asm/assemble.h

## Purpose
`assemble.h` exposes assembler-private entry points shared between the assembler core, directive handling, and expression evaluation. It declares CPU configuration, current absolute-section state, instruction processing, directive processing, and helper predicates for compile-time absolute/relative operands.

## Important APIs/Data Structures
- `extern iflag_t cpu, cmd_cpu` are the active CPU feature mask and command-line CPU baseline.
- `set_cpu(const char *cpuspec)` parses and applies CPU level/feature directives.
- `extern bool in_absolute` and `extern struct location absolute` track `[ABSOLUTE]` mode.
- `increment_offset(int64_t delta)` advances the current assembly location.
- `process_insn(insn *instruction)` is the assembler instruction-processing entry point implemented in `assemble.c`.
- `directive_valid()`, `process_directives()`, and `process_pragma()` expose directive handling.
- `op_compile_abs()` and `op_compile_rel()` classify operands as compile-time absolute or self-relative, optimistically accepting unknown pass-one operands.

## Control Flow
The header itself has no runtime control flow beyond the inline predicates. `op_compile_abs()` rejects relative operands, WRT-qualified operands, and non-absolute segments, but treats unknown operands as acceptable during early passes. `op_compile_rel()` requires relative marking, no WRT, and a segment equal to the instruction location segment, again allowing unknowns for pass-one optimism.

## Dependencies
It includes `nasm.h`, `iflag.h`, and `asmutil.h`, so it depends on core NASM type definitions such as `insn`, `operand`, `location`, `iflag_t`, segment constants, and operand flags.

## Integration Points
`directiv.c` uses `set_cpu()` and directive declarations. `eval.c` uses absolute-section state when evaluating `$` and `$$`. Parser or main assembler code calls `process_insn()` and `increment_offset()`. Instruction matching and immediate encoding logic can use the inline operand classifiers to distinguish compile-time constants from relocatable values.

## Risks
The inline predicates intentionally treat `OPFLAG_UNKNOWN` as valid during pass 1, so later passes must catch invalid non-absolute or non-relative operands. `op_compile_rel()` has an in-source comment questioning WRT behavior, which marks WRT-relative expressions as a semantics-sensitive area. Because this is a shared private header, changing globals or predicate semantics can ripple through expression evaluation, directive handling, and code generation.

## Test/Build Signals
Compile coverage should include all files that include this header. Behavioral checks should cover unknown forward references that later become absolute, relative operands within the same segment, WRT-qualified operands, and `[ABSOLUTE]` interactions with `$`/`$$`.
