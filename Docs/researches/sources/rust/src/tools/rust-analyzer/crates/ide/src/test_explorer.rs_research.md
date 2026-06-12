# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/test_explorer.rs

## Purpose
This module discovers Rust test items for the IDE test explorer. It exposes crate roots, modules that contain tests, and individual test functions as hierarchical `TestItem` values that can be shown in clients and, for functions, converted into runnables.

## Important APIs and Data Structures
`TestItemKind` distinguishes crate, module, and function nodes. `TestItem` carries a stable string id, label, parent id, source file/range, and optional `Runnable`. Public-to-crate entry points are `discover_test_roots`, `discover_tests_in_crate_by_test_id`, `discover_tests_in_file`, and `discover_tests_in_crate`. Internally, `find_crate_by_id`, `discover_tests_in_module`, and `find_module_id_and_test_parents` build the tree.

## Control Flow
Root discovery iterates `all_crates(db)`, keeps local crates, and uses display names as test ids. Crate discovery starts with the crate node, resolves the root HIR module, then recursively walks child modules and declarations. A module node is emitted only if descendants contain tests. Function nodes are emitted when `hir::Function::is_test` is true and get navigation data through `TryToNav` plus runnables through `runnable_fn`. File discovery finds the containing module, reconstructs crate/module parent nodes, and then limits recursive descent so only inline child modules are included.

## Dependencies
The module depends on HIR concepts (`Crate`, `Module`, `ModuleDef`, `Semantics`), base database crate metadata, `NavigationTarget`, `TryToNav`, and runnable construction from `runnables::runnable_fn`. `TextRange` and `FileId` connect discovered nodes to editor locations.

## Integration Points
The string id format uses `crate::module::function` style ids and is consumed by test explorer clients. Crate ids are currently display names, which works because only local crates are shown. Module source ranges are produced by `NavigationTarget::from_module_to_decl`; function run commands are delegated to the existing runnable subsystem.

## Risks
Display names are not guaranteed globally unique, so duplicate local crate names could collide. Out-of-line modules are deliberately not expanded for file-only discovery, which is correct for file scope but can surprise callers expecting full subtree coverage. Missing display names, anonymous modules, failed navigation, or non-local crates cause items to be skipped or partially populated.

## Test/Build Signals
There are no local tests in this file. Behavior is validated through IDE tests that exercise test discovery and runnables. Build failures will usually come from HIR API changes, navigation API changes, or runnable signature changes.
