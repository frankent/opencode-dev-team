# OpenCode Dev Team

[ภาษาไทย](README.th.md) · [Example](examples/workflow.md) · [MIT](LICENSE)

Choose who plans, designs, codes, reviews and tests. The advisor returns at the end to check the evidence. Failed reviews go back to the responsible role, up to three rounds.

## Install from ZIP

Download **Code → Download ZIP**, extract it and open the folder containing this README. With OpenCode V2 and a connected chat provider, paste:

> Inspect `skills/dev-team/SKILL.md` and `commands/dev-team.md` in this folder. Copy only those two files, preserving relative paths under `~/.config/opencode/` (use XDG_CONFIG_HOME if set). Create missing directories. If either destination exists, show differences and ask before replacing anything. Back up approved replacements outside the discovery directories. Verify both copies against the originals. Do not run a task.

You can also copy the two files manually. For one project only, use `.opencode/` at its root instead. Use `/reload` if needed. Avoid duplicate installations.

```text
/dev-team setup
/dev-team status
/dev-team Add a CSV export and verify the column order
```

Setup walks through five primary models and optional ordered backups. Save globally, use once with a task, or cancel. The saved file is `~/.config/opencode/dev-team/roster.json` (respects XDG_CONFIG_HOME). Run setup again to change it. Status does not start workers.

This is a prompt workflow, not a background service. Runs require a host that supports separate subagents and explicit model selection; unsupported routing should stop. Listing a model does not verify billing or access. Approved providers may receive project content and charge for each call. UI tests require Playwright and a browser.

**Update:** repeat installation with a reviewed ZIP. **Remove:** delete just the two installed files or restore backups. Delete the roster separately to forget preferences.
