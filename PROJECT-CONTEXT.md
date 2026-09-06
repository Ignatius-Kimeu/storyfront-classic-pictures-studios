# Classic Pictures Studios — project briefing

Everything a fresh chat, or a different AI, needs to pick this build up cold. Written
as a briefing document, not a changelog.

---

## 1. The business

| | |
|---|---|
| **Name** | Classic Pictures Studios |
| **Trade** | Wedding, event and commercial photography + videography |
| **Base** | Mombasa, Kenya |
| **Street address** | **None published.** Facebook lists only "Mombasa, Mombasa, Kenya". No shopfront pin anywhere. |
| **Hours** | Facebook says "Always open". Rendered on site as "Open every day — call or message any time". |
| **Phone / WhatsApp** | 0713 200 542 (`+254713200542`) — confirmed by the operator as the number to use for both |
| **Email** | classicpictureskenya@gmail.com |
| **Tagline** | "We keep it original" (from their own Facebook cover art) |
| **Second line used in copy** | "We tell your love story" (their own Facebook intro text) |

### Owner / operator
**Deliberately not named on the site.** The TikTok handle is `directorshinoow254` and the
profile photo shows a man with a gimbal, but Facebook describes the business as "a group
of professional and skilled photographers". The operator chose the team voice ("we", no
individual named) rather than risk asserting a person. If a founder name is later
confirmed, the About page is where it goes.

### Social accounts (all verified live)
| Platform | Handle | Reach |
|---|---|---|
| Instagram | [@classic_pictures254](https://www.instagram.com/classic_pictures254/) | 2,296 followers · 95 posts |
| TikTok | [@directorshinoow254](https://www.tiktok.com/@directorshinoow254) | 12.3K followers · 89.9K likes |
| Facebook | [classicpictureskenya](https://www.facebook.com/classicpictureskenya) | 5.6K followers |
| YouTube | [@classicpicturesstudioskenya](https://youtube.com/@classicpicturesstudioskenya) | — |
| Threads | classic_pictures254 | — |
| Linktree | [linktr.ee/classic_pictures254](https://linktr.ee/classic_pictures254) | joined July 2023 |

---

## 2. Branch, tier, and the one Premium feature

- **Branch A** — no website existed. Re-confirmed during this build: searches for
  "Classic Pictures Studios Mombasa" surface no site and no Google Business listing.
- **Tier: Premium** (full-service).
- **Premium feature chosen: (a), the appointment-request flow.** A six-step booking
  form on `contact.html` that builds one structured message and fires it at WhatsApp
  or email. Chosen over the filterable gallery because the bottleneck for a wedding
  studio is getting the date and venue out of the couple in one go — their current
  funnel is a phone number in a bio. Static, front-end only, no backend.

---

## 3. Brand identity

The logo was supplied (`classic pictures 254 logo.jpg` — a red 3D movie-camera mark
whose body reads as the letters "CP", over a wordmark). Colours were sampled out of
that file at pixel level, not eyeballed.

| Token | Hex | Where it came from |
|---|---|---|
| `--red` | `#D31A1F` | the camera mark's lit face |
| `--ember` | `#EF503E` | the warm glow in the logo's top-right background |
| `--red-deep` | `#8B0F13` | shadowed side of the camera body |
| `--ink` | `#0E121A` | the logo background — a **blue-black, not neutral black** |
| `--ink-2` | `#151B26` | section panels |
| `--panel` | `#1B2230` | cards, controls |
| `--paper` | `#F2EFEA` | body text |
| `--muted` / `--muted-2` | `#95A0B2` / `#6E7A8C` | secondary and tertiary text |

Three palette directions were shown to the operator; they picked **A, "Projection
room"** — the literal logo extraction. The navy undertone in every dark surface is
deliberate and is what keeps the site looking like the same object as the logo.

**Type:** Saira Condensed (500/600/700) for display, nav, labels and buttons — its
squared terminals are the closest Google Fonts match to the logo wordmark. Barlow
(300/400/500) for body.

**Visual motif — the camera gate.** Thin red L-brackets that draw into the corners of
feature images on scroll, 2px corners everywhere, and section dividers built as a run
of sprocket-like ticks instead of a rule.

**Favicon** is the camera mark alone on ink (the wordmark is illegible at 32px),
generated at 32px and 180px.

---

## 4. Pages built

All six are real files at the repo root, sharing `styles.css` and `app.js`.

| File | What's on it |
|---|---|
| `index.html` | Hero, reach strip, three service cards, studio teaser, four films, eight photos, two testimonials, CTA |
| `films.html` | All nine portfolio films, 2-col on mobile |
| `gallery.html` | All 43 photos + fullscreen lightbox |
| `services.html` | Nine service cards, four-step "how it works", pricing stance |
| `about.html` | Studio story, two behind-the-scenes films, three principles, two feature images |
| `contact.html` | Booking flow, contact list, live Google Maps embed, review button |

Every page carries: sticky header that returns on any upward scroll, floating WhatsApp
+ call buttons in brand red (never WhatsApp green), logo splash, scroll-reveal,
footer with no page-to-page nav links.

---

## 5. Content — what's real and where it came from

### Services (all traceable, nothing invented)
Weddings · Nikah & traditional ceremonies · Pre-wedding & couple sessions · Events and
celebrations · Graduations & portraits · Commercial reels & brand content ·
Documentaries · Aerial & drone · Travel & destination.

Sources: the Instagram bio verbatim ("wedding Photo & Videography || Commercial Reels ||
Documentaries || Available for Travel"), plus what is visibly evidenced in the uploaded
media (drone footage in four clips, a baby shower film, graduation portraits).

### Pricing
**None on the site, on purpose.** They have never published a rate card. The services
page quotes their own Linktree wording — "different packages, based on the client's
budget" — and routes to the booking form.

### Testimonials — read this before touching them
Facebook shows **76% recommend from 5 reviews**. That figure is *not* on the site, and
the reason matters: one of the five is filed under "**doesn't recommend**" while the
text reads "**classic pictures is the best ever**" — an obvious mis-tap by the reviewer
in 2019. Publishing 76% would actively hurt them.

The operator chose: real quotes plus a reach strip, no percentage. So the site carries

1. "Nice n high quality pics.. dopest" — **Said Mata**, Facebook recommendation, 14 Aug 2018
2. "Classic pictures is the best ever" — **Munira Athman**, Facebook, 10 Jul 2019 *(the mis-tapped one; the words are used, the rating is not)*

and a four-cell reach strip with animated counters: 12.3K TikTok followers · 89.9K TikTok
likes · 5.6K Facebook followers · 188.8K views on one film. All four are verified from
the supplied screenshots.

**Open action for the studio:** ask Munira Athman to flip her recommendation, and stand
up a Google Business Profile — there isn't one.

### Photo inventory — 43 images
All sourced from the client's own Instagram via SnapInsta. Each is stored twice: a
640px grid thumbnail (~32KB) and an 1800px lightbox file. Slugs are descriptive; each
carries a real caption and detail line in the lightbox.

Coverage breakdown: coastal and Swahili weddings (bisht, khanjar, kanzu, henna, nikah
under floral arches), church and garden weddings, beach and creek couple portraits,
bridal preparation, groom portraits, a graduation, an event host with a mic, detail
shots (shoes and cologne), groomsmen, and one aerial frame of a couple on a lawn.

Hero and OG card both come from `laughing-in-the-green` (source
`SnapInsta.to_759775885_…`, 3072×4096) — a couple laughing in greenery, cropped three
separate ways so faces stay put: `hero-wide.webp` 2400×1500 for desktop,
`hero-tall.webp` 1100×1650 for mobile, and `og-image.jpg` at exactly 1200×630.

### Video inventory — 11 clips
Nine on the films page, two on About as behind-the-scenes. Four arrived named with
their view counts and carry a red badge; the rest carry caption text only.

| File | Badge | What it is |
|---|---|---|
| `film-wedding-day.mp4` | 188.8K views | A coastal wedding day — drone over Mombasa, kanzu groom, nikah procession |
| `film-venue-reveal.mp4` | 57.7K views | Venue reveal: arch, aisle, cake, aerial |
| `film-highlight-cut.mp4` | 27.2K views | B&W-into-colour highlight cut, carries a "now on YouTube" end card |
| `film-baby-shower.mp4` | 11.6K views | Lilly's baby shower, 18.04.2026 |
| `film-the-morning.mp4` | — | Bridal preparation with bridesmaids in red |
| `film-garden-portraits.mp4` | — | Couple portraits under palms, golden hour |
| `film-resort-wedding.mp4` | — | Resort wedding, drone over the pool down to the couple |
| `film-henna-and-gold.mp4` | — | Swahili bride, henna and gold jewellery (source is letterboxed) |
| `film-creekside.mp4` | — | Creek boat afternoon into a night dinner setup |
| `bts-on-the-day.mp4` | *About page* | Photographer working a venue, camera in hand |
| `bts-details-and-drone.mp4` | *About page* | Laying out rings and details, shooting a bride, launching the drone |

---

## 6. Flagged as unconfirmed

Everything below is also flagged in code comments at the point of use.

1. **No street address.** The map embed points at Mombasa the city, not a studio pin.
   First thing to swap if they have premises.
2. **Hours.** "Open every day" is a rendering of Facebook's "Always open", which for a
   mobile photographer probably means "call any time" rather than literal opening hours.
3. **Two other phone numbers exist and are unused.** `0107158423` appears in the
   Instagram bio; `0701354417` surfaced in search results attached to the Facebook page
   but in none of the uploads. Only 0713 200 542 is on the site.
4. **Linktree has a stale TikTok link.** It points at `@classicpictureskenya`; the live
   account is `@directorshinoow254`. Same for the Facebook link's old handle. Good
   pitch material — their own link-in-bio sends people to a dead handle.
5. **No Google Business Profile.** Confirmed absent. The "Leave us a review" button
   therefore deep-links to a Google Maps *search* for the business name rather than a
   Place ID. Once a listing exists, replace that URL in `_pages.py` (`REVIEW`) and
   rebuild.
6. **"Reviews go back to 2018"** — stated on the home and about pages. Verified from
   the dated Facebook recommendations. It is not a claim about a founding year, and no
   founding year appears anywhere on the site.

---

## 7. Technical structure

```
deploy/                     <- this is what's on GitHub Pages
  index.html films.html gallery.html services.html about.html contact.html
  styles.css app.js og-image.jpg
  images/    86 webp + 2 png favicons
  videos/    11 mp4
build/                      <- working copy + the scripts that made it
  _process.py    photo resizing + video compression + manifest
  _assets.py     hero crops, OG card, logo, favicons
  _pages.py      shared head/header/footer/components
  _build.py      page bodies; run this to regenerate all six HTML files
  _qa.py         Playwright pass: 6 pages x 2 widths x 3 scroll positions,
                 plus booking flow, lightbox, sound toggle, mobile nav
  _manifest.json media inventory with real dimensions
  _shots/        QA screenshots
```

**To change copy:** edit `_build.py` (or `_pages.py` for shared chrome), run
`python _build.py`, then copy the HTML into `deploy/` and push. Do not hand-edit the
HTML — it will be overwritten.

### Performance notes
- Photo grid thumbnails average **32KB**; the whole 43-photo gallery grid is 1.4MB and
  lazy-loads. Full-size files load only when a photo is opened.
- Video posters average **14KB**, so the films page paints in about 160KB.
- Every `<video>` is `preload="none"` with a poster and only starts fetching when
  IntersectionObserver brings it on screen. Nothing downloads on page load.
- Videos are H.264 CRF 30, capped at 560px wide, 30fps, faststart. Total 52.7MB across
  eleven clips — that is a consequence of the source clips being 30–106 seconds long,
  not of the encode. Per-clip range is 1.4MB to 7.5MB.
- Only one clip can have sound at a time; turning one on silences whichever was on.

### Accessibility / motion
All animation is gated behind `prefers-reduced-motion`. Lightboxes are `role="dialog"`
with Esc and arrow-key support and focus returned to the opener. Every icon-only
control has an `aria-label`.

---

## 8. Live

- **Site:** https://ignatius-kimeu.github.io/storyfront-classic-pictures-studios/
- **Repo:** https://github.com/Ignatius-Kimeu/storyfront-classic-pictures-studios
- Pages serves `main` / root. `og:url`, `og:image` and `twitter:image` were written
  with the final URL from the start, so no placeholder swap was needed.

---

## 9. Open questions

1. Founder's real name, if the About page should name a person.
2. Is there a physical studio address?
3. Are `0107158423` and `0701354417` live numbers, and should either appear as a
   second line?
4. Turnaround time for delivering galleries and films — nothing published, so nothing
   claimed on the site. Worth adding once known; couples ask.
5. Whether they want a Google Business Profile created as part of the engagement.
