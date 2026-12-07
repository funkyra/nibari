# Agent Instructions

## Project

`nibari` is a minimalist bar (panel) for the **niri WM** Wayland window manager,
inspired by awesomewm. The project is written in Rust.

- Project version: `1.2.2`.
- Rust edition: `2024`.
- Minimum Rust version (`rust-version`): `1.97.0`.

## Performance Is the Highest Priority

Performance is the most important criterion when choosing an implementation.
Minimize CPU and memory usage, event handling latency, and rendering latency.
Avoid unnecessary allocations, copying, cloning, repeated computations,
redundant redraws, and idle wakeups. Do not block the event loop.
Validate substantial optimizations with measurements and preserve correctness.

## Coding Style

Prefer a functional style where it does not compromise performance or readability:
small pure functions, immutable data, composition, and iterator transformations.
Separate computations from I/O and other side effects. Do not introduce
unnecessary copying, intermediate collections, or abstractions solely to follow
a functional style.

Separate methods, struct definitions, and `impl` blocks with a blank line,
including between methods within the same `impl` block.

## Main Libraries and Versions

All direct dependencies from `Cargo.toml` are listed below. Resolved package
versions have been checked against `Cargo.lock`; these are the project's versions,
not a list of the latest releases. Update this table when dependencies change.

| Library | Version in `Cargo.toml` | Version in `Cargo.lock` |
| --- | --- | --- |
| `anyhow` | `1.0.104` | `1.0.104` |
| `calloop` | `0.14.4` | `0.14.4` |
| `calloop-wayland-source` | `0.4.1` | `0.4.1` |
| `chrono` | `0.4.45` | `0.4.45` |
| `cosmic-text` | `0.19.0` | `0.19.0` |
| `freedesktop-icons` | `0.4.0` | `0.4.0` |
| `libc` | `0.2.189` | `0.2.189` |
| `log` | `0.4.34` | `0.4.34` |
| `niri-ipc` | `26.4.0` | `26.4.0` |
| `resvg` | `0.48.1` | `0.48.1` |
| `serde` | `1.0.229` | `1.0.229` |
| `serde_json` | `1.0.151` | `1.0.151` |
| `smithay-client-toolkit` | `0.21.1` | `0.21.1` |
| `system-tray` | `0.8.9` | `0.8.9` |
| `tiny-skia` | `0.12.0` | `0.12.0` |
| `tokio` | `1.53.1` | `1.53.1` |
| `toml` | `1.1.5` | `1.1.5+spec-1.1.0` |
| `wayland-client` | `0.31.15` | `0.31.15` |
| `wl-clipboard-rs` | `0.9.3` | `0.9.3` |
| `wl-clipboard-watch` | `0.1.0` | `0.1.0` |
| `zbus` | `5.19.0` | `5.19.0` |

## Testing

Delegate all test runs to a sub-agent using model `gpt-6-luna` with
`reasoning_effort="low"` (Luna low).
The main model must review the test commands, output, and exit codes reported by
the sub-agent and verify the results before drawing conclusions or claiming that
tests passed.

## Git Restrictions

- **Do not create commits**, including amending existing commits.
- **Do not create branches**, including through checkout, switch, or worktree.
- These restrictions apply to all agents, including Codex and the current assistant.
- Leave changes in the working tree for the user to review.

<!-- codebase-memory-mcp:start -->
## Code Discovery (codebase-memory-mcp)

This project uses the codebase-memory-mcp knowledge graph. Always prefer MCP
tools over grep/glob searches or direct file reads for code discovery.
If the project has not been indexed yet, run `index_repository` first.

Priority order:

1. `search_graph` — find functions, classes, routes, and variables.
2. `trace_path` — trace callers and callees.
3. `get_code_snippet` — read a specific function or class.
4. `query_graph` — run complex Cypher queries.
5. `get_architecture` — get a project architecture overview.

Also use `search_code` for text searches within code.
Fall back to `rg`/glob when searching for string literals, error messages,
configuration values, non-code files (documentation, configuration, shell scripts),
or when MCP tools return insufficient information.
<!-- codebase-memory-mcp:end -->
