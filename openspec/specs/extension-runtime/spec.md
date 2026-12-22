# extension-runtime Specification

## Purpose

Defines the MV3 manifest configuration, background message routing, MAIN-world injection targeting, and runtime messaging transport of TTT.

## Requirements

### Requirement: Manifest permissions and CSP

The extension manifest SHALL be Manifest V3 with storage and scripting permissions and host permissions for x.com, twitter.com, api.x.com, cdn.syndication.twimg.com, video.twimg.com, and api.telegram.org. Its extension-page CSP SHALL allow scripts and objects from self and connections to self plus those API origins.

#### Scenario: Host permissions and CSP cover Telegram

- **WHEN** the built manifest is inspected
- **THEN** `api.telegram.org/*` is a host permission and appears in the extension-pages `connect-src` CSP

### Requirement: Manifest entries

The manifest SHALL name the extension TTT, version 1.2.1, with description "Sends X post media to Telegram with one click.", options page `options/index.html`, action title `TTT`, icons, and the `open_settings` command with Ctrl+Shift+Y (Command+Shift+Y on macOS).

#### Scenario: Options page and action title are configured

- **WHEN** the built manifest is inspected
- **THEN** `options_page` is `options/index.html` and the action default title is `TTT`

### Requirement: Background message routing

The background service worker SHALL handle `SEND_TO_TELEGRAM`, `ENSURE_PAGE_BLOB_BRIDGE`, `ENSURE_PAGE_STREAM_VIDEO_DISCOVERY`, `ENSURE_PAGE_TWITTER_VIDEO_RESOLVER`, `REPORT_RECOVERED_VIDEO_CANDIDATES`, and `GET_RECOVERED_VIDEO_CANDIDATES`. Each handled operation SHALL respond with `{ ok: true, result }` or `{ ok: false, error }`; unsupported message types SHALL return false without responding.

#### Scenario: Handled message returns ok envelope

- **WHEN** a `GET_RECOVERED_VIDEO_CANDIDATES` message is sent from a tab
- **THEN** the response is `{ ok: true, result: { candidates: [...] } }`

#### Scenario: Unsupported message is ignored

- **WHEN** a message has an unknown type
- **THEN** the listener returns false and never calls `sendResponse`

#### Scenario: Background operation error is wrapped

- **WHEN** a handled operation throws
- **THEN** the response is `{ ok: false, error: <message> }`

### Requirement: Action and install behavior

Clicking the extension action SHALL open the options page. On install, the background SHALL read stored settings merged with defaults and write the merged settings back.

#### Scenario: Action click opens options

- **WHEN** the user clicks the extension action
- **THEN** the options page opens

#### Scenario: Install writes merged settings

- **WHEN** the install event fires with partially stored settings
- **THEN** storage is written with defaults merged under the stored values

### Requirement: MAIN-world injection targeting

Bridge installation messages SHALL require the sender tab ID and SHALL target the sender's `documentId` when present, otherwise the sender's `frameId`, otherwise the whole tab. Missing sender tab IDs SHALL fail with a clear installation error.

#### Scenario: Document ID wins over frame ID

- **WHEN** a sender has both `documentId` and `frameId`
- **THEN** the injection target uses `documentIds: [documentId]`

#### Scenario: Missing tab fails

- **WHEN** a bridge install message has no sender tab ID
- **THEN** the operation fails with an error explaining the missing sender tab

### Requirement: Runtime messaging transport

Runtime message sending SHALL prefer `chrome.runtime.sendMessage` and fall back to `browser.runtime.sendMessage`. When neither messaging API is available, it SHALL throw "Extension messaging API is unavailable in this context."

#### Scenario: Browser runtime fallback

- **WHEN** `chrome.runtime.sendMessage` is absent but `browser.runtime.sendMessage` exists
- **THEN** messages are sent through the browser runtime API

#### Scenario: Missing messaging API throws

- **WHEN** neither runtime messaging API exists
- **THEN** sending a message throws the unavailable-context error
