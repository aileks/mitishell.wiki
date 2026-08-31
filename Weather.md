# Weather

Weather is opt-in. When enabled, Mitishell sends either a configured place name or an automatic-location request to [wttr.in](https://wttr.in/) and caches the last successful three-day forecast.

Automatic mode allows wttr.in to infer a rough location from the request's network address. A manual place avoids the automatic-location request but still sends the saved place text to wttr.in.

## Configure a location

```bash
mitishell weather location "New York"
mitishell weather location auto
```

You can also use the shared location editor in the weather popover and Settings > System.

`weather.location` stores the manual query. An empty value selects automatic detection. `weather.units` accepts `auto`, `celsius`, or `fahrenheit`. Auto follows the locale's measurement region.

Cached data is reused only when the place query and unit system match.
