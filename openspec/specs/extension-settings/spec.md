# extension-settings Specification

## Purpose

Defines the extension's user-facing Telegram settings: defaults, persistence through browser storage, options-page fields, and caption prefix behavior.

## Requirements

### Requirement: Default settings

The extension SHALL default to an empty bot token, an empty channel ID, and caption prefix enabled. On install, the background service worker SHALL merge stored values over these defaults and write the merged settings back, preserving existing stored values.

#### Scenario: Fresh install seeds defaults

- **WHEN** the extension installs and storage has no saved settings
- **THEN** storage is written with an empty bot token, an empty channel ID, and caption prefix enabled

#### Scenario: Existing stored values survive install

- **WHEN** storage already holds a bot token, channel ID, and disabled caption prefix
- **THEN** the merged settings written on install keep those stored values

### Requirement: Options page fields

The options page SHALL show a Bot Token password input, a Channel ID or @username text input, a Behavior checkbox labeled "Prefix Telegram captions with “New post”", Save buttons, and hint text about direct video download, HLS playlist rescue, and `localStorage.ttt-debug = 1`. The page SHALL load stored settings merged with defaults into these fields.

#### Scenario: Stored settings hydrate the form

- **WHEN** the options page opens with a saved bot token, channel ID, and caption prefix value
- **THEN** the inputs display those stored values

### Requirement: Saving settings

The options page SHALL persist settings with bot token and channel ID trimmed and caption prefix kept as a boolean. Manual Save SHALL show "Saved" for 1.5 seconds. After settings hydrate, edits SHALL autosave 500 milliseconds later and show "Auto-saved" for 1.5 seconds.

#### Scenario: Manual save trims values

- **WHEN** the user enters whitespace around the bot token or channel ID and clicks Save
- **THEN** storage receives trimmed values and the status shows "Saved"
- **AND** the status clears after 1.5 seconds

#### Scenario: Editing autosaves

- **WHEN** the user changes a field after settings have hydrated and waits 500 milliseconds
- **THEN** normalized settings are saved with the status "Auto-saved"
