# BrainKit in Minecraft — what it needs to function (connection + sync)

Note written 2026-11-30 / 2026-12-01. Status: planning note, not a tested mod yet.
BrainKit is free, original work by Alice (alicezina08). This note is hers to copy, edit, or file.

## Short version

Minecraft Java Edition is the biggest audience BrainKit could reach —
and villagers are the perfect test. They already grunt, shuffle, and
trade through a fixed menu, and the game already tracks a rough
village reputation. BrainKit adds what that doesn't: *this* villager
remembering *you specifically* — that you fed them, hurt them, saved
them from a zombie, or ignored them — and acting differently because
of it, not just changing a price.

BrainKit needs: **a Java mod on Fabric or NeoForge, a MemoryLedger
ported to Java, hooks into trade / gift / hurt / gossip events, and
the ledger stored in the world save, server-side, so every player
sees the same memory.**

## Java Edition only — say this first

- **Minecraft Java Edition only.** Bedrock Edition is a different
  game with add-ons, not Java mods — a Java BrainKit mod will not
  run there. Do not promise a Bedrock version from this note.
- Java Edition mods are Java jars loaded by a mod loader.
  The two main loaders both work:
  - **Fabric** — lightweight and modular, with the Fabric API library
  - **NeoForge** — full-featured (the modern successor to Forge)
  Both track new releases closely. Minecraft 26.1 and newer run on
  Java 25, and since 26.1 the game ships without obfuscation, so mods
  work against Mojang's own names.
- Mods are usually published on **Modrinth or CurseForge**.
- Pick ONE loader for a first version. Fabric is the lighter start;
  NeoForge is the heavier, full-featured one. Do not try to ship
  both at once.

## What BrainKit already has — and what it doesn't yet

- BrainKit already has: the portable core (MemoryLedger +
  FactionSim + BrainProfile in `Core/`), the Atlas profiles, and
  the same ledger idea in Lua (Dragonwilds / Palworld), Papyrus
  (Skyrim), and C# (Stardew Valley, planned).
- BrainKit does NOT yet have a Minecraft sample. There is no Java
  BrainKit code in the repo yet. This note is the plan for one —
  a modder would port the core to Java, following the pattern of
  the Lua and Papyrus samples.
- That is honest, and it matters: do not present a Minecraft
  BrainKit mod as existing until one is built and tested in-game.

## 1. Connection — how it plugs into the game

1. Pick a loader (Fabric first is the lighter start). Set up a
   mod project from the official generator / template.
2. Port MemoryLedger to Java — same shape as Core/MemoryLedger.h/.cpp:
   interact / attitude / decay (24h half-life) / generalisation.
   Keep one ledger per mob / villager, capped at 64 individuals.
3. Load one profile per mob type from the Atlas (traits + memory
   config, lore-based, fan interpretation as always).
   Start with ONE villager profession as a test — a librarian,
   a farmer, and a cleric should all feel different, but start
   with one.
4. Hook the game's own events. A Fabric / NeoForge mod subscribes
   to events and reads game state directly. The exact event names
   depend on the loader and the Minecraft version — a modder must
   check them against the loader's docs for the version they target,
   not copy them from this note. What to hook, in plain terms:
   - trade completed / trade refused
   - gift given (or item given to a mob)
   - villager hurt / attacked, and by whom
   - villager saved (zombie cured, golem built nearby)
   - gossip / reputation changes the game already makes

## 2. What the game already tracks — read it, don't replace it

Minecraft already has a village reputation system, and other mods
already build on it. One example on CurseForge, Balanced Villagers,
adds a deep reputation system affecting trade prices — from trade
refusal to 50% discounts — with penalties for harming villagers,
killing golems, or trapping them in cages.

BrainKit should read that, not replace it, and add what it doesn't
track:
- **Per-individual memory, not village-wide reputation.** The game
  knows the village likes you. BrainKit knows *this* librarian
  remembers you cured them, while *that* farmer remembers you hit them.
- **Kindness vs threat, separately.** A villager can be grateful
  and afraid at the same time. Hearts / reputation is one number;
  BrainKit's attitude is kindness minus threat, decayed over time.
- **Categories to generalise to:** e.g. "golem-builder",
  "zombie-curer", "villager-hurter". A slice of every lesson
  generalises, so a stranger who builds a golem starts a little ahead.

## 3. Acting on the memory — the missing piece

Like every other game, `Think()` returns Calm / Wary / Alarmed +
focus + arousal, but nothing in Minecraft moves yet. A full mod
still needs to wire that into mob behaviour:
- a Wary villager keeps distance, trades reluctantly, or hides
- an Alarmed villager panics, runs, or calls an iron golem
- a friendly villager approaches, offers better trades, follows you
- a tamed mob (wolf, horse, cat) trusts you more, or less, over time
That wiring is the modder's work in-game, against the real mob AI
/ Brain (Minecraft's own mob Brain system) — not something this
note can fill in alone.

## 4. Sync — how memory stays the same for everyone

- **Single-player:** the ledger lives in the mod, saved with the
  world. That is the whole sync problem — there is only one player.
- **Multiplayer / dedicated server:** the ledger HAS to live
  server-side. The server runs Think and owns each mob's memory.
  Clients only receive the *result* — mode, focus, arousal,
  trade prices. If every player's client ran its own ledger, the
  same villager would remember you as a friend on one screen and
  an enemy on another.
- Install the same mod, same version, on the server AND on every
  player's client (for a Fabric / NeoForge mod — Paper / Purpur
  servers use plugins, not these mods, and are a different path).
- **Save persistence:** store the ledger in the world save
  (the mod's own saved data / attachments), with decay in game time.
  If it isn't saved, every villager forgets you on reload.
- Back up your world before testing any mod.

## 5. Performance, so it doesn't lag the game

Minecraft already struggles with crowded villages — one CurseForge
mod exists just to throttle NPC-town AI cost. So:
- Stagger Think — don't run every mob every tick. 1/4 per tick is plenty.
- Cap the ledger at 64 individuals per mob.
- Only run BrainKit on mobs near a player, not on every mob in
  every loaded chunk.
- Tick the village / faction mood once a day, not per frame.

## Steps for a modder who wants to build it

1. Pick a loader (Fabric first), pick ONE Minecraft version,
   set up a mod project from the official generator.
2. Port MemoryLedger to Java, same shape as the C++ core.
3. Load one profile — one villager profession first.
4. Hook trade / gift / hurt events, feed kindness and threat
   into the ledger, log attitude + mode to the console.
5. Wire mode into behaviour — a test trade-price change, or a
   villager keeping distance when Wary, before doing the whole village.
6. Save the ledger in the world save, test reload + new day.
7. Test on a server (host + client) before claiming multiplayer works.
8. Publish on Modrinth / CurseForge, with the honest limits in the
   description. Back up worlds before testing.

## Rules that stay true

- BrainKit reads only world state the game's own AI already sees — it
  just remembers it. No cheating vectors, no paid mods.
- MBTI / personality layers are labeled fan interpretation, never a
  trained neural model.
- Game-derived content is summary, facts, and names only, never verbatim.
- Not consciousness. Mobs behave *as if* they remember and learn,
  via associative memory — the same mechanism as real animal conditioning.
- No telemetry, no network, no data leaves the game. BrainKit is
  offline by default; a mod that calls a cloud AI is a different mod,
  not this one — say so plainly if anyone asks.
