# Releasing rangemap

Pushing a `v*` tag starts the [Release workflow](.github/workflows/release.yml).
The workflow runs [CI](.github/workflows/ci.yml) on the tagged commit, then
waits for a reviewer to approve deployment to the `release` environment.
**Approving the deployment starts publication to crates.io.**

## Prepare the release

Start from an up-to-date `main`. Substitute the new version for `1.10.0`
throughout these examples.

```sh
git switch main
git pull --ff-only origin main
git switch -c prepare_v1.10.0
```

1. Review the changes since the last tag. Update [CHANGELOG.md](CHANGELOG.md)
   and replace the `Unreleased` heading with the version and release date,
   for example `### v1.10.0 (2026-12-19)`.
2. Set the package version in `Cargo.toml` to `1.10.0`. Run `cargo check` to
   update `Cargo.lock`. Check the diff for unrelated dependency changes.
3. Commit the changes and push the branch.

```sh
git diff -- CHANGELOG.md Cargo.toml Cargo.lock
git commit -m "Update changelog for v1.10.0" -- CHANGELOG.md
git commit -m "Bump version to 1.10.0" -- Cargo.toml Cargo.lock
git push -u origin prepare_v1.10.0
```

Open a pull request against `main` and merge it once CI passes.
See [#131](https://github.com/jeffparsons/rangemap/pull/131) for an example.

## Tag the release

Find the preparation PR's merge commit on `main`. Tag that specific commit
so a later change to `main` cannot slip into the release.

```sh
git switch main
git pull --ff-only origin main
git log --oneline --first-parent -5
```

For v1.10.0 the merge commit was `2508ffd`. Substitute the new merge commit
and version below. Check that the manifest and changelog both match the
intended release before pushing the tag.

```sh
git show 2508ffd:Cargo.toml | head
git show 2508ffd:CHANGELOG.md | head
git tag v1.10.0 2508ffd
git push origin refs/tags/v1.10.0
```

## Approve and verify publication

1. Open the [Release workflow runs](https://github.com/jeffparsons/rangemap/actions/workflows/release.yml)
   and select the run for the new tag. Check the commit and wait for CI.
2. When the `publish` job is waiting, the required reviewer (currently
   `jeffparsons`) selects **Review deployments**, selects `release` and
   approves the deployment.
3. The job checks that the tag is `v` followed by the exact package version
   in `Cargo.toml`, then runs `cargo publish --locked` using crates.io trusted
   publishing. Verify that the job succeeds and the new version appears on
   [crates.io](https://crates.io/crates/rangemap/versions).

## If publishing fails

Check the failed step and whether crates.io already has the version before
retrying. For a transient failure before publication, rerun the failed jobs
on the original tag. If authentication fails, check that the trusted publisher
on crates.io matches the GitHub repository `jeffparsons/rangemap`, workflow
`release.yml` and environment `release`.
