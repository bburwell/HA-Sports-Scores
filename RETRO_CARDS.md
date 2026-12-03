# Retro Scorecards & Game Tickers

Vintage-scorecard game cards and scrolling score tickers for Home Assistant, driven by **TeamTracker**
sensors, with optional ESPN scoreboard REST sensors for inning / quarter / period score boxes.

Inspired by the retro card and ticker in [LiquidFXX/sports-ticker](https://github.com/LiquidFXX/sports-ticker),
rebuilt to run on the TeamTracker sensors and ESPN REST sensors already in this repo — no extra integration needed.

| File | What it is |
|---|---|
| `Dashboards/Sports_Retro_Cards_and_Tickers` | Full raw dashboard config (templates + all views) |
| `Dashboards/Retro Card Templates/retro_scorecard.yaml` | `button_card_templates` → `retro_scorecard` (one card) |
| `Dashboards/Retro Card Templates/retro_games.yaml` | `decluttering_templates` → `retro_games` (one card per game) |
| `Dashboards/Retro Card Templates/game_ticker.yaml` | `decluttering_templates` → `game_ticker` (scrolling ticker) |
| `sensors/nfl_sensors.yaml`, `nba_sensors.yaml`, `nhl_sensors.yaml` | New `NFL Games` / `NBA Games` / `NHL Games` scoreboard sensors |
| `sensors/ncaaf_sensors.yaml` | `timeout: 30` added to `NCAAf Games` and `NCAAf Mountain West Games` |

---

## 1. Prerequisites (HACS)

Frontend cards:

- [button-card](https://github.com/custom-cards/button-card)
- [decluttering-card](https://github.com/custom-cards/decluttering-card)
- [auto-entities](https://github.com/thomasloven/lovelace-auto-entities)
- [layout-card](https://github.com/thomasloven/lovelace-layout-card)

Integration:

- [TeamTracker](https://github.com/vasqued2/ha-teamtracker) — one sensor per team (already set up in the `sensors/*.yaml` files)

card-mod is **not** required for these cards.

---

## 2. Sensors

### What TeamTracker provides (no extra sensors needed)

Teams, logos, colors, records, rankings, score, status (`PRE` / `IN` / `POST`), clock, inning/quarter, count,
runners on base, outs, possession, down & distance, last play, venue, TV, plus soccer shots, possession and
the goals & cards timeline, and NHL shots on goal.

### What needs an ESPN scoreboard sensor

TeamTracker only keeps the **total** score. The score boxes (runs by inning with R/H/E, points by quarter,
goals by period) and MLB pitchers come from ESPN's scoreboard `events`, so those sports need a REST sensor:

| Sport | `scoreboard:` value | Sensor file |
|---|---|---|
| NFL | `sensor.nfl_games` | `nfl_sensors.yaml` (new) |
| NBA | `sensor.nba_games` | `nba_sensors.yaml` (new) |
| NHL | `sensor.nhl_games` | `nhl_sensors.yaml` (new) |
| MLB | `sensor.mlb_schedule` | `mlb_sensors.yaml` (existing — set `scan_interval: 60` in season) |
| NCAAF | `sensor.ncaaf_games, sensor.ncaaf_mountain_west_games` | `ncaaf_sensors.yaml` (existing) |
| NCAAM | `sensor.ncaam_mountain_west_games` (+ other conference sensors) | `ncaam_sensors.yaml` (existing) |
| Soccer (all leagues) | *none* | — |

### Why the new sensors use a date range

ESPN's default scoreboard rolls over to the next day (NBA/NHL) or next week (NFL). TeamTracker keeps showing a
team's last final until its next game, so a plain scoreboard sensor would no longer contain that game and the
score boxes disappear. The new sensors request a date range instead:

- **NFL** — last 8 days + next 7 (last week's finals and this week's games)
- **NBA / NHL** — yesterday + today

They use `resource_template`, so the range moves forward on every refresh.

### Important settings

- `timeout: 30` — NFL's response is ~250 KB+ and HA's REST default timeout (10 s) can fail, leaving the
  sensor `unknown` with no `events`.
- `scan_interval: 60` — fast enough for live games without hammering ESPN.
- New REST sensors only appear after a **full restart** (YAML reload is not enough).

### Check the sensors

Developer Tools → Template:

```jinja
{{ states.sensor | map(attribute='entity_id') | select('search', '_games') | list }}
NFL: {{ (state_attr('sensor.nfl_games','events') or []) | count }} games
NBA: {{ (state_attr('sensor.nba_games','events') or []) | count }} games
NHL: {{ (state_attr('sensor.nhl_games','events') or []) | count }} games
```

If a sensor shows up as `sensor.nfl_games_2`, an old entity is still registered — delete it in
Settings → Entities or use the `_2` id in `scoreboard:`.

---

## 3. Dashboard

### Option A — use the whole dashboard

1. Create a new dashboard (Settings → Dashboards → Add dashboard → New dashboard from scratch).
2. Open it → ✏️ Edit → ⋮ → **Raw configuration editor**.
3. Select all, paste `Dashboards/Sports_Retro_Cards_and_Tickers`, **Save**.
4. Hard-refresh the browser (Ctrl+F5).

### Option B — add the templates to an existing dashboard

Raw configuration editor of your dashboard:

1. `button_card_templates:` — top-level key (column 1). Paste the `retro_scorecard:` block from
   `retro_scorecard.yaml` under it.
2. `decluttering_templates:` — paste the `retro_games:` and `game_ticker:` blocks under your existing key,
   at the same 2-space indent as your other templates (e.g. `game_stats`).
3. Never repeat a top-level key — one `decluttering_templates:`, one `button_card_templates:`, then `views:`.

> **Indentation gotcha:** the card code lives in `[[[ ... ]]]` blocks. If any extra line (even a comment) ends
> up indented inside that block, button-card shows the code as text instead of running it.

Templates only exist on the dashboard where they are defined — add them to each dashboard that uses them.

---

## 4. Using the cards

### One team — `retro_scorecard`

```yaml
- type: custom:button-card
  template: retro_scorecard
  entity: sensor.san_diego_padres
  triggers_update: [sensor.san_diego_padres, sensor.mlb_schedule]
  variables:
    scoreboard: sensor.mlb_schedule
```

| Variable | Default | Notes |
|---|---|---|
| `scoreboard` | `''` | One or more scoreboard sensors, comma separated. Leave out for TeamTracker-only |
| `title` | team name + sport | e.g. `SAN DIEGO STATE FOOTBALL` |
| `color` / `color2` | team colors | Hex override for header / stripe |
| `paper` / `ink` | `#f6ecd2` / `#1d2a3a` | Card background / text |

Add the scoreboard sensor to `triggers_update` so the score boxes refresh live.

**Rotate mode** — one card that cycles through games:

```yaml
- type: custom:button-card
  template: retro_scorecard
  update_interval: 8
  tap_action:
    action: none
  variables:
    cycle_league: NFL          # or cycle_entities: [sensor.a, sensor.b]
    cycle_seconds: 8           # keep equal to update_interval
    cycle_status: [IN, PRE, POST]
    scoreboard: sensor.nfl_games
```

### Every game in a league — `retro_games`

```yaml
- type: custom:decluttering-card
  template: retro_games
  variables:
    - sport: NFL
    - status: IN,PRE,POST
    - scoreboard: sensor.nfl_games
```

| Variable | Default | Notes |
|---|---|---|
| `sport` | — | league id (`NFL`, `NBA`, `NHL`, `MLB`, `NCAAF`, `EPL`, `MLS` …), league path for `XXX` leagues (`eng.2`), a sport (`soccer`), or a comma list (`EPL, MLS, CL`) |
| `status` | `IN,PRE,POST` | Any of `IN`, `PRE`, `POST`, comma separated |
| `scoreboard` | `''` | Same as above |
| `title` | `''` | Fixed header text on every card |

One card per game (home team's sensor, so no duplicates), sorted by start time, masonry up to 4 across.
Teams on a bye (`BYE`) are not shown. Use a panel view or full-width grid column so cards can spread out.

Common soccer league ids: `EPL`, `LIGA`, `SERA`, `BUND`, `LIG1`, `CL`, `MLS`, `NWSL`, `WC`;
`XXX` league paths: `eng.2` Championship, `eng.3` League One, `eng.4` League Two, `eng.5` National League, `ger.2` 2. Bundesliga.

### Scrolling ticker — `game_ticker`

```yaml
- type: custom:decluttering-card
  template: game_ticker
  variables:
    - title: LIVE
    - title_color: '#dc2626'
    - state_order: [IN]
    - empty_text: NO LIVE GAMES RIGHT NOW
```

| Variable | Default | Notes |
|---|---|---|
| `title` / `title_color` | none / `#334155` | Label on the left of the bar |
| `state_order` | `[IN, PRE, POST]` | Which games, and their order |
| `sports` | `[]` (all) | e.g. `[soccer]`, `[hockey]` |
| `leagues_only` | `[]` (all) | e.g. `[EPL, MLS, eng.2]` |
| `empty_text` | `NO GAMES IN THE CURRENT WINDOW` | Shown when nothing matches |

The league list, favorites (gold outline), time windows (upcoming within 18 h, finals within 14 h), scroll speed
and theme are set inside the `game_ticker` template so every ticker shares them. Live tiles show bases/outs
(MLB), possession + down & distance and a red-zone glow from `sensor.nfl_red_zone` (NFL), and CLOSE / OT / EXTRAS badges.

---

## 5. What each sport shows

| | Score boxes | Extras |
|---|---|---|
| MLB | Innings + R/H/E | Count, bases, outs, last play, probable / current / W-L-S pitchers |
| NFL / NCAAF | Quarters + OT | Down & distance, last play |
| NBA | Quarters + OT | Last play |
| NCAAM | Halves + OT | Last play |
| NHL | Periods, OT, SO | Shots on goal |
| Soccer | — | Shots (on target), possession bar, goals & cards by team (with own goals) |

Canceled / postponed / suspended games show that status instead of a 0–0 final.

---

## 6. Troubleshooting

| Symptom | Fix |
|---|---|
| Card shows its code as text | `[[[ ... ]]]` block broken by indentation — re-paste the template |
| `ButtonCardJSTemplateError: Identifier 'html' has already been declared` | Old ticker version — re-paste `game_ticker` |
| Faded line *score boxes: sensor.x not found* | Sensor missing / wrong id — full restart, check entity id |
| *… has no events attribute* | REST call failing — add `timeout: 30`, check Settings → System → Logs |
| *game not in sensor.x (N games there)* | Scoreboard rolled past that game — use the date-range sensors above |
| Template changes don't show | Hard-refresh (Ctrl+F5) |

---

## Data flow

```
ESPN site API ──► TeamTracker (per team) ─────────┐
       │                                          ├──► retro_scorecard / retro_games / game_ticker
       └──► REST scoreboard sensors (events) ─────┘        (score boxes + pitchers only)
```
