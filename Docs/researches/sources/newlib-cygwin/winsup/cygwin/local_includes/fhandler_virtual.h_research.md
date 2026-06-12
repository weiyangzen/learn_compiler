# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/fhandler_virtual.h

## Purpose

`fhandler_virtual.h` provides small shared declarations for Cygwin virtual filesystem handlers. It defines the table entry shape used to map virtual path names to handler devices and virtual file types, plus a helper for converting virtual file types to directory-entry `d_type` values.

The header is intentionally narrow and complements the broader virtual handler classes declared in `fhandler.h`.

## Important APIs and Data Structures

`virt_tab_t` is the central data structure. Each entry contains:

- `name`: virtual entry name.
- `name_len`: cached name length.
- `fhandler`: an `fh_devices` value selecting the handler/device class.
- `type`: a `virtual_ftype_t` classifying the entry as file, symlink, directory, socket, pipe, character/block device, fd symlink, or filesystem-backed virtual entry.
- `format_func`: optional formatter callback with signature `off_t (*)(void *data, char *&)`, used to produce virtual file content into a dynamically returned buffer.

`_VN(s)` is a convenience macro that expands a string literal into the string and its length, avoiding repeated manual `sizeof(s) - 1` entries in virtual tables.

`virt_tab_search(const char *, bool, const virt_tab_t *, size_t)` is the lookup API exposed by this header. From the declaration, it searches a virtual table by name and likely supports exact or directory-aware matching through the boolean argument.

`virt_ftype_to_dtype(virtual_ftype_t type)` converts the virtual type enum to POSIX directory-entry type bytes. It maps `virt_directory` to `DT_DIR`, `virt_symlink` to `DT_LNK`, and `virt_file` to `DT_REG`; all other virtual types return `DT_UNKNOWN`.

## Control Flow

A virtual filesystem implementation defines a `virt_tab_t` table using `_VN()` for names and `virtual_ftype_t` for type classification. During path lookup or directory enumeration, code calls `virt_tab_search()` to locate the table entry for a path component.

When a directory entry is returned to userspace, `virt_ftype_to_dtype()` translates the entry's virtual type into the `dirent.d_type` byte where a direct mapping exists. If the virtual type has no precise `d_type` mapping in this helper, callers receive `DT_UNKNOWN` and must rely on stat-style metadata if they need more detail.

When a virtual regular file is opened or read, the `format_func` callback can be used by the owning handler to synthesize content into a `char *` buffer and report its length as an `off_t`.

## Dependencies

This header depends on declarations provided elsewhere for `fh_devices`, `virtual_ftype_t`, `off_t`, and directory-entry constants such as `DT_DIR`, `DT_LNK`, `DT_REG`, and `DT_UNKNOWN`. In practice, `virtual_ftype_t` is declared in `fhandler.h`, so include order or an umbrella include must make that type visible.

The callback shape depends only on opaque `void *data` input and a mutable `char *&` output reference, allowing different virtual filesystems to pass handler-specific context without exposing it here.

## Integration Points

The table entries integrate virtual path dispatch with Cygwin's fhandler device selection. `fh_devices` connects a matched virtual entry to the correct concrete `fhandler_*` class, while `virtual_ftype_t` connects lookup and readdir behavior to stat-like metadata.

`virt_ftype_to_dtype()` integrates virtual filesystem type metadata with `readdir()` output. The formatter callback integrates static virtual tables with generated file contents used by handlers such as `/proc`-style files.

## Risks

The type conversion helper intentionally covers only directory, symlink, and regular file values. Callers that assume every `virtual_ftype_t` maps to a specific `d_type` may lose information for sockets, pipes, device nodes, fd symlinks, and filesystem-backed virtual entries.

The `_VN()` macro is safe for string literals but would produce surprising lengths for pointers. Virtual table definitions should use literal names or otherwise provide explicit lengths.

`format_func` returns content through an owning raw pointer reference. Implementations must agree on allocation and lifetime rules or risk leaks, dangling pointers, or double frees.

Because this header lacks include guards or `#pragma once` in the visible content, it relies on surrounding include discipline if included more than once through different paths.

## Test and Build Signals

Build signals include successful compilation of all virtual filesystem implementations that define `virt_tab_t` tables or call `virt_tab_search()`. Include-order issues will show up as missing `fh_devices`, `virtual_ftype_t`, `off_t`, or `DT_*` declarations.

Runtime signals include correct lookup of virtual paths, correct `readdir()` names and `d_type` values for virtual directories, correct synthesized content from formatter callbacks, and correct behavior for non-file/non-directory virtual types that return `DT_UNKNOWN`.
