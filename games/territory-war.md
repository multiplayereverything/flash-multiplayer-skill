# Territory War Online

Relay id `tw`. Entry in [DIRECTORY.md](../DIRECTORY.md).

Turn-based team artillery with sticks (Afro-Ninja, 2007), AS2 SWF 8.

- **Path:** local multiplayer to online. Red against blue on up to 4 PCs; each team's sticks are shared out in turn between that team's players.
- **Sync:** the host runs the real match and sends `SN` every frame (changed sticks, everything every 40 frames). On your turn you walk, aim and charge the power meter locally and send `AIM` and `FIRE`; the host checks the turn and fires through the game's own code.
- **Why:** `hitTest` and timer results can differ between players, so only one copy decides.
- **Build:** the mod is compiled into new DoAction tags on frame 3 (`InsertAction.java`); every original tag stays byte-identical. Frame 3, because the title stops there and tags on frame 4 never ran.
- **Hooks:** ten `_root.HUD*` functions wrapped lazily every frame (the game defines them later and redefines some on frame 522), and `_global.Key` replaced by a wrapper because Ruffle ignores `Key.isDown = f`.
- **Connect:** ONLINE (room codes on the relay) is the default every launch; MODE: DIRECT IP is the second choice. DIRECT sends `H|name` / `J|name` to a relay on the host's PC (the legacy room); the guest sends `HI|version` and the host answers a wrong version or a 5th player with `KICK|id|reason`, and a guest closes on `X` (the legacy room keeps it connected). Only the DIRECT addresses are saved, never the mode.
- **Turn menu:** the game shows the same turn menu on every PC; on someone else's turn it's covered and dimmed ("Waiting: Blue: Guest's turn"), the Options buttons stay usable.
- **Bug worth knowing:** the second match in a room handed the guest's sticks to the host. On the first frame at frame 500 the mod's onEnterFrame ran before the game's frame script and read the previous match's teams (the loser's empty). A match now starts on the second frame there.
- **Lab:** 19 scenarios in both modes (`tools/suite.sh`): solo, 2 matches in a row, 3 and 4 players with late joiners (the 3rd from the public list), a 5th refused, lag, guest leaves, guest quits through the game's menu (CPU takes over), host leaves, wrong code, wrong version, vs CPU, mods-info through `RELAY|1|INFO|tw`; turn scripts cover grenade, gun, kick, walk, jump, map view, cancel and skip. Host and guests compare a state hash at every turn start (keyed by match). 42 windows, 0 AVM errors.
- **Ruffle Together:** fits as hot-seat (shared keys, merged across slots; `--coop-keys territory-war`, 2-4 players). The coop SWF is the untouched game. Replays twice identical over 4400 frames; coop-lab in sync with 2, 3 and 4 players over the relay and directly; windows_lab over its late-frame limit at 40 fps (no desync). Released with Ruffle Together 1.0.3.4 as `TerritoryWar_online.swf` (flash-games a1698f6); the relay mod stays in the mod folder.
- **Own turns (2.1):** a frame-3 module answers every `Key.isDown` with the current stick owner's `coop.buttons(slot)` (owner = a pure function of the stick name and the match setup: slots 0/2 red, 1/3 blue), replays turn-menu key releases into the game's own Key listener, and gates the ten turn functions so clicks count only for the owner (`coop.zone` on `_root.HUD` where zones exist). Proof: a script where every non-owner presses keys and the host clicks on a friend's turn gives the same fingerprints as its same-timing clean twin over 4965 frames on the 1.0.3.8 release; 2-4 players in sync. flash-games 673e405.
- **Turns setting (2.3):** with ownership per stick, 4 players and 3 sticks (the campaign puts everyone on red against the CPU) left player 4 without a turn. Now the game's `findCurrentPlayer` is wrapped and each team's turns go round its players (default); the launcher's `--coop-option turns=stick` keeps fixed sticks per player. The replay doesn't pass `--coop-option`, and session fingerprints differ between runs, so the setting is proven with a per-turn trace in headless sessions.
- **Launcher setting:** Turns is a launcher choice, not an in-game button. It lives in flash-games `info.json`
  under `games.territorywar.settings`, and flash-games `tools/update-catalog.ps1` copies it to `catalog.json`
  `settings.territorywar`: id `turns`, type `choice`, scope `host`, since `1.0.3.7`, default `rotation`; choices
  `rotation` (no args) and `stick` (`--coop-option turns=stick`). Launcher 1.0.38+ reads it, so `launcher.json`
  needs no change. Not yet tried in the launcher UI.
- **Now:** Ruffle Together lockstep on the game's own hot-seat; each player plays only their own turns through
  `coop.buttons`. Key map `territory-war`, 2-4 players. Minimum Ruffle Together 1.0.3.7 (older builds fall back to
  plain shared hot-seat keys). Release flash-games f525b54 (SWF 2.3) and de7deb6 (launcher setting). The relay mod
  (room codes and Direct IP) is kept locally.
- **QA (hub level lab-3p+):** replays; coop-lab 2/3/4 over the relay and direct; 4 players vs CPU; the
  intruder-vs-clean twin proof on the 1.0.3.8 release.
- **Not proven:** anything on Ruffle Together 1.0.8 (today's minimum; last tested on 1.0.3.8, and the SWF and the
  launcher setting haven't changed since); two real PCs; Flash Player 32; the Turns toggle in the launcher UI; windows_lab goes over its late-frame limit at 40 fps (no desync).

## Lessons
- A host option goes in flash-games `info.json` `games.<id>.settings`, and the catalog is rebuilt from that. Read it
  with `coop.option(name)` once at boot; anything other than the agreed value means the default.
