# Research: sources/llvm-project/llvm/test/MC/WebAssembly/bad-fixup-expr.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/bad-fixup-expr.s`
Negative wasm fixup-expression test for invalid cross-section subtraction, subtraction involving undefined symbols, and unsupported relocation subtraction in code. Dependencies are wasm relocation-expression legality checks and section-aware symbol evaluation. Role is protecting object-writer constraints that differ from ELF-like assemblers. Study note: same-section subtraction is allowed and explicitly checked not to emit diagnostics.
