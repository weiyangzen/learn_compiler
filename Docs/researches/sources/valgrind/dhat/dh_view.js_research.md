# Research: sources/valgrind/dhat/dh_view.js

## Purpose

`dh_view.js` implements the DHAT browser viewer. It loads a DHAT JSON profile, validates and normalizes the data, builds a compact radix tree of allocation/copy/event program points, and renders an interactive text tree sorted by selected metrics.

## Important APIs/data structures

- Global DOM references: `gInput`, `gSelect`, `gHeaderDiv`, `gTestingDiv`, `gMainDiv`, `gLegendDiv`, and `gTimingsDiv`.
- `gData` holds parsed DHAT JSON, `gRoot` holds the built tree, and `gFilename` drives the document title.
- `gSelectData` defines sort metrics: labels, highlighted fields, comparison field, enable predicate, significance predicate, and significance label.
- `TreeNode` represents leaf, internal, and aggregate nodes with statistics, frame prefixes, optional children, optional access arrays, and significance state.
- `buildTree()` validates the schema (`dhatFileVersion` 2), decompresses `acc` run-length encoding, and builds the radix tree from frame sequences.
- `displayTree()`, `appendTree()`, and `appendTreeInner()` render the tree into a `<pre>`.
- `loadFile()`, `changeSortMetric()`, `toggleClass()`, and `onLoad()` provide the top-level UI behavior.

## Control flow

On page load, `onLoad()` builds the file picker, Load button, sort metric `<select>`, main display area, legend, timings panel, and optional test harness. `loadFile()` reads the selected file with `FileReader`, parses JSON, calls `buildTree()`, and then renders through `displayTree()`. Changing the sort metric redisplays an already built tree.

`buildTree()` checks global and per-PP fields, updates select labels/enabled state based on heap/access availability, decompresses `acc`, and inserts each program point's frame sequence into a radix tree. The insertion logic handles shared prefixes, supersequences, subsequences, and new sibling leaves. `sigTree()` annotates nodes as self-significant, descendant-significant, or insignificant. `appendTreeInner()` sorts children, aggregates insignificant siblings, prints metrics/access histograms/frames, and assigns CSS classes and click handlers for collapsible internal nodes.

## Dependencies

The viewer depends on browser APIs: DOM manipulation, `FileReader`, `URLSearchParams`, `Intl.NumberFormat`, `performance.now`, and JSON parsing. It depends on the exact DHAT schema emitted by `dh_main.c`, including short field names and optional mode-specific fields.

## Integration points

`dh_main.c` prints a hint directing users to `dh_view.html`, whose page loads this script. `dh_test.js` reuses internal globals and functions for browser regression testing. CSS and HTML files outside this subset provide layout and styles for classes such as `section`, `legend`, `expanded`, `collapsed`, and heat-band classes.

## Risks

The radix-tree insertion code is complex and asserts on duplicate locations, which DHAT currently says should not occur. Exact number formatting is locale-dependent. The viewer assumes frame indexes in `pps[].fs` refer into `ftbl`; malformed indexes can produce bad output after basic field checks. The UI is text-heavy and uses non-ASCII glyphs for arrows, tree lines, infinity, and ditto marks, so copy/display behavior can vary by platform.

## Test/build signals

The main test signal is `dh_view.html?test=1`, which loads `dh_test.js` and compares rendered text against fixtures. Manual signals include loading real `dhat.out.*` files, successful schema version validation, enabled/disabled sort metrics matching mode flags, and functioning expand/collapse behavior.
