# Research: sources/rust/src/tools/miri/ci/scrape-targets.py

## Purpose
This script extracts target triples from rustdoc's platform-support HTML for use by `build-all-targets.sh`.

## Important APIs/Data Structures
It uses `sys.argv[1]`, `BeautifulSoup(html, features="html.parser")`, `soup.find_all("table")[1:3]`, table rows, and `row.find('code')`.

## Control Flow
The script reads the HTML file path passed on the command line, parses it with BeautifulSoup, selects the second and third tables, finds every row with a `<code>` element, and prints each code text as a target triple.

## Dependencies
It depends on Python, `bs4`/BeautifulSoup, and the current structure of the rustc platform-support page.

## Integration Points
`ci/build-all-targets.sh` pipes its output into a shell `for target in ...` loop to run `cargo miri setup`.

## Risks
The script assumes table ordering: tier 1 is ignored, then tier 2 with host tools and tier 2 without host tools are selected. HTML structure changes can silently alter target coverage.

## Test/Build Signals
Running it on `platform-support.html` should print target triples, one per line. Empty output would break the sysroot build sweep.
