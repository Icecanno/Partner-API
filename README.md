# Partner
Partner is a vanilla content API mod that adds a new card type to the game. In short, you can accept a partner to accompany you at the beginning of each game. Initially 16 base partners with hand-crafted pixel art are provided. You can also create your own partner by browsing the tutorial or viewing the Partner code.

![logo-o](https://github.com/user-attachments/assets/ab06cfd7-918a-40fd-9ed0-17af7b5b9929)

## Requirements
[Steamodded](https://github.com/Steamodded/smods) `Steamodded (>=1.0.0~BETA-0323b)`

[Lovely](https://github.com/ethangreen-dev/lovely-injector) `Lovely (>=0.6)`

## Features
Initially provide 16 basic Partners.

If you have a Joker that corresponds to the Partner you accept, the Partner will become more powerful with a Buff form! The initial 16 basic Partners all have a Buff form.

The unlocking condition for all basic Partners are used the corresponding Joker to win on Gold Stake difficulty.

Click to view the [wiki page](https://balatromods.miraheze.org/wiki/Partner/Partners)

## For Mod Authors

Partner-API lets you add your own Partners using a `SMODS.Center`-style definition. Everything below is based on the API in `partner.lua`; the 24 built-in Partners in that file are also a good reference.

### 1. Registering a Partner

Define a `Partner_API.Partner` in your mod. Required parameters are `key`, `atlas`, and `pos`; cards use a `46x58` sprite cell.

```lua
Partner_API.Partner{
    key = "my_partner",
    name = "My Partner",
    unlocked = false,                 -- false = starts locked, use check_for_unlock
    discovered = true,
    pos = {x = 0, y = 0},
    atlas = "MyAtlas",                -- your SMODS.Atlas key
    config = {extra = {chips = 0, chip_mod = 3}},
    loc_vars = function(self, info_queue, card)
        return {vars = {card.ability.extra.chips, card.ability.extra.chip_mod}}
    end,
    calculate = function(self, card, context)
        if context.before then
            card.ability.extra.chips = card.ability.extra.chips + card.ability.extra.chip_mod
        end
        if context.joker_main and card.ability.extra.chips >= 1 then
            return {
                message = localize{type = "variable", key = "a_chips", vars = {card.ability.extra.chips}},
                chip_mod = card.ability.extra.chips,
                colour = G.C.CHIPS,
            }
        end
    end,
    check_for_unlock = function(self, args)
        -- return true when the unlock condition is met
    end,
}
```

Partner definitions live in `G.P_CENTER_POOLS["Partner"]` and are available in your collection automatically.

### 2. Partner-specific fields

In addition to normal `SMODS.Center` fields, these are recognized:

| Field | Default | Meaning |
|---|---|---|
| `config` | `{}` | Persistent ability table, copied to `card.ability` (saved with the run). |
| `link_config` | `{}` | `{joker_key = level}` for the Buff form (see section 5). |
| `badges_info` | `nil` | Extra badge text shown on the Partner; localization keys or raw strings. |
| `unlocked` | `true` | Whether the Partner starts unlocked. |
| `discovered` | `false` | Whether it appears as discovered in the collection. |
| `no_quips` | `false` | Disable automatic speech bubbles for this Partner. |
| `individual_quips` | `false` | Use this Partner's own quips before shared ones (see section 6). |

### 3. Ability callbacks

- **`calculate(self, card, context)`** — main scoring/effect hook, called like a Joker's `calculate`. Receives all standard SMODS contexts plus the Partner-only contexts in section 4. Return a normal effect table, or `{duplication = true, ...}` — see below.
- **`calculate_cash(self, card)`** — return a dollar amount to add at end-of-round cash out (shown as a "partner" row).
- **`calculate_begin(self, card)`** — run once right after the Partner is selected at the start of a run (e.g. to add a Joker slot).
- **`loc_vars(self, info_queue, card)`** — return `{vars = {...}}`, or `{key = "...", vars = {...}}` to switch description text (e.g. for a Buff form).
- **`check_for_unlock(self, args)`** — return `true` to unlock the Partner.

To trigger an effect multiple times (e.g. a retrigger), return `ret` with `ret.duplication = true` and `ret` as a list of effect tables; the API handles `SMODS.trigger_effects` / `SMODS.insert_repetitions` for you.

### 4. Partner-only contexts

These are passed to `calculate` in addition to the usual SMODS contexts:

| Context | When |
|---|---|
| `context.partner_pet` | Moving the mouse back and forth over the Partner card. |
| `context.partner_click` | Clicking the Partner card (when no speech bubble is showing). |
| `context.partner_R_click` | Right-click / controller B button on the Partner card. |
| `context.playing_card_added` | Playing cards are added; `context.cards` holds them. |

### 5. Buff form (`link_config`)

Give a Partner `link_config = {j_joker = 1}` to link it to a Joker. When the player owns that Joker, `self:get_link_level()` returns the highest linked level, and the description shows a "Buffed lvl." badge. Built-in Partners check `get_link_level()` inside `loc_vars` / `calculate` to swap text or boost values — you can do the same to make a Partner stronger when its Joker is present.

### 6. Quips & speech bubbles

Partners speak through speech bubbles. Register lines under `misc.quips` in your localization file using these key patterns:

- `<partner_key>_<n>` — personal quips (set `individual_quips = true` on your `Partner_API.Partner` to use them).
- `<partner_key>_<category>_<n>` or `<partner_key>_<tier>_<n>` — personal quips for a specific `category` (`pet`, `round1`, `ending`, or your own) or pet tier (`low`, `medium`, `high`).
- `general_<n>`, `low_<n>`, `medium_<n>`, `high_<n>`, `ending_<n>` — shared quips used as the fallback pool.

Personal quips are tried first, then the shared pool; keys are matched by exact `<prefix><number>` (no substring matches, and an empty pool never errors). To make a partner talk from your own `calculate` hook, or to show custom text:

```lua
card:say_partner_quip()                       -- auto-pick a quip
card:say_partner_quip("my_partner_pet_1")     -- a registered quip key
card:say_partner_quip("You've got this!")     -- raw text
card:say_partner_quip({"Line 1", "Line 2"})   -- multiple lines
card:say_partner_quip("my_key", {vars})       -- registered quip with localize vars
```

### 7. `Partner_API.inject(...)`

A helper to adjust an existing Partner's definition (including Partners from other mods) without replacing the whole thing:

```lua
Partner_API.inject("jimbo", "config.extra", {chip_mod = 5})   -- merge (default)
Partner_API.inject("jimbo", "config.extra.chip_mod", 5, "set") -- set a value
Partner_API.inject("jimbo", "config.extra.chip_mod", nil, "del") -- delete a key
```

Modes: `"merge"` (default, merges a table), `"set"` (assigns a value), `"del"` (removes a key). Missing intermediate tables are created automatically for `merge`/`set`; invalid paths or arguments return `false` instead of erroring. It returns `true` on success.

### 8. Localization

Partner names, descriptions, and unlock text go under `descriptions.Partner` in your localization file, keyed by your Partner's `key`:

```lua
descriptions = {
    Partner = {
        my_partner = {
            name = "My Partner",
            text = {
                "Gains {C:chips}+#1#{} Chips",
                "per hand played",
            },
            unlock = {
                "Win a run with",
                "{C:attention}Joker{} on",
                "{C:attention}Gold Stake{} difficulty",
            },
        },
    },
}
```

Quips go under `misc.quips` (see section 6). If a key is missing, the game shows `ERROR` — keep `en-us` and `zh_CN` in sync when adding text.

