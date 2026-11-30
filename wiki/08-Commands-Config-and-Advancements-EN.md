# 08. Advancements, `/mana` Commands, Config & Technical Architecture

🌐 **Language / 言語切替**: **[🇯🇵 日本語版はこちら](08-Commands-Config-and-Advancements.md)** ｜ **🇺🇸 English (Current)**

[⬅ Prev: 07. All 63 Crafting Recipes](07-Crafting-Recipes-EN.md) ｜ [🏠 English Wiki Home](Home-EN.md)

---

## 1. Advancements Reference (19 Gameplay + 6 Recipe Unlock Advancements)

### 1.1 Main Gameplay Advancement Tree (19 Advancements)

```mermaid
flowchart LR
    Root["The Eminence in Shadow<br/>(root)"] --> OriginAwakened["A Shadow's New Path<br/>(origin_awakened)"]
    Root --> Rescue["The First Member of Shadow Garden<br/>(possessed_rescue)"]
    Rescue --> Rare["A Legendary Number Joins the Ranks<br/>(rare_member_rescued)"]
    Rescue --> Sanctuary["Conqueror of the Sanctuary<br/>(sanctuary_conquered)"]
    Rescue --> Bounce["Super Slime Launchpad<br/>(super_slime_bounce)"]
    Rescue --> MemberSuit["Operative in Dark Slime<br/>(member_slime_suit)"]
    MemberSuit --> Suit["99% Mana Conductivity<br/>(slime_suit)"]
    Suit --> Parry["Read Like an Open Book<br/>(posture_break)"]
    MemberSuit --> Eta["Deconstruction Denied<br/>(eta_defeat)"]
    Eta --> Gamma["Mitsugoshi Implosion<br/>(gamma_defeat)"]
    Gamma --> Beta["Counter-Snipe Mastery<br/>(beta_defeat)"]
    Beta --> Epsilon["Silencing the Moonlight<br/>(epsilon_defeat)"]
    Epsilon --> Zeta["Catching the Phantom<br/>(zeta_defeat)"]
    Zeta --> Delta["Taming the Red Wolf<br/>(delta_defeat)"]
    Delta --> Alpha["Surpassing the First Seat<br/>(alpha_defeat)"]
    Alpha --> Complete["Conqueror of the Seven Shadows<br/>(seven_shadows_complete)"]
    Complete --> Shadow["The Pinnacle of Shadow<br/>(shadow_defeat)"]
    Shadow --> Atomic["I am Atomic.<br/>(i_am_atomic)"]
```

| Advancement ID | Title (EN / JA) | Unlock Condition | Frame Type |
| :--- | :--- | :--- | :---: |
| `root` | **The Eminence in Shadow** / *陰の実力者になりたくて！* | Equip slime-based attire to enter the world of Shadow Garden | Task |
| `origin_awakened` | **A Shadow's New Path** / *陰の始まりを継ぐ者* | Select your starting Character Origin and claim your Character Attire & signature weapon | Goal |
| `possessed_rescue` | **The First Member of Shadow Garden** / *シャドウガーデン最初の仲間* | Hold `Right-Click` on a Demon Possessed for 5 seconds (or use *Recovery Atomic*) to purify her | Goal |
| `rare_member_rescued` | **A Legendary Number Joins the Ranks** / *希少ナンバーズの救出* | Recruit Omega, Chi, or Pi by purifying a Demon Possessed | Challenge |
| `sanctuary_conquered` | **Conqueror of the Sanctuary** / *聖域の攻略者* | Defeat Archbishop Nelson or an Olivier Replica inside the Sanctuary Cathedral | Challenge |
| `super_slime_bounce` | **Super Slime Launchpad** / *スーパースライム跳躍台* | Bound skyward off a `Super Slime Block` without taking fall damage | Task |
| `member_slime_suit` | **Operative in Dark Slime** / *漆黒スライムの見習い隊員* | Equip the full 4-piece Operative Slime Suit (`85%` conductivity) | Task |
| `slime_suit` | **99% Mana Conductivity** / *魔力伝導率 99%* | Equip all 4 pieces of the Tier-2 Slime Bodysuit simultaneously | Goal |
| `posture_break` | **Read Like an Open Book** / *見切った……そこが隙だ* | Shatter a boss's posture using a Just-Guard Parry | Goal |
| `eta_defeat` | **Deconstruction Denied** / *第七席の解析突破* | Defeat 7th Seat Eta | Task |
| `gamma_defeat` | **Mitsugoshi Implosion** / *ミツゴシの暴走を鎮めて* | Defeat 3rd Seat Gamma | Task |
| `beta_defeat` | **Counter-Snipe Mastery** / *精密魔導狙撃の打破* | Defeat 2nd Seat Beta | Task |
| `epsilon_defeat` | **Silencing the Moonlight** / *蒼月の旋律を断ち切る* | Defeat 5th Seat Epsilon | Task |
| `zeta_defeat` | **Catching the Phantom** / *影猫の闇を見破る者* | Defeat 6th Seat Zeta | Task |
| `delta_defeat` | **Taming the Red Wolf** / *狂乱の紅狼を制す力* | Defeat 4th Seat Delta | Task |
| `alpha_defeat` | **Surpassing the First Seat** / *七陰第一席を超えし者* | Defeat 1st Seat Alpha | Challenge |
| `seven_shadows_complete` | **Conqueror of the Seven Shadows** / *七陰全席制覇* | Defeat all 7 members of the Seven Shadows | Challenge |
| `shadow_defeat` | **The Pinnacle of Shadow** / *陰の頂き――さらなる深淵へ* | Defeat Lord Shadow | Challenge |
| `i_am_atomic` | **I am Atomic.** / *I am Atomic.* | Cast and detonate any *"I am Atomic."* ultimate art yourself | Challenge |

### 1.2 Automatic Recipe Book Unlock Advancements (6 Advancements Covering All 63 Recipes)
Stored under `data/eminence_shadow/advancements/recipes/`, automatically unlocking recipes in the vanilla Recipe Book when you obtain their key materials:
- `possessed_rescue_recipes`: Obtaining `Mana-Infused Slime` unlocks the 4 Operative Suit pieces, 4 Slime Bodysuit upgrades, *Jet-Black Slime Orb*, *Origin Selection Grimoire*, and Slime gear (14 recipes)
- `slime_core_recipes`: Obtaining a `Slimeball` unlocks *Cult Distress Seal* and the 8 canon boss resonators (9 recipes)
- `starter_weapons`: Obtaining an `Iron Ingot` unlocks early-game weapons and tools (*Trusted Crowbar*, *Plain Sword*, etc. — 7 recipes)
- `amethyst_and_kagemasu_resonators`: Obtaining an `Amethyst Shard` unlocks *Mithril Sword* and all 18 Kagemasu/Cult resonators (19 recipes)
- `netherite_relic_weapons`: Obtaining a `Netherite Ingot` unlocks *Archetype Shadow Blade* and the 11 Three Heroes, Witch, Blood Queen, Cult & Lambda weapons (12 recipes)
- `mitsugoshi_treats`: Obtaining `Cocoa Beans` unlocks *Mitsugoshi Special Chocolate* & *Mitsugoshi Roasted Blend Coffee* (2 recipes)

---

## 2. `/mana` & `/shadowbuild` Command Reference

| Command Syntax | Required OP Level | Function & Output |
| :--- | :---: | :--- |
| `/mana get` | Level `0` (All Players) | Displays your current MP / Max MP, current Mana Conductivity (`%`), and effective natural regeneration rate (`MP/s`). |
| `/mana fill` | Level `2` (OP) | Instantly refills the executing player's current MP to 100% of Max MP. |
| `/mana set <amount>` | Level `2` (OP) | Sets the executing player's current MP to the specified value (`0.0 – MaxMP`). |
| `/mana max <amount>` | Level `2` (OP) | Sets the executing player's base Max MP (`>= 10.0`, before Slime Suit, weapon resonance, and Rank bonuses). |
| `/mana regen <rate>` | Level `2` (OP) | Sets the executing player's base natural MP regeneration rate (`MP/s`, `>= 0.0`). |
| `/mana origin reset` / `/mana origin set <origin>` | Level `2` (OP) | Resets claimed Character Origin (granting a new Origin Grimoire) or switches active Origin & attire. |
| `/shadowbuild list` | Level `2` (OP) | Lists all 12 built-in architectural structures (Alexandria, Mitsugoshi Flagship, Midgar Academy, Colosseum, Crimson/White/Black Towers, Sanctuary Cathedral, Oriana Palace, Diabolos Underground, Canal Townhouse, Baron Kagenou Manor). |
| `/shadowbuild place <name> [<rot> <mode> <npcs>]` | Level `2` (OP) | Places a structure (`auto/none/cw_90/180/ccw_90` rotation, `front/center/corner` origin, optional NPCs). Revert the last placement with `/shadowbuild undo`. |

---

## 3. Configuration File (`config/eminence_shadow-common.toml` — 21 Options Total)

| Config Key | Type | Default | Valid Range | Detailed Description |
| :--- | :---: | :---: | :---: | :--- |
| `blastRadius` | Int | `100` | `8 – 100` | Explosion and crater radius (in blocks) of standard `I am Atomic.`. *All-Range Atomic* scales to 125% (up to `125`, hard cap `127`). |
| `expandSpeed` | Double | `1.0` | `0.1 – 4.0` | Blocks the `I am Atomic.` singularity dome expands per tick (`1.0` = 1 radial shell per tick). |
| `blastDamage` | Double | **`1000.0`** | `0.0 – 1000000.0` | Baseline Atomic damage scaling anchor (`config / 1000.0` scales Normal=`1,000`, All-Range=`1,500`, Catastrophe=`1,250`, and Archetype=`750`; default **`1000.0`** = `1.0×`). Zenith deals zero damage at any setting. |
| `destroyBlocks` | Boolean | `true` | `true / false` | Whether destructive `I am Atomic.` modes vaporize terrain blocks (`false` disables block destruction; also respects `mobGriefing = false`). |
| `blocksPerTick` | Int | `40000` | `100 – 500000` | **Maximum blocks removed per tick** during crater generation. |
| `cooldownTicks` | Int | `600` | `0 – 72000` | Cooldown after casting `I am Atomic.` (`600 ticks = 30.0s`; `40-tick` floor enforced). |
| `casterImmune` | Boolean | `true` | `true / false` | Whether the caster is immune to their own `I am Atomic.` blast. |
| `fastCraterMode` | Boolean | `true` | `true / false` | Suppresses block item drops (`UPDATE_SUPPRESS_DROPS`) during crater vaporization to minimize lag spikes. |
| `crossModNonPlayerScale` | Double | `3.0` | `1.0 – 20.0` | Outgoing damage multiplier when bosses or Slime Drones attack **non-player entities**. |
| `bossPowerMultiplier` | Double | `1.0` | `0.5 – 10.0` | Global multiplier applied to hostile bosses' Max HP and Attack Damage. |
| `bossSingleHitDamageCapRatio` | Double | `0.20` | `0.0 – 1.0` | Max fraction of a boss's Max HP per non-*Atomic* hit (`0.20 = 20%`, relaxed `1.4×` to `28%` during Posture Break; `0.0` disables). |
| `challengeModdedBosses` | Boolean | `true` | `true / false` | Whether hostile bosses proactively engage nearby modded bosses and strong hostiles. |
| `clientAuraDensity` | Double | `1.0` | `0.0 – 2.0` | Client-side ambient aura particle density multiplier (`0.0` disables). |
| `maxConcurrentAtomics` | Int | `0` | `0 – 16` | Maximum simultaneous active Atomic blasts on the server (`0` = unlimited; `1–2` recommended on servers). |
| `simpleWeaponSkillsOnly` | Boolean | `false` | `true / false` | Trims large weapon skill lists to 3 normal skills + 1 ultimate (4 slots total) for simplified multiplayer/beginner use. |
| `possessedNaturalSpawn` | Boolean | `true` | `true / false` | Whether harmless Demon Possessed lumps of flesh spawn naturally in dark Overworld areas and vanilla village churches. |
| `superSlimeBounceMultiplier` | Double | `2.2` | `1.0 – 4.0` | Vertical launch multiplier applied by Super Slime Blocks. |
| `disabledSkills` | List | `[]` | String List | Blacklist of disabled weapon skill IDs or translation keys (e.g., `"all_range"`). |
| `spawnBuildingNpcs` | Boolean | `true` | `true / false` | Whether `/shadowbuild` structures automatically spawn their resident NPCs. |
| `starterOriginSelector` | Boolean | `true` | `true / false` | Whether new players receive an *Origin Selection Grimoire* on first world join. |
| `commonEnemiesNaturalSpawn` | Boolean | `true` | `true / false` | Whether Bandits, Bandit Archers, and Cult Acolytes spawn naturally in the Overworld. |

---

## 4. `v1.0.6` Multiplayer Optimization & Technical Architecture

1. **Asynchronous Slice Precomputation & Lock-Free Fast-Paths (`SphereDestroyer` & `DirectionalDestroyer`)**:
   - Precomputes and caches radial block offset slices on a background `CompletableFuture` thread as soon as chanting starts, skipping empty 16×16×16 `LevelChunkSection` regions to prevent TPS drops.
   - `v1.0.6` introduces a `volatile` lock-free fast-path (`allDone` / `finished`) once crater excavation finishes, eliminating `synchronized` monitor lock contention on the server thread during the aftermath phase.
2. **100%-Fidelity Trigonometric LUTs & Zero-Allocation 3D Physics (`v1.0.6`)**:
   - `AtomicBlastRenderer`: Static precomputed Look-Up Tables for the `32×48` unit sphere mesh, `16×40` geodesic dome meridian ribs, `48`-segment rings, and `16` perimeter pylons eliminate ~10,000+ `Math.sin` / `Math.cos` calls per frame while preserving 100% identical visual output.
   - `ShadowCoatModel` (`PanelRippleScratch`) & `YukimeAttireModel` (`KitsuneTailScratch`): Reuses zero-allocation scratch structs for the 3-joint 9-panel coat skirt and 36-part (9 tails × 4 segments) Kitsune tail animations, eliminating per-frame heap allocations and GC pressure.
3. **Multiplayer S2C Batch Packet Networking (`ParticleFxPayload` & `SyncEntityMarksPayload`)**:
   - Batches geometric particle rings, shockwaves, and laser lines into compact S2C payloads expanded on the client, and packs all 7 Combat Marks into a single `int` bitmask synchronized only on state change.
4. **Procedural Audio Synthesis & Copyright-Clean Engineering**:
   - Contains zero ripped audio assets—all sound effects are procedurally synthesized in real time by layering pitch- and phase-controlled vanilla sound events.

---

[⬅ Prev: 07. All 63 Crafting Recipes](07-Crafting-Recipes-EN.md) ｜ [🏠 English Wiki Home](Home-EN.md) ｜ [🇯🇵 日本語版はこちら](08-Commands-Config-and-Advancements.md)
