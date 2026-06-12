# Research: sources/newlib-cygwin/winsup/cygwin/pseudo-reloc.cc

## Purpose

`pseudo-reloc.cc` applies MinGW/Cygwin runtime pseudo relocations during process or DLL initialization. It fixes auto-import references by patching target addresses in the loaded image, temporarily relaxing page protection when necessary.

## Important APIs/Data Structures

The public entry point is `_pei386_runtime_relocator`, with a Cygwin form taking `per_process *u` and a non-Cygwin form using linker symbols `__RUNTIME_PSEUDO_RELOC_LIST__`, `__RUNTIME_PSEUDO_RELOC_LIST_END__`, and `_image_base__`.

Important relocation records are `runtime_pseudo_reloc_item_v1`, `runtime_pseudo_reloc_item_v2`, and `runtime_pseudo_reloc_v2`. Helper functions include `__report_error`, `auto_protect_for`, `__write_memory`, and `do_pseudo_reloc`.

## Control Flow

`_pei386_runtime_relocator` locates the relocation list and image base, then calls `do_pseudo_reloc`. The relocation routine first ignores lists too small to contain entries, detects optional v1 headers, and distinguishes v1 from v2 by header magic.

For v1 records, it adds each record's addend to the DWORD at `base + target` and writes it back. For v2 records, it validates the protocol version, walks each record, resolves the import address through `base + sym`, reads the existing target value according to the bit width in `flags`, sign-extends where required, adjusts by the imported symbol address, and writes the value back. AArch64 has special cases for 12-bit and 21-bit instruction relocations.

`__write_memory` calls `auto_protect_for`, which caches the current memory region, changes protection to writable if necessary, and restores the previous region when moving regions or when called with `NULL`.

## Dependencies

The file depends on Windows memory APIs (`VirtualQuery`, `VirtualProtect`), PE image base/linker symbols, Cygwin `per_process` metadata, `cygwin_internal` for fatal startup exit, and Cygwin output helpers for early failure messages. It also includes non-Cygwin fallback behavior for MinGW.

## Integration Points

This code runs very early in runtime initialization before normal Cygwin stdio may be usable. It integrates with binutils-generated pseudo-relocation sections and with `pinfo::status_exit`, which recognizes `STATUS_ILLEGAL_DLL_PSEUDO_RELOCATION` as a startup failure already reported here.

## Risks

Patching image memory is architecture- and relocation-format-sensitive. Unsupported versions or bit widths deliberately abort. On x86_64 Cygwin, 32-bit relocation overflow is fatal. `auto_protect_for` is explicitly not thread-safe and assumes loader initialization context. Bad relocation data can write to arbitrary image addresses.

## Test/Build Signals

Build coverage should include architectures with and without 64-bit and AArch64 relocation cases. Runtime tests should exercise DLL auto-imports requiring v1 and v2 pseudo relocations, read-only target sections, invalid relocation version/width error paths, and x86_64 32-bit overflow diagnostics during startup.
