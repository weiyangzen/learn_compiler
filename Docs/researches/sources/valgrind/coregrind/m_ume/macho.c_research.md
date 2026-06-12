# Research: sources/valgrind/coregrind/m_ume/macho.c

## Purpose

`m_ume/macho.c` implements user-mode executable loading for Mach-O programs on Darwin. It handles thin and fat Mach-O files, maps executable and dylinker segments into the client address space, creates the initial stack, extracts thread/entry state, and fills `ExeInfo` for process startup.

## Important APIs and Data Structures

- `VG_(match_macho)(hdr, len)` recognizes thin Mach-O and fat Mach-O magic for the current word size.
- `VG_(load_macho)(fd, name, info)` is the public loader entry point.
- `load_info_t` accumulates mapped stack bounds, text address, executable entry, dylinker entry, dylinker offset, maximum mapped address, and text slide.
- `load_mach_file()` dispatches to thin or fat loading based on magic.
- `load_fat_file()` selects the architecture slice matching the Valgrind build.
- `load_thin_file()` parses Mach-O load commands and verifies required executable/dylinker pieces.
- `load_segment()` maps `LC_SEGMENT`/`LC_SEGMENT_64` file-backed and anonymous zero-fill regions.
- `load_genericthread()`, `load_unixthread()`, `load_thread()`, and `handle_lcmain()` extract entry/stack state for old and newer Darwin startup styles.
- `load_dylinker()` and `open_dylinker()` recursively load `LC_LOAD_DYLINKER`.

## Control Flow

`VG_(load_macho)()` stats the executable, initializes `load_info_t`, and calls `load_mach_file()` for an `MH_EXECUTE` image. Fat files are scanned for the current CPU type and then loaded as a thin slice. Thin loading reads the Mach-O header, reads the load-command block, and walks commands.

Segment commands are validated against file bounds and mapped at their requested address plus linker offset and text slide. Page-zero segments are deliberately skipped because Valgrind's own process image already has page-zero behavior. `LC_UNIXTHREAD` maps or records a stack and extracts the static entry point; `LC_MAIN` creates a stack at a Valgrind-chosen address; `LC_LOAD_DYLINKER` opens and loads dyld, and dyld's entry becomes the actual initial IP for dynamic executables.

After successful loading, `VG_(load_macho)()` writes `ExeInfo` fields including `entry`, `init_ip`, stack bounds, text address, dynamic flag, executable path, and a duplicated executable fd. Static executables with a nonzero text slide are rejected.

## Dependencies

This file is compiled only on Darwin and depends on Mach/Mach-O system headers, Darwin version macros, architecture macros, client address-space manager APIs, syscall wrappers, options and client state, `VG_(client_rlimit_stack)`, `VG_(clo_main_stacksize)`, and `priv_ume.h`.

## Integration Points

`m_ume/main.c` selects this loader on Darwin. The produced stack/text/entry fields are consumed by Valgrind startup image construction and scheduler initialization. Dylinker loading integrates Valgrind's process startup with Darwin dynamic linking. `VG_(cl_exec_fd)` supports debugger attachment and executable identity.

## Risks

The loader encodes several Darwin-version and architecture assumptions, especially around `LC_MAIN`, dyld text offsets, page-zero size, and thread-state flavors. Load-command bounds checks are essential because malformed files otherwise influence mappings. Custom stack handling assumes stack mappings are represented by Mach-O commands. Dylinker paths must be absolute. The file includes multiple FIXME-style comments indicating approximations around max protections, stack segment marking, ASLR/text sliding, and `brkbase`.

## Test and Build Signals

Build signals include successful Darwin-only compilation for supported x86 and amd64 configurations and version-gated `LC_MAIN`/dyld offset paths. Runtime signals include loading thin and fat Mach-O executables, dynamic programs through dyld, malformed load-command rejection, page-zero handling, correct initial stack bounds, monitor/debugger access through `VG_(cl_exec_fd)`, and clear failure for unsupported architecture slices or static slide cases.
