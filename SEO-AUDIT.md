# SEO + AI-search audit — KickickLineDance

Site: https://fionagan2749.github.io/kickicklinedance/ (GitHub Pages)
Audited: 2026-12-07, from the source files in this repo (no Search Console or Rankscale data yet).

## The one big problem

**Every page is built by JavaScript after it loads.** The raw HTML that Google and AI bots
download contains only ~50–60 characters of real text per page (index, classes, teachers,
history, products, corner). Class locations, times, teachers and prices only appear after
scripts run.

- Google *can* run JavaScript, but slowly and not always — pages may be indexed as near-empty.
- ChatGPT, Perplexity, Claude and most AI crawlers **do not run JavaScript**. To them the site is
  blank, so they can never recommend "KICKICK line dance class in Puchong".

## Fix list (biggest effect, least work first)

| # | Problem | Helps | Work | What to do |
|---|---------|-------|------|------------|
| 1 | No readable text in HTML | Google + AI | medium | Put the class list (area, day/time, teachers) and a short "about" paragraph as plain HTML inside `index.html` and `classes.html`, in both English and 中文. JS can still enhance it. |
| 2 | No structured data (Schema) | Google + AI | quick | Add JSON-LD `DanceSchool` / `LocalBusiness` on the home page (name, area served, WhatsApp, Facebook, YouTube), and `Course`/`Event` entries for each weekly class. |
| 3 | Weak titles and descriptions | Google + AI | quick | Only `index.html` has a meta description. Home title is just "KickickLineDance". Use e.g. "KICKICK Line Dance 猫姐广场舞 · Line dance classes in Puchong, Cheras, Kajang, OUG" and write a unique description for classes, teachers, history, products, corner, register. |
| 4 | No `sitemap.xml`, no canonical tags | Google | quick | Add `sitemap.xml` listing the public pages and a `<link rel="canonical">` on each. Submit the sitemap in Search Console. |
| 5 | No social share preview | Shares (WhatsApp/FB) | quick | Add Open Graph tags (`og:title`, `og:description`, `og:image` = hero-team.jpg) so links shared in WhatsApp groups show a photo and title. |
| 6 | Missing `<h1>` | Google | quick | index, products, music, students, admin have no `<h1>`. Give each public page one clear heading. |
| 7 | Chinese content marked as English | Google + AI | quick | `<html lang="en">` everywhere although half the content is 中文. Use `lang="zh-Hans"` on Chinese text blocks (or `hreflang` versions later). |
| 8 | Heavy images | Speed | medium | Several images are 250–430 KB (`intake-*.jpg`, `classes-*.jpg`, `student-*.jpg`). Compress/resize to ~100 KB or WebP, and add `loading="lazy"` below the fold. |
| 9 | Decorative images with empty `alt` | Accessibility / image search | quick | Fine for decoration, but class posters (`intake-*.jpg`) should get descriptive alt text like "Puchong Putra Prima Thursday 7pm line dance class poster". |

Already fine: viewport tag on all pages; private pages (admin, students, events, music, event)
correctly have `noindex`.

## Next steps (from the guide)

1. **Google Search Console** — add the site, verify it, submit the sitemap, then check which pages are
   indexed and which searches already find you. Needs your Google login.
2. **AI visibility** — optional paid tools (Rankscale, Otterly.AI). Free alternative: ask ChatGPT /
   Perplexity "line dance class in Puchong" before and after the fixes.
3. Re-check in a few weeks; SEO changes take time to show.
