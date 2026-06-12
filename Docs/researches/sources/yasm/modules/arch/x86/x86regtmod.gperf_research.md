# Research: sources/yasm/modules/arch/x86/x86regtmod.gperf

## Purpose
`x86regtmod.gperf` is the gperf source for x86 register, register-group, segment-register, and target-modifier lookup. It maps textual names such as `eax`, `xmm15`, `fs`, `near`, and `far` into packed data used by parser operands.

## Important APIs/Data Structures
- `enum regtmod_type` classifies lookup records as `REG`, `REGGROUP`, `SEGREG`, or `TARGETMOD`.
- `struct regtmod_parse_data` stores the lookup name, type, register size or segment prefix, register number/group/modifier data, and a mode-specific `bits` constraint.
- The table covers control/debug/test registers, FPU/MMX/XMM/YMM registers, integer registers from 8-bit through 64-bit, high-byte and REX-only byte registers, RIP, register groups, segment registers, and target modifiers.
- `yasm_x86__parse_check_regtmod()` is the exported parser entry point.

## Control Flow
The parser lowercases identifiers up to seven characters, looks them up with the generated `regtmod_find()`, and returns `YASM_ARCH_NOTREGTMOD` if absent. Register records with a nonzero `bits` field are accepted only in that mode and otherwise produce a warning and no match. Segment-register records with a nonzero `bits` field warn when ignored in that mode. The returned `data` packs either register class and number, segment prefix and register encoding, or target modifier value.

## Dependencies
The file includes `util.h`, `<ctype.h>`, `<libyasm.h>`, `<libyasm/phash.h>`, and `x86arch.h`. It relies on gperf options for case-insensitive ANSI C lookup generation.

## Integration Points
Parsed register data feeds `x86id.c` operand matching and `x86expr.c` address-register extraction. Segment-register data becomes either effective-address segment override state or instruction prefix state. Target modifiers affect jump and operand matching rules.

## Risks
- The packed return value format differs for segment registers versus other records; consumers must decode it correctly.
- Identifier length is capped at seven characters, which is enough for current names like `xmm15` and `narrow`-length modifiers but constrains future additions.
- 64-bit-only registers use mode warnings and no match outside 64-bit mode; tests must distinguish warnings from hard errors.
- Segment registers `es`, `ss`, and `ds` carry ignored-in-64-bit warnings, while `fs` and `gs` remain meaningful.

## Test/Build Signals
Build success requires gperf to generate `regtmod_hash()`/`regtmod_find()` with the expected struct layout. Tests should cover all register widths, REX byte registers (`spl`, `bpl`, `sil`, `dil`), high-byte registers, XMM/YMM 8-15 mode gating, RIP mode gating, segment override warnings in 64-bit mode, register groups, and target modifiers used by jumps.
