---
description: "Custom buttons only, never button_loud/quiet/regular — UMG Custom Button / Verse UI Kit button with an animated Image background, hover + gamepad focus animations (OnButtonHighlight → QueuePlayAnimation), press animation, clicks through one shared event field, locked-but-focusable cards, controller focus"
metadata:
  order: 36
  label: "Game systems — custom buttons & controller UI (UMG)"
  default_enabled: false
  load_condition: "Building any clickable UI — buttons, whole-card/row click targets, hover and press animation, gamepad/controller focus, locked cards, click events to Verse"
---

## Custom buttons & controller UI

Every clickable is a **UMG Custom Button** (`UIFrameworkCustomButtonWidget`) or a Verse UI
Kit button built on it (`verse_ui_kit`). Never `LoudButton` / `QuietButton` /
`RegularButton`, never a Verse `button` / `button_loud` / `button_quiet` /
`button_regular` (no Verse canvas — `ui`).

### Recipe A — label button (text CTA)

```
CustomButton Play_Button             style states Normal/Hovered/Pressed = NoDraw
  SizeBox Play_Size                  fixed width/height = the hit area
    Overlay Play_Overlay
      Image Play_Bg                  the visible background, HitTestInvisible, pivot 0.5
      Text  Play_Label               localizable text, pivot 0.5
```

1. `build_widget_tree` the tree above (kit project: `UW_Button_Basic` and its named slots).
2. Static brush on `Play_Bg` (texture or static material instance — never `Time` / `Sine`).
3. `Anim_Hov_Play`: hover preset on `Play_Bg` and `Play_Label` (`umg_animations`).
4. View Events: `OnButtonHighlight` → `QueuePlayAnimationForward(Anim_Hov_Play)`,
   `OnButtonUnhighlight` → `QueuePlayAnimationReverse(Anim_Hov_Play)`. Highlight fires for
   mouse hover **and** gamepad focus, so one animation covers both.
5. Optional press: `Anim_Press_Play` (Translation.Y 0 → 3, Scale 1 → 0.96 over 0.09) on
   `OnButtonPressed` forward / `OnButtonReleased` reverse.
6. `bind_widget_event(Play_Button.OnButtonClicked → OnMenuClicked)`, an `event(int)` field.

### Recipe B — whole card / whole row

The Custom Button is the card: its content is the whole card (frame `Image`, icon, title,
price). One small row widget (`UW_Shop_OfferRow`) repeated in the screen, never N unique
hand-placed buttons. Hover animates the card frame and title; selected state is a
`logic` field bound to a highlight `Image`'s Visibility.

### Clicks

One shared `event(int)` per control group on the screen; each button sends its own number
(1, 2, 3…). Verse:

```verse
Sub := Menu.OnMenuClicked.Subscribe(OnMenuClicked)   # older builds: Await in a loop (umg_verse_field_events)

OnMenuClicked(Index : int) : void =
    case (Index):
        1 => StartPractice()
        2 => OpenShop()
        _ => {}
```

Nested child widget: bind its inner button (`Row1.Main_Button.OnButtonClicked`), never a
child's own Verse event (`umg_compose`).

### Controller focus

Desired Focus Widget = the first meaningful button (Class Defaults), then
`FocusWidgetForPlayer` after `AddWidget` and after every page / tab change
(`umg_navigation`). Never override `IsFocusable` on UMG buttons (fails validation).

**Locked cards stay focusable.** Show the lock with a `logic` field (lock icon Visibility,
dimmed frame opacity), never disable the button — the D-pad would skip it.

### Do / don't

| Do | Don't |
|----|-------|
| Custom Button / kit button, style NoDraw, animated `Image` background | Loud / Quiet / Regular, Verse `button` |
| Static hover brush; motion in `Anim_Hov_*` | `Time` / `Sine` material in the Hovered brush |
| One hover animation per button, forward/reverse on highlight | A looping hover animation |
| One `event(int)` per group | One event field per button |
| Locked = visual field, still focusable | Disabled locked cards |
| Edit button events with the pin rules in project memory `mvvm-editing-limits` | Renaming the Widget Blueprint |

### Related

- Motion → `umg_animations`
- Menus, Back, close → `sys_ui_menus`
- Click fields → `umg_verse_field_events`
- Kit buttons → `verse_ui_kit`
