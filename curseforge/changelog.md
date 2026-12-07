## 1.4.0

- **Live On-Screen Roll Tracker ("Who Rolled What")**: Even with chat roll spam hidden, you can now see in real time who pressed **Need / Greed / Disenchant / Transmog / Pass** for each item in a compact movable window — including *after* you've already made your own roll and Blizzard's roll bar closes. Lingers briefly (2 seconds) after a roll finishes to show the winner, then hides automatically.
- **Vote Counts & Player Tooltips on Roll Buttons**: Each Need / Greed / Disenchant / Transmog / Pass button on the loot roll bar now shows how many players picked it, and hovering any button lists their class-colored names and roll numbers.
- **Live Test Roll Preview**: `/rollmove test` now simulates party members clicking buttons over a few seconds so you can preview and position the live tracker anytime.
- **New Settings & Commands**: Toggle the live tracker (`/rollmove live`) and button vote counts (`/rollmove buttons`) directly in `/rollmove config` or via slash commands.

## 1.3.4

- Fixed item tooltips flickering when hovering over loot roll icons while other players are rolling.
- Fixed chat hover tooltips occasionally closing early when moving the cursor near chat links.

## 1.3.3

- Fixed chat roll grouping so intermediate Need / Greed / Pass / Roll messages properly collapse into one expandable line in both Blizzard chat and **Chattynator**.
- Fixed duplicate entries appearing in the Roll History window for the same item drop.
- Improved tooltip positioning when hovering item icons and chat roll buttons.

## 1.3.2

- Fixed delayed `CHAT_MSG_LOOT` filter registration (`CreateSecureFiltersArray` startup race on `16001` clients) with automatic `C_Timer.After` retries.
- Fixed WoW Forever two-word character names (`First Surname`) causing duplicate player entries or missing class colors in chat and Roll History.
- Added suppression/binding for bare `|HlootHistory:...|h[Loot]|h: [Item]` roll-start announcements and `/rollmove debug` diagnostics.

## 1.3.1

- Fixed `CHAT_MSG_LOOT` filter registration on `16001` clients using `ChatFrameUtil.AddMessageEventFilter` (real group loot rolls were bypassing the chat grouping filter).
- Fixed loot line parsing for `|cnIQ...:` item links, `|HlootHistory:...|h` tags, and `lineID == 0` deduplication.

## 1.3.0

- **Chat Roll Anti-Spam**: Group intermediate Need / Greed / Disenchant / Transmog / Pass chat lines into one compact expandable line (`[+ Rolls (N)]`). Clicking it expands/collapses all player rolls inline; works with both Blizzard Chat and **Chattynator**.
- **Roll History & Details Window (`/rollmove history`)**: Click `[Details]` / `[Rolls]` in chat (or `Shift + Right-click` the minimap button) to inspect who rolled what, class colors, `1–100` roll values, and the winner for the last 60 rolls. Hovering chat roll links shows an instant tooltip preview.
- **Loot History Sync**: Enriches participant rolls from `C_LootHistory` when available (helpful when Detailed Loot Information is disabled).
- **Test Mode Roll Simulation**: Clicking Need / Greed / Disenchant / Pass in `/rollmove test` now simulates a 5-player party roll and outputs the expandable summary to chat.
- **Russian (`ruRU`) Localization**: Translated settings window, anchor hints, minimap tooltips, chat buttons, and Roll History window.
- **Bug Fixes**:
  - Fixed test roll button hooks hiding real loot roll frames after `/rollmove test` was used earlier in the session.
  - Fixed "Hide in combat" so new loot roll windows opening mid-combat stay hidden until combat ends.

## 1.2.2

- Fixed loot roll window scaling inside `GroupLootContainer` and added support for 5–10 simultaneous visible rolls.

## 1.2.1

- Disabled "Hide in combat" by default.

## 1.2.0

- Added graphical settings window (`/rollmove config`), minimap button, combat hide toggle, and visible roll queue limit.

## 1.1.0

- Added 4-slot stack mover preview, `/rollmove test`, and interactive test roll mode.

## 1.0.0

- Initial release.
