# Research: sources/rust-bindgen/bindgen/options/cli.rs

## Purpose

This file implements bindgen's command-line parser and translates parsed flags into a configured `Builder`, output writer, and verbosity flag. It is feature-exposed from `lib.rs` as `builder_from_flags` for the CLI path and mirrors a large portion of the builder API as Clap arguments.

## Important APIs and Data Structures

- `BindgenCommand` is the `clap::Parser` struct defining header input, output, depfile, enum/alias/union styles, allowlist/blocklist options, codegen selection, formatting, Rust target/edition, Clang passthrough args, callback-driven custom derives/attributes, dynamic loading, fallback macro parsing, wrapping static functions, and experimental/completion/version flags.
- `parse_codegen_config` converts comma-separated generation categories into `CodegenConfig`.
- `parse_rustfmt_config_path` requires absolute UTF-8 rustfmt config paths.
- `parse_abi_override` parses `REGEX=ABI` pairs.
- `parse_custom_derive` parses `REGEX=DERIVE1,DERIVE2`.
- `parse_custom_attribute` parses `REGEX=ATTR1,ATTR2` while respecting bracket nesting.
- `parse_field_attr` parses `TYPE::FIELD=ATTR` and validates the attribute token stream.
- `builder_from_flags` is the public conversion function.
- Local callback structs `PrefixLinkNameCallback`, `CustomDeriveCallback`, and `CustomAttributeCallback` implement `ParseCallbacks`.
- `CliArg` abstracts applying `bool`, `Option<T>`, and `Vec<T>` parsed arguments to builder methods.

## Control Flow

`builder_from_flags` parses `BindgenCommand` from the incoming iterator and destructures every field. It handles early-exit operations first: shell completion generation writes completions and exits; version printing reports bindgen version, optionally Clang version, and exits. Missing header returns an `io::Error`.

The function then creates a default `Builder`, defines helper callback types, and uses the `apply_args!` macro to apply most parsed fields. That macro either calls a builder method with the same name as the field or a supplied closure/function. Boolean flags apply only when true, options only when present, and vectors once per value.

After the bulk application, it processes paired `module_raw_line` values, opens either the output file or stdout writer, configures depfile output, optionally dumps preprocessed input, applies rustfmt configuration, installs custom derive and attribute callbacks with their own regex sets, conditionally enables experimental diagnostics, and returns `(builder, output, verbose)`.

## Dependencies

The file depends on public crate APIs from `crate` including `builder`, `Builder`, `CodegenConfig`, style enums, target/edition types, `Abi`, `Formatter`, `FieldVisibilityKind`, and callbacks. It uses `RegexSet`, `clap` parser and error types, optional `clap_complete`, `proc_macro2::TokenStream` for syntax validation, filesystem output through `File`, `io`, paths, `FromStr`, and `process::exit`.

## Integration Points

This file is the CLI-to-library bridge. Most fields correspond directly to `Builder` methods defined by the options macro elsewhere. Custom derive/attribute options integrate with codegen through parse callbacks rather than direct builder fields. `prefix_link_name` is also implemented as a parse callback that overrides generated link names.

The `clang_args` trailing var arg is passed through to `Builder::clang_arg`, making the CLI boundary also the Clang configuration boundary. Output and depfile handling integrate with the CLI executable's writing path after bindings are generated.

## Risks

- The huge destructuring and `apply_args!` mapping must stay synchronized with `BindgenCommand` fields and `Builder` methods; omissions can silently make flags ineffective.
- `module_raw_line` assumes Clap's `number_of_values = 2` invariant and unwraps the second value.
- Early `process::exit` calls make `builder_from_flags` unsuitable for contexts that expect a pure parser for version/completion modes.
- Custom attribute parsing tracks bracket nesting manually; unusual token strings could expose parsing edge cases even though final token validation helps.
- Some CLI flags invert builder defaults through closures, so semantic drift between field name and builder method is easy to introduce.
- The file opens output before generation, so path errors surface during flag conversion rather than after builder construction.

## Test and Build Signals

There are no local tests in this file. The crate-level command-line flag test in `lib.rs` verifies part of the round-trip from builder options to CLI flags, but does not validate parsing all CLI inputs. Stronger signals would include Clap parser tests for invalid codegen categories, ABI overrides, custom attributes with nested brackets, field attributes, rustfmt path validation, missing header handling, and generated builder behavior for representative flags. Build coverage should include the `__cli` feature and optional `experimental` diagnostics.
