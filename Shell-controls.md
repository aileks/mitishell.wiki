# Shell controls

## Settings and quick controls

`mitishell settings` toggles Settings on the focused output. Its pages are Overview, Audio, Display, Network, Bluetooth, and System. Pass a page to open it directly:

```bash
mitishell settings audio
```

Overview contains compact quick controls and a now-playing card. System contains persistent Mitishell preferences, including the full bar layout. Preferences apply live and report validation errors inline.

The bar's Quick Settings cog exposes frequent controls and opens deeper Settings pages on the same output. Its Open Settings button opens Overview. Audio and Bluetooth have their own bar widgets and complete Settings pages. An optional Network widget provides a short quick-control popover.

`mitishell network` and `mitishell bluetooth` remain direct page shortcuts. `mitishell control` is a compatibility alias. Its `home` page maps to Overview and its old `settings` page maps to System.

Example Hyprland binding:

```ini
bindl = SUPER, D, exec, mitishell settings
```

## Notifications

Mitishell runs its own notification server, so no external daemon is needed. The notification widget opens recent history, actions, and do-not-disturb. Toast cards stack below that widget, pause while that output is fullscreen or the session is locked, and then enter history.

```bash
mitishell notifications dnd
```

Critical notifications still appear while do-not-disturb is enabled.

The newest 50 non-transient notifications persist across reloads and restarts. State is stored at `$XDG_STATE_HOME/mitishell/notifications/history.json`, or `~/.local/state/mitishell/notifications/history.json` when `XDG_STATE_HOME` is unset. Notification images and application icons use the sibling `media` directory. Restored notifications are history-only and do not keep live actions.

## Power

The centered power overlay provides lock, logout, suspend, hibernate, reboot, and shutdown. Selecting an action opens its confirmation. Suspend and hibernate appear only when logind supports them. Locking uses the session lock signal, leaving the choice of lock screen to the idle daemon.

```bash
mitishell power menu
```

## Network and Bluetooth

The Network page toggles Wi-Fi, lists stations with signal and security, joins secured and hidden networks inline, and shows Ethernet state through NetworkManager.

The Bluetooth page scans while open and pairs or manages devices through BlueZ. It supports passkey confirmation and battery readouts for devices that report them. Enterprise Wi-Fi sign-in is out of scope.

## Volume, microphone, and brightness

`volume`, `mic`, and `brightness` change the running shell and show an OSD on the focused output.

```ini
bindel = , XF86AudioRaiseVolume, exec, mitishell volume up
bindel = , XF86AudioLowerVolume, exec, mitishell volume down
bindl  = , XF86AudioMute,        exec, mitishell volume mute
bindl  = , XF86AudioMicMute,     exec, mitishell mic mute
bindel = , XF86MonBrightnessUp,   exec, mitishell brightness up
bindel = , XF86MonBrightnessDown, exec, mitishell brightness down
```

Volume and brightness accept absolute values such as `mitishell volume set 40` and `mitishell brightness set 60`. Volume key steps stay within 100 percent and unmute. The audio widget wheel and popover slider can reach 150 percent.

Brightness controls every DDC/CI monitor. It floors at 1 percent so an on-screen step can always undo the last change, and it coalesces rapid changes into fewer `ddcutil` writes.

## Generic OSD

Scripts can show an OSD on the focused output with any combination of icon, message, and progress:

```bash
mitishell osd --icon info --message "Build finished"
mitishell osd --message "Syncing" --progress 65 --duration 2000
mitishell osd --icon '󰔛' --message "Nerd Font glyph"
```

At least one of `--icon`, `--message`, or `--progress` is required. Progress accepts 0 through 100. Duration accepts 250 through 30000 milliseconds and defaults to 1200 milliseconds.

Icons resolve through Mitishell's Nerd Font aliases, readable local files, freedesktop theme icons, and finally literal glyphs or text. Remote image URLs are rejected.
