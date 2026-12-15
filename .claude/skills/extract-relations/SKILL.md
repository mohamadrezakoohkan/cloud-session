---
name: extract-relations
description: Reads one Claude Code skill and prints its "## Relations" section — the outside things it uses (Servers) and its own references, scripts and assets (Going deeper). Use when asked for a skill's relations, dependencies, servers, or what a skill uses. Read-only — it prints the section in chat and never edits any file.
argument-hint: <skill name or path to the skill folder or SKILL.md>
allowed-tools: Read, Grep, Glob
---

# Extract Relations

Read one skill and print its `## Relations` section in chat. This skill is read-only: never create, edit or append to any file, the SKILL.md included. If the user wants the section in the file, they paste it themselves.

## 1. Find the skill

The argument is a skill name or a path.

- A path: use the folder that holds `SKILL.md`.
- A name: look for `<name>/SKILL.md` in this order and take the first match: `<any plugin folder>/skills/<name>/` (for example `shared/skills/<name>/`) and `.claude/skills/<name>/` in the current repo, `~/.claude/skills/<name>/`, then `~/.claude/plugins/**/skills/<name>/`.
- No argument, or no match: say so in one line and stop. If several match, list them and ask which one.

## 2. Read the skill

Read `SKILL.md` and every file under the skill folder (`references/`, `scripts/`, `assets/`, any other folder). For a binary or image file, the file name is enough.

## 3. Build the two lists

**Servers**: things outside the skill folder that the skill uses.

- Other skills it invokes, loads or defers to, including a plain pointer such as "use the `dataviz` skill for more". To know the skill names, list the `*/skills/*/SKILL.md` folders of the skill's repo and use the skills available in this session.
- Agents it launches.
- MCP servers, `mcp__…` tools and named connectors it calls.
- CLIs it runs (`gh`, `pup`, `mvn`, …), but not basic shell commands (`ls`, `cat`, `grep`, `git status`).
- Outside repos it takes data or rules from.

Not a server:

- A hand-off in a "Not for X, use Y" or "Do NOT use for … see Y" line: the skill sends the user to Y, it does not use Y.
- The skill naming itself.
- Links between the skill's own files.

**Going deeper**: every file of the skill's own `references/`, `scripts/` and `assets/` (and any other folder beside `SKILL.md`).

## 4. Print the section

Print one fenced `markdown` block, then nothing else but an optional one-line note (for example a hand-off you left out on purpose).

```markdown
## Relations

### Servers
- `@<server>`: serves <what it provides> to this skill

### Going deeper
- `@<path relative to the skill folder>`: <what you find there>
```

Rules:

- One flat line per item. Nothing nested under a server.
- Keep every `@name` inside backticks, so Claude Code does not read it as an `@file` import.
- Server names: a skill or agent by its name; an MCP server, CLI or repo by the name the skill uses.
- Server order: other skills, agents, MCP servers and CLIs, then outside repos. Inside each kind, keep the order in which they first appear in the skill.
- A Going deeper line says what you find there; for a script, what it does, not what is inside it.
- Files of one kind that belong together can share a line (`@assets/logo-symbol.svg`, `@assets/logo-wordmark.svg`).
- Leave out a list that would be empty. If both are empty, print `No relations: the skill uses nothing outside its SKILL.md.`
- If the skill already has a `## Relations` section, still build the lists from the files, then say in one line where the existing section differs.

## Example

For a skill that defers to a copy-writing skill, takes tokens from a design-system repo, and has references, a script and a logo:

```markdown
## Relations

### Servers
- `@playtomic-content-design-assistant`: serves content advice to this skill
- `@playtomic-palantir`: serves the source design tokens to this skill

### Going deeper
- `@references/brand.css`: every light and dark token
- `@references/charts.md`: chart palette and series order
- `@scripts/adr-lint.py`: lints a `docs/adr/` store and prints the next ADR number
- `@assets/logo-symbol.svg`, `@assets/logo-wordmark.svg`: the logo
```
