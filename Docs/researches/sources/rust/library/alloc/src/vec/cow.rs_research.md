# Research: sources/rust/library/alloc/src/vec/cow.rs

## Purpose

`vec/cow.rs` supplies `Cow<'a, [T]>` conversions for slices, arrays, vectors, vector references, and iterators. It connects `Vec<T>` with the clone-on-write borrowed/owned slice abstraction.

## Important APIs/Data Structures

- `impl From<&'a [T]> for Cow<'a, [T]>` returns `Cow::Borrowed`.
- `impl From<&'a [T; N]> for Cow<'a, [T]>` coerces the array reference to a slice and returns `Cow::Borrowed`.
- `impl From<Vec<T>> for Cow<'a, [T]>` returns `Cow::Owned` without cloning.
- `impl From<&'a Vec<T>> for Cow<'a, [T]>` borrows `v.as_slice()`.
- `impl FromIterator<T> for Cow<'a, [T]>` collects into an owned vector.

## Control Flow

All conversion implementations are direct. Borrowed input paths wrap existing slice memory without allocation. Owned `Vec<T>` input transfers the vector into the owned variant. Iterator collection delegates to `FromIterator::from_iter` for the owned vector and wraps the result in `Cow::Owned`.

## Dependencies

- `super::Vec` is the owned backing store for `Cow<'a, [T]>`.
- `crate::borrow::Cow` supplies the borrowed/owned enum.
- `T: Clone` is required by `Cow<[T]>` because the owned form must be cloneable from borrowed data when clone-on-write is requested.

## Integration Points

- These impls allow ergonomic APIs to accept or return clone-on-write slice data without manual `Cow::Borrowed`/`Cow::Owned` construction.
- Iterator collection into `Cow<'a, [T]>` naturally produces an owned vector and uses the same vector collection machinery as `Vec<T>`.
- `sync.rs` also consumes `Cow` in `From<Cow<'a, B>> for Arc<B>`, so slice COW conversions can feed shared ownership conversions.

## Risks

- The borrowed conversions do not clone data; callers must respect the input lifetime.
- `FromIterator` always allocates an owned vector, even if the source originated as borrowed data.
- The `T: Clone` bound can look unnecessary for owned `Vec<T>` conversion, but it is required by the `Cow<[T]>` borrowed-to-owned contract.

## Test/Build Signals

- No local tests or debug assertions are present.
- Doctests in comments cover conversion intent for each impl.
- Build validation mainly checks trait coherence and stable feature gates (`cow_from_vec`, `cow_from_array_ref`, `cow_from_vec_ref`, and `rust1`).
