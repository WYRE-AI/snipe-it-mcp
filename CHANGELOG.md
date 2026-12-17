# Changelog

All notable changes to this project will be documented in this file. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Security

- Bump `@hono/node-server` from 1.19.x to 2.1.13 (npm override `^2.1.6`; transitive via `@modelcontextprotocol/node`) to clear GHSA-rmxm-3fg6-px4f (`serveStatic` double-decodes the request path) and the 2.1.6 fixes for GHSA-jpvv-r467-5p4w and GHSA-qv5m-9pm6-hqp3. Major bump: 2.x needs Node 20 or later, and the MCP HTTP transport API is unchanged. `@modelcontextprotocol/node` moves to ^2.1.2 (first release that accepts hono node-server 2.x) and `@modelcontextprotocol/server` to ^2.4.0 (its peer requirement).
- Bump vite to 8.4.3 (via lockfile refresh) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).

### Added
- Repo scaffold + Tier 1 (asset-read) tool schema draft, pending scope sign-off.
