# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/Makefile.in

## Purpose
This sysdeps makefile fragment composes unix/linux, generic, architecture, and pthread sysdeps object lists into final libpthread/libc/librt groups.

## Important APIs/Data Structures
- Make variables/rules observed here: `subdirs += libpthread/nptl/sysdeps`, `libpthread_generic_libc_a_CSRC := $(filter-out $(notdir $(libc_arch_a_OBJS:.o=.c)),$(libpthread_generic_libc_a_CSRC))`, `libpthread_arch_OBJS := $(filter-out $(call base_and_arch_and_subarch,$(libpthread_arch_OUT),$(libpthread_linux_OBJS)),$(libpthread_arch_OBJS))`, `libpthread_pthread_CSRC := $(filter-out $(notdir $(libpthread_linux_OBJS:.o=.c) $(libpthread_arch_OBJS:.o=.c)),$(libpthread_pthread_CSRC))`, `libpthread-so-y := $(filter-out $(call base_and_arch_and_subarch,$(libpthread_pthread_OUT),$(libpthread_linux_OBJS) $(libpthread_arch_OBJS)),$(libpthread-so-y))`, `libpthread_OBJS := $(libpthread_linux_OBJS) $(libpthread_arch_OBJS) $(libpthread_pthread_COBJ)`, `libpthread_libc_OBJS = $(libc_linux_OBJS) $(libc_arch_OBJS)`, `libpthread_libc_a_OBJS = $(libc_arch_a_OBJS) $(libpthread_generic_libc_a_OBJS)`, `libpthread_librt_OBJS = $(librt_linux_OBJS) $(librt_arch_OBJS)`.
- Uses build concepts such as `subdirs`, architecture output directories, object-list variables, and per-file `CFLAGS`/`ASFLAGS`.

## Control Flow
- Adds `libpthread/nptl/sysdeps` to `subdirs`.
- Defines helper macros for base, architecture, and subarchitecture object names.
- Includes linux, generic, common-architecture, and pthread fragments in order.
- Filters overridden objects and forms `libpthread_OBJS`, `libpthread_libc_OBJS`, `libpthread_libc_a_OBJS`, and `libpthread_librt_OBJS`.

## Dependencies
- Depends on the surrounding make environment variables visible in the file, including `top_srcdir`, `top_builddir`, `TARGET_ARCH`, `TARGET_SUBARCH`, `UCLIBC_HAS_THREADS_NATIVE`, `STATIC_PIE`, or `subdir` where referenced.
- Uses included rule files or generated-header tools only as named by this make fragment.

## Integration Points
- Central aggregation point for the architecture files listed in this work item.
- Controls which implementation wins when generic, linux, arch, and subarch files share names.

## Risks
- Ordering is significant: later filtering can drop objects selected earlier, and architecture overrides depend on exact object names.
- Per-file flag typos or stale generated-header rules can silently omit architecture support until a target architecture is built.
- Clean rules must match the output directory variables or stale generated objects can survive rebuilds.

## Test/Build Signals
- Build the affected target architecture and confirm the expected `.o`, `.os`, `.oS`, and generated headers appear under the architecture output directory.
- For generated TLS descriptor or TCB headers, verify the output file is non-empty because these rules explicitly fail on empty output.
