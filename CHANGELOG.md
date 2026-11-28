# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.5.0] - 2026-11-28

Adapted to the current runtime and MCP SDK, with the fixes that adaptation
exposed. No configuration syntax changed.

### Changed

- Target DSH 0.2.2-rc.1 and later 0.2.x: `engines.dsh` is now
  `>=0.2.2-rc.1 <0.4.0`.
- `@modelcontextprotocol/client` 2.0.0 → 2.4.0, matching the current reference
  server.
- The `/lazy-mcp/state` route is acquired with `ctx.inject(['webServer'])`
  instead of a one-shot `ctx.get('webServer')` at activation. A carrier that
  activates after the gateway, or is replaced underneath it, now still serves
  the panel; profiles without a carrier keep working because only the child
  fiber is gated.
- The MCP `clientInfo.version` reported to servers is read from this package's
  manifest instead of the hard-coded `0.2.0` that never matched a release.

### Fixed

- `overrides: { <name>: { disabled: true } }` now removes the server. The
  README promised that an override could switch an imported server off, but the
  merge kept the entry enabled.
- The panel/chip poller no longer re-arms itself when its last consumer unmounts
  while a request is in flight, which left a timer polling a page that no longer
  displayed anything.
- Tool results and resource bodies now carry a total character cap in addition
  to the per-block cap, so a server answering with many blocks cannot spend the
  context window in one call.
- A `mcp_call` that fails inside the transport (the `may_have_run` class) now
  records `lastError`, so the status panel reports the failed attempt instead of
  a reassuring dormant row. A tool-level error answer leaves the healthy
  connection alone and does not mark the server failed; the next successful
  connect clears the field.
- `isMethodNotFound` no longer classifies every "not supported" message as a
  missing method, which could turn a real resource-read failure into "this
  server does not expose resources".
- The metadata cache byte limit is now measured in bytes (`Buffer.byteLength`)
  rather than UTF-16 code units.

### Verification

- `verify.mjs` reads the reference fixture's actual tool and resource counts at
  run time instead of pinning 13 tools / 7 resources / 2 templates, so a fixture
  release no longer looks like a plugin defect.
- A failed connect now reports one counted failure and still prints the summary
  instead of aborting with an uncaught rejection.
- New checks cover the disabled override and the failed-attempt reporting.

## [0.4.1] - 2026-11-12

Compatibility declaration and an install instruction that names a version. No
runtime code changed.

### Added

- `engines.dsh` (`>=0.1.6 <0.4.0`) in `package.json`. DSH compares it with the
  running version before importing plugin code and warns, instead of loading
  silently, when a plugin was built for another runtime; runtimes that predate
  the check ignore the field. Verified against DSH 0.2.2-rc.2, where the
  declared range matches and no warning is produced.

### Changed

- Install instructions now use the versioned release asset
  (`.../releases/download/v0.4.1/dsh-lazy-mcp-0.4.1.tgz`) instead of the mutable
  `releases/latest/download/dsh-lazy-mcp.tgz` alias, which profiles record
  verbatim and therefore cannot distinguish one version from another.

## [0.4.0] - 2026-10-19

First public release.

### Added

- Lazy MCP gateway for DeepSeek Harness: MCP servers are connected on first use
  instead of at startup, and disconnected again after an idle window.
- Four lifecycle modes (`lazy`, `lazy-keep-alive`, `eager`, `keep-alive`) per
  server.
- Five model-facing tools: `mcp_servers`, `mcp_tools`, `mcp_call`,
  `mcp_resources`, `mcp_read_resource`.
- Tool and resource metadata cache, with optional invalidation on config change.
- Configuration import from existing setups (`configPaths`, inline `mcpServers`,
  and compatible Pi fields), plus per-server and per-tool overrides.
- Child-process environment scrubbing: `*KEY*` / `*TOKEN*` / `*SECRET*` /
  `*PASSWORD*` and `DSH_*` variables are stripped; secrets belong in a server's
  `env` / `headers` and are never cached or logged.
- Delivery-class reporting for failures (`not_sent`, `server_error`,
  `may_have_run`) so a failed call can be retried or not, deliberately.
- Status sidebar panel and an in-conversation chip, backed by the
  `/lazy-mcp/state` route (GET snapshot, POST idle timeout, DELETE default).
- `verify.mjs` self-check harness (76 checks) that drives the real plugin
  `apply()` with a stub Cordis context and a live MCP reference server.

### Changed

- Renamed the package from `@local/dsh-lazy-mcp` to `dsh-lazy-mcp` for public
  distribution. The module id, Loader row name, and naming manifest were updated
  in lockstep.
- The shipped default configuration now declares `servers: []` instead of
  carrying the author's local MCP servers. Add your own servers in the plugin
  configuration (see the README examples).

[0.5.0]: https://github.com/zhe97396-tech/dsh-lazy-mcp/releases/tag/v0.5.0
[0.4.1]: https://github.com/zhe97396-tech/dsh-lazy-mcp/releases/tag/v0.4.1
[0.4.0]: https://github.com/zhe97396-tech/dsh-lazy-mcp/releases/tag/v0.4.0
