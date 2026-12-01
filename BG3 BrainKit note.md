# BrainKit in Baldur's Gate 3 — what it needs to function (connection + sync)

Note written 2026-12-01. Status: planning note, not a tested mod yet.
BrainKit is free, original work by Alice (alicezina08). This note is hers to copy, edit, or file.

## Short version

Baldur's Gate 3 already does a baby version of BrainKit: companions
remember you, through approval. Help them, hurt them, side with
them, pick the dialogue they hate, and their approval moves, their
dialogue changes, their romance / leaving changes.

BrainKit is that, but deeper, and for everyone — not just companions:
a shopkeeper who remembers you robbed him last week, a guard who
remembers you helped him then later saw you kill someone, a whole
faction that hears about what you did, not just the one person you
did it to. Memory that decays, unless you keep doing it.

BrainKit needs: **BG3 Script Extender (Norbyte) as the host on PC,
a Lua mod running the MemoryLedger, hooks into Osiris dialogue /
combat / quest events, and the ledger saved in the save file.**

The official Larian toolkit alone will not run BrainKit — it is
mostly content, not deep scripting. See below.

## What BrainKit already has — and what it doesn't yet

- BrainKit already has: the portable core (MemoryLedger +
  FactionSim + BrainProfile in `Core/`), the Atlas profiles, and
  the same ledger idea in Lua (Dragonwilds / Palworld), Papyrus
  (Skyrim / Fallout 4), C# (Stardew Valley, planned), Java
  (Minecraft, planned), and C++ (GTA V, planned).
- BrainKit does NOT yet have a Baldur's Gate 3 sample. There is
  no Script Extender / Lua BrainKit code in the repo yet. This note
  is the plan for one — a modder would port the core to Lua,
  following the pattern of the other samples.
- That is honest, and it matters: do not present a BG3 BrainKit
  mod as existing until one is built and tested in-game.

## 1. Connection — how it plugs into the game

Baldur's Gate 3 on PC. Two layers, and they are different.

### Layer 1: Official modding — Patch 7, September 2024

Larian released an officially sanctioned toolkit with Patch 7,
with an in-game mod manager that works across platforms.
With the official tools, you'll have what you need to add new
weapons and armor, create new classes and subclasses, design
new powerful spells, customise your game dice skins, and share
your mod.

That is the safe, console-friendly layer — but it is mostly
content, not deep scripting. It will not run BrainKit's ledger
by itself. Use it for what it is good for: new profiles, new
dialogue, new items. Not for the brain.

### Layer 2: PC deep scripting — Script Extender + Osiris

This is where BrainKit actually lives, on PC:

1. Gameplay logic, dialogue flags, quest progressions, and
   combat systems run on Larian's proprietary **Osiris scripting
   language** combined with dynamic Lua scripts.
2. Larian disabled the native developer console in the public
   game build, so **Norbyte's BG3 Script Extender** is the bridge
   — it loads a `DWrite.dll` directly into the game's executable
   memory space at boot, exposes internal Osiris APIs (prefixed
   with `Osi.`), and provides a standalone interactive command
   line so you can execute code live while the game is running.
3. Install: place `DWrite.dll` in `Baldurs Gate 3/bin/`, next to
   `bg3.exe` / `bg3_dx11.exe`, with a `ScriptExtenderSettings.json`
   if you want the debug console. A separate Script Extender
   window opens alongside the game.
4. Port MemoryLedger to Lua (same shape as Core/MemoryLedger:
   interact / attitude / decay / generalisation), keep one ledger
   per NPC, capped at 64 individuals.
5. Load one profile per NPC type (traits + memory config,
   lore-based, fan interpretation as always). Start with ONE
   NPC type as a test — a shopkeeper in Baldur's Gate first,
   not the whole city, and not a companion first.
6. Hook the game's own events. The exact function names depend
   on Script Extender and the game version — a modder must check
   them against Script Extender's docs for the version they
   target, not copy them from this note. What to hook, in plain
   terms:
   - NPC hurt / attacked, and by whom
   - NPC helped (healed, saved, given gold / food, freed)
   - NPC witnessed you hurt / help someone else
   - dialogue choice taken, and which NPC heard it
   - quest outcome that affects an NPC / faction
   - companion approval change (use it as an *input*, not the
     whole memory — BrainKit is deeper than one approval number)

## 2. Sync — how memory stays the same

- **Single-player:** the ledger lives in the mod, saved in the
  save file. That is the whole sync problem — there is only one
  player. If it isn't saved, every NPC forgets you on reload.
- **Multiplayer / co-op:** the **host** owns the ledger, like
  Dragonwilds / Palworld / GTA V FiveM. The host runs Think and
  owns each NPC's memory. Clients only receive the *result* —
  mode, focus, arousal. If every player's client ran its own
  ledger, the same NPC would remember you as a friend on one
  screen and an enemy on another.
- **Console (Xbox / PlayStation):** Script Extender is PC only.
  Official-toolkit mods can load on console through the in-game
  mod portal, but BrainKit's ledger needs Script Extender, so
  a full BrainKit mod is PC only until Larian ever allows that
  kind of scripting on console. Do not promise a console version.
- Back up your saves before testing any mod. Re-check Script
  Extender after every Larian patch — it breaks on patches,
  and a modder has to re-check it against the new version.

## 3. Acting on the memory — the missing piece

Like every other game, `Think()` returns Calm / Wary / Alarmed +
focus + arousal, but nothing in BG3 moves yet. A full mod still
needs to wire that into NPC behaviour, through Osiris flags /
dialogue / AI:

- a Wary shopkeeper refuses to trade, raises prices, or calls
  a guard
- an Alarmed NPC flees, or fights back
- a friendly NPC approaches, greets you, offers help, a discount,
  or a quest
- a companion's approval moves *with* the ledger, not instead of
  it — BrainKit adds *why* they remember, not just a number
- a faction hears about what you did, and its members act on it
  even if they weren't there

That wiring is the modder's work in-game, against the real
Osiris dialogue and AI — not something this note can fill in alone.

## 4. Performance, so it doesn't lag the game

- Stagger Think — don't run every NPC in Baldur's Gate every tick.
  1/4 per tick is plenty.
- Cap the ledger at 64 individuals per NPC.
- Only run BrainKit on NPCs near the player, not on every NPC
  in the whole act.
- Tick the faction mood (FactionSim) once in a while, not per frame.
- BG3 saves are already big — keep the ledger small, and test
  save / load time with it on.

## Steps for a modder who wants to build it

1. Use Baldur's Gate 3 on PC, single-player first. Keep a clean
   copy / clean save for unmodded play.
2. Install Norbyte's BG3 Script Extender. Launch the game, check
   the Script Extender window opens.
3. Port MemoryLedger to Lua, same shape as the C++ core.
4. Load one profile — one NPC type first, an original NPC
   (a shopkeeper), not a companion.
5. Hook hurt / help / witness / dialogue events, feed kindness
   and threat into the ledger, log attitude + mode to the console.
6. Wire mode into Osiris — a test change first (refuses to trade
   when Wary), before doing the whole city.
7. Save the ledger, test reload + new session + long rest
   (decay should work across rests).
8. Publish on Nexus Mods / Mod.io, free, non-commercial, with
   the honest limits in the description. Back up saves before testing.

## Rules that stay true

- BrainKit reads only world state the game's own AI already sees — it
  just remembers it. No cheating vectors, no paid mods.
- MBTI / personality layers are labeled fan interpretation, never a
  trained neural model.
- Game-derived content is summary, facts, and names only, never verbatim.
  Do not copy Larian dialogue, voice lines, or quest text into the mod.
- Not consciousness. NPCs behave *as if* they remember and learn,
  via associative memory — the same mechanism as real animal conditioning.
- No telemetry, no network, no data leaves the game. BrainKit is
  offline by default.
- Companions are Larian's characters — BrainKit adds memory to how
  they react, it does not rewrite who they are. Keep their writing
  theirs; add original lines only where the mod needs them, and
  label them as mod-added.
