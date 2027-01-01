# Development guide

## Set up

You need [Paco 0.1.0-rc.1](https://github.com/pacolang/paco/releases).

```sh
paco get
paco run -- Ada
```

## Checks

| Command | What it does |
| --- | --- |
| `paco test` | Tests |
| `paco fmt --write FILE` | Format a file. CI formats all of them and fails on a difference |
| `paco explain CODE` | Cause and fix of a diagnostic |

Before opening a pull request, run them all:

```sh
paco test
```

## Layout

| Path | What it is |
| --- | --- |
| `paco.mod` | Module, compiler version and dependencies |
| `main.paco` | The command |
| `main_test.paco` | Tests |

## Releases

Maintainers do not edit versions by hand. After each merge, [Release Please](https://github.com/googleapis/release-please) updates a release pull request with the next version and the [changelog](../CHANGELOG.md), from the titles of the merged pull requests. Merging that pull request creates the tag and the GitHub release.

GitHub does not start CI by itself on a pull request opened by a workflow. When the release pull request asks for it, review the changes and choose **Approve workflows to run**.

The release gets one archive per platform, with its checksum. It needs no configuration.
