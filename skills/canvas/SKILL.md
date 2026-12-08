---
source_plugin_id: uefn
name: canvas
description: "UEFN Canvas: in-editor AI generation and asset pipelines built with Cards (CanvasToolset.CanvasCardToolset + CanvasToolset.CanvasToolset). Generate and refine images, isolate subjects, generate 3D Static Meshes (Meshy / Tripo via Included Models), retopology, UVs, textures, character outfits and A-poses, save results to Content Browser as Texture2D or StaticMesh, inspect results with view_image, and connect custom BYOK providers (BYOKGenericProvider). Use for Canvas, Canvas Cards, image to mesh in UEFN, Isolate Object, Generate Mesh, Prompt to Mesh, Create Character Outfit, Generate A Pose, Included Models, or BYOK provider presets. Not UMG UI Canvas Panel (use verse UMG) and not Ducky Forge / Blender (use forge)."
license: MIT
metadata:
  label: "UEFN Canvas (AI Cards & Asset Pipelines)"
  version: 1
  managed_by: uefn-ducky
  author: UEFN-Ducky
  copyright: Copyright 2026 Mindful Path Company, LLC
  allow_redistribute: true
---

# UEFN Canvas (Cards)

Canvas is UEFN's in-editor visual pipeline for generating and processing images, text, 3D meshes, textures, and custom character outfits using **Cards**.

In UEFN, canvases run in **restricted Card mode** (`IsRestricted` reports `restricted=true`). Always work through **`CanvasToolset.CanvasCardToolset`** plus the Canvas-level read/lifecycle tools in **`CanvasToolset.CanvasToolset`**.

> **Toolset names:** Epic's built-in skill (`CanvasCardWorkflowSkill`) refers to `canvas_card_toolset` and `canvas_toolset`. The real MCP toolset names in `unreal__call_tool` are **`CanvasToolset.CanvasCardToolset`** and **`CanvasToolset.CanvasToolset`** (Ducky also aliases the short names automatically).

## When to use Canvas vs other tools

| Goal | Use |
| --- | --- |
| Generate images, 3D props, textures, retopology, UVs, or outfits directly in UEFN with Epic's Included Models or BYOK | **`canvas`** (this skill) |
| Custom manual 3D modeling, sculpting, rigging, or animation in Blender | `forge` / `blender` |
| UMG HUD / `canvas_panel` / Verse `canvas` widgets | `verse` (UMG / Verse UI) |
| Standalone image generation outside UEFN | `ducky_generate_image` / `higgsfield-api` |

## Which toolset does what

- **`CanvasToolset.CanvasCardToolset`** (all Card work):
  - Read: `IsRestricted`, `ListCardTypes`, `GetCardSchema`, `ListCards`, `GetSelectedCards`, `ListCardActions`, `GetCardImages`.
  - Author: `AddCard`, `AddCardsFromAssets`, `AddCardsFromTextFiles`, `SetCardInput`, `SetCardSetting`, `ChainCards`, `ApplyCardAction`, `RemoveCard`.
  - Execute & export: `RunCard`, `RefineCard`, `SaveCardToContent`.
- **`CanvasToolset.CanvasToolset`** (canvas lifecycle, backends, inspection):
  - `CreateCanvas(name, path, bOpenEditor, bSave)`, `GetCanvasId`, `ListBackends(generatorType)`, `GetItemResult`, `GetItemImage`, `GetProvenanceLog`, `GetProvenanceRecord`, `GetArtifactMetadata`, `SetArtifactMetadata`, `ExportGraph`, `DescribeItem`.
- **Never use on UEFN Cards:** node-graph tools (`AddItem`, `ConnectPins`, `ImportGraph`, `SetItemData`), `CanvasToolset.Run` (overwrites a running/locked Card in place), `CanvasToolset.PromoteResult` (keeps Canvas-only types that levels/materials cannot use — use `SaveCardToContent` instead), or `EditorToolset.ObjectToolset.SetProperties` on a canvas or its Cards.

## Hard rules

1. **Artistic direction belongs to the user.** Put the user's description verbatim into the first prompt (only append the neutral technical suffix when building an Image-to-Mesh source image). Never invent style, palette, materials, accessories, or mood the user did not ask for. If the prompt is missing or too sparse, ask.
2. **Billing & zero blind reruns.** `RunCard` and `RefineCard` (`bRun=true`) on any generator Card (any Card with `Config.ServiceName`) send a **billed request**.
   - Run a Card only after every `SetCardInput`, `SetCardSetting`, and `ChainCards` call for it returned `ok`.
   - Start a downstream stage only after upstream Cards finish and you inspect their output.
   - **Never rerun a Card that is still running or timed out.** Mesh generation takes ~2 minutes; a client timeout does **not** cancel UEFN's job. Check `ListCards` or `GetItemResult` first.
   - On an error status (refused prompt, service fault), report the reason and rerun only when the user asks; never silently switch services/models to bypass an error.
   - If the status reports signed-out Included Models, unaccepted Unreal AI Services Supplemental Terms, or a missing/refused provider key, ask the user to complete sign-in / accept terms / fix Editor Preferences, then run again.
3. **Inspect images with `view_image`.** Call `CanvasToolset.CanvasCardToolset.GetCardImages(canvasPath, cardGuid)` after each image stage. Ducky automatically saves the returned MCP image blocks under `tool_captures/` and appends their file paths — open them with `view_image(path)` to verify quality before paying for the next stage.
4. **Save at the end of every plan.** A canvas exists only in memory until saved; unsaved canvases are lost on restart and block publishing.
   - Create fresh canvases with `CreateCanvas(name, path, bSave=true)`.
   - After every run in the current request finishes and you have inspected/saved the results you need (saving drops transient objects), save once with `EditorToolset.AssetToolset.SaveAsset(canvasPath)`.
   - Do not save between stages of the same plan, and never leave edits unsaved before starting the next request.
5. **Pass an explicit `canvasPath`.** Use the object path returned by `CreateCanvas` on every call. Pass `""` (docked canvas) only when the user points at the canvas they already have open; when they say "this card" or "the selected card", call `GetSelectedCards(canvasPath)` first instead of taking a screenshot.

## Quick start (one Card or full pipeline)

1. Target the canvas: `CreateCanvas(name, path, bSave=true)` (or `""` if the user points at an open canvas), then check `IsRestricted(canvasPath)`.
2. Discover live types & models: `ListCardTypes()` and `ListBackends("Image" | "Mesh" | "Text")` — pick backends by capability flags (`supportsImage`, `requiresMesh`, `retopology`, `retexture`), never by hardcoded names.
3. Build & configure: `AddCard` / `AddCardsFromAssets` / `AddCardsFromTextFiles` → `SetCardSetting` in strict order (`Config.ServiceName` → `Config.GeneratorName` → `ListCards` → `Config.Options.<name>`) → `SetCardInput`.
4. Chain & run stage by stage: `RunCard` → verify with `GetCardImages` + `view_image` (or `GetItemResult` for meshes) → `ApplyCardAction` for the next stage.
5. Finish: `EditorToolset.AssetToolset.SaveAsset(canvasPath)` → `SaveCardToContent(canvasPath, cardGuid, destPath)` to export a usable `Texture2D` or `StaticMesh` (+ material & textures).

## Subskill map

| Page | Load when |
| --- | --- |
| `cards_and_pipelines` | Full Card API parameters, the 19 live Card types, Image-to-Mesh checklist, UEFN subgraphs (`PromptToMesh`, `Create_Character_Outfit`, `Generate_A_Pose`), refining, cross-canvas reuse, and limits |
| `byok_providers` | Adding or testing a custom generation vendor preset in Canvas with `BYOKGenericProvider.BYOKAuthoringLibrary` |

Read with `skill_read_subskill("canvas", "<page>")`. For Epic's own latest instructions on the installed build, you can also call `ToolsetRegistry.AgentSkillToolset.GetSkills` with `["/Script/CanvasToolset.CanvasCardWorkflowSkill"]`.
