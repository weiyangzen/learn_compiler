# Research: sources/rust/src/tools/clippy/tests/ui/assigning_clones.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `assigning clones` scenario.

## Important APIs/Data Structures
- `functions: \`clone\`, \`clone_from\`, \`clone_method_rhs_val\`, \`clone_method_rhs_ref\`, \`clone_method_lhs_val\`, \`clone_function_lhs_mut_ref\`, \`clone_function_lhs_val\`, \`clone_function_through_trait\` and 59 more`
- `structs: \`HasCloneFrom\`, \`HasDeriveClone\`, \`HasCloneImpl\`, \`FakeClone\`, \`AvoidRecursiveCloneFrom\`, \`HasDeref\`, \`FakeToOwned\`, \`NoDrop\` and 3 more`
- `impl blocks: \`Clone for HasCloneFrom\`, \`Clone for HasCloneImpl\`, \`FakeClone\`, \`Clone for AvoidRecursiveCloneFrom\`, \`Deref for HasDeref\`, \`DerefMut for HasDeref\`, \`FakeToOwned\`, \`Add for HasCloneFrom\` and 8 more`
- `macros: \`clone_inside\``
- `crate/item attributes include \`allow(unused)\`, \`allow(clippy::redundant_clone)\`, \`allow(clippy::ptr_arg)\`, \`allow(clippy::needless_late_init)\`, \`allow(clippy::box_collection)\`, \`allow(clippy::boxed_local)\`, \`warn(clippy::assigning_clones)\`, \`derive(Clone)\``
- `macro invocations include \`format\`, \`clone_inside\`, \`todo\``
- `lint/config focus inferred as \`clippy::redundant_clone\`, \`clippy::ptr_arg\`, \`clippy::needless_late_init\`, \`clippy::box_collection\`, \`clippy::boxed_local\`, \`clippy::assigning_clones\`, \`clippy::msrv\`, \`assigning_clones\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `use std::borrow::ToOwned`
- `use std::ops::{Add, Deref, DerefMut}`
- `use std::path::PathBuf`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`
- `Macro expansion can hide or shift spans; macro helper changes should be checked against all tests importing this file.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui/assigning_clones.rs`
- `extension: .rs`
- `line_count: 448`
- `byte_count: 10789`
- `functions: clone, clone_from, clone_method_rhs_val, clone_method_rhs_ref, clone_method_lhs_val, clone_function_lhs_mut_ref, clone_function_lhs_val, clone_function_through_trait`
- `structs: HasCloneFrom, HasDeriveClone, HasCloneImpl, FakeClone, AvoidRecursiveCloneFrom, HasDeref, FakeToOwned, NoDrop`
- `impl blocks: Clone for HasCloneFrom, Clone for HasCloneImpl, FakeClone, Clone for AvoidRecursiveCloneFrom, Deref for HasDeref, DerefMut for HasDeref, FakeToOwned, Add for HasCloneFrom`
- `macros: clone_inside`
- `first_comment: Clone`
