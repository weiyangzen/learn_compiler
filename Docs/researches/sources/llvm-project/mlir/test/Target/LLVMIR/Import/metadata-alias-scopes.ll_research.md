# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/metadata-alias-scopes.ll

## Purpose

Verifies import of LLVM alias scope and noalias metadata into MLIR LLVM dialect alias analysis attributes.

## Important APIs and Data Structures

Important IR metadata includes `!alias.scope`, `!noalias`, `!llvm.experimental.noalias.scope.decl`, alias domains/scopes, and memory operations including load, store, memcpy, memset, and call-like operations. Expected structures include `#llvm.alias_scope_domain`, `#llvm.alias_scope`, and metadata arrays on imported ops.

## Control Flow

Several split-input modules define alias scopes, multiple domains, and supported memory operations. The importer builds alias scope/domain attributes first, then attaches alias/noalias metadata to operations that accept memory-effect metadata.

## Dependencies

Depends on LLVM metadata parsing, MLIR LLVM dialect metadata attribute printers, intrinsic declaration handling for noalias scope declarations and memory intrinsics, plus FileCheck.

## Integration Points

Protects the import bridge for alias analysis metadata consumed by later optimization and lowering passes in LLVM dialect.

## Risks

Alias scope identity is metadata-node based, so uniquing, domain linkage, and ordering must remain stable. Unsupported ops should not silently receive malformed metadata, and duplicate names across domains must not collide.

## Test and Build Signals

Uses `mlir-translate -import-llvm -split-input-file %s | FileCheck %s`; checks validate alias scope declarations and per-operation metadata.
