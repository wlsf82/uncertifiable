# Uncertifiable

A satirical, X-style social network that only accepts software testers without CTFL/ISTQB (or similar) certifications. The viewer is "logged in" and scrolls an infinite timeline of up to 1,000 posts.

Live: https://uncertifiable.vercel.app

## Run locally

Everything lives in a single file, `index.html`, with no build step or dependencies (Inter loads from Google Fonts). Open it directly, or serve it:

```bash
python3 -m http.server 8765
```

Then open http://127.0.0.1:8765/.

## Where to change things

All content and logic are in the `<script>` at the bottom of `index.html`:

| What | Where |
| --- | --- |
| Member usernames | `MEMBER` (name patterns), `CERT`, `ROLE`, `FIRST` |
| Rejected applicant usernames | `APPLICANT` |
| Brag posts ("I'm not CTFL/ISTQB certified and I've...") | `OPEN` (openers), `DONE` (achievements), `TAIL` (endings), `TAGS` |
| Jokes | `JOKES` |
| Rejection cards | `CERTS`, `WHY` (reasons), `APPEAL` (applicant quotes) |
| House rules (right column and pinned post) | `RULES` |
| Post mix (50% brag, 25% joke, 25% rejection) | `gen()` |
| Total posts / batch size | `TOTAL` (1000), `STEP` (15) |
| Following tab: default followed accounts | `FOLLOWING` (plus the Bouncer); "Who to follow" accounts are in `WHO` |
| Following tab: post mix and length | `genF()`, `total` in `FEEDS.following` (150) |

Posts are generated from a seeded random generator, so the timeline is the same on every visit. Changing a list changes which posts appear.

Colors live in CSS variables at the top of the `<style>` block (`--bg`, `--ink`, `--pri`, `--pri2`, ...), using `light-dark()` for both themes. The theme toggle sets `data-theme` on `<html>` and remembers the choice in `localStorage`.

Layout breakpoints: three columns above 1280px, icon-only side menu below 1280px, no right column below 1020px, phone layout (top bar, bottom tabs, floating post button) below 700px.
