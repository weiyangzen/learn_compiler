# Research: sources/newlib-cygwin/include/coff/xcoff.h

## Purpose
`coff/xcoff.h` defines internal BFD support structures and constants for IBM AIX XCOFF objects and archives. It covers file flags, special sections, relocation types, loader-section records, runtime initialization metadata, archive headers, and linker hash state.

## Important APIs/Data Structures
Important constants include `F_FDPR_PROF`, `F_FDPR_OPTI`, `F_DSA`, `F_VARPG`, `F_NONEXEC`, XCOFF section names, `STYP_DWARF`, `STYP_LOADER`, `STYP_EXCEPT`, `STYP_TDATA`, `STYP_TBSS`, `STYP_DEBUG`, `STYP_TYPCHK`, `STYP_OVRFLO`, `RS6K_AOUTHDR_*`, `R_POS` through `R_TOCL`, `C_INFO`, `C_DWARF`, `XTY_*`, `XMC_*`, and loader flags `L_IMPORT`, `L_ENTRY`, `L_EXPORT`, `L_WEAK`. Major structures are `internal_ldhdr`, `internal_ldsym`, `internal_ldrel`, `xcoff_link_hash_entry`, `__rtinit`, `__rtinit_descriptor`, `xcoff_ar_file_hdr`, `xcoff_ar_file_hdr_big`, `xcoff_ar_hdr`, and `xcoff_ar_hdr_big`.

## Control Flow
This header provides macro predicates and accessors such as `xcoff_big_format_p`, `xcoff_ardata`, `arch_xhdr`, and `EXTERN_SYM_P`. The most meaningful branch chooses big versus small archive format based on archive tdata and `SMALL_ARCHIVE`.

## Dependencies
It depends on BFD core types including `bfd_vma`, `bfd_size_type`, `bfd_link_hash_entry`, `bfd_ardata`, and archive element data structures.

## Integration Points
It integrates XCOFF object, linker, loader-section, DWARF-section, TLS-section, AIX binder type-check, runtime-init, and archive code paths.

## Risks
The header mixes printable on-disk archive records with internal BFD records; confusing decimal string fields with binary integers would corrupt archives. `xcoff_big_format_p` defaults differ under `SMALL_ARCHIVE`, so build configuration changes archive output behavior.

## Test/Build Signals
Good signals include AIX/XCOFF BFD builds, loader section symbol/relocation tests, small and big archive creation/extraction, overflow-section handling, TLS section checks, and linker hash symbol-index transitions.
