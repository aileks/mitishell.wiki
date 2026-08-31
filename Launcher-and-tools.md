# Launcher and tools

## Launcher

`mitishell launcher` toggles a searchable launcher on the focused output. It finds installed desktop applications and frequent Mitishell actions. An empty search starts with the five most recently launched applications. Searches return at most 30 results and selection wraps from end to end.

Special query prefixes:

- `=` calculates basic arithmetic. Activating the result copies it. Incomplete input shows a muted hint instead of an error.
- `:` searches clipboard history.
- `>` runs a shell command through `sh -c`.

In an active UWSM session, most launched applications and run commands start in their own systemd scope through `uwsm app`. Desktop entries that launch in a terminal or set a working directory keep the shell's own launcher.

Launcher history lives at `$XDG_STATE_HOME/mitishell/launcher-recents.json`, or `~/.local/state/mitishell/launcher-recents.json` when `XDG_STATE_HOME` is unset.

## Actions

The launcher includes an Actions menu when its optional tools are installed. Mitishell owns screenshot, text extraction, QR scanning, recording, power-profile, and firmware-update workflows.

Existing actions such as Do Not Disturb, Night Light, and Reminders remain direct launcher results. Nested actions are searchable from the launcher root. Backspace on an empty submenu or the visible back control returns to its parent.

Useful direct commands:

```bash
mitishell actions
mitishell capture output
mitishell record region
mitishell record output
```

`capture output` opens the connected-output screenshot list. Region and output recording commands open their audio choices. See [Optional integrations](Optional-integrations) for supporting tools.

## Clipboard history

Run `mitishell clipboard` or start a launcher query with `:`. History records text and supported raster images up to 20 MiB. Image rows show a thumbnail, dimensions, and format.

Activating an entry copies it again and moves it to the top. Delete removes the selected entry, and the clear action wipes the history. Sensitive clipboard events and unsupported binary data are not recorded.

Clipboard history is enabled by default. Settings > System can disable it or cap combined text and image entries between 5 and 100. Disabling history clears stored history and image files.

History lives at `$XDG_STATE_HOME/mitishell/clipboard-history.json`, or `~/.local/state/mitishell/clipboard-history.json` when `XDG_STATE_HOME` is unset. Image files use the sibling `clipboard-media` directory. Version 1 text-only histories migrate in memory and are written in the new format after the next history change.

## Emoji picker

`mitishell emoji` toggles a centered picker on the focused output. Type to search the bundled catalog. Use the category row, arrow keys, or page keys to move. Press Enter or select a cell to copy it. Escape clears an active search before closing the picker.

The picker keeps the 24 most recently copied unique emojis and has a clear action in Recents. State lives at `$XDG_STATE_HOME/mitishell/emoji-recents.json`, or `~/.local/state/mitishell/emoji-recents.json` when `XDG_STATE_HOME` is unset.

```ini
bind = SUPER, PERIOD, exec, mitishell emoji
```

## Keybind viewer

`mitishell keybinds` toggles a searchable, read-only view of every binding reported by Hyprland. It refreshes when opened and when Hyprland reloads its configuration. Mitishell does not install, edit, or execute bindings.
