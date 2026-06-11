# Research: sources/llvm-project/llvm/lib/Target/SystemZ/AsmParser/SystemZAsmParser.cpp

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/AsmParser/SystemZAsmParser.cpp`
Purpose: full SystemZ target asm parser supporting GNU and HLASM dialects, custom operand classes, `.insn`, `.machine`, `.gnu_attribute` directives, target-feature-aware instruction matching, and operand validation.

Important symbols/configuration: `SystemZOperand` models token/reg/imm/TLS-imm/mem operands and exposes TableGen matcher helpers. `RegisterKind`/`MemoryKind` encode operand space. `SystemZAsmParser` handles dialect-sensitive register parsing, address parsing for multiple memory forms (`BD*`, `LXA`), PC-relative immediates with optional TLS call markers, HLASM label rules, and instruction emission through generated matcher tables. `.machine push/pop` manipulates a feature-bitset stack; `.insn` uses `InsnMatchTable` to parse format-driven raw encodings.

Dependencies/integration: depends on generated asm matcher (`SystemZGenAsmMatcher.inc`), MC layer, GNU/HLASM asm info, target streamer, and `SystemZMC` register tables. It bridges textual assembly into MCInsts with target-feature checks and symbolic/TLS operand construction.

Risks: this file is extremely stateful and dialect-dependent. Address parsing has many special cases around integer-vs-register ambiguity, vector indexing, and base/index semantics that differ between GNU and HLASM. The matcher temporarily sets all features available to discover custom parsers, so error quality depends on later validation. `.machine` cache/stack handling and HLASM comment/label rules are easy places for subtle parser regressions.

Study notes: read in layers: operand model first, then register/address parsing, then directives, then instruction matching. The best mental model is “generated matcher plus a large handwritten pre-parser for ambiguous SystemZ syntax”.
