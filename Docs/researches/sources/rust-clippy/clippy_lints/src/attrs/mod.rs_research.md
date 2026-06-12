# Research: sources/rust-clippy/clippy_lints/src/attrs/mod.rs

## Purpose

`attrs/mod.rs` is the coordinating module for Clippy attribute lints. It declares the lint set, groups them into early, post-expansion early, and late passes, and routes rustc AST or HIR callbacks to the specialized attribute checkers.

## Important APIs/Data Structures

The main pass types are `Attributes`, `EarlyAttributes`, and `PostExpansionEarlyAttributes`. Important state is `Msrv` or `MsrvStack` from configuration. The file declares lints such as `ALLOW_ATTRIBUTES`, `DEPRECATED_CFG_ATTR`, `DEPRECATED_CLIPPY_CFG_ATTR`, `DEPRECATED_SEMVER`, `DUPLICATED_ATTRIBUTES`, `IGNORE_WITHOUT_REASON`, `INLINE_ALWAYS`, `MIXED_ATTRIBUTES_STYLE`, `NON_MINIMAL_CFG`, `REPR_PACKED_WITHOUT_ABI`, `SHOULD_PANIC_WITHOUT_EXPECT`, `UNNECESSARY_CLIPPY_CFG`, and `USELESS_ATTRIBUTE`.

## Control Flow

`Attributes` runs late HIR callbacks over items, impl items, and trait items. It filters relevant functions through `utils` before calling `inline_always::check`, and always passes item attributes to `repr_attributes::check`. `EarlyAttributes` inspects raw attributes before expansion for cfg-related lints. `PostExpansionEarlyAttributes` inspects crate and item attributes after expansion, handles lint-reason MSRV gates, checks semver, duplicated attributes, panic/ignore annotations, useless lint attributes on imports, and mixed inner/outer styles.

## Dependencies

The module depends on `clippy_config::Conf`, `clippy_utils` diagnostics and MSRV helpers, rustc AST/HIR/lint types, `rustc_span::sym`, and sibling modules under `attrs`. It also uses the local `utils` helpers for lint-level parsing and relevance filtering.

## Integration Points

This file is the registration and dispatch surface for attribute lints in `clippy_lints`. The lint declarations are consumed by the central Clippy lint registry, while the pass constructors read user configuration and MSRV settings.

## Risks

Most risk is in pass timing. Some checks must see pre-expansion AST while others need post-expansion attributes or type-checked HIR. Incorrect MSRV handling can produce suggestions for unavailable syntax. Attribute syntax is macro-sensitive, and some diagnostics intentionally avoid expanded code.

## Test/Build Signals

Build signals are successful compilation of all sibling attr modules and lint pass registration. Test signals should include UI tests for each declared lint, MSRV-gated suggestions, macro-expanded attributes, crate-level attributes, imports, trait/impl items, and `cargo clippy --tests` coverage for test-only attributes.
