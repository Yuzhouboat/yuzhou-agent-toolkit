# yuzhou-agent-toolkit

Yuzhou's centralized home for custom-developed skills, MCP servers, and other
tooling for AI coding agents (Claude Code, Codex, and others).

## Claude Code plugin marketplace

This repo also serves as a Claude Code plugin marketplace.

### Install

Add the marketplace once:

```
/plugin marketplace add Yuzhouboat/yuzhou-agent-toolkit
```

Then install any listed plugin, at whichever scope fits:

```
/plugin install issue-fixer -s user       # available in every project on this machine
/plugin install issue-fixer -s project    # scoped to the current repo (writes .claude/settings.json,
                                           # committable so teammates get it too)
```

Scope defaults to `user` if `-s` is omitted. Check what's installed with `/plugin list`, and
`/plugin details <name>` shows a plugin's skills/agents/commands and estimated token cost before
you install it.

`address-pr-comment`, `ask-database`, and `airflow-agent` live in private repos. Installing them clones over SSH
using your own git credentials, so they only install for accounts with access to those repos —
anyone else adding this marketplace will be able to install `issue-fixer`
but not those three.

Every plugin here was verified with `claude plugin validate --strict` (manifest correctness) and
a real `claude plugin install` at both `user` and `project` scope (confirming each resolves to
the skills it declares) before being listed.

### Plugins

- **issue-fixer** — fixes GitHub issues end-to-end: investigates, implements a fix, and opens a PR. Source: [Yuzhouboat/issue-fixer](https://github.com/Yuzhouboat/issue-fixer).
- **address-pr-comment** — works through a GitHub PR's outstanding review feedback: fetch, fix, reply, resolve. Source: [Yuzhouboat/address-pr-comment](https://github.com/Yuzhouboat/address-pr-comment) (private).
- **ask-database** — connects Claude Code and Codex to the remote Ask Database MCP server (`https://askdb.yliumono.click/mcp`): read-only SQL over MySQL and Redshift through their official MCP servers, plus a shared server-side table wiki that records user statements. Needs `ASK_DATABASE_TOKEN` set in your environment (ask the server owner). Source: [Yuzhouboat/ask-database](https://github.com/Yuzhouboat/ask-database) (private).
- **airflow-agent** — authors production-ready Airflow DAGs (`authoring-dags`), and audits and debugs failed DAG runs into canonical GitHub issues and draft fix PRs (`auditing-dags`, `debugging-dags`). Source: [Yuzhouboat/airflow-agent](https://github.com/Yuzhouboat/airflow-agent) (private).

### Adding a plugin

Add an entry to `.claude-plugin/marketplace.json`'s `plugins` array, pointing `source` at the plugin's repo (`github:<owner>/<repo>`).

## Codex plugin marketplace

All four plugins are also catalogued for Codex in `.agents/plugins/marketplace.json`, following
the same convention as [orim-agent-marketplace](https://github.com/Yuzhouboat/orim-agent-marketplace).
Each plugin repo carries its own `.codex-plugin/plugin.json` manifest alongside its
`.claude-plugin/plugin.json` one, so the same source repos serve both agents.

### Install

```bash
codex plugin marketplace add git@github.com:Yuzhouboat/yuzhou-agent-toolkit.git
codex plugin add issue-fixer@yuzhou-agent-toolkit
codex plugin add address-pr-comment@yuzhou-agent-toolkit
codex plugin add airflow-agent@yuzhou-agent-toolkit
codex plugin add ask-database@yuzhou-agent-toolkit
```

GitHub access and an SSH key registered to an authorized account are required for the three private
repos (`address-pr-comment`, `airflow-agent`, `ask-database`). Start a new Codex session after installation.

The four skill plugins were previously verified with `codex plugin marketplace add`
and `codex plugin add` using `codex-cli` 0.153.4. The new `ask-database` manifest
has passed local Codex manifest and Claude strict validation; authenticated MCP
connectivity has not been tested in this compatibility pass.

Local `codex-cli` 0.153.4 app-server `plugin/read` checks also loaded all five
working-tree plugins through a temporary local catalog: six skills were discovered
across the four skill plugins, and `ask-database` exposed its MCP server declaration.
This checks discovery, not execution of the workflows or authentication to services.

`ask-database` requires `ASK_DATABASE_TOKEN` in the environment of the Codex process.
See its [Codex setup](https://github.com/Yuzhouboat/ask-database#connect-codex).
Publish the local plugin and marketplace changes before using the Git-based install
commands above to obtain the new database plugin.

The three skill plugins retain their existing `disable-model-invocation: true`
flags for explicitly invoked workflows. The bundled OpenAI ingestion validator
rejects those flags; local CLI discovery succeeds with them present. The
`claude-session/` scheduling helpers in issue-fixer launch Claude
and are separate from the shared plugin skills.

**There is no project-scope install for Codex plugins.** Unlike Claude Code's `-s user|project`,
`codex plugin add` has no scope flag, and running it from inside a project directory installs to
the exact same place as running it anywhere else: `~/.codex/plugins/cache/<marketplace>/<plugin>/<version>`,
tracked in a flat, global `[plugins."<name>@<marketplace>"]` table in `~/.codex/config.toml`. The
`[projects."<path>"]` table in that same file only tracks sandbox trust level, not plugins — it's
unrelated. So for Codex, "installed" always means machine-wide; there's no repo-scoped equivalent
to commit and share with teammates the way `.claude/settings.json` does for Claude Code.
