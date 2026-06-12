# Research: sources/make/src/shuffle.c

## Purpose

`shuffle.c` implements GNU Make's `--shuffle` support. It configures prerequisite traversal order and populates each dependency node's `shuf` pointer so the update engine can visit prerequisites in random, reverse, identity, or normal order.

## Important APIs/Data Structures

- `enum shuffle_mode` defines `sm_none`, `sm_random`, `sm_reverse`, and `sm_identity`.
- Static `config` stores selected mode, seed, shuffler function, and string value reported to the user.
- Public functions are `shuffle_set_mode()`, `shuffle_get_mode()`, and `shuffle_deps_recursive()`.
- Internal shufflers are `random_shuffle_array()`, `reverse_shuffle_array()`, and `identity_shuffle_array()`.
- Internal traversal helpers are `shuffle_deps()` and `shuffle_file_deps_recursive()`.

## Control Flow

`shuffle_set_mode()` parses the command argument. `reverse`, `identity`, and `none` select fixed modes; `random` generates a seed; any other value is parsed as an explicit unsigned seed. Random mode stores the seed string so runs can be reproduced.

`shuffle_deps_recursive()` exits if shuffling is disabled or `.NOTPARALLEL` is active. For random mode it seeds the generator, shuffles the top-level dependency list, then recursively shuffles every reachable file's dependencies. `shuffle_file_deps_recursive()` uses `file->was_shuffled` to avoid repeated traversal and cycles.

`shuffle_deps()` builds an array from a linked `struct dep` list, refuses to shuffle the whole list if any dependency has `.WAIT`, applies the configured array shuffler, then writes the selected traversal order back through each dependency's `shuf` field.

## Dependencies

This file includes `shuffle.h`, `filedef.h`, and `dep.h`. It depends on global `not_parallel`, random helpers `make_rand()` and `make_seed()`, numeric parsing via `make_toui()`, diagnostics via `OSS()`, and dependency/file fields `wait_here`, `shuf`, `file`, `next`, `deps`, and `was_shuffled`.

## Integration Points

- The command-line option parser calls `shuffle_set_mode()`.
- `shuffle_get_mode()` can report the effective mode or seed.
- `remake.c` chooses `dep->shuf` over the original dependency node when walking goals and prerequisites.
- `read.c`/dependency parsing marks `.WAIT`, which prevents shuffling for that list.

## Risks

- Any `.WAIT` in a dependency list disables shuffling for the entire list to preserve ordering.
- `was_shuffled` is sticky for a file during traversal; repeated shuffling in one process must account for prior flags if supported elsewhere.
- Random mode is deterministic only when the stored seed is reused and traversal graph is identical.
- `random_shuffle_array()` uses modulo reduction on `make_rand()`, which can introduce minor distribution bias.

## Test/Build Signals

- Tests should cover `--shuffle=none`, `reverse`, `identity`, `random`, explicit seeds, invalid seeds, `.WAIT`, and `.NOTPARALLEL`.
- Reproducibility tests should assert that an explicit seed gives repeatable traversal order.
- Integration signals include `remake.c` observing `dep->shuf` and no dependency reordering when `.WAIT` is present.
