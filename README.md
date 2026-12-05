# BazeCamp.lk — website

A fast, static homepage for GitHub Pages. All page copy comes from the "BazeCamp.lk — Homepage Copy & SEO" document (25 Nov 2026).

Page order: Hero → Problem → How it works (Build / Compete / Get hired + the 5-level ladder on the mountain) → Why BazeCamp (comparison + 3 cards) → For companies → Hackathons (only shows once you add events or photos) → FAQ → Final call-to-action → Footer.

SEO built in: title tag, meta description, canonical URL (https://bazecamp.lk/), Open Graph title/description, one H1, and `Organization`, `Course` and `FAQPage` schema. FAQ answers that still contain a [bracket] are left out of the FAQ schema until you fill them in.

---

## 1. Put the site online (one time)

1. Create a new **public** repository on GitHub, e.g. `bazecamp-site`.
2. **Add file → Upload files** and drag in everything from this folder (including `.pages.yml` and `.nojekyll`). Commit.
3. **Settings → Pages** → Source: **Deploy from a branch**, Branch: `main`, folder `/ (root)`. Save.
4. Custom domain: **Settings → Pages → Custom domain** → `bazecamp.lk`, then point your DNS to GitHub Pages as GitHub explains on that screen.

## 2. The admin panel — Pages CMS

1. Go to **https://app.pagescms.org**, sign in with GitHub, install the Pages CMS GitHub App for this repository only.
2. Sections in the sidebar:
   - **Site settings, links & contact** — fill this in first:
     - "Start Level 1" sign-up link, "Become a hiring partner" link, "Sponsor a hackathon" link, Leaderboard link
     - Next hackathon date, number of hiring partners, number of builders on the ladder
     - Contact email, WhatsApp number, Colombo address, LinkedIn / Facebook / Instagram / TikTok
   - **FAQ** — edit questions and answers.
   - **Events** — add hackathons (title, date & time, format, location, description, registration link, cover photo).
   - **Photos & videos** — upload event photos, short MP4s or YouTube links.
3. Click **Save**. The live site updates in about a minute.

## 3. What shows only when you fill it in

| Item | Appears when |
|---|---|
| Hero trust line "Next hackathon: … · … hiring partners · … builders on the ladder" | Date **and** both numbers are filled |
| Final CTA urgency line "Next hackathon opens … — reach Level 2 to compete." | Next hackathon date is filled |
| "Start Level 1" buttons go to your sign-up | Sign-up link is filled (otherwise they scroll to How it works) |
| "Become a hiring partner" / "Sponsor a hackathon" | Their links are filled, or a contact email is set (opens an email) |
| Footer contact, social links, Leaderboard link | Each one is filled |
| Footer "Get hackathon dates first" box | Contact email is filled (Join opens an email to you with their address; no mailing-list service is used) |
| Hackathons section and its menu link | At least one event or photo/video is added |

## 4. Still to do from the copy document

- FAQ: replace the two [bracket] answers (pricing in LKR; online vs Colombo format).
- Add a real event photo with the alt text "Sri Lankan students building an AI project at a BazeCamp hackathon" (for example as an event cover).
- Level names and contents are suggestions; swap in your actual curriculum (edit the "Level ladder" in `index.html`, search for `Spark`).
- Sub-pages /students, /companies, /hackathons, /faq are not built yet; the menu links scroll to the matching sections.
- Register a Google Business Profile with the Colombo address; check keyword volumes in Google Keyword Planner (location: Sri Lanka); check the @bazecamp / @bazecamplk handles before adding social links.
- Keep photos small (under ~300 KB each) so the page stays under 2.5 s on mobile data.
