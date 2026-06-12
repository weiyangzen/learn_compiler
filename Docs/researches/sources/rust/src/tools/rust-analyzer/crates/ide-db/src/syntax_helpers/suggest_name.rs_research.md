# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/syntax_helpers/suggest_name.rs

## Purpose

`suggest_name.rs` generates human-readable, non-conflicting names for variables, generic parameters, expressions, and types. It supplies heuristics for assists such as extract variable, inline format transformations, and code generation where rust-analyzer needs plausible local names.

## Important APIs and Data Structures

`NameGenerator` owns a `FxHashMap<SmolStr, usize>` that tracks used name prefixes and maximum numeric suffixes. Constructors can seed it from explicit names, local scope names, or non-local scope names. Public methods include `suggest_name`, `for_type`, `for_impl_trait_as_generic`, `for_variable`, and `try_for_variable`.

Constants define filtered traits, useless names and prefixes, wrapper types (`Box`, `Arc`, `Rc`, `Option`, `Result`), sequence types (`Vec`, `VecDeque`, `LinkedList`), stripped method prefixes, and methods that should be ignored while deriving names. Private helpers normalize to lower snake case, validate identifiers for the current edition, derive names from calls, parameters, patterns, expression types, trait names, sequences, and field accesses.

## Control Flow

`suggest_name` splits a numeric suffix from the candidate, checks the pool, and either returns the original name or appends/increments a suffix. `for_variable` first tries the parameter name when the expression is an argument to a resolved call or method. It then repeatedly tries names from function/method calls, expression type, and field access, stripping references, awaits, casts, parentheses, dereferences, try expressions, and useless method calls as it walks inward. If no candidate survives normalization, it falls back to `var_name`.

Type naming strips references, unwraps known wrapper types to their first type argument, pluralizes known sequence/slice element types when safe, derives trait object and single `impl Trait` names while ignoring common marker traits, and rejects invalid or unhelpful names. `for_impl_trait_as_generic` picks the first alphabetic character from the first bound type or falls back to `T`, then runs through conflict resolution.

## Dependencies

The module depends on `hir::{Semantics, SemanticsScope}` for scope names, call resolution, parameter source lookup, type information, and crate edition. It uses `syntax` AST, edition-aware tokenization through `super::LexedStr`, `stdx::to_lower_snake_case`, `itertools::Itertools`, `rustc_hash::FxHashMap`, and local `RootDatabase`.

## Integration Points

Name suggestions are consumed by assists and refactors that introduce new bindings or generic parameters. The module bridges semantic type/call information with syntax heuristics, and its scope seeding prevents generated names from colliding with existing locals or non-locals depending on caller needs.

## Risks

The heuristics are intentionally opinionated. Useless-name and prefix filters can discard a user-meaningful method name, while type-based fallback may produce broad names such as `items`. Pluralization is conservative and English-centric. Parameter-name inference depends on successful call resolution and source mapping. Identifier validation must track edition keyword rules. Numeric suffix splitting handles multibyte identifiers carefully, so regressions there can break Unicode names.

## Test and Build Signals

The local tests cover function and method calls, generic calls, parameter-name inference, mutable/ref/box patterns, unresolved calls, UFCS and self parameters, primitive fallbacks, struct/enum/type-derived names, dyn and impl trait names, wrapper and sequence types, reference/cast/useless-method stripping, field names, From/Into constructors, filtered prefixes, and numeric suffix conflict handling. Running `ide-db` tests is the direct signal.
