---
description: "Building UEFN UI — UMG only, never a Verse canvas: every HUD, menu, shop, popup and board is a UW_* Widget Blueprint; Verse only shows it (AddWidget), sets its fields and listens to its events. Old canvas → UMG translation table"
metadata:
  order: 10
  label: "Building UI — UMG only (no Verse canvas)"
  default_enabled: false
  load_condition: "Creating any on-screen UI/HUD/menu/shop/popup, or meeting canvas, overlay, stack_box, text_block, texture_block, color_block or button in Verse code"
---

## Building UI — UMG only

**Never build UI from Verse.** No `canvas`, `overlay`, `stack_box`, `text_block`,
`texture_block`, `color_block` or Verse `button` trees, no `*_canvas_builder`. Code-built
canvases can't be animated, previewed, styled or laid out in the designer, and they are
what made menus look AI-made and feel dead.

Every piece of UI is a **UMG Widget Blueprint** (`UW_<Category>_<Name>`), built with the
widget tools, Epic's Verse UI Kit widgets inside it when the project has the kit:

| Step | Who | Page |
|------|-----|------|
| Tree, slots, brushes, text | widget tools (`build_widget_tree`) | `verse_ui_kit`, `umg_layout`, `umg_slots`, `umg_style` |
| Motion (hover, press, pop, slide) | Widget Animations | `umg_animations` |
| Values Verse changes | Verse fields + View Bindings | `umg_verse_fields`, `umg_view_bindings` |
| Clicks | Custom Button → Verse `event` field | `umg_verse_field_events`, `sys_custom_buttons` |
| Gamepad / Back | Desired Focus Widget, kit helper | `umg_navigation` |
| Look | design direction and checklist | `ui_design` |

Verse does exactly three things: show the widget, set its fields, react to its events.

```verse
using { /UnrealEngine.com/Temporary/UI }
using { /Verse.org/Simulation }

ShowHud(Player : player) : void =
    if (PlayerUI := GetPlayerUI[Player]):
        Hud := UW_Hud_Main{}                       # Assets digest name, one per player
        PlayerUI.AddWidget(Hud, player_ui_slot{ InputMode := ui_input_mode.None })
        set Hud.CoinsText = CoinsMessage(120)      # a message field bound to a Text
```

### Old canvas → UMG

| Canvas habit | UMG instead |
|--------------|-------------|
| `canvas` + `canvas_slot` Anchors | Root `CanvasPanel` in the Widget Blueprint, anchors in the designer (`umg_slots`) |
| `overlay` / `stack_box` | `Overlay` / `StackBox` widgets (`umg_layout`) |
| `text_block.SetText` | `message` Verse field bound to a `Text` (`umg_verse_fields`) |
| `texture_block.SetImage` | `texture` field bound to an `Image` brush |
| `color_block` bar `SetDesiredSize` | `float` field bound to a material scalar or a `SizeBox` / render scale (`umg_recipes` 2) |
| `color_block` tint changes | `color` field bound to `ColorAndOpacity` |
| Show / hide a part | `logic` field bound to `Visibility` |
| Verse `button` + `OnClick().Subscribe` | Custom Button / kit button → `event` field (`sys_custom_buttons`) |
| `PlayerUI.SetFocus(Btn)` | Desired Focus Widget + `FocusWidgetForPlayer` (`umg_navigation`) |
| Rebuild canvas when rows change | Fixed rows + `IsRow<N>Visible` fields, paging (`umg_recipes` 4) |
| Data-sized cell board | Pre-placed cell grid in UMG (`sys_minigame_overlay`) |
| Sleep loop moving a widget | Widget Animation played by a field (`umg_animations`) |

A template pack that ships a `*_canvas_builder` (Economy, Progression, Match Timer): keep its
manager, do not show its canvas. Make a `UW_` screen with the fields the canvas showed and
set them from the manager's update hook (`sys_hud_template`).

### Gotchas

- The widget type exists for Verse only after it is in the Assets digest
  (`list_verse_types(digest="assets")`). Never write a stub class for it.
- One widget instance per player; a shared instance shows the last writer's values to all.
- HUD = `ui_input_mode.None`; menus = `.All` and removed on close.
