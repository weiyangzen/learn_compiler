# Research: sources/rust/tests/ui/variants/variant-result-noresult-used-as-type.rs

## Purpose

`sources/rust/tests/ui/variants/variant-result-noresult-used-as-type.rs` is a Rust compiler UI-test source focused on enum variant namespacing, constructor/type namespaces, and layout behavior. The source anchors one regression or behavior check under `sources/rust/tests/ui/variants` and should be read as part of compiletest's source-plus-directive contract.

## Important APIs and Data Structures

- uses/imports: `use foo::MyEnum::Result;`, `use foo::NoResult;`, `pub use self::MyEnum::NoResult;`, `use foo::MyEnum::Result;`, `use foo;`
- enums: `pub enum MyEnum`
- functions: `fn new`, `fn new`, `fn new`, `fn newer`, `fn main`

## Control Flow

- Execution or checking centers on `main`, where the test constructs the relevant expressions, calls, imports, or type relationships.
- Local type declarations provide the concrete shapes whose variance, well-formedness, layout, or namespace behavior is checked.
- Test directives steer the compiletest harness: `@ edition:2015`; `@ ignore-sgx std::os::fortanix_sgx::usercalls::raw::Result changes compiler suggestions`.

## Dependencies

- `use foo::MyEnum::Result;`
- `use foo::NoResult;`
- `pub use self::MyEnum::NoResult;`
- `use foo::MyEnum::Result;`
- `use foo;`

## Integration Points

- Lives in the Rust UI test tree at `sources/rust/tests/ui/variants`, so it integrates with compiletest path-based discovery and category-specific expected output handling.
- The filename and directory place the case in the `enum variant namespacing, constructor/type namespaces, and layout behavior` coverage area.
- Nearby auxiliary or primary tests may share the same compiler feature area, but this report only relies on the listed source file itself.

## Risks

- Inline diagnostic annotations appear 4 time(s), so the expected stderr is part of the source-level contract.
- The file embeds expected compiler error text or labels, tying the test to diagnostic wording/classes.
- Because this is a UI test, small edits to spans, item names, feature attributes, or directive flags can change expected diagnostics even when semantic intent is unchanged.
- Compiler flags/revisions are part of the contract: `2015`.

## Test and Build Signals

- Primary signal is the Rust compiletest UI harness for this exact path.
- Source directives observed: `@ edition:2015`; `@ ignore-sgx std::os::fortanix_sgx::usercalls::raw::Result changes compiler suggestions`.
- Inline `//~` annotations must continue matching the compiler diagnostics.
