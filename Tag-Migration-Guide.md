# Tag Migration Guide

## Overview

Starting from this version 0.3.0, the Daggerheart Store module no longer uses inline description tags (`{{{N}}}`, `{{{tierX}}}`, `{{{Header}}}`) to store item metadata. That data is now stored as **item flags** under the `daggerheart-store` namespace.

If you have items configured with the old tag system — whether in world items, actor inventories, or compendium packs — you must run the migration macro **once** to convert them. The migration:

- Reads legacy tags from `system.description`
- Writes the equivalent data as item flags
- Removes the old tags from the description, leaving it clean
- Processes world items, actor-owned items, and all item compendiums automatically

---

## Requirements

- You must be logged in as **GM**
- The `daggerheart-store` module must be active and loaded
- Foundry VTT v13 or higher

---

## Step 1 — Dry Run (Recommended)

Before making any changes, run a dry run to preview exactly which items will be affected. No data is written in this mode.

1. Open the **Macro Bar** at the bottom of the Foundry interface
2. Click an empty macro slot and set the type to **Script**
3. Paste the following code:

```js
await game.daggerheartStore.migrateTags({ dryRun: true });
```

4. Click **Execute**
5. Open the browser console with `F12` and look for the table logged under `[daggerheart-store]`

**Passing condition:** You should see a table listing every item that has legacy tags, with columns showing the detected `price`, `tier`, `header`, and source (world, actor name, or compendium name). No flags are written and no descriptions are changed.

---

## Step 2 — Full Migration

Once you have reviewed the dry run output and are satisfied, run the full migration:

```js
await game.daggerheartStore.migrateTags();
```

The macro will:

1. Scan all world items
2. Scan all items embedded in world actors
3. Scan all item compendiums — locked compendiums are automatically unlocked before processing and re-locked immediately after

A notification will appear when the migration is complete. Open `F12` to see the full detailed log.

---

## What Gets Migrated

The migration only processes items whose type is in the list of valid store item types:

```
weapon, armor, consumable, loot
```

Items of any other type are skipped entirely, regardless of what is in their description.

---

## Scope: What Is Affected

| Source | Included |
|---|---|
| World items (Items sidebar) | ✅ Yes |
| Items embedded in world actors | ✅ Yes |
| World-owned compendium packs | ✅ Yes |
| Module-owned compendium packs | ✅ Yes |
| System-owned compendium packs | ✅ Yes |

> **Note:** Locked compendiums are temporarily unlocked during migration and automatically re-locked when done. If the migration is interrupted mid-pack (e.g., a network error), the pack may remain unlocked. You can re-lock it manually via **Settings → Manage Compendium Packs**.

---

## Verifying the Result

After the migration, verify a specific world item was migrated correctly:

```js
const item = game.items.getName("My Item Name");
console.log("Price:",  item.getFlag("daggerheart-store", "price"));
console.log("Tier:",   item.getFlag("daggerheart-store", "tier"));
console.log("Header:", item.getFlag("daggerheart-store", "header"));
```

For a compendium item:

```js
const pack = game.packs.get("your-module-id.your-pack-name");
const items = await pack.getDocuments();
const item = items.find(i => i.name === "My Item Name");
console.log("Price:",  item.getFlag("daggerheart-store", "price"));
console.log("Tier:",   item.getFlag("daggerheart-store", "tier"));
console.log("Header:", item.getFlag("daggerheart-store", "header"));
```

---

## Idempotency

The migration is **safe to run multiple times**. On the second run, items that were already migrated will have no legacy tags in their description, so the parser will find nothing and skip them. No flags are duplicated or overwritten.

---

## Editing Metadata After Migration

Use the **Item Tagger** tool (accessible from the store module UI) to set or update price, tier, and header on any item going forward. The Item Tagger now reads and writes flags directly — it no longer touches the item description at all.

---

## Troubleshooting

**The store shows items with no price after updating the module.**  
→ You have not run the migration yet. Execute `await game.daggerheartStore.migrateTags()` as GM.

**A compendium item is still showing old data after migration.**  
→ Confirm the item type is in the valid types list (`weapon`, `armor`, `consumable`, `loot`). Items of other types are skipped by design.

**The macro says "Only GMs can run the tag migration."**  
→ You are logged in as a player. Switch to a GM account and run the macro again.

**A compendium is stuck unlocked after a failed migration.**  
→ Go to **Settings → Manage Compendium Packs**, find the pack, and toggle the lock icon manually.
````