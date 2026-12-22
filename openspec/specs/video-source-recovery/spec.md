# video-source-recovery Specification

## Purpose

Defines how TTT finds a trustworthy video download source for an X video post using page blob bytes, page-authenticated metadata, stored network observations, and Twitter metadata, before uploading to Telegram.

## Requirements

### Requirement: Content video resolution order

For a video payload, the content script SHALL use an existing direct video URL or playlist URL immediately. When those are absent and a blob URL exists, it SHALL materialize the blob bytes through the MAIN-world bridge. When no direct or playlist URL can be resolved, it SHALL combine stored per-post candidates with page-authenticated candidates and choose the best one before messaging the background.

#### Scenario: Blob-backed video is materialized

- **WHEN** a video payload has only a blob URL and the page bridge returns bytes
- **THEN** the content script sends a video payload with those bytes and no remote video URL

#### Scenario: Stream-backed blob falls back to candidates

- **WHEN** reading the blob fails as stream-backed or times out
- **THEN** the content script retries with recovered candidates for that post

#### Scenario: Extracted playlist is forwarded unchanged

- **WHEN** extraction already produced a playlist URL
- **THEN** the content script forwards the video payload without forcing blob recovery or candidate resolution

### Requirement: Candidate sources

Video candidates SHALL be merged from the payload's direct and playlist URLs, candidates stored for the sender tab and post, candidates resolved through the page-authenticated Twitter resolver, and background Twitter metadata resolution and stream discovery observations. Duplicate `kind` and URL pairs SHALL be removed while preserving order.

#### Scenario: Page-auth candidate wins over heuristic

- **WHEN** a page-authenticated `tweet-json` direct candidate and a stored heuristic direct candidate both exist
- **THEN** the page-authenticated candidate is preferred for sending

#### Scenario: Stored candidates persist per post

- **WHEN** recovered candidates are reported for a tab and post
- **THEN** later requests for that tab and normalized post URL return them
- **AND** candidates stored for another tab are never returned

### Requirement: Stored candidate normalization and merging

The candidate store SHALL key records by tab ID and a normalized post URL that strips query and hash and canonicalizes `/status/<id>/video/<n>` media routes to `https://x.com/<user>/status/<id>/video/<n>`. Reporting a candidate list SHALL merge and dedupe it with previously stored candidates for the same post.

#### Scenario: Same post with query noise matches

- **WHEN** candidates are stored for `https://x.com/user/status/123?s=20`
- **THEN** a lookup for `https://twitter.com/user/status/123` returns those candidates

#### Scenario: Video media index is preserved

- **WHEN** candidates are stored for `/user/status/123/video/2`
- **THEN** the normalized key keeps `/video/2`

### Requirement: Candidate ranking

Ranking SHALL prefer `direct-mp4` candidates over `hls-playlist` candidates. Among direct candidates it SHALL prefer source priority `tweet-json`, `page-fetch`, `page-xhr`, `performance`, `webRequest`, then higher bitrate, then stable URL ordering. Candidates whose URLs fail host, protocol, or artifact validation SHALL be ignored.

#### Scenario: Direct mp4 beats HLS and segment artifacts

- **WHEN** candidates include an HLS playlist and a valid direct mp4 URL
- **THEN** the direct mp4 candidate is chosen

#### Scenario: Tweet metadata beats heuristic source

- **WHEN** a `tweet-json` direct candidate and a higher-bitrate heuristic direct candidate exist
- **THEN** the `tweet-json` candidate is chosen

#### Scenario: Segment artifacts are excluded from ranking

- **WHEN** the only direct candidates are init fragments or `.m4s` segments
- **THEN** no direct candidate is selected

### Requirement: Direct download rescue with playlist

When sending a video, TTT SHALL attempt the selected direct mp4 first. If that download fails to fetch, returns invalid video bytes, or fails with HTTP 403, 404, or 410, and a playlist URL is available, TTT SHALL retry through the playlist before failing. Other download failures SHALL not be rescued by the playlist.

#### Scenario: Direct URL fetch failure falls back to playlist

- **WHEN** the direct mp4 request throws `Failed to fetch` and a playlist URL exists
- **THEN** TTT downloads the playlist's direct variant and uploads it

#### Scenario: Direct URL 404 falls back to playlist

- **WHEN** the direct mp4 request returns HTTP 404 and a playlist URL exists
- **THEN** TTT retries through the playlist

### Requirement: Ambiguity and broken-window failure

When no trustworthy downloadable video can be found, TTT SHALL fail with "Could not find a trustworthy downloadable video URL for this post. To avoid sending the wrong video, TTT stopped instead." In the known broken-container tweet window, direct-only candidates without a playlist SHALL fail with the explicit broken-container playlist-rescue error instead of uploading possibly broken bytes.

#### Scenario: No candidates fails clearly

- **WHEN** a video post exposes no usable direct mp4 or playlist candidate
- **THEN** the send fails with the trustworthy-video error

#### Scenario: Broken-window direct-only video is rejected

- **WHEN** the tweet falls in the broken-container window and only direct mp4 candidates exist
- **THEN** the send fails with the broken-container playlist-rescue error
