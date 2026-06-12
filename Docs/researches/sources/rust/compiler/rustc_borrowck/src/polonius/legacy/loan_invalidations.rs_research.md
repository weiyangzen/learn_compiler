# Research: sources/rust/compiler/rustc_borrowck/src/polonius/legacy/loan_invalidations.rs

## Purpose
This file emits legacy Polonius `loan_invalidated_at` facts by simulating borrowck access checks over MIR. It mirrors much of the standard borrow-checking access classification so the legacy Polonius engine sees invalidation points compatible with rustc borrowck behavior.

## Important APIs/Data Structures
- `emit_loan_invalidations` creates a `LoanInvalidationsGenerator` visitor.
- `LoanInvalidationsGenerator` holds `PoloniusFacts`, `BorrowSet`, body, `TyCtxt`, `PoloniusLocationTable`, and dominators.
- Access classification uses `AccessDepth`, `ReadOrWrite`, `ReadKind`, `WriteKind`, `LocalMutationIsAllowed`, `ArtificialField`, and `BorrowIndex` from `lib.rs`.
- It reuses `each_borrow_involving_path`, `is_active`, and `borrow_of_local_data`.

## Control Flow
The visitor checks two-phase activations before every statement and terminator. Statements consume rvalues and mutate assignment targets, handle `StorageDead` as shallow writes, and ignore statements irrelevant to borrowck. Terminators consume operands, mutate destinations/resume args, handle drops with `AccessDepth::Drop`, and invalidate local borrows at yields, returns, unwind resume, and coroutine drops.

`consume_rvalue` classifies references, reborrows, raw pointers, operands, discriminants, aggregates, and unsafe binders into read/write/reservation accesses. `check_access_for_conflict` scans all borrows involving the accessed path and emits invalidations for active mutable-borrow reads, reservations, activations, and writes, while allowing compatible shared/fake reads and inactive two-phase reservations.

## Dependencies
The module depends on MIR visitor APIs, dominators, `BorrowSet`, `path_utils`, core borrowck access enums, and `PoloniusLocationTable` for start-point indexing.

## Integration Points
`polonius/legacy/mod.rs::emit_facts` calls this during fact generation. The emitted `loan_invalidated_at` facts are consumed by the legacy Polonius engine and can also be written by `-Znll-facts`. It must stay aligned with `MirBorrowckCtxt::check_access_for_conflict` in `lib.rs`.

## Risks
The code is intentionally duplicated from main borrowck, so behavior can drift when new MIR statements/terminators or access kinds are added. Some statement kinds are treated as bugs if they appear in this MIR phase. `emit_loan_invalidated_at` uses start indices, while other facts use midpoints; mismatches would change datalog semantics. The comment questions whether treating reservations as writes is exactly right.

## Test/Build Signals
Legacy Polonius UI/fact tests, two-phase borrow tests, coroutine yield tests, inline asm borrow tests, and `-Znll-facts` outputs are key signals. Exhaustiveness/build failures should occur when MIR enums change.
