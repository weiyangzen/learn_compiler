# Research: sources/rust/src/tools/error_index_generator/redirect.js

## Purpose

Redirects old top-level error-index URLs to the mdBook-generated error index or a specific error-code page.

## Important APIs/Data Structures

An immediately invoked function inspects `window.location.hash`, validates `E[0-9]+`, and calls `window.location.replace` to either `./error_codes/<code>.html` or `./error_codes/error-index.html`.

## Control Flow

On page load, the script chooses the destination and exits after redirecting a valid hash-specific URL.

## Dependencies

Depends only on browser `window.location` and a regex guard to avoid open redirects.

## Integration Points

Referenced by the top-level redirect HTML emitted by `render_html` in `main.rs`.

## Risks

Only decimal E-codes are accepted. Any future nonstandard anchor format will fall back to the index. Relative paths assume the redirect page remains one level above `error_codes`.

## Test/Build Signals

Signals are browser navigation checks from `error-index.html`, especially `#E0001` style legacy links and nonmatching hashes.
