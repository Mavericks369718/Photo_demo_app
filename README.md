# FrameIt — Static Website

A fully static export of the FrameIt photographer-booking app.
No build step required — deploy the folder as-is.

## Pages

- [`/`](/) — FrameIt — Sign in
- [`/verify/`](/verify/) — Verify code — FrameIt
- [`/onboarding/`](/onboarding/) — Welcome — FrameIt
- [`/home/`](/home/) — Home — FrameIt
- [`/photographers/`](/photographers/) — Discover — FrameIt
- [`/photographer/`](/photographer/) — Photographer — FrameIt
- [`/booking/`](/booking/) — Pick a date — FrameIt
- [`/payment/`](/payment/) — Payment — FrameIt
- [`/confirmation/`](/confirmation/) — Booking confirmed — FrameIt
- [`/trips/`](/trips/) — Your trips — FrameIt
- [`/account/`](/account/) — Account — FrameIt

## Deploy

### Vercel
1. Drag-and-drop this folder at https://vercel.com/new
2. Or run `vercel deploy --prod` inside the folder.
`vercel.json` already configures clean URLs and asset caching.

### Netlify
1. Drag-and-drop the folder at https://app.netlify.com/drop
2. Or run `netlify deploy --prod --dir=.`
`netlify.toml` and `_redirects` are already wired up.

### Any static host (GitHub Pages, Cloudflare Pages, S3, etc.)
Upload the folder. `index.html` is the entry point. All assets live under `/assets/`.

## Structure

```
.
├── index.html              # Sign-in screen (entry)
├── verify/index.html
├── onboarding/index.html
├── home/index.html
├── photographers/index.html
├── photographer/index.html
├── booking/index.html
├── payment/index.html
├── confirmation/index.html
├── trips/index.html
├── account/index.html
└── assets/
    └── styles.css          # Shared stylesheet
```

A small floating "Prev / Next" nav is included on every page so reviewers can
walk the full demo flow without typing URLs.
