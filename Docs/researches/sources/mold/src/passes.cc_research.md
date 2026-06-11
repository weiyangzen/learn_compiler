# Research: sources/mold/src/passes.cc

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/src/passes.cc`
Core link pipeline for normal ELF output. It dispatches target-specialized `mold_main` via `redo_main`, builds synthetic chunks/sections (`create_synthetic_sections`, `create_internal_file`, `add_synthetic_symbols`), drives symbol/liveness/LTO/COMDAT resolution (`resolve_symbols`, `do_lto`, `mark_live_objects`, `check_duplicate_symbols`), constructs/merges/output-orders sections, computes dynamic tables, addresses, file offsets, build IDs, debug side files, and final copying. Heavy dependencies on `Context<E>`, `ObjectFile<E>`, `SharedFile<E>`, `Chunk<E>`, TBB parallelism, ELF metadata helpers, and target traits; integration-wise this is the linker’s phase scheduler. Main risks are phase-order coupling, target-specific conditionals, concurrency on shared symbol state, and subtle ABI/security behavior around RELRO, TLS, thunk/relax interaction, symbol versioning, debug section sorting, and synthetic symbol fixing.
