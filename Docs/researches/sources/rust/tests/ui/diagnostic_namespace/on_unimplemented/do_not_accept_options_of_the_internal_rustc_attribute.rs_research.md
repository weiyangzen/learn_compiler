# Research: sources/rust/tests/ui/diagnostic_namespace/on_unimplemented/do_not_accept_options_of_the_internal_rustc_attribute.rs

## Purpose
Exercises `#[diagnostic::on_unimplemented]` customization for trait obligation diagnostics. In-file comments add: cannot use special rustc_on_unimplement symbols in the format string

## Important APIs/Data Structures
Primary Rust items: `trait Foo`, `trait Bar`, `trait Baz`, `fn takes_foo`, `fn takes_bar`, `fn takes_baz`, `fn main`, `impl Bar for i32`. Important attributes: `#[diagnostic::on_unimplemented( on(Self = "&str"), //~^WARN malformed `diagnostic::on_unimplemented` attribute message = "trait has `{Self}` and `{T}` as params", label = "trait has `{Self}` and `{T}` as params", note = "trait has `{Self}` and `{T}` as params", parent_label = "in this scope", //~^WARN malformed `diagnostic::on_unimplemented` attribute append_const_msg //~^WARN malformed `diagnostic::on_unimplemented` attribute )]`, `#[diagnostic::on_unimplemented = "Message"]`, `#[diagnostic::on_unimplemented(message = "Not allowed to apply it on a impl")]`, `#[diagnostic::on_unimplemented]`, `#[diagnostic::on_unimplemented( message = "{from_desugaring}{direct}{cause}{integral}{integer}{struct}{enum}{union}", //~^WARN there is no parameter `from_desugaring` on trait `Baz` //~|WARN there is no parameter `direct` on trait `Baz` //~|WARN there is no parameter `cause` on trait `Baz` //~|WARN there is no parameter `integral` on trait `Baz` //~|WARN there is no parameter `integer` on trait `Baz` //~|WARN there is no parameter `r#struct` on trait `Baz` //~|WARN there is no parameter `r#enum` on trait `Baz` //~|WARN there is no parameter `union` on trait `Baz` label = "{float}{_Self}{crate_local}{Trait}{ItemContext}{This}" //~^WARN there is no parameter `float` on trait `Baz` //~|WARN there is no parameter `_Self` on trait `Baz` //~|WARN there is no parameter `crate_local` on trait `Baz` //~|WARN there is no parameter `Trait` on trait `Baz` //~|WARN there is no parameter `ItemContext` on trait `Baz` //~|WARN there is no parameter `This` on trait `Baz` )]`.

## Control Flow
`main` is the entry point used by compiletest or run-pass execution; annotated source lines intentionally trigger compiler diagnostics; `for` loops participate in pattern, iterator, or drop-scope checks; diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
Compiletest directives: reference: attributes.diagnostic.on_unimplemented.format-parameters; reference: attributes.diagnostic.on_unimplemented.keys; reference: attributes.diagnostic.on_unimplemented.syntax; reference: attributes.diagnostic.on_unimplemented.invalid-formats.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Expected stderr is sensitive to exact wording, span placement, and suggestion applicability. Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata.

## Test/Build Signals
Expected diagnostic annotations: ERROR=3, WARN=19. Representative annotations: WARN: malformed `diagnostic::on_unimplemented` attribute; WARN: malformed `diagnostic::on_unimplemented` attribute; WARN: malformed `diagnostic::on_unimplemented` attribute; WARN: malformed `diagnostic::on_unimplemented` attribute.
