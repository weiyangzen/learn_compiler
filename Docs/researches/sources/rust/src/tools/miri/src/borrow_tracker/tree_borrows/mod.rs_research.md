# Research: sources/rust/src/tools/miri/src/borrow_tracker/tree_borrows/mod.rs

## Purpose

`mod.rs` is the high-level Tree Borrows integration layer for Miri. It declares the Tree Borrows modules, defines retag permission policy, creates allocation trees, and exposes memory, retag, protector, exposure, and debug hooks to the interpreter.

## Important APIs/data structures

- `AllocState = Tree` makes the allocation borrow-tracker state a `Tree`.
- `Tree::new_allocation()` creates the root tag and initial tree.
- `Tree::before_memory_access()`, `before_memory_deallocation()`, and `release_protector()` adapt Miri memory events to tree operations.
- `NewPermission` stores freeze, non-freeze, outside permissions and optional protector kind.
- `NewPermission::new()` maps pointer type, mutability, retag mode, `Unpin`, `Freeze`, implicit-write settings, and attributes to initial Tree Borrows permissions.
- `EvalContextExt` exposes `tb_retag_ptr_value`, `tb_protect_place`, `tb_expose_tag`, `print_tree`, and debug naming.

## Control flow

New allocations create a fresh root tag and a `Tree` with root permissions. Explicit memory operations call `Tree::perform_access` or `Tree::dealloc` with current span and allocation information. Retagging computes `NewPermission`, allocates a fresh tag when needed, checks dereferenceability, logs tag creation, registers protectors in frame and global state, computes per-byte initial states with optional precise interior-mutability handling, performs parent accesses implied by the reborrow, notifies the data race model, and finally inserts the child into the tree.

Raw pointers are not reborrowed in Tree Borrows. Global boxes and references may be retagged; boxes with local allocators and mutable references to pinning types may be skipped. Size-zero retags are handled when an allocation can be identified, unlike Stacked Borrows' per-byte-only approach.

## Dependencies

The module depends on `diagnostics`, `foreign_access_skipping`, `perms`, `tree`, `tree_visitor`, `unimap`, and `wildcard`. It also depends on Rust type/layout queries, HIR attributes for `#[rustc_no_writable]`, Miri allocation metadata, global borrow-tracker state, protector kinds, and the data race tracker.

## Integration points

This file is the boundary between Miri interpreter hooks and Tree Borrows internals. It integrates with retag statements, function-entry protectors, in-place function passing protection, exposed-pointer handling for wildcard provenance, debug tree printing, pointer-tag tracking diagnostics, and non-atomic data race instrumentation for retag-implied accesses.

## Risks

Permission policy encodes core Tree Borrows semantics, including `UnsafeCell`, `Freeze`, `Unpin`, protected `noalias`, implicit writes, and raw-pointer behavior. Changing it can shift Miri's accepted/rejected programs. Protector data is duplicated in frame and global state, so registration must match release handling elsewhere. Precise interior-mutability maps must use allocation-relative ranges correctly, and retag-implied data race events must match the access actually performed.

## Test/build signals

Signals include Miri Tree Borrows pass/fail suites, retag tests for references, boxes, raw pointers, `UnsafeCell`, `Freeze`, pinning, implicit writes, function-entry protector tests, wildcard exposure tests, debug-name/print tests, and data-race tests involving retag-induced reads or writes.
