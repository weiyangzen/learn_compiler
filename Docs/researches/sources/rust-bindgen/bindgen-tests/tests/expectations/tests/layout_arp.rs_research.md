# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/layout_arp.rs

## Purpose

This expectation validates packed ARP and Ethernet address bindings. It checks that protocol constants and packed network headers retain C sizes, alignments, and offsets without adding Rust padding.

## Important APIs and Data Structures

Structs include `ether_addr`, `arp_ipv4`, `arp_hdr`. Constants include `ETHER_ADDR_LEN`, `ARP_HRD_ETHER`, `ARP_OP_REQUEST`, `ARP_OP_REPLY`, `ARP_OP_REVREQUEST`, `ARP_OP_REVREPLY`, `ARP_OP_INVREQUEST`, `ARP_OP_INVREPLY`. Representation attributes observed: `C, packed`. Derive sets include `Debug, Default, Copy, Clone`.  

## Control Flow

The file is declarative: constants, type aliases, structs, modules, and layout assertion blocks are evaluated at compile time rather than driving runtime behavior.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. Compile-time ABI checks depend on `std::mem::offset_of!`, `size_of`, and `align_of`.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. ABI integration is checked by 3 size, 3 alignment, and 11 offset assertion expression(s).

## Risks

Any upstream C layout, target ABI, or Rust representation change can trip the compile-time layout assertions. Packed structs make references to fields risky; consumers must avoid creating unaligned Rust references.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. The const assertion block must type-check, proving expected size, alignment, and field offsets for the configured target.
