# Research: sources/rust-clippy/util/gh-pages/theme.js

## Purpose
Theme initialization and switching for the Clippy lint list web page.

## Important APIs/Data Structures
Defines `storeValue`, `loadValue`, and `setTheme`; uses `localStorage`, `matchMedia`, DOM class/style toggles, and the `theme-choice` select element.

## Control Flow
Immediately marks the document as JavaScript-enabled, chooses a stored or preferred dark theme, applies CSS/highlight stylesheet toggles, and registers a change listener to persist future choices.

## Dependencies
Depends on specific stylesheet element IDs and a `theme-choice` control in the HTML.

## Integration Points
Complements `script.js` by sharing local storage naming and controlling visual presentation of the generated lint list.

## Risks
Missing DOM IDs cause runtime failures; unsupported localStorage is only caught in writes, not reads.

## Test/Build Signals
Browser testing should verify light, rust, coal/navy, and ayu themes toggle the correct stylesheets and persist.
