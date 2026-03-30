# Settings

Lookfar GM Assistant uses several **world settings** to control how its tools behave. These settings are found in Foundry’s module configuration and affect travel, treasure, item forging, and some future or reserved tool behavior.

---

## Result Visibility

Controls who can view **Travel Check results** when they are generated.

**Options:**

- `public` — travel results are visible to all players
- `gmOnly` — travel results are only shown to the GM

**Default:** `public`  
**Reload Required:** Yes

---

## Item Forge Edit Mode

Controls how **Item Forge** is exposed to players.

**Options:**

- `public` — players can access and use the full Item Forge
- `gmOnly` — only the GM gets the full forge; players may only get limited interaction
- `locked` — Item Forge is visible, but editing is restricted
- `hidden` — Item Forge is hidden from players

**Default:** `gmOnly`  
**Reload Required:** Yes

---

## Enable Keywords

Controls whether **keyword prompts** are included in Travel Check results.

When enabled, Lookfar can display randomized localized keywords such as terrain or trait prompts during travel result generation.

**Default:** `false`  
**Reload Required:** No

---

## Use Variant Travel Rules

Controls whether Lookfar uses the **variant travel rules** instead of the standard Travel Check rules.

When enabled, Travel Check uses the alternate rule logic defined by the module instead of the default outcome behavior.

**Default:** `false`  
**Reload Required:** No

---

## Use Variant Damage Rules

Controls whether Lookfar uses the **variant damage rules** for generated items and related treasure logic.

This affects how certain generated bonuses and value-based item outcomes are calculated.

**Default:** `false`  
**Reload Required:** No

---

## Discovery Effect Roll Table

Lets you override the built-in discovery effect pool with a **custom RollTable**.

If set to `default`, Lookfar uses its built-in localized discovery effects instead.

**Default:** `default`  
**Reload Required:** No

---

## Discovery Source Roll Table

Lets you override the built-in discovery source pool with a **custom RollTable**.

If set to `default`, Lookfar uses its built-in localized discovery sources instead.

**Default:** `default`  
**Reload Required:** No

---

## Danger Effect Roll Table

Lets you override the built-in danger effect pool with a **custom RollTable**.

If set to `default`, Lookfar uses its built-in localized danger effects instead.

**Default:** `default`  
**Reload Required:** No

---

## Danger Source Roll Table

Lets you override the built-in danger source pool with a **custom RollTable**.

If set to `default`, Lookfar uses its built-in localized danger sources instead.

**Default:** `default`  
**Reload Required:** No

---

## Custom Treasure Roll Table

Lets you choose a **custom RollTable** for treasure generation.

If set to `default`, Lookfar uses its normal built-in treasure generation behavior instead of a custom table override.

**Default:** `default`  
**Reload Required:** No

---

## Monster Compendium

Selects which **Actor compendium** Lookfar should use for the **Conflict Builder** monster source.

This setting only lists compendiums that contain `Actor` documents.

If no Actor compendiums exist, the setting shows a placeholder entry instead.

**Default:** first available Actor compendium  
**Reload Required:** Yes

---

## Battle Scene Name

Selects which **Scene** Lookfar should use as the **Battle Scene** for Conflict Builder behavior.

If no scenes exist in the world, the setting shows a placeholder entry instead.

**Default:** first available scene  
**Reload Required:** Yes

---

## Notes

- Roll table settings are populated dynamically from the world’s existing RollTables.
- If RollTables are created, renamed, or deleted, Lookfar refreshes those choices automatically in the settings UI.
- The **Monster Compendium** and **Battle Scene Name** settings are populated from the world’s currently available Actor compendiums and scenes.
- Some settings are currently tied to systems or tools that may be reserved for future or not-yet-enabled features, such as **Conflict Builder**.