# Research: sources/newlib-cygwin/winsup/cygwin/lsearch.cc

Purpose: Implements the POSIX/BSD-style linear table helpers `lsearch` and `lfind`. `lfind` searches an array for a key, while `lsearch` searches and appends the key if absent.

Important APIs/data structures: Exports `extern "C" void *lsearch(...)` and `extern "C" void *lfind(...)`. Both delegate to the static helper `lwork`. The array is represented as an untyped `base` pointer, element count pointer `nelp`, fixed element `width`, and caller-supplied comparator.

Control flow: `lwork` casts the base to `uint8_t *`, scans from `base` to `base + width * *nelp`, and calls `compar(key, element)`. On match it returns the element pointer. If no match and `addelem` is false, it returns `NULL`. If adding is enabled, it copies `width` bytes from `key` to the end slot, increments `*nelp`, and returns the inserted slot.

Dependencies: Includes `<stdint.h>` for `uint8_t`/`uintptr_t` and `<string.h>` for `memcpy`. It assumes the caller provides enough storage for `lsearch` insertion.

Integration points: Provides libc-visible `lsearch`/`lfind` symbols for Cygwin users and internal consumers needing simple unsorted table lookup.

Risks: No capacity is supplied, so `lsearch` can overflow if the caller has not reserved space for one more element. `width * *nelp` can overflow for invalid inputs. Comparator correctness controls equality semantics.

Test/build signals: Tests should cover found and not-found cases, insertion count increment, returned pointer location, no insertion for `lfind`, zero elements, different element widths, and C linkage symbol availability.
