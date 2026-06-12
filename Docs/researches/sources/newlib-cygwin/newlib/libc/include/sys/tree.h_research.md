# Research: sources/newlib-cygwin/newlib/libc/include/sys/tree.h

## Purpose
This deprecated BSD-derived header implements intrusive splay tree and red-black tree macro generators. It lets callers define typed tree heads, node links, prototypes, and generated functions around caller-supplied comparison logic.

## Important APIs/Data Structures
Splay APIs include `SPLAY_HEAD`, `SPLAY_ENTRY`, `SPLAY_PROTOTYPE`, `SPLAY_GENERATE`, accessors, insertion/removal/find/next/min/max/foreach macros, and rotation/link helpers. Red-black APIs include `RB_HEAD`, `RB_ENTRY`, color/accessor macros, `RB_PROTOTYPE`, `RB_GENERATE`, find/insert/remove/next/prev/min/max, and foreach helpers. The header emits a deprecation warning unless `__PERMIT_DEPRECATED_SYS_TREE_H` is defined.

## Control Flow
Generated splay functions rotate and assemble the tree around the searched key on each access. Generated red-black functions perform binary-search insertion/removal followed by color rotations to preserve tree invariants. Traversal macros repeatedly call generated next/prev/min/max helpers.

## Dependencies
It includes `sys/cdefs.h` for inline/unused support and relies on caller-provided structures, embedded entry fields, and a comparison function or macro.

## Integration Points
Imported BSD code can use these macros to maintain intrusive ordered collections without allocation. Because the header is deprecated, new code should prefer a maintained container abstraction where available.

## Risks
Generated intrusive containers have limited type safety and can corrupt memory if nodes are reused in multiple trees with the same entry field or comparison order is inconsistent. The deprecation warning can break `-Werror` builds unless explicitly permitted.

## Test/Build Signals
Container tests should generate at least one splay and one red-black tree type and exercise insert duplicate, find, remove root/leaf/internal nodes, ordered traversal, reverse traversal, min/max, and empty-tree cases. Build tests should cover deprecation-warning policy.
