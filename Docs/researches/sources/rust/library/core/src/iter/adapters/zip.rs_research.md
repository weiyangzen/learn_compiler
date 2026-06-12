# Research: sources/rust/library/core/src/iter/adapters/zip.rs

## Purpose
Implements `Zip<A, B>` and the free `iter::zip` function, yielding pairs from two iterators until either is exhausted, plus internal trusted random-access infrastructure used by other adapters.

## Important APIs/data structures
- `Zip<A, B> { a, b, index, len }`; `index` and `len` are used by trusted random-access specializations.
- `zip(a, b)` converts both inputs with `IntoIterator`.
- `ZipImpl` specialization trait provides generic, trusted-no-coerce, and trusted-random-access implementations.
- Public unsafe traits `TrustedRandomAccess` and `TrustedRandomAccessNoCoerce` define contracts for unchecked indexed iteration.
- `try_get_unchecked` and `SpecTrustedRandomAccess` provide internal dispatch to unchecked access.
- `SpecFold` optimizes folding for trusted-length inputs.

## Control flow
- Generic `next` pulls `a.next()?` then `b.next()?` and returns a pair.
- Generic `size_hint` uses min lower/upper bounds.
- Generic `next_back` equalizes exact-size inputs by discarding extra back items, then pairs from the back.
- Trusted random-access `new` precomputes `len = min(a.size(), b.size())`; `next`, `nth`, and `next_back` update `index`/`len` before unchecked access to handle panics and side effects.
- Fold specialization either loops through normal `next`, unchecked indexes, or trusted-length `unwrap_unchecked` loops.

## Dependencies
- Uses `cmp`, `fmt`, iterator marker traits, `SourceIter`, `InPlaceIterable`, `TrustedLen`, `TrustedFused`, and `NonZero`.

## Integration points
- Re-exported as `Zip`, `zip`, `TrustedRandomAccess`, and `TrustedRandomAccessNoCoerce`.
- `try_get_unchecked` is used by `map`, `enumerate`, `skip`, and `fuse`.
- `SourceIter` and `InPlaceIterable` arbitrarily forward through the left-hand iterator.

## Risks
- The trusted random-access contracts are highly sensitive to repeated index access, side effects, coercions, and allowed post-access methods.
- `next_back` with unequal lengths and side-effecting inputs must discard extra elements exactly once.
- `Debug` intentionally hides inner trusted random-access iterators because their internal state may be unsafe to format after iteration starts.
- `TrustedLen` for `Zip` requires both inputs to be trusted.

## Test/build signals
- Tests should cover unequal lengths, reverse iteration, nested zips, size hints, folding, trusted random-access chains, side-effecting adapters, and debug formatting.
- Build signals include unsafe specialization traits and marker trait coherence across adapters.
