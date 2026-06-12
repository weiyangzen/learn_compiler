# Research: sources/rust/src/tools/clippy/util/gh-pages/script.js

## Purpose
Implements client-side behavior for the generated Clippy lint listing on gh-pages: searching, filtering, URL persistence, expansion, copy-to-clipboard, keyboard shortcuts, and lazy syntax highlighting. The source currently has 406 lines and 12895 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Main objects/functions are `searchState`, `filters`, `resetCheckboxes`, `expandLint`, `copyToClipboard`, `toggleExpansion`, `setupDropdown`, `setURL`, `parseURL`, `addListeners`, `highlightLazily`, and the `elements` DOM cache. Lint records cache article element, group, level, version, applicability, and filter flags.

## Control Flow
On load it reads persisted shortcut settings, wires DOM listeners, initializes lazy highlighting, parses URL query/hash state, and applies filters. User input updates search/filter flags on cached lint articles, hides or shows entries, refreshes counts, and writes compact query parameters to browser history.

## Dependencies
Depends on browser DOM APIs, `URLSearchParams`, `history`, `navigator.clipboard`, `IntersectionObserver`, and global `hljs` plus local storage helpers supplied by the generated page environment.

## Integration Points
Used by Clippy documentation pages generated for publication. It expects specific markup classes and ids such as lint `article` nodes, `.lint-group`, `.lint-level`, `.label-version`, `.applicability`, filter dropdowns, and search controls.

## Risks
The code is tightly coupled to generated HTML structure. Search logic returns early inside the term loop, so multi-term semantics are sensitive to ordering. Clipboard and IntersectionObserver support vary by browser/security context, and URL state must stay backward compatible for shared links.

## Test/Build Signals
No standalone test file is present here; validation is primarily browser/manual smoke testing of generated gh-pages output plus linting or static checks if the surrounding Clippy docs build runs them.
