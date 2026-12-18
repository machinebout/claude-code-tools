# Claude Code Tools

Seven free browser tools for setting up Claude Code. Each one is a single HTML file with no dependencies, no
build step and no tracking. Nothing you type leaves the page.

| Tool | What it makes | Use it online |
| :- | :- | :- |
| SKILL.md Generator | A skill file with valid YAML frontmatter, the right folder path, and a check for mistakes that fail quietly | [Open](https://machinebout.github.io/skill-md-generator/) |
| Subagent Generator | A custom subagent file (`.claude/agents/<name>.md`) with frontmatter and a starting system prompt | [Open](https://machinebout.github.io/claude-code-subagent-generator/) |
| Hooks Generator | A `hooks` block for `settings.json` with its scripts, from a list of recipes | [Open](https://machinebout.github.io/claude-code-hooks/) |
| .mcp.json Checker and Builder | Checks a project `.mcp.json` for the mistakes that stop an MCP server from loading, and builds a valid entry with its `claude mcp add` command | [Open](https://machinebout.github.io/claude-code-mcp-json/) |
| Permissions Builder | The `allow`, `ask` and `deny` rules of `settings.json`, and a check for rules that silently do nothing | [Open](https://machinebout.github.io/claude-code-permissions/) |
| Command Guard Tester | Shows what a PreToolUse guard hook would deny, ask about or let through for the commands you paste, including `/bin/rm`, `bash -c` and `git -C`, the forms permission rules do not match. The hook itself: [pretooluse-shell-guard](https://github.com/machinebout/pretooluse-shell-guard) | [Open](https://machinebout.github.io/claude-code-command-guard-tester/) |
| CLAUDE.md Generator | A clean `CLAUDE.md` or `AGENTS.md` for your stack | [Open](https://machinebout.github.io/claude-md-generator/) |

Not sure which one you need? Read
[skills vs subagents vs hooks](https://machinebout.github.io/claude-code-skills-vs-subagents-vs-hooks/): one
table and one rule for choosing.

## The same checks from the command line

[claude-setup-lint](https://github.com/machinebout/claude-setup-lint) checks the `.mcp.json`, the permission rules, the subagent files and the skill
files of a whole project in one command, with an exit code for CI. Its .mcp.json and permission rules are built from the same code as the checkers here.

## Run them offline

Download this repository and open any `index.html` in a browser. That is all. The tools work from disk; only
the buttons that link from one tool to another expect the online site.

```
skill-md-generator/index.html
claude-code-subagent-generator/index.html
claude-code-mcp-json/index.html
claude-code-hooks/index.html
claude-code-permissions/index.html
claude-code-command-guard-tester/index.html
claude-md-generator/index.html
```

## What the checkers catch

**SKILL.md Generator**

- a name Claude Code refuses (`<` or `>`, hidden characters, doubled or leading spaces)
- `description` plus `when_to_use` longer than the 1,536 characters shown in the skill listing
- `argument-hint: [issue]` written without quotes, which YAML reads as a list (the generator quotes it for you)
- an `agent` field without `context: fork`
- a dollar amount such as `$5.00` in the instructions, which is read as argument 5
- a `` !`command` `` glued to the character before it, which never runs
- keys that claude.ai and the API reject when you upload the skill

**Subagent Generator**

- a name that makes Claude Code skip the file (a colon, a leading hyphen, more than 256 characters)
- a missing description
- `permissionMode` in a plugin subagent, where it is ignored
- tools that are removed from every subagent even when listed
- a tool listed under both `tools` and `disallowedTools`

**.mcp.json Checker and Builder**

- a `url` without a `type`, which Claude Code reads as a local (stdio) server
- reserved server names (`workspace`, `claude-in-chrome`, `computer-use`, `Claude Preview`, `Claude Browser`)
- credential variables such as `${ANTHROPIC_API_KEY}` in a remote server's url or headers, which are read as empty
- `$VAR` written without braces, and `${CLAUDE_PROJECT_DIR}` without the `:-.` default
- a secret typed straight into a file that is shared through git
- a `timeout` below 1000 ms, `oauth.scopes` written as a list, the deprecated `sse` transport
- values that start or end with whitespace or hide an invisible character

**Permissions Builder**

- rules that look right but silently do nothing

## How they were tested

- SKILL.md Generator and Subagent Generator: the generated frontmatter was parsed back with a YAML parser on 400
  random inputs each, including colons, quotes, brackets, backslashes and hash signs, and compared with what was
  typed. Every checker rule has cases for both sides of its limit.
- .mcp.json Checker and Builder: the generated JSON was parsed back, and the generated shell command split back the way
  a POSIX shell splits it, on 300 random inputs; the checker has 67 cases with exact expected results.
- The facts come from the Claude Code documentation at code.claude.com/docs, read on 18 December 2026.
- Not done: the generated files were not run inside a Claude Code session. If Claude Code changes a format,
  trust the documentation over these tools, and please open an issue.

## Related

- [claude-code-starter](https://github.com/machinebout/claude-code-starter): a small free plugin with a
  plan-first skill and a base CLAUDE.md template.
- [Claude Code Starter Kit](https://machinebout.gumroad.com/l/claude-code-starter-kit): the paid set, 19
  plain-text files with skills, subagents, two tested PreToolUse hooks and a settings example. Pay what you
  want, from $2.

## Licence

MIT. An independent project, not affiliated with or endorsed by Anthropic. "Claude" is a trademark of Anthropic.
