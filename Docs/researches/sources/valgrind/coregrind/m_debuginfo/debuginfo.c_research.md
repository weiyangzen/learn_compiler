# Research: sources/valgrind/coregrind/m_debuginfo/debuginfo.c

## Purpose

`debuginfo.c` is the top-level manager for Valgrind debug information. It owns the global `DebugInfo` list, reacts to object mapping and unmapping notifications, triggers platform-specific debug readers, canonicalises loaded tables, and exposes lookup APIs for symbols, source locations, object names, unwind metadata, section classification, and variable/data descriptions.

The file also defines the module's epoch model. Each `DebugInfo` is valid for a range of `DiEpoch` values, allowing callers to resolve addresses against either current or archived debug information when `--keep-debuginfo` is active.

## Important APIs and Data Structures

- `debugInfo_list`: global linked list of all allocated, active, and archived `DebugInfo` records.
- `DiEpoch` helpers: `VG_(current_DiEpoch)`, `advance_current_DiEpoch`, `is_DebugInfo_allocated`, `is_DebugInfo_active`, `is_DebugInfo_archived`, and `is_DI_valid_for_epoch` implement the allocated/active/archived lifecycle.
- Allocation and teardown: `alloc_DebugInfo`, `free_DebugInfo`, `discard_or_archive_DebugInfo`, `discard_syms_in_range`, and overlap helpers manage `DebugInfo` lifetime and cleanup of symbols, line tables, CFI, type metadata, variable info, and dedup pools.
- Mapping notification API: `VG_(di_notify_mmap)`, `VG_(di_notify_munmap)`, `VG_(di_notify_mprotect)`, `VG_(di_notify_vm_protect)`, `VG_(di_notify_pdb_debuginfo)`, and Darwin `VG_(di_notify_dsc)` drive acquisition and discard.
- Deferred loading: `VG_(di_load_di)`, `VG_(load_di)`, and `VG_(addr_load_di)` complete debug-info loading when a query needs full data.
- Symbol/source lookup APIs: `VG_(get_fnname)`, `VG_(get_fnname_inl)`, `VG_(get_fnname_w_offset)`, `VG_(get_fnname_if_entry)`, `VG_(get_fnname_raw)`, `VG_(get_fnname_no_cxx_demangle)`, `VG_(get_datasym_and_offset)`, `VG_(get_objname)`, `VG_(find_DebugInfo)`, `VG_(get_filename)`, `VG_(get_linenum)`, `VG_(get_filename_linenum)`, and `VG_(lookup_symbol_SLOW)`.
- Inline cursor: `_InlIPCursor`, `VG_(new_IIPC)`, `VG_(next_IIPC)`, and `VG_(delete_IIPC)` walk inline-call records stored in `di->inltab`.
- Stack-unwind APIs: `VG_(has_CF_info)`, `ML_(get_CFA)`, `VG_(ppUnwindInfo)`, `VG_(use_CF_info)`, `VG_(use_FPO_info)`, and `VG_(FPO_info_present)`.
- Variable/block APIs: `VG_(get_data_description)`, `VG_(di_get_stack_blocks_at_ip)`, and `VG_(di_get_global_blocks_from_dihandle)` use DWARF-derived variable/type information.
- Accessors: `VG_(next_DebugInfo)`, `VG_(DebugInfo_get_* ...)`, `VG_(DebugInfo_syms_howmany)`, `VG_(DebugInfo_syms_getidx)`, `VG_(pp_SectKind)`, `VG_(DebugInfo_sect_kind)`, `VG_(debuginfo_generation)`.
- Caches: `sym_name_cache` and `cfsi_m_cache` accelerate symbol and CFI lookups; `caches__invalidate` resets them and increments `debuginfo_generation`.

## Control Flow

Initialization is intentionally small: `VG_(di_initialise)` asserts the list is empty and invalidates caches. Runtime loading starts when `VG_(di_notify_mmap)` receives a mapped address, obtains the corresponding `NSegment`, filters unsupported mappings, stats and opens the backing file, classifies RX/RW/RO permissions per architecture, validates the file as ELF or Mach-O, then records a `DebugInfoMapping` in the object's FSM.

When the FSM observes the required executable and writable mappings, `di_notify_ACHIEVE_ACCEPT_STATE` advances the epoch, discards or archives overlapping active `DebugInfo` records, truncates overlapping mappings, invokes `ML_(read_elf_object)` or `ML_(read_macho_debug_info)`, canonicalises tables, checks CFI invariants, finalises CFI arrays, marks the `DebugInfo` active, notifies redirection, and returns a stable handle. Linux/Solaris/FreeBSD ELF loading initially marks full debug loading as deferred; later symbol/source queries call `VG_(di_load_di)` through `VG_(load_di)` or `VG_(addr_load_di)`.

Unmapping runs through `VG_(di_notify_munmap)`, which calls `discard_syms_in_range`; if anything changes, caches are invalidated and the current epoch advances. `VG_(di_notify_mprotect)` is mostly disabled to avoid discarding useful debug info during linker protection changes. Darwin `VG_(di_notify_vm_protect)` handles the special case where an RO map becomes RX after a protection upgrade.

Queries scan `debugInfo_list` while filtering by epoch. Symbol lookup first checks `sym_name_cache`, then searches relevant text or data symtabs. Source lookup searches loctabs. Object lookup prefers `DebugInfo` text ranges and falls back to the address-space manager only for the current epoch. CFI lookup uses `cfsi_m_cache`, finds the owning `DebugInfo`, evaluates CFA rules, then computes previous-frame registers according to architecture-specific rule fields.

Variable-description paths locate the frame or global scope, evaluate DWARF expressions, format human or XML messages, and optionally derive stack/global block arrays from type and location metadata.

## Dependencies

This file depends heavily on Valgrind core modules: address-space management, debug logging, demangling, libc wrappers, range maps, sequence matching, options, redirection, XArrays, OSets, exe contexts, stack traces, and UME support. It also depends on private debuginfo modules for allocation, image access, DWARF basics, type handling, storage tables, DWARF readers, ELF/Mach-O readers, and PDB readers.

Platform conditionals select `priv_readelf.h`/`priv_readdwarf3.h` for Linux/Solaris/FreeBSD, `priv_readmacho.h` and Mach support for Darwin, and FreeBSD client-state helpers. Architecture conditionals shape RX/RW mapping classification, TOC handling, CFA computation, and register unwind rules.

## Integration Points

- Address-space manager: `VG_(am_find_nsegment)`, `VG_(am_get_filename)`, and mapping metadata feed `VG_(di_notify_mmap)` and object-name fallback.
- ELF/Mach-O/PDB readers: `ML_(check_elf_and_get_rw_loads)`, `ML_(read_elf_object)`, `ML_(read_elf_debug)`, `ML_(check_macho_and_get_rw_loads)`, `ML_(read_macho_debug_info)`, and `ML_(read_pdb_debug_info)` populate `DebugInfo`.
- Storage/canonicalisation layer: `ML_(canonicaliseTables)`, `ML_(finish_CFSI_arrays)`, `ML_(search_one_symtab)`, `ML_(search_one_loctab)`, `ML_(search_one_cfitab)`, `ML_(search_one_fpotab)`, and type/expression helpers are the search and representation backend.
- Redirection module: `VG_(redir_notify_new_DebugInfo)` and `VG_(redir_notify_delete_DebugInfo)` keep function redirection in sync with active debug info.
- Tools and core clients consume the public `VG_` APIs for names, line numbers, object names, stack unwinding, section classification, and variable/block descriptions.

## Risks

- Epoch correctness is central. A missing `advance_current_DiEpoch` or cache invalidation can return stale names, stale CFI, or names from the wrong object version.
- Mapping classification is platform and architecture sensitive. Incorrect RX/RW/RO rules can miss debug info or load it for the wrong segment.
- Overlap handling intentionally truncates later-observed mapping conflicts in a limited way; the file comments note this may need strengthening if remaining overlaps appear.
- Archived `DebugInfo` records are intentionally retained when configured; this improves historical lookups but increases memory lifetime and makes state transitions more subtle.
- Deferred loading means query paths can have side effects by loading additional data. Callers that assume lookups are read-only may be surprised.
- Static string buffers and demangler-owned results have limited persistence. API comments warn callers not to modify/free returned strings and to account for later calls overwriting data.
- CFI evaluation reads from client stack memory bounded by caller-provided accessible ranges. Bad metadata or bad bounds can cause unwind failure.
- PDB loading maps and reads entire files up to a fixed size limit; stale PDB detection is based on modification times with a one-minute tolerance.

## Test/Build Signals

- The file is full of `vg_assert` and `vg_assert2` checks for lifecycle state, mapping overlap, CFI range coverage, sorted CFI entries, valid handles, table bounds, and architecture support. Debug builds should expose invariant violations quickly.
- Debug output is controlled by `DEBUG_EPOCHS`, `VG_(clo_trace_symtab)`, `VG_(clo_trace_cfi)`, verbosity, XML mode, and related command-line options.
- Build coverage must include OS-specific branches for Linux/Solaris/FreeBSD ELF, Darwin Mach-O/DSC, and PDB support, plus architecture-specific unwind cases.
- Runtime signals include successful nonzero handles from `VG_(di_notify_mmap)`, `debuginfo_generation` changes after load/unload, stable symbol/source lookups, valid stack unwinding through `VG_(use_CF_info)`, and no failures in `check_CFSI_related_invariants`.
