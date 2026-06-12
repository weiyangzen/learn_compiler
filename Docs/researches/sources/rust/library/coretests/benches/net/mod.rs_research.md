# Research: sources/rust/library/coretests/benches/net/mod.rs

## Purpose

Defines the network benchmark module boundary.

## Important APIs and Data Structures

The only item is `mod addr_parser;`.

## Control Flow

No runtime flow exists in this module shim; benchmark definitions are delegated to `addr_parser.rs`.

## Dependencies

Depends on sibling `addr_parser.rs`.

## Integration Points

Integrated from `benches/lib.rs` as `mod net;`.

## Risks

Risk is limited to module path drift.

## Test and Build Signals

Build signal is successful resolution of the address parser benchmark module.
