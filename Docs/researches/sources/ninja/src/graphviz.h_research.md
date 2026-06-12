# Research: sources/ninja/src/graphviz.h

## Purpose

Declares the DOT graph emission helper for Ninja build graphs.

## Important APIs/Data Structures

`GraphViz` stores a `DyndepLoader`, visited node set, and visited edge set, and exposes `Start`, `AddTarget`, and `Finish`.

## Control Flow

Callers create a graph printer with `State` and `DiskInterface`, call `Start`, add one or more target nodes, and call `Finish`.

## Dependencies

Depends on `dyndep.h`, `graph.h`, STL set, and forward declarations for graph/disk/state types.

## Integration Points

Connects user-facing graph tools to core graph traversal and dyndep loading.

## Risks

The class writes directly to stdout through its implementation, limiting reuse in callers that need buffered or alternate output streams.

## Test/Build Signals

Compile signal comes from the graph tool build; behavior is inspectable by running graph visualization commands.
