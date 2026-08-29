# herdr-plugin

Workspace terminal and tooling actions for the [herdr](https://github.com/JFenstermacher/herdr) terminal workspace manager. A single self-contained Perl executable — no build step, standard library only, runs on the stock macOS `/usr/bin/perl`.

## Requirements

- [herdr](https://github.com/JFenstermacher/herdr) >= 0.7.0
- Perl 5 (macOS/Linux; no CPAN modules required)

## Installation

Install from GitHub:

```sh
herdr plugin install JFenstermacher/herdr-plugin
```

Or link a local checkout for development:

```sh
herdr plugin link /path/to/herdr-plugin
```

## Actions

| Action | Context | Description |
|---|---|---|
| `home` | global | Focus (or create) your home workspace, named after your user |
| `dotfiles` | global | Focus (or create) a `dotfiles` workspace rooted at `~/.dotfiles`, cloning it if missing |
| `terminal` | pane | Terminal pane management: rename, split, zoom, layout cycling |
| `last-workspace` | global, workspace | Toggle back to the previously focused workspace |
| `nav-left` / `nav-right` / `nav-up` / `nav-down` | workspace | Smart pane navigation (vim-aware, falls back to herdr's directional focus) |

## Events

| Event | Description |
|---|---|
| `workspace.focused` | Tracks the current workspace for `last-workspace` |
| `workspace.closed` | Removes closed workspaces from tracking |

## Project structure

```
herdr-plugin/
├── herdr-plugin        # Single-file Perl executable (all subcommands)
├── herdr-plugin.toml   # Plugin manifest (actions, events, metadata)
├── AGENTS.md           # Agent/tooling guide
```

Sections inside `herdr-plugin`:

| Section | Purpose |
|---|---|
| `home` — create/focus user-named workspace | `cmd_home` |
| `dotfiles` — clone ~/.dotfiles + workspace | `cmd_dotfiles` |
| `terminal` — terminal pane management | `cmd_terminal` |
| `nav` — smart pane navigation (vim-aware) | `cmd_nav` |
| `last-workspace` — toggle + event handlers | `cmd_last_workspace_*` |
| herdr CLI helpers (envelope parsing) | `exec_output`/`exec_result` |

## Adding a new subcommand

1. Add the implementation function in the matching section of `herdr-plugin`
2. Wire it up in the dispatch block at the bottom of the file
3. Register the action/event in `herdr-plugin.toml`
4. **Relink the plugin** — manifest changes on a linked plugin are not picked up automatically; re-run `herdr plugin link` and verify with `herdr plugin action list --plugin yggdrasil.herdr`
