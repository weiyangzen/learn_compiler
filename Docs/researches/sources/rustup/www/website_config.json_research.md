# Research: sources/rustup/www/website_config.json

## Purpose
This JSON defines HTTP response security headers for the rustup website deployment.

## Important APIs/data structures
The top-level `headers` object sets `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection`, `Referrer-Policy`, and `Content-Security-Policy`. The CSP restricts default fetches to none and allows scripts, styles, and fonts from self, with images from self and `https://rust-lang.org`.

## Control flow
There is no executable flow. Deployment tooling reads this configuration and emits the configured headers for website responses.

## Dependencies
It depends on the website host or static-site deployment system understanding this schema.

## Integration points
The file integrates website static assets, `rustup.js`, CSS, images, and fonts with the security policy enforced by browsers.

## Risks
The CSP is intentionally restrictive; adding third-party scripts, images, analytics, or inline code requires coordinated header changes. Legacy `X-XSS-Protection` is browser-dependent.

## Test/build signals
Validation comes from deployment checks and browser devtools/network tests confirming headers are present and no required assets are blocked by CSP.
