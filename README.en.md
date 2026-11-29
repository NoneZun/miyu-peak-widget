# Cost table

> The code was written by AI; the requirements and the verification are Zun's.

A Miyu widget: shows whether DeepSeek is in the peak or off-peak window, when the next switch is, the account balance, and **how many tokens this session used and what it cost**.

English | [简体中文](README.md)

The cost is not read back from what the core recorded — it is worked out from each request's own timestamp at whichever rate applied then. So the number stays right even when the core prices everything at a single rate.

```
Window   Off-peak · ¥48.26
Switch   3h 14m · tomorrow 09:00
Session  83.3M tok · ¥2.44
check this file   422.6k tok · ¥0.0110
then that one     421.5k tok · ¥0.0113
```

## Why this exists

DeepSeek's API has been time-of-day priced since August: Beijing time 09:00–12:00 and 14:00–18:00 on workdays are peak, everything else and the weekends are half price. The core books every request at one rate, so off-peak spending comes out high and peak spending comes out low.

dsh has community plugins that do this; Miyu did not. Hence this widget: it multiplies the prices itself from the session events the core already emits, without touching the core or the books it already wrote.

## How it works

- Subscribes to `model.called` on the session event stream; every model request carries its usage and timestamp.
- The requests of one turn (tools, advisor calls) are added up into a single "last turn" / "turn before" figure.
- Peak rule: Beijing time 09:00–12:00 and 14:00–18:00 on workdays are peak; all other times and weekends are off-peak. Public holidays and make-up workdays follow [holiday-cn](https://github.com/NateScarlet/holiday-cn), fetched once a day.
- The price table is fetched from the [official DeepSeek pricing page](https://api-docs.deepseek.com/zh-cn/quick_start/pricing) every six hours; if the fetch fails the last known prices stay, with a built-in set as fallback.
- The time left until the switch is computed once when you open a session, then the widget sleeps until the switch itself — no polling.

## Settings

- **Window and balance** share one line: peak or off-peak, then the balance (DeepSeek's own API only).

- **Recent turns** (`recent`, integer 0–10, default 2): how many turns to list with their cost; 0 hides them. From the third one on, the label is the time it ran.

## Install

```sh
miyu pkg install peak-widget
```

Or from this folder: `miyu pkg install ./peak-widget`.

Installation asks for two capabilities:

- `widgets`: to put this block on the interface.
- `events.read`: to read each request's usage from the session.

## Requirements

- Python 3 (the first line is `#!/usr/bin/env python3`; Linux and macOS both fine).
- The core's widget support (protocol 1).

## DeepSeek only

Requests to other providers are skipped rather than guessed at. Model names recognised are `deepseek-flash` and `deepseek-v4-pro`; add a line to `PRICES` for new ones.

## Where it shows up

A widget can go in four places: the home screen, the sidebar, the status bar, or a full page. This one uses the sidebar. In the web interface the sidebar lives in the right column's Panel page, so you have to open that to see it.

## License

MIT.
