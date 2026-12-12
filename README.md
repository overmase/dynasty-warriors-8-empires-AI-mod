# overmase-AI — Dynasty Warriors 8: Empires AI Mod

**English** | [日本語](README_jp.md)

An AI and game-balance overhaul mod for **Dynasty Warriors 8: Empires** (Steam version).  
With this mod installed, both allies and enemies will fight much more aggressively.

Mods that run on the DLL side have been moved to a separate repository: https://github.com/overmase/dynasty-warriors-8-empires-mod
This mod was created with 357E Editor and uses an .exe file, so it can be used together with the mod's DLL at the link provided.

- **Steam Discussion:** https://steamcommunity.com/app/322520/discussions/0/563660860618320287/

> [!WARNING]
> **Not compatible with the Chinese version of the game.**  
> **A version for the Chinese release is currently in development.**

---

## 📦 Version Differences

There are two versions available. Choose whichever you prefer:

| Feature | `overmase-AI-V~.exe` | `overmase-AI-V~anim_cut_musou.exe` |
| :--- | :--- | :--- |
| **Musou Activation** | Zooms in / plays cut-in normally | Skips zoom-in and attacks immediately |
| **Nearby Officer Heal on Musou** | Yes (heals nearby allies for 10% HP) | No |
| **Pang De's Musou ("Sandstorm Formation")** | Works normally | **Broken** (does not mount horse; clips into the ground while swinging weapon) |

---

## 🛠️ How to Install

1. Download either `overmase-AI-V~.exe` or `overmase-AI-V~anim_cut_musou.exe` from [Releases](../../releases).
2. Place the downloaded file into your game's root folder (where `Launch.exe` is located):
   ```text
   C:\Program Files (x86)\Steam\steamapps\common\Dynasty Warriors 8 - Empires\
   ```
3. Run the downloaded `.exe` file. A command window will scroll through and display **`Success!`** at the end if installed properly.
4. Launch the game as usual.

---

## 📝 Changelog

### 🎮 Controls & Actions
1. **Guard → Dash Attack:** Releasing Guard while in a neutral stance now triggers a Dash Attack.  
   *Note: C1 (Charge 1) attacks can no longer be performed from neutral (tilt the directional stick to perform C1).*
2. **No Slow-Motion on Musou Startup:** Hitting an enemy during the startup flash of a Musou attack no longer triggers slow-motion.
3. **Healing on Musou:** Characters near an officer performing a Musou attack recover 10% HP *(Standard version only)*.
4. **Directional Control:** Attacks that normally lock your facing direction (such as Musou attacks) can now be steered.
5. **Extended Buff Duration:** Buffs granted by moves now last approximately 2.5x to 7.5x longer.
6. **Horses:** Mounted attacks have been disabled (to prevent bugs). To compensate, horse movement speed and jump height have been increased.
7. **Easier EX Attacks:** Changed and added trigger conditions so EX attacks are much easier to perform.  
   For weapons with two or more EX attacks, the extra EX attacks have been assigned to unused Charge attack slots.
   - *Example:* The Spear has 4 EX attacks—you can now use both of Ma Chao's EX attacks, Jiang Wei's EX attack, and the generic EX attack.
8. **Removed Action & Weapon Restrictions:** Removed action restrictions and EX attack locks for non-favorite weapons.
   - *Example:* A character whose favorite weapon is the Podao was previously limited to its EX attacks and Shadow Sprint, but can now trigger EX attacks and Dive even when equipping a non-proficient weapon like the Bow.
   - *Note: Only Whirlwind exhibits odd behavior when used on non-favorite weapons.*
9. **Invincibility → Super Armor:** Changed moves with invincibility frames to Super Armor, or removed invincibility altogether.
10. **Landing Recovery:** Reduced landing lag after jumping.

### ⚔️ Weapons & Combat
11. **Elements from Tier 1:** Weapons now come with attributes (such as Velocity) starting from Tier 1.
12. **Weapon Nerfs:** Reduced the base attack power of all weapons.
13. **Expanded Attack Range:** Increased the hitbox range of various normal, Charge, and Musou attacks by 1.5x to 2.8x, with strong knockback.
    - *2026/11/03 Update: Knockback values have been adjusted; only select attacks retain heavy knockback.*
14. **Restored Unimplemented Weapons:** Added all weapons whose data existed in the game files but were left unimplemented ([Example](https://steamcommunity.com/sharedfiles/filedetails/?id=3637397639)).
    - Unimplemented Gold weapons / Weapons that previously stopped at Tier 5 / Weapons lacking Unique variants
    - Unconfigured weapons will appear with placeholder names such as "Reserve" (予備), but are fully usable.
15. **Elemental Normal Attacks:** Normal attacks now randomly trigger elemental effects, and more Charge attacks inherit weapon elements.

### 🤖 AI Behavior
16. **Full Action Usage:** Both enemy and allied AI will now unconditionally use EX attacks, Switch Counters/Attacks, Storm Rush, and Rage Musou.
17. **Musou Activation Rate at Max Morale** (when getting ganked in 1v3+ situations):

    | Situation | Before | After |
    | :--- | :---: | :---: |
    | **1 vs. Multiple** | 100% | 90% |
    | **1 vs. 1** | 80% | 70% |

    *This gives you a slight window to retreat, though Musou spamming itself remains intact.*
18. **Aura Activation Rate:** Changed the AI's aura activation rate upon entering combat mode from `90%` to `40%–70%` (the dark-red Max Morale aura, or Lu Bu's aura).
19. **Expanded Elemental Triggers:** All weapons now randomly inflict elemental attacks, and more Charge attack types will apply weapon attributes.

### 🏰 Empire Mode
20. **Buy Unique Weapons:** Unique weapons become available for purchase once you build 7 or more Blacksmiths.

---

## ⚠️ Known Issues

- **Generic Officer AI:** Officers using generic weapon movesets, or officers lacking a Musou 2 and Aerial Musou, will exhibit broken AI behavior (enemies appearing in Quests are especially erratic).
- **Leftover Parameter Tweaks:** Some parameters modified to make value searching easier in *357E Editor* were left as-is, resulting in side effects such as inflated weapon purchase prices.
- **Whirlwind:** Behaves strangely when used with a non-favorite weapon (see Changelog #8).
- **Pang De (`anim_cut_musou` version only):** His Musou attack "Sandstorm Formation" does not work properly.
- **No Modification Requests:** I am not accepting requests to tweak settings. Please adjust the parameters yourself using *357E Editor*.

---

## 🙏 Credits & Inspirations

**Inspired by Tau AI**
- Referenced for Guard-release Dash Attacks, C1 input changes for expanded AI combo routes, and removal of invincibility frames on select moves.
- Profile: https://steamcommunity.com/profiles/76561198965223294
- Discussion: https://steamcommunity.com/app/322520/discussions/0/3417682380495884007/
- *Apology: I sincerely apologize for previously including a direct link to your mod in another mod I created without permission. I have removed the link and replaced it with credit only.*

**Inspired by The Reaper Of Chaos YT**
- Referenced for extended buff durations (2.5x–7.5x), disabling mounted attacks, and increasing horse speed and jump height.
- Profile: https://steamcommunity.com/profiles/76561198262290945
- Discussion: https://steamcommunity.com/app/322520/discussions/0/4702412808103760737/

**Inspired by Texas Ranger**
- Inspired by their 6-star weapon attribute changes to apply weapon attributes starting from 1-star weapons.
- Profile: https://steamcommunity.com/id/getdunkedonnn
- Discussion: https://steamcommunity.com/app/322520/discussions/0/3156454576343465070/

**Additional Reference**
- Learned *357E Editor* parameters from scratch based on ideas from: https://game.ali213.net/thread-5476935-1-1.html

---

<sub>Tags: 真・三國無双7 Empires AI / 真・三國無双7 Empires AI mod / Dynasty Warriors 8 Empires AI mod</sub>
