# telegram-delivery Specification

## Purpose

Defines how the background service worker validates send requests and delivers extracted images and videos to a Telegram channel through the Bot API.

## Requirements

### Requirement: Send preconditions

A Telegram send SHALL require a stored bot token and channel ID, failing with "Configure your Telegram bot token and channel ID in extension options." when either is missing. It SHALL require `postUrl`, reject unsupported payload kinds, and require photo media URLs and a non-empty album URL list with clear errors.

#### Scenario: Missing bot settings are rejected

- **WHEN** a send request arrives with an empty bot token or channel ID
- **THEN** the response is `{ ok: false, error: "Configure your Telegram bot token and channel ID in extension options." }`

#### Scenario: Missing post URL is rejected

- **WHEN** a payload has no `postUrl`
- **THEN** the send fails with "Missing post URL."

#### Scenario: Empty album is rejected

- **WHEN** a photo-album payload has an empty `mediaUrls` array
- **THEN** the send fails with "Missing image URLs."

### Requirement: Caption formatting

Captions SHALL escape `&`, `<`, `>`, `"`, and `'` HTML entities in the post URL. When the caption prefix setting is enabled, the caption SHALL start with `New post` followed by a newline; otherwise it SHALL contain only the escaped post URL. Photo and album captions SHALL use HTML parse mode.

#### Scenario: Prefix enabled escapes the URL

- **WHEN** the prefix setting is enabled and the post URL contains `&`
- **THEN** the caption is `New post\n` followed by the URL with `&amp;`

#### Scenario: Prefix disabled keeps only the link

- **WHEN** the prefix setting is disabled
- **THEN** the caption contains only the escaped post URL

### Requirement: Photo delivery

A photo send SHALL POST JSON to `https://api.telegram.org/bot<token>/sendPhoto` with `chat_id`, `photo` equal to media URL, HTML caption, and `parse_mode: "HTML"`, and SHALL return Telegram's `result`. A non-OK HTTP response or `ok: false` body SHALL fail with the API description or `Telegram API error: <status>`.

#### Scenario: Photo is sent and result returned

- **WHEN** a valid photo payload is sent
- **THEN** Telegram's `sendPhoto` receives the configured chat, image URL, and caption
- **AND** the response result is returned to the caller

#### Scenario: Telegram API error is surfaced

- **WHEN** Telegram responds with `{ ok: false, description: "Bad Request" }`
- **THEN** the send fails with "Bad Request"

### Requirement: Photo album delivery

A photo album SHALL be split into groups of at most 10 photos and sent sequentially to `sendMediaGroup`. The caption and HTML parse mode SHALL apply only to the first photo of the first group; the response SHALL be an array of Telegram results in request order.

#### Scenario: Album larger than ten is chunked

- **WHEN** a photo-album payload contains 11 URLs
- **THEN** two `sendMediaGroup` requests are made, the first with 10 photos and the second with 1
- **AND** only the first photo of the first request carries the caption

### Requirement: Video upload

A video send SHALL upload multipart form data to `sendVideo` with `chat_id`, caption, and a `video` file. When payload bytes are already transferred it SHALL reconstruct a Blob using the payload MIME type (default `video/mp4`) and filename (default `video.mp4`) without fetching remote URLs; otherwise it SHALL download the resolved video first.

#### Scenario: Transferred bytes are uploaded without refetching

- **WHEN** a video payload carries `videoBlobBytes`
- **THEN** the bytes are attached as the `video` file and no remote video fetch is made
- **AND** the Telegram response result is returned

#### Scenario: Video upload error propagates

- **WHEN** the resolved video download succeeds but `sendVideo` rejects with a Telegram error
- **THEN** the send returns that Telegram API error
