# Research: sources/valgrind/coregrind/pub_core_wordfm.h

## Purpose
This header exposes Valgrind's word-key/word-value finite-map API to core code by forwarding to the tool-visible `pub_tool_wordfm.h`. It documents that there are no core-only exports for this module.

## Important APIs/Data Structures
- The actual finite-map types and functions are imported from `pub_tool_wordfm.h`.
- The module is described as an AVL-tree-based map inspired by Haskell `FiniteMap` and earlier ordered-set code.
- This file contributes only the core include guard and forwarding include.

## Control Flow
Core modules include this header when they need the shared WordFM map API. All operations, allocation behavior, traversal, insertion, lookup, and deletion semantics are defined by the tool header and implementation.

## Dependencies
Direct dependency is `pub_tool_wordfm.h`. Historical comments cite `m_oset.c` and libavl ancestry, but no code-level dependency is declared here.

## Integration Points
Any core subsystem needing a word-indexed finite map can depend on this wrapper while using the same API available to tools. This maintains one shared implementation surface rather than separate core/tool map APIs.

## Risks
Because all exports are shared with tools, API changes affect both tool and core consumers. There is no core-only escape hatch in this header, so consumers should not assume hidden functionality beyond `pub_tool_wordfm.h`.

## Test/Build Signals
Compile signals come from core and tool users of WordFM. Runtime signals are map correctness in subsystems that store address-sized keys/values, especially insertion/removal/traversal behavior under balanced-tree rotations.
