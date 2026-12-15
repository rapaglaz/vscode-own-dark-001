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

A pre-push hook runs `mise run check` when a push updates `main`, because a direct push bypasses the pull request. Pushes of other branches and tags skip it.

## Commits

git-cliff builds the changelog from the commit types. `feat`, `fix`, `perf` and `docs` are visible and raise the version. All other types, for example `style` and `refactor`, are hidden and do not raise it. Use `feat` or `fix` for every color change that users can see.

## Release

A release has two steps: a pull request with the version and the changelog, and a signed tag that publishes the extension. The merge of the pull request does not publish anything. Both steps require a clean working tree on `main` at the same commit as `origin/main`.

Requirements:

- A GPG key for signed commits and tags (`git commit -S`, `git tag -s`).
- The GitHub CLI with a login (`gh auth login`).

```sh
mise run release:prepare   # on main: release branch, version, CHANGELOG.md, pull request
# merge the pull request, then:
git switch main && git pull --ff-only
mise run release:tag       # signed tag; the Release workflow packages and publishes
```

git-cliff computes the next version from the commits. To set the version by hand, pass it as an argument:

```sh
mise run release:prepare v0.4.0
```

The tag starts the Release workflow, which runs the checks, creates the GitHub Release and publishes to the Marketplace. The release commit `chore(release): vX.Y.Z` must be the last commit on `main` when you run `release:tag`, and its version must match `package.json`.

If the workflow fails, re-run its failed job. You can also start the workflow by hand with the existing tag, for example after a fix of the workflow itself.

Releases are immutable: GitHub locks the tag and the `.vsix` file, and a version tag cannot be used again. Fix a broken release with a new version. In addition to the GPG signature of the tag, GitHub signs an attestation for the tag, the commit and the `.vsix` file:

```sh
gh release verify v1.2.3
gh release verify-asset v1.2.3 own-dark-001-1.2.3.vsix
```
