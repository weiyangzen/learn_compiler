# Research: sources/rust/library/core/src/borrow.rs

## Purpose

`borrow.rs` defines the `Borrow` and `BorrowMut` traits for viewing owned or wrapped values as borrowed forms with equivalent behavior. The module documents the key semantic contract that `Eq`, `Ord`, and `Hash` behavior must match between the owned value and its borrowed view when `Borrow` is used in generic collections.

## Important APIs and Data Structures

- `pub const trait Borrow<Borrowed: ?Sized>` provides `fn borrow(&self) -> &Borrowed`.
- `pub const trait BorrowMut<Borrowed: ?Sized>: Borrow<Borrowed>` provides `fn borrow_mut(&mut self) -> &mut Borrowed`.
- Blanket impl `Borrow<T> for T` returns `self`.
- Blanket impl `BorrowMut<T> for T` returns `self`.
- Reference impls allow `&T` and `&mut T` to borrow as `T`, and `&mut T` to borrow mutably as `T`.
- Diagnostic items identify `Borrow`, `BorrowMut`, and the no-op borrow method.

## Control Flow

All implementations are simple reference projections. For owned `T`, immutable and mutable borrow methods return the receiver. For `&T` and `&mut T`, `borrow` returns the referenced target; for `&mut T`, `borrow_mut` returns the mutable target.

## Dependencies

The file is largely standalone and uses language/core reference semantics. Its documentation references hashing and collections concepts, but the implemented code does not import external modules beyond compiler attributes and trait syntax.

## Integration Points

`Borrow` is used by generic APIs that need owned keys to be searchable by borrowed keys, such as map-like collections. `array/mod.rs` and `bstr/mod.rs` implement these traits for array and byte-string types. The semantic contract differentiates `Borrow` from `AsRef`, which has weaker equivalence requirements.

## Risks

The main risk is misuse by implementers rather than code complexity in this file. Types with different equality or hash semantics for the wrapper and underlying view must not implement `Borrow` for that view, or collections can look in the wrong bucket or compare inconsistently. Blanket impl coherence is also sensitive: adding more blanket impls could overlap with downstream or core implementations.

## Test and Build Signals

Signals include trait resolution tests for owned values, shared references, mutable references, and unsized borrowed targets; const trait tests under `const_convert`; and collection behavior tests showing that `Borrow`-based lookup works when hash and equality are equivalent.
