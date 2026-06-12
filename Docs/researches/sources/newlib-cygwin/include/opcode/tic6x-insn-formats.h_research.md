# Research: sources/newlib-cygwin/include/opcode/tic6x-insn-formats.h

## Purpose

`tic6x-insn-formats.h` is the macro-expanded instruction-format registry for TI C6X opcode support. It defines temporary helper macros for describing 16-bit and 32-bit instruction field layouts, then emits many `FMT(...)` records corresponding to SPRUFE8 appendices C through H and documented corrections. It is intended to be included after defining `FMT`.

## Important APIs/Data Structures

The external interface is `FMT(name, size, value, mask, fields)`, where `name` is a format identifier, `size` is 16 or 32, `value` and `mask` describe opcode matching, and `fields` describes named bitfields. The field helper macros build initializer fragments for a structure defined elsewhere, described in the file comment as `tic6x_insn_format` from `tic6x.h`.

`SAT`, `BR`, and `DSZ` compute compact-instruction expansion bits using positions such as `TIC6X_COMPACT_SAT_POS`, `TIC6X_COMPACT_BR_POS`, and `TIC6X_COMPACT_DSZ_POS`. `BFLD` describes one bit slice, while `BFLD1` through `BFLD4` aggregate slices. `FLD` maps a field name to a single bit slice through `CONCAT2(tic6x_field_, name)`. `COMPFLD` maps a field to multiple noncontiguous bit slices.

Field-group macros such as `CFLDS*`, `NFLDS*`, `SFLDS*`, and `FLDS*` build arrays for predicated 32-bit, nonconditional 32-bit, compact 16-bit with side bit, and compact/plain formats. The emitted formats cover D, L, M, S, load/store/data movement, and no-functional-unit instruction groups.

## Control Flow

There is no runtime control flow. Compile-time macro expansion is the core behavior: helper macros are defined, many `FMT` rows are emitted, then all helpers are undefined. Consumers can define `FMT` to generate enum entries, initializer rows, lookup tables, or validation metadata. The file ordering follows architecture appendices, with comments indicating corrections where the appendix is wrong or incomplete.

## Dependencies

The file depends on `FMT`, `CONCAT2`, `tic6x_field_*` identifiers, `tic6x_insn_format` field shapes, and compact-position macros from `tic6x.h`. It assumes the includer can accept initializer fragments like `N, { ... }` for field-count-plus-array representations. It also depends on consumers understanding that some compact fields are composite and noncontiguous.

## Integration Points

The format records integrate instruction opcode tables with encoder/decoder bitfield extraction. Instruction definitions can refer to format names such as `d_load_store`, `l_1_or_2_src`, `m_mpy`, `s_branch`, `s_mvk`, `nfu_nop_idle`, or compact forms like `d_doff4_dsz_0xx` and `s_sbs7`. The named fields (`src1`, `src2`, `dst`, `creg`, `z`, `mode`, `offsetR`, `baseR`, `cst`, `mask`, and others) are the bridge between opcode semantics and raw bit positions.

## Risks

This file is highly sensitive to initializer shape: any change to `tic6x_insn_format` or field-array limits must be synchronized with all helper macros. Composite fields encode noncontiguous bit slices; errors may pass compilation but produce wrong assembly/disassembly. The file intentionally works around architecture-documentation issues, so removing comments or "corrected" formats can reintroduce known manual mismatches. It has no include guard by design and requires `FMT` to be defined correctly before inclusion.

## Test/Build Signals

Build signals include successful inclusion under every intended `FMT` definition and clean compilation after all temporary macros are undefined. Functional tests should decode and encode representative 32-bit and 16-bit instructions from D, L, M, S, and NFU groups, including predicated and nonconditional formats, compact saturation/branch/DSZ forms, composite constants, nonaligned load/store formats, and corrected NFU formats such as `nfu_nop_idle`, `nfu_dint`, `nfu_rint`, `nfu_swe`, and `nfu_spmask`.
