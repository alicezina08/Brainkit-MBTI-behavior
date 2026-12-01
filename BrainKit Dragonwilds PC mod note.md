# BrainKit in RuneScape: Dragonwilds on PC — what it needs to function (connection + sync)

Note written 2026-11-30 / 2026-12-01. Status: planning note, not a tested mod yet.
BrainKit is free, original work by Alice (alicezina08). This note is hers to copy, edit, or file.

## Short version

For a PC version, BrainKit needs two things to work in Dragonwilds:
a **connection** into the game, and **sync** so its memory doesn't split apart in multiplayer.

## What BrainKit already has

- The portable core is done and compiles: MemoryLedger + FactionSim + BrainProfile in `Core/`
- The Dragonwilds Atlas has **137 records** ready to load as profiles
- A UE4SS Lua sample exists that mirrors the ledger in pure Lua — but it is a scaffold, not a tested mod, and all its hook paths are placeholders
- The Unreal `BrainComponent` exists, with **2 TODOs left for a modder**:
  1. parse the profile JSON in `LoadProfile()`
  2. push the blackboard keys in `Think()`

## 1. Connection — how it plugs into the game

On PC today that means UE4SS + RuneSchema, not the official tools
(official in-game mod browser + creation tools are announced for the
first half of 2027, alongside Song of Rebellion, via CurseForge).

- **UE4SS 3.0.1** installed first, then **RuneSchema 0.7.7.7m** —
  the same pair current Dragonwilds mods like Hydra use.
- Packaged as a split CurseForge mod, like those do: Lua scripts / DLL
  in UE4SS Mods, JSON definitions in RuneSchema Mods, both at the same version.
- Then the **3 adapter jobs**, which are the only game-specific code:
  1. **Perception feed** — wrap the game's perception system, but tag
     what it sees differentially: `kind:player`, individual id
     `player:<name>`, armor/faction tags. Stock perception gives
     stimuli; the tags are what make memory *about someone*.
  2. **Actuation** — translate BrainKit's Approach / Flee / Attack /
     OfferFood into the game's calls. The Behavior Tree stays the
     executor; BrainKit only votes, by writing blackboard keys:
     `BK_Attitude_<Id>`, `BK_FocusTarget`, `BK_Arousal`, `BK_Mode`.
     That is the second TODO.
  3. **Clocks & persistence** — game time in seconds, and save the
     MemoryLedger + FactionSim state into the save game. They are plain
     data, but if they aren't saved, every creature forgets you on reload.
- The real Dragonwilds hook paths have to be found first — the damage
  function, the give/food interaction, the perception and blackboard
  paths. The Lua sample marks all of those `TODO(game)` because every
  game names them differently. That is modder work in-game, not something
  fillable in from the docs alone.

## 2. Sync — how memory stays the same for everyone

This is the part that breaks if you do it wrong:

- The ledger **has to live server-side**. RuneSchema's Community Edition
  is built around exactly this: a stable persistent-NPC contract,
  native character-save quest/dialogue progress, server-authoritative
  multiplayer, and replicated client presentation.
- So: server runs the Think loop and owns each creature's
  attitude/memory. Clients only receive the *result* — mode, focus
  target, arousal — replicated to them. If every player's PC ran its
  own ledger, the same goblin would remember you as a friend on one
  screen and an enemy on another.
- That means installing the **same mod set, same version, on the
  dedicated server and on every player's PC**. Windows PC only —
  console players can't install UE4SS mods, and UE4SS has no native
  Linux build, so a Linux server can't run the UE4SS part.
- Game Pass needs the BE version of UE4SS, not the normal build.
- Back up saves first — after every game patch, mods need re-checking,
  and RuneSchema can remove items it doesn't recognise from saves it loads.

## 3. Performance, so it doesn't lag the game

- Stagger `Think()` — 1/4 of agents per tick is plenty
- Cap the ledger at 64 individuals per creature
- Tick FactionSim every few in-game minutes, not per frame

## The short version, again

To function in Dragonwilds on PC, BrainKit needs: **UE4SS + RuneSchema
as the host, the 2 BrainComponent TODOs finished, a Dragonwilds adapter
for perception / actions / saving, the real in-game hook paths found and
tested, and the ledger run server-side with only its decisions replicated
to clients.**

The Lua sample is the fastest way to prove the loop in-game — load one
creature profile from the 137, hook one damage event and one kindness
event, and watch it flip from Calm to Wary to Alarmed. The full C++
version is the second step, once that loop is proven.

## Rules that stay true

- BrainKit reads only world state the game's own AI already sees — it
  just remembers it. No cheating vectors, no paid mods.
- MBTI / personality layers are labeled fan interpretation, never a
  trained neural model.
- Game-derived content is summary, facts, and names only, never verbatim.
- Not consciousness. Creatures behave *as if* they remember and learn,
  via associative memory — the same mechanism as real animal conditioning.
