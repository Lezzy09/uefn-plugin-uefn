---
description: "Per-player HUD management — a [player]UW_ widget map, add/remove/refresh, input modes, live updates through Verse fields, showing to players already in, cleanup on leave; UMG only, never a Verse canvas"
metadata:
  order: 30
  label: "Game systems — per-player HUD management"
  default_enabled: false
  load_condition: "Managing on-screen HUD across many players — showing/hiding/updating widgets per player, input modes, or live-updating text/bars"
---

## Per-player HUD management

HUDs are UMG widgets (`ui` — never a Verse canvas), one instance per player, updated by
setting their Verse fields. Kit project: kit screens and kit toasts (`verse_ui_kit`).

### Get a player's UI

```verse
using { /UnrealEngine.com/Temporary/UI }
using { /Verse.org/Simulation }

if (Player := player[Agent], PlayerUI := GetPlayerUI[Player]):
    PlayerUI.AddWidget(Hud, player_ui_slot{ InputMode := ui_input_mode.None })
```

| `ui_input_mode` | Use |
|-----------------|-----|
| `.None` | pure HUD — never steals input (scoreboards, timers, bars) |
| `.All` | menus that need clicks; remove them when done |

### Track widgets per player

```verse
var Huds : [player]UW_Match_Hud = map{}

ShowFor<public>(Player : player) : void =
    if (not Huds[Player], PlayerUI := GetPlayerUI[Player]):
        Hud := UW_Match_Hud{}
        PlayerUI.AddWidget(Hud, player_ui_slot{ InputMode := ui_input_mode.None })
        if (set Huds[Player] = Hud) {}

RemoveFor<public>(Player : player) : void =
    if (PlayerUI := GetPlayerUI[Player], Hud := Huds[Player]):
        PlayerUI.RemoveWidget(Hud)
    var Kept : [player]UW_Match_Hud = map{}
    for (P -> H : Huds, P <> Player):
        if (set Kept[P] = H) {}
    set Huds = Kept
```

Remove on leave (player-removed event) or the map leaks. One shared instance shows the
last writer's values to everyone.

### Updating

Set fields; the bindings and animations do the rest. Never remove and re-add a widget to
refresh it.

```verse
if (Hud := Huds[Player]):
    set Hud.TimerText = Message("{Seconds}")
    set Hud.ScoreText = Message("{Score}")
    set Hud.HealthPct = Pct                  # float bound to a bar (sys_canvas_cookbook E)
    set Hud.ScoreBump = 0                    # replay a bump animation
    set Hud.ScoreBump = 1
```

Refresh everyone: `for (P -> H : Huds): Sync(P, H)`. Only write a field when its shown value
changes (a timer writes once per second, not per tick).

### Where HUD state lives

- **Per-player HUD** (level bar, wallet, personal timer, bag): the player's manager in
  `game_player.Services` owns the widget (`sys_hud_template`).
- **Shared HUD** (round timer, leaderboard): one manager with the `[player]UW_` map pushes
  the same values to every viewer.

### Players already in

```verse
OnBegin<override>()<suspends> : void =
    Manager.SubscribePlayerConnected(OnPlayerJoined)
    for (Player : GetPlayspace().GetPlayers()):
        ShowFor(Player)
```

### Gotchas

- `GetPlayerUI[]`, `player[Agent]` and map reads are failable — guard each.
- A new field is in Verse only after the Assets digest regenerates (build twice).
- `.None` for HUD so input is never trapped.
