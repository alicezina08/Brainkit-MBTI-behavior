# BrainKit in Stardew Valley — what it needs to function (connection + sync)

Note written 2026-11-30 / 2026-12-01. Status: planning note, not a tested mod yet.
BrainKit is free, original work by Alice (alicezina08). This note is hers to copy, edit, or file.

## Short version

Stardew Valley is probably the best fit of all for BrainKit.
NPC friendship and memory *is* the game there — villagers already
track hearts, gifts, birthdays, and whether you talked to them today.
BrainKit adds the layer underneath that: *why* a villager feels that
way about *you specifically*, and how that feeling changes what they
do, not just what number their hearts show.

BrainKit needs: **SMAPI as the host, a C# mod that runs the ledger,
hooks into the game's own friendship / gift / talk / hurt events,
and stores the ledger in the save so it survives seasons — with the
game's own multiplayer sync handling the rest.**

## What BrainKit already has — and what it doesn't yet

- BrainKit already has: the portable core (MemoryLedger +
  FactionSim + BrainProfile in `Core/`), the Atlas profiles, and
  the same ledger idea in Lua (Dragonwilds / Palworld) and Papyrus
  (Skyrim).
- BrainKit does NOT yet have a Stardew sample. There is no C# /
  SMAPI BrainKit script in the repo yet. This note is the plan for
  one — a modder would write it from the core, following the pattern
  of the Lua and Papyrus samples.
- That is honest, and it matters: do not present a Stardew BrainKit
  mod as existing until one is built and tested in-game.

## 1. Connection — how it plugs into the game

Stardew Valley 1.6+, PC (Windows / Mac / Linux). SMAPI is the
mod loader — almost every Stardew mod runs on it.

- **SMAPI 4.5 line, for Stardew Valley 1.6.14 or later**
  (from the SMAPI / wiki modding pages, checked 2026-11-30).
  Install SMAPI, launch the game through SMAPI.
- A SMAPI mod is a **C# project on .NET 6 with a `manifest.json`**.
  Your entry class subscribes to game events (day started, menu
  changed, button pressed, rendered) and reads game state directly.
  SMAPI also reads a `config.json` for each mod.
- Put the mod folder in `Stardew Valley/Mods/`, launch through SMAPI.
- The BrainKit C# version would be: port the MemoryLedger to C#
  (same shape as Core/MemoryLedger.h/.cpp — interact / attitude /
  decay / generalisation), load one profile per villager
  (traits + memory config, lore-based, fan interpretation as always),
  and keep one ledger per NPC.

## 2. What to hook — the game's own memory, plus BrainKit's

Stardew already tracks friendship. BrainKit should read it, not
replace it, and add what it doesn't track:

- **Friendship data** — the game stores it per player per NPC.
  The old `Game1.player.friendships` field is obsolete; use
  `Game1.player.friendshipData[name].Points`,
  `.GiftsThisWeek`, `.TalkedToToday`, `.GiftsToday`.
  Hearts are a number; BrainKit's attitude is a *reason*.
- **Kindness events to feed the ledger:** giving a loved gift,
  talking to them, remembering a birthday, helping them,
  completing a quest for them.
- **Threat / hurt events to feed the ledger:** giving a hated gift,
  hitting them, ignoring them for a long time, ruining a festival
  moment. In Stardew there is no combat against villagers, so
  "threat" here mostly means social hurt — rudeness, hated gifts,
  broken promises — not damage. Say that plainly in the mod.
- **Categories to generalise to:** e.g. "loved-gift-giver",
  "birthday-rememberer", "hated-gift-giver". A slice of every
  lesson generalises, so a stranger who gives a loved gift starts
  a little ahead — same as the Lua/Papyrus samples.
- **Acting on the memory** — the missing piece, as in every other
  game. `Think()` returns Calm / Wary / Alarmed + focus + arousal.
  A modder still has to wire that into what the villager *does*:
  dialogue lines, whether they visit your farm, whether they
  greet you warmly or coldly, whether they accept a gift.
  Dialogue lives in the game's dialogue files / Content Patcher
  packs; schedules and visits are the game's own systems.
  BrainKit votes — it does not replace the game's dialogue engine.

## 3. Sync — how memory stays the same for everyone

- **Single-player:** the ledger lives in the mod, saved with the
  game. That is the whole sync problem — there is only one player.
- **Multiplayer:** Stardew Valley 1.3+ automatically synchronises
  most world changes to other players (net fields), so many mods
  work in multiplayer too. BrainKit's ledger data would need to be
  stored in a way that syncs from the host — net fields, or the
  host as the owner of the ledger, with farmhands receiving the
  *result* (mode / attitude), not running their own separate ledger.
  That part needs a modder to test in multiplayer; do not claim
  it works in multiplayer until it is tested there.
- **Save persistence:** store the ledger in the save file
  (SMAPI's data API / the save itself), with decay in game days.
  If it isn't saved, every villager forgets you on reload.
  Cap at 64 individuals per NPC, stagger Think, tick the faction
  / town-mood sim once a day, not per frame — Pelican Town is
  small, but Papyrus-style slowness still applies to doing too
  much every tick.

## 4. Performance and scale

- Stardew has ~30+ villagers, not hundreds of creatures. One
  ledger per villager is cheap — the cost is in doing it every
  frame. Run Think on events (gift / talk / day start), not per tick.
- FactionSim here is really "town mood": if you keep helping
  people, the town's stance shifts without a quest flag. Tick it
  once a day.

## Steps for a modder who wants to build it

1. Install SMAPI 4.5, set up a C# mod project from the wiki's
   modder guide (`wiki.stardewvalley.net`, Modding:Modder_Guide).
2. Port MemoryLedger to C# (same shape as the C++ core), with
   interact / attitude / decay / generalisation, 24h half-life.
3. Load one profile per villager (traits + memory config).
   Start with ONE villager as a test.
4. Hook gift / talk / birthday events, feed kindness and hurt
   into the ledger, and log attitude + mode to the SMAPI console.
5. Wire mode into dialogue / behaviour — a test line that changes
   with mode, before doing the whole town.
6. Save the ledger in the save, test reload + new season + new year.
7. Test multiplayer (host + farmhand) before claiming it works there.
8. Publish on Nexus Mods, with the honest limits in the description.
   Back up saves before testing.

## Rules that stay true

- BrainKit reads only world state the game's own systems already
  track — it just remembers *why*. No cheating vectors, no paid mods.
- MBTI / personality layers are labeled fan interpretation, never a
  trained neural model.
- Game-derived content is summary, facts, and names only, never verbatim.
- Not consciousness. Villagers behave *as if* they remember and learn,
  via associative memory — the same mechanism as real animal conditioning.
- No telemetry, no network, no data leaves the game. BrainKit is
  offline by default; a mod that calls a cloud AI is a different mod,
  not this one — say so plainly if anyone asks.
