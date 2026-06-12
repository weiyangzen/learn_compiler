# Research: sources/rust/library/core/src/error.rs

## Purpose

`error.rs` defines `core::error::Error`, downcasting support for error trait objects, experimental type-driven member access, source-chain iteration, and core error impls. It brings the basic error trait into `core` while preserving object-safe reporting and source chaining.

## Important APIs and Data Structures

- `Error: Debug + Display` provides `source`, hidden `type_id`, deprecated `description`/`cause`, and unstable `provide`.
- Inherent methods on `dyn Error + 'static` provide `is<T>`, `downcast_ref<T>`, and `downcast_mut<T>`, with forwarding impls for `Send` and `Send + Sync` trait objects.
- `dyn Error::sources()` returns a `Source<'_>` iterator over the current error and recursive sources.
- `request_value<T>` and `request_ref<T>` query an error through the unstable generic member access API.
- `Request<'a>` is a transparent wrapper around a tagged erased value and offers `provide_value`, `provide_value_with`, `provide_ref`, `provide_ref_with`, and `would_be_satisfied_by_*` helpers.
- `tags` defines internal type tags: `Type`, `MaybeSizedType`, `Value<T>`, `MaybeSizedValue<T>`, and `Ref<I>`.
- `TaggedOption`, unsafe `Erased`, and `Tagged<E>` implement the dynamic typed storage used by requests.
- `Source<'a>` implements `Iterator` and `FusedIterator`.

## Control Flow

An `Error` implementor usually supplies `Display`, `Debug`, and optionally `source`. Downcasting compares `TypeId::of::<T>()` with the concrete type id returned by the private-token-protected `type_id` method; on match, raw casts recover `&T` or `&mut T`.

The source iterator starts at the current trait object and advances by repeatedly calling `Error::source`. Generic member access builds a `Tagged` request with a `TypeId` for the requested tag and an empty `TaggedOption`. The error's `provide` method receives a mutable `Request`; provider methods only fill the option if the tag matches and it has not already been satisfied. Lazy `provide_*_with` variants avoid computing values unless the tag matches.

The `Error for &T` impl forwards `cause`, `source`, and `provide` through the referenced error. Several core error types implement `Error` directly at the end of the file.

## Dependencies

The module depends on `crate::any::TypeId`, `crate::fmt::{Debug, Display, Formatter}`, `crate::iter::FusedIterator`, and specific core error types from `fmt`, `cell`, `char`, `time`, `ffi`, and `slice`. It includes `error.md` as module documentation. Compiler attributes include diagnostics, unstable feature gates, and support for incoherent inherent impls on `dyn Error`.

## Integration Points

`Error` is consumed by `Result`-based APIs, error-reporting libraries, `std::error::Error`, downcasting code, source-chain traversal, and experimental providers such as backtrace reporting. The core impls allow foundational errors like `fmt::Error`, borrow errors, integer/char/time/ffi/slice errors, and references to errors to participate in the common trait.

## Risks

The hidden `type_id` mechanism is explicitly memory-safety-sensitive: if user code could override it, downcasting could become unsound. `Request` uses transparent layout and raw casts guarded by tag `TypeId`; any mismatch between tag identity and erased storage type would be unsound. Provider delegation to sources can duplicate context and is discouraged. Source chains can theoretically cycle if implementations return cyclic sources. Deprecation compatibility for `description` and `cause` still matters for older code.

## Test/Build Signals

Build signals include object safety, downcast methods for plain/`Send`/`Send + Sync` trait objects, feature-gated `error_generic_member_access` and `error_iter`, and the included docs. Tests should cover downcast success/failure, source iteration order and fused behavior, `Request` value/ref provisioning, lazy provisioning only on matching unsatisfied requests, `Error for &T` forwarding, deprecated method compatibility, and safety-sensitive `TypeId` behavior.
