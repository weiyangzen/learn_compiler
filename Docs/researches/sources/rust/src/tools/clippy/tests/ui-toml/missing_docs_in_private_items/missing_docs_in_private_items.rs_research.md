# Research: sources/rust/src/tools/clippy/tests/ui-toml/missing_docs_in_private_items/missing_docs_in_private_items.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `missing docs in private items` scenario. Harness directives such as `aux-build` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`main\`, \`fn_pub\`, \`f1\`, \`f2\`, \`f3\`, \`f4\`, \`f1\`, \`f2\` and 84 more`
- `structs: \`StructPub\`, \`StructFieldPub\`, \`StructTuplePub\`, \`StructCrate\`, \`StructFieldCrate\`, \`StructTupleCrate\`, \`StructCrateDoc\`, \`StructFieldCrateDoc\` and 35 more`
- `enums: \`EnumPub\`, \`EnumCrate\`, \`EnumCrateDoc\`, \`EnumCrateHidden\`, \`EnumCrateExpect\`, \`E1\`, \`E2\`, \`E3\` and 13 more`
- `traits: \`TraitAliasPub\`, \`TraitPub\`, \`TraitAliasCrate\`, \`TraitCrate\`, \`TraitAliasCrateDoc\`, \`TraitCrateDoc\`, \`TraitAliasCrateHidden\`, \`TraitCrateHidden\` and 9 more`
- `impl blocks: \`StructFieldPub\`, \`TraitPub for StructPub\`, \`StructFieldCrate\`, \`TraitCrate for StructCrate\`, \`StructFieldCrateDoc\`, \`TraitCrate for StructCrateDoc\`, \`StructFieldCrateHidden\`, \`StructFieldCrateExpect\` and 10 more`
- `macros: \`mac_rules_pub\`, \`mac_rules_crate\`, \`mac_rules_crate_doc\`, \`mac_rules_crate_hidden\`, \`mac_rules_crate_expect\`, \`mac_rules_pm\`, \`mac_rules_external\`, \`m2\``
- `consts/statics: \`CONST_PUB\`, \`STATIC_PUB\`, \`C1\`, \`C2\`, \`C3\`, \`C4\`, \`C1\`, \`C2\` and 82 more`
- `crate/item attributes include \`feature(decl_macro, trait_alias)\`, \`deny(clippy::missing_docs_in_private_items)\`, \`allow(non_local_definitions)\`, \`macro_export\`, \`doc(hidden)\`, \`doc(hidden)\`, \`doc(hidden)\`, \`doc(hidden)\``
- `macro invocations include \`with_span\`, \`external\``
- `lint/config focus inferred as \`clippy::missing_docs_in_private_items\`, \`missing_docs_in_private_items\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `extern crate proc_macros`
- `use proc_macros::{external, with_span}`
- `use m1::f2`
- `aux-build :../../ui/auxiliary/proc_macros.rs`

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
- `Compiletest directives must still be honored: \`aux-build\`, \`revisions\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/missing_docs_in_private_items/missing_docs_in_private_items.rs`
- `extension: .rs`
- `line_count: 1167`
- `byte_count: 25344`
- `functions: main, fn_pub, f1, f2, f3, f4, f1, f2`
- `structs: StructPub, StructFieldPub, StructTuplePub, StructCrate, StructFieldCrate, StructTupleCrate, StructCrateDoc, StructFieldCrateDoc`
- `enums: EnumPub, EnumCrate, EnumCrateDoc, EnumCrateHidden, EnumCrateExpect, E1, E2, E3`
- `traits: TraitAliasPub, TraitPub, TraitAliasCrate, TraitCrate, TraitAliasCrateDoc, TraitCrateDoc, TraitAliasCrateHidden, TraitCrateHidden`
- `impl blocks: StructFieldPub, TraitPub for StructPub, StructFieldCrate, TraitCrate for StructCrate, StructFieldCrateDoc, TraitCrate for StructCrateDoc, StructFieldCrateHidden, StructFieldCrateExpect`
- `macros: mac_rules_pub, mac_rules_crate, mac_rules_crate_doc, mac_rules_crate_hidden, mac_rules_crate_expect, mac_rules_pm, mac_rules_external, m2`
- `consts/statics: CONST_PUB, STATIC_PUB, C1, C2, C3, C4, C1, C2`
- `first_comment: / docs`
