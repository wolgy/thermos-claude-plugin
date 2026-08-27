# thermos-claude-plugin

A Claude Code plugin marketplace hosting **Thermos** -- a Claude Code port of Cursor's official Thermos branch-review plugin.

This repository is a fork of [LayZeeDK/thermos-claude-plugin](https://github.com/LayZeeDK/thermos-claude-plugin) (the Claude Code port) which in turn ports [cursor/plugins/thermos](https://github.com/cursor/plugins/tree/main/thermos). The fork adds a hardening pass: read-only reviewers, declarative rubric preloading, `Agent`-tool wording, `ReportFindings` output, uncompressed-diff requirements, and host-aware PR lookup. See [Fork changes](plugins/thermos/README.md#fork-changes-110).

## Install

```bash
/plugin marketplace add wolgy/thermos-claude-plugin
/plugin install thermos@thermos-claude-plugin
```

The plugin lives in [`plugins/thermos/`](plugins/thermos/) -- see its [README](plugins/thermos/README.md) for skills, agents, architecture, and usage.

## Maintenance

`/sync-from-cursor` (maintainer skill in [`.claude/skills/`](.claude/skills/sync-from-cursor/)) pulls upstream Cursor changes in, using a pinned BASELINE commit and a verbatim-vs-transformed file split. To also pull in changes from the port this repo forked from, use the `upstream` remote:

```bash
git fetch upstream && git log --oneline HEAD..upstream/main
```

## License

MIT -- see [`plugins/thermos/LICENSE`](plugins/thermos/LICENSE). This is a port of Cursor's Thermos plugin; the license names both Cursor (original) and the porter.
