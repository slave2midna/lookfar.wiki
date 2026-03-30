This page is intentionally brief for now. Lookfar GM Assistant has not yet had enough widely reported issues to justify a large troubleshooting guide, so this page is currently focused on formatting help and one of the most common questions users run into.

---

## No Loot Generated

If a Treasure Roll returns **No Loot Generated**, the most common cause is that the selected item types do not match what can actually be created within the current **Reward Budget**. Lookfar does not force an invalid result. If the checked loot categories cannot produce an item within the chosen constraints, no loot will be generated.

For example:

- If the **Reward Budget** is `100`
- And the only checked item type is **Weapons**

then no weapon may be eligible for generation at that budget, so the result will be **No Loot Generated**.

### How to Fix It

If you want to make sure loot can generate, try one of the following:

- Increase the **Reward Budget**
- Increase the **Party Level**
- Check **Ignore Budget** to remove budget restrictions entirely

For testing purposes, a good quick check is to:

- Set the Reward Budget to at least `1000`
- Raise the party level
- Or enable **Ignore Budget**

This helps confirm that the generator is working and that the issue is simply the current loot constraints, not a broken installation. 

Reward budget rules are found inside the Fabula Ultima Core rulebook, or the [[Treasure Roll]] page.