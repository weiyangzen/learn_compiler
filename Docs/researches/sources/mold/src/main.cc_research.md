# Research: sources/mold/src/main.cc

Source group: `group-007380-f6ec1af6feeb`
Grouped report: `Docs/researches/groups/group-007380-f6ec1af6feeb_research.md`

## `sources/mold/src/main.cc`
- Purpose: top-level linker driver for a single target instantiation `MOLD_TARGET`. It detects/validates input file types, loads objects/DSOs/scripts, then executes the full link pipeline from symbol resolution through output-file emission.
- Important symbols/configuration: `mold_main`, `read_input_files`, `read_file`, `detect_machine_type`, `find_library`, `open_library`, `has_lto_obj`, `get_thread_count`. `ReaderContext` state is mutated by linker-style flags such as `--as-needed`, `--whole-archive`, `--Bstatic`, `--push-state`, `-l...`.
- Dependencies: relies heavily on declarations in `mold.h` and pass helpers such as `parse_nonpositional_args`, `resolve_symbols`, `do_lto`, `create_synthetic_sections`, `compute_section_sizes`, `set_osec_offsets`, `copy_chunks`, `write_build_id`. Uses TBB tasking for parallel object/shared-file parsing.
- Integration role: this is the orchestration spine. It sequences input discovery, machine emulation selection/restart (`redo_main`), stateful linker option handling, pruning unreachable inputs, target-specific passes (`ppc64v1_rewrite_opd`, `create_arm_exidx_section`, `rewrite_endbr`), layout convergence, and final output/cleanup/reporting.
- Risks: library deduplication via `visited` is by raw `-l` name only, so repeated `-lfoo` requests in different states are skipped here; correctness depends on surrounding semantics. Many phases assume earlier passes have finalized invariants (“no new files/symbols beyond this point” comments). Late multi-pass layout recalculation (`set_osec_offsets` called repeatedly) is sensitive to hidden size changes.
- Study notes: follow the comments marking phase boundaries; they document the intended data-flow very well. The architecture-specific `if constexpr` branches show where target ABI behavior escapes the generic pipeline.
