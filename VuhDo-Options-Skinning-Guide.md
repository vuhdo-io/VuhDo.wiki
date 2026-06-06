Third-party addons can register custom visual themes ("skins") for the **VuhDo Options** configuration UI. Skins support texture file overrides, runtime color tints, backdrop colors, font colors, and structural variants (slider arrow buttons, tab glyph icons). Skins apply only to the Options UI—not raid frames—and switch live without `/reload`.

> **Blizzard reference:** The Blizzard API docs and UI source code are available in the `wow-ui-source/` subdirectory (and `BlizzardAPI/`). Consult them when verifying WoW frame/texture API behavior.

## Table of Contents

* [Overview](#overview)
* [Quick Start](#quick-start)
* [Skin Data Schema](#skin-data-schema)
* [Texture Keys](#texture-keys)
* [Tab Icon Frame Names](#tab-icon-frame-names)
* [Public API](#public-api)
* [Packaging and Distribution](#packaging-and-distribution)
* [Example Addon](#example-addon)

## Overview

VuhDo Options ships two built-in skins registered through the same API third parties use:

| Registry name | Display name | Description |
|---------------|--------------|-------------|
| `Classic` | Classic | Original VuhDo Options look (pill tabs, classic sliders) |
| `Dark` | Dark | Dark theme with arrow sliders and glyph tab icons |

Users select a skin from the **Theme** combo box in the Options header. The choice persists in `VUHDO_OPTIONS_SETTINGS["SKIN"]`.

When a component is shown, VuhDo applies the active skin via a hook on `VUHDO_lnfPatchFont`. Registering or switching skins while Options is open updates visible frames immediately.

## Quick Start

1. Create a standalone addon folder under `Interface\AddOns\YourSkinAddon\`.
2. Declare a dependency on VuhDo Options in your `.toc` file.
3. Call `VUHDO_registerSkin` when your addon loads.

**YourSkinAddon.toc:**

```
## Interface: 120005
## Title: My VuhDo Options Skin
## Dependencies: VuhDoOptions
## LoadOnDemand: 0

YourSkinAddon.lua
```

**YourSkinAddon.lua:**

```lua
VUHDO_registerSkin("MySkin", {
	["displayName"] = "My Skin",
	["sliderStyle"] = "classic",
	["tabStyle"] = "pill",
	["backdropColors"] = {
		["frame"] = {
			["bg"] = { 0.10, 0.10, 0.12, 1 },
			["border"] = { 0.25, 0.25, 0.30, 1 },
		},
	},
	["fontColors"] = {
		["normal"] = { ["TR"] = 0.90, ["TG"] = 0.90, ["TB"] = 0.95, ["TO"] = 1 },
	},
});
```

**Load order:** Your addon must load after VuhDo Options. Using `## Dependencies: VuhDoOptions` in the TOC ensures this. Do **not** modify `VUHDO_OPTIONS_SKINS` directly—always use `VUHDO_registerSkin`.

## Skin Data Schema

All fields are optional except that at least one visual property should differ from defaults for a meaningful skin. Unknown top-level keys produce a warning but do not block registration.

### Top-level fields

| Field | Type | Description |
|-------|------|-------------|
| `displayName` | string | Label shown in the Theme combo box. Defaults to the registry name. |
| `sliderStyle` | string | `"classic"` (default) or `"arrows"` (thin track with step buttons). |
| `tabStyle` | string | `"pill"` (default) or `"glyph"` (monochrome icon tabs). |
| `textures` | table | Map of texture key → full file path override. |
| `textureTints` | table | Map of texture key → `{ R, G, B, A? }` vertex color. |
| `backdropColors` | table | Map of backdrop role → `{ bg, border }` color tables. |
| `fontColors` | table | Map of label role → `{ TR, TG, TB, TO }` text color. |
| `sliderArrowColor` | table | `{ R, G, B, A? }` for arrow slider step buttons. |
| `tabIcons` | table | Map of tab panel frame name → glyph texture path (for `tabStyle = "glyph"`). |

### `backdropColors` keys

| Key | Applied to |
|-----|------------|
| `slider` | Horizontal/vertical sliders, color-picker sliders |
| `frame` | Standard option frames |
| `panel` | Panel containers |
| `scroll` | Scroll bars and scroll panels |

Each entry may include:

```lua
["bg"] = { 0.11, 0.11, 0.13, 1 },      -- background RGBA (0–1)
["border"] = { 0.23, 0.24, 0.27, 1 },  -- border RGBA (0–1)
```

### `fontColors` keys

| Key | Applied to |
|-----|------------|
| `normal` | Standard labels (`*Label`, `*Label2`, `*Text`) |
| `title` | Title labels (`*Title`) |
| `active` | Active-state text |
| `value` | Value readouts (`*Value`) |

Each entry uses VuhDo color components:

```lua
["TR"] = 0.91,  -- text red
["TG"] = 0.92,  -- text green
["TB"] = 0.94,  -- text blue
["TO"] = 1,     -- text opacity
```

### Color array format

All color arrays (`textureTints` values, `sliderArrowColor`, backdrop `bg`/`border`) are tables of 3 or 4 **numeric** values in the 0–1 range: `{ R, G, B }` or `{ R, G, B, A }`.

## Texture Keys

Override or tint textures by **basename key**. If a skin does not supply a `textures` entry, the default Classic asset is used (tints still apply).

| Key | Used for |
|-----|----------|
| `blue_dk_square_16_16` | Dark square backdrop fill |
| `blue_lt_square_16_16` | Light square backdrop fill |
| `button_combo_32_32` | Combo box segments |
| `button_combo_edit_128_32` | Combo edit field |
| `button_combo_pressed_32_32` | Combo arrow pressed state |
| `button_normal_128_32` | Standard button normal state |
| `button_pressed_128_32` | Standard button pressed state |
| `button_up_32_32` | Combo dropdown arrow |
| `icon_black` | Color swatch background |
| `icon_aura` | Active swatch highlight |
| `input_border_1` | Input border |
| `panel_edges_1` | Panel edge set 1 |
| `panel_edges_2` | Panel edge set 2 |
| `panel_edges_2_append_bottom` | Panel bottom append edge |
| `panel_edges_3` | Panel edge set 3 |
| `panel_edges_4` | Panel edge set 4 |
| `slider_thumb_h` | Horizontal slider thumb |
| `slider_thumb_v` | Vertical slider thumb |
| `tabstop_active` | Active tab / check mark |
| `tabstop_inactive` | Inactive tab background |

**Override example:**

```lua
["textures"] = {
	["button_normal_128_32"] = "Interface\\AddOns\\MySkin\\Textures\\button_normal",
},
["textureTints"] = {
	["icon_red"] = { 0.85, 0.25, 0.25, 1 },
},
```

Texture paths must be valid WoW texture paths (typically `.tga` files under your addon folder).

## Tab Icon Frame Names

When `tabStyle` is `"glyph"`, map tab panel global frame names to glyph texture paths in `tabIcons`:

| Frame name | Options section |
|------------|-----------------|
| `VuhDoNewOptionsGeneral` | General |
| `VuhDoNewOptionsColors` | Colors |
| `VuhDoNewOptionsTools` | Tools |
| `VuhDoNewOptionsMove` | Move |
| `VuhDoNewOptionsSpell` | Spells |
| `VuhDoNewOptionsPanel` | Panels |
| `VuhDoNewOptionsBuffs` | Buffs |
| `VuhDoNewOptionsAura` | Auras |
| `VuhDoNewOptionsPanelBasic` | Panel → Basic |
| `VuhDoNewOptionsPanelSize` | Panel → Size |
| `VuhDoNewOptionsPanelBars` | Panel → Bars |
| `VuhDoNewOptionsPanelHeader` | Panel → Header |
| `VuhDoNewOptionsPanelTarget` | Panel → Target |
| `VuhDoNewOptionsPanelTooltip` | Panel → Tooltip |
| `VuhDoNewOptionsPanelText` | Panel → Text |
| `VuhDoNewOptionsPanelAuras` | Panel → Auras |
| `VuhDoNewOptionsPanelPrivateAuras` | Panel → Private Auras |
| `VuhDoNewOptionsPanelIndicators` | Panel → Indicators |
| `VuhDoNewOptionsPanelMisc` | Panel → Misc |

## Public API

### `VUHDO_registerSkin(aName, aSkinData)`

Register or replace a skin. **Last registration wins**—built-in skins can be overridden.

- `aName` — Registry key stored in `VUHDO_OPTIONS_SETTINGS["SKIN"]` (non-blank string).
- `aSkinData` — Skin definition table (see [Skin Data Schema](#skin-data-schema)).

Validation is strict: invalid `sliderStyle`, `tabStyle`, or malformed color tables cause registration to fail with a `{VuhDo}` chat message.

If Options is already open and the registered skin is currently active, the UI refreshes immediately.

### `VUHDO_unregisterSkin(aName)`

Remove a registered skin. `"Classic"` cannot be unregistered (it is the fallback). If the removed skin was active, the UI reverts to Classic.

### `VUHDO_isSkinRegistered(aName)`

Returns `true` if `aName` is in the registry.

### `VUHDO_getRegisteredSkins()`

Returns a new array of entries:

```lua
{ ["name"] = "Dark", ["displayName"] = "Dark" }
```

Use this to build custom skin pickers or diagnostics.

### Read-only registry

`VUHDO_OPTIONS_SKINS` remains global for inspection but **must not be modified directly**. Always use the registration API.

## Packaging and Distribution

1. **Standalone addon** — Ship your skin as its own addon folder; do not patch VuhDo files.
2. **Dependencies** — Set `## Dependencies: VuhDoOptions` (and transitively VuhDo) in your TOC.
3. **Assets** — Bundle `.tga` textures in your addon; reference them with full `Interface\AddOns\YourAddon\...` paths.
4. **Naming** — Pick a unique registry `aName` string. Use `displayName` for the user-visible label (can be localized by your addon).
5. **Persistence** — No SavedVariables are needed; VuhDo stores the selected skin name in `VUHDO_OPTIONS_SETTINGS["SKIN"]`.
6. **Override policy** — Registering the same name again replaces the previous definition. Users who saved `"MySkin"` will get your updated definition on next login.

## Example Addon

A complete minimal example ships in the repository:

```
docs/examples/VuhDoSkin_Midnight/
├── VuhDoSkin_Midnight.toc
└── VuhDoSkin_Midnight.lua
```

Copy the folder to `Interface\AddOns\VuhDoSkin_Midnight\` to try it. The example uses color tints and backdrop overrides only (no custom texture files), demonstrating the smallest useful skin.