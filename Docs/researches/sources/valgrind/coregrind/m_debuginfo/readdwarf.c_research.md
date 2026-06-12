# Research: sources/valgrind/coregrind/m_debuginfo/readdwarf.c

## Purpose

`readdwarf.c` implements Valgrind's private DWARF line-table and call-frame-information readers for supported Unix-like hosts. It parses DWARF2/3/4/5 `.debug_line` data via `.debug_info` compile-unit metadata, contains disabled legacy DWARF1 line-code, and reads `.eh_frame`/`.debug_frame` CIE/FDE streams into compact internal CFI summaries.

## Important APIs/data structures

- Exported entry points are `ML_(read_debuginfo_dwarf3)`, `ML_(read_debuginfo_dwarf1)`, and `ML_(read_callframe_info_dwarf3)`.
- `DebugLineInfo` stores one line-table header: length, version, header length, min instruction length, max ops per instruction, line base/range, and opcode base.
- `UnitInfo` stores compile-unit line metadata: compilation directory cursor, name cursor, statement-list offset, and DWARF64 flag.
- `LineSMR` is the DWARF line-number program state machine register set, including current and previous address/file/line.
- LEB128 and initial-length helpers include `step_leb128`, `step_leb128U`, `step_leb128S`, `step_initial_length_field`, and `read_initial_length_field`.
- Line-table helpers include `process_extended_line_op`, `get_line_str`, `get_line_ndx`, `skip_line_form`, `read_dwarf2_lineblock`, `lookup_abbrev`, and `read_unitinfo_dwarf2`.
- CFI state uses `RegRule`, `UnwindContext`, `AddressDecodingInfo`, and `CIE`.
- CFI parsing and conversion helpers include `summarise_context`, `copy_convert_CfiExpr_tree`, `step_encoded_Addr`, `dwarfexpr_to_dag`, `run_CF_instruction`, `show_CF_instruction`, and `run_CF_instructions`.

## Control flow

For line information, `ML_(read_debuginfo_dwarf3)` iterates compilation-unit blocks in `.debug_info`, validates DWARF versions 2 through 5, reads `DW_AT_name`, `DW_AT_comp_dir`, and `DW_AT_stmt_list` from the CU's first DIE using `.debug_abbrev`, and then calls `read_dwarf2_lineblock` at the corresponding `.debug_line` offset. The line-block reader parses the prologue, directory table, file table, and line-number bytecode. It records ranges by calling `ML_(addLineInfo)` whenever the line state advances from a previous statement boundary. DWARF5 directory/file formats are handled through LNCT/form descriptors and string forms such as `DW_FORM_line_strp`.

For CFI, `ML_(read_callframe_info_dwarf3)` walks a frame section as a sequence of CIEs and FDEs. CIEs are stored in an expandable private array with code/data alignment factors, return-address register, augmentation state, address encoding, and initial instructions. FDEs locate their CIE, decode initial location and range, skip augmentation data, optionally avoid duplicate ranges already read from another frame section, run CIE instructions to establish restore defaults, then run FDE instructions with recording enabled. Each location advance triggers `summarise_context`, which converts the active unwind state to a platform-specific `DiCfSI_m` and stores it with `ML_(addDiCfSI)`.

## Dependencies

The file is compiled only for Linux, Darwin, Solaris, and FreeBSD host builds. It includes core basics, debuginfo, libc wrappers, assertions, options, xarrays, tool interface, `priv_misc.h`, `priv_image.h`, `priv_d3basics.h`, `priv_tytypes.h`, `priv_storage.h`, and its own `priv_readdwarf.h`. It depends heavily on architecture/platform macros for DWARF register numbers, CFI register counts, and `DiCfSI_m` fields.

## Integration points

ELF and Mach-O readers supply section slices and frame-section AVMAs. Parsed line rows are stored through `ML_(addLineInfo)` in `DebugInfo::loctab`; parsed CFI summaries are stored through `ML_(addDiCfSI)` and later canonicalized into searchable CFI arrays. `dwarfexpr_to_dag` creates temporary `CfiExpr` DAGs that `copy_convert_CfiExpr_tree` copies into `DebugInfo::cfsi_exprs` using the expression constructors declared in `priv_storage.h`. Diagnostic dumping is controlled by `DebugInfo` flags such as `ddump_line`, `ddump_frames`, `trace_cfi`, and `trace_symtab`.

## Risks

- Endianness and pointer-size assumptions are explicit: initial length and primitive cursor reads use host layout, relying on non-cross-architecture operation.
- The line reader silently tolerates invalid file and directory indexes by mapping them to unknown entries, which improves robustness but can hide malformed input.
- DWARF5 line forms are only supported for known path and directory-index forms; unknown forms call `ML_(symerr)`.
- DWARF1 support is disabled despite a public declaration, so callers should not rely on active DWARF1 parsing from this implementation.
- CFI summarization is intentionally lossy and target-specific; unsupported registers or expressions cause that range to be skipped.
- `N_RR_STACK` is small, so unusual CFI with deep remember/restore nesting can fail.
- Address decoding for `.eh_frame` contains documented historical compromises around absolute pointers, relocation, and bias application.
- `the_CIEs` and `N_CIEs` are static globals reused across calls; the code is not designed for concurrent frame parsing.
- The CFI range sanity check rejects zero/negative and very large ranges, which may drop unusual but valid records.

## Test/build signals

Strong signals include line lookup for DWARF2, DWARF3, DWARF4, and DWARF5 objects; use of `.debug_line_str`, alternate `.debug_str`, and malformed file/directory indexes; stack unwinding through `.eh_frame` and `.debug_frame`; duplicate-CFI avoidance when both sections are present; and architecture coverage for x86, amd64, ARM, ARM64, s390x, MIPS, nanomips, and RISC-V. Diagnostic equivalence with `readelf --debug-dump=line` and `readelf --debug-dump=frames` is a useful manual signal because the implementation has dedicated dump modes modeled after readelf output.
