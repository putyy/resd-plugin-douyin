# res-downloader-plugin-douyin

[中文](README.md) | [English](README-EN.md)

A Douyin video and image-post plugin for [res-downloader](https://github.com/putyy/res-downloader).

## Features

- Supports featured and recommended feeds, individual videos, and image posts.
- In Featured, capture starts when you open a post, continues as you scroll between posts, and stops when you close the post.
- Recommended captures the currently playing post as soon as you enter the feed. Scroll to capture the next post. No click is needed, and preloaded posts stay out of the results until they come into view.
- Prefers the quality played on the page and supports both complete videos and merged video/audio downloads.
- Stores image posts as expandable collections, with optional background music.

## Installation

Once published, the plugin can be installed from Plugin Management in `res-downloader`. You can also download the source ZIP for the desired version and import it using the option to install from an archive.

## Settings

- **Capture scope** defaults to **Viewed works**. **All API works** also captures preloaded posts returned by the API.
- **Include image-post audio**: Enabled by default. Adds background music as a separate collection item without affecting video audio tracks.

## Notes

- Complete MP4 files support direct preview. On app versions with split-track preview, video and audio play together once both tracks are available. If the audio fails to load, the video can still play silently. Merging tracks for download requires FFmpeg 6.0 or later.
- Live recording is not supported. Complete any login or verification required by the site in your browser first.
- If a resource is incomplete, let playback continue. If its URL expires or a download fails, reopen the post to capture it again and check that browser and download proxy traffic use the same outbound network route.
- Viewed works filters raw video, audio and image requests from Featured and Recommended. Browsers sometimes send only the Douyin home address as the referrer. If the page script fails to load, even an opened post may be missed. Refresh the page or disable the plugin to restore generic capture.
- If playback starts but the post is missing, open its standalone page. Remove any duplicate entries from earlier versions manually.

## Development and Validation

Run these commands from the host repository root:

```bash
go run main.go plugin lint ./plugins/resd-plugin-douyin
for fixture in ./plugins/resd-plugin-douyin/fixtures/*.json; do
  go run main.go plugin replay ./plugins/resd-plugin-douyin "$fixture" || exit 1
done
node --test plugins/resd-plugin-douyin/tests/*.test.js
go run main.go plugin pack ./plugins/resd-plugin-douyin
```

All files in `fixtures/` contain replayable, sanitized, fictional data. `tests/` adds offline checks for page messages, simulated DOM behavior, separate-track download plans, and the `handled` contract. Replaying a single plugin cannot verify the behavior of the full plugin chain. These checks do not establish that application installation, live capture, previews, or actual downloads have been verified.

## License

[MIT](LICENSE)
