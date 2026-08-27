# Agent Guide — herdr-plugin

Workspace terminal and tooling actions for the herdr terminal workspace
manager. Single self-contained executable, no build step, standard-library
only — runs on the stock macOS `/usr/bin/perl`.

## Manifest and installation

- `herdr-plugin.toml` is the plugin manifest (actions, events, metadata).
  It is linked into herdr via `herdr plugin link <this directory>`; the
  linked plugin directory only holds the manifest.
- The executable `herdr-plugin` is resolved from `PATH`. To deploy, put the
  script on `PATH` and make it executable.
- Manifest changes require relinking — herdr does not pick them up
  automatically:

  ```bash
  herdr plugin link /path/to/this/plugin
  herdr plugin action list --plugin yggdrasil.herdr
  ```

## Project structure

```
herdr-plugin/
├── herdr-plugin        # Single-file Perl executable (all subcommands)
├── herdr-plugin.toml   # Plugin manifest (actions, events, metadata)
├── AGENTS.md
```

Sections inside `herdr-plugin`:

| Section                                     | Purpose                     |
| ------------------------------------------- | --------------------------- |
| `home` — create/focus user-named workspace  | `cmd_home`                  |
| `dotfiles` — clone ~/.dotfiles + workspace  | `cmd_dotfiles`              |
| `terminal` — terminal pane management       | `cmd_terminal`              |
| `nav` — smart pane navigation (vim-aware)   | `cmd_nav`                   |
| `last-workspace` — toggle + event handlers  | `cmd_last_workspace_*`      |
| `herdr CLI helpers` (envelope parsing)      | `exec_output`/`exec_result` |

## Environment variables (set by Herdr at runtime)

| Variable                    | Purpose                              |
| --------------------------- | ------------------------------------ |
| `HERDR_BIN_PATH`            | Path to the herdr binary             |
| `HERDR_PLUGIN_STATE_DIR`    | Per-plugin writable state directory  |
| `HERDR_PLUGIN_ACTION_ID`    | ID of the invoked action             |
| `HERDR_PLUGIN_EVENT_JSON`   | JSON payload for event handlers      |
| `HERDR_PLUGIN_CONTEXT_JSON` | JSON payload with invocation context |
| `HERDR_WORKSPACE_ID`        | Current workspace ID                 |
| `HERDR_TAB_ID`              | Current tab ID                       |
| `HERDR_PANE_ID`             | Current pane ID                      |

## herdr CLI surface used

The script shells out to `herdr` ($HERDR_BIN_PATH or `herdr`) and parses
the JSON-RPC envelope printed on stdout:

- `workspace list` / `workspace create --cwd --label --focus` / `workspace focus <id>`
- `pane list --workspace <id>` / `pane zoom [--pane <id>] --toggle|--off`
- `pane split <id> --direction down --ratio 0.700000 --focus`
- `pane rename <id> <label>` / `pane layout --pane <id>`
- `pane process-info --pane <id>` / `pane send-keys <id> <key>`
- `pane focus --direction <dir> --current`

## Adding a new subcommand

1. Add the implementation function in the matching section of `herdr-plugin`
2. Wire it up in the dispatch block at the bottom of the file
3. Register the action/event in `herdr-plugin.toml`
4. **Relink the plugin** — see "Manifest changes require relinking" above
