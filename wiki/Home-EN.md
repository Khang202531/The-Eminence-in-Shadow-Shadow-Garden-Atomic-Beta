# 🌑 The Eminence in Shadow: Shadow Garden & Atomic — v1.1.0 Beta Wiki (English)

<div align="center">
<img src="images/icon.png" alt="Shadow Garden Icon" width="140" />

**Welcome to the Official English Strategy & Technical Specification Wiki for _The Eminence in Shadow: Shadow Garden & Atomic_ (v1.1.0 Beta for Forge 1.20.1 and NeoForge 1.21.1).**

🌐 **Language / 言語切替**: **[🇯🇵 日本語 Wiki (Switch to Japanese)](Home.md)** ｜ **🇺🇸 English Wiki (Current)**
</div>

---

## What's new in v1.1.0 Beta

- **Shadow `1,000 HP` Apex Rebalance**: Lord Shadow is anchored at **`1,000.0` Max HP** as the #1 strongest entity, with all 26 bosses, field mobs, player weapons, parry counters, `I am Atomic.` variants (`1,000` Base / `1,500` All-Range), and Shadow Garden Rank scaling (`+48%` Damage / `+24%` Slime Mitigation at Rank 8) rebalanced accordingly.
- **16-Character Origin Selection (`origin_selector`)**: Right-click an Origin Selection Grimoire to choose a character. The selection screen shows live 64×64 skin portraits, full-body previews & weapon icons across all 16 characters. Initial claim grants Character Attire (`85%` conductivity + unique traits) and signature weapon(s); subsequent Survival uses switch Origin cleanly without gear duplication, and Tier-2 Slime Bodysuits inherit your chosen Origin.
- **Jet-Black Slime Orb (`black_slime_orb`) & Slime Gear**: Added the spherical black slime weapon featuring Finger Slime Bow, Rapid Shot, Tendril Lance, Slime Shell, and `I am the All-Range Atomic.`, plus `slime_multitool`, `slime_dart`, `super_slime_block`, and `skill_tuning_table`.
- **Race Villages, Possessed Rescue, Bandits & Member Slime Suit**: Added Beastkin/Elf/Human villages & abandoned ruins, natural spawns (`bandit`, `bandit_archer`, `cult_acolyte`, `possessed`), curing Possessed for `mana_infused_slime` to craft `member_slime_suit_*` and upgrade into `slime_suit_*`, plus `/shadowbuild` (12 structures).

[Installation](01-Getting-Started-and-Controls-EN.md) | [Zenith Atomic](04-I-Am-Atomic-EN.md) | [Weapon stats](05-Weapons-and-Artifacts-EN.md) | [Boss guide](06-Bosses-and-Companions-EN.md)

---

## 🧭 English Wiki Chapters Navigation

> 🇯🇵 日本語のWikiページ一覧は **[日本語 Wiki ホーム (`Home.md`)](Home.md)** をご覧ください。

| Chap. | English Page Link | Japanese Page Link | Contents Overview |
| :-: | :--- | :--- | :--- |
| **01** | **[Getting Started, Controls & Progression Guide](01-Getting-Started-and-Controls-EN.md)** | **[JA Chap. 01](01-Getting-Started-and-Controls.md)** | Installation requirements, complete keybindings reference, and the **8-Step Survival Progression Route from 7th Seat Eta to Lord Shadow** |
| **02** | **[Mana (MP), 99% Conductivity & Slime Bodysuit](02-Mana-and-Slime-Bodysuit-EN.md)** | **[JA Chap. 02](02-Mana-and-Slime-Bodysuit.md)** | Mana Conductivity formulas (`10% → 50% → 99%`), `7,000` Max MP resonance scaling, Mana Shield Defense (`1 DMG = 10 MP`), **`v1.0.6` 3D Sculpted Shadow Coat (3-joint 9-panel skirt & emissive glow)** & Civilian Disguise (`V`) |
| **03** | **[Action Combat, Just-Guard Parry & 7 Status Marks](03-Combat-Parry-and-Status-Marks-EN.md)** | **[JA Chap. 03](03-Combat-Parry-and-Status-Marks.md)** | Slime Guard, Just-Guard Parry (`7 ticks` window & 6 parry rewards), **Posture Break** damage multipliers, High-Speed Dash, and the **7 Combat Marks (Twin Fang, Bleed, Steel Thread, Hellfire, Calamity Break, Depravity, Magic Inhibition)** |
| **04** | **[Ultimate Art: "I am Atomic." Engine & All Modes](04-I-Am-Atomic-EN.md)** | **[JA Chap. 04](04-I-Am-Atomic.md)** | Chant timeline & Nakanishi Pre-Blast Silence, **3 Posture-Controlled Modes (Standard Sphere / Ep.5 Directional Beam / Ep.20 Zenith Dome and Magic Circle)**, and all 5 Atomic variants |
| **05** | **[Weapons, Artifacts & Gadgets Catalog](05-Weapons-and-Artifacts-EN.md)** | **[JA Chap. 05](05-Weapons-and-Artifacts.md)** | Complete stats, MP costs, cooldowns, and damage formulas for Shadow/Cid weapons (incl. Jet-Black Slime Orb), **7 Seven Shadows weapons**, 12 Hero/Witch/Cult/Lambda weapons, and Mitsugoshi/Slime gear |
| **06** | **[All 26 Bosses, World Mobs & Covenant](06-Bosses-and-Companions-EN.md)** | **[JA Chap. 06](06-Bosses-and-Companions.md)** | **Apex Lord Shadow (`1,000 HP`)**, Seven Shadows, John Smith, **17 Kagemasu/Cult Bosses**, Bandits/Cultists/Possessed/Villages, and the **22-Character Companion System** |
| **07** | **[Complete 63 Crafting Recipes Reference](07-Crafting-Recipes-EN.md)** | **[JA Chap. 07](07-Crafting-Recipes.md)** | Full crafting grids for Member & Slime Suits, weapons, Black Slime Orb, tools/gear, 8 canon boss resonators, and 18 Kagemasu/Cult boss resonators |
| **08** | **[Advancements, Commands, Config & Architecture](08-Commands-Config-and-Advancements-EN.md)** | **[JA Chap. 08](08-Commands-Config-and-Advancements.md)** | All 19 gameplay advancements (+ 6 recipe unlocks), `/mana` & `/shadowbuild` commands, all 21 `eminence_shadow-common.toml` options, and LUT/Zero-Alloc optimizations |
| **📄** | **[Single-File Master Specification (`WIKI_SPECIFICATION.md`)](WIKI_SPECIFICATION.md)** | — | Combined bilingual master technical specification in a single document |

---

## 🗺️ System Architecture Overview

```mermaid
flowchart TD
    subgraph PlayerCore["1. Mana & Slime Bodysuit Core (Chap. 02)"]
        Suit["Slime Bodysuit (4 Pieces)<br/>Mana Conductivity 10% → 99%"]
        Shield["Mana Conversion Shield<br/>1 DMG = 10 MP / 10 MP Fall Absorption"]
        Morph["v1.0.6 3D Sculpted Shadow Coat & Disguise (V)<br/>3-Joint 9-Panel Skirt, Glow Layer & Blade Materialization"]
    end

    subgraph CombatCore["2. Action Combat & 7 Status Marks (Chap. 03)"]
        Parry["Just-Guard Parry (Shift 7t)<br/>+25 MP, Projectile Deflect & Weapon Counter"]
        Break["Posture Break<br/>Cancels Mist/Stealth/Armor & 1.45x-2.0x Damage"]
        Marks["7 Combat Marks & Status Engine<br/>Twin Fang / Bleed / Steel Thread / Hellfire / Calamity / Depravity / Inhibition"]
    end

    subgraph ArsenalCore["3. 3D Weapons, Black Slime Orb & I am Atomic (Chap. 04 & 05)"]
        Weapons["3D Weapons, Black Slime Orb & Slime Gear<br/>Cycle Multi-Skill Arts with Z / Shift+Z"]
        Atomic["Ultimate Art: 'I am Atomic.'<br/>3 Posture Modes (Sphere / Ep.5 Beam / Ep.20 Pre-Dome & Zenith Pillar) × 5 Variants"]
    end

    subgraph BossCore["4. All 26 Bosses (1,000 HP Apex) & Covenant (Chap. 06)"]
        Rank["Canon 8 Bosses & Shadow Garden Rank (0→8)<br/>+48% Attack / +2,000 MP / +48 MP/s / +24% Mitigation"]
        Allies["22 Companions & World Villages/Mobs<br/>Follow Guard / Aggressive Hunt / Hold Position / Sparring / Unison"]
    end

    Suit --> Shield
    Suit --> Morph
    Suit --> Weapons
    Parry --> Break
    Break --> Rank
    Marks --> Rank
    Weapons --> Atomic
    Atomic --> Rank
    Rank --> Allies
```

---

## 📊 Content Summary at a Glance

| Category | Count | Breakdown & Highlights |
| :--- | :---: | :--- |
| **Custom 3D Weapons, Artifacts & Gear** | **38** | 10 Shadow/Cid items (incl. Jet-Black Slime Orb) + 7 Seven Shadows weapons + 12 Hero/Witch/Cult/Lambda weapons + 9 Grimoire/Signal/Slime tools, blocks & treats |
| **Armor Sets (3 Tiers)** | **12 pcs** | Operative Slime Suit (4 pcs, 85%), **16-Character Attire (4 pcs, 85%)**, Full Slime Bodysuit (4 pcs, 99% & 3D Shadow Coat transformation) |
| **Multi-Phase Boss Entities** | **26** | Apex Lord Shadow (`1,000 HP`) + 7 Seven Shadows + John Smith + 17 Kagemasu Heroes/Numbers & Cult Executives |
| **Field Mobs, Possessed & Villagers** | **8 + Villages** | Bandits, Bandit Archers, Cult Acolytes, Possessed, Shadow Garden Members & Beastkin/Elf/Human Villages |
| **Recruitable Companions (Covenant)** | **22** | Every boss except the 3 Cult Executives (Fenrir, Ragnarok, Nelson) and Lord Shadow himself can be recruited as an AI companion |
| **Boss Summoning Resonators & Spawn Eggs** | **26 + Eggs** | 26 craftable 3D Resonators + 34 creative Spawn Eggs (26 Bosses + 8 Field Mobs/NPCs) |
| **Survival Crafting Recipes** | **64** | Automatically unlocked in the vanilla Recipe Book (6 unlock advancements) and viewable in JEI |
| **Custom Advancements** | **19** | Full progression tree from Origin awakening, Member/Slime Suits & curing Possessed to conquering the Seven Shadows, Lord Shadow & `I am Atomic.` |
