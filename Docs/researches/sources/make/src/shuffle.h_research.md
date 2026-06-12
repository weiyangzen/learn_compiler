# Research: sources/make/src/shuffle.h

## Purpose

`shuffle.h` declares the public interface for target and prerequisite shuffling support.

## Important APIs/Data Structures

- Forward declarations for `struct dep` and `struct goaldep` avoid requiring full dependency headers in every consumer.
- `shuffle_set_mode(const char *cmdarg)` configures shuffling from a command-line argument.
- `shuffle_get_mode(void)` returns the effective mode string or seed, or `NULL` when shuffling is disabled.
- `shuffle_deps_recursive(struct dep *g)` recursively populates shuffled dependency traversal pointers.
- `shuffle_goaldeps_recursive(_g)` casts a goal dependency list to `struct dep *` and calls the recursive shuffler.

## Control Flow

The header defines no runtime logic except the `shuffle_goaldeps_recursive` macro. Consumers configure mode first, then call the recursive shuffler after dependency graphs are ready and before update traversal.

## Dependencies

The header depends only on compatible layout between `struct goaldep` and `struct dep` for the macro cast. Full definitions are required by `shuffle.c` and any caller that manipulates dependency fields directly.

## Integration Points

- Command-line handling uses `shuffle_set_mode()` and may display `shuffle_get_mode()`.
- Goal updating code can call `shuffle_goaldeps_recursive()` before `remake.c` walks the goal graph.
- `shuffle.c` implements the declarations and writes into dependency `shuf` fields consumed by the remake engine.

## Risks

- The macro relies on structural compatibility between `goaldep` and `dep`; changing either layout can break the cast.
- Callers must avoid using the macro on unrelated structures because it performs no type checking.
- Shuffling must be invoked after dependency lists are populated; early calls would miss later parser additions.

## Test/Build Signals

- Compile tests should confirm both dependency and goal-dependency callers can include this header without circular include failures.
- Behavioral tests are indirect through `--shuffle` modes and update traversal order.
