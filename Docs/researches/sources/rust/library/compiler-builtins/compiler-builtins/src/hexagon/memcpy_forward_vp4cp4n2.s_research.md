# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/memcpy_forward_vp4cp4n2.s

## Purpose
Implements a Hexagon forward-copy helper `hexagon_memcpy_forward_vp4cp4n2`, optimized for a specific memcpy shape using vector/circular prefetch style operations.

## Important APIs/Data Structures
The routine operates on destination, source, and byte count registers according to the Hexagon calling convention. It uses word loads/stores, loop labels for prolog/main/epilog phases, and page/alignment handling labels.

## Control Flow
The function splits copying into a prolog to reach a favorable alignment, a main loop for bulk forward copy, and an epilog for trailing words/bytes. Labels such as `.Lprolog`, `.Lskipprolog`, `.Lpage`, `.Lskipmain`, and `.Lepilog` separate size and alignment cases.

## Dependencies
Depends on Hexagon assembly syntax, memory access instructions, and hardware behavior for aligned/forward copying. It is standalone and declares its own global symbol.

## Integration Points
Called by Hexagon memcpy selection code when the source/destination/count shape matches this helper's assumptions. It complements the more constrained likely-aligned memcpy routines.

## Risks
The name encodes preconditions; using it outside the intended alignment/count direction can corrupt memory. Page-boundary logic and epilog handling are sensitive to off-by-one errors.

## Test/Build Signals
Build should export `hexagon_memcpy_forward_vp4cp4n2`. Runtime tests should copy across varied alignments, counts around prolog/main/epilog thresholds, page-boundary-adjacent addresses, and overlapping cases only if the caller contract permits them.
