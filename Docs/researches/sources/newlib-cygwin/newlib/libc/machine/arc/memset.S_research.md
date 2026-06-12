# Research: sources/newlib-cygwin/newlib/libc/machine/arc/memset.S

Purpose: Implements a non-barrel-shifter or ARC601-oriented ARC `memset` path for performance builds.

Important APIs/data structures: Exports `memset` and hidden `__strncpy_bzero`; uses `r0` as destination/return, `r1` as fill byte, `r2` as length, and `r3` as working destination. `SMALL` controls the byte-loop cutoff.

Control flow: For small or unaligned cases it performs byte stores. For larger cases it aligns destination, constructs a word fill pattern without depending on barrel-shifter support, loops over word stores, and then writes tail bytes. `__strncpy_bzero` enters at the zero-fill tail contract used by `strncpy`.

Dependencies: Uses `asm.h`; gated out for size/RF16 builds and selected for `__ARC601__` or missing `__ARC_BARREL_SHIFTER__`.

Integration points: Works with `memset-stub.c` fallback and with `strncpy` zero-padding through `__strncpy_bzero`.

Risks: This path serves less capable ISA variants, so instruction availability and byte-replication arithmetic are high-risk areas.

Test/build signals: ARC601 and no-barrel-shifter toolchain builds plus `memset`/`strncpy` padding tests should validate it.
