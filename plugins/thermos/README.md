# Thermos plugin (Claude Code port)

Thermo-nuclear branch review for Claude Code agents: deep correctness and security audits, harsh maintainability rubrics, and parallel subagent orchestration.

> **This is a Claude Code port of the official Cursor Thermos plugin** (<https://github.com/cursor/plugins/tree/main/thermos>). The review rubrics, agent design, and architecture are Cursor's original work; the Claude Code port is [LayZeeDK/thermos-claude-plugin](https://github.com/LayZeeDK/thermos-claude-plugin). It is a port, not original art. See [LICENSE](LICENSE) for the combined MIT notice.
>
> This fork adds a hardening pass on top of that port — see [Fork changes](#fork-changes-110) below.

## Fork changes (1.1.0)

- **Reviewers are read-only.** Both agents declare `tools: Read, Grep, Glob, Bash, WebFetch, Skill`; without it a review subagent inherits `Edit`/`Write`.
- **Rubrics are preloaded, not discovered.** Each agent declares `skills: [thermos:<rubric>]` instead of asking the model to go find the skill. This required dropping `disable-model-invocation: true` from the two rubric skills, since Claude Code cannot preload a skill that sets it.
- **`Agent`, not `Task`.** Claude Code's subagent tool is `Agent`; the Cursor-era `Task` wording is gone from the agent prose.
- **Structured findings.** The orchestrator reports the merged, deduplicated list through the `ReportFindings` tool; the agents return `file:line` + failure scenario + severity + category to feed it.
- **Uncompressed diffs.** The diff-gathering step states that the full unified diff with context lines is required, and to bypass any token-compressing git wrapper — such wrappers strip context lines and the reviewers silently under-report.
- **Host-aware PR lookup.** The `gh`/`glab` PR-discussion step checks the remote first and skips itself on hosts neither CLI supports (self-hosted Gitea, Bitbucket, plain SSH remotes) instead of burning a retry loop.

## Installation

```bash
/plugin marketplace add wolgy/thermos-claude-plugin
/plugin install thermos@thermos-claude-plugin
```

## Architecture

```mermaid
flowchart TB
  subgraph L2["Orchestrator"]
    TH[thermos]
  end

  subgraph L1["Subagents"]
    SNR[thermo-nuclear-reviewer]
    SNCQ[thermo-nuclear-code-quality-reviewer]
  end

  DIFF[git diff + file contents]

  subgraph L0["Skills"]
    TNR[thermo-nuclear-review]
    TNCQ[thermo-nuclear-code-quality-review]
  end

  TH --> SNR
  TH --> SNCQ
  SNR --> TNR
  SNR --> DIFF
  SNCQ --> TNCQ
  SNCQ --> DIFF
```

## Skills

| Skill | Description |
|:------|:------------|
| `thermo-nuclear-review` | Deep branch audit (bugs, breakages, security, devex, feature-gate leaks). |
| `thermo-nuclear-code-quality-review` | Strict maintainability audit (code-judo, 1k-line rule, spaghetti, boundaries). |
| `thermos` | Run both review subagents in parallel and synthesize findings. |

## Agents

| Agent | Description |
|:------|:------------|
| `thermo-nuclear-reviewer` | Diff-scoped, read-only subagent for the deep review rubric. |
| `thermo-nuclear-code-quality-reviewer` | Diff-scoped, read-only subagent for the code-quality rubric. |

## Typical usage

**Double review (thermos):**

1. Gather the **full** `git diff main...HEAD` with the `Bash` tool (context lines included) and the contents of the changed files with the `Explore` agent.
2. Launch both subagents in one message with `run_in_background: true`, passing each the same scoped diff/file context.
3. Collect both results with `TaskOutput`, synthesize prioritized deduplicated findings, and report them with `ReportFindings`.

**Single skill:** invoke `thermo-nuclear-review` or `thermo-nuclear-code-quality-review` in the main agent, or the matching subagent after gathering diff context.

## License

MIT. This port preserves Cursor's original copyright and adds the porter's; see [LICENSE](LICENSE).
