# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/flyimport.rs

## Purpose
This module implements completion with auto-import. It proposes items, patterns, attributes, derives, and methods that are not currently in scope and can be imported into the current file.

## Important APIs/data structures
- Entry points are `import_on_the_fly_path`, `import_on_the_fly_pat`, and `import_on_the_fly_dot`.
- Internal workers are `import_on_the_fly`, `import_on_the_fly_pat_`, and `import_on_the_fly_method`.
- Helpers include `filter_excluded_flyimport`, `import_name`, `import_assets_for_path`, and `compute_fuzzy_completion_order_key`.
- It uses `ImportAssets`, `LocatedImport`, `ImportScope`, `ItemInNs`, `AutoImportExclusionType`, and render functions with import edits.

## Control flow
Each entry point first checks the auto-import config, derives a potential import name from the current token, builds import assets for a path, pattern, or method receiver, and finds a valid use-insertion scope. The generic path flow filters imports by namespace and path kind, hidden/stability/exclusion rules, fuzzy order, and renderability. Pattern flow allows types, function-like macros, and constants. Dot flow searches fuzzy method calls and adds methods with import edits. Short path inputs use prefix rather than fuzzy matching; empty inputs switch to exact path behavior while still allowing associated items.

## Dependencies
The module depends on `ide_db::imports`, HIR namespace/module definitions, completion config, syntax nodes/paths, render functions that attach imports, and completion context visibility/stability/exclusion data.

## Integration points
`completions.rs` invokes this before normal path, pattern, and dot completions. Rendered completion items can include additional text edits to insert `use` items, so this module ties completion to import insertion policy.

## Risks
Auto-import is performance-sensitive because it searches import maps and sorts fuzzy matches. The feature relies on client support for lazy resolve/additional text edits as described in the file comments. Namespace filtering is path-kind-specific and can easily introduce invalid suggestions if changed. Exclusion handling for methods must consider both method and trait imports.

## Test/build signals
No inline tests are shown in this file, but comments describe feature behavior and fuzzy matching. Expected tests should cover short-name prefix behavior, qualified paths, associated items, trait method imports, exclusions, hidden/unstable filtering, pattern imports, derive/attribute imports, and import edit rendering.
