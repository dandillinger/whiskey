# User Stories — whiskey

**Repo key:** whiskey · **Next free ID:** US-019 · **Format:** ~/Projects/projects/standards/STORIES.md · **Finished marathons:** `USER_STORIES_DONE.md`
**Status as of 2026-12-02:** Marathon 4 (discoverability) opened (Dan, 2026-12-02), next US-013. The move out of iCloud (Marathons 1–3, US-001 to US-012) finished 10/21/2026 and is in [`USER_STORIES_DONE.md`](USER_STORIES_DONE.md). The 2026 site build was tracked in maindesk Marathons 31 and 56; discoverability work lives here. Copy and research live in `wawild/writing/`.
- Marathon 4 — Discoverability: search, link previews and AI readers (`epic:willow`): 0/6 done, paused 2026-12-02 (edits local, unbuilt); next a local build; part of the dandillinger.com sites launch (projects Marathon 100)

**Legend:** 📋 Queue · 🚧 In progress · ✅ Done · ❌ Dropped · ⏸ Deferred · ➡️ Moved

**Principles:** the project context, development principles and governance rules once copied into this file are in [`docs/PRINCIPLES.md`](docs/PRINCIPLES.md).

# epic:garnet — Repo homes and git hygiene: moves to `~/Projects`, git and GitHub gates, hooks, frozen copies

## Marathon 1 — Move to ~/Projects ✅ Complete (10/21/2026)

**Archived 2026-11-29 (projects:US-381):** the repo moved from iCloud to `~/Projects/whiskey`; 5 ✅ (US-001 to US-005), closed 2026-10-21. Full text in [`USER_STORIES_DONE.md`](USER_STORIES_DONE.md).

## Marathon 2 — Git / GitHub at the New Home ✅ Complete (10/21/2026)

**Archived 2026-11-29 (projects:US-381):** git checked, this file kept off the site, history and live site verified; 5 ✅ (US-006 to US-010), closed 2026-10-21. Full text in [`USER_STORIES_DONE.md`](USER_STORIES_DONE.md).

## Marathon 3 — Secrets ✅ Complete (10/21/2026)

**Archived 2026-11-29 (projects:US-381):** the public repo proven to hold no secrets; 2 ✅ (US-011 to US-012), closed 2026-10-21. Full text in [`USER_STORIES_DONE.md`](USER_STORIES_DONE.md).

# epic:willow — The dandillinger.com sites: dandillinger.com, blog., apps. and whiskey.: build, discoverability, launch

## Marathon 4 — Discoverability: search, link previews and AI readers 📋 Queue

**Opened 2026-12-02 (Dan):** the fixes listed for this site in the blog plan (`dan-dillinger-blog/docs/toolchain-overview.md`: alt text, sitemap, robots.txt, linked sources, byline and date on bottle pages), written as stories. The site stays a simple Jekyll site on GitHub Pages; no move to Astro. The blog (dan-dillinger-blog) is the model: its US-4, US-5 and US-22 did the same work there. **Checked live 2026-12-02:** `/robots.txt` and `/sitemap.xml` return 404; pages have a title and, where set, a description, but no canonical, Open Graph or structured data; hero and bottle images carry `alt=""` although `hero_alt` exists in the front matter; drafts already get `noindex` (maindesk:US-284). The separate AI discoverability audit the plan mentions was not found. **Runs:** autonomous, except Dan's 🔑 steps and his approval of alt text and source links; nothing is pushed without Dan's go (a push to `main` publishes). Dan writes the prose; sessions never edit it.

**Progress (marathon):** (2026-12-02) Started, then paused by Dan the same day. Edited locally, **not built or checked, not pushed**: `_config.yml` (`url`, `author`, `og_image`, `jekyll-sitemap`), `robots.txt`, `_layouts/default.html` (description fallback, canonical, Open Graph, Twitter tags), `_includes/jsonld.html` (Article, CollectionPage, WebSite), a byline with date on bottle pages (`_layouts/bottle.html`, `assets/style.css`), `date: 2026-09-30` and drafted `description`s on the 2026 pages (Dan approves), 1200×630 preview images with no metadata (`assets/img/2026/*-og.jpg`, `lot-og.jpg`, `assets/img/og.jpg`), `sitemap: false` in `_template/`, README step 4. **Finding (US-015):** the hero photos are decorative backdrops (`aria-hidden`), so their `alt=""` is correct as markup; `hero_alt` is now used for the link preview's `og:image:alt`. **Blocked:** a local Jekyll build needs Ruby 3 (the system Ruby is 2.6; `brew install ruby` stalled behind another `brew` process; Docker isn't running). Next: build with Ruby 3 or Docker and check the output before Dan's go to push; US-017 (sources) not started.

### US-013 — robots.txt and a sitemap
**Status:** 📋 Queue
**Epic:** epic:willow
**Runs:** autonomous
**Depends on:** —

**As** Dan **I want** search engines and AI crawlers told what's here **so that** every bottle page is found

**Acceptance criteria:**
- [ ] A sitemap from `jekyll-sitemap` (allowed on GitHub Pages), listing published pages only: drafts and the `print/` and `qr/` folders left out. **Verify:** a local `jekyll build` shows `sitemap.xml` without drafts
- [ ] `robots.txt` allows all crawlers, naming GPTBot, ClaudeBot and PerplexityBot, and points at the sitemap. **Verify:** `curl https://whiskey.dandillinger.com/robots.txt` after Dan's go to push

### US-014 — Head tags: description, canonical, link previews
**Status:** 📋 Queue
**Epic:** epic:willow
**Runs:** autonomous; Dan approves each description
**Depends on:** —

**As** Dan **I want** each page to say what it is to search engines and to LinkedIn or Facebook when shared **so that** a shared bottle page shows its title, a line and its photo

**Acceptance criteria:**
- [ ] Every published page has a `description` in front matter, drafted for Dan's approval. **Verify:** grep `description:` in each page
- [ ] `_layouts/default.html` adds canonical, Open Graph (`og:title`, `og:description`, `og:url`, `og:type`, `og:image` with width, height and alt) and Twitter card tags, by hand or with `jekyll-seo-tag`; Progress says which and why. **Verify:** the built pages
- [ ] A 1200×630 preview image per page, cropped from its hero (`hero_position`), committed beside the existing sizes; location metadata stripped. **Verify:** `sips` shows 1200×630; `exiftool -gps:all` (or an equivalent check) finds nothing
- [ ] After Dan's go to push: LinkedIn's Post Inspector shows the card for one bottle page. **Verify:** screenshot in Progress

### US-015 — Alt text on every photo
**Status:** 📋 Queue
**Epic:** epic:willow
**Runs:** autonomous; Dan approves the wording
**Depends on:** —

**As** Dan **I want** each photo described **so that** screen readers, search engines and AI readers know what it shows

**Acceptance criteria:**
- [ ] The hero include and the lot page's bottle cards use the page's `hero_alt` instead of `alt=""`, unless a photo is purely decorative and the same thing is said in text beside it; Progress lists each decision. **Verify:** the built pages have no `alt=""` on a content photo
- [ ] Missing `hero_alt` values drafted for Dan's approval. **Verify:** Dan's approval in Progress
- [ ] Words stay in text, never only in an image (the auction card in `print/` aside). **Verify:** Progress

### US-016 — Byline, dates and structured data on bottle pages
**Status:** 📋 Queue
**Epic:** epic:willow
**Runs:** autonomous
**Depends on:** US-014

**As** Dan **I want** each bottle page to say who wrote it and when **so that** readers and AI answers can credit and date it

**Acceptance criteria:**
- [ ] A byline (Dan Dillinger, linking https://dandillinger.com) and a published date on each bottle page (`date` in front matter; an `updated` date when a page changes), styled to fit the year's design. **Verify:** the built pages
- [ ] JSON-LD `Article` on bottle pages (headline, description, author as Person with url, datePublished, dateModified, image) and `CollectionPage` or `WebSite` on the year and home pages. **Verify:** the JSON parses
- [ ] The author link agrees with the blog's (`https://dandillinger.com`), so the sites describe one person. **Verify:** grep

### US-017 — Sources linked for figures and claims
**Status:** 📋 Queue
**Epic:** epic:willow
**Runs:** autonomous research; 🔑 Dan approves every link before it goes in
**Depends on:** —

**As** Dan **I want** each figure, date, award and historical claim linked to where it comes from **so that** readers can check it and AI answers can cite it

**Acceptance criteria:**
- [ ] For each 2026 page, a table in Progress: the claim (e.g. Westland "Founded 2011"; the Puget Lobe "three thousand feet thick"; "seven glacial advances"), a proposed source link, and whether the source confirms it. Research notes and source copies stay in `wawild/writing/` or corpus, per the repo's existing practice. **Verify:** the table covers every number and date on the pages
- [ ] Links are added only where Dan approves, as links on existing words or a short "Sources" list at the foot; Dan's sentences are not reworded. A claim the sources don't confirm is flagged to Dan, not changed. **Verify:** `git diff` shows only links or a Sources list

### US-018 — 🔑 Search Console, and links from the blog
**Status:** 📋 Queue
**Epic:** epic:willow
**Runs:** 🔑 Dan in Search Console; the rest autonomous
**Depends on:** US-013, Dan's go to push

**As** Dan **I want** Google told about the sitemap, and the site linked from my other sites **so that** pages are found quickly and gain links from related pages

**Acceptance criteria:**
- [ ] The session finds out whether `dandillinger.com` is a Domain property in Search Console (covers `whiskey.`) or a URL-prefix one (doesn't), and writes the steps; 🔑 Dan submits `https://whiskey.dandillinger.com/sitemap.xml`. **Verify:** Dan's screenshot showing "Success"
- [ ] Linked from the blog's whiskey intro post (dan-dillinger-blog:US-15) and from dandillinger.com (dan-dillinger-site:US-16). **Verify:** both links resolve

