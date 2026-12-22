# page-world-bridges Specification

## Purpose

Defines the MAIN-world page bridges that TTT installs to read in-page blob videos, observe stream URLs, and fetch authenticated X metadata from the page context.

## Requirements

### Requirement: Blob bridge protocol

The blob bridge SHALL exchange same-window `postMessage` requests and responses keyed by a unique request ID, defaulting to a 10-second timeout. The page bridge SHALL fetch the requested blob URL, reply with an array of bytes and MIME type (default `video/mp4`), and map a `TypeError` with message "Failed to fetch" to "This X video appears to be stream-backed (likely MediaSource/HLS), so the browser cannot fetch it directly yet." The client SHALL reject with bridge errors or a timeout error.

#### Scenario: Blob bytes round-trip

- **WHEN** the content client requests a blob URL and the page bridge fetch succeeds
- **THEN** the client resolves with the bytes and blob MIME type

#### Scenario: Fetch failure maps to stream-backed error

- **WHEN** the page bridge fetch throws `TypeError("Failed to fetch")`
- **THEN** the client rejects with the stream-backed video explanation

#### Scenario: Bridge timeout rejects

- **WHEN** no matching response arrives within the timeout
- **THEN** the client rejects with "Timed out while reading X video blob."

### Requirement: Stream discovery observer

The MAIN-world discovery observer SHALL wrap `window.fetch` and `XMLHttpRequest.open` to observe URLs and SHALL scan performance resource entries when asked, keeping only `http`/`https` `video.twimg.com` URLs. It SHALL classify `.mp4`, `.mov`, `.webm`, or `/vid/` URLs as `direct-mp4` and `.m3u8` URLs as `hls-playlist`, reject init fragments and segment artifacts, deduplicate by kind and URL, and return candidates sorted by kind priority, source priority, then URL.

#### Scenario: Fetch, XHR, and performance candidates are collected

- **WHEN** the page uses fetch, XHR, and performance entries for `video.twimg.com` media
- **THEN** the observer collects the corresponding deduplicated candidates with their sources

#### Scenario: Artifacts and foreign hosts are ignored

- **WHEN** observed URLs point to `init.mp4`, `.m4s` segments, or hosts other than `video.twimg.com`
- **THEN** those URLs are not returned as candidates

#### Scenario: Discovery client timeout

- **WHEN** the page discovery runtime is unavailable and no reply arrives within 1.5 seconds
- **THEN** the discovery client rejects with "Timed out while collecting recovered X video candidates."

### Requirement: Stream discovery reporting

The content script SHALL ensure the stream discovery observer is installed in the sender's tab before collecting candidates. When candidates are found, it SHALL report them with the post URL to the background and return the stored count; when none are found it SHALL return a reported count of zero without reporting.

#### Scenario: Candidates are reported and stored

- **WHEN** discovery collects two candidates for a post
- **THEN** the content script sends a report message with those candidates and returns `{ reported: 2 }` from the background result

### Requirement: Authenticated page resolver

The page resolver bridge SHALL read `ct0` and `auth_token` cookies and request the TweetDetail GraphQL endpoint on `location.origin` with the Twitter bearer token, CSRF token, and JSON headers. The client SHALL time out after 5 seconds, and extraction SHALL unwrap tweet results, ignore tombstones, and read card media or legacy extended media.

#### Scenario: Authenticated page fetch returns candidates

- **WHEN** the page resolver fetches a tweet result containing an mp4 variant
- **THEN** the client receives the payload and extraction returns the direct mp4 candidate

#### Scenario: Tombstone yields no candidates

- **WHEN** the page response resolves to a `TweetTombstone`
- **THEN** extraction returns an empty candidate list
