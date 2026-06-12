# Research: sources/nasm/asm/directiv.c

## Purpose
`directiv.c` parses and executes assembler directives written in bracket form, such as `[BITS]`, `[SECTION]`, `[GLOBAL]`, `[ABSOLUTE]`, `[CPU]`, `[DEFAULT]`, `[FLOAT]`, `[DOLLARHEX]`, `[LIST]`, `[WARNING]`, `[DEBUG]`, label-mangling directives, and output-format-specific directives.

## Important APIs/Data Structures
- `set_cpu(const char *value)` updates the global `cpu` feature mask from CPU names and modifiers.
- `directive_valid(const char *directive)` checks whether a directive name is globally valid or accepted by the output format.
- `process_directives(char *directive)` parses a directive line and applies the corresponding behavior.
- `struct cpunames` maps textual CPU/feature names to `iflag` levels or feature bits.
- `parse_directive_line()` strips brackets/comments, splits directive and value text, and resolves the directive enum.
- `get_bits()` validates `BITS 16/32/64` against the configured CPU level.

## Control Flow
`process_directives()` first calls `parse_directive_line()`. Non-directive lines return `false`; corrupt directive syntax reports a nonfatal error and returns `true`. Backend-specific directives are delegated to `ofmt->directive()`.

Known directives then branch by enum. Section directives call `ofmt->section()` and `switch_segment()`. `SECTALIGN` evaluates an expression and calls `ofmt->sectalign()`. Symbol declaration directives validate identifiers, parse optional size/special attributes, call `declare_label()`, and define extern/common pseudo-segments when needed. `[ABSOLUTE]` evaluates a relocatable expression and switches assembly state into absolute mode. `[DEBUG]` validates a debug identifier and calls `dfmt->debug_directive()` on the final pass. `[DEFAULT]` tokenizes options with `stdscan` to update default relative/absolute addressing and BND behavior. Other directives update warning state, CPU state, listing state, float options, boolean options, pragmas, or label mangling.

## Dependencies
The module includes scanner/evaluator support (`stdscan.h`, `eval.h`), diagnostics (`error.h`), output/debug/listing interfaces (`outform.h`, `listing.h`), labels (`labels.h`), float options (`floats.h`), quote/string helpers, and assembler globals from `assemble.h` and `nasm.h`.

## Integration Points
- Output formats receive section, alignment, and backend-specific directive calls.
- The label manager receives global/static/extern/required/common declarations and label-mangling updates.
- The expression evaluator is used for `[SECTALIGN]` and `[ABSOLUTE]`.
- The warning subsystem is controlled by `[WARNING]`.
- The listing subsystem is controlled by `[LIST]` and pragmas.
- The float converter receives `[FLOAT]` option changes.
- Global assembler state (`globl.bits`, `globl.rel`, `globl.reldef`, `globl.bnd`, `globl.dollarhex`, `in_absolute`, `location`) is directly mutated.

## Risks
Directive parsing is string-based and edits the input buffer in place; callers must pass mutable storage. Backend directives receive raw value strings rather than tokenized arguments, so quoting/comment handling is only partially normalized. Identifier parsing for symbol directives is hand-coded and sensitive to `$` hex rules. `[ABSOLUTE]` depends on relocatable expression classification and pass behavior. CPU feature modifiers support `+`, `-`, `*`, and `no` inversion, making precedence mistakes easy. Direct mutation of global mode state can affect subsequent lines in ways that are hard to localize.

## Test/Build Signals
Targeted tests should assemble directives for valid and invalid `BITS`, CPU levels/features, symbol declaration forms with attributes and common sizes, section switching, alignment expressions, absolute addresses, default `REL/ABS` with `FS:`/`GS:`, list toggles, warning push/pop, float options, dollarhex boolean options, and backend-specific directives. Build signals should ensure directive enum tables and output-format directive ranges remain consistent with this switch.
