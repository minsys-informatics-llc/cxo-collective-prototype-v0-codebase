# The CxO Collective — Landing Page

A static HTML landing page for the CxO Collective, an elite private business club for fractional executives.

## Overview

This is a **static HTML project** optimized for deployment on Vercel. It includes:

- **index.html** — fully self-contained landing page (no external dependencies except CDNs)
- **cxo-collective-hero-explainer.mp4** — inline video asset
- **package.json** — minimal Node config for Vercel detection
- **vercel.json** — deployment configuration with caching headers

## File Structure

```
cxo-collective-landing/
├── index.html                              # Main landing page (v3)
├── cxo-collective-hero-explainer.mp4       # Hero section video
├── package.json                            # Vercel project metadata
├── vercel.json                             # Vercel deployment config
├── .gitignore                              # Git ignore rules
└── README.md                               # This file
```

## Design System

- **Colors:** Dark navy (`#0f172a`), Azure blue (`#2563eb`), Gold accents (`#d4b870`)
- **Typography:** Inter (sans-serif), Playfair Display (serif)
- **Fonts:** Loaded from Google Fonts CDN (no local installation needed)
- **Icons:** Lucide React icons from CDN
- **CSS Framework:** Tailwind CSS (via CDN)

## Deployment to Vercel

### Prerequisites

- Vercel account (free tier supported)
- Git repository (or can connect directly)

### Quick Deploy

**Option 1: Git Integration (Recommended)**

1. Push this folder to a GitHub/GitLab/Bitbucket repository
2. Sign in to [vercel.com](https://vercel.com)
3. Click "New Project" → Select your repository
4. Vercel auto-detects `package.json` and deploys
5. Live URL is provided immediately

**Option 2: Vercel CLI**

```bash
npm install -g vercel
cd cxo-collective-landing
vercel
```

**Option 3: Vercel Dashboard Upload**

1. Go to [vercel.com](https://vercel.com/new)
2. Select "Other" (for static site)
3. Drag-and-drop this folder

### Environment & Performance

- **Build time:** ~30 seconds (no build step, static files only)
- **Deployment size:** ~7.5 MB (video file dominates)
- **Cache headers:** Video cached for 24 hours on edge network
- **HTTPS:** Automatic (Vercel provides free SSL)

## Local Testing

Open `index.html` directly in a browser:

```bash
open index.html
# or
firefox index.html
```

No build step or server needed. The page works completely static.

## Video Player

The hero section includes an inline HTML5 video player with custom play/pause UI:

- Click the play button overlay → video expands into full player
- Native browser controls (play, pause, scrub, volume, fullscreen)
- Video source: `cxo-collective-hero-explainer.mp4` (relative path)
- Both files must be in the same directory for the video to load

## Customization

To modify content or styling:

1. Edit `index.html` directly (no build process)
2. Update text, colors, or component HTML as needed
3. Tailwind classes are compiled by CDN (no local CSS build)
4. Changes are live immediately in development

To replace the video:

1. Replace `cxo-collective-hero-explainer.mp4` with your new file
2. Update the filename in the `<source src="">` tag in the HTML (line ~165)

## Support & Troubleshooting

**Video not playing?**
- Ensure the MP4 file is in the same folder as `index.html`
- Check browser console for CORS or file path errors
- Try a different browser to rule out codec issues

**Page looks broken on mobile?**
- Clear browser cache (Cmd+Shift+R / Ctrl+Shift+R)
- Check that Tailwind CSS is loading (no styling = CDN issue)

**Vercel deployment fails?**
- Ensure `package.json` exists (required for Vercel to recognize as Node project)
- Check that all asset paths are relative (no `/` prefix)
- File size limit is 100 MB on Vercel free tier

## License

© 2026 Minsys Ventures LLC. All rights reserved.
