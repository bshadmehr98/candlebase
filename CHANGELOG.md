# Changelog

All notable changes to candlebase are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
the rules in [design/versioning.md](design/versioning.md).

The server, the container image and the JavaScript client `candlebase-client`
are released together and always carry the same version.

## [Unreleased]

## [0.1.0] - 2026-12-02

### Added

- First public release. The server stores schemaless JSON documents in
  collections and subcollections, answers queries with filters, ordering,
  limits and cursors (every field indexed automatically), and streams
  document and query changes to listeners over Server-Sent Events.
- Security rules: a small declarative language, checked on the server for
  every read and write; `candlebase check-rules` validates a rules file.
- Atomic writes: batches, preconditions, server-side transforms
  (`increment`, `serverTimestamp`, `arrayUnion`, ...) and optimistic
  transactions.
- Accounts: email and password sign-up with access and refresh tokens, or
  your own HS256 tokens; an admin key that bypasses the rules; rate limiting
  of sign-in attempts.
- Operations: `candlebase serve` configured by flags or `CANDLEBASE_*`
  environment variables, `candlebase backup`, TLS, JSON logs, one SQLite
  file whose schema upgrades itself.
- The JavaScript and TypeScript client `candlebase-client`, with automatic
  reconnection and optimistic local writes.
- Published as archives for six platforms, a container image for amd64 and
  arm64 on Docker Hub and GitHub's registry, a Go module and an npm package.

[Unreleased]: https://github.com/bshadmehr98/candlebase/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/bshadmehr98/candlebase/releases/tag/v0.1.0
