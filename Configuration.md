# Configuration

Mitishell reads `$XDG_CONFIG_HOME/mitishell/config.json`. When the file is absent, it uses built-in defaults without creating it.

Every settings change uses the same strict validation as the CLI. Invalid values are rejected rather than partially applied.

## CLI

```bash
mitishell config path
mitishell config validate
mitishell config get bar.outputs
mitishell config set weather.enabled true
mitishell weather location "New York"
mitishell weather location auto
mitishell notifications dnd
mitishell power menu
mitishell settings
mitishell settings audio
mitishell emoji
mitishell launcher
mitishell actions
mitishell capture region
mitishell capture output
mitishell capture text
mitishell record region
mitishell keybinds
mitishell night-light status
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
