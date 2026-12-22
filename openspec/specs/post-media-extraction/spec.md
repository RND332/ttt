# post-media-extraction Specification

## Purpose

Defines how TTT classifies an X/Twitter article in the page DOM and extracts a photo, photo album, or video payload with its canonical post URL.

## Requirements

### Requirement: Article classification

Extraction SHALL return null when an article has no post URL or no direct media. When direct video media is present, extraction SHALL return a video payload even if the article also contains photos; otherwise one unique photo URL SHALL return a photo payload and multiple unique photo URLs SHALL return a photo-album payload.

#### Scenario: Media-less post is skipped

- **WHEN** an article has a status link but no photo or video media
- **THEN** extraction returns null

#### Scenario: Video takes precedence over photos

- **WHEN** an article contains both a video container and photo images
- **THEN** extraction returns a video payload

#### Scenario: Multiple photos form an album

- **WHEN** an article contains two distinct direct photo URLs
- **THEN** extraction returns a photo-album payload containing both URLs

### Requirement: Post URL selection

Extraction SHALL choose a post link outside nested quotes and resolve relative hrefs against `https://x.com`. It SHALL prefer a link matching a `/status/<id>/video/<n>` media route over a plain `/status/<id>` link.

#### Scenario: Relative status link

- **WHEN** the only post link is `/user/status/123`
- **THEN** the extracted post URL is `https://x.com/user/status/123`

#### Scenario: Media route is preferred

- **WHEN** an article exposes both `/user/status/123` and `/user/status/123/video/2` links
- **THEN** the extracted post URL uses the `/video/2` media route

### Requirement: Quoted media exclusion

Extraction SHALL ignore photo nodes, video containers, media links, and post links that sit inside a nested `article` or `blockquote` within the outer article.

#### Scenario: Quoted tweet media is ignored

- **WHEN** the main post has one photo and a quoted tweet inside the same article has another photo
- **THEN** extraction returns a photo payload for only the main post photo

#### Scenario: Quoted video candidates are ignored

- **WHEN** the main post is a video and a nested quote contains its own mp4 candidates
- **THEN** only the main post video candidates are considered

### Requirement: Optional video sources

A video payload SHALL include an optional direct video URL, playlist URL, and blob URL when the article exposes them. Direct candidates SHALL exclude images, streaming playlists, init fragments, segment artifacts (`.m4s`, `.ts`, `.aac`), and non-HTTP URLs; blob URLs SHALL be preserved separately.

#### Scenario: Direct mp4 beats playlist

- **WHEN** an article exposes both an mp4 source and an m3u8 source
- **THEN** `videoUrl` is the mp4 URL and `playlistUrl` may be absent

#### Scenario: Playlist-only media is preserved

- **WHEN** an article exposes only an m3u8 playlist
- **THEN** `playlistUrl` contains the playlist and `videoUrl` is absent

#### Scenario: Blob source is preserved

- **WHEN** an article exposes a `blob:` video source
- **THEN** `blobUrl` contains that blob URL

#### Scenario: Segment artifacts are rejected

- **WHEN** an article exposes `init.mp4` or `segment-1.m4s` URLs
- **THEN** those URLs are not chosen as the direct video URL
