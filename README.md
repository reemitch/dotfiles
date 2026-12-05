# tmux configuration

Personal tmux setup configured in `~/.tmux.conf`, with plugins installed under
`~/.tmux/plugins/`.

## Getting started

- Start a session: `tmux`
- Start a named session: `tmux new -s work`
- List sessions: `tmux ls`
- Reattach to a session: `tmux attach -t work`
- Reload configuration in a running server: `tmux source-file ~/.tmux.conf`

New tmux servers load the configuration automatically. Detaching leaves your
session and its processes running; exiting every pane ends the session.

## Keyboard shortcuts

The prefix is **Ctrl+b**. Press and release it before pressing the next key.
Uppercase letters require Shift; `Ctrl+s` and `Ctrl+r` are control combinations.

| After prefix | Action |
| --- | --- |
| `c` | Create a window in the current pane's directory |
| `\|` | Split into side-by-side panes in the current directory |
| `-` | Split into top/bottom panes in the current directory |
| `h`, `j`, `k`, `l` | Select the left, down, up, or right pane |
| `1`–`9` | Select a window by number |
| `n`, `p` | Select the next or previous window |
| `z` | Toggle zoom for the current pane |
| `d` | Detach from the session |
| `[` | Enter copy mode to browse scrollback |
| `r` | Reload `~/.tmux.conf` |
| `I` | Install plugins declared in the configuration |
| `U` | Open TPM's plugin update prompt |
| `Alt+u` | Remove installed plugins no longer declared |
| `Ctrl+s` | Save the current tmux workspace with Resurrect |
| `Ctrl+r` | Restore the last saved workspace |

In vi-style copy mode, use `h/j/k/l` to move, **Space** to start a selection,
and **Enter** to copy into a tmux buffer. Press `q` to leave copy mode and
prefix then `]` to paste a tmux buffer. System clipboard integration is not
configured by this setup.

## General settings

- Mouse support enables pane selection, resizing, and scrollback navigation.
- New panes retain up to 10,000 lines of scrollback.
- Windows and panes are numbered from 1.
- Window numbers are compacted when a window closes.
- Copy mode uses vi-style keys.
- The status bar shows the session name, highlights the current window, and
  displays the time and date.

## Plugins

### TPM — Tmux Plugin Manager

Repository: <https://github.com/tmux-plugins/tpm>

TPM installs, loads, updates, and removes plugins. Its initialization command
must remain at the bottom of `~/.tmux.conf`.

To add a plugin:

1. Add a line such as `set -g @plugin 'owner/repository'` to the plugin list,
   before the Continuum entry.
2. Reload the configuration with prefix then `r`.
3. Press prefix then uppercase `I` to install and load the plugin.

To remove a plugin, delete its declaration, reload the configuration, and
press prefix then **Alt+u**. Restart tmux when convenient to clear any bindings
or settings the removed plugin left in the running server.

### tmux-sensible

Repository: <https://github.com/tmux-plugins/tmux-sensible>

Provides practical defaults, including longer-lived messages, more frequent
status refreshes, and focus events. Many defaults apply only when the
corresponding tmux setting is unchanged; the explicit 10,000-line history
limit in this configuration is preserved.

### tmux-resurrect

Repository: <https://github.com/tmux-plugins/tmux-resurrect>

Saves and recreates sessions, windows, pane layouts, working directories, and
supported programs.

- **Save now:** prefix then **Ctrl+s**.
- **Restore:** start tmux, then press prefix followed by **Ctrl+r**.

Saved state is not a live process checkpoint. Process memory, arbitrary running
commands, and unsaved editor buffers are not preserved. Only supported/configured
programs are restarted. Pane-content capture is not enabled.

This installed version uses `~/.tmux/resurrect/` if that directory already
exists; otherwise it uses `${XDG_DATA_HOME:-~/.local/share}/tmux/resurrect/`.
An explicit `@resurrect-dir` setting can override the location. The `last`
symlink identifies the most recent save. Saved files can contain working paths
and command arguments; treat them as private.

### tmux-continuum

Repository: <https://github.com/tmux-plugins/tmux-continuum>

Uses Resurrect to save the workspace approximately every **15 minutes** while
tmux is running with an active, refreshing status bar. The initial save is
delayed, so save manually before ending a short session.

Current settings:

- `@continuum-save-interval '15'`: save interval in minutes.
- `@continuum-restore 'off'`: restore manually rather than on server startup.
- Automatic tmux startup at login/boot is not enabled.

To enable automatic restoration, change the restore option to
`set -g @continuum-restore 'on'`. Reload the configuration; automatic restoration
will take effect on the next tmux server start, not simply when attaching or
reloading. Save your work before shutting down an existing server.

Keep Continuum **last in the plugin list**. It adds a command to `status-right`
to trigger periodic saves; disabling the status bar or overwriting that option
after Continuum loads can stop autosaving. With multiple tmux servers,
Continuum may suppress autosaving to avoid overwriting another server's state.

## Troubleshooting

- **Plugin shortcuts are missing:** confirm the repositories exist under
  `~/.tmux/plugins/`, reload the configuration, then press prefix and `I`.
- **Changes did not apply:** run `tmux source-file ~/.tmux.conf` inside tmux.
- **Nothing restores:** make a manual save first. Automatic restoration is
  disabled, and opening a new window does not trigger restoration.
- **Autosave is not working:** ensure the status bar is enabled, Continuum is
  last in the plugin list, and at least 15 minutes have elapsed with a client
  attached.
- **Ctrl+s freezes the terminal:** the save binding requires the prefix first.
  A bare Ctrl+s can trigger terminal flow control; a bare Ctrl+q resumes it.
