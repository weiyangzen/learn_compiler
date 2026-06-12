# Research: sources/ninja/src/browse.py

## Purpose

`browse.py` is the Python web server used by `ninja -t browse`. It serves a simple HTML interface for navigating Ninja dependency graph nodes by querying the Ninja executable for target information.

## Important APIs/Data Structures

- `Node = namedtuple('Node', ['inputs', 'rule', 'target', 'outputs'])` stores parsed query results.
- `parse()` converts `ninja -t query` text into a `Node`.
- `generate_html()` renders node inputs and dependent outputs as links.
- `ninja_dump()` invokes `args.ninja_command -f args.f -t query <target>`.
- `RequestHandler` handles redirects, target lookup, error rendering, and suppresses request logging.
- `HTTPServer` combines `ThreadingMixIn` with `http.server.HTTPServer`.

## Control Flow

Argument parsing selects host, port, browser behavior, Ninja command, manifest path, and initial target. The server starts, optionally opens a browser, and serves forever. A request to `/` redirects to the initial target query. Requests beginning with `?` are decoded into target names, passed to `ninja_dump()`, parsed on success, and rendered as HTML. Failed query commands are displayed as escaped error text.

## Dependencies

The script supports Python 3 and fallback imports for older Python names. It uses `argparse`, `os`, `socket`, `subprocess`, `sys`, `webbrowser`, HTML escaping, URL quoting/unquoting, and standard HTTP/socket server modules.

## Integration Points

`browse.cc` embeds this script into the Ninja binary and feeds it to Python stdin. The script relies on the stable output format of `ninja -t query` and links users between targets through URL query strings.

## Risks

Parsing is line-oriented and tightly coupled to `-t query` formatting. The server has no authentication and is intended for local use; binding to a non-local hostname exposes graph queries. Very large graphs can produce large HTML pages. The view is node-oriented and intentionally cannot show every edge detail in one page.

## Test/Build Signals

Run through `./ninja -t browse --no-browser -p 8000 <target>` and request `http://localhost:8000/?<target>`. Expected signals are a 200 response with escaped target data, working links for inputs/outputs, and clear Ninja error text for unknown targets.
