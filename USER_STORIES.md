# User Stories — whiskey

**Repo key:** whiskey · **Next free ID:** US-019 · **Format:** ~/Projects/projects/standards/STORIES.md · **Finished marathons:** `USER_STORIES_DONE.md`
**Status as of 2026-12-02:** Marathon 4 (discoverability) opened (Dan, 2026-12-02), next US-013. The move out of iCloud (Marathons 1–3, US-001 to US-012) finished 10/21/2026 and is in [`USER_STORIES_DONE.md`](USER_STORIES_DONE.md). The 2026 site build was tracked in maindesk Marathons 31 and 56; discoverability work lives here. Copy and research live in `wawild/writing/`.
- Marathon 4 — Discoverability: search, link previews and AI readers (`epic:willow`): 2/6 done; built and checked locally; descriptions approved 2026-12-03; waiting on Dan's go to push, then US-017; part of the dandillinger.com sites launch (projects Marathon 100)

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

**Progress (marathon):** (2026-12-02) Started, then paused by Dan the same day. Edited locally, **not built or checked, not pushed**: `_config.yml` (`url`, `author`, `og_image`, `jekyll-sitemap`), `robots.txt`, `_layouts/default.html` (description fallback, canonical, Open Graph, Twitter tags), `_includes/jsonld.html` (Article, CollectionPage, WebSite), a byline with date on bottle pages (`_layouts/bottle.html`, `assets/style.css`), `date: 2026-09-30` and drafted `description`s on the 2026 pages (Dan approves), 1200×630 preview images with no metadata (`assets/img/2026/*-og.jpg`, `lot-og.jpg`, `assets/img/og.jpg`), `sitemap: false` in `_template/`, README step 4. **Finding (US-015):** the hero photos are decorative backdrops (`aria-hidden`), so their `alt=""` is correct as markup; `hero_alt` is now used for the link preview's `og:image:alt`. Unblocked the same day: Homebrew Ruby 4.0 installed (Dan's go), Jekyll 3.10 in the scratchpad; built and checked (see each story).

### US-013 — robots.txt and a sitemap
**Status:** 🚧 In progress (built; live check after Dan's go to push)
**Epic:** epic:willow
**Runs:** autonomous
**Depends on:** —

**As** Dan **I want** search engines and AI crawlers told what's here **so that** every bottle page is found

**Acceptance criteria:**
- [x] A sitemap from `jekyll-sitemap` (allowed on GitHub Pages), listing published pages only: drafts and the `print/` and `qr/` folders left out. **Verify:** a local `jekyll build` shows `sitemap.xml` without drafts
- [ ] `robots.txt` allows all crawlers, naming GPTBot, ClaudeBot and PerplexityBot, and points at the sitemap. **Verify:** `curl https://whiskey.dandillinger.com/robots.txt` after Dan's go to push

**Progress:** (2026-12-02) Built locally 2026-12-02 with Jekyll 3.10 (GitHub Pages' version) on Homebrew Ruby 4.0, gems in the session scratchpad; nothing in the repo. `jekyll-sitemap` in `_config.yml` (with `url`); the sitemap lists the five published pages (home, `/2026/`, three bottles); drafts are kept out by `sitemap: false`, now in `_template/` and README step 4; `print/` is excluded from the build and `qr/` images aren't listed. `robots.txt` allows all, names GPTBot, ClaudeBot and PerplexityBot, points at the sitemap.

### US-014 — Head tags: description, canonical, link previews
**Status:** 🚧 In progress (waiting on Dan's go to push; LinkedIn check after)
**Epic:** epic:willow
**Runs:** autonomous; Dan approves each description
**Depends on:** —

**As** Dan **I want** each page to say what it is to search engines and to LinkedIn or Facebook when shared **so that** a shared bottle page shows its title, a line and its photo

**Acceptance criteria:**
- [x] Every published page has a `description` in front matter, drafted for Dan's approval. **Verify:** grep `description:` in each page
- [x] `_layouts/default.html` adds canonical, Open Graph (`og:title`, `og:description`, `og:url`, `og:type`, `og:image` with width, height and alt) and Twitter card tags, by hand or with `jekyll-seo-tag`; Progress says which and why. **Verify:** the built pages
- [x] A 1200×630 preview image per page, cropped from its hero (`hero_position`), committed beside the existing sizes; location metadata stripped. **Verify:** `sips` shows 1200×630; `exiftool -gps:all` (or an equivalent check) finds nothing
- [ ] After Dan's go to push: LinkedIn's Post Inspector shows the card for one bottle page. **Verify:** screenshot in Progress

**Progress:** (2026-12-02) Built locally 2026-12-02 with Jekyll 3.10 (GitHub Pages' version) on Homebrew Ruby 4.0, gems in the session scratchpad; nothing in the repo. Hand-written tags in `_layouts/default.html` (no `jekyll-seo-tag`: fewer moving parts, and the hero-derived preview image needs custom logic): description (the site's when a page has none), canonical, Open Graph (type article on bottle pages, website elsewhere), image 1200×630 with width, height and alt, article times, Twitter card. Preview images made from each hero at its `hero_position` (`assets/img/2026/<slug>-og.jpg`, 163–321 KB), and a three-photo strip for the lot and home pages (`lot-og.jpg`, `assets/img/og.jpg`); saved without metadata (checked: no EXIF). All five built pages checked: canonical, description, preview image present. **Descriptions drafted for Dan's approval** (bottle pages; the lot page kept its own): Westland "…how ice shaped Puget Sound, the Cedar River's clean water, and the way home for salmon"; Dry Fly "…the ecosystems on the drive into town, the Ice Age floods, and the Spokane River"; Woodinville "…the Sammamish valley's ice, river and people, from the willow people to the wineries". LinkedIn Post Inspector after the push.
(2026-12-03) Dan approved the three descriptions as drafted.

### US-015 — Alt text on every photo
**Status:** ✅ Done (2026-12-03; live after Dan's go to push)
**Epic:** epic:willow
**Runs:** autonomous; Dan approves the wording
**Depends on:** —

**As** Dan **I want** each photo described **so that** screen readers, search engines and AI readers know what it shows

**Acceptance criteria:**
- [x] The hero include and the lot page's bottle cards use the page's `hero_alt` instead of `alt=""`, unless a photo is purely decorative and the same thing is said in text beside it; Progress lists each decision. **Verify:** the built pages have no `alt=""` on a content photo
- [x] Missing `hero_alt` values drafted for Dan's approval. **Verify:** Dan's approval in Progress
- [x] Words stay in text, never only in an image (the auction card in `print/` aside). **Verify:** Progress

**Progress:** (2026-12-02) **Decision proposed:** the hero photos are backdrops behind the text (`aria-hidden`), and the sibling thumbnails sit inside links that already name the bottle and place, so `alt=""` is the correct markup for both; describing them would make screen readers repeat or interrupt. Each `hero_alt` (all three exist, Dan's wording) is now used where a description is read: `og:image:alt`, `twitter:image:alt`. No content photo without alt on the built pages. Dan agrees or asks for alt on the thumbnails.
(2026-12-03) Dan agreed ("sounds good; let's capture this approach as policy"): written for every site as projects `standards/WEB-PAGES.md` §1 (projects:US-389).
**Outcome:** (2026-12-03) Photos described where they're read; the rule is now a standard.

### US-016 — Byline, dates and structured data on bottle pages
**Status:** ✅ Done (2026-12-02; live after Dan's go to push)
**Epic:** epic:willow
**Runs:** autonomous
**Depends on:** US-014

**As** Dan **I want** each bottle page to say who wrote it and when **so that** readers and AI answers can credit and date it

**Acceptance criteria:**
- [ ] A byline (Dan Dillinger, linking https://dandillinger.com) and a published date on each bottle page (`date` in front matter; an `updated` date when a page changes), styled to fit the year's design. **Verify:** the built pages
- [ ] JSON-LD `Article` on bottle pages (headline, description, author as Person with url, datePublished, dateModified, image) and `CollectionPage` or `WebSite` on the year and home pages. **Verify:** the JSON parses
- [ ] The author link agrees with the blog's (`https://dandillinger.com`), so the sites describe one person. **Verify:** grep

**Progress:** (2026-12-02) Built locally 2026-12-02 with Jekyll 3.10 (GitHub Pages' version) on Homebrew Ruby 4.0, gems in the session scratchpad; nothing in the repo. Byline under the place line on bottle pages: "By Dan Dillinger · September 30, 2026" (`date: 2026-09-30`, the day the pages went live per git: "published" commits 2026-09-30; an `updated` date shows when set), linking dandillinger.com; small and muted (`assets/style.css`). `_includes/jsonld.html`: `Article` on bottle pages (headline, description, image, dates, author and publisher Dan Dillinger → https://dandillinger.com, part of the lot, about the bottle), `CollectionPage` on `/2026/` listing the bottles, `WebSite` on the home page; all parse. The author name and URL match the blog's.
**Outcome:** (2026-12-02) Bottle pages carry a byline, dates and structured data.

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

