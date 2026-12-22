# content-send-button Specification

## Purpose

Defines the content script that injects TTT send buttons into X posts with media and the user-visible click behavior.

## Requirements

### Requirement: Media post scanning

On page readiness and after DOM mutations, the content script SHALL scan `article` elements and inject a button into each article with extractable media, marking the article as processed. It SHALL append the button inside the article's `[role='group']` element when present, otherwise into the article, reuse one send handler, and inject no extension script tags.

#### Scenario: Buttons appear for media posts only

- **WHEN** the page contains two articles with media and one without media
- **THEN** two `button.ttt-send-button` elements are injected and the media-less article is untouched

#### Scenario: Processed articles are not duplicated

- **WHEN** DOM mutations trigger rescans after a button was injected
- **THEN** the article is not given another button

#### Scenario: One send handler is shared

- **WHEN** several media posts are scanned in one page
- **THEN** the content script creates one send handler for all their buttons

### Requirement: Button labels and accessibility

The injected button SHALL use class `ttt-send-button`, type `button`, and kind-specific title and visually hidden status text: video uses title "Download the video and send it to Telegram" and text "Download video"; photo uses "Send the image and post link to Telegram" and "Send image"; photo album uses "Send the images and post link to Telegram" and "Send images".

#### Scenario: Video button text

- **WHEN** a video post gets a button
- **THEN** its title is "Download the video and send it to Telegram" and its hidden text is "Download video"

#### Scenario: Album button text

- **WHEN** a photo-album post gets a button
- **THEN** its title is "Send the images and post link to Telegram" and its hidden text is "Send images"

### Requirement: Click progress and success

On click, the button SHALL become disabled, show "Downloading…" for video or "Sending…" for photo payloads, re-extract the article payload (falling back to the initial payload), and send it. On success it SHALL show "Sent" for 1.3 seconds, restore the original hidden text, and re-enable the button.

#### Scenario: Video click re-extracts a late blob source

- **WHEN** a video button was created before the article exposed a blob URL and the user clicks it
- **THEN** the send handler receives the freshly extracted payload containing that blob URL

#### Scenario: Successful send restores the button

- **WHEN** the send handler resolves with an ok response
- **THEN** the status text shows "Sent" and the button is re-enabled after 1.3 seconds with its original label

### Requirement: Click failure feedback

When sending fails or returns a non-ok response, the content script SHALL log the error, show "Failed" for 1.8 seconds, restore the original label, re-enable the button, and display an alert starting with `TTT send failed:` followed by the error message.

#### Scenario: Failure alerts the user

- **WHEN** the send handler rejects or returns `{ ok: false, error: "boom" }`
- **THEN** the status becomes "Failed" and an alert shows `TTT send failed: boom`
- **AND** the button is re-enabled after 1.8 seconds

### Requirement: Debug logging

When `localStorage.ttt-debug` equals `"1"`, creating a button SHALL log `[TTT] classified post` together with the extracted payload through `console.debug`.

#### Scenario: Debug logging is opt-in

- **WHEN** `localStorage.ttt-debug` is set to `"1"` before a media post is scanned
- **THEN** the content script writes the classified post payload with `console.debug`
