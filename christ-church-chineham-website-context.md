# Christ Church Chineham — Website Rebuild: Project Context

> **Purpose:** Initial context for Claude Code (or any AI assistant) to understand the full project scope, decisions made, outstanding items, and technical constraints before beginning any implementation work.

---

## 1. Project Overview

Rebuild the web presence of **Christ Church Chineham** (a Church of England church in Chineham, Basingstoke, UK) by consolidating two existing sites into a single, modern, well-structured website.

**Core objectives:**
- Modern, welcoming design that reflects the community
- Church secretary can manage all content **exclusively through ChurchSuite** — no duplicate data entry, no developer involvement for day-to-day updates
- Full ChurchSuite integration: events, registrations, small groups, room booking, newcomer forms — all live and auto-synced
- Single canonical web presence replacing two fragmented sites

---

## 2. Current State: Two Sites to Replace

### Site A — `christchurchchineham.org.uk` (Drupal, old)
- **Status:** Outdated platform, hard to maintain, not mobile-optimised
- **Content:** Significantly richer — this is the content source to migrate from
  - Community programme pages: The Well, Repair Café, EcoChurch, Sparklers
  - Media library (sermons, resources)
  - Room hiring information
  - Jobs section
  - General church info, contact, service times

### Site B — `chineham.church` (Nucleus, newer)
- **Status:** Visually cleaner, mobile-friendly, but content-thin
- **Content:** Basic church info, some ChurchSuite events via embed
- **Platform limitations (why Nucleus was ruled out):**
  - No structured content types for community programmes
  - No built-in room booking
  - No API access or developer-level integration
  - Limited layout flexibility — essentially one site format
  - US-centric company (North American focus, Planning Center–oriented)
  - Expensive: ~$99/month (~£78/month, ~£936/year) — more than WordPress alternatives
  - No ChurchSuite native integration (only iFrame embed at best)

---

## 3. Platform Decision

### ✅ Selected Platform: WordPress (self-hosted, WordPress.org)

**Why WordPress wins for this use case:**
- **Native ChurchSuite plugin** (`Blocks4CS`) — provides deeply integrated, native-looking blocks for events, groups, forms, room availability
- Full CMS depth needed for community programme pages (custom post types, flexible layouts)
- Non-technical content editing via Gutenberg or a page builder
- Widest theme and plugin ecosystem
- UK Anglican church sector standard
- Full control over hosting, backups, staging

**Other platforms evaluated:**

| Platform | Verdict | Reason ruled out |
|---|---|---|
| Nucleus | ❌ Ruled out | US-centric, no ChurchSuite integration, expensive, limited flexibility |
| Squarespace | ⚠️ Considered | iFrame embeds only (no native plugin), less CMS depth, but used by some UK churches |
| Webflow | ❌ Ruled out | Poor non-technical editing experience, overkill for church use case |
| JAMstack | ❌ Ruled out | Too technical for the church secretary content workflow |
| Church Pages (UK) | ⚠️ Noted | UK-focused, documented ChurchSuite support, but too limited for content richness needed |
| The Church Co | ⚠️ Noted | US-centric, ChurchSuite listed partner, done-for-you builds |

---

## 4. Hosting Options Evaluated

**Key constraint:** Must support plugin installation (rules out free WordPress.com tiers).

The `Blocks4CS` ChurchSuite plugin is in the WordPress.com plugin directory, so it works on **both** WordPress.com paid plans and any self-hosted WordPress.org install.

### Recommended Options

**SiteGround GrowBig (self-hosted)**
- ~£10–£13/month at renewal (watch intro vs. renewal pricing gap)
- ~£120–£156/year
- UK data centre, staging environment, daily backups, managed updates, WP-CLI, SSH
- Full plugin access ✅
- Tip: Sign up for 2–3 years at intro rate to lock in savings

**365i (UK-specialist)**
- ~£6–£13/month (ex. VAT), honest flat pricing (no intro/renewal gap)
- ~£72–£156/year
- UK-only servers, free SSL, daily backups, auto-updates
- Full plugin access ✅

**Hostinger Managed WP (budget)**
- ~£5–£7/month, stable renewal rates
- ~£60–£84/year
- Full plugin access ✅

**WordPress.com Business (fully managed, hands-off)**
- ~£25/month (~£300/year)
- No server management, plugin support included
- Higher cost but zero hosting admin overhead

**Kinsta Starter**
- ~£28/month (~£336/year)
- Premium managed WordPress, overkill for this use case

### Summary Table

| Option | Monthly | Annual | Notes |
|---|---|---|---|
| Hostinger Managed WP | £5–£7 | £60–£84 | Cheapest credible option |
| 365i UK Managed WP | £6–£13 | £72–£156 | UK-only, honest pricing, recommended |
| SiteGround GrowBig | £10–£13 (renewal) | £120–£156 | Best support, watch intro pricing |
| WordPress.com Business | ~£25 | ~£300 | Fully hands-off, pricier |
| Kinsta Starter | ~£28 | ~£336 | Overkill for this use case |

---

## 5. ChurchSuite Integration

ChurchSuite is the church's existing management system, **already in active use** for events and calendar management. It is the **single source of truth** for church data.

### What ChurchSuite exposes for website integration

| Feature | Integration method | Auto-syncs? |
|---|---|---|
| Events calendar | Native WP plugin block / iFrame embed / JSON feed | ✅ Yes |
| Event registrations | Plugin block / iFrame | ✅ Yes — feeds back into ChurchSuite |
| Small groups listing | Plugin block / iFrame | ✅ Yes |
| Room availability / booking | Plugin block / iFrame | ✅ Yes — feeds back into ChurchSuite |
| Newcomer / connect card forms | Plugin block / iFrame | ✅ Yes — feeds back into ChurchSuite |
| Giving links | Direct link / embed | ✅ Yes |

### Integration methods (platform-agnostic → deepest)
1. **iFrame embeds** — works on any platform, looks embedded but not native
2. **JSON feeds** — pulls structured data, allows custom rendering
3. **Full API** — deepest integration, native-styled components
4. **`Blocks4CS` WordPress plugin** — native Gutenberg blocks, best visual and UX integration

**Critical requirement:** The church secretary manages everything in ChurchSuite. The website must reflect ChurchSuite data automatically — **no manual website updates for events, groups, or forms.**

---

## 6. Content Inventory (from old Drupal site — to migrate)

- **Community programme pages:** The Well, Repair Café, EcoChurch, Sparklers (each needs a dedicated page with programme details)
- **Media library:** Sermon archive, audio/video resources
- **Room hiring:** Availability, pricing, booking request form
- **Jobs section:** Current vacancies
- **Standard church pages:** About, Services/Worship, Contact, Find Us, Leadership team
- **Events:** Will be driven by ChurchSuite post-migration (no manual migration needed)

---

## 7. Domain Strategy

- **`chineham.church`** — recommended as the primary/canonical domain (cleaner, modern)
- **`christchurchchineham.org.uk`** — redirect to primary, do not drop (existing inbound links, Google indexing)
- URL redirects from old Drupal URL structure must be mapped before launch

---

## 8. Migration Plan (10-Week Phased)

### Phase 1 — Foundation (Weeks 1–2)
- Confirm platform and hosting provider
- Set up hosting account, install WordPress
- Install and configure `Blocks4CS` ChurchSuite plugin
- Choose and install theme / page builder
- Connect domain to staging environment (do not go live yet)

### Phase 2 — Structure & Design (Weeks 3–5)
- Define final site map
- Design page templates with web designer
- Build core layouts and component library
- Configure ChurchSuite widgets (events, groups, forms, room booking)
- Create content types / custom post types for community programmes

### Phase 3 — Content Migration (Weeks 6–8)
- Migrate Drupal community programme pages (The Well, Repair Café, EcoChurch, Sparklers)
- Port and refresh media library / sermon archive
- Build room hiring page (with ChurchSuite room availability integration)
- Migrate jobs section
- Map all old Drupal URLs → set up 301 redirects

### Phase 4 — Testing & Launch (Weeks 9–10)
- UAT with church secretary (content editing, ChurchSuite workflow)
- End-to-end ChurchSuite integration testing (event publish → website display)
- Mobile and accessibility review
- DNS cutover (set `chineham.church` as primary, redirect `christchurchchineham.org.uk`)
- Retire/archive old Drupal site

---

## 9. Key Stakeholders & Roles

| Person/Role | Responsibility |
|---|---|
| Fernando (build engineer) | Technical lead, platform setup, integration, pipeline work |
| Church secretary | Day-to-day content owner — works exclusively in ChurchSuite |
| Church warden | Sign-off on decisions, budget holder |
| Web designer | Theme customisation, design templates, visual identity |

---

## 10. Open Decisions / Outstanding Items

- [ ] **Hosting provider** — Final selection from shortlist (SiteGround / 365i / Hostinger)
- [ ] **Theme / page builder** — Choose WordPress theme and whether to use Elementor, Bricks, Kadence, GeneratePress, etc.
- [ ] **Web designer scope** — Theme customisation only, or full bespoke design?
- [ ] **Content migration ownership** — Who migrates Drupal content (designer / Fernando / shared)?
- [ ] **Room booking UX** — Confirm ChurchSuite room module covers the full booking request workflow
- [ ] **Sermon/media archive format** — Audio-only, video embed (YouTube/Vimeo), or self-hosted?
- [ ] **Hard launch deadline** — Any fixed date (e.g., church event, anniversary)?
- [ ] **Budget envelope** — Hosting + designer fees total budget confirmed?

---

## 11. Technical Notes (for Claude Code)

- **WordPress install:** Standard self-hosted WordPress.org
- **ChurchSuite plugin:** `Blocks4CS` — install from WordPress plugin directory
- **ChurchSuite API base:** Standard REST API, credentials held by church admin
- **Build engineer context:** Fernando has a background in build engineering (Jenkins, Groovy, Python, Shell, Java) — comfortable with CLI, version control, SSH, scripting deployment tasks
- **No CI/CD pipeline in scope yet** — but could be set up (GitHub → deploy hook to hosting) if desired
- **Staging environment:** Should be set up before any design/content work begins
- **URL redirects:** Need a redirect mapping document before launch (old Drupal URLs → new WP URLs)
- **Accessibility:** Church of England guidance recommends WCAG 2.1 AA as minimum

---

*Last updated: April 2026. Source: project conversations with Fernando.*
