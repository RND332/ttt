# twitter-video-metadata Specification

## Purpose

Defines Twitter/X post URL parsing, authenticated metadata fetching, media variant extraction, and the historical broken-container video policy.

## Requirements

### Requirement: Post reference parsing

The resolver SHALL accept only `x.com`, `twitter.com`, `mobile.twitter.com`, and `www.` variants of the first two, with `/status/<digits>` and optional `/video/<positive-index>` paths. It SHALL return a canonical `https://x.com/<user>/status/<id>` URL preserving the video index when present, and null for other URLs.

#### Scenario: Status URL is canonicalized

- **WHEN** the input is `https://twitter.com/user/status/123?s=20`
- **THEN** parsing yields canonical URL `https://x.com/user/status/123`, tweet ID `123`, and no video index

#### Scenario: Video route index is captured

- **WHEN** the input is `https://mobile.twitter.com/user/status/123/video/2`
- **THEN** parsing yields canonical URL `https://x.com/user/status/123/video/2` and video index 2

#### Scenario: Unsupported host is rejected

- **WHEN** the input is `https://example.com/user/status/123`
- **THEN** parsing returns null

### Requirement: Media variant selection

From Twitter media objects, the resolver SHALL select the media item at the requested 1-based video index, or the first media item whose type is `video` or `animated_gif`. It SHALL choose the highest-bitrate `video/mp4` variant, stripping the URL's `tag` query parameter, as a `tweet-json` direct candidate, and expose an `application/x-mpegURL` variant as a `tweet-json` HLS playlist candidate.

#### Scenario: Highest-bitrate mp4 is selected

- **WHEN** variants include mp4s at 256000 and 832000 bitrate and an HLS playlist
- **THEN** the direct candidate is the 832000-bitrate mp4 with `tag` removed
- **AND** the HLS candidate is present with kind `hls-playlist`

#### Scenario: Non-video media is ignored

- **WHEN** media items contain only a photo
- **THEN** no candidates are extracted

### Requirement: Authenticated resolution and syndication fallback

The resolver SHALL activate a guest token, request TweetDetail GraphQL metadata with the guest token, and recursively locate the requested tweet result, unwrapping `TweetWithVisibilityResults`, retweets, and card media bindings. If guest activation or TweetDetail fails or returns no usable candidates, it SHALL fall back to the tweet-result syndication endpoint and merge candidates. Unsupported post URLs SHALL fail with "Unsupported Twitter/X post URL".

#### Scenario: GraphQL success skips syndication

- **WHEN** guest activation and TweetDetail return video candidates
- **THEN** those candidates are returned without requesting the syndication endpoint

#### Scenario: Activation failure falls back to syndication

- **WHEN** guest token activation fails and the syndication endpoint returns media variants
- **THEN** the resolver returns candidates extracted from syndication

#### Scenario: Unsupported URL fails

- **WHEN** the resolver is called with a non-Twitter URL
- **THEN** it throws "Unsupported Twitter/X post URL"

### Requirement: Broken-container window

A tweet ID whose snowflake timestamp lies strictly between the historical broken-container bounds SHALL trigger broken-container handling. In that window the page metadata resolver SHALL prefer any available HLS playlist rescue over direct candidates and SHALL throw the explicit broken-container error when only direct mp4 candidates exist and no playlist rescue is available.

#### Scenario: Broken-window playlist wins

- **WHEN** a tweet in the broken-container window exposes both a direct mp4 and an HLS playlist
- **THEN** the playlist candidate is ordered first for rescue

#### Scenario: Broken-window direct-only fails

- **WHEN** a tweet in the broken-container window exposes only direct mp4 candidates from all resolver sources
- **THEN** resolution fails with "This X/Twitter video falls in a known broken-container window. A playlist rescue is required because direct MP4 bytes may be broken."
