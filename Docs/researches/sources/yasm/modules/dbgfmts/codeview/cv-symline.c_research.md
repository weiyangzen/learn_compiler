# Research: sources/yasm/modules/dbgfmts/codeview/cv-symline.c

## Purpose
`cv-symline.c` generates CodeView 8 symbol and line-number information. It builds `.debug$S` subsections for filename strings, source file checksums, per-section line records, object/compile records, labels, and data symbols.

## Important APIs/Data Structures
- `enum cv8_symheadtype` identifies CodeView subsection types: symbols, line numbers, filename string table, and source file info.
- `enum cv_symtype` defines supported CodeView symbol record types, including CV8 object, label, data, procedure, and compile records.
- `cv8_symhead` tracks subsection headers and start/end bytecodes for length calculation.
- `cv8_fileinfo` references one `cv_filename` for checksum record output.
- `cv8_linepair`, `cv8_lineset`, and `cv8_lineinfo` collect line-number offsets grouped by source file and section.
- `cv_sym` is a small format-string-driven symbol record representation.
- Bytecode callbacks serialize subsection headers, file info, line info, and symbol records.
- `yasm_cv__generate_symline()` is the exported generator.

## Control Flow
Generation first traverses linemap filenames and records each file with `cv_dbgfmt_add_file()`, including absolute path and MD5 digest. It creates or fetches `.debug$S`, emits the filename string table, aligns to four bytes, emits the file-info/checksum table, traverses code sections to collect line pairs, emits line-number subsections, then emits object/compile symbols and label/data symbols from the symbol table. Each logical CodeView record is represented as a Yasm bytecode with a custom `tobytes` callback.

## Dependencies
The file depends on libyasm section, bytecode, object, linemap, symtab, symbol, value, MD5, data-value, align, path, environment, and diagnostic APIs. It includes `cv-dbgfmt.h` for shared `yasm_dbgfmt_cv` and `cv_filename` state and uses `yasm_cv__append_bc()` from `cv-dbgfmt.c`.

## Integration Points
`cv-dbgfmt.c` invokes this generator from the module `generate` callback. Object-format output later calls the bytecode `tobytes` callbacks to serialize CodeView data. `cv_out_sym()` emits symbol references using Yasm value callbacks so section-relative and section-index relocations are integrated with the normal output path.

## Risks
- `cv_dbgfmt_add_file()` calls a fatal error if a source file cannot be opened for MD5 calculation, so debug generation depends on source files being present.
- Line data skips bytecodes when the next bytecode has the same offset, which may hide zero-length line markers.
- The CodeView record formats are partly marked incomplete/unofficial, so interoperability with newer consumers may be fragile.
- Several print and calc_len callbacks intentionally internal-error because lengths are precomputed; accidentally recalculating these bytecodes would fail.
- Symbol generation ignores names starting with `.` and uses a placeholder data type (`0x20`) for data symbols.

## Test/Build Signals
Tests should assemble with CodeView enabled and inspect `.debug$S` for filename string table, MD5 checksum records, line records sorted/grouped by section, object and compile records, label records for code symbols, and local/global data records. Build signals include successful linkage with MD5/path helpers and the module-level generator.
