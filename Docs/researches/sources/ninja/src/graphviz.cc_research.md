# Research: sources/ninja/src/graphviz.cc

## Purpose

Emits GraphViz DOT output for a target subgraph, loading pending dyndeps when necessary to show discovered edges.

## Important APIs/Data Structures

`GraphViz::Start`, `AddTarget`, and `Finish` manage output; `visited_nodes_`, `visited_edges_`, and embedded `DyndepLoader` prevent duplicate traversal and support dynamic dependencies.

## Control Flow

`Start` prints graph defaults. `AddTarget` prints a node, stops on leaves, loads pending dyndeps with warnings on error, emits either a direct single-input/single-output edge or an ellipse rule node with input/output arcs, then recurses into inputs. `Finish` closes the graph.

## Dependencies

Depends on `graphviz.h`, `dyndep.h`, `graph.h`, stdio, and algorithm string replacement.

## Integration Points

Used by Ninja graph visualization tooling to inspect the build graph, including dyndep-expanded graphs.

## Risks

Labels are printed with minimal escaping, so unusual characters in paths or rule names may not produce valid DOT. Errors while loading dyndeps are warnings, not hard failures.

## Test/Build Signals

Build signal is tool compilation; runtime signal is syntactically useful DOT output for representative graphs.
