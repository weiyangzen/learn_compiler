# Research: sources/uclibc-ng/ldso/ldso/dl-startup.c

## Purpose
Implements the generic dynamic-linker bootstrap sequence, from kernel entry stack parsing through self-relocation, loader initialization, vDSO loading, and transfer to the application entry point.

## Important APIs/Data Structures
Defines `_dl_auxvt`, `_dl_auxv_start`, `optional _dl_saved_dpnt`, `_dl_elf_main`, `and __libc_stack_end. The DL_START macro supplied by each architecture defines the concrete _dl_start signature. Uses struct elf_resolve`, `ElfW(auxv_t)`, `ElfW(Dyn)`, `DL_INIT_LOADADDR_BOOT`, `DL_BOOT_COMPUTE_GOT`, `DL_BOOT_COMPUTE_DYN`, `PERFORM_BOOTSTRAP_RELOC`, `and _dl_get_ready_to_run`.

## Control Flow
Startup locates `argc`, `argv`, `envp`, `and auxv on the initial stack`, `records auxv entries`, `finds the loader ELF header and load address`, `computes GOT and dynamic section pointers`, `parses the loader dynamic section`, `applies RELR/relative/bootstrap relocations to ldso itself`, `copies auxv to global storage`, `calls _dl_get_ready_to_run`, `loads vDSO symbols from AT_SYSINFO_EHDR`, and returns or jumps to the executable entry.

## Dependencies
Depends heavily on architecture headers for entry assembly, load-address math, relocation macros, and final `START` handoff. Also depends on `load_vdso` and common loader initialization outside this file.

## Integration Points
This is the first C-level loader code executed. It connects architecture `_start` stubs to generic dependency loading and relocation.

## Risks
Before self-relocation, no normal globals or external function calls are safe. The bootstrap assumes ldso relocations are relative or covered by `ARCH_NEEDS_BOOTSTRAP_RELOCS`. Incorrect auxv or stack parsing prevents startup.

## Test/Build Signals
Validation requires architecture startup tests, standalone loader invocation, prelink/`AT_BASE` edge cases, debug early stderr paths, and successful transfer to an executable with constructors.
