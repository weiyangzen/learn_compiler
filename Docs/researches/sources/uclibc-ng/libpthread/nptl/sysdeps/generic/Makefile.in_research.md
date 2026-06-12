# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/generic/Makefile.in

## Purpose
This generic sysdeps make fragment builds the generic TLS support objects used when architecture-specific sources do not override them.

## Important APIs/Data Structures
- Make variables/rules observed here: `subdirs += libpthread/nptl/sysdeps/generic`, `libpthread_generic_DIR := $(top_srcdir)libpthread/nptl/sysdeps/generic`, `libpthread_generic_OUT := $(top_builddir)libpthread/nptl/sysdeps/generic`, `CFLAGS-libc-tls.c := -DSTATIC_PIE`, `libpthread_generic_libc_a_CSRC = libc-tls.c`, `libpthread_generic_libc_a_COBJ = $(patsubst %.c,$(libpthread_generic_OUT)/%.o,$(libpthread_generic_libc_a_CSRC))`, `libpthread_generic_libc_a_OBJS = $(libpthread_generic_libc_a_COBJ)`, `libpthread_ld_tls_CSRC = dl-tls.c`, `libpthread_ld_tls_COBJ = $(patsubst %.c,$(libpthread_generic_OUT)/%.o,$(libpthread_ld_tls_CSRC))`, `objclean-y += CLEAN_libpthread/nptl/sysdeps/generic`.
- Uses build concepts such as `subdirs`, architecture output directories, object-list variables, and per-file `CFLAGS`/`ASFLAGS`.

## Control Flow
- Adds `libpthread/nptl/sysdeps/generic` to `subdirs`.
- Sets `CFLAGS-libc-tls.c := -DSTATIC_PIE` when `STATIC_PIE=y`.
- Defines `libpthread_generic_libc_a_CSRC`, object conversion rules, `libpthread_ld_tls_CSRC`, and a clean target.

## Dependencies
- Depends on the surrounding make environment variables visible in the file, including `top_srcdir`, `top_builddir`, `TARGET_ARCH`, `TARGET_SUBARCH`, `UCLIBC_HAS_THREADS_NATIVE`, `STATIC_PIE`, or `subdir` where referenced.
- Uses included rule files or generated-header tools only as named by this make fragment.

## Integration Points
- Included by `sysdeps/Makefile.in` before architecture filtering.
- Architecture-specific `libc-tls.c` entries can override this generic static TLS setup.

## Risks
- Ordering is significant: later filtering can drop objects selected earlier, and architecture overrides depend on exact object names.
- Per-file flag typos or stale generated-header rules can silently omit architecture support until a target architecture is built.
- Clean rules must match the output directory variables or stale generated objects can survive rebuilds.

## Test/Build Signals
- Build the affected target architecture and confirm the expected `.o`, `.os`, `.oS`, and generated headers appear under the architecture output directory.
- For generated TLS descriptor or TCB headers, verify the output file is non-empty because these rules explicitly fail on empty output.
