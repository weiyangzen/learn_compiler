# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/csky/Makefile.arch

## Purpose
This `csky` architecture make fragment contributes architecture-specific NPTL build settings. It primarily selects TLS support sources, assembly flags, generated TLS descriptor headers, or architecture-specific unwind objects.

## Important APIs/Data Structures
- Make variables/rules observed here: `CFLAGS-pt-raise.c = -DNOT_IN_libc -DIS_IN_libpthread`, `ASFLAGS-pthread_spin_lock.S = -DNOT_IN_libc -DIS_IN_libpthread`, `ASFLAGS-pthread_spin_trylock.S = -DNOT_IN_libc -DIS_IN_libpthread`, `libc_arch_a_CSRC = libc-tls.c`.
- Uses build concepts such as `subdirs`, architecture output directories, object-list variables, and per-file `CFLAGS`/`ASFLAGS`.

## Control Flow
- The fragment is included by `Makefile.commonarch` for the selected target architecture.
- Assignments in the file augment source lists or per-file flags before common object-list expansion.
- Generated-header rules, when present, transform `.sym` descriptions through awk, compiler output, and sed mangling.

## Dependencies
- Depends on the surrounding make environment variables visible in the file, including `top_srcdir`, `top_builddir`, `TARGET_ARCH`, `TARGET_SUBARCH`, `UCLIBC_HAS_THREADS_NATIVE`, `STATIC_PIE`, or `subdir` where referenced.
- Uses included rule files or generated-header tools only as named by this make fragment.

## Integration Points
- Feeds `libc_arch_a_CSRC`, `libc_arch_a_SSRC`, `ASFLAGS-*`, and `CFLAGS-*` into the architecture object lists.
- Interacts with the architecture TLS and spin-lock sources listed in this work item.

## Risks
- Ordering is significant: later filtering can drop objects selected earlier, and architecture overrides depend on exact object names.
- Per-file flag typos or stale generated-header rules can silently omit architecture support until a target architecture is built.
- Clean rules must match the output directory variables or stale generated objects can survive rebuilds.

## Test/Build Signals
- Build the affected target architecture and confirm the expected `.o`, `.os`, `.oS`, and generated headers appear under the architecture output directory.
- For generated TLS descriptor or TCB headers, verify the output file is non-empty because these rules explicitly fail on empty output.
