# 01. Getting Started, Controls & Progression Guide

🌐 **Language / 言語切替**: **[🇯🇵 日本語版はこちら](01-Getting-Started-and-Controls.md)** ｜ **🇺🇸 English (Current)**

[🏠 Return to English Wiki Home](Home-EN.md) ｜ [Next Chapter: 02. Mana, 99% Conductivity & Slime Bodysuit ➔](02-Mana-and-Slime-Bodysuit-EN.md)

---

## 1. System Requirements & Installation

| Requirement | Forge | NeoForge |
| --- | --- | --- |
| Mod version | v1.1.0 Beta | v1.1.0 Beta |
| Minecraft | `1.20.1` | `1.21.1` |
| Tested loader | Forge `47.4.28` | NeoForge `21.1.252` |
| Java | **17** | **21** |
| Required mods | None | None |

Place the mod JAR into your `mods` folder. Use the exact same version on both client and server in multiplayer. A compatible version of JEI can optionally display crafting recipes in-game.

> **🆕 `v1.1.0` Origin Selection (`origin_selector`)**. With `starterOriginSelector = true`, you receive an **Origin Selection Grimoire** on first join. Right-click it whenever you want to browse **16 characters** with live skin portraits and weapon previews (Shadow, Seven Shadows, John Smith, Victoria, Claire, Beatrix, Yukime, Aurora, Elisabeth, Fenrir) to receive their 4-piece **Character Attire** (`85%` conductivity + unique passive/combat traits) and signature weapon(s) once; crafting and reusing the Grimoire later switches your Origin and re-attunes carried attire without duplicating gear, and upgrading to Tier-2 Slime Bodysuit seamlessly preserves your chosen Origin!

---

## 2. Complete Controls & Keybindings Reference

All custom keybindings can be rebound freely in Minecraft under **Options → Controls → Key Binds → The Eminence in Shadow**.

| Action | Default Input | Trigger Conditions & Detailed Mechanics |
| :--- | :---: | :--- |
| **Cycle Weapon Skill / Mode (Next)** | `Z` Key | Cycles the active skill or firing mode of the held mod weapon/artifact forward. The active skill name and effective MP cost are displayed on the bottom-left HUD and action bar. |
| **Cycle Weapon Skill / Mode (Previous)** | `Shift + Z` | Cycles the active skill or firing mode of the held mod weapon/artifact backward in reverse order. |
| **Activate Skill / Charge Magic Bow** | `Right-Click` | Spends MP to execute the currently selected skill. For Beta's *Jet-Black Snipe Bow*, hold `Right-Click` in Snipe Mode for **1.6 seconds (32 ticks)** to overcharge into **Overcharged Fatality**. |
| **Slime Guard** | Hold `Shift` (Sneak) | Active while holding any mod skill weapon or wearing at least 1 Slime Bodysuit piece. Mitigates incoming damage by **`85%` (with weapon)** or **`75%` (unarmed in suit)** at a cost of `1.5 MP` per hit. |
| **Just-Guard Parry Counter** | Press `Shift` right before impact | Triggered when hit within **`7 ticks (0.35 seconds)`** of starting a guard. Completely nullifies damage (**100% immunity**), restores **`+25 MP`**, reflects projectiles at **1.75× speed**, fires a weapon-specific counter slash, and inflicts **[Posture Break]** on bosses! |
| **High-Speed Movement (Shadow Dash / Rapid Dash)** | `Space × 2` (Ground or Air) | Double-tap jump within `8 ticks`. Triggers **unlimited Shadow Dash** while holding the *Jet-Black Sword*, *Jet-Black Slime Orb*, or unarmed in a full Slime Bodysuit, or **3-charge Rapid Dash** while holding Alpha's *Blade of Shadow* (or wearing matching Character Attire). Grants `36 ticks (1.8s)` of complete fall damage immunity. |
| **Materialize / Absorb "Jet-Black Sword"** | Full Suit + **Empty-Hand `Shift + Right-Click`** (Skill 9 to absorb) | Once you have defeated Lord Shadow at least once to unlock mastery, wearing all 4 Slime Bodysuit pieces and pressing **`Shift + Right-Click` with an empty main hand** spends `10 MP` to materialize the *Jet-Black Sword* directly out of your suit. Use Skill 9 (*Absorb into Suit*) to re-absorb it for `+150 MP`. |
| **Toggle Slime Suit Exterior / Civilian Disguise** | `V` Key | While wearing the full 4-piece Slime Bodysuit, toggles between the **`v1.0.6` 3D sculpted & glowing Shadow Coat exterior** and your normal player skin (**Civilian Disguise**). **99% Mana Conductivity and all defensive shields remain 100% active while disguised.** |
| **Cycle Companion AI Mode / Mana Heal** | `Right-Click` Companion | If an allied companion's HP is below 92%, transfers `20 MP` to **heal 25% of their Max HP (minimum 40 HP)**. When at full HP, cycles their tactical AI mode (**Follow & Guard → Aggressive Hunt → Hold Position**). |
| **Friendly Sparring (Mock Battle)** | `Shift + Right-Click` Companion | Fully heals the allied companion and temporarily restores their full boss stats to begin a **friendly sparring match**. |

---

## 3. Recommended Survival Progression Guide (Step-by-Step Route)

The mod features a structured RPG progression system where conquering the canon bosses raises your **Shadow Garden Ranking (Rank 0 → 8)**, permanently boosting your Max MP, MP Regeneration, Melee/Magic Attack Power, and Damage Mitigation.

```mermaid
flowchart TD
    S0["[Preparation] Pick a Starter Origin OR hold Right-Click on Slime Balls to charge Mana-Infused Slime<br/>Craft Member Slime Suit (85%) -> Upgrade to Full Slime Bodysuit (99% Conductivity!)"] --> S1
    S1["[Step 1: Rank 0→1] Summon & Defeat 7th Seat Eta (300 HP, 'Violet Star Magic Resonator')<br/>Reward: 'Eta's Secret Experimental Apparatus' (Enemy Analysis HUD & Slime Drones)"] --> S2
    S2["[Step 2: Rank 1→2] Summon & Defeat 3rd Seat Gamma (420 HP, 'Blue-Gold Mitsugoshi Resonator')<br/>Tip: Guard her clumsy trip explosion and punish her 2-second [Tripped!] vulnerability!"] --> S3
    S3["[Step 3: Rank 2→3] Summon & Defeat 2nd Seat Beta (360 HP, 'Azure-Silver Magic Resonator')<br/>Tip: Watch for the red laser sight & audio cue, then Just-Guard Parry to reflect her snipe!"] --> S4
    S4["[Step 4: Rank 3→4] Summon & Defeat 5th Seat Epsilon (460 HP, 'Blue-Moon Melody Resonator')<br/>Tip: Parry her compressed sonic blades to shatter her feather-glide and knock her to the ground!"] --> S5
    S5["[Step 5: Rank 4→5] Summon & Defeat 6th Seat Zeta (520 HP, 'Shadow-Cat Stealth Resonator')<br/>Tip: Listen for the backstab chime cue while she is invisible and press Shift to parry!"] --> S6
    S6["[Step 6: Rank 5→6] Summon & Defeat 4th Seat Delta (620 HP, 'Crimson-Wolf Hunt Resonator')<br/>Tip: Time your Just-Guard Parry against her feral leaps and claw combos to break her posture!"] --> S7
    S7["[Step 7: Rank 6→7] Summon & Defeat 1st Seat Alpha (740 HP, 'Silver-Emerald Resonator')<br/>Tip: The leader of the Seven Shadows! Bring defeated Seven Shadows as allied companions to assist."] --> S8
    S8["[Final Showdown: Rank 7→8] Summon & Defeat Lord Shadow (1,000 HP, 'Jet-Black Resonator')<br/>Reward: 'Jet-Black Sword', Empty-Hand Blade Materialization & Ultimate Art 'I am Atomic.'!"] --> S9
    S9["[Post-Game Extra] Craft 'Archetype Shadow Blade' & 'Jet-Black Slime Orb'; conquer John Smith,<br/>Three Heroes, Calamity Witch Aurora, Blood Queen Elisabeth & Cult Executives (Ragnarok 950 HP, Fenrir, Nelson)!"]
```

### Early-Game Survival Tips
1. **Charge Mana-Infused Slime → Craft Member Slime Suit (`85%`) → Upgrade to Full Slime Bodysuit (`99%`)**:
   - Without slime armor (`10%` conductivity), skills cost 10× base MP. Hold `Right-Click` on a **Slime Ball** for 3 seconds to charge it into **Mana-Infused Slime (`mana_infused_slime`)**. You also earn it by holding `Right-Click` for 5 seconds on a harmless **Demon Possessed (`possessed`)** lump of flesh—found in vanilla village churches, abandoned race villages, and dark areas or lured with a **Cult Distress Seal (`possessed_signal`)**—to cure her. Use it to craft the Tier-1 **Operative Slime Suit (`member_slime_suit_*`, `85%`)**, then upgrade with Amethyst Shards & Crying Obsidian into the Tier-2 **Slime Bodysuit (`slime_suit_*`, `99%`, `3,000 Max MP`, 100% Mana Shield)**.
2. **Use "Mithril Sword", "Plain Sword", "Trusted Crowbar", and "Jet-Black Slime Orb"**:
   - Holding the **Mithril Sword** guarantees at least **50% Mana Conductivity**, while the inexpensive **Plain Sword** unleashes a hidden `+16.0` magic blade burst on jump critical hits! The **Jet-Black Slime Orb (`black_slime_orb`)** is a ranged black slime focus capable of Finger Slime Bow shots, Tendril Lances, Slime Shell defense, and even *I am the All-Range Atomic.*.
3. **Recruit Defeated Seven Shadows as Companions Immediately**:
   - Once you defeat any member of the Seven Shadows, wear your full Slime Bodysuit and `Right-Click` them (or `Shift + Right-Click` with their Resonator) to form a Covenant. Having allied companions within 20m also grants you **`+2.5 MP/s` Companion Aura regeneration per ally**!

---

[🏠 Return to English Wiki Home](Home-EN.md) ｜ [🇯🇵 日本語版はこちら](01-Getting-Started-and-Controls.md) ｜ [Next Chapter: 02. Mana, 99% Conductivity & Slime Bodysuit ➔](02-Mana-and-Slime-Bodysuit-EN.md)
