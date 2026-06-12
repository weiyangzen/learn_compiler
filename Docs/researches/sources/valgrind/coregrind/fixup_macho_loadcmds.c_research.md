# Research: sources/valgrind/coregrind/fixup_macho_loadcmds.c

## Purpose

`fixup_macho_loadcmds.c` is a Darwin build-time helper that post-processes Valgrind tool executables after linking. It repairs Mach-O load commands for two Darwin-specific requirements: restoring a missing `__UNIXSTACK` segment when old Xcode 4 linkers omit it, and changing `__PAGEZERO.vmaddr` to zero for Yosemite-era and newer kernel validation. The program is not Valgrind runtime code; it is a normal hosted C program built by `coregrind/Makefile.am`.

## Important APIs/Data Structures

- `ImageInfo` tracks the mapped file (`img`, `img_szB`) and selected thin Mach-O image (`macho_img`, `macho_img_szB`) inside a possible fat binary.
- Local Valgrind-style scalar aliases include `UChar`, `HChar`, `UInt`, `Bool`, `UWord`, `SizeT`, `Addr`, and `ULong`.
- Mach-O structures are central: `fat_header`, `fat_arch`, `mach_header_64`, `load_command`, `segment_command_64`, `thread_command`, and `x86_thread_state64_t`.
- `fail()` is the fatal error API. It prints a helper-specific message and exits.
- `map_image_aboard()` maps the executable read-write, locates the host architecture slice in a fat binary, validates bounds, and returns `32` or `64`.
- `modify_macho_loadcmds()` scans and mutates Mach-O load commands.
- `is_plausible_tool_exe_name()` restricts targets to names ending in `-x86-darwin` or `-amd64-darwin`.

## Control Flow

`main()` requires three arguments: stack address, stack size, and the tool executable path. It parses the two hex numbers, checks that the executable name looks like a Darwin Valgrind tool, then calls `modify_macho_loadcmds()` with stack start computed as `stack_addr - stack_size`.

`modify_macho_loadcmds()` maps the file. If the selected image is 32-bit Mach-O, it reports that no changes are needed and unmaps. For 64-bit images, it scans load commands and records the first `__UNIXSTACK`, `__LINKEDIT`, `__PAGEZERO`, and x86_64 initial RSP from `LC_UNIXTHREAD`.

The function then validates that initial RSP equals `expected_stack_start + expected_stack_size`. If `__UNIXSTACK` already exists, it validates address, size, protections, `nsects`, and flags. Protection expectations vary with `DARWIN_VERS`: macOS 10.15 and newer require maxprot `3`, macOS 10.14 accepts `3` or `7`, and older versions require `7`.

If `__UNIXSTACK` is absent, the helper converts a minimally usable `__LINKEDIT` segment into `__UNIXSTACK` by overwriting segment name, address, size, file offsets, file size, and protections. Finally, for `DARWIN_VERS >= DARWIN_10_10`, it requires `__PAGEZERO` and writes `vmaddr = 0`. The mapped file is unmapped at exit, committing changes through `MAP_SHARED`.

## Dependencies

- Compiles only on Apple i386 or x86_64 hosts; preprocessor checks define `PLAT_x86_darwin` or `PLAT_amd64_darwin`.
- Includes Darwin Mach-O and thread-state headers: `mach-o/loader.h`, `mach-o/nlist.h`, `mach-o/fat.h`, and `mach/i386/thread_status.h`.
- Requires `config.h` with `DARWIN_VERS` and Darwin version constants produced by `configure.ac`.
- Uses POSIX file APIs: `stat`, `open`, `mmap`, `munmap`, `close`, and shared writable mappings.
- Depends on endianness conversion through `ntohl` for fat binary metadata.

## Integration Points

- Built only on Darwin by `sources/valgrind/coregrind/Makefile.am` as `fixup_macho_loadcmds`.
- Intended to be called by Darwin tool-linking machinery after `/usr/bin/ld` has produced a tool executable using Valgrind stack/load-address flags.
- Consumes stack address and size values derived from configure-time load address decisions and Darwin linker arguments.
- Mutates tool executables named according to Valgrind's platform convention, such as `*-x86-darwin` or `*-amd64-darwin`.
- Its `DARWIN_VERS` behavior is coupled to the version mapping in `configure.ac`.

## Risks

- The load-command scanner aborts on any unrecognized command. New Mach-O load command types can break the helper even if the executable is otherwise valid.
- Fat binary handling chooses the architecture matching the host compiler architecture, not an arbitrary requested slice. Cross-architecture post-processing would need care.
- Bounds checks validate the selected Mach-O slice, but load command iteration trusts `cmdsize` enough to advance through commands after the header-level size check.
- Reusing `__LINKEDIT` as `__UNIXSTACK` is intentionally a linker workaround; if a statically linked tool later needs meaningful `__LINKEDIT`, this mutation would be unsafe.
- `__PAGEZERO.vmaddr` is changed unconditionally for Darwin 10.10+ once found; unintended input binaries could be damaged, which is why name plausibility is checked.
- The helper only handles 64-bit stack fixup. It reports no modifications for 32-bit Mach-O files.

## Test/Build Signals

- Building `coregrind` on Darwin should compile `fixup_macho_loadcmds` from this file with `-I$(top_srcdir) -I$(top_builddir) -g -Wall`.
- Running the helper with invalid argument count, non-hex stack values, or an implausible executable name should fail early.
- On a valid 32-bit tool executable, stderr should report that it is a 32-bit Mach-O file and no modifications are needed.
- On a valid 64-bit executable with correct `LC_UNIXTHREAD`, stderr should report the expected initial RSP.
- If `__UNIXSTACK` already exists and validates, stderr should report that no stack modification was needed; on affected binaries without it, stderr should report conversion from `__LINKEDIT` to `__UNIXSTACK`.
- On Darwin 10.10+, a successful run should also report changing `__PAGEZERO.vmaddr` to `0x0`.
