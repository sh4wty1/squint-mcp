# Contributing to Squint

## Setup

Requires [uv](https://docs.astral.sh/uv/).

```bash
uv sync
uv run playwright install chromium   # the tests drive a real Chromium
```

## Before you open a pull request

All four must pass. CI runs the same commands.

```bash
uv run pyright              # typecheck (strict)
uv run ruff check           # lint
uv run ruff format --check  # format check (run `uv run ruff format` to fix)
uv run pytest               # tests
```

## Tests

Tests have one seam: the MCP tool boundary. They connect an in-memory MCP client to the server, call tools, and assert on what comes back. Do not add unit tests for internal helpers; cover them through a tool. The reasoning is in [`docs/SPEC.md`](docs/SPEC.md), under Testing Decisions.

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/): `feat(ping): ...`, `fix: ...`, `docs: ...`. Keep commits small.

## Language

Everything public is in English: code, comments, documents, commit messages, and the messages Squint returns. The exceptions are [`docs/ROADMAP.md`](docs/ROADMAP.md) and [`REQUIREMENTS.md`](REQUIREMENTS.md), the maintainer's planning notes, which stay in Portuguese.

Use the vocabulary in [`CONTEXT.md`](CONTEXT.md). A Check yields Findings from a Capture; avoid "detector", "rule", "issue" and "screenshot" for those concepts.

## Changelog

Add an entry under `Unreleased` in [`CHANGELOG.md`](CHANGELOG.md) for any change a user can observe. New Checks and threshold changes always get an entry.

## Release

Squint is published to [PyPI](https://pypi.org/project/squint-mcp/) and listed on the [MCP Registry](https://registry.modelcontextprotocol.io) as `io.github.sh4wty1/squint-mcp`. The registry stores only metadata pointing at the PyPI package.

1. On a `release/X.Y.Z` branch, set the version in `pyproject.toml` and in both `version` fields of `server.json`, then run `uv lock`. Stay on 0.x: a new tool or Check is a minor bump, a fix is a patch.
2. Rename `## [Unreleased]` in `CHANGELOG.md` to `## [X.Y.Z] - YYYY-MM-DD` and open a new empty `## [Unreleased]` above it.
3. Run `mcp-publisher validate`, then open a PR and merge it.
4. On `main`: run `uv build`, then `uv publish dist/squint_mcp-X.Y.Z*` with a PyPI token scoped to the `squint-mcp` project. Name the files: `dist/` also holds older builds that PyPI already has.
5. Tag it: `git tag -a vX.Y.Z -m vX.Y.Z && git push origin vX.Y.Z`.
6. Run `mcp-publisher login github`, which uses the device flow, then `mcp-publisher publish`.

Keep the `<!-- mcp-name: io.github.sh4wty1/squint-mcp -->` line at the top of `README.md`. The registry reads it from the PyPI description to verify that the package is ours, and refuses to publish without it.

`mcp-publisher` is a single binary from the [registry releases](https://github.com/modelcontextprotocol/registry/releases).
