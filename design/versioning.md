# Versioning and releases

This document says what a version number promises, how the next one is
chosen, and how a release reaches users. Part 1 is the same in every
project of this family; part 2 is this project's own.

## Part 1: the rules

### Semantic versioning

Versions follow [Semantic Versioning 2.0](https://semver.org):
`MAJOR.MINOR.PATCH`, for example `1.4.2`. The number is a promise about the
**public surface**, the things users rely on. Part 2 lists them for this
project. Anything not on that list can change in any release.

| Bump | When | Examples |
|---|---|---|
| **Major** (1.4.2 → 2.0.0) | Something on the public surface is removed, renamed or behaves differently, so a user may have to change their code, config, data or commands | an endpoint or flag removed, a default changed, a response field renamed, a file format the new version cannot read without help |
| **Minor** (1.4.2 → 1.5.0) | Something new is added and everything existing keeps working; or something is deprecated; or a minimum requirement goes up | a new endpoint, flag, option or function; a deprecation warning; Go, Node or Python minimum raised; a data migration that old versions cannot undo |
| **Patch** (1.4.2 → 1.4.3) | Nothing is added or changed on purpose: the code is brought back in line with its documentation | a bug fix, a security fix, a speed-up, a dependency update, a clearer error message |

When in doubt between two levels, take the higher one.

A few cases decided once, so they are not argued again:

- **A bug fix that changes documented behaviour** is a fix if the
  documentation was what we meant, and a breaking change if the bug was what
  we documented. Fixing behaviour to match the docs is a patch.
- **A security fix** is a patch even if it refuses something that used to
  work, when that something was the vulnerability. The changelog says so in
  bold.
- **Documentation only** needs no release: the documentation site publishes
  `main` as the `dev` version.
- **Tests, refactoring, CI and tooling** need no release on their own.

### Before 1.0

All projects start at `0.1.0`. While the major version is `0`, the levels
shift down by one (as Cargo and many others do):

- a breaking change bumps the **minor**: `0.4.2` → `0.5.0`;
- everything else, new features included, bumps the **patch**: `0.4.2` → `0.4.3`.

So `0.4.x` releases are always safe to take, and a new `0.y` means "read
the changelog first".

A project goes to `1.0.0` when its public surface is written down in part 2
and we are willing to keep it working for a while. That is a decision, not
a milestone in features.

### Deprecation

Nothing on the public surface disappears without warning. It is first
deprecated in a minor release (a patch before 1.0): it keeps working, the
documentation marks it, and using it logs or prints a warning naming its
replacement. It is removed no earlier than the next major (the next minor
before 1.0), and the changelog entry for the removal says what to use
instead.

### Prereleases

A version may carry a suffix: `2.0.0-rc.1` comes before `2.0.0`. Only
`-alpha.N`, `-beta.N` and `-rc.N` are used, because Python packages can
express exactly those (`2.0.0rc1`; `scripts/changelog.sh pep440` converts).
Prereleases are published but never become the default (`latest` on npm and
the image registries; pip skips them unless asked). Every major release
after 1.0 goes out as at least one release candidate first.

### The changelog decides

`CHANGELOG.md` follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Every pull request that changes what users get adds an entry under
`## [Unreleased]`, in one of six sections. CI checks this; a change nobody
can notice gets the `no-changelog` label instead.

| Section | Meaning | Bump (from 1.0) | Bump (before 1.0) |
|---|---|---|---|
| Removed | something on the public surface is gone | major | minor |
| Changed | existing behaviour differs; mark breaking entries **Breaking:** | major if any entry is breaking, otherwise minor | minor if breaking, otherwise patch |
| Added | something new | minor | patch |
| Deprecated | still works, will go | minor | patch |
| Fixed | behaviour brought back to what is documented | patch | patch |
| Security | a vulnerability closed | patch | patch |

The next version is the highest bump any entry asks for. Entries are
written for users: what they can now do or must now change, not which file
moved.

### How a release happens

The tag is the release, and nobody pushes it by hand:

1. **Choose.** The `/release` skill compares `main` with the latest tag:
   the `[Unreleased]` entries, the changes to the public surface it can see
   in the code, the commits. It proposes a version and the reasons for it,
   and flags anything that disagrees (say, only "Fixed" entries but a
   removed flag).
2. **Release pull request.** After the maintainer agrees, it opens a pull
   request that only renames `## [Unreleased]` to `## [X.Y.Z] - <date>`,
   starts a new empty `[Unreleased]`, updates the comparison links, and
   bumps the version in any file that holds one. Its title is
   `Release vX.Y.Z`. The maintainer reviews it and merges it. Closing it
   releases nothing.
3. **Tag.** On `main`, `.github/workflows/tag.yml` sees a merged
   `Release vX.Y.Z` commit, checks that the changelog's newest version is
   `X.Y.Z`, untagged and newer than every tag, and that every file holding
   the version agrees, then tags the merge commit `vX.Y.Z` and starts the
   release workflow. Any other commit to `main` releases nothing, even one
   that edits the changelog's version headings.
   Where a ruleset protects `v*` tags, the GitHub Actions app needs a
   bypass for creating them, or `tag.yml` is refused.
4. **Publish.** `.github/workflows/release.yml` runs all of CI on the tag,
   then publishes every artefact (part 2) and a GitHub release whose notes
   are that version's changelog section.
5. **Documentation.** The documentation site reads the tags: a new minor
   gets its own documentation version, a patch updates the docs of its
   minor.

A published version is never changed or reused. A broken release is fixed
by the next patch; a dangerous one is also yanked or deprecated on the
registries.

## Part 2: candlebase

### What is released

The server, the container image and the JavaScript client are released
together and always carry the same version, taken from the tag. No file in
the repository holds the version
([docs/go/12-releasing.md](../docs/go/12-releasing.md) explains why).

| Artefact | Where | How users get it |
|---|---|---|
| Server archives for six platforms | GitHub release | download from the Releases page |
| Container image, amd64 and arm64 | Docker Hub and `ghcr.io/bshadmehr98/candlebase` | `docker pull` |
| Go module | the tag itself | `go install github.com/bshadmehr98/candlebase/cmd/candlebase@vX.Y.Z` |
| JavaScript client | npm, `candlebase-client` | `npm install candlebase-client` |

A client works with a server of the same `MAJOR.MINOR` (the same
`0.MINOR` before 1.0), and with any newer server until the next major.

### The public surface

1. **The HTTP API** under `/v1`, as described in
   [docs/tour/09-http-api.md](../docs/tour/09-http-api.md): routes, methods,
   request and response bodies, status codes, error codes, and the realtime
   protocol of `/v1/listen`. Adding a route, an optional request field or a
   response field is minor; removing or renaming any of them, or changing a
   status or error code, is breaking.
2. **The security rules language**
   ([docs/tour/07-security-rules.md](../docs/tour/07-security-rules.md)): a
   rules file that is valid and means something in one version is valid
   and means the same in every later version of the same major. A new
   function or operator is minor. A rule that starts allowing what it used
   to deny is breaking, unless it was a documented bug.
3. **The command line**: the commands `serve`, `check-rules`, `backup` and
   `version`, their flags, the `CANDLEBASE_*` environment variables, their
   defaults, and the exit codes (`0` success, `1` failure).
4. **The data directory**: the SQLite database and the generated secrets in
   it. Every version opens the data directory of every earlier version of
   the same major and upgrades it by itself. A release that adds a schema
   migration is at least minor, because an older binary then refuses the
   upgraded file; its changelog entry says so.
5. **Tokens**: the access and refresh tokens the server issues stay valid
   across a minor or patch upgrade, and the claims accepted from your own
   HS256 tokens ([docs/tour/06-auth.md](../docs/tour/06-auth.md)) keep
   their meaning.
6. **The container image**: the entrypoint, the default command `serve`,
   port `8090`, the volume `/data` and `CANDLEBASE_DATA_DIR`.
7. **The JavaScript client** `candlebase-client`: everything its type
   declarations (`.d.ts`) export, and the behaviour its README documents.
   The supported Node versions are in its `package.json` `engines`.

Not on the public surface: every Go package under `internal/` (Go refuses
to import them from another module), log messages and their fields, the
HTML of any page the server serves, the examples, the tests, and the
chapters of `docs/` except where the list above points at them.

### Where to check a change

| Surface | Look at |
|---|---|
| HTTP API | `internal/adapters/httpapi/`, docs/tour/09-http-api.md |
| Rules language | `internal/rules/`, docs/tour/07-security-rules.md |
| Command line | `cmd/candlebase/` (`candlebase serve -h`) |
| Data directory | the `migrations` list in `internal/adapters/sqlite/db.go` |
| Container image | `Dockerfile` |
| JavaScript client | `sdk/js/src/`, the built `sdk/js/dist/*.d.ts` |
