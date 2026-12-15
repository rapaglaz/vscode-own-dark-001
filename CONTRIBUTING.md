# Contributing

Tools and tasks are managed with [mise](https://mise.jdx.dev). The versions are pinned in `mise.toml`, so that CI and your terminal use the same toolchain.

## Setup

```sh
mise install
mise run install
```

## Tasks

| Task                         | Description                            |
| ---------------------------- | -------------------------------------- |
| `mise run check`             | Check formatting and build the package |
| `mise run pack`              | Build the `.vsix` package              |
| `mise run format:check`      | Check formatting with Prettier         |
| `mise run format:write`      | Format files with Prettier             |
| `mise run changelog:preview` | Print the notes of the next release    |

`mise tasks ls` lists all tasks.

The CI workflow runs `mise run check` for every pull request and every push to `main`. Its job `Checks pass` reports the result.

A pre-push hook runs `mise run check` when a push updates `main`, because a direct push bypasses the pull request. Pushes of other branches and tags skip it.

## Commits

git-cliff builds the changelog from the commit types. `feat`, `fix`, `perf` and `docs` are visible and raise the version. All other types, for example `style` and `refactor`, are hidden and do not raise it. Use `feat` or `fix` for every color change that users can see.

## Release

The merge of a release pull request publishes the extension. `mise run release:prepare` creates this pull request. It requires a clean working tree on `main` at the same commit as `origin/main`.

Requirements:

- A GPG key for signed commits and tags (`git commit -S`, `git tag -s`).
- The GitHub CLI with a login (`gh auth login`).

```sh
mise run release:prepare   # on main: release branch, version, CHANGELOG.md, pull request
```

git-cliff computes the next version from the commits. To set the version by hand, pass it as an argument:

```sh
mise run release:prepare v0.4.0
```

After the merge, the Release workflow runs the checks, creates the tag and the GitHub Release and publishes to the Marketplace. The release commit `chore(release): vX.Y.Z` must be the last commit of the push to `main`, and its version must match `package.json`.

### Manual release

If the merge did not create the tag, for example because the workflow did not start, push a signed tag by hand. It starts the same workflow. The release commit must still be the last commit on `main`:

```sh
git switch main && git pull --ff-only
mise run release:tag
```

The task stops if the tag exists already.

### Failed and broken releases

If the workflow fails, re-run its failed job. You can also start the workflow by hand with the existing tag, for example after a fix of the workflow itself.

Releases are immutable: GitHub locks the tag and the `.vsix` file, and a version tag cannot be used again. Fix a broken release with a new version. Only a manual tag has a GPG signature. For every release, GitHub signs an attestation for the tag, the commit and the `.vsix` file:

```sh
gh release verify v1.2.3
gh release verify-asset v1.2.3 own-dark-001-1.2.3.vsix
```
