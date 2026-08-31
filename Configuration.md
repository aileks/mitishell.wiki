# Configuration

Mitishell reads `$XDG_CONFIG_HOME/mitishell/config.json`. When the file is absent, it uses built-in defaults without creating it.

Every settings change uses the same strict validation as the CLI. Invalid values are rejected rather than partially applied.

## CLI

```bash
Usage: mitishell <command>

  ping                              check the running shell
  reload                            reload the shell
  doctor                            run environment checks
  config path|validate|get|set      manage the config file
  weather location <place...|auto>  set the weather location
  settings [page]                   toggle Settings, optionally on a page
  network                           open the network settings page
  bluetooth                         open the bluetooth settings page
  osd [flags]                       show a custom OSD
  reminder [minutes|list|clear]     manage reminders
  night-light on|off|toggle|status  control the night light
  emoji                             toggle the emoji picker
  clipboard                         open the clipboard history view
  launcher                          toggle the application launcher
  actions                           open the Actions menu
  capture <region|window|output|text|qr>
                                    capture a screenshot, text, or QR code
  record <region|output|stop>       start or stop a screen recording
  keybinds                          toggle the keybind viewer
  volume up|down|mute|set <0-150>   control the volume
  mic up|down|mute|set <0-150>      control the microphone
  brightness up|down|set <0-100>    control the brightness
  notifications dnd                 toggle do not disturb
  power menu                        open the power menu
  help                              show this help
  version                           show the version
```

When using a development checkout, prefix commands with `bin/` and set `MITISHELL_QS_PATH` to the repository's `shell` directory.

## Bar layout

`bar.layout` stores the built-in widgets assigned to the bar's `left`, `center`, `right`, and `hidden` sections. A widget can appear once, and the center accepts at most three. Drag widgets directly on the bar or arrange them in Settings > System. Responsive overflow never changes the saved layout.

Version 1 configurations are migrated in memory and remain untouched until the next persistent configuration change writes version 2.

The default layout keeps Audio and Bluetooth separate. It groups Wi-Fi, brightness, do-not-disturb, night light, and reminder access behind one Quick Settings cog. A separate Network widget remains available in bar configuration and defaults to Hidden. Brightness also appears in Settings > Display. The compact reminder indicator appears only while a reminder is active.

## Clock and calendar

The clock defaults to 24-hour time. Right-click its bar label to cycle persisted 24-hour, 12-hour, and seconds variants.

- `clock.showDate` controls the date in the clock widget.
- `clock.timezones` configures additional time zones.
- `calendar.showWeekNumbers` controls calendar week numbers.

## Fonts

`font.family` selects the standard font family for labels and titles. An empty value follows the system UI font.

`font.monoFamily` selects the monospace family for data text and icons. An empty value keeps the shipped AdwaitaMono Nerd Font Propo. Monospace values must be Nerd Font families because shell icons use Nerd Font glyphs.

Settings > System provides both font pickers. Invalid values use the same validation and error handling as every other configuration key.

Weather configuration and its privacy behavior are covered on the [Weather](Weather) page.
