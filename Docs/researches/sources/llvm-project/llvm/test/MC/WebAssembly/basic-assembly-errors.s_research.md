# Research: sources/llvm-project/llvm/test/MC/WebAssembly/basic-assembly-errors.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/basic-assembly-errors.s`
Mixed negative wasm parser/type-check/EH diagnostics: invalid `f32.const`, object symbols in text, unmatched/end-mismatched structured control, malformed `try_table` annotations, unknown catch type, and unmatched constructs at function end. Dependencies are wasm parser, type checker, EH syntax support, and error recovery. Role is a broad regression net for structured-control diagnostics. Risk/study note: because many errors are stacked deliberately, recovery quality is part of what this file is testing.
