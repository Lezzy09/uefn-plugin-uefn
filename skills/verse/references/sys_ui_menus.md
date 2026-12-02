---
description: "Interactive UI menus — UMG UW_ screens (Verse UI Kit first): modals, shops, collect popups, tabbed menus with ui_input_mode.All, pop-in / pop-out animation from a field, open/close, Back, focus, one shared click event; never a Verse canvas"
metadata:
  order: 37
  label: "Game systems — UI menus & modals (UMG)"
  default_enabled: false
  load_condition: "Building interactive UI — shops, collect popups, pickers, tabbed menus with button clicks and ui_input_mode.All"
---

## UI menus & modals

Menus are UMG screens: kit composites first (`verse_ui_kit`), otherwise the cookbook trees
(`sys_canvas_cookbook` B, C, F). Buttons: `sys_custom_buttons`. Motion:
`umg_animations`. Never a Verse canvas (`ui`).

### Modal recipe

1. Widget `UW_Shop_Popup`: dim image, panel, Custom Buttons; fields `PopupState` (float,
   default 1.0), text fields, `OnChoice` (`event(int)`).
2. `Anim_PopIn` (pop-in preset) and `Anim_DimIn`, played forward at `PopupState` 1.0 and
   reverse at 2.0. Desired Focus Widget = the confirm button.
3. Verse open / close:

```verse
using { /UnrealEngine.com/Temporary/UI }
using { /Verse.org/Simulation }

var Open : [player]UW_Shop_Popup = map{}

OpenMenu(Player : player) : void =
    if (not Open[Player], PlayerUI := GetPlayerUI[Player]):
        Popup := UW_Shop_Popup{}
        PlayerUI.AddWidget(Popup, player_ui_slot{ InputMode := ui_input_mode.All })
        if (set Open[Player] = Popup) {}
        spawn{ WatchChoice(Player, Popup) }
        # kit: Helper.FocusWidgetForPlayer(Player, Popup) — focus after it is on screen

WatchChoice(Player : player, Popup : UW_Shop_Popup)<suspends> : void =
    Choice := Popup.OnChoice.Await()                  # event(int): 1 confirm, 2 cancel
    HandleChoice(Player, Choice)
    CloseMenu(Player)

CloseMenu(Player : player)<suspends> : void =
    if (Popup := Open[Player], PlayerUI := GetPlayerUI[Player]):
        set Popup.PopupState = 2.0                    # play the pop-out
        Sleep(0.2)
        PlayerUI.RemoveWidget(Popup)
        var Kept : [player]UW_Shop_Popup = map{}
        for (P -> W : Open, P <> Player):
            if (set Kept[P] = W) {}
        set Open = Kept
```

Await works on every build; with the kit, `Helper.SubscribeToEvent(Player, Popup.OnChoice, Handler)`
is the same thing. Cancel subscriptions on close.

Never leave a `.All` widget up after the menu is done — the player stays trapped.
A screen with nothing focusable uses `.None`.

**Back closes the menu**: kit `UW_Shared_CloseButton`, or the Back input event through the
kit helper (`verse_ui_kit` Input, `umg_navigation`).

### Shop

Fixed offer rows with per-row fields, paging, one `OnRowClicked(int)`
(`umg_recipes` 4). Buy: `GetGamePlayer` → `EconomyManager` check / charge → granter →
`Sync()` (`sys_hud_template`).

### Collect / offline popup

Earned amount in a text field; Collect credits `EconomyManager`, then `CloseMenu`
(`sys_generators` offline section). Do not auto-grant when the design wants the click.

### Tabs

`ActiveTab` int bound to the `WidgetSwitcher`, `TabAnim` replays `Anim_TabIn`, refocus the
new page after each change (`umg_navigation`).

### HUD vs menu

| | HUD (`sys_hud`) | Menu (this page) |
|--|----------------|------------------|
| InputMode | `.None` | `.All` + focus |
| Buttons | none | `sys_custom_buttons` |
| Lifetime | whole session | open → act → close (with pop-out) |

### Gotchas

- Two `.All` menus stacked without removing the first confuses input.
- Look up the buyer with `GetGamePlayer`; never assume the clicker is registered.
- Gamepad dead = no Desired Focus Widget / no `FocusWidgetForPlayer`.
