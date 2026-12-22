# video-download Specification

## Purpose

Defines browser-side direct MP4 download validation and HLS playlist resolution used before uploading a video to Telegram.

## Requirements

### Requirement: Direct video fetch

Direct video download SHALL fetch the URL with credentials omitted. A network `TypeError` with message "Failed to fetch" SHALL become "Failed to download the video in the browser. X/Twitter may not have exposed a directly fetchable file for this post." A non-OK response SHALL fail with `Failed to download video file: <status>`.

#### Scenario: Fetch failure is explained

- **WHEN** fetching the direct video URL throws `TypeError("Failed to fetch")`
- **THEN** the download fails with the browser-fetch explanation

#### Scenario: HTTP error includes status

- **WHEN** the direct video returns HTTP 403
- **THEN** the download fails with "Failed to download video file: 403"

### Requirement: Video file validation

The downloader SHALL accept only content types `video/mp4`, `application/octet-stream`, or empty after stripping parameters and lowercasing. It SHALL reject blobs smaller than 16 bytes and accept an MP4 `ftyp` signature located within the first 17 bytes (offsets 0 through 16) when the content type is MP4-like or the URL or preferred filename ends in `.mp4`. Rejections SHALL use "Downloaded video file is not a complete playable MP4."

#### Scenario: Valid MP4 passes

- **WHEN** the response is `video/mp4` and contains an `ftyp` box near the start
- **THEN** the downloaded blob and inferred filename are returned

#### Scenario: HTML error page is rejected

- **WHEN** the response returns HTML content with HTTP 200
- **THEN** validation fails with the incomplete-MP4 error

#### Scenario: Tiny or signature-less MP4 is rejected

- **WHEN** a blob is shorter than 16 bytes or lacks an `ftyp` signature where required
- **THEN** validation fails with the incomplete-MP4 error

#### Scenario: Unsupported webm is rejected

- **WHEN** the response content type is `video/webm`
- **THEN** validation fails with the incomplete-MP4 error

### Requirement: Filename inference

The saved video filename SHALL prefer a non-empty preferred filename, otherwise the URL's decoded last path segment, otherwise `video.mp4`.

#### Scenario: URL path supplies filename

- **WHEN** no preferred filename is given and the URL ends with `/avc1/main.mp4`
- **THEN** the filename is `main.mp4`

### Requirement: HLS playlist resolution

HLS resolution SHALL fetch the playlist with credentials omitted, fail with `Failed to fetch HLS playlist: <status>` on non-OK responses, parse `#EXT-X-STREAM-INF` bandwidth, codecs, resolution, and the next non-comment URI resolved against the playlist URL, and choose the highest-bandwidth `.mp4` variant. It SHALL reject segmented-only master playlists, media playlists, and playlists with no usable variants with "Unsupported HLS playlist: segmented streams require assembly/remux."

#### Scenario: Master playlist direct variant is resolved

- **WHEN** a master playlist lists a 360p mp4 and a 720p mp4 variant
- **THEN** resolution returns the 720p relative URI resolved to an absolute URL
- **AND** downloading that playlist downloads the selected mp4

#### Scenario: Segmented playlist is rejected

- **WHEN** the playlist exposes only `.m3u8` variants or is a media playlist with `#EXTINF`
- **THEN** resolution fails with the unsupported segmented HLS error
