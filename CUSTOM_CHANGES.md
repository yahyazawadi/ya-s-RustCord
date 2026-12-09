# ya's RustCord — Custom Fork

Customizations on top of [VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) (`v0.4.47`) for vertical / narrow monitors, Arabic BiDi/RTL support, and editor ergonomics.

## Features Added

### 1. Vertical & Narrow-Window Layout
- **Hide Server List (`Ctrl + Shift + B`)**: Independently hides the left server icon rail (`guild_bar`). Restorable via the `>>` button at the top-left of the channel sidebar header or `Ctrl + Shift + B`.
- **Hide Channel List (`Ctrl + B`)**: Independently hides the channel sidebar (and floating user panel). Restorable via the `>>` button at the top-left of the chat header or voice/stream call header, or `Ctrl + B`.
- **Server Dropdown Toggles**: Both **Hide Server List** and **Hide Channel List** appear as checkboxes under **Hide Muted Channels** in the server header dropdown, with keyboard shortcut hover tooltips.
- **Persisted Layout State**: `hide_server_list`, `hide_channel_list`, and `show_members` (right-side member list) are saved in `prefs.json` and restored across restarts.
- **Narrow Width Support**:
  - Lowered `SIDEBAR_MIN` from `264.0` to `120.0` (`48.0 px` channel list).
  - Removed the `200.0 px` minimum floor on `floating_user_panel` and hid it cleanly below `160.0 px`.
  - Clamped `search_panel` and `new_thread` right panels to `(screen_width * 0.85).min(420.0)`.
  - Collapsed the `244.0 px` chat header search box into a `32×32` magnifier button when header width is `< 540.0 px`.

### 2. Telegram-Style Arabic / BiDi Support
- **Per-Paragraph Direction & Alignment**: Switched `epaint`'s `unicode_bidi::BidiInfo::new(&text, None)` to auto-detect each paragraph's base direction from its first strong directional character (UAX #9 P2/P3). Arabic paragraphs align right and English paragraphs align left independently in the same message or composer.
- **Unicode BiDi Mirroring**: Mirrors paired brackets (`( )`, `[ ]`, `{ }`, `< >`, `« »`, `‹ ›`) for RTL glyphs (UAX #9 L4).
- **Visible RTL Selection**: Paints selection highlights properly across RTL/BiDi rows so `Ctrl + A`, `Shift + Arrow`, and mouse drag selections visibly highlight in blue.
- **Neutral Message RTL Inheritance**: Neutral-only messages (`+`, `???`, `123`, emoji) inside a grouped message block inherit RTL alignment from the previous message in the group (falling back to the next message).
- **Reaction Alignment Setting**: Added **Reaction alignment** in **Settings → Appearance** (`Always left` [default], `Always right`, or `Right on RTL only`), persisted in `prefs.json`.

### 3. Composer Undo / Redo
- **Word-Aware History**: Added per-channel `DraftUndoHistory` in the message composer that snapshots on word boundaries, delete/type transitions, pastes, and `0.6s` pauses.
- **Shortcuts**: Supports `Ctrl + Z` (undo) and `Ctrl + Y` / `Ctrl + Shift + Z` (redo).

### 4. Voice Messages (`voice-message.ogg`)
- **Ogg Opus Playback & Seeking**: Cherry-picked upstream PR [#261](https://github.com/VRonGitHub/RustCord/pull/261) (`kaczzabp:feat/voice-messages`) so `.ogg` Opus voice messages decode natively, render with an interactive waveform player, and support click-to-seek.

## Rebasing onto Upstream
```powershell
git fetch upstream
git rebase upstream/main
cargo build --release -p rustcord
```

