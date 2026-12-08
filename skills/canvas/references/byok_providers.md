---
description: "Add or test a custom AI generation vendor preset (JSON only, no code) for UEFN Canvas using BYOKGenericProvider.BYOKAuthoringLibrary"
metadata:
  order: 2
  label: "BYOK generation providers for Canvas"
  default_enabled: false
  load_condition: "The user asks to add, integrate, configure, or support a custom image or 3D generation API / BYOK provider in UEFN Canvas"
---

# BYOK generation providers (`BYOKGenericProvider.BYOKAuthoringLibrary`)

UEFN Canvas supports custom third-party generation providers through **JSON presets** (no C++ or Python plugin code). Inspect live tools with `unreal__describe_toolsets(["BYOKGenericProvider.BYOKAuthoringLibrary"])` and load Epic's live skill `/Script/BYOKToolset.BYOKProviderAuthoringSkill` via `ToolsetRegistry.AgentSkillToolset.GetSkills`.

## Workflow

1. **`GetGuide`** — read the exact preset schema, stage kinds, and pitfalls from the installed build.
2. **`ListProviders` → `GetPreset`** — inspect a bundled provider preset as a working reference.
3. **Draft the JSON preset** using verified facts from the vendor's API docs (never guess endpoints or payload fields).
4. **`Validate`** — fix every JSON pointer error until `ok` is `true`.
5. **`Test` (render mode)** — verify the rendered first HTTP request (URL, method, body) without hitting the network.
6. **`Install` → poll `GetInstallResult`** — returns `state: "awaiting_user"` with a `request_id` while the editor shows an approval dialog for the provider and host. Tell the user a dialog is waiting and poll every few seconds until `done` or `refused`.
7. **`OpenSettings`** — ask the user to enter their API key and enable the provider in Editor Preferences.
8. **`StartLiveTest` → poll `GetTestResult`** (only if the user explicitly asks to run a live test) — returns `awaiting_user` + `job_id` while the user approves cost. Poll until `ok`, `refused`, or error.
9. **`RecordFixture`** on a passing live test.

## Hard rules

- **Never ask for, read, or write an API key.** No BYOK tool accepts or returns a key.
- **Never run a live test unasked** (it spends the user's vendor credits).
- If the preset stage kinds cannot express the vendor's API, stop and report what is missing instead of faking a preset.
