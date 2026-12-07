---
title: Release policy
description: How Raph selects versions, publishes releases, and recovers from a failed release.
---

Raph releases from merged pull requests. The version is chosen by a release label on the pull request, and the release itself is published by the same pipeline that signs and attests the artifacts.

## Release labels

A pull request merged into `main` must have exactly one of these labels:

| Label | Next version |
| --- | --- |
| `release:major` | next major version |
| `release:minor` | next minor version |
| `release:patch` | next patch version |

The next `vMAJOR.MINOR.PATCH` is computed from every existing stable version tag. A merged pull request with no release label, or with more than one, fails the release workflow instead of guessing. Closed pull requests that were not merged do nothing.

## What a release does

1. The tag workflow reads the merged pull request's label.
2. It tags the commit that actually landed on `main`.
3. It runs the release workflow, which validates the tag, runs the Go tests, and publishes through GoReleaser.

Releases are serialized, so two pull requests merging at the same time queue instead of producing the same version. Retries reuse a tag that already points at the merge commit.

The release workflow keeps Raph's release integrity: minisign-signed checksums, GitHub artifact attestations, immutable releases, GoReleaser archives for macOS, Linux and Windows, and the Homebrew cask update in `tesh254/homebrew-raph`.

## Direct pushes and manual releases

Direct pushes to `main` do not release. A maintainer can start one manually with an explicit bump:

```sh
gh workflow run version-tag.yml -f bump=patch
```

A manual tag push still triggers the release workflow directly:

```sh
git tag v0.1.0
git push origin v0.1.0
```

## Recovery

| Situation | Action |
| --- | --- |
| Tag created, release failed | Re-run the release workflow for that tag: `gh workflow run release.yml -f tag=vX.Y.Z` |
| Merged pull request missed its label | Run the tag workflow manually with the intended bump: `gh workflow run version-tag.yml -f bump=patch`. It tags the current `main` HEAD, including any later unreleased merges |
| Merge already included in a newer release | Nothing to do; the workflow skips it as already released |
| Broken or partial release | Immutable releases cannot be modified. Delete the release and tag only if the release is not immutable, then re-run; otherwise ship a patch release |

A manual dispatch of the tag workflow with `dry_run` prints the computed version without tagging or releasing anything.
