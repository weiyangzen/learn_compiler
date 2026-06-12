# Research: sources/rust/library/coretests/tests/pattern.rs

## Purpose
This file tests `std::str::pattern` searcher behavior for forward, reverse, reject, match, Unicode-boundary, and double-ended searches.

## Important APIs/Data Structures
It imports `std::str::pattern::*`. Macro `search_asserts!` drives searcher method calls. Local enum `Step` normalizes `SearchStep` and `Option<(usize, usize)>` into comparable `Matches`, `Rejects`, `InRange`, and `Done` variants. `STRESS` is a mixed Unicode string designed around shared UTF-8 bytes.

## Control Flow
Each test constructs a searcher from a needle and haystack, calls a fixed sequence of methods such as `next`, `next_back`, `next_match`, `next_match_back`, `next_reject`, and `next_reject_back`, then compares the sequence of normalized steps to expected byte ranges.

## Dependencies
It depends on unstable/internal pattern APIs exposed to coretests, UTF-8 byte indexing correctness, and the memchr-backed implementation details described in comments.

## Integration Points
The tests validate lower-level searchers that higher-level string methods such as `find`, `rfind`, and pattern iteration depend on.

## Risks
The stress cases are byte-index exact and sensitive to implementation changes that still preserve public string behavior. Maintaining Unicode boundary safety after memchr-based partial scans is the main behavioral risk.

## Test/Build Signals
Passing tests confirm searchers return expected match/reject byte ranges, converge under double-ended use, and recover correct boundary state after optimized match searches.
