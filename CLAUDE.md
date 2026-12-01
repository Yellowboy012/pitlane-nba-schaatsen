# Pitlane – maintenance guide

Pitlane is a single static page (`index.html`) with a motorsport calendar plus
pages for long-track speed skating (Schaatsen) and the NBA. All UI text is
Dutch. Every push to `main` is deployed to production by Netlify
(site `pitlane-nba-schaatsen`) within a minute; there is no build step.

The owner has no technical background. Keep changes small, never redesign
anything during a data update, and report back in plain Dutch.

## Where the data lives (all inline in the `<script>` of index.html)

| Block | What it holds | Format |
|---|---|---|
| `R26`, `R27` | Motorsport events 2026 / 2027 | template string, one line per event: `CAT\|name\|place\|MMDD start\|MMDD end\|extra` |
| `T` | Exact 2026 session times (non-F1) | `'name':'MMDD HH:MM Session\|...'` in Dutch time |
| `NOTES`, `NOTES27` | Short remarks per event | `'name':'text'` |
| `NBR` | Extra Nürburgring events | `[type,name,place,'MMDD','MMDD']` per year |
| `SKE` | Skating calendar (all disciplines) | `[cat,name,place,'YYYY-MM-DD','YYYY-MM-DD',info]` |
| `SKD` | Long-track programme per event (keyed by the SKE name) | `days:[[date, window, [[time, race, note], ...]], ...]` |
| `NBS` | NBA schedule (official, from August) | one line per day |

Categories in `R26`/`R27`: F1, WEC, LM, GT3, END, INDY, MOTO, WRC, NASC, DTM, TCR.
`extra`: `s` sprint weekend, `b` Saturday race, `n` race day only, `qMMDD` qualifying day.

## What updates itself – do not edit by hand

- F1 session times, results and standings: fetched live from the Jolpica API.
- NBA: played games drop off automatically; the next 14 days are synced from ESPN.

## Weekly update checklist

1. **Long-track skating (most important).** For every `SKD` event that is
   upcoming, look for the published programme: start time per race, in
   Dutch time (Europe/Amsterdam). Good sources: schaatsen.nl, thialf.nl, isu.org /
   isu-skating.com, nos.nl, schaatsgekkies.nl. Fill `days` and replace
   `'tijd volgt'` gaps (empty time strings) once exact times are known. Add the
   TV channel to `tv` when announced. Convert foreign local times to Dutch time.
   **Schedule only: do not add results or podiums** (the owner asked for this).
2. **Motorsport calendars.** Check for date changes, cancellations or newly
   announced 2027 dates in WEC, MotoGP, IndyCar, WRC, NASCAR, DTM, TCR, GT3 and
   the 24-hour races, and update `R26`/`R27`/`NBR`. Add exact non-F1 session
   times for the coming two weeks to `T` when published.
3. Only change something when a reliable source confirms it. If two sources
   disagree, keep the existing value and mention it in the report.

## Before pushing

```bash
python3 -c "
import re;h=open('index.html',encoding='utf8').read()
open('/tmp/pl.js','w').write(h.split('<script>')[1].split('</script>')[0])"
node --check /tmp/pl.js
```

The check must pass. Do not push a broken page. Code comments stay in English
and only explain non-obvious parts.

Commit on `main` with a short message describing the data that changed, then
`git push origin main`. If nothing changed, do not commit.
