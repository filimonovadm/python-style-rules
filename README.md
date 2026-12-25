# python-style-rules

**My Python style as a rule file for AI coding agents.** The agent reads it in every session, so I do
not have to repeat it.

- [python-style.md](python-style.md): the rules, with examples.
- [ruff.toml](ruff.toml): checks quotes, line length, imports and logging.

## Install

Claude Code, for all projects:

```sh
git clone https://github.com/filimonovadm/python-style-rules ~/Projects/python-style-rules
mkdir -p ~/.claude/rules
ln -s ~/Projects/python-style-rules/python-style.md ~/.claude/rules/python-style.md
```

Other agents: add the text of `python-style.md` to `AGENTS.md` or to the rules file of the agent.

For ruff, copy `ruff.toml` to the project.

MIT license.
