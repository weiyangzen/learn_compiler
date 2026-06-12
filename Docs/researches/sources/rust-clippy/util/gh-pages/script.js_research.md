# Research: sources/rust-clippy/util/gh-pages/script.js

## Purpose
Client-side behavior for the generated Clippy lint list page: search, filtering, URL state, expansion, clipboard copying, dropdowns, shortcuts, and lazy highlighting.

## Important APIs/Data Structures
Defines `searchState`, `filters`, `elements`, `handleInputChanged`, `handleShortcut`, `resetCheckboxes`, `setURL`, `parseURL`, `addListeners`, and `highlightLazily`; uses DOM APIs, `URLSearchParams`, `history`, `navigator.clipboard`, and `IntersectionObserver`.

## Control Flow
On load it caches DOM elements, wires listeners, lazily highlights docs, parses URL filters, and applies search/filter state. User input updates article visibility and URL query parameters.

## Dependencies
Depends on page markup conventions such as `article`, `.lint-group`, `.lint-level`, `.applicability`, dropdown `data-filter` attributes, and `hljs` being available.

## Integration Points
Runs on Clippy gh-pages lint documentation generated from lint metadata and coordinates with `theme.js` for persisted settings helpers.

## Risks
DOM structure changes can break filtering; clipboard and local history APIs need browser support; search matching currently returns early per term and must be handled carefully if changed.

## Test/Build Signals
Manual browser testing should confirm filter counts, URL persistence, back/forward parsing, copy buttons, expand/collapse, shortcuts, and lazy code highlighting.
