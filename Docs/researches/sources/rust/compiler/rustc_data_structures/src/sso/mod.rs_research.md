# Research: sources/rust/compiler/rustc_data_structures/src/sso/mod.rs

## Purpose
This module groups and re-exports small-storage-optimized map and set implementations.

## Important APIs/Data Structures
It declares `mod map` and `mod set`, then publicly re-exports `SsoHashMap` and `SsoHashSet`.

## Control Flow
There is no runtime control flow; this is a module facade.

## Dependencies
The file depends only on its sibling modules.

## Integration Points
Consumers import `crate::sso::{SsoHashMap, SsoHashSet}` through this module rather than directly referencing `map` or `set`.

## Risks
Any public API exposure is controlled here; forgetting to re-export a new SSO type would keep it private to the module.

## Test/Build Signals
Build success verifies the sibling modules compile and exports resolve.
