# BrainKit in Palworld — what it needs to function (connection + sync)

Note written 2026-11-30 / 2026-12-01. Status: planning note, not a tested mod yet.
BrainKit is free, original work by Alice (alicezina08). This note is hers to copy, edit, or file.

## Short version

Palworld is the place to try BrainKit in a real Unreal game today.
It already has a live UE4SS mod scene on Nexus Mods, and unlike
RuneScape: Dragonwilds — whose official mod support is still on
Jagex's 2027 roadmap — Palworld doesn't make you wait.

BrainKit needs: **the UE4SS Palworld fork as the host, the Lua sample
as the brain, Pal profiles from the Atlas (299 pals), hooks for damage
and kindness that actually fire in your mode, and the ledger kept
server-side in multiplayer so every player sees the same memory.**

## What BrainKit already has for Palworld

- A Lua sample: `Examples/ue4ss_brainkit_palworld.lua`
- Profile example: **Anubis**, from Alice's Palworld Team Builder dex.
  Traits are the lore-based MBTI heuristic (fan interpretation, as
  always). Body mass is a FAN ESTIMATE unless provenance says sourced.
- MemoryLedger in Lua: threat AND kindness per individual, decay
  (24h half-life), generalisation to categories (e.g. "red_armor").
- Attitude -> mode Calm / Wary / Alarmed, with a focus target.
- Chat commands to test it without relying on damage hooks:
  `!brainkit feed` / `!brainkit hurt` / `!brainkit status`
- Palworld init pattern used by working Palworld mods: hook
  `ServerAcknowledgePossession` / `ClientRestart`, then
  `NotifyOnNewObject` for pals, with RETRY — Blueprint pal classes
  only exist once a player has spawned, so a boot-time hook can fail
  and must be retried, never given up on after one attempt.
- The sample runs standalone in plain Lua/LuaJIT too — the demo at
  the bottom prints attitudes, so you can check the ledger math
  without launching Palworld.

## 1. Connection — how it plugs into the game

Palworld 1.0 (Steam), Windows PC only.

1. Install the **UE4SS Palworld fork (Okaetsu build)** into `Palworld/`.
   PalSchema is optional, recommended by most Palworld Lua mods.
2. Put the sample at:
   `Palworld/Pal/Binaries/Win64/ue4ss/Mods/BrainKitPal/Scripts/main.lua`
   and enable it in UE4SS Mods (`enabled.txt` / `mods.txt`, per your
   UE4SS version).
3. Launch Palworld, load a world, watch the UE4SS console log.
4. Test with chat first: `!brainkit feed`, `!brainkit hurt`,
   `!brainkit status` — that proves the ledger reacts, even before
   any damage hook is wired.

Hook paths in the sample — what is verified, and what is not:
- **VERIFIED** (seen in working Palworld mods/tutorials):
  chat — `/Script/Pal.PalGameStateInGame:BroadcastChatMessage`
  level-up — `/Script/Pal.PalMonsterCharacter:MasterWazaUpdateWhenLevelUp`
  (logs only in the sample; a real mod could feed it as a growth event)
  init — `/Script/Engine.PlayerController:ServerAcknowledgePossession`
  and `ClientRestart`
- **CANDIDATE** (best-effort, try in order — may not exist in 1.0):
  generic damage — `/Script/Engine.Actor:ReceiveAnyDamage`
  Never present a candidate as verified.

## 2. Honest limits — read before using

These come from real Palworld mods, and the sample is built around them:

1. **Pal damage routing differs by mode.** One Nexus damage mod
   reports player-owned Pal damage is hookable on a DEDICATED SERVER
   only; in single-player / player-hosted co-op the game applies Pal
   damage natively in C++, which UE4SS Lua hooks cannot intercept.
   Player damage hooks DO work in single-player in other mods.
   So: do not assume a damage hook fires for every Pal in every mode.
   The sample logs when a hook fails, and the chat commands always
   work as a fallback.
2. **Game updates break hooks.** If Palworld updates and a function
   path changes, the script logs "hook not available" and keeps
   running; it never crashes the game on a missing hook.
3. **Hook registration uses pcall + retry.** Every hook attempt is
   wrapped so a missing function can't crash the game, and the
   retry loop runs every 10s for 5 minutes until the hooks land.

## 3. Sync — how memory stays the same for everyone

- In **single-player**, the ledger lives in the mod on your PC.
  That is the whole sync problem — there is only one player.
- In **multiplayer / dedicated server**, the ledger has to live
  server-side, like in Dragonwilds. If every player's PC ran its
  own ledger, the same Pal would remember you as a friend on one
  screen and an enemy on another.
- So: install the same mod set, same version, on the dedicated
  server AND on every player's PC. Clients receive the *result* —
  mode, focus target, arousal — not their own separate memory.
- The sample as written does NOT save the ledger to disk and does
  NOT sync it across a server yet. That is the next step for a
  modder: save ledger state into the world save, and replicate
  mode/focus to clients. Until then, treat it as a live-session
  brain: it remembers within a session, it forgets on reload.
- Back up your characters and worlds first, before testing any mod.

## 4. Acting on the memory — the missing piece

Like the Skyrim sample, `Think()` in the Palworld sample returns a
mode and a focus, but nothing in Palworld moves yet. A full mod
still needs to wire that into Pal behaviour: a Wary Pal keeps
distance, an Alarmed Pal flees or calls for help, a friendly Pal
approaches and accepts food. In Palworld that means finding the
real Pal AI / behaviour hooks — the same "find the real paths"
work as in Dragonwilds, tested in-game.

## 5. Performance, so it doesn't lag the game

- Stagger Think — don't run every Pal every tick.
- Cap the ledger at 64 individuals per Pal.
- Keep the chat-command test path cheap; it is the safe way to
  prove the loop before wiring damage hooks.

## Steps for a modder who wants to finish it

1. Install the UE4SS Palworld fork, put the sample in
   `ue4ss/Mods/BrainKitPal/Scripts/main.lua`, enable it.
2. Launch, load a world, type `!brainkit feed` / `!brainkit hurt` /
   `!brainkit status` in chat. Check the mode flips.
3. Replace the Anubis profile with your Pal from the Atlas
   (299 pals, lore-based traits, fan-estimate masses labelled as such).
4. Try the damage hook candidates in order, with pcall + logging.
   Log which ones fire in single-player vs dedicated server.
5. Wire mode/focus into Pal behaviour (the act-on-it step).
6. Add save + server sync, so memory survives reloads and matches
   across players.
7. Publish on Nexus Mods / CurseForge, with the honest limits above
   in the description. Back up saves before testing.

## Rules that stay true

- BrainKit reads only world state the game's own AI already sees — it
  just remembers it. No cheating vectors, no paid mods.
- MBTI / personality layers are labeled fan interpretation, never a
  trained neural model.
- Game-derived content is summary, facts, and names only, never verbatim.
- Not consciousness. Creatures behave *as if* they remember and learn,
  via associative memory — the same mechanism as real animal conditioning.
- No telemetry, no network, no file writes outside the mod folder.
  The sample writes nothing to your world settings.
