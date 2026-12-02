# 12. Releasing

[Chapter 11](11-continuous-integration.md) was about checking every commit.
This one is about the rarer event of handing a version to other people: a
binary they can download, an image they can run, a package they can install.

## What you will learn

- What a release is, and what a version number promises.
- How a merged pull request becomes a git tag, and the tag three published things.
- How Go modules are released (it is less than you expect).
- How to build a container image for two CPU architectures without emulation.
- How a workflow gets permission to publish, and how to give it as little as possible.
- How to rehearse a release without publishing anything.

## The feature

Merging a *release pull request* (described [below](#making-a-release))
makes [`.github/workflows/tag.yml`](../../.github/workflows/tag.yml) tag
the merge commit, for example `v0.1.0`. The tag starts
[`.github/workflows/release.yml`](../../.github/workflows/release.yml),
which runs all of CI and then publishes:

| What | Where | How people get it |
|---|---|---|
| Server binaries for six platforms | A GitHub release | Download an archive from the repository's Releases page |
| Container image for amd64 and arm64 | Docker Hub and GitHub's container registry | `docker pull` from either |
| JavaScript client | npm | `npm install candlebase-client` |
| Go module | Nowhere: the tag is the release | `go install github.com/bshadmehr98/candlebase/cmd/candlebase@latest` |

All four carry the same version number, taken from the tag.

## Where the code is

- [`.github/workflows/release.yml`](../../.github/workflows/release.yml): the workflow.
- [`.github/workflows/tag.yml`](../../.github/workflows/tag.yml): tags a merged release pull request.
- [`CHANGELOG.md`](../../CHANGELOG.md) and [`scripts/changelog.sh`](../../scripts/changelog.sh): the release notes, and the script that reads them.
- [`design/versioning.md`](../../design/versioning.md): the rules for choosing the version.
- [`scripts/build-release.sh`](../../scripts/build-release.sh): builds the binary archives.
- [`Dockerfile`](../../Dockerfile): the image, built for two architectures.
- [`sdk/js/package.json`](../../sdk/js/package.json): what npm publishes.
- [`LICENSE`](../../LICENSE): the terms everything is published under.

## Version numbers

The project uses *semantic versioning*: `MAJOR.MINOR.PATCH`.
[`design/versioning.md`](../../design/versioning.md) holds the full rules
and lists exactly what the number makes promises about.

- **PATCH** (0.1.0 to 0.1.1): fixes only. Safe to take without reading anything.
- **MINOR** (0.1.1 to 0.2.0): new features; existing code keeps working.
- **MAJOR** (1.4.0 to 2.0.0): something existing code relied on has changed.

Two special cases:

- While the major version is 0, the levels shift down by one: a breaking
  change bumps the minor (0.4.2 to 0.5.0), everything else the patch. That
  is the honest label for a young project, and still tells users which
  releases are safe to take.
- A suffix marks a *prerelease*: `0.2.0-rc.1` comes before `0.2.0`. The
  workflow publishes prereleases, but does not make them the default: the
  image tag `latest` and the npm tag `latest` stay on the last full release.

The tag is the only place the version is written. The workflow passes it to
the Go build with `-ldflags "-X main.version=..."`
([chapter 10](10-production.md#building-the-binary)), to the image build
as an argument, and into `package.json` just before publishing:

```yaml
      - name: Set the package version from the tag
        run: npm version "${{ needs.version.outputs.version }}" --no-git-tag-version --allow-same-version
```

A version kept in three files will one day disagree with itself.

## Releasing a Go module

Go has no package registry to upload to. A module's versions are the git
tags of its repository. When someone runs

```sh
go install github.com/bshadmehr98/candlebase/cmd/candlebase@latest
```

the `go` command asks a proxy, `proxy.golang.org`, which fetches the
repository, finds the highest version tag, and serves that source. The
proxy keeps its copy forever, and a public checksum database records its
hash.

Two consequences:

- The module path in [`go.mod`](../../go.mod) must be where the repository
  really lives. That is why it is `github.com/bshadmehr98/candlebase` and not
  just `candlebase`.
- **A published tag cannot be changed.** If you move `v0.1.0` to a
  different commit, people get either the old code from the proxy or a
  checksum error. A mistake in a release is fixed by releasing `v0.1.1`.

## The workflow

```
            ┌─ binaries ── GitHub release
version ─┐  │
         ├──┼─ image ───── Docker Hub, ghcr.io
verify ──┘  │
            └─ npm ─────── npmjs.com
```

`version` turns the tag into a version number, checks its form, and
checks that `CHANGELOG.md` has a section for it.
`verify` runs every CI job:

```yaml
  verify:
    name: CI
    uses: ./.github/workflows/ci.yml
```

`uses` on a job calls another workflow as if it were a function. `ci.yml`
allows this with `workflow_call` in its `on` section. The three publishing
jobs say `needs: [version, verify]`, so nothing is published from a commit
that fails a test.

The publishing jobs are independent of each other. If one fails (say, npm
is unreachable), the other two still complete, and the failed job can be
re-run on its own from the run's page.

### Binaries

`make release-build` runs
[`scripts/build-release.sh`](../../scripts/build-release.sh), which loops
over six platforms and for each one compiles the server, puts it in an
archive with the licence and README, and finally writes `checksums.txt`.
Someone who downloads an archive can check it:

```sh
sha256sum -c checksums.txt --ignore-missing
```

`gh release create` then creates the release and attaches the files. Its
notes are the version's section of [`CHANGELOG.md`](../../CHANGELOG.md),
which `scripts/changelog.sh notes 0.1.0` prints. A prerelease without a
section gets notes generated from the pull requests since the previous tag.

### The container image

The image is pushed under two names, one on Docker Hub (where people look
first) and `ghcr.io/bshadmehr98/candlebase` (next to the code, with no
download limits).

It is built for `linux/amd64` and `linux/arm64`, so the same name
works on an ordinary server, a Raspberry Pi and an Apple-silicon laptop.

The slow way to build for another architecture is to emulate its CPU. The
[`Dockerfile`](../../Dockerfile) avoids that:

```dockerfile
FROM --platform=$BUILDPLATFORM golang:1.27 AS build
```

```dockerfile
ARG TARGETOS TARGETARCH
```

```dockerfile
RUN CGO_ENABLED=0 GOOS=${TARGETOS} GOARCH=${TARGETARCH} go build -trimpath -ldflags "-s -w -X main.version=${VERSION}" -o /candlebase ./cmd/candlebase
```

The build stage always runs on the machine's own architecture
(`BUILDPLATFORM`) and asks the Go compiler to produce a binary for the
target. The final stage only copies files, which needs no CPU of any kind.
This works because the server is pure Go with `CGO_ENABLED=0`: one more
reason a SQLite driver written in Go was chosen
([chapter 6](06-sql-and-encoding.md)).

### The npm package

The job installs dependencies with `npm ci` (exactly what
`package-lock.json` says, unlike `npm install`), compiles the TypeScript,
runs the same package check as CI, and publishes.

npm records which repository, commit and workflow
built the package (its *provenance*), and shows that on the package's page. It is evidence
that the published files came from this source and not from someone's
laptop.

## Permission to publish

A workflow that can publish is a target: whoever can change what it runs
can ship code to your users. The workflow is built to limit that.

```yaml
permissions:
  contents: read
```

is the default for every job, and each publishing job adds one thing:

| Job | Extra permission | Why |
|---|---|---|
| tag (in tag.yml) | `contents: write`, `actions: write` | to create the tag and start this workflow |
| binaries | `contents: write` | to create the release |
| image | `packages: write` | to push to the registry |
| npm | `id-token: write` | to prove to npm which workflow is publishing |

The GitHub release and the image are published with the token GitHub
creates for each run, which expires when the run ends. Nothing has to be
stored.

npm needs nothing stored either. The package's settings on npmjs.com name
a *trusted publisher*: this repository and `release.yml`. The job asks
GitHub for a short-lived identity token (that is what `id-token: write`
allows), and npm accepts it in place of a password. The package page can
then refuse every other way of publishing, including tokens stolen from a
laptop. A trusted publisher can only be added to a package that exists, so
the very first version was published by hand, with two-factor
authentication; the job skips a version that is already on npm:

```yaml
          if npm view "candlebase-client@$VERSION" version >/dev/null 2>&1; then
```

Docker Hub is a different story: it needs a Docker Hub access token in the secret
`DOCKERHUB_TOKEN`, and the account name in the repository *variable*
`DOCKERHUB_USERNAME` (a variable, because the name is public anyway and
appears in the image's name). Without the variable, the image goes to
GitHub's registry only.

Secrets are not passed to workflows started from a fork's pull request,
and GitHub masks them in logs. If one publishing job fails, the others still
publish normally.

A tag created with a run's own token does not start other workflows:
GitHub's guard against one workflow endlessly triggering another. So
`tag.yml` starts the release by name, which that guard allows:

```yaml
          gh workflow run release.yml --ref "$TAG"
```

## Rehearsing

Because a release cannot be taken back, the workflow can be run without
releasing. Start it by hand on a branch from the Actions tab, or with:

```sh
gh workflow run release.yml
```

Started this way the version is `0.0.0-rehearsal`, every artefact is
built, and every step that publishes is skipped:

```yaml
        if: needs.version.outputs.publish == 'true'
```

The archives can be downloaded from the run's page to try.

## Making a release

Nobody pushes a tag by hand. A release is a pull request:

1. Every pull request that changes what users get adds an entry to
   [`CHANGELOG.md`](../../CHANGELOG.md) under `## [Unreleased]`
   ([`changelog.yml`](../../.github/workflows/changelog.yml) checks this).
2. When it is time to release, choose the version by the rules above. The
   headings under `[Unreleased]` mostly decide it: anything Removed or
   **Breaking** is the biggest bump, Fixed alone the smallest.
3. Open a *release pull request* titled `Release v0.1.0`, whose only
   change renames `## [Unreleased]` to `## [0.1.0] - 2026-12-02` and starts
   a new, empty `[Unreleased]` above it. The review is the last look at the
   version number and the notes before they are public.
4. Merge it. `tag.yml` sees the merged `Release v0.1.0`, checks that the
   changelog's newest version is 0.1.0 and has no tag yet, tags the merge
   commit and starts the release. Any other commit to `main` releases
   nothing. Watch it with `gh run watch`.
5. Check the results: the Releases page, `docker pull`, `npm view candlebase-client`.

The first time, a few things need doing by hand: the `DOCKERHUB_TOKEN`
secret and the `DOCKERHUB_USERNAME` variable; publishing the first version
of `candlebase-client` from a laptop and then adding the trusted publisher
on npmjs.com; and, after the first image is pushed, setting the package's
visibility to public on GitHub (new packages there start private).

## What a release does not do

- **Sign the binaries.** There are checksums, which detect a corrupted
  download, but nothing that proves who built the archives. macOS and
  Windows will warn about unsigned programs.
- **Publish to Homebrew** or any Linux distribution.
- **Deploy anything.** Nothing running anywhere is updated by a release.

## Try it

Build the release archives locally and run one:

```sh
make release-build VERSION=v0.0.0-test
ls release/
tar -xzf release/candlebase_0.0.0-test_linux_amd64.tar.gz -C /tmp
/tmp/candlebase_0.0.0-test_linux_amd64/candlebase version
```

Use the archive for your own system in the last two commands. The output
is `0.0.0-test`: the version went from the command line, through the
script, into the binary.

Build the image for both architectures (needs Docker with buildx):

```sh
docker buildx build --platform linux/amd64,linux/arm64 --build-arg VERSION=test .
```

See what npm would publish:

```sh
make sdk-pack
cd sdk/js && npm pack --dry-run
```

## Exercise: say which commit a binary was built from

`candlebase version` prints the version. For a bug report it would help to
also know the exact commit.

- Add a second variable next to `version` in
  [`cmd/candlebase/main.go`](../../cmd/candlebase/main.go), named `commit`,
  with the default `"unknown"`.
- Print it from the `version` command, for example `0.1.0 (3f2a91c)`.
- Set it with a second `-X` flag in the [`Makefile`](../../Makefile),
  [`scripts/build-release.sh`](../../scripts/build-release.sh) and the
  [`Dockerfile`](../../Dockerfile). `git rev-parse --short HEAD` prints
  the commit. The Docker build has no `.git` directory (look at
  [`.dockerignore`](../../.dockerignore)), so there it has to arrive as a
  build argument.
- Update the test of the `version` command in
  [`cmd/candlebase/main_test.go`](../../cmd/candlebase/main_test.go).

**How to know it works.** `make build && ./bin/candlebase version` prints
your current commit; `make check` and `make docker-smoke` pass; a binary
built with plain `go build ./cmd/candlebase` prints `dev (unknown)`.

**Stretch.** Go already embeds the commit in every binary built from a git
checkout. Read it with `debug.ReadBuildInfo()` from `runtime/debug`
(look for the setting named `vcs.revision`) and drop the `-X` flag for it.
Find out in which of the three builds that does not work, and why.

## Further reading

- [Semantic Versioning](https://semver.org)
- [Publishing a Go module](https://go.dev/doc/modules/publishing) and [Module version numbering](https://go.dev/doc/modules/version-numbers)
- [Reusing workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows)
- [Controlling permissions for GITHUB_TOKEN](https://docs.github.com/en/actions/security-guides/automatic-token-authentication)
- [Docker: multi-platform builds](https://docs.docker.com/build/building/multi-platform/)
- [npm: generating provenance statements](https://docs.npmjs.com/generating-provenance-statements)

You have now read every part of the server, the checks that guard it and
the way it reaches its users. The architecture track looks at the same
code from above: why it is divided the way it is.

Next: [Architecture: the hexagon](../architecture/01-hexagonal.md)
