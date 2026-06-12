# Research: sources/nasm/asm/parser.c

## Purpose

`parser.c` converts one preprocessed NASM source line into an `insn` structure. It recognizes labels, prefixes, `TIMES`, data declarations, `INCBIN`, ordinary instruction operands, memory references, immediate expressions, register operands, EVEX-style decorators, size overrides, segment overrides, and extended data operands. It also frees parser-owned extended operand allocations after the assembler has consumed an instruction.

## Important APIs/data structures

- `insn *parse_line(char *buffer, insn *result, const int bits)` is the exported parser entry point. It resets the scanner on `buffer`, fills `result`, defines labels, evaluates operands, and returns `result` even for many recoverable parse errors.
- `void cleanup_insn(insn *i)` releases extended data operands hanging off `i->eops`.
- `static struct tokenval tokval` is the shared scanner token state used by the parser helpers.
- `operand` fields populated here include `type`, `opflags`, `offset`, `segment`, `wrt`, `basereg`, `indexreg`, `scale`, `eaflags`, `decoflags`, `xsize`, and hint fields.
- `extop` chains represent data directive operands, including numbers, strings, transformed strings, floats, reserves, nested subexpressions, and DUP counts.
- `struct eval_hints` carries addressing hints from expression evaluation into memory-reference operands.

## Control flow

`parse_line()` starts by resetting `stdscan`, clearing the output instruction, setting defaults (`times = 1`, `opcode = I_none`, current `location`, current bitness, current optimization flags), and ignoring blank lines. If the first token is an identifier, it treats it as a potential label, consumes an optional colon, warns about orphan colonless labels, and defines the label immediately unless the instruction is `EQU`.

Before the opcode, the parser handles `TIMES` by evaluating a constant expression and handles instruction prefixes through `add_prefix()`. Prefix-only lines become a notional `RESB 0` instruction so prefixes can be emitted or represented consistently.

For `DB`-family opcodes and `INCBIN`, `parse_line()` delegates to `parse_eops()`. That helper parses extended operands separated by commas, handles `?` reserves, `%(...)` nested lists, size overrides, strings, string transforms, signed floats, expressions, and DUP syntax. `INCBIN` receives additional validation for filename and numeric offset/count operands.

For normal instructions, `parse_line()` initializes all operand slots, then loops up to `MAX_OPERANDS`. Each operand pass handles size/specifier tokens, memory-reference starts (`[`, MASM `PTR`, `&`), expression evaluation, displacement-before-bracket syntax, segment overrides, MIB address syntax, bracket validation, decorator parsing, and error recovery. It then classifies the evaluated expression as memory, immediate, rounding/SAE decorator, or register/register-set and fills the operand fields accordingly.

Memory-reference conversion is split between `parse_mref()`, which extracts base/index/scale/offset/segment/WRT information from an expression vector, and `mref_set_optype()`, which applies memory operand classes, RIP-relative/default-ABS behavior, FS/GS flags, vector-memory classes, and selector matching. Immediate conversion uses relocation helpers and `set_imm_flags()` to mark constants that fit special encodings. Register conversion validates register expression shape and applies `nasm_reg_flags`.

## Dependencies

The parser depends on `stdscan` for tokenization, `evaluate()` and expression helpers for expression trees, `define_label()` for labels, global assembly state from `nasm.h` (`location`, `globl`, `optimizing`, `tasm_compatible_mode`), register metadata (`nasm_reg_flags`, `nasm_regvals`), instruction metadata (`insns.h`, `tables.h`), floating-point conversion (`float_deffmt`, `float_const`), string transforms, diagnostics, and assembler-side constants such as operand type flags, prefix slots, effective-address flags, and decorator masks.

## Integration points

- `nasm.c` calls `parse_line()` for each preprocessed non-directive line and then calls `process_insn()` and `cleanup_insn()`.
- The expression evaluator calls back into `stdscan`, so parser control flow often depends on the token left in `tokval` after `evaluate()`.
- Label integration happens before instruction assembly through `define_label()`, using either the current segment or absolute segment state.
- Addressing decisions integrate with global defaults such as `globl.bits`, `globl.rel`, `globl.reldef`, and `location.segment`.
- Optimization integrates through `result->opt`, `STRICT`, immediate fit flags, and disabling jump relaxation when explicit short/near/byte sizes are seen.
- Decorator fields (`decoflags`, `evex_rm`, `evex_brerop`) feed later instruction matching/encoding logic.

## Risks

- `tokval` is a file-global scanner state; helper functions must preserve scanner state carefully when peeking or pushing back tokens.
- The label-versus-instruction ambiguity is resolved by restart logic. Changes around colonless labels, `EQU`, or `TOKEN_INSN` can alter accepted source syntax.
- Memory parsing supports several syntaxes, including nested brackets, segment overrides, MASM/TASM compatibility behavior, displacement-before-bracket syntax, and MIB references. Small changes can affect long-standing assembly dialect compatibility.
- Some parse errors are recoverable and still return an `insn`; later stages rely on `opcode = I_none` or diagnostics to suppress bad output.
- Extended operands allocate nested `extop` structures and sometimes owned string buffers; every successful parse path must remain paired with `cleanup_insn()`.
- Forward-reference and unknown-expression optimism affects instruction matching across passes. Tightening it can break convergence or change encodings.

## Test/build signals

- Build coverage must include all token, operand, decorator, expression, and register constants generated or declared by neighboring NASM tables.
- Parser tests should cover blank lines, labels with and without colons, `EQU`, prefix-only lines, `TIMES`, `DB`/`DW`/`DD` strings and floats, `DUP`, `INCBIN`, immediate sizes, register sets, segment overrides, RIP-relative/default-ABS memory references, MIB syntax, EVEX opmask/zeroing/broadcast/rounding/SAE decorators, and TASM-compatible size behavior.
- Error-path tests should check missing commas, missing brackets, invalid segment overrides, invalid register expressions, bad DUP counts, bad `INCBIN` parameter shapes, and cleanup after failed extended operand parsing.
