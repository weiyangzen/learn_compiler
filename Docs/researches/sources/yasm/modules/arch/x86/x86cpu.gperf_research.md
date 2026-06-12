# Research: sources/yasm/modules/arch/x86/x86cpu.gperf

## Purpose
`x86cpu.gperf` is the gperf source for case-insensitive CPU and feature identifier lookup. It maps `.cpu`-style names and feature toggles to mutations of `yasm_arch_x86` CPU enable bitvectors and NOP style.

## Important APIs/Data Structures
- Intel generation constants `PROC_8086` through `PROC_skylake` drive cumulative Intel feature selection.
- AMD generation constants `PROC_k6` through `PROC_bulldozer` drive cumulative AMD feature selection.
- Handler functions include `x86_cpu_intel()`, `x86_cpu_ia64()`, `x86_cpu_amd()`, `x86_cpu_set()`, `x86_cpu_clear()`, `x86_cpu_set_sse4()`, `x86_cpu_clear_sse4()`, and `x86_nop()`.
- `struct cpu_parse_data` is the generated lookup payload: name, handler, and handler data.
- `yasm_x86__parse_cpu()` is the exported parser entry point.

## Control Flow
The generated lookup lowercases identifiers up to 15 characters, looks them up with `cpu_find()`, warns on unknown identifiers, clones the currently active CPU bitvector, applies the matched handler, then either reuses an existing equivalent CPU vector or appends a new vector to `arch_x86->cpu_enables` and selects it.

## Dependencies
The file includes `util.h`, `<ctype.h>`, `<libyasm.h>`, `<libyasm/phash.h>`, and `x86arch.h`. It requires gperf generation settings such as `%ignore-case`, `%compare-strncmp`, `%readonly-tables`, `%enum`, and `%struct-type`.

## Integration Points
`x86id.c` checks instruction CPU requirements against the active CPU bitvector populated here. `x86arch.h` supplies the CPU bit numbers and NOP constants. Architecture option parsing calls `yasm_x86__parse_cpu()` to enable processors, enable/disable individual features, or switch NOP encoding preference.

## Risks
- Processor families are cumulative approximations; missing one feature bit in a generation can wrongly reject valid instructions.
- Feature toggles only flip one bit, so combinations can describe non-real CPUs; this is useful but can surprise tests that assume processor presets.
- The lowercase buffer caps identifiers at 15 characters; longer future feature names would silently be ignored unless the buffer is increased.
- `sse4` and `nosse4` intentionally affect both SSE4.1 and SSE4.2, unlike `sse4a`.

## Test/Build Signals
Builds must regenerate a valid C lookup from gperf and link `yasm_x86__parse_cpu()`. Test signals include recognizing aliases such as `pentium4`, `core2`, `athlon-64`, `pclmulqdq`, and `basicnop`; rejecting unknown names with a warning; preserving CPU table reuse for duplicate vectors; and verifying CPU-gated instruction availability changes after feature enable/disable directives.
