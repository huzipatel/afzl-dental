# AFZL

Marketing site for **AFZL** — a dental atelier styled as a modern fashion brand. Warm bone-and-ink palette with a single terracotta accent, atelier-grade typography (Geist display, Inter Tight body, JetBrains Mono labels), and generative SVG abstracts in place of photography.

Built with [Astro 5](https://astro.build/) and [Tailwind CSS v4](https://tailwindcss.com/). Static output, zero client JS, deploys to Netlify.

## Local dev

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # → ./dist
npm run preview
```

## Deploy (Netlify)

1. Netlify dashboard → **Add new site** → **Import from GitHub** → `huzipatel/afzl-dental`.
2. Netlify auto-detects Astro and reads `netlify.toml`. No manual config.
3. Add custom domain `afzl.dental` under **Domain management**. Switch DNS at Namecheap (custom nameservers to Netlify) or set apex A + `www` CNAME records.
4. Let's Encrypt cert provisions automatically.

Contact form uses Netlify Forms (free up to 100 submissions/month). Form name: `afzl-dental-contact`.

## Content placeholders to replace before launch

- `+44 0000 000 0000` (phone) — appears in `Header.astro`, `Contact.astro`, `Footer.astro`, and the schema.org block in `Base.astro`
- `hello@afzl.dental` (email)
- `"Your clinic address"` and `"Town · Postcode"` in `Contact.astro` and `Footer.astro`
- Real lat/long, street address, postal code in `Base.astro` schema.org payload (for Google rich results)
- Real opening hours if different from Mon–Thu 10:00–20:00, Fri 10:00–18:00, Sat 11:00–16:00
- The "Est. 2026", "4.9 ★", "100% CQC" panel numbers if not accurate

## Performance budget

- HTML payload: ~32 KB compressed
- Zero runtime JS
- Fonts: Geist + Inter Tight + JetBrains Mono via Google Fonts (`display=swap` + preconnect)
- Inlined critical CSS
- Hashed assets cached 1 year via `netlify.toml`
