# BrainKit in Skyrim — what it needs to function (connection + sync)

Note written 2026-11-30 / 2026-12-01. Status: planning note, not a tested mod yet.
BrainKit is free, original work by Alice (alicezina08). This note is hers to copy, edit, or file.

## Short version

Skyrim is single-player, so there is no multiplayer sync to solve.
The "sync" in Skyrim is just: **does the creature's memory survive
saving, loading, and fast-travelling?**

BrainKit needs: **a Creation Kit plugin with the Papyrus script
attached to NPCs, traits set per NPC (or SKSE on PC to load real JSON
profiles), the mode wired into AI packages so the NPC actually behaves
differently, and the ledger saved in the NPC's script state so it
persists across saves.**

## What BrainKit already has for Skyrim

- A Papyrus sample: `Examples/brainkit_skyrim_console.psc`
  (`BK_Brain`, extends Actor)
- It is a MemoryLedger in Papyrus: threat AND kindness per individual,
  with forgetting (decay, half-life in game days) and generalisation
  to categories. Papyrus has no dictionaries, so memory is parallel
  arrays: `KnownIDs[]` / `Threat[]` / `Kindness[]` / `LastSeen[]`.
- Attitude -> mode Calm / Wary / Alarmed, from traits. Fearful NPCs
  alarm sooner; aggressive ones tolerate more threat.
- Hooks are vanilla actor events only: `OnHit`, `OnActivate`,
  `OnCombatStateChanged`. Those fire on console too.
- It is a scaffold, NOT a tested mod. It has NOT been compiled in the
  Creation Kit or tested in-game. It is one script for one NPC.

## PC — Skyrim Special / Anniversary Edition

1. **Creation Kit + a plugin file** — an `.esp` / `.esl` made in the
   Creation Kit, the script compiled there, attached to an NPC
   (a test follower / guard first), traits set as script properties.
   That is the connection: the script lives on the NPC.
2. **Profiles** — vanilla Papyrus has no dictionaries and can't read
   JSON files, so a profile can't just be loaded from an Atlas JSON
   like on PC Dragonwilds. On vanilla PC you'd set traits as
   properties on each NPC in the Creation Kit, or…
3. **SKSE, if you want the real core** — SKSE + PapyrusUtil /
   JContainers / JsonUtil would let a mod actually read BrainKit
   profile JSONs, use real dictionaries, and store more memory.
   Or the C++ core could be compiled as an SKSE DLL plugin, with
   Papyrus just calling into it. That is the Dragonwilds-equivalent
   path, but it is PC-only — SKSE doesn't exist on console.
4. **Acting on the memory** — this is the missing piece in the sample.
   `Think()` sets `CurrentMode`, `FocusTarget` and `Arousal`, but
   nothing in Skyrim moves yet. Wire that to vanilla AI:
   `EvaluatePackage`, AI packages, `SetActorValue` for aggression /
   confidence, faction relations — so a Wary NPC keeps distance,
   an Alarmed one calls for help, a friendly one accepts food.
   The Behaviour Tree equivalent in Skyrim is packages, not a blackboard.
5. **Sync = save persistence** — the ledger is stored in parallel
   arrays on the NPC's own script state, which Skyrim saves with the
   game. No server, no client to keep in step — but it does mean the
   memory only lives as long as that NPC's script state is intact,
   and Papyrus is slow, so stagger Think, cap at 64 individuals,
   and don't run it on every NPC every frame.

## Xbox Series X — the console version

This is what the sample was actually written for, and it is much
more limited:

- **Pure vanilla Papyrus only.** No SKSE, no DLLs, no Lua, no
  external code, no file reads, no network.
- **Bethesda.net only**, 5 GB / 150-mod limit. The mod has to be
  built in the Creation Kit on PC, compiled there, saved as
  `.esp` / `.esl`, uploaded to Bethesda.net, then installed on Xbox
  from the in-game Mods menu.
- Same ledger idea, same limits: one script per NPC, traits as
  properties, memory in arrays, and the act-on-it wiring still has
  to be added with vanilla packages.

## What I (Muse / C) can and can't do from here

I CAN:
- write the Papyrus script and the note, clean it up, explain the steps
- package the files ready for a modder to open in the Creation Kit
- check the Papyrus by reading it (not by compiling it)

I CAN'T, from here:
- compile in the Creation Kit, or test in-game (no Skyrim, no Xbox here)
- upload to Bethesda.net or Nexus Mods
- make a finished, tested Skyrim mod on my own — that last step needs
  a modder with Skyrim + the Creation Kit

## Steps for a modder who wants to finish it

1. Open the Creation Kit, create script `BK_Brain` from
   `Examples/brainkit_skyrim_console.psc`, attach it to a test NPC.
2. Set the trait properties (aggression, sociability, curiosity,
   fearfulness, territoriality, memory half-life, max individuals).
3. Compile in the Creation Kit. Fix any Papyrus errors it reports.
4. Wire `CurrentMode` / `FocusTarget` / `Arousal` into AI packages
   (EvaluatePackage, aggression/confidence actor values, faction).
5. Test in-game on PC first: hurt the NPC, feed the NPC, check the
   mode flips Calm -> Wary -> Alarmed and back with time.
6. Save as `.esp` / `.esl`. For Xbox, upload to Bethesda.net.
   For PC, publish on Nexus Mods / Bethesda.net.
7. Back up saves before testing. Keep the mod well under 5 GB
   (the script alone is a few KB).

## Rules that stay true

- BrainKit reads only world state the game's own AI already sees — it
  just remembers it. No cheating vectors, no paid mods.
- MBTI / personality layers are labeled fan interpretation, never a
  trained neural model.
- Game-derived content is summary, facts, and names only, never verbatim.
- Not consciousness. Creatures behave *as if* they remember and learn,
  via associative memory — the same mechanism as real animal conditioning.
- No telemetry, no network, no file writes outside the mod folder.
