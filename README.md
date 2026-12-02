# Name Roulette

Local Python name wheel with system-random picks, colourful slices and a
dedicated cooldown space. Names and preferences stay on your machine.

## Run (Windows)

Install [uv](https://docs.astral.sh/uv/getting-started/installation/), then run
from this folder:

```powershell
uv run roulette.py
```

uv automatically prepares Python 3.13, the ignored `.venv` and dependencies
from `uv.lock`; no activation or separate install step needed. Tkinter is
required and included in uv's managed Windows Python. On Linux, your Python
installation may need the system Tk package.

VS Code: **Terminal > Run Task > Run roulette**.

## Randomness

Picks use Python's `secrets` module, backed by operating-system randomness.
No API key or network connection is needed.

## Names and cooldown

- Add one name per line; remove unwanted names or disable them without deleting.
- Each winner moves into **Cooldown** for the next **three completed spins**.
  Remaining turns appear beside their name.
- **Return to wheel** clears that person's cooldown immediately.
- **Send to cooldown** moves any selected name out of the wheel for three turns,
  without requiring a win. You can return them whenever you choose.
- Manually disabled names stay disabled until enabled.
- Failed or blocked spins do not advance cooldowns. If everyone is cooling
  down or disabled, return or enable someone before spinning.
- **Test run** spins without saving a winner or changing cooldowns.
- Spin duration sets animation time in seconds (default: 3; decimals allowed);
  colour scheme changes slice colours.
- Winners get a short confetti animation after the spin. Uncheck **Celebrate
  winner** to disable it for this session; on Windows it defaults off when
  system animations are disabled.

Preferences save to ignored `prefs.yml` beside the script: names, enabled
state, cooldowns, duration, colour scheme, last run and last winner. The result
is saved before its animation, so closing during animation does not lose it.
Invalid preferences are reported rather than silently replaced; repair or move
the file to reset. Existing `prefs.yaml` files remain supported when no
`prefs.yml` exists. Do not run multiple instances against the same preferences.

## Checks

```powershell
uv run python -m unittest -v
```

Tests do not use network services.
