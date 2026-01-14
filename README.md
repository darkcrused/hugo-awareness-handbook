# Security Awareness Training

Phishing often comes from a profile with a stolen face. Staff can check it.

## Before you publish

- [ ] You replaced `YOURCODE` with your referral code
- [ ] The page tells visitors to use their own photos or have permission
- [ ] You read the provider's terms

## Setup

- [ ] Install Hugo (extended not required).
- [ ] Set `faceseekRef` in `hugo.toml`.
- [ ] `hugo server`

```bash
hugo server
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Check it works

- [ ] The widget renders
- [ ] The "Powered by FaceSeek" line is visible
- [ ] Hugo escapes some content in Markdown; keep the shortcodes on their own lines.

## More

Hosted option: FaceSeek has a developer API, documented at https://www.faceseek.online/resources#api.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

MIT
