# Research: sources/yasm/modules/objfmts/coff/coff-objfmt.c

## Purpose
Implements Yasm's COFF-family object formats: standard COFF, Win32 COFF, Win64 COFF, and the `x64` alias. It owns object-format creation, section declaration semantics, relocation selection, symbol-table output, string-table output, Win32 SAFESEH/export directives, and Win64 unwind directive integration.

## Important APIs/Data Structures
Core object-format state lives in `yasm_objfmt_coff`, which records machine type, Win32/Win64 mode flags, parse-time section numbering, `.file` symbol data, active `.def` state, active Win64 procedure-frame state, and the special `..imagebase` symbol.

`coff_section_data` is attached to each `yasm_section` and stores COFF section number, flags, physical address, raw-data pointer, section size, relocation pointer/count, internal no-base behavior, string-table name offset, and debug-section status.

`coff_symrec_data` is attached to symbols and stores forced visibility, final COFF symbol-table index, type, storage class, auxiliary entry count/type, and file auxiliary data.

`coff_reloc` extends `yasm_reloc` with COFF relocation types for i386 and AMD64. `coff_objfmt_output_info` carries state through output passes: object, objfmt, diagnostics, file, scratch buffer, current section data, running section address, symbol index, all-symbols mode, and string-table offset.

The file registers `yasm_coff_LTX_objfmt`, `yasm_win32_LTX_objfmt`, `yasm_win64_LTX_objfmt`, and `yasm_x64_LTX_objfmt` as Yasm object-format modules.

## Control Flow
Creation starts in `coff_common_create`, which rejects non-x86 architectures, creates the special `.file` symbol, and initializes shared state. `coff_objfmt_create`, `win32_objfmt_create`, and `win64_objfmt_create` then select machine IDs, module descriptors, mode flags, and special symbols such as `@feat.00` or `..imagebase`.

Section creation flows through `coff_objfmt_init_new_section`, which attaches `coff_section_data` and creates the section symbol. Section switches flow through `coff_objfmt_section_switch`, which maps section names and directive parameters to COFF flags, default alignments, BSS reservation behavior, no-base behavior, long-name truncation for standard COFF, and redeclaration warnings.

Output starts in `coff_objfmt_output`. It rejects unterminated Win64 procedure frames, records the source filename in the `.file` auxiliary symbol, reserves header space, counts symbols to assign final indexes, emits section raw data and relocation records, emits the symbol table, emits the string table, then seeks back to write the COFF file header and section headers.

Bytecode output passes through `coff_objfmt_output_bytecode`, which delegates value handling to `coff_objfmt_output_value`. That value handler first tries simple constant output, then creates COFF relocations for external/cross-section/section-relative/PC-relative/segment references and writes the addend bytes.

Directive control flow covers `.ident`, `.def/.scl/.type/.endef`, `.secrel32`, Win32 `.export` and `.safeseh`, and Win64 frame directives. Win64 `[PROC_FRAME]` begins unwind collection, prologue directives add `coff_unwind_code` entries, `[ENDPROLOG]` records prologue end, and `[ENDPROC_FRAME]` emits `.xdata` unwind info plus `.pdata` function lookup records.

## Dependencies
Depends heavily on libyasm object, section, symbol, bytecode, expression, value, warning/error, and architecture APIs. It includes `coff-objfmt.h` for Win64 unwind structures and includes generated `win64-nasm.c` and `win64-gas.c` macro arrays.

External C dependencies are limited to utility headers, `time.h`, file I/O, and environment access. Deterministic test output depends on `YASM_TEST_SUITE`, which forces the COFF timestamp to zero.

## Integration Points
Build integration is supplied by adjacent CMake and Automake files that generate macro C sources before compiling this implementation. Runtime integration is through Yasm's object-format module table and callback slots: create, output, destroy, add default section, initialize new section, switch section, and get special symbol.

The file integrates with `win64-except.c` through `yasm_win64__uwinfo_create`, `yasm_win64__uwinfo_destroy`, and `yasm_win64__unwind_generate`. It integrates with parsers through directive tables for NASM and GAS syntaxes.

## Risks
Relocation selection is the highest-risk area. It differs by machine, Win32 mode, Win64 IP-relative distance, `WRT ..imagebase`, section-relative expressions, segment references, and COMMON symbols.

Symbol-table output has several edge cases: forced symbols, auxiliary entries, absolute symbols, COMMON sizes, long names, local-symbol suppression, Win64's forced all-symbol output, and final relocation references by symbol index.

Section flags and alignments differ between standard COFF and Win32/Win64. Standard COFF truncates long section names, while Win32 uses the string table. `.pdata` and `.xdata` also require no-base relocations.

Win64 frame state is stateful and error-prone: nested procedures are rejected, prologue directives cannot occur after `[ENDPROLOG]`, and missing `[ENDPROC_FRAME]` is detected only during final output.

## Test/Build Signals
Build signals include successful generation of `win64-nasm.c` and `win64-gas.c`, compilation of this file with `win64-except.c`, and module registration for `coff`, `win32`, `win64`, and `x64`.

Regression signals include `coff_test.sh` for standard COFF output, fixture byte comparisons for symbol/relocation behavior, and deterministic timestamps when `YASM_TEST_SUITE=1`. Additional confidence for Win32/Win64-specific directives requires tests beyond the standard `-f coff` harness.
