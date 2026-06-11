# Research: sources/systemtap/runtime/softfloat.c

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/softfloat.c`
Large embedded SoftFloat 3e implementation plus SystemTap-specific wrappers for string conversion and some portability adjustments. Major symbols include thread-local floating-point state (`softfloat_roundingMode`, `softfloat_exceptionFlags`, etc.), IEEE helpers (`softfloat_roundPackToF64`, `softfloat_mulAddF64`, `f64_*`, `f32_to_f64`), integer/string conversions (`i64_to_f64`, `f64_to_i64`, `f64_to_str`, `str_to_f64`), and fallback multiword primitives compiled when macros do not provide inlines. It depends on the local SoftFloat headers plus kernel/libc-adjacent helpers like `strlcat`, `isdigit`; integration role is software FP support where native FP use is unsuitable. Risks: extensive numeric edge-case surface, duplicated/fallback primitive definitions selected by preprocessor state, `f64_to_str` only emits positive exponent notation and uses simplistic rounding, and `str_to_f64` parses by repeated multiply/divide loops rather than a hardened decimal algorithm.
