# Night light and reminders

## Night light

Mitishell reads and changes the live state of an already-running `hyprsunset`. It does not start, supervise, or persist configuration for that outside tool. The control remains hidden when `hyprsunset` is not running.

Enabling night light sets the live color temperature to 4800 K. Settings > Overview shows the current state and polls frequently while Settings is open. Successful changes show an OSD on the focused output.

```bash
mitishell night-light on
mitishell night-light off
mitishell night-light toggle
mitishell night-light status
```

`status` prints `on <kelvin> K` or `off <kelvin> K`. Commands fail without starting anything when `hyprsunset` is absent or stopped.

## Reminders

`mitishell reminder` opens the centered review-and-create overlay on the focused output. The CLI can also schedule, list, and clear timers:

```bash
mitishell reminder 10
mitishell reminder 25 Check the oven
mitishell reminder list
mitishell reminder clear
```

Messages are optional. An omitted message becomes `Your N minutes are up`.

Reminder access remains in the bar's status group. Active reminders appear in a bounded quick popover and can be cancelled individually in the overlay. Scheduling and cancellation use a pink OSD rather than adding history entries.

Timers are transient user-systemd units. Their private metadata lives under `$XDG_RUNTIME_DIR/mitishell/reminders`, so active and pending reminders end with the login session and do not survive logout or reboot.

Fired reminders become normal-urgency Mitishell notifications. They bypass do-not-disturb and remain in notification history. If the notification server is absent when a timer fires, Mitishell retains delivery until the server returns during the same login.
