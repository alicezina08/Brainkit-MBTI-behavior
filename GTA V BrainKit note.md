# BrainKit in GTA V — what it needs to function (connection + sync)

Note written 2026-11-30 / 2026-12-01. Status: planning note, not a tested mod yet.
BrainKit is free, original work by Alice (alicezina08). This note is hers to copy, edit, or file.

## OFFLINE ONLY — read this first

**Story mode only. Never GTA Online. Offline, single-player only.**

Rockstar and Take-Two have tolerated non-commercial single-player
mods since 2017, and on September 10, 2026 Rockstar published formal
Mod Guidelines that keep that tolerance but draw new limits.
The one rule that never bends: mods stay out of GTA Online, where
they lead to suspensions and permanent bans.

Script Hook V does not work online and simply closes the game if
you try to switch to multiplayer, and BattlEye monitors online mode
on PC. That is a safety net, not permission — keep a clean,
unmodded copy for GTA Online, and a separate modded copy for
story mode. Never launch GTA Online with mods present.

## Short version

BrainKit in GTA V is a story-mode ped mod: ordinary people in
Los Santos — a shopkeeper, a taxi driver, a gang member — who
remember *you specifically*: that you helped them, hurt them,
saved them, or ignored them, and act differently because of it.

BrainKit needs: **Script Hook V as the host on PC Legacy,
a C++ .asi plugin (or .NET script) running the ledger, hooks
into ped damage / help / witness events, and the ledger saved
in the mod's data so it survives reloads.**

## What BrainKit already has — and what it doesn't yet

- BrainKit already has: the portable core (MemoryLedger +
  FactionSim + BrainProfile in `Core/`), the Atlas profiles, and
  the same ledger idea in Lua (Dragonwilds / Palworld), Papyrus
  (Skyrim / Fallout 4), C# (Stardew Valley, planned), and Java
  (Minecraft, planned).
- BrainKit does NOT yet have a GTA V sample. There is no Script
  Hook V / .asi BrainKit code in the repo yet. This note is the
  plan for one — a modder would port the core to C++ / C#, following
  the pattern of the other samples.
- That is honest, and it matters: do not present a GTA V BrainKit
  mod as existing until one is built and tested in-game, offline.

## 1. Connection — how it plugs into the game

GTA V on PC, story mode, offline. Legacy version first (see below).

1. **Pick the version: Legacy.** Since March 4, 2025 GTA V on PC
   comes in two versions. Legacy is the modding classic: OpenIV
   works natively there, nearly every existing mod targets it,
   and it is the only one compatible with FiveM. Enhanced changed
   the format and encryption of the game's archives, which
   initially knocked OpenIV and a chunk of mods out. If mods are
   your priority, stay on Legacy.
2. **Script Hook V** — written by Alexander Blade, the library
   that lets script mods (usually `.asi` files) call the game's
   own functions. Install it in the game folder, launch story mode.
3. **OpenIV** — for archive editing, if the mod needs it. Use
   OpenIV's "mods" folder, so the original files stay clean.
4. Port MemoryLedger to C++ (same shape as Core/MemoryLedger.h/.cpp:
   interact / attitude / decay / generalisation), keep one ledger
   per ped, capped at 64 individuals.
5. Load one profile per ped type (traits + memory config,
   lore-based, fan interpretation as always). Start with ONE
   ped type as a test — a shopkeeper first, not the whole city.
6. Hook the game's own ped events. The exact function names
   depend on Script Hook V and the game version — a modder must
   check them against Script Hook V's docs for the version they
   target, not copy them from this note. What to hook, in plain terms:
   - ped hurt / attacked, and by whom
   - ped helped (healed, saved from police / a gang, given money)
   - ped witnessed you hurt / help someone else
   - ped traded with / talked to (where the game has that)

## 2. The Rockstar rules — the line BrainKit must stay on

From Rockstar's September 10, 2026 Mod Guidelines, modders are
asked not to:
- expand or modify Rockstar's official storylines, missions or characters
- combine maps, characters or assets from one Rockstar game into another
- create, share or use cheat menus that interfere with online services
- use anyone else's intellectual property, including brands, logos,
  music and real-world locations
- modify or reuse voice performances from Rockstar games
- monetise mods outside Rockstar's Creator Platform, or add loot
  boxes, real-money gambling or crypto assets

The guidelines state they are not a license and Rockstar can take
down any mod at any time. How strictly they will be enforced is
not known yet.

**What that means for BrainKit, plainly:**
- Do NOT rewrite Franklin, Michael, Trevor, or any story character
  to remember you differently. That is modifying official characters.
- DO use original peds / new NPCs — a shopkeeper, a taxi driver,
  a gang member, a stranger — who remember you. That is the safe side.
- Do NOT use Rockstar voice lines for new BrainKit dialogue.
  Write original lines, or use text only.
- Free, non-commercial, story mode only. No paid mod, no loot boxes,
  no crypto, nothing online.

## 3. Sync — how memory stays the same

- **Single-player / story mode:** the ledger lives in the mod,
  saved in the mod's own data / the save. That is the whole sync
  problem — there is only one player. If it isn't saved, every
  ped forgets you on reload.
- **FiveM (multiplayer, separate from GTA Online):** if a modder
  ever takes BrainKit to FiveM, the ledger HAS to live server-side.
  The server runs Think and owns each ped's memory. Clients only
  receive the *result* — mode, focus, arousal. If every player's
  client ran its own ledger, the same ped would remember you as
  a friend on one screen and an enemy on another. FiveM is a
  separate platform, now owned by Rockstar, where the *server*
  provides custom content. That is where modded multiplayer
  belongs — not GTA Online, ever.
- Back up your saves and your clean game folder before testing
  any mod. Keep a clean copy for GTA Online.

## 4. Acting on the memory — the missing piece

Like every other game, `Think()` returns Calm / Wary / Alarmed +
focus + arousal, but nothing in GTA V moves yet. A full mod still
needs to wire that into ped behaviour:
- a Wary ped keeps distance, refuses to talk, or calls police
- an Alarmed ped flees, or fights back
- a friendly ped approaches, greets you, offers help / a discount
- a gang member remembers which gang you helped, and which
  territory you took
That wiring is the modder's work in-game, against the real ped AI
— not something this note can fill in alone.

## 5. Performance, so it doesn't lag the game

- Stagger Think — don't run every ped in Los Santos every tick.
  1/4 per tick is plenty.
- Cap the ledger at 64 individuals per ped.
- Only run BrainKit on peds near the player, not on every ped
  in the whole map.
- Tick the gang / area mood (FactionSim) once in a while, not per frame.

## Steps for a modder who wants to build it

1. Use GTA V Legacy on PC, story mode, offline. Keep a clean
   copy for GTA Online, separate.
2. Install Script Hook V. Launch story mode, check it loads.
3. Port MemoryLedger to C++ / C#, same shape as the C++ core.
4. Load one profile — one ped type first, an original NPC, not
   a story character.
5. Hook hurt / help / witness events, feed kindness and threat
   into the ledger, log attitude + mode to the console.
6. Wire mode into ped behaviour — a test change first (keeps
   distance when Wary), before doing the whole city.
7. Save the ledger, test reload + new session.
8. Publish on gta5-mods.com / Nexus Mods, free, non-commercial,
   story mode only, with the honest limits and the Rockstar
   rules in the description. Back up saves before testing.

## Rules that stay true

- BrainKit reads only world state the game's own AI already sees — it
  just remembers it. No cheating vectors, no paid mods, nothing online.
- MBTI / personality layers are labeled fan interpretation, never a
  trained neural model.
- Game-derived content is summary, facts, and names only, never verbatim.
- Not consciousness. Peds behave *as if* they remember and learn,
  via associative memory — the same mechanism as real animal conditioning.
- No telemetry, no network, no data leaves the game. BrainKit is
  offline by default.
