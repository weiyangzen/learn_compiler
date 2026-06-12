# Research: sources/rust/src/bootstrap/src/core/build_steps/doc.rs

## Purpose
This file implements bootstrap documentation generation for books, standalone markdown, release notes, standard-library docs, compiler docs, tool docs, the error index, lint docs, and the reference. It is a collection of `Step` implementations that wrap `rustbook`, `rustdoc`, Cargo `doc`, and small documentation generator tools.

## Important APIs/Data Structures
- `book!` defines mdBook-style steps such as `CargoBook`, `Nomicon`, `RustByExample`, and `StyleGuide`.
- `RustbookSrc<P>` is the shared book runner. It stores target, source directory, output name, optional parent step, localized languages, and optional compiler whose `rustdoc` should appear in `PATH`.
- `SharedAssets` returns `SharedAssetsPaths { version_info }` and copies shared CSS/favicon files into the doc output.
- `Std`, `Rustc`, and `tool_doc!` steps drive Cargo documentation for sysroot crates, compiler crates, and selected tools.
- `DocumentationFormat` switches std docs between HTML and JSON.
- `prepare_doc_compiler` constructs the previous-stage compiler and ensures the target std library is available.

## Control Flow
Book steps schedule `RustbookSrc`, optionally requiring submodules first. `TheBook` builds the current book, older edition redirect books, shared assets, and rustdoc-rendered redirect markdown. `Standalone` and `Releases` scan or synthesize markdown, check freshness with `up_to_date`, then call `rustdoc` with common headers, footers, CSS, index-page, and minification flags. `Std` computes requested crates, builds shared assets for HTML, configures Cargo with rustdoc flags, runs `doc_std`, and opens a relevant page. `Rustc` prepares std for proc macros, configures compiler-doc rustdoc flags, symlinks Cargo doc output into the final compiler doc directory, runs Cargo, then sanity-checks output directories. `tool_doc!` repeats the compiler-doc pattern for tool crates. `RustcBook` copies the rustc book, generates lint docs, then renders it through `RustbookSrc`; `Reference` builds std and then renders the reference with mdbook-spec support.

## Dependencies
The file depends on bootstrap builder types (`Builder`, `Step`, `Compiler`, `RunConfig`, `StepMetadata`), `compile` helpers, tool metadata and command builders, `Config`, `TargetSelection`, filesystem helpers, `Mode`, and `FileType`. Runtime tools include `rustbook`, `rustdoc`, Cargo, `error_index_generator`, `unstable-book-gen`, and `lint-docs`. Several steps require documentation submodules under `src/doc` or tool submodules.

## Integration Points
`should_run` exposes path triggers such as `src/doc/book`, `library`, `compiler`, `src/tools/rustdoc`, and aliases like `standalone` or `releases`. Outputs go through `builder.doc_out`, `builder.json_doc_out`, `builder.compiler_doc_out`, and `builder.md_doc_out`. Dist and install steps consume these doc trees later. Browser opening uses `maybe_open_in_browser` or `open_in_browser` when the user asks for `--open`.

## Risks
The doc graph relies on correct stage selection: stage 0 cannot document in-tree std/compiler concepts, so `prepare_doc_compiler` asserts `stage > 0`, and `RustcBook`/`Reference` may auto-bump to stage 2. Symlinked compiler output can be fragile on Windows or when stale non-directory entries exist. Freshness checks must include shared assets and rustdoc binaries or docs can silently remain stale. `tool_doc!` crates must stay aligned with real package names and builder step descriptions.

## Test/Build Signals
Strong signals are `x doc`, `x doc library`, `x doc compiler`, `x doc src/doc/book`, `x doc src/doc/reference`, `x doc --json library`, and targeted tool docs such as `x doc src/tools/rustdoc`. Sanity assertions check non-empty compiler/tool doc directories after Cargo runs. Submodule failures and `rustbook`/`rustdoc` command failures are direct build signals.
