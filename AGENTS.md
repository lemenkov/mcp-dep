<!--
SPDX-FileCopyrightText: 2026 Peter Lemenkov <lemenkov@gmail.com>
SPDX-License-Identifier: Apache-2.0
-->

# AGENTS.md

## Project

`mcp-dep` is a Model Context Protocol (MCP) server that exposes package
metadata from several language registries as a small set of **read-only**
tools. It is a thin, read-only client of each registry's public HTTP API,
using only the Python standard library (`urllib`) plus FastMCP.

## Layout

- `src/mcp_dep/__init__.py`
- `src/mcp_dep/server.py` — FastMCP server, tool definitions, `main()`
- `mcp-dep.service` — hardened systemd unit (single instance)
- `mcp-dep.sysconfig` — example EnvironmentFile shipped to `/etc/sysconfig/mcp-dep`

## Tools (all read-only)

`pypi_package`, `npm_package`, `crates_package`, `hex_package`,
`rubygems_package` — each takes a package name and returns the latest version,
recent versions, description, license and registry URL.

Every tool is annotated `readOnlyHint: True` / `openWorldHint: True`; the server
performs no write operations and needs no credentials (all registries are
queried anonymously).

## Dependencies

- `fastmcp >= 3.0.0` — packaged in Fedora as `python3-fastmcp`

The server runs on the system Python, no virtualenv. No other runtime
dependencies (HTTP is done with the standard library).

## Running

    mcp-dep

Configured via the environment (`HOST`, `PORT`); defaults to port 8000 on all
interfaces, HTTP (streamable-HTTP) transport. Under systemd it reads
`/etc/sysconfig/mcp-dep` (`HOST=127.0.0.1`, `PORT=8800`).

## Conventions

- Apache-2.0 licensed; REUSE-compliant (an SPDX header on every file).
- CI: `reuse.yml` (REUSE lint) and `lint.yml` (Ruff).
- Keep the tools read-only.

## Packaging

Packaged as the `mcp-dep` RPM; the spec lives in the separate `mcp-rpms` repo
(MIT-licensed, per Fedora dist-git convention). Modern declarative
`BuildSystem: pyproject`; the unit and the sysconfig file are shipped alongside
the Python module.
