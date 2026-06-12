# Research: sources/nasm/disasm/prefix.c

## Purpose
`prefix.c` decodes x86 legacy prefixes and modern REX, REX2, VEX, XOP, and EVEX prefix encodings into the `prefix_info`/`rexfields` structures consumed by the disassembler.

## Important APIs/Data Structures
- `parse_prefixes(struct prefix_info *pf, const uint8_t *data, int bits)` is the exported parser.
- `parse_rex()` recognizes original REX, REX2, VEX2/VEX3, XOP, and EVEX prefix bytes.
- `parse_evex()` fills EVEX-specific fields such as EVEX map, W/LL/pp, opmask, zeroing, broadcast/SAE, NF/ZU/SCC/DFL, and register extension fields.
- Small bit-extraction helpers decode inverted EVEX/VEX fields and normal REX/REX2 fields.

## Control Flow
`parse_prefixes()` clears the output state, initializes default operand and address sizes for the selected mode, optionally consumes a leading WAIT, then scans legacy prefixes until the prefix stream ends. In 64-bit mode it parses REX/REX2, and it conditionally accepts VEX/XOP/EVEX based on mode and validity bits. After prefix scan it rejects illegal legacy prefixes combined with VEX/EVEX, skips redundant REX prefixes, recognizes legacy opcode map prefixes (`0F`, `0F38`, `0F3A`), sets the extended map index, and returns the pointer to the primary opcode byte.

## Dependencies
It includes `disasm.h` for prefix structs and `nasmlib.h`/`bytesex.h` transitively for endian reads, bitfield helpers, and zeroing macros. It also depends on map base constants from generated instruction metadata included through `nasm.h`/`insnsi.h`.

## Integration Points
`disasm.c` calls `parse_prefixes()` before table lookup and relies on `pf->rex.xmap` to select `ndisasm_itable`. Register decode and operand matching use the decoded `breg`, `xreg`, `rreg`, `vreg`, `pp`, `w`, `l`, and EVEX decorator fields.

## Risks
Prefix validity is architecture-specific and changes over time. EVEX inverted bit handling, vector-versus-GPR extension bits, and XOP map validation are particularly easy to regress. The function assumes a readable instruction window of sufficient length, matching the disassembler buffer contract.

## Test/Build Signals
Tests should cover legacy prefix ordering, redundant REX prefixes, WAIT behavior, REX2, VEX2/VEX3 encodings, XOP map rejection, EVEX decorator extraction, illegal VEX/EVEX plus legacy prefix combinations, and maximum-length prefix failures.
