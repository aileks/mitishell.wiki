# Optional integrations

Mitishell keeps optional features isolated. If an outside tool or service is unavailable, its feature hides or reports that it is unavailable without affecting the rest of the shell.

## Display and connectivity

- Brightness control needs `ddcutil` and read access to the monitors' i2c buses, typically through membership in the `i2c` group.
- Wi-Fi needs NetworkManager.
- Bluetooth needs BlueZ.
- Night-light controls need an already-running, user-managed `hyprsunset` process.

## Reminders

Reminders need a working user systemd session with `systemd-run` and `systemctl`. Sorry to all systemd haters.

## Updates

The update widget needs `checkupdates` from `pacman-contrib`. AUR counts and upgrades additionally use `paru` or `yay`.

Launching an update needs one of these terminal options:

- `xdg-terminal-exec`
- `$TERMINAL`
- foot
- Alacritty
- kitty
- Ghostty

Mitishell shows the command and launches it only after explicit activation. Checks run when the shell starts and daily at 09:00 local time. A failed check retries every few minutes until it succeeds.

## Clipboard

Clipboard history needs `wl-clipboard`, which provides `wl-paste` and `wl-copy`.

## Launcher actions

The launcher's optional Actions are implemented by Mitishell and appear when their tools are installed:

- Screenshots: `grim`, `wl-copy`, and `notify-send`
- Region selection: `slurp` and `hyprpicker`
- Text extraction: Tesseract
- QR scanning: `zbarimg`
- Recording: `gpu-screen-recorder`
- Power profiles: `powerprofilesctl`
- Firmware updates: `fwupdmgr` and one of the terminal options listed above
