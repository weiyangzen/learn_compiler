# Research: sources/rust/compiler/rustc_serialize/src/lib.rs

## Purpose
This is the crate root for `rustc_serialize`, a compiler-internal support crate for encoding and decoding rustc data structures. It declares feature gates needed by implementation details and exposes the serialization traits plus concrete encoding modules.

## Important APIs/Data Structures
The crate publicly re-exports `Decodable`, `Decoder`, `Encodable`, and `Encoder` from `serialize.rs`. It exposes public modules `int_overflow`, `leb128`, and `opaque`, while keeping the implementation module `serialize` private apart from the re-exported traits.

## Control Flow
There is no runtime control flow. At compile time, crate attributes enable internal features such as `core_intrinsics`, `min_specialization`, `never_type`, and `sized_hierarchy`. In tests, `extern crate self as rustc_serialize` lets macros refer to the crate by its canonical path.

## Dependencies
Dependencies are declared elsewhere, but this file depends on the local modules it declares. The enabled language features support specialized impls in `serialize.rs` and hot-path intrinsics in opaque encoding.

## Integration Points
Downstream compiler crates import the re-exported traits and use `opaque` encoders/decoders for binary metadata and incremental-cache formats. Derive macros from `rustc_macros` expect the crate path and traits exported here.

## Risks
Changing the public re-exports or module visibility would affect derive-generated code and downstream compiler crates. Removing feature gates requires auditing implementations that depend on specialization, never type support, and sized hierarchy internals.

## Test/Build Signals
The crate's tests are attached to submodules such as `leb128` and `opaque`. Build success is the main signal for this file: module declarations, feature attributes, and test-only crate aliasing must compile together.
