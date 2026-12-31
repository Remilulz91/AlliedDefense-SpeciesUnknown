# Allied Defense — Species: Unknown

Port of the **AlliedDefenses** idea (Lethal Company) and **Allied Defense — L4D2**
to *Species: Unknown*: the ceiling turrets of the **Sentry Turrets** modifier
never shoot players anymore and fight the specimens instead.

**Download:** [Nexus Mods](https://www.nexusmods.com/speciesunknown/mods/22) ·
[GitHub Releases](https://github.com/Remilulz91/AlliedDefense-SpeciesUnknown/releases)

> Separate project from `../AlliedDefenses` (C#/BepInEx) and `../AlliedDefense-L4D2` (VScript).
> Here: **UE4SS Lua**, no Unreal Engine tooling required.
> Author: **Remilulz_91** — © 2026 Remilulz_91, all rights reserved.

## The story

When the specimens broke out, the ship's defence system took a hit. Its ceiling turrets still run,
but their friend-or-foe module is damaged: they protect the crew... most of the time. Some hours
they hold the line against the specimens, other hours they turn their barrels on the people they
were built to protect, and they never tell which side they are on.

The crew has learnt to live with it. From the Personal Board they choose the defence protocol, and
with enough U.Credits they pay for repairs: a recalibrated feed so the turrets fire much faster at
the specimens, and dampers that slow their fire down as soon as the target wears a suit.

## Requirements

- Species: Unknown (UE 5.7)
- **RE-UE4SS experimental build** (the stable 3.0.1 release does not support UE 5.7),
  plus the UE5.7 signature file from Nexus ("UE4SS Signatures for Species Unknown").
- Mods are loaded through their `enabled.txt` file — no need to edit `mods.txt`.
- Installing any mod locks public lobbies (game rule since 0.25): solo / private games only.
- Multiplayer: turret logic runs on the **host**, so **only the host needs the mod** (tested: friends
  without the mod see the same allied / hostile turrets).

## Install

### From a release (players)

1. Download `AlliedDefense-vX.Y.Z.zip` from [Nexus Mods](https://www.nexusmods.com/speciesunknown/mods/22)
   or the [Releases page](https://github.com/Remilulz91/AlliedDefense-SpeciesUnknown/releases).
2. Extract it into the UE4SS `Mods` folder, e.g.
   `...\Species Unknown\SpeciesUnknown\Binaries\Win64\ue4ss\Mods\`
   so that you get `ue4ss\Mods\AlliedDefense\enabled.txt` and `ue4ss\Mods\AlliedDefense\Scripts\`.
3. Launch the game. `AlliedDefense.log` appears in the mod folder.

### From the sources (development)

```bat
tools\install.bat        :: copies the mods into ue4ss\Mods
tools\install-dev.bat    :: links them instead (edits are live, logs land in the project)
tools\uninstall.bat
```

If the game folder is not found automatically:

```bat
set SU_MODS_DIR=D:\SteamLibrary\steamapps\common\Species Unknown\SpeciesUnknown\Binaries\Win64\ue4ss\Mods
tools\install.bat
```

Check: the first line of `mods\AlliedDefense\AlliedDefense.log` must show the expected version.

## Settings (Personal Board, 1.4.0)

In the lobby, open the **Personal Board** → **SHOP**: an **ALLIED DEFENSE** section lists the
mod's settings (on every SHOP page). Click a setting once to select it (its description shows on
the right), click it again to change its value. Choices are saved at once in
`ue4ss\Mods\AlliedDefense\settings.txt` (kept across games and mod updates; delete it to go back
to the `config.lua` values) and apply to the next mission.

| Setting | Values |
|---|---|
| Allied Defense | Phases → Ally → Chaos → Neutral → Vanilla (see Modes) |
| Turret lights | Hidden (same colour in both phases) / Revealed (red when hostile + beep) |
| Phase length | Short (1–2 min) / Normal (2–5 min) / Long (5–10 min) |
| Phase sync | All turrets switch together / Each turret on its own |
| Explosive canisters | On / Off: allied turrets blow up canisters next to monsters |
| Hostile canisters | On / Off: hostile turrets blow up canisters next to their target |
| Turret colours | Mod (amber / green / purple / grey) / Game (green / red) |

The Board is only an interface: if a game update breaks it, the mod keeps working with the
saved settings (`boardSettings = false` in `config.lua` hides it).

- **Language (1.4.1):** the Board follows the game language, English or French
  (`boardLanguage = "auto"`, `"en"` or `"fr"` in `config.lua`).
- **Another player's lobby (1.4.1):** only the host's settings drive the turrets, so the six game
  settings show "Host" and cannot be changed there; your own choices are kept for the games you
  host. Turret colours stays free (display only).

## Turret upgrades (Personal Board, 1.4.2)

In the lobby, open the **Personal Board** → **UPGRADES**: the **ALLIED DEFENSE** section at the
bottom sells two turret upgrades with U.Credits, through the game's own purchase popup.

| Upgrade | Level I | Level II |
|---|---|---|
| **Gun calibration**: fire rate at specimens | ×1.5 — 4 000 U | ×2 — 6 000 U |
| **Crew dampers**: fire rate at the crew | ×0.75 — 3 500 U | ×0.5 — 5 000 U |

Prices sit in the middle of the game's own upgrades (1 000 – 14 500 U). The turret has no damage value
of its own (the shot's damage is fixed in its Blueprint), so the upgrades change its fire rate
(`fire_delay`, 0.1 s in the game) according to what it is aiming at: same change in firepower.
They work in every mode except Vanilla, and only the **host's** upgrades count (the host's PC drives
the turrets). Purchases are saved in `ue4ss\Mods\AlliedDefense\upgrades.txt`, never in the game's
save: removing the mod leaves the save untouched (the money spent is not refunded).
`resetUpgrades = true` in `config.lua` starts every launch with no upgrade (testing);
`boardUpgrades = false` hides the entries (bought upgrades still apply).

## Keys

Optional: everything above is set on the Board. These keys remain for testing and troubleshooting.

| Key | Action |
|---|---|
| **Ctrl+F6** | Inspector: dumps the state of the turrets closest to a monster into the log |
| **Ctrl+F9** | Next mode: phases → ally → chaos → neutral → vanilla |
| **Ctrl+F8** | Back to the startup mode (phases by default) |
| **Ctrl+F10** | Enable / disable the mod (compare with vanilla) |
| **Ctrl+F11** | Verbose logs on / off (target changes + stats every 10 s; off by default) |

Settings live in `mods\AlliedDefense\Scripts\config.lua` (ally colour, ignored monsters,
ghost condition, ranges...). For troubleshooting: `verbose = true` (target changes + stats)
and `debugLogs = true` (hook install, `WAKE`, `TRGDATA`, `PERF` / `SLOW` timings).

## Modes

| Mode | Behaviour |
|---|---|
| `ally` | turrets ignore players and shoot monsters (use it for troubleshooting) |
| `vanilla` | untouched game behaviour |
| `neutral` | turrets shoot nobody |
| `chaos` | turrets shoot everybody, players and monsters |
| `phases` (default) | turrets alternate between **ally** and **hostile** phases of random length (2–5 min by default) |

`phases` options (`config.lua`): `phasePerTurret` (whole level or each turret on its own),
`phaseMinSeconds` / `phaseMaxSeconds`, `phaseStart`, and `revealPhase`:
hidden by default (same colour in both phases — you never know which side they are on),
or revealed (red when hostile + a beep on change).

Idea for `phases`: a friend's suggestion — "neither fully allied nor fully hostile".
A real new mission modifier in the contract menu would need Unreal Editor asset changes,
so the mode is selected on the Personal Board instead (or `config.lua` / Ctrl+F9).

## How it works

The turret (`BP_SentryGun_C`, a Blueprint) classifies every pawn with `IsFriend(Actor)`.
In vanilla, most monsters are "friends" and players are not. The mod only alters the
**inputs** of a few turret functions ("pre" hooks); aiming, shooting and damage stay vanilla:

| Function | What the mod does |
|---|---|
| `IsFriend` | living monsters → enemies; players, dead monsters, unfrozen ghost → friends |
| `BPI_SentryGun_SetPlayerWakeUpThreshold_1` | players can never wake a turret up |
| `AddToAgroTable` | a player's aggro goes to the nearest monster (or becomes very negative) |
| `TryToWakeUp` | player → nearest monster, otherwise None |
| `SelectTrg` | removes players from the aggro table and `potential_trgs`, adds nearby monsters |
| `Handle_Shoot (SRV side)` / `CurrentTrg_Handle` | a player target is swapped for the nearest monster (or dropped) |
| `PawnDetectionSphere` overlap events | players never enter the turret sensor |
| `Handle_Shoot (SRV side)` (1.1.0) | a shot at a visible monster also hits an explosive canister lying next to it |
| `potential_trgs` map (background loop) | monsters in sensor range are added to it (see below) |

`SelectTrg` only picks targets from the turret's `potential_trgs` map (Actor → `OBJ_SentryTrgData_C`),
normally filled by the sensor overlap. BigRobot and drones never enter it on their own
(aggro alone is useless), so the mod adds living monsters in sensor range to it: first by
calling the turret's own sensor event, otherwise by building the `OBJ_SentryTrgData_C` itself
(`injectMethod` in `config.lua`). Entries are removed when the monster dies, gets shielded
or leaves.

A background loop applies the ally colour, the player wake threshold, and asks sleeping
turrets to wake up when a monster is in range.

### Turret colours (1.3.0)

| Turret state | Colour |
|---|---|
| No target, scanning | amber |
| Allied, shooting a monster | green |
| `phases` (hidden), hostile phase shooting a player | green too — the secret is kept |
| `chaos` | purple |
| `neutral` | grey |
| `vanilla` / mod disabled | game colours (green scanning, red firing) |

The firing colour is only shown while the turret really has a target, so a turret opening
(it opens because it saw a player, the mod then drops the player) stays amber.
Colours are set in `config.lua` (`searchColor`, `allyFireColor`, `chaosFireColor`,
`neutralColor`; `false` = game colour). An old `config.lua` still holding the former blue
ally colour is converted to the new green automatically.

**Multiplayer:** turret colours are local to each PC (not replicated). Friends see the mod's
colours only if they install the mod too; it then runs in "client" mode (colours only, the
host's mod drives the turrets). The host's settings cannot be read by a client, so since 1.4.1 a
client always shows amber scanning / green shooting, whatever its own mode (the host's phases
stay secret; chaos purple and neutral grey are only seen by the host). Friends without the mod
see the game colours (green / red).

### Explosive canisters (1.1.0, hostile turrets 1.2.0)

When an **allied** turret shoots a monster it can see, each shot also hits an explosive
canister (fire or frost) lying within 4 m of that monster: 2 damage per shot, the canister
(6 health) explodes on the 3rd shot with its own game effect (fire or freeze).
A canister is never hit when a player stands within 8 m of it, or while it is carried.
The turret keeps aiming at the monster: the game's target selection ignores objects, so the
turret cannot turn towards the canister itself. Settings in `config.lua`: `shootCanisters`,
`canisterTriggerRadius`, `canisterSafeRadius`, `canisterShotDamage`.

A **hostile** turret ("phases" hostile phase, "chaos") does the same with the canister nearest
to its target, player or monster, **without any safety distance** — including a canister the
targeted player is carrying. Vanilla mode is untouched. `hostileShootCanisters = false` limits
the feature to allied turrets.

### Monster notes

| Monster | Class | Notes |
|---|---|---|
| Big robot + drones | `BP_BigRobot_C`, `BP_SphereBot_C` | drones are destroyed/respawned constantly |
| Poulpi | `BP_Monster_Poulpi_C` | the only monster vanilla turrets already shoot |
| Michel (dog) | `BP_Monster_Michel_C` | |
| Eye | `BP_Monster_Eye_C` | `IsSpider`, `HaveShield`; not targeted while shielded (bullets are blocked) |
| Ghost | `BP_Monster_Ghost_C` | immune to bullets; targeted while being frozen (`IsFrozen`) and while lying frozen solid on the ground (`FrostValue` melting from 1 to 0, ~25 s) |
| Zombies | `BP_Monster_ZombieMaster_C` | |

All monsters inherit `BP_ParentMonster_C` (with `IsDead`); players inherit `BP_ParentCharacter_C`.

## Project layout

```
AlliedDefense-SpeciesUnknown/
├── mods/
│   ├── AlliedDefense/              <- the mod
│   │   ├── enabled.txt
│   │   ├── Scripts/                <- main.lua loads core, turrets, protect, board, upgrades, keys
│   │   │                              (one shared environment), + config.lua
│   │   └── art/                    <- Board pictures (icon, upgrade panel / splash, upgrade circles)
├── archive/AlliedDefenseDiag/      <- diagnostic tool used to reverse the turret (not installed;
│                                      its Ctrl+F5..F9 hooks crashed the game alongside the mod)
└── tools/                          <- install / install-dev / uninstall / find-mods (.bat)
```

## Changelog

- **1.4.7** — smoother frame times. The mod's once-per-second background work (monster and
  turret lists, phases, wake-ups, target injection, canisters, settings) used to run in a single
  frame, which showed up as a frame-time spike every second. The same work, at the same rate, is
  now split into 9 small slices run on separate frames. In the lobby, the Board and UPGRADES
  pages (8 each) are refreshed a few at a time instead of all at once (11-14 ms every second
  before), and the turret class is no longer looked up while in the lobby (14 ms every 30 s). With debug logs, PERF also reports
  the longest slice, i.e. what the loop costs a single frame.
- **1.4.6** — turrets no longer shoot buried monsters. The sand worm (`BP_SmallSandWorm_C`) and
  the snow face hugger (`BP_SnowSpider_C`) dig into the ground; the game kept its target on them
  and a turret could fire into the sand or snow for minutes. While their `IsUnderground` flag is
  set they are now ignored, like the shielded Eye, and targeted again as soon as they come out.
  The rule is added even to an older `config.lua`. Ctrl+F6 also shows `IsUnderground`.
- **1.4.5** — crash safety: the 1 s background loop no longer uses `LoopAsync`, whose callback runs
  on another thread with the same Lua memory as the turret hooks (if both run at the same moment,
  the game can crash in UE4SS.dll; seen in MysteryContract v0.4.0 with a crash dump). It now runs
  on the game's own thread with `ExecuteInGameThreadWithDelay`, each run scheduling the next one
  (log line `TIMERS: game thread`). Older UE4SS builds without it keep the old timer
  (`TIMERS: LoopAsync`). Same interval, same work.
- **1.4.4** — performance. Measured in a fight with BigRobot and its drones, the mod's game-thread
  time drops from up to ~100 ms per second to ~20-35 ms: the heavy work done in the turrets'
  target-selection hooks (going through players, monsters and the potential targets) now runs at
  most 4 times a second per turret instead of on every call (aggro added per second of selection),
  the mod's own aggro calls no longer go through its own hook, turret colours are only recomputed
  when the target changes, and the turret class is no longer looked up every 5 s in the menu and
  the lobby (only after a map load). The Board is gone through every second only while the
  Personal Board is on screen. Tested on the second map (turrets added by the game update): works.
- **1.4.3** — the frozen ghost is shot until it thaws. The ghost has two frozen stages: up in the
  air while the frost weapon hits it (`IsFrozen`), then on the ground frozen solid for ~25 s
  (`IsFrozen` back to false, `FrostValue` melting); turrets now shoot it in both
  (`ghostFrozenOnGround`). A monster that becomes untargetable while being the target (thawed
  ghost, shielded Eye) is dropped at once: the turret no longer stays locked on it, green and
  silent. Ctrl+F6 shows why a monster is not targetable.
- **1.4.2** — turret upgrades bought with U.Credits on the Personal Board's UPGRADES page: Gun
  calibration (fire rate at specimens x1.5 / x2) and Crew dampers (fire rate at the crew x0.75 / x0.5),
  with the game's purchase popup, level circles and "upgrade purchased" screen; saved in
  `upgrades.txt`. The code is split into several files (Lua caps a single file at 200 local
  variables). The story of the mod.
- **1.4.1** — the Board speaks French when the game does (`boardLanguage`). In another player's
  lobby the host-only settings are locked ("Host"), only Turret colours can be changed. A friend
  with the mod always sees amber / green turrets (the host's mode is secret), instead of colours
  from his own mode that did not match the host's turrets.
- **1.4.0** — settings on the lobby's Personal Board: an ALLIED DEFENSE section in the SHOP lists
  mode, turret lights, phase length, phase sync, explosive canisters, hostile canisters and turret
  colours, each with a description and the mod's picture. Choices are saved in `settings.txt`
  and win over `config.lua`; Ctrl+F8 goes back to the saved mode.
  If the Board cannot be modified, the mod keeps running with the saved settings.
- **1.3.4** — the phase clock pauses when the level has no turret (menu, lobby, mission without
  the Sentry Turrets modifier) and restarts with the next turrets.
  An allied turret frozen after its player target was dropped (no new target within 6 s) is
  closed into the ceiling (`UNSTUCK` log line, `unstickTurrets`, `stuckSeconds`).
  New colours show at once (the turret light is refreshed, also for friends in client mode).
  Ctrl+F8: back to the startup mode.
- **1.3.1** — turret colours in multiplayer: colours are drawn by each PC and never sent over the
  network, so friends without the mod see the game colours. A player who joins with the mod now
  runs it in "client" mode (log line `CLIENT: joined someone else's game -> colours only`): colours
  only, the turrets stay driven by the host's mod.
- **1.3.0** — one colour per turret state (a friend's feedback: the game's green "scanning"
  light looked like "allied"): amber scanning, green allied, purple chaos, grey neutral;
  in hidden `phases` a hostile turret shoots in green too. The firing colour only shows while
  the turret has a real target (no more blue/green flash when a turret opens).
- **1.2.0** — hostile turrets ("phases" hostile phase, "chaos") also blow up the canister nearest
  to their target, player or monster, with no safety distance — even one a player is carrying
  (`hostileShootCanisters`).
- **1.1.0** — explosive canisters: an allied turret shooting a visible monster also hits a fire or
  frost canister lying next to it (no player within 8 m), which explodes after 3 shots.
- **1.0.0** — first stable release. Tested on full games with BigRobot + drones, Poulpi and
  Michel without crash or freeze. Verbose logs off by default; developer diagnostics
  (hook install, `WAKE`, `TRGDATA`, `PERF` / `SLOW`) moved behind `debugLogs = true`.
  Ally-fire protection stays experimental and off. Default mode is now `phases`
  (Ctrl+F9 once switches to full `ally` for troubleshooting).
- **0.9.7** — stability: ally-fire protection (damage hook + health restore) OFF by default
  while the crashes seen since 0.9.4 are investigated (`protectPlayersFromAllyFire = true` to
  re-enable, experimental); the per-tick monster snapshot can no longer outlive its tick.
- **0.9.6** — crash fix (crash in the hangar with 0.9.5): the 100 ms async loop added in 0.9.4
  was removed (health is restored from the turret shoot hooks + the 1 s loop), and the damage
  hooks were cut from 14 to 1 (`ReceiveAnyDamage` on `BP_ParentCharacter_C`).
- **0.9.5** — crash fix (zombie game): the old v0.7 diagnostic that walked every key of a
  turret's `potential_trgs` (and read each actor's class) was removed; a zombie being destroyed
  in that map caused an access violation in UE4SS.
- **0.9.4** — ally-fire protection, 3rd attempt: zeroing damage parameters has no effect
  (health still dropped), so the health lost to an allied turret bullet is restored right after
  the hit (`restoreHealthFromAllyFire`). Perf: monster list + positions computed once per tick
  instead of once per turret (30-40 ms/s with many monsters, e.g. `BP_Moray_C`).
- **0.9.3** — fix: micro freeze every 2 s since 0.9.0. The damage-hook installer looked up
  missing function names with `StaticFindObject` every 2 s (50-90 ms each time); functions are
  now listed once per class. Turret class lookup throttled (5 s while absent, 10 s once hooked);
  `damage_dump.log` off by default.
- **0.9.2** — diagnostic: `PERF` (every 30 s) and `SLOW background tick` log lines measure how
  long each part of the mod takes (investigating a short freeze every few seconds).
- **0.9.1** — ally-fire protection, 2nd attempt: zeroing the damage in the engine events
  (`ReceivePointDamage` / `ReceiveAnyDamage`) was not enough; the hit is now marked there and
  the player's own Blueprint damage chain (`GetDamageEvent`, `CheckDamage`...) gets Damage = 0.
- **0.9.0** — bullets of an allied turret no longer hurt players in the line of fire
  (`protectPlayersFromAllyFire`); hostile turrets (phases hostile phase, chaos) still hurt.
  Pre hooks on the player's damage functions set the damage to 0 when the causer is an ally turret.
- **0.8.9** — diagnostic: `damage_dump.log` lists the damage-related functions of the turret and
  player classes (preparing an option so turret bullets no longer hurt players).
- **0.8.8** — fix: per-second player purge (0.8.5) turned OFF by default. A turret only deploys
  after a player entered its `potential_trgs` (the mod then swaps the player for a monster);
  purging every second kept every turret in the ceiling (0.8.5-0.8.7). Back to 0.8.4 behaviour.
- **0.8.7** — fix (regression from 0.8.5): BigRobot/drones were no longer added to `potential_trgs`
  because the per-second player purge emptied the map before the injector could learn the
  `OBJ_SentryTrgData_C` class; the class is now learned before purging and found by path.
- **0.8.6** — diagnostic: `WAKE ok` / `WAKE no effect` lines (with lock state) tell whether
  `TryToWakeUp(monster)` really opens a turret; `wake_ok` / `wake_no_effect` stats.
- **0.8.5** — players removed from every ally turret's `potential_trgs` every second (background loop),
  not only when it selects/shoots: removes the brief "turret -> player" moments.
- **0.8.4** — hooks retried every 2 s when the turret class is not ready yet
  (`UFunction::Func: 0x0` right after loading: in 0.8.3 every hook failed for a whole game).
- **0.8.3** — monsters injected into the turret's `potential_trgs` map (Ctrl+F6 showed BigRobot
  and drones in `agro_table` but never in `potential_trgs`, so never selected); `TRGDATA` log
  lines describe `OBJ_SentryTrgData_C`.
- **0.8.2** — inspector moved to Ctrl+F6 (Ctrl+F8 also enabled the diagnostic mod's hooks:
  crash); inspector ignores dead monsters; diagnostic mod moved to `archive/`.
- **0.8.1** — inspector (Ctrl+F8): turret state, `potential_trgs` and `agro_table` contents.
- **0.8.0** — turret modes: ally, vanilla, neutral, chaos, phases (hidden or revealed,
  global or per turret); Ctrl+F9 cycles modes.
- **0.7.1** — players purged from the turret's `potential_trgs` map (they were still in it:
  cause of the "beep"); Eye not targeted while shielded; retarget-to-monster off by default
  (suspected of freezing a turret on BigRobot).
- **0.7.0** — English code, comments and logs. A player target is now swapped for the
  nearest monster instead of being dropped; diagnostic probe of `potential_trgs`.
- **0.6.1** — player aggro redirected to the nearest monster (0.5's "None" entry won
  target selection and stopped turrets from shooting BigRobot/drones).
- **0.6.0** — players hidden from the presence sensor; blue ally colour.
- **0.5.2** — crash fix: UObjects are never reused across frames (freed drones crashed
  `K2_GetActorLocation`), entries are re-validated with `StaticFindObject`.
- **0.5.0** — dead monsters ignored; ghost targeted only when frozen; player wake-up blocked.
- **0.4.0** — player wake threshold forced; monster class dump.
- **0.3.0** — `IsFriend` swap: monsters become enemies, players friends.
- **0.1–0.2** — first aggro-table approach; forced `Deploy()` removed (crash suspect).

## Known limitations

- **Turrets only deploy when a player comes close** (game logic): a monster alone does not
  open them. Once open, the mod swaps the player target for a monster.
- **Bullets of an allied turret still hurt players standing in the line of fire.** The
  protection (`protectPlayersFromAllyFire`) is experimental and **off**: every working version
  (0.9.4–0.9.6) crashed the game. Do not enable it in a real game.
- The Eye is not targeted while shielded, the ghost only while frozen, standing or on the ground (bullets are blocked otherwise).
- **Multiplayer**: tested in a private hosted game with friends playing **without** the mod
  (v1.2.0, ~5 h, several missions): no bug, no crash. Only the host needs the mod.
- Zombie games: one crash in 0.9.4 (code removed since); not re-tested with 1.0.0.
- Explosive canisters: the turret keeps aiming at the monster (it cannot select an object as a
  target); the canister takes the hits of the shots fired at the monster next to it.
- Every game update may rename classes/functions: if turrets act vanilla again, enable
  `debugLogs = true` and look for `Still N hook(s) not installed` / `Hook not ready yet` lines.

## Copyright and license

© 2026 **Remilulz_91** ([@Remilulz91](https://github.com/Remilulz91)). **All rights reserved.**

This project (code, configuration, documentation and release files) is the property of its author.
No open-source license is granted. You may download the releases and use the mod for your own games,
but you may **not**, without the author's prior written permission:

- copy, modify, redistribute or re-upload this project or any part of it (on Nexus, GitHub,
  Thunderstore, Discord or anywhere else), including in modpacks;
- claim it as your own, remove or change the author credit, or publish a "fork" / derivative mod;
- sell it or use it for any commercial purpose.

**Want to help?** Contributions, bug reports and ideas are welcome: contact the author first
(GitHub issue or [@Remilulz91](https://github.com/Remilulz91)). Any accepted contribution becomes
part of this project and is published only through this repository.
