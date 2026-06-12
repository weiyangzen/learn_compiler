# Research: sources/rust/library/proc_macro/src/bridge/mod.rs

## Purpose
Defines the shared proc_macro bridge protocol: API method list, bridge configuration, marking machinery, serializable token tree data structures, diagnostics, and expansion globals.

## Important APIs/Data Structures
Key items include `with_api!`, `BridgeConfig`, API tag generation, trait `Mark`, wrapper `Marked<T, M>`, `LitKind`, `DelimSpan`, `Group`, `Punct`, `Ident`, `Literal`, `TokenTree`, `Diagnostic`, and `ExpnGlobals`. Macros `mark_noop!`, `mark_compound!`, and `compound_traits!` connect marking with RPC encode/decode.

## Control Flow
`with_api!` is invoked by client and server modules to generate matching method stubs, tags, and dispatch arms from one authoritative API list. Marking converts between client handle wrapper types and server concrete types before encoding or after decoding. Compound data structures recursively mark/unmark their fields.

## Dependencies
Depends on sibling bridge modules (`arena`, `buffer`, `client`, `closure`, `fxhash`, `handle`, `rpc`, `selfless_reify`, `server`, `symbol`), public proc_macro types such as `Delimiter`, `Spacing`, and `Level`, and `std::ops::Bound/Range` serialization.

## Integration Points
This is the protocol schema shared by proc_macro client and compiler server implementations. Adding, removing, or changing any API method or token data type here affects both sides of the bridge.

## Risks
Client/server API order and serialization must remain exactly synchronized. Marking mistakes can leak server types to client encoding or misuse handles. `LitKind::ErrWithGuar` lacks the original compiler guarantee type and is represented in a simplified bridge form.

## Test/Build Signals
Compilation of both client and server generated code is the first signal. Runtime proc_macro tests validate token tree conversion, span APIs, diagnostics, literals, and environment/path tracking across the bridge.
