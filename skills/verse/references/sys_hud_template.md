---
description: "Any-manager display template — a manager (wallet, XP, shop, inventory) shows a UMG UW_ screen per player and sets its Verse fields on every change; ShowHUD / RemoveHud / Sync; how to replace a template pack's *_canvas_builder with UMG"
metadata:
  order: 34
  label: "Game systems — any manager's display (UMG HUD / shop / inventory)"
  default_enabled: false
  load_condition: "Showing per-player UI for any manager — wallet, XP, shop rows, inventory slots, tabs, progress bars — or replacing a *_canvas_builder"
---

## Any-manager display template (UMG)

The display half of any player feature. The screen is a UMG Widget Blueprint
(`sys_canvas_cookbook` for the tree, `umg_animations` for motion); the manager owns one
instance per player and writes its fields. **No Verse canvas, no `*_canvas_builder`** (`ui`).

| Piece | Owns |
|-------|------|
| `UW_<Feature>_Hud` (UMG) | layout, look, animations, field → widget bindings |
| Manager (`class<unique>` in `game_player.Services`) | the widget instance, `ShowHUD` / `RemoveHud` / `Sync` |
| Device | config on connect, then `ShowHUD` (`sys_architecture`) |

### Manager

```verse
using { /UnrealEngine.com/Temporary/UI }
using { /Verse.org/Simulation }

wallet_manager := class<unique>():
    Message<localizes>(String : string) : message = "{String}"
    var MyAgent : ?agent = false
    var Hud : ?UW_Wallet_Hud = false          # Assets digest name of the widget
    var Coins : int = 0

    ShowHUD<public>(Agent : agent) : void =
        if (not Hud?, Player := player[Agent], PlayerUI := GetPlayerUI[Player]):
            Widget := UW_Wallet_Hud{}
            PlayerUI.AddWidget(Widget, player_ui_slot{ InputMode := ui_input_mode.None })
            set MyAgent = option{Agent}
            set Hud = option{Widget}
            Sync()

    RemoveHud<public>() : void =
        if (Agent := MyAgent?, Player := player[Agent], PlayerUI := GetPlayerUI[Player], Widget := Hud?):
            PlayerUI.RemoveWidget(Widget)
        set Hud = false

    AddCoins<public>(Amount : int) : void =
        set Coins += Amount
        Sync()
        if (Widget := Hud?):
            set Widget.CoinBump = 0           # replay Anim_CoinBump (int field, binding plays on 1)
            set Widget.CoinBump = 1

    Sync() : void =
        if (Widget := Hud?):
            set Widget.CoinsText = Message("{Coins}")
```

Every value change ends in `Sync()`: set fields, never rebuild the widget.

### Shop rows / inventory slots

Fixed rows or slots in the UMG screen with per-row fields (`sys_canvas_cookbook` C, D).
`Sync()` fills row N's fields and sets `IsRow<N>Visible`; the click arrives as
`OnRowClicked(int)` (`sys_custom_buttons`). Buy:

```verse
if (GP := PlayerManager.GetGamePlayer(Agent)?):
    if (GP.Services.EconomyManager.GetCurrency(CurrencyName) >= Price):
        GP.Services.EconomyManager.RemoveCurrency(CurrencyName, Price)
        ItemGranter.GrantItem(Agent)
        Sync()
```

### Template packs that ship a canvas builder

Economy, Progression and Match Timer packs may ship `*_canvas_builder` files. Keep the
manager and its data; do not call the builder's `CreateCanvas` or show its canvas. Make the
`UW_` screen with the same values as fields, swap the manager's HUD calls for the
`ShowHUD` / `Sync` above, and leave the builder file unused (or remove it once nothing
references it).

### Checklist

1. Widget made, fields bound, animations proven (`umg_animations`).
2. Verse built; the widget type is in the Assets digest.
3. One instance per player, `RemoveHud` on leave.
4. Every data change calls `Sync()`.
5. HUD `.None`; anything clickable is a menu (`sys_ui_menus`).
