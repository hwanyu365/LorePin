# LorePin Changelog

## [1.1.1] - 2026-12-04

### Changed
- Updated the Interface number to `120107` (Midnight 12.1.7).

## [1.1.0] - 2026-11-15

### Added
- Custom categories: create and delete them in the settings panel by choosing a name, an icon (one of 12), and a color. Deleting a category also deletes its pins (the confirmation dialog shows the pin count).
- Select multiple pins in the pin list to change their category or delete them at once (with a confirmation dialog).
- The category filter in the pin list is now a multi-select dropdown, so its width stays the same no matter how many categories there are.
- ESC closes LorePin windows (creation popup, detail panel, list). If the detail panel has unsaved changes, you are asked whether to discard them.
- The settings panel title shows the addon version.

### Changed
- Input errors disable the [Save] button, and hovering over it shows the reason. Invalid coordinate fields are shown in red.
- Save and command failures are also shown as an error message at the top of the screen (still logged in chat).
- Right-clicking a row in the pin list also opens the detail panel.

### Removed
- The `/lp detail <id>` and `/lp delete <id>` commands. View and delete pins from the list and the detail panel instead.
- The minimap option in the settings panel. Showing pins on the minimap is not supported.

### Fixed
- Pins could be saved with a title consisting only of whitespace.

## [1.0.2] - 2026-10-18

### Changed
- Updated the Interface number to `120105` (Midnight 12.1.5).

## [1.0.1] - 2026-08-15

### Changed
- Updated the Interface number to `120100` (Midnight 12.1).

## [1.0.0] - 2026-04-18

Initial public release.

### Features
- **Personal pin system**: drop pins at any world map location with a title, note, and category.
  Everything persists across sessions and is shared across all characters on the account.
- **Six built-in categories** (General, Quest, Danger, Gather, Scenic, Complete) plus
  user-defined custom categories.
- **World map rendering**: pins appear as colored, category-iconned markers on the
  world map. Hovering shows a tooltip with title, category, note, and coordinates.
- **Unified detail / edit panel**: left-click a pin on the map or a row in the list
  to open it. Fields are always editable; the button row switches between
  `[Waypoint] [TomTom] [Delete] [Close]` and `[Save] [Cancel] [Close]` based on
  whether there are unsaved changes. An asterisk (`*`) marks unsaved state.
- **Pin creation popup** with editable X/Y coordinates, `[Current Location]`,
  and `[Pick on Map]` mode. ESC or right-click on the map cancels picking and
  restores the popup with its previous content.
- **List panel** (`/lp list`) with search, multi-select category filter,
  and sort by newest / oldest / map. Per-row `[Waypoint]` and `[TomTom]`
  toggle buttons for quick navigation.
- **Blizzard Settings panel** (`/lp settings`) for world-map / minimap visibility,
  icon size, maximum pin count, reset-settings, reset-all-pins, and
  open-pin-list shortcuts.
- **Waypoint integration**: built-in WoW user waypoint (toggle, only one pin
  can be active at a time) plus optional TomTom integration when that addon
  is installed (toggle per pin, automatic cleanup on pin deletion).
- **Korean and English** localization.

### Commands
- `/lp` — open the new-pin popup at the player's current location
- `/lp <title>` — quick-create a pin with a pre-filled title
- `/lp list` — open the pin list panel
- `/lp detail <id>` — open the detail panel for a specific pin
- `/lp delete <id>` — delete a pin by ID
- `/lp settings` — open the settings panel
- `/lp help` — show help in chat

### Technical notes
- Built on pure WoW API (Lua 5.1), no external library dependencies.
- UI built through a shared `UI/Layout.lua` helper module (constants,
  dialog scaffolding, form rows, button rows, state helpers) that enforces
  consistent alignment, chrome offsets, label centering, and button states
  across all dialogs.
- Account-wide `SavedVariables` (`LorePinDB`).
- Midnight (12.0.0+) compatible; Interface 120000.
