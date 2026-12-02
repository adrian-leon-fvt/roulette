# Help: randomness and setup

## Start the application

Install [uv](https://docs.astral.sh/uv/getting-started/installation/), then run
from this folder:

```powershell
uv run roulette.py
```

uv prepares Python and dependencies automatically; no virtual-environment
activation needed. See [README.md](README.md) for platform requirements.

Add names, enable those participating, choose spin duration in seconds and
colours, then spin. Duration defaults to 3 seconds and accepts decimals.
Winners sit in **Cooldown** for seven subsequent completed spins.
**Return to wheel** puts someone back immediately and clears their counter.
Select anyone in Names and choose **Send to cooldown** to start a seven-turn
cooldown manually, without picking them as a winner.
If no one can participate, enable or return someone; blocked spins do not
count as turns.
**Test run** spins without saving a winner or changing cooldowns.
Uncheck **Celebrate winner** to turn off the post-spin animation for this
session. On Windows, it starts disabled if system animations are disabled.

## Randomness

Spins use Python's `secrets` module and operating-system randomness. No API
key or network connection is needed. Earlier results retain their saved source.

## Preferences

`prefs.yml` beside the script holds names, enabled states, cooldown counters,
duration, colours, last run and last winner. It and dependencies are excluded
from Git. Close the application before editing this file. Keep only one
instance running against it.

Existing `prefs.yaml` files are used when no `prefs.yml` exists.
To reset, close the app and move either preferences file elsewhere. Invalid
preferences produce an error instead of being overwritten.
