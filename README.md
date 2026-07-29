# C4SB Static Website Prototype

A dependency-free static HTML/CSS/JavaScript rebuild of the public C4SB website.

## Pages
- `index.html`
- `projects.html`
- `community.html`
- `membership.html`
- `media.html`

## Project maintenance
Project cards are controlled by one file:

`assets/projects.json`

Use `repo` only when a verified GitHub repository exists. If `repo` is omitted, the card displays without a dead link.

## Preview locally
Run a small local server from this directory:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Deployment
This can be hosted on GitHub Pages, Netlify, Cloudflare Pages, an S3-compatible host, or most ordinary web servers.

## Important
Membership prices and official contact links should be confirmed with the Linux Foundation before production publication.

## Visual assets and video
The revised prototype uses selected remote image assets from the current C4SB Wix site so the design remains recognizably C4SB. For production, download approved source images into `assets/images/` rather than hot-linking them.

The Media page includes a responsive 16:9 video area. Replace the poster image with an iframe such as:

```html
<iframe src="https://www.youtube.com/embed/VIDEO_ID" title="C4SB video" allowfullscreen></iframe>
```
