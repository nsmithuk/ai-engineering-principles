# Adopting the agent principles

[AGENT-PRINCIPLES.md](AGENT-PRINCIPLES.md) is a portable set of instructions for AI coding agents. It is not an instruction file for agents working on this guide repository.

Adopt it globally for your own projects, or per repository for a whole team. Preserve existing instructions and resolve any conflicts explicitly.

## Obtain a copy

Download a reviewed copy of AGENT-PRINCIPLES.md. For global use on macOS or Linux, the examples below assume it is stored at:

```text
~/.config/ai-engineering-principles/AGENT-PRINCIPLES.md
```

For project-wide use, keep a copy at the project root or another agreed location and commit it to source control.

## Claude Code

Global: add this import to your existing `~/.claude/CLAUDE.md`:

```markdown
@~/.config/ai-engineering-principles/AGENT-PRINCIPLES.md
```

Per project: add this import to the project's `CLAUDE.md`, assuming the principles file is alongside it:

```markdown
@./AGENT-PRINCIPLES.md
```

See [Claude Code memory and instructions](https://code.claude.com/docs/en/memory).

## OpenCode

Global: merge the following into `~/.config/opencode/opencode.json`.

```json
{
  "instructions": [
    "~/.config/ai-engineering-principles/AGENT-PRINCIPLES.md"
  ]
}
```

Per project: merge the following into the project's `opencode.json`:

```json
{
  "instructions": [
    "AGENT-PRINCIPLES.md"
  ]
}
```

OpenCode also supports remote instruction URLs. Pin a reviewed commit SHA to avoid unexpected changes. This example uses the commit tagged `v1.0.1`:

```json
{
  "instructions": [
    "https://raw.githubusercontent.com/nsmithuk/ai-engineering-principles/5d60ed4464145ad4cb7ca66401cd40ef20ac6e42/AGENT-PRINCIPLES.md"
  ]
}
```

Review the version you intend to adopt and replace the commit SHA when upgrading deliberately.

See [OpenCode instructions](https://opencode.ai/docs/instructions/).

## OpenAI Codex

Global: add the contents of AGENT-PRINCIPLES.md to your existing `~/.codex/AGENTS.md`. A non-empty `~/.codex/AGENTS.override.md` takes precedence, so incorporate the principles there if it is the active global instructions file. If `CODEX_HOME` is set, use that directory instead of `~/.codex`.

If you do not already have a global instructions file, you can instead create a symbolic link:

```bash
mkdir -p ~/.codex
ln -s ~/.config/ai-engineering-principles/AGENT-PRINCIPLES.md ~/.codex/AGENTS.md
```

Per project: incorporate the contents into the project's root `AGENTS.md`. Do not overwrite existing project instructions. Review nested instructions and overrides to ensure the principles remain applicable.

See [Codex AGENTS.md guidance](https://learn.chatgpt.com/docs/agent-configuration/agents-md).

## Other agents

For other tools, use their supported global or project-specific instruction mechanism. If importing a separate file is not supported, incorporate the contents directly into the appropriate instruction file. Retain attribution.

## Versioning and production systems

Versioned tags allow teams to adopt and review changes deliberately.

For important production systems, particularly those where failure has significant consequences:

- Prefer a reviewed local copy committed to the project or distributed through controlled configuration.
- If retrieving remotely, pin an immutable commit SHA rather than a mutable branch or tag.
- Review changes before adopting a new version.
- Confirm the agent actually loads the instructions and check how more specific instructions interact with them.
- Do not rely on agent instructions as an enforcement mechanism. Retain independent tests, security controls and human review.

These examples are configuration guidance; exact behaviour may vary with agent versions. The principles are licensed under [CC BY 4.0](LICENSE).
