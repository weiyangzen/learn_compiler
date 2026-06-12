# Research: sources/uclibc-ng/ldso/include/ldsodefs.h

## Purpose
Declares rtld/TLS globals and helper prototypes adapted from glibc-style loader definitions.

## Important APIs/Data Structures
Defines `DL_NNS`, `GL`, `GLRO`, `CHECK_STATIC_TLS`, `TRY_STATIC_TLS`, `TLS_SLOTINFO_SURPLUS`, `and DTV_SURPLUS. Declares TLS allocation/setup functions and globals including _dl_tls_max_dtv_idx`, `_dl_tls_dtv_slotinfo_list`, `_dl_tls_static_size`, `_dl_initial_dtv`, `_dl_tls_generation`, `and _dl_init_static_tls`.

## Control Flow
`EXTERN expands differently depending on SHARED and IS_IN_rtld`, `making the same header either declare or define globals. Feature macros indicate aux vector assumptions such as HAVE_AUX_XID`, `HAVE_AUX_SECURE`, `and HAVE_AUX_PAGESIZE`.

## Dependencies
Depends on `bits/kernel-features.h`, `features.h`, `tls.h`, `struct link_map`, `bool`, `and internal visibility attributes such as internal_function and attribute_hidden`.

## Integration Points
Used by loader TLS setup, dynamic TLS relocation, libpthread interactions, and TLS descriptor code.

## Risks
The `EXTERN` declaration/definition pattern is sensitive to build macros and can cause duplicate or missing definitions. TLS slot sizing constants affect runtime allocation behavior and must stay compatible with loader and thread library expectations.

## Test/Build Signals
TLS-heavy runtime tests should include startup TLS, `dlopen` of TLS-using DSOs, static TLS exhaustion paths, thread creation, and architectures using TLS descriptors.
