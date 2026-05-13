# Beefaroni Body Wash

A parody product launch site for **Chef Boyardee® Beefaroni Body Wash** — the hearty, tomato-forward body wash that does not exist and that you should under no circumstances consume.

Built as a single-file static site. No build step, no dependencies, deploy-anywhere.

## Stack

- Single `index.html` — all CSS and JS inline
- Google Fonts: Alfa Slab One, Fraunces, Inter Tight
- Optimized JPG/PNG image assets in `/images`
- ~5MB total page weight including all imagery

## Deploy

### Vercel
```
vercel
```
Or drag the folder into the Vercel dashboard. `vercel.json` is included.

### Cloudflare Pages
Connect the repo, set build command to none, output directory to `/`.

### GitHub Pages
Push to `main`, enable Pages in settings, source = root.

## Local preview

Open `index.html` directly in a browser, or:
```
python3 -m http.server 8000
```

## Image map

All campaign images live in `/images` with descriptive filenames:

| File | Use |
|---|---|
| `hero-bottle.jpg` | Hero product shot |
| `billboard-highway.jpg` | "Wake Up. Smell the Pasta." billboard |
| `fleet-cybertruck.jpg` | Wrapped Cybertruck promotional fleet |
| `partner-nascar-pit.jpg` | NASCAR pit lane sponsorship |
| `partner-bikini-fitness.jpg` | Bikini Fitness Championship sponsorship |
| `driver-cinematic.jpg` | "Wash Away the Grime" race driver |
| `lifestyle-couple-robes.jpg` | Couple-in-robes moment |
| `showcase-artisanal.jpg` | Artisanal Bath Collection lifestyle |
| `social-tile-*.jpg` | TikTok/social grid (4 tiles) |
| `logo-beefaroni-wash.png` | Product logo (also used as favicon) |
| `product-lather-you-love.jpg` | Unused — extra product shot |
| `product-savory-bath.jpg` | Unused — clawfoot tub lifestyle |
| `lifestyle-group-bathroom.jpg` | Unused — group with giant bottle |

The three "unused" images are included in the repo for easy swapping if you want to rotate hero shots later.

## Disclaimer

This is a creative parody. Chef Boyardee® is a real registered trademark of Conagra Brands, Inc. Beefaroni Body Wash is not a real product, and the site is not affiliated with, endorsed by, or connected to Conagra, NASCAR®, Tesla, or any other entity referenced. All product imagery is AI-generated.

---

KLINEKRAFT
