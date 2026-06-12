# Research: sources/yasm/modules/objfmts/bin/bin-objfmt.c

## Purpose
This file implements flat binary output (`bin`) and DOS `.EXE` output (`dosexe`). It resolves section addresses, applies `org`, handles section layout attributes, writes raw bytes, optionally emits map files, and wraps flat output with a DOS MZ header for `dosexe`.

## Important APIs/Data Structures
Key structures are `bin_section_data` for per-section layout attributes and computed starts, `yasm_objfmt_bin` for object-format state including map flags and `org`, `bin_symrec_data` for generated `section.<name>.start/vstart/length` symbols, `bin_group` for LMA/VMA ordering trees, and `bin_objfmt_output_info` for output state. The file exports `yasm_bin_LTX_objfmt` and `yasm_dosexe_LTX_objfmt`.

## Control Flow
`bin_objfmt_output` validates `org`, checks unsupported extern/global/common symbols, creates section groups, applies `follows` and `vfollows`, sorts and assigns LMA/VMA starts, emits an optional map, checks LMA overlaps, and writes each non-BSS section at `start - origin`. Bytecode output serializes values with `bin_objfmt_output_value`, which folds labels and special section symbols into absolute expressions and handles PC-relative values. `dosexe_objfmt_output` seeks past a 0x200-byte header, calls the flat binary writer, computes file/BSS sizes, then writes the MZ header and start IP.

## Dependencies
The implementation depends on Yasm object, section, symbol, expression, bytecode, intnum, directive, and warning APIs; queue macros; libc file I/O; optional `unistd.h`/`ftruncate`; and x86-oriented binary defaults. The only allowed debug format is `null`.

## Integration Points
It registers directives `[org]` and `[map]`, standard macros for NASM/TASM `org`, section-switch attributes such as `start`, `vstart`, `align`, `valign`, `follows`, `vfollows`, `nobits`, and `progbits`, and generated section symbols. Tests under `objfmts/bin/tests` exercise constants, ORG, far absolute references, RIP-relative addressing, and warning paths.

## Risks
Address assignment is complex and sensitive to alignment, follows loops, BSS placement, and LMA/VMA divergence. Binary output cannot support unresolved external references, common variables, or true relocations. Gaps in initialized sections are zero-filled with warnings. The DOS `.EXE` path requires a `start` symbol and manually writes header bytes, making size calculations and truncation behavior important.

## Test/Build Signals
Build success should register `bin` and `dosexe` modules. Test signals come from `bin_test.sh` comparing expected bytes and warnings for the binary fixtures, especially big ORG, truncated constants, floating conversion errors, and address-expression cases.
