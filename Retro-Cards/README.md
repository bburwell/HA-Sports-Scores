# Retro Scorecards & Game Tickers

Vintage-scorecard game cards and scrolling score tickers for Home Assistant, driven by **TeamTracker**
sensors, with optional ESPN scoreboard REST sensors for inning / quarter / period score boxes.

Built on top of this repo — **[bburwell/HA-Sports-Scores](https://github.com/bburwell/HA-Sports-Scores)** — and its
existing TeamTracker sensors, ESPN REST sensors and dashboard templates. No extra integration is needed.
See [Credits & what this builds on](#credits--what-this-builds-on) at the bottom.

Everything lives in this **`Retro-Cards/`** folder, except the live sensor changes which are in the repo's `sensors/` files.

| File | What it is |
|---|---|
| `Retro-Cards/dashboard_full.yaml` | Retro Cards dashboard: the three templates + one 4-column *Retro Cards* view — tickers & examples · NHL · NFL · Soccer (2 columns on smaller screens, 1 on phones) |
| `Retro-Cards/dashboard_examples.yaml` | Ready-to-paste dashboard that produces the example pictures |
| `Retro-Cards/templates/retro_scorecard.yaml` | `button_card_templates` → `retro_scorecard` (one card) |
| `Retro-Cards/templates/retro_games.yaml` | `decluttering_templates` → `retro_games` (one card per game) |
| `Retro-Cards/templates/game_ticker.yaml` | `decluttering_templates` → `game_ticker` (scrolling ticker) |
| `Retro-Cards/sensors/scoreboard_sensors.yaml` | Reference copy of the new scoreboard sensors (+ optional college baseball) |
| `Retro-Cards/examples/` | Example screenshots |
| `sensors/nfl_sensors.yaml`, `nba_sensors.yaml`, `nhl_sensors.yaml` | New `NFL Games` + `NFL Games Previous` / `NBA Games` / `NHL Games` sensors (live) |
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
| NFL | `sensor.nfl_games, sensor.nfl_games_previous` | `nfl_sensors.yaml` (new) |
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

- **NFL** — ESPN rejects date ranges for NFL, so it's two sensors: `NFL Games` (this week, default feed) and
  `NFL Games Previous` (last week, requested by week number = current week − 1). List both in `scoreboard:`.
- **NBA / NHL** — yesterday + today

NBA and NHL use `resource_template` with dates, so the range moves forward on every refresh.

### Important settings

- `timeout: 30` — NFL's response is ~250 KB+ and HA's REST default timeout (10 s) can fail, leaving the
  sensor `unknown` with no `events`.
- `scan_interval: 60` — fast enough for live games without hammering ESPN.
- New REST sensors only appear after a **full restart** (YAML reload is not enough).

### Check the sensors

Developer Tools → Template:

```jinja
{{ states.sensor | map(attribute='entity_id') | select('search', '_games') | list }}
NFL: {{ (state_attr('sensor.nfl_games','events') or []) | count }} games this week, {{ (state_attr('sensor.nfl_games_previous','events') or []) | count }} last week
NBA: {{ (state_attr('sensor.nba_games','events') or []) | count }} games
NHL: {{ (state_attr('sensor.nhl_games','events') or []) | count }} games
```

If a sensor shows up as `sensor.nfl_games_2`, an old entity is still registered — delete it in
Settings → Entities or use the `_2` id in `scoreboard:`.

---

## 3. Dashboard

> Just want to see it working? Paste [`dashboard_examples.yaml`](dashboard_examples.yaml) into a new dashboard — see [Examples](#examples).

### Option A — use the whole dashboard

1. Create a new dashboard (Settings → Dashboards → Add dashboard → New dashboard from scratch).
2. Open it → ✏️ Edit → ⋮ → **Raw configuration editor**.
3. Select all, paste `Retro-Cards/dashboard_full.yaml`, **Save**.
4. Hard-refresh the browser (Ctrl+F5).

### Option B — add the templates to an existing dashboard

Raw configuration editor of your dashboard:

1. `button_card_templates:` — top-level key (column 1). Paste the `retro_scorecard:` block from
   `templates/retro_scorecard.yaml` under it.
2. `decluttering_templates:` — paste the `retro_games:` and `game_ticker:` blocks under your existing key,
   at the same 2-space indent as your other templates.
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
    scoreboard: sensor.nfl_games, sensor.nfl_games_previous
```

### Every game in a league — `retro_games`

```yaml
- type: custom:decluttering-card
  template: retro_games
  variables:
    - sport: NFL
    - status: IN,PRE,POST
    - scoreboard: sensor.nfl_games, sensor.nfl_games_previous
```

| Variable | Default | Notes |
|---|---|---|
| `sport` | — | league id (`NFL`, `NBA`, `NHL`, `MLB`, `NCAAF`, `EPL`, `MLS` …), league path for `XXX` leagues (`eng.2`), a sport (`soccer`), or a comma list (`EPL, MLS, CL`) |
| `status` | `IN,PRE,POST` | Any of `IN`, `PRE`, `POST`, comma separated |
| `scoreboard` | `''` | Same as above |
| `title` | `''` | Fixed header text on every card |
| `window_hours` | `0` (no limit) | Only games starting within this many hours of now (before or after). Handy for `PRE` / `POST` in busy leagues, e.g. `24` for soccer or NHL |

One card per game (home team's sensor, so no duplicates), sorted by start time, masonry up to 4 across.

Example — soccer matches in the next 24 hours only:

```yaml
- type: custom:decluttering-card
  template: retro_games
  variables:
    - sport: soccer
    - status: PRE
    - window_hours: 24
```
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

#### Single-sport and custom tickers

Every ticker card can be narrowed with `sports` and/or `leagues_only`, and combined with `state_order`.
Use as many bars as you like — each scrolls on its own.

| Ticker | Variables |
|---|---|
| Soccer only (every league you track) | `sports: [soccer]` |
| Baseball only (MLB + college baseball) | `sports: [baseball]` |
| Football only (NFL + NCAAF) | `sports: [football]` |
| Basketball only (NBA, WNBA, NCAAM, NCAAW) | `sports: [basketball]` |
| Hockey only | `sports: [hockey]` |
| Specific leagues | `leagues_only: [EPL, MLS]` |
| English football pyramid | `leagues_only: [EPL, eng.2, eng.3, eng.4]` |
| Live soccer only | `sports: [soccer]` + `state_order: [IN]` |

```yaml
# Soccer - all leagues
- type: custom:decluttering-card
  template: game_ticker
  variables:
    - title: SOCCER
    - title_color: '#14b8a6'
    - sports: [soccer]

# Baseball - MLB + college baseball
- type: custom:decluttering-card
  template: game_ticker
  variables:
    - title: BASEBALL
    - title_color: '#b91c1c'
    - sports: [baseball]

# Premier League + MLS, live and finals only
- type: custom:decluttering-card
  template: game_ticker
  variables:
    - title: EPL · MLS
    - title_color: '#3d195b'
    - leagues_only: [EPL, MLS]
    - state_order: [IN, POST]

# Live soccer only, with its own empty message
- type: custom:decluttering-card
  template: game_ticker
  variables:
    - title: SOCCER LIVE
    - title_color: '#14b8a6'
    - sports: [soccer]
    - state_order: [IN]
    - empty_text: NO MATCHES ON RIGHT NOW
```

Notes:

- `sports` values are TeamTracker's `sport` attribute: `soccer`, `baseball`, `football`, `basketball`, `hockey`.
- `leagues_only` takes league ids (`NFL`, `EPL`, `MLS`, `LIGA`, `CL` …) or league paths for `XXX` sensors
  (`eng.2`, `ger.2`, `college-baseball`).
- When both are set, a game must match both.
- Leagues that aren't in the template's built-in league list (e.g. EPL, La Liga, Championship, college baseball)
  are shown automatically with a short label (`EPL`, `CHAMP`, `NCAABB`) and the sport's color — on every ticker,
  filtered or not. Set `only_listed: true` in the `game_ticker` template to show only the listed leagues.
- With only 1–2 games a bar doesn't scroll (a scrolling bar needs a second copy of the tiles to loop, which
  would show a single game twice). Change `static_max` in the `game_ticker` template to adjust.
- Leagues that *are* in the built-in list keep their settings — e.g. NCAAF and NCAAM are `ranked_only: true`,
  so a `football` or `basketball` bar shows only college games involving a Top-25 team. Edit `ranked_only` in
  the `game_ticker` template to change that.

---

## 5. What each sport shows

| | Score boxes | Extras |
|---|---|---|
| MLB | Innings + R/H/E | Count, bases, outs, last play, probable / current / W-L-S pitchers, line + over/under (upcoming) |
| NFL / NCAAF | Quarters + OT | Down & distance, last play, game leaders (pass / rush / rec), win probability (live), line + over/under (upcoming) |
| NBA | Quarters + OT | Last play, game leaders, win probability (live), line + over/under (upcoming) |
| NCAAM | Halves + OT | Last play |
| NHL | Periods, OT, SO | Shots on goal, game leaders when ESPN provides them, line + over/under (upcoming) |
| Soccer | — | Shots (on target), possession bar, goals & cards by team (with own goals) |

Canceled / postponed / suspended games show that status instead of a 0–0 final.

### Supported leagues

Anything with a TeamTracker sensor and a home/away opponent works. The card picks its layout from the
sensor's `sport` attribute, so new leagues need no card changes.

| League | TeamTracker sensors in this repo | Score boxes from | Status |
|---|---|---|---|
| NFL | `nfl_sensors.yaml` | `sensor.nfl_games`, `sensor.nfl_games_previous` | ✅ |
| NBA | `nba_sensors.yaml` | `sensor.nba_games` | ✅ |
| NHL | `nhl_sensors.yaml` | `sensor.nhl_games` | ✅ |
| MLB | `mlb_sensors.yaml` | `sensor.mlb_schedule` | ✅ |
| WNBA | `wnba_sensors.yaml` | add a WNBA date-range sensor (same pattern as NBA) | ✅ totals; boxes optional |
| UFL | `ufl_sensors.yaml` | add a UFL date-range sensor | ✅ totals; boxes optional |
| NCAAF | `ncaaf_sensors.yaml` | `sensor.ncaaf_games`, conference sensors | ✅ |
| NCAAM (men's basketball, halves) | `ncaam_sensors.yaml` | conference sensors, e.g. `sensor.ncaam_mountain_west_games` | ✅ |
| NCAAW (women's basketball, quarters) | `ncaaw_sensors.yaml` | conference sensors | ✅ |
| NCAAB (college **baseball**) | none yet — see below | college-baseball date-range sensor | ✅ layout ready, sensors needed |
| Soccer (EPL, MLS, Championship, …) | `soccer_sensors.yaml` | not needed | ✅ |
| Golf, F1, NASCAR | — | — | ❌ no home/away opponent; use the existing cards |

#### College baseball (NCAAB)

`ncaab_sensors.yaml` currently holds the postseason bracket sensors (regionals → CWS) fed by the Python scripts.
For retro cards during the season (mid-February on), add TeamTracker sensors — TeamTracker has no built-in
college-baseball league, so use the custom `XXX` league:

```yaml
- platform: teamtracker
  league_id: XXX
  sport_path: baseball
  league_path: college-baseball
  team_id: SDSU
  name: NCAAB San Diego State Aztecs
```

and a date-range scoreboard for the inning boxes:

```yaml
- platform: rest
  name: NCAAB Games
  unique_id: sensor.ncaab_games_live
  resource_template: >-
    https://site.api.espn.com/apis/site/v2/sports/baseball/college-baseball/scoreboard?limit=200&dates={{ (now() - timedelta(days=1)).strftime('%Y%m%d') }}-{{ now().strftime('%Y%m%d') }}
  scan_interval: 60
  timeout: 30
  value_template: "{{ now() }}"
  json_attributes:
    - events
```

Then `sport: college-baseball` in `retro_games` (or `leagues_only: [college-baseball]` in `game_ticker`,
shown as **NCAABB**) with `scoreboard: sensor.ncaab_games`. Cards get the full baseball layout: innings, R/H/E,
count, bases, outs and pitchers when ESPN provides them.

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

---

## Examples

Each picture below is followed by the **dashboard code that produces it** — paste the cards into a view
(Edit dashboard → Raw configuration editor, under the view's `cards:`). They need the templates from
[section 3](#3-dashboard) in the same dashboard.

*Pictures are rendered from these templates with sample game data (team badges are placeholders — real cards
show ESPN logos). Live, upcoming and final sections show whatever is actually happening at the moment.*

Want them all at once? [`dashboard_examples.yaml`](dashboard_examples.yaml) is a complete dashboard
(templates + one view) with every example on this page.

---

### Live / Up Next / Final tickers

![Live / Up Next / Final tickers](examples/game_tickers.png)

```yaml
- type: vertical-stack
  cards:
    - type: custom:decluttering-card
      template: game_ticker
      variables:
        - title: LIVE
        - title_color: '#dc2626'
        - state_order:
            - IN
        - empty_text: NO LIVE GAMES RIGHT NOW
    - type: custom:decluttering-card
      template: game_ticker
      variables:
        - title: UP NEXT
        - title_color: '#2563eb'
        - state_order:
            - PRE
        - empty_text: NO GAMES IN THE NEXT 18 HOURS
    - type: custom:decluttering-card
      template: game_ticker
      variables:
        - title: FINAL
        - title_color: '#475569'
        - state_order:
            - POST
        - empty_text: NO RECENT FINALS
```

Gold outline = favorite team (SD, SDSU), small number = AP ranking, CLOSE / OT / RED ZONE badges on live games.

---

### Single-sport tickers

![Single-sport tickers](examples/sport_tickers.png)

```yaml
- type: vertical-stack
  cards:
    - type: custom:decluttering-card
      template: game_ticker
      variables:
        - title: SOCCER
        - title_color: '#14b8a6'
        - sports:
            - soccer
    - type: custom:decluttering-card
      template: game_ticker
      variables:
        - title: BASEBALL
        - title_color: '#b91c1c'
        - sports:
            - baseball
    - type: custom:decluttering-card
      template: game_ticker
      variables:
        - title: EPL · MLS
        - title_color: '#3d195b'
        - leagues_only:
            - EPL
            - MLS
        - state_order:
            - IN
            - POST
```

---

### Soccer live — ticker + every live match

![Soccer live](examples/soccer_live.png)

```yaml
- type: vertical-stack
  cards:
    - type: custom:decluttering-card
      template: game_ticker
      variables:
        - title: SOCCER LIVE
        - title_color: '#14b8a6'
        - sports:
            - soccer
        - leagues_only:
            - EPL
            - MLS
            - eng.2
        - state_order:
            - IN
        - empty_text: NO MATCHES ON RIGHT NOW
    - type: markdown
      content: <h1>Soccer Games Live</h1>
    - type: custom:decluttering-card
      template: retro_games
      variables:
        - sport: soccer
        - status: IN
```

Soccer needs no `scoreboard` sensor — shots, possession and goals & cards (by team) come from TeamTracker.

---

### Live games with box scores

![Live retro cards](examples/retro_live.png)

```yaml
- type: custom:layout-card
  layout_type: custom:grid-layout
  layout:
    grid-template-columns: repeat(auto-fill, minmax(380px, 1fr))
    grid-gap: 16px
  cards:
    - type: custom:button-card
      template: retro_scorecard
      entity: sensor.san_diego_padres
      triggers_update:
        - sensor.san_diego_padres
        - sensor.mlb_schedule
      variables:
        scoreboard: sensor.mlb_schedule
    - type: custom:button-card
      template: retro_scorecard
      entity: sensor.los_angeles_chargers
      triggers_update:
        - sensor.los_angeles_chargers
        - sensor.nfl_games
        - sensor.nfl_games_previous
      variables:
        scoreboard: sensor.nfl_games, sensor.nfl_games_previous
```

Every live game in a league instead of picked teams:

```yaml
- type: vertical-stack
  cards:
    - type: markdown
      content: <h1>NFL Games Live</h1>
    - type: custom:decluttering-card
      template: retro_games
      variables:
        - sport: NFL
        - status: IN
        - scoreboard: sensor.nfl_games, sensor.nfl_games_previous
```

---

### NFL game leaders

Finished (and live) NFL cards add a **Game Leaders** box — top passer, rusher and receiver, tagged in their
team's color. The data is ESPN's `competitions[0].leaders` from the same scoreboard sensors as the quarter
boxes, so no extra sensor is needed (NBA / NHL show their leaders the same way when ESPN includes them).

![NFL game leaders](examples/nfl_game_leaders.png)

```yaml
- type: custom:button-card
  template: retro_scorecard
  entity: sensor.seattle_seahawks
  triggers_update:
    - sensor.seattle_seahawks
    - sensor.nfl_games
    - sensor.nfl_games_previous
  variables:
    scoreboard: sensor.nfl_games, sensor.nfl_games_previous
```

---

### Win probability and betting line

Live games show a **Win Probability** bar in the teams' colors; upcoming games show the **Line** and
**Over / Under**. Both come straight from TeamTracker (`team_win_probability`, `opponent_win_probability`,
`odds`, `overunder`) — no extra sensors. The box only appears when ESPN provides the data:

| | Win probability (live) | Line / O-U (upcoming) |
|---|---|---|
| NFL, college football | ✅ | ✅ |
| NBA, WNBA, college basketball | ✅ (most games) | ✅ (most games) |
| NHL, MLB | — | ✅ usually |
| Soccer | — | sometimes, by league |

(TeamTracker reports 0.0 / 0.0 when ESPN has no win probability; the card treats that as missing.)

![Win probability and line](examples/win_probability_odds.png)

```yaml
- type: custom:button-card
  template: retro_scorecard
  entity: sensor.los_angeles_chargers
  triggers_update:
    - sensor.los_angeles_chargers
    - sensor.nfl_games
    - sensor.nfl_games_previous
  variables:
    scoreboard: sensor.nfl_games, sensor.nfl_games_previous
```

---

### Completed games with box scores

![Completed retro cards](examples/retro_final.png)

```yaml
- type: custom:layout-card
  layout_type: custom:grid-layout
  layout:
    grid-template-columns: repeat(auto-fill, minmax(380px, 1fr))
    grid-gap: 16px
  cards:
    - type: custom:button-card
      template: retro_scorecard
      entity: sensor.miami_heat
      triggers_update:
        - sensor.miami_heat
        - sensor.nba_games
      variables:
        scoreboard: sensor.nba_games
    - type: custom:button-card
      template: retro_scorecard
      entity: sensor.anaheim_ducks
      triggers_update:
        - sensor.anaheim_ducks
        - sensor.nhl_games
      variables:
        scoreboard: sensor.nhl_games
```

Every final in a league:

```yaml
- type: vertical-stack
  cards:
    - type: markdown
      content: <h1>NBA Games Completed</h1>
    - type: custom:decluttering-card
      template: retro_games
      variables:
        - sport: NBA
        - status: POST
        - scoreboard: sensor.nba_games
    - type: markdown
      content: <h1>NHL Games Completed</h1>
    - type: custom:decluttering-card
      template: retro_games
      variables:
        - sport: NHL
        - status: POST
        - scoreboard: sensor.nhl_games
```

---

## Credits & what this builds on

**[bburwell/HA-Sports-Scores](https://github.com/bburwell/HA-Sports-Scores)** (this repo) is the foundation:

- **TeamTracker sensors** for every team in `sensors/*.yaml` — the data source for every card and ticker.
- **ESPN REST scoreboard sensors** instead of large templates (see the main README) — `sensor.mlb_schedule`,
  `sensor.ncaaf_games`, the NCAAF/NCAAM conference sensors, and the pattern the new NFL/NBA/NHL date-range
  sensors follow.
- **`game_stats` decluttering template** — its auto-entities loop over `integration_entities('teamtracker')`
  (home team only, filtered by league and status, excluding `*team_tracker*`) is the basis for `retro_games`
  and the ticker's game selection.
- **`sensor.nfl_red_zone`** template sensor (`Template/template.yaml`) — drives the red-zone glow and badge.
- **Live / Coming-up / Completed** dashboard layout from `Dashboards/Sports_US_Professional`.
- The marquee tickers in the existing dashboards, which the scrolling `game_ticker` replaces.

Also built on / inspired by:

- Kbrown's original [Sports Standings and Scores](https://community.home-assistant.io/t/sports-standings-and-scores/547094) community project
- [vasqued2/ha-teamtracker](https://github.com/vasqued2/ha-teamtracker) — TeamTracker integration
- [LiquidFXX/sports-ticker](https://github.com/LiquidFXX/sports-ticker) — inspiration for the retro card and
  ticker look (no code copied; these cards are rebuilt for TeamTracker + REST sensors)
- [button-card](https://github.com/custom-cards/button-card), [decluttering-card](https://github.com/custom-cards/decluttering-card),
  [auto-entities](https://github.com/thomasloven/lovelace-auto-entities), [layout-card](https://github.com/thomasloven/lovelace-layout-card)

