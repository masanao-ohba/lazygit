# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a lazygit configuration directory containing user settings for the lazygit terminal UI for git.

It is the `.config/lazygit` submodule of `~/.dotfiles`. `install.sh` links it as a whole directory (`~/.config/lazygit -> ~/.dotfiles/.config/lazygit`), and lazygit runs with `--use-config-dir ~/.config/lazygit`, so lazygit also writes its runtime files here.

## File Structure

- `config.yml` - User configuration (GUI appearance, git behavior, custom commands)
- `state.yml` - Runtime state maintained by lazygit (recent repos, preferences, history); git-ignored
- `state.yml.lock` - Lock file lazygit creates whenever it reads or writes `state.yml`, and never deletes; git-ignored
- `github_pull_requests.json` - GitHub PR cache maintained by lazygit (do not edit); git-ignored

## Configuration Architecture

### config.yml

The configuration follows lazygit's YAML schema (https://raw.githubusercontent.com/jesseduffield/lazygit/master/schema/config.json). Current sections:

1. **gui**: Visual appearance settings (colors under `gui.theme`, panel sizing, main panel split)
2. **git.diffRenderers**: Diff display configuration using delta (replaces the old `git.paging` / `git.pagers`)
3. **customCommands**: `<c-v>` opens the selection in nvim's diffview, one entry per panel

### Custom Commands

`<c-v>` is defined per context, because each panel exposes a different template object:

| Context | Opens |
|---|---|
| `files` | `DiffviewOpen` (working tree: unstaged + staged) |
| `localBranches` | `{{.SelectedLocalBranch.Name}}...HEAD` |
| `commits,reflogCommits` | `{{.SelectedCommit.Hash}}...HEAD` |
| `tags` | `{{.SelectedTag.Name}}...HEAD` |
| `remoteBranches` | `{{.SelectedRemoteBranch.RemoteName}}/{{.SelectedRemoteBranch.Name}}...HEAD` |

The ref contexts prompt with the range prefilled. `X...HEAD` compares commits only; edit it to a bare ref (e.g. `main`) to compare that ref against the working tree. Valid placeholder objects are listed in lazygit's `docs/Custom_Command_Keybindings.md`; there is no generic `SelectedRef`.

Unknown keys are silently ignored by lazygit. Check key names against the schema; e.g. the keybinding section is `keybinding` (singular), and the reword action is `renameCommit`.

### Diff Renderers

`git.diffRenderers` is a list. lazygit starts with the first entry and `|` cycles to the next; the selection is not persisted, so a restart returns to the first entry.

1. `unified` (default) - delta with `--syntax-theme=Nord`
2. `side-by-side` - delta with `--features=nightowl` (defined in `~/.gitconfig`: side-by-side + Nord theme)

The main panel is split top/bottom (`gui.mainPanelSplitMode: vertical`) when a file has both unstaged (top) and staged (bottom) changes; both panes use the current renderer. In the files panel this split requires `gui.separateStagedAndUnstagedFiles: false`: with the default `true` (since v0.69.0), staged and unstaged files are listed in separate sections and the main panel shows only the selected section's changes.

### Delta Integration

Both renderers share the same word-level diff highlighting settings:
- `--word-diff-regex='\\S+'` enables character-level change detection (including punctuation)
- `--max-line-distance=1.0` maximizes within-line diff detection
- Custom color schemes with subtle background colors (`#2a1010`, `#102a10`) for unchanged portions
- Bold emphasis on actual changes (`#6e3030`, `#306e30`) for high visibility

### YAML Syntax Considerations

When editing `config.yml`:
- Each renderer `command` must be quoted as a single string due to spaces in style arguments
- Backslashes in regex patterns must be escaped (`\\S+` not `\S+`) when inside double quotes
- Color values use hex format with `syntax` prefix to maintain syntax highlighting

## Common Tasks

### Modifying Diff Appearance

To adjust diff background colors, edit the hex values in the `command` string of **both** renderers so they stay consistent:
- `--minus-style='syntax #RRGGBB'` - Background for removed lines
- `--minus-emph-style='syntax #RRGGBB bold'` - Background for changed portions in removed lines
- `--plus-style='syntax #RRGGBB'` - Background for added lines
- `--plus-emph-style='syntax #RRGGBB bold'` - Background for changed portions in added lines

To change the default renderer, reorder the entries in `git.diffRenderers`.

### Testing Configuration Changes

After modifying config.yml, restart lazygit to see changes. The configuration is read at startup.

### Word Diff Granularity

To adjust what constitutes a "word" for highlighting:
- `\\S+` (current) - Any non-whitespace sequence (detects punctuation changes)
- `\\w+` - Only alphanumeric sequences (ignores punctuation)
- `.` - Character-by-character (most granular, potentially noisy)
