---
description: "Complete UEFN Canvas Card types, exact MCP parameters, Image-to-Mesh pipeline checklist, UEFN subgraphs (PromptToMesh, Create_Character_Outfit, Generate_A_Pose), refining, cross-canvas reuse, and Card tool limits"
metadata:
  order: 1
  label: "Canvas Cards, types & pipelines"
  default_enabled: false
  load_condition: "Building or editing a UEFN Canvas workflow, adding/chaining/running/refining Cards, running Image-to-Mesh, generating outfits or A-poses, or saving Canvas results to Content Browser"
---

# Canvas Cards, types & pipelines

Always call `ListCardTypes()` and `ListBackends(generatorType)` live on the open build rather than assuming fixed names or options.

## Live Card types (UEFN)

### Top-level Cards (`topLevel: true` — start a new Frame from nothing)
| `type` | Display Name | Category | Refinable |
| --- | --- | --- | --- |
| `Text` | Text | Tool | No |
| `CreateImageGrid` | Image Grid | Image | No |
| `CreateImage` | Generate Image | Generation | **Yes** |
| `GenerateMesh` | Generate Mesh | Generation | No |
| `GenerateText` | Generate Text | Generation | **Yes** |

### Follow-up Cards (`topLevel: false` — add with `ApplyCardAction` after a Card with output)
- **Generation (billed):** `IsolateObject`, `DescribeImage`, `Retopology` (*Generate Topology*), `UvUnwrap` (*Generate UVs*), `GenerateTexture`.
- **Mesh & UV processing:** `CreateUVs`, `SimplifyMesh`, `BakeTextures` (*Transfer Textures*), `CreateLODs`, `AssetConfig` (*Mesh Settings*), `CreateCollision|Generation` (*Create Collision*).
- **UEFN Subgraphs:**
  - `/CanvasValkyrie/Subcanvases/PromptToMesh.PromptToMesh` (*Prompt to Mesh*)
  - `/CharacterCanvasValkyrie/Subcanvases/Create_Character_Outfit.Create_Character_Outfit` (*Create Character Outfit* — custom player outfits)
  - `/CharacterCanvasValkyrie/Subcanvases/Generate_A_Pose.Generate_A_Pose` (*Generate A Pose*)

## Exact MCP arguments (camelCase)

### `CanvasToolset.CanvasToolset`
- `CreateCanvas`: `{"name": "MyCanvas", "path": "/<Mount>/Canvas", "bOpenEditor": false, "bSave": true}` — `name` must be bare (no `.`). Pass `bOpenEditor: true` only when the user asked to work inside that canvas.
- `ListBackends`: `{"generatorType": "Image" | "Mesh" | "Text"}` — returns capability flags (`service`, `generator`, `supportsText`, `supportsImage`, `supportsMultiImage`, `supportsMesh`, `requiresMesh`, `multiView`, `retopology`, `retexture`).
- `GetItemResult`: `{"canvasPath": ..., "guid": ...}` → `{type, durablePath?, objectType?, error?}`.
- `GetItemImage`: `{"canvasPath": ..., "guid": ...}` — first image only (prefer `GetCardImages`).
- `GetProvenanceLog`: `{"canvasPath": ..., "artifactId": "", "runId": ""}` — trace how an artifact was produced.
- `GetProvenanceRecord`: `{"canvasPath": ..., "actionId": ...}`.
- `GetArtifactMetadata` / `SetArtifactMetadata`: `{"canvasPath": ..., "artifactId": ..., "key": ...[, "value": ...]}`.
- `ExportGraph` / `GetCanvasId` / `DescribeItem`: read-only graph/item inspection.

### `CanvasToolset.CanvasCardToolset`
- `IsRestricted`: `{"canvasPath": ...}` → `{"restricted": bool, "unrestrictedAllowed": bool}`.
- `ListCardTypes`: `{}`
- `GetCardSchema`: `{"cardType": "CreateImage"}`
- `ListCards`: `{"canvasPath": ...}` → Frame-ordered Cards with `guid`, `type`, `frame`, `bounds`, `frameBounds`, `hasOutput`, `running`, `locked`, `inputs`, `outputs`, `settings`.
- `GetSelectedCards`: `{"canvasPath": ...}`
- `AddCard`: `{"canvasPath": ..., "cardType": ..., "frameGuid": "", "x": 0, "y": 0}` → `"ok:<guid>"`. Empty `frameGuid` starts a new Frame (use distinct `y` per task; read `ListCards` for final `frameBounds`).
- `AddCardsFromAssets`: `{"canvasPath": ..., "assetPaths": ["/Mount/Tex.Tex"], "frameGuid": "", "x": 0, "y": 0}` — turns saved project Textures or Static Meshes into Asset Cards (`hasOutput` is `false` because they show the asset without a run, yet `ListCardActions` and `ChainCards` accept them).
- `AddCardsFromTextFiles`: `{"canvasPath": ..., "filePaths": ["C:/path/brief.md"], "frameGuid": "", "x": 0, "y": 0}` — `.md` / `.txt` up to 256 KB.
- `SetCardSetting`: `{"canvasPath": ..., "cardGuid": ..., "settingPath": "Config.ServiceName", "value": "Included Models"}` — always set in order: `Config.ServiceName` → `Config.GeneratorName` → call `ListCards` → `Config.Options.<name>`.
- `SetCardInput`: `{"canvasPath": ..., "cardGuid": ..., "inputName": "Prompt", "value": "..."}` — plain text for `FString`; saved Content Browser path for object inputs (refuses `durablePath` and raw images — use `AddCardsFromAssets` + `ChainCards` instead).
- `ListCardActions`: `{"canvasPath": ..., "cardGuids": [...]}` → `{"preferred": [...], "all": [...]}`.
- `ApplyCardAction`: `{"canvasPath": ..., "cardGuids": [...], "actionType": "IsolateObject"}` → `"ok:<new guid>"` (does **not** run).
- `ChainCards`: `{"canvasPath": ..., "sourceGuid": ..., "sourceOutput": "", "targetGuid": ..., "targetInput": ""}` — never replaces a user-dropped image (`dropped` in `ListCards`).
- `RunCard`: `{"canvasPath": ..., "cardGuid": ...}` → `{"card": "<guid>", "status": "ok"|"error: ...", "hasOutput": bool, "canvasSaved"?: bool}`. Running a locked Card (one that already has output) creates and runs a copy beside it.
- `RefineCard`: `{"canvasPath": ..., "cardGuid": ..., "prompt": "<only the change>", "bRun": true}` — adds an edit Card (with `PromptImage`/`Text` + `RefineInstruction`) inheriting settings from `cardGuid`. Pass `bRun: false` to edit settings before calling `RunCard`.
- `GetCardImages`: `{"canvasPath": ..., "cardGuid": ...}` — returns every image in the first row of the selected result; Ducky saves each image under `tool_captures/` so you can inspect it via `view_image(path)`. Errors on Asset Cards (no run result); works on dropped/pasted image Cards.
- `SaveCardToContent`: `{"canvasPath": ..., "cardGuid": ..., "destPath": "/Mount/Props/MyAsset"}` → `[{path, class}]`. Saves images as `Texture2D` and meshes as `StaticMesh` + material + textures. **Put each saved mesh in its own folder** (or pick a unique name prefix) because mesh export updates sibling material/texture assets starting with the mesh name.
- `RemoveCard`: `{"canvasPath": ..., "cardGuid": ...}` — removes the Card, its history, and an empty Frame.

## Image-to-Mesh pipeline checklist

```markdown
- [ ] 1. Target canvas: CreateCanvas(name, path, bSave=true) or user's canvas; IsRestricted(canvasPath)
- [ ] 2. Source image Card: CreateImage (verbatim user prompt + ", single subject, centered, full body, neutral A-pose, plain white background, flat even lighting") OR AddCardsFromAssets for the user's image
- [ ] 3. Run & inspect image with GetCardImages + view_image(path)
- [ ] 4. IsolateObject via ApplyCardAction (skip only if already one clean subject on plain white); RunCard & inspect with GetCardImages + view_image(path)
- [ ] 5. GenerateMesh via ApplyCardAction; confirm PromptImage wired=true via ListCards; pick backend from ListBackends("Mesh") with supportsImage=true and requiresMesh=false; set Config.ServiceName then Config.GeneratorName; RunCard (~2 min)
- [ ] 6. Validate mesh with GetItemResult (durablePath), save canvas with EditorToolset.AssetToolset.SaveAsset(canvasPath), then SaveCardToContent to a fresh folder
```

### Mesh quality red flags (advise once, then defer to user)
- Crossed arms / self-occluding poses hide geometry (neutral A-pose or T-pose reconstructs best).
- Multiple subjects, props, or detailed backgrounds confuse reconstruction (isolate one subject).
- Glass/mirror/reflective surfaces and very thin wisps (loose hair, capes, antennae) reconstruct poorly.

## Cross-canvas reuse & limits

- **Reuse in another canvas:** `SaveCardToContent` → `AddCardsFromAssets(otherCanvasPath, [savedPath], "", x, y)` → `ApplyCardAction` / `ChainCards`.
- **Editing a locked stage:** Cards with output are locked. Use `RefineCard` for targeted edits (image/text) or `RunCard` for a fresh take, then `ApplyCardAction` from the winning Card and `RemoveCard` on abandoned ones.
- **Hard limits:** Card tools cannot move, resize, duplicate, or move existing Cards into another Frame. State this plainly — never work around it with `ObjectToolset.SetProperties`, Python, or node-graph tools.
