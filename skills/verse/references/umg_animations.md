---
description: "UMG Widget Animations that actually move — the one recipe (tool, editor or Python), track property names, seconds x 60000 tick keys, full-length sections, named channels, 60 fps display rate, hover / press / pop / slide / loop presets, Custom Button OnButtonHighlight → QueuePlayAnimation wiring, static hover brushes, and the 4-step proof that it plays"
metadata:
  order: 66
  label: "UMG widget animations"
  default_enabled: false
  load_condition: "Making, fixing or wiring any UMG widget animation — hover, press, pop-in, slide, tab change, pulse, loop — or when an animation 'does nothing', bounces, or plays too fast"
---

## Widget Animations

All UI motion is a **UMG Widget Animation** (`UWidgetAnimation`) inside the widget's own
Widget Blueprint. Never move UI from Verse with a `Sleep` loop, never a Verse `canvas`
(`ui`), never `play_animation_device`. Verse only flips a field; the widget plays its own
animation.

Two rules decide everything:

1. **Motion lives in animations, looks live in brushes.** Brushes (button style states,
   Image brushes) are static textures or static material instances. A material with
   `Time` / `Sine` / `Panner` in a hover brush pulses forever and looks like the button
   "bounces in and out".
2. **Animate a real, visible widget.** An `Image`, `Text`, `SizeBox`, `Overlay` or the
   panel itself — something that draws. A button's style brush cannot be animated; put
   the background in an `Image` inside the button and animate that.

### Pick the path

| Path | When | Why |
|------|------|-----|
| **Ducky tools** (`create_widget_animation` → `add_animation_keys` → `bind_widget_animation`) | Default | One call per step, keys in seconds |
| **Editor by hand** (Animations panel, + Track, key) | A curve the tools can't key | The editor sets the property, range and channels for you |
| **Python** (`execute_python`, recipe below) | Bulk: the same hover on 10 buttons | Fast, but every step below is mandatory |

Whatever the path, finish with **Prove it plays** below. Compile and validator passing
proves nothing about motion.

### Tools

1. `create_widget_animation(widget_path, animation_name, length_seconds)`
2. `add_animation_keys(widget_path, animation_name, widget_name, track_type, channel, keys=[{time, value}])` — `time` in **seconds**.
3. `bind_widget_animation(widget_path, animation_name, widget_name)` when a widget must be bound with no keys yet.
4. `list_widget_animations` / `get_widget_blueprint_info` → `animations[].tracks[].key_count`.

| track_type | Property | Channels |
|------------|----------|----------|
| `Transform` | `RenderTransform` | `TranslationX` `TranslationY` `Angle` `ScaleX` `ScaleY` `ShearX` `ShearY` |
| `Opacity` | `RenderOpacity` | one float |
| `Color` | `ColorAndOpacity` | `R` `G` `B` `A` |

Every animated widget gets **Render Transform Pivot 0.5, 0.5** (`set_widget_property`
`RenderTransformPivot`) so scale and rotate happen around its centre, not its corner.

### Python recipe (every line matters)

```python
import unreal
P   = '/<content_root>/UI/Menu/W_Menu'          # package path of the Widget Blueprint
WBP = unreal.load_asset(P)
an  = unreal.find_object(None, P + '.W_Menu:Anim_Hov_Play')   # made with create_widget_animation
seq = an                                                       # WidgetAnimation is the MovieScene owner
TICKS = 60000                                                  # UMG tick resolution
def t(sec): return unreal.FrameNumber(int(round(sec * TICKS)))

binding = seq.find_binding_by_name('Play_Bg')    # bind it first: bind_widget_animation(P, 'Anim_Hov_Play', 'Play_Bg')
track = binding.add_track(unreal.MovieScene2DTransformTrack)
track.set_property_name_and_path('RenderTransform', 'RenderTransform')   # (1) WITHOUT THIS NOTHING MOVES
sec = track.add_section()
sec.set_range(0, t(0.34).value)                                          # (2) full length, never 0..1
def key(name, s, v):                                                     # (3) channels by NAME
    c = next(c for c in sec.get_all_channels() if c.channel_name.startswith(name))
    c.add_key(t(s), v, 0.0, unreal.MovieSceneTimeUnit.TICK_RESOLUTION)   # (4) seconds x 60000
key('Scale.X', 0.0, 1.0);  key('Scale.X', 0.12, 1.05); key('Scale.X', 0.26, 1.04)
key('Scale.Y', 0.0, 1.0);  key('Scale.Y', 0.12, 1.05); key('Scale.Y', 0.26, 1.04)
key('Shear.X', 0.0, 0.0);  key('Shear.X', 0.12, -9.8); key('Shear.X', 0.26, -8.0)
seq.set_display_rate(unreal.FrameRate(60, 1))                            # (5) never 60000 fps
# Opacity instead: unreal.MovieSceneFloatTrack + set_property_name_and_path('RenderOpacity','RenderOpacity')
unreal.BlueprintEditorLibrary.compile_blueprint(WBP)
unreal.EditorAssetLibrary.save_loaded_asset(WBP)
```

Channel names on a 2D transform section: `Translation.X` `Translation.Y` `Angle` `Scale.X`
`Scale.Y` `Shear.X` `Shear.Y` (the engine may suffix `_0`, `_1`, so match with `startswith`).
Never pick a channel by index: index 2 is `Angle`, not `Scale`.

Close the widget's editor (or at least its Animations tab) before editing tracks from
Python; editing under an open Sequencer raises `GroupKeyToIndex.Remove(Key)==1` ensures.

### Motion presets (copy the numbers)

Times in seconds. Easing comes from three keys: overshoot, then settle. These are the bold
arcade presets; a calm game keeps the same mechanics with the quieter numbers in `ui_design`
(Motion: rise 8–12 px, press 0.97, no overshoot).

| Preset | Widget | Keys |
|--------|--------|------|
| **Hover — comic pop** (big buttons) | background `Image` | Scale 1 → 1.05 @0.12 → 1.04 @0.26; Shear.X 0 → -9.8 @0.12 → -8 @0.26 |
| | label (`Text` / label `Image`) | starts 0.04 later: Translation.Y 0 → -8.5 → -7; Angle 0 → -6 → -5; Scale 1 → 1.07 → 1.06 |
| | icon | starts 0.08 later: Translation.Y 0 → -11 → -9; Angle 0 → 8.5 → 7; Scale 1 → 1.07 → 1.06 |
| **Hover — small button** | whole button content | Scale 1 → 1.05 @0.14 |
| **Press** | button content | Translation.Y 0 → 3 @0.09; Scale 1 → 0.96 @0.09 |
| **Pop-in** (dialog, toast) | panel root | Scale 0.6 → 1.06 @0.12 → 1 @0.2; Opacity 0 → 1 @0.1 |
| **Slide-up** (bottom sheet) | panel root | Translation.Y 160 → -6 @0.2 → 0 @0.3 |
| **Tab / page change** | page switcher | Translation.X 120 → -4 @0.18 → 0 @0.25; Opacity 0 → 1 @0.15 |
| **Side column in** | column | Translation.X -60 → 4 @0.25 → 0 @0.35; Opacity 0 → 1 @0.2 |
| **Counter bump** (coins changed) | number text | Scale 1 → 1.25 @0.08 → 1 @0.2 |
| **Hit shake** | plate | Translation.X 0, 8, -8, 5, -3, 0 at 0, 0.04, 0.08, 0.12, 0.16, 0.2 |
| **Loop pulse** (call to action only) | glow `Image` | Scale 1 → 1.06 @0.4 → 1 @0.8; play with 0 loops = forever |

Every animation's first key differs from its last or middle key. A flat track (1 → 1)
plays and shows nothing.

### Hover and focus on a Custom Button

Hover and gamepad focus are the same event on `UIFrameworkCustomButtonWidget` /
Custom Button: `OnButtonHighlight` / `OnButtonUnhighlight`. Wire them as **View Event
bindings** to the widget's own animation (MVVM, no Verse):

| Event | Function | Pins (all named) |
|-------|----------|------------------|
| `OnButtonHighlight` | `QueuePlayAnimationForward` | `InAnimation` = `Anim_Hov_X`, `PlaybackSpeed` = 1, `bRestoreState` = false |
| `OnButtonUnhighlight` | `QueuePlayAnimationReverse` | same animation |
| `OnButtonPressed` / `OnButtonReleased` | forward / reverse `Anim_Press_X` | optional |
| `OnButtonClicked` | the screen's Verse `event` field (`umg_verse_field_events`) | — |

The button's style states (Normal / Hovered / Pressed) stay **NoDraw** or one static
texture; the visible background is the `Image` the animation moves. Before editing these
events from tools, pull project memory `mvvm-editing-limits`: an unnamed pin
(`(Id=(PinNames=),`) compiles and then fails the cook with `Self.<None>(Self.<None>)`.

Structure per button:

```
CustomButton Play_Button            (style states NoDraw)
  SizeBox Play_Size
    Overlay Play_Overlay
      Image Play_Bg                 visible, HitTestInvisible, pivot 0.5  ← animated
      Text  Play_Label              pivot 0.5                              ← animated
      SizeBox Play_IconSize > Image Play_Icon                             ← animated
```

### Play from Verse (open, close, tab change, counters)

Verse cannot call `PlayAnimation`. Give the widget a Verse field and a View Binding that
plays on change:

- **Open / close:** a float field `PopupState` (1.0 plays `Anim_PopIn` forward, 2.0 plays it
  reverse) bound with a condition. Default it to 1.0 so the pop plays the moment
  `AddWidget` shows it.
- **Replay on every change:** an int field (`TabAnim`); Verse sets 0 then 1, the binding
  plays forward on 1.
- Auto Play only for motion that starts on construct and never needs a replay.

```verse
Popup := UW_Shop_Popup{}                   # Assets digest name
PlayerUI.AddWidget(Popup, player_ui_slot{ InputMode := ui_input_mode.All })
set Popup.PopupState = 1.0                 # pop in
Sleep(AnimSeconds + HoldSeconds)
set Popup.PopupState = 2.0                 # reverse out
Sleep(AnimSeconds)
PlayerUI.RemoveWidget(Popup)
```

A new field reaches Verse after the Assets digest regenerates: build once after making the
field, then build Verse again (`umg_verse_fields`).

### Prove it plays (do all four)

1. **Log:** `get_editor_log` filtered for `Unable to resolve property`. Any hit = a track with
   no property name. Fix with `set_property_name_and_path`.
2. **Track names:** in the Animations panel every track row shows its property
   (`Render Transform`, `Render Opacity`). A blank row is the same broken track.
3. **Scrub:** open the widget, select the animation, step with **To Next** key and capture the
   designer (`uefn_window_capture`). The widget must visibly move between captures.
4. **Data:** display rate 60 fps; each section spans the whole animation; key times above
   60 ticks (so in seconds, not frames); start and end values differ.

### Symptom → cause

| Symptom | Cause | Fix |
|---------|-------|-----|
| Nothing moves, blank track rows | Track has no property (`PropertyName None`) | `set_property_name_and_path('RenderTransform','RenderTransform')` |
| Plays instantly / looks like it never played | Keys written as frame numbers (4, 8, 12) at 60000 ticks/s | Key time = seconds × 60000 |
| Only the first key shows | Section range 0..1 | `set_range(0, end_ticks)` |
| Rotates 1° instead of growing | Value on the wrong channel | Match channels by name |
| Plays, nothing changes | Flat keys | Different start / end values |
| Editor playback crawls | Display rate 60000 | `set_display_rate(FrameRate(60,1))` |
| Background bounces in and out on hover | Animated material in the Hovered brush | Static texture; motion in an animation |
| Animated background never visible | It is the style brush, or the `Image` has alpha 0 | Visible `Image`, style NoDraw |
| Scales from the corner | Pivot 0, 0 | Render Transform Pivot 0.5, 0.5 |
| Cook fails `Self.<None>(Self.<None>)` after a rename | Renaming the Widget Blueprint wiped event pin names | Never rename a WBP (`mvvm-editing-limits`) |

### Widgets placed in the level

In-world UI widgets can be dragged into the scene and scaled with the transform. A widget
whose animation starts at opacity 0 is invisible to click on: put an Overlay at the root
with a 1920 × 1080 Image behind the content and set that Image's alpha to 0 once placed.
Auto Play (or the field's default) runs a looping animation with no Verse.
