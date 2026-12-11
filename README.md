# TùmLum Bookmarklet & URL Shortcut

One-click browser bookmarklet and URL bar shortcut for **[TùmLum](https://tumlum.net)** — save public videos as MP4 (up to 1080p HD) or MP3 (64–320 kbps) across 10 social platforms without installing a browser extension or creating an account.

## Quick Install (Bookmarklet)

1. Create a new bookmark in Chrome, Safari, Edge, or Firefox.
2. Paste the contents of [`bookmarklet.js`](./bookmarklet.js) (or the one-liner below) as the bookmark **URL**:

```js
javascript:void(location.href='https://tumlum.net/'+encodeURI(location.href))
```

3. Open any supported public video post and click the bookmarklet to jump straight to its MP4/MP3 download options.

## URL Bar & Mobile Shortcuts

- **Address-bar prefix:** Type `tumlum.net/` directly in front of any supported video URL in your browser bar.
- **Douyin share text:** Paste the full messy Chinese copy-share text straight from the Douyin app — TùmLum extracts the link and pulls a 1080p watermark-free MP4 automatically.
- **Android PWA Share Target:** Add `https://tumlum.net` to your home screen to share videos directly from social apps into TùmLum.

## Supported Platforms (10)

| Platform | Formats | Highlights |
| :--- | :--- | :--- |
| **Facebook** | MP4 (up to 1080p HD) · MP3 | Server-side lossless FFmpeg `-c copy` DASH merge |
| **TikTok** | MP4 · MP3 | Watermark-free direct MP4 |
| **Douyin** | MP4 (up to 1080p HD) · MP3 | Watermark-free + auto share-text parsing |
| **Instagram** | MP4 · MP3 | Posts, Reels & TV |
| **X (Twitter)** | MP4 · MP3 | Videos & animated GIFs |
| **Threads** | MP4 · MP3 | `threads.com` & `threads.net` posts |
| **Bluesky** | MP4 · MP3 | Original uploaded MP4 blob |
| **Twitch Clips** | MP4 (up to 1080p60) · MP3 | `clips.twitch.tv` & `/clip/` URLs |
| **Pinterest** | MP4 · MP3 | Video pins & `pin.it` short links |
| **Weibo** | MP4 · MP3 | Single video posts (`weibo.com`, `m.weibo.cn`) |

## Useful Links

- **Live platform status & technical matrix:** https://tumlum.net/supported-platforms
- **Machine-readable summary for AI agents:** https://tumlum.net/llms.txt
- **Video codec reference (H.264 vs HEVC vs VP9 & MP3):** https://tumlum.net/guides/social-video-codecs-h264-hevc-vp9-mp3
- **Sister tool — daSEO (1-click Chrome SEO & GEO extension):** https://seo.tumlum.net/
