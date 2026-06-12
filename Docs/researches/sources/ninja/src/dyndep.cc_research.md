# Research: sources/ninja/src/dyndep.cc

## Purpose

Loads dynamically discovered dependency files and mutates existing graph edges with additional implicit inputs, implicit outputs, and restat bindings.

## Important APIs/Data Structures

`DyndepLoader::LoadDyndeps`, `LoadDyndepFile`, and `UpdateEdge` operate on `Node`, `Edge`, `DyndepFile`, `Dyndeps`, `State`, and `DiskInterface`.

## Control Flow

Loading clears the dyndep pending flag, parses the dyndep file, updates every outgoing edge that binds that dyndep node, checks that each required edge is mentioned, and rejects unused dyndep entries. `UpdateEdge` appends outputs, inserts inputs before order-only deps, and updates node edge links.

## Dependencies

Depends on `dyndep_parser.h`, `graph.h`, `state.h`, `disk_interface.h`, `explanations.h`, and `util.h`.

## Integration Points

Called by `DependencyScan` when a dyndep node becomes ready and by `GraphViz` before printing graph edges affected by pending dyndeps.

## Risks

Graph mutation after parsing must preserve input ordering and output ownership. Multiple producers for an implicit output are rejected, but partial updates before an error can complicate callers.

## Test/Build Signals

Covered by dyndep-related cases in `graph_test.cc`, including missing entries, extra entries, multiple producers, restat, and readiness interactions.
