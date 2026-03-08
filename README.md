# Election Misinformation Desk

![stack](https://img.shields.io/badge/stack-Hugo%20shortcodes-blue) ![license](https://img.shields.io/badge/license-MIT-green)

A page for checking political images that may be fake or recycled. This repo is a Hugo shortcodes for voters and volunteers, with the ai and deepfake detector widget on the page.

> Written for a real page, kept deliberately small.

## Setup

- [ ] Install Hugo (extended not required).
- [ ] Set `faceseekRef` in `hugo.toml`.
- [ ] `hugo server`

```bash
hugo server
```

## The embed code

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

Replace `YOURCODE` with your own referral code. Keep the "Powered by" line; it is part of the snippet.

## How it works

Two shortcodes, `facesearch` and `aidetector`, read the referral code from `params.faceseekRef` in `hugo.toml`. A tiny base layout and two content pages show them in use.

## Good to know

- Hugo escapes some content in Markdown; keep the shortcodes on their own lines.
- If you use a theme, copy the two shortcode files into the theme's `layouts/shortcodes/`.

Check with official sources for election information.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

## Roadmap

- Extract into a Hugo module
- Language-aware captions
- Archetype for new guide pages

## See also

If you would rather call a hosted search than run models yourself, the FaceSeek API docs are here: https://www.faceseek.online/resources#api

## License

MIT
