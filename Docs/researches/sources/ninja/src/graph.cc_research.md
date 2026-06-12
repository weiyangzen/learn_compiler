# Research: sources/ninja/src/graph.cc

## Purpose

Implements graph node state, edge command expansion, dependency scanning, implicit dependency loading, dyndep loading delegation, and input collection.

## Important APIs/Data Structures

Important code includes `Node::Stat`, `DependencyScan::{RecomputeDirty,RecomputeNodeDirty,VerifyDAG,RecomputeOutputsDirty,RecomputeOutputDirty}`, `ImplicitDepLoader`, `EdgeEnv`, `Edge` binding helpers, and `InputsCollector`.

## Control Flow

Dirty scanning walks producing edges depth first, detects cycles, queues validation nodes, loads dyndeps when ready, loads depfile/deps-log inputs once, stats outputs, compares dirty inputs, mtimes, build-log command hashes, generator/restat flags, and marks outputs dirty/readiness state.

## Dependencies

Depends on build/deps logs, depfile parser, disk interface, manifest parser, metrics, state, util, dyndep loader, explanations, and graph declarations.

## Integration Points

This is the central integration point between parsed manifests, filesystem state, build logs, depfiles, dyndep files, scheduler readiness, and tools like `inputs`.

## Risks

Risk concentrates in mutation during traversal: depfiles and dyndeps add inputs/outputs while cycle detection is active. Ordering of implicit and order-only deps must remain stable for command expansion and dirty decisions.

## Test/Build Signals

Extensively covered by `graph_test.cc` and `disk_interface_test.cc` for implicit deps, dyndeps, cycles, phony mtimes, validations, command expansion, and edge queue priority.
