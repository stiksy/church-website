# Christ Church Chineham — Website Rebuild: Claude Code Context

> This file is the primary context document for Claude Code. Read it at the start of every session.

---

## 1. Project Overview

Rebuild the web presence of **Christ Church Chineham** — a Church of England church in Chineham, Basingstoke, UK. It is a Local Ecumenical Partnership (LEP) between Church of England, Baptist, Methodist, and URC.

**Goals:**
- Single modern website replacing two outdated/fragmented sites
- Church secretary manages all content exclusively through **ChurchSuite** — no developer involvement for day-to-day updates
- Full ChurchSuite integration: events, registrations, small groups, room booking, newcomer forms — all live and auto-synced
- Welcoming, accessible, mobile-friendly design

**Design inspiration:** St Mary's Basingstoke — https://stmarys-basingstoke.org.uk/

---

## 2. Two Sites Being Replaced

| Site | Platform | Status |
|---|---|---|
| `christchurchchineham.org.uk` | Drupal (old) | Rich content, hard to maintain, not mobile-optimised — **primary content source** |
| `chineham.church` | Nucleus (newer) | Cleaner design, content-thin, ruled out as platform |

### Why Nucleus was ruled out
- No structured content types, no room booking, no API access
- US-centric, limited ChurchSuite integration (iFrame only)
- ~$99/month (~£936/year) — too expensive

---

## 3. Platform & Hosting Decision

- **Platform:** WordPress (self-hosted, WordPress.org)
- **Hosting:** Hostinger (decided — Rebecca is signing up)
- **Key plugin:** `Blocks4CS` — native Gutenberg blocks for ChurchSuite integration

### Why WordPress
- Native `Blocks4CS` plugin for deep ChurchSuite integration
- Non-technical editing via Gutenberg
- UK Anglican church sector standard
- Full CMS depth for community programme pages

---

## 4. ChurchSuite Integration

ChurchSuite is the **single source of truth** for church data — already in active use.

| Feature | Method | Auto-syncs? |
|---|---|---|
| Events calendar | `Blocks4CS` plugin block | ✅ Yes |
| Event registrations | Plugin block | ✅ Yes |
| Small groups listing | Plugin block | ✅ Yes |
| Room availability/booking | Plugin block | ✅ Yes |
| Newcomer/connect card forms | Plugin block | ✅ Yes |
| Giving links | Direct link/embed | ✅ Yes |

**Rule:** The church secretary must never need to update the website manually for events, groups, or forms. Everything flows from ChurchSuite.

---

## 5. Domain Strategy

- **Primary:** `chineham.church` — canonical, modern
- **Redirect:** `christchurchchineham.org.uk` → `chineham.church` (keep for SEO, old links)
- 301 redirects from old Drupal URL structure must be mapped before launch

---

## 6. Key Stakeholders

| Person | Role |
|---|---|
| Fernando Marquardt | Technical lead / build engineer (Jenkins, Groovy, Python, Shell, Java, CLI) |
| Rebecca Pain | Church Administrator — day-to-day content owner, works in ChurchSuite |
| Katie Garner | Church Warden — content feedback, editorial sign-off |
| Akin | Web designer — theme customisation, design templates |
| Jonathan Clark | Lead Minister & Pastor — spiritual leadership, final sign-off |

---

## 7. Staff Team (for People/About page)

| Name | Role | Email |
|---|---|---|
| Jonathan Clark | Lead Minister & Pastor | jonathan@christchurchchineham.org.uk |
| Rebecca Pain | Church Administrator | hello@christchurchchineham.org.uk |
| Katie Garner | Church Warden | katieg@christchurchchineham.org.uk |
| Olu Ojo-Oratokhai | Church Warden | (TBC) |
| Liz Lang | Safeguarding Officer | safe@christchurchchineham.org.uk |
| Jumoke Akinbusoye | Children, Youth & Families Leader | jumoke@christchurchchineham.org.uk |
| Tonya Butler | Children & Families Worker | tonya@christchurchchineham.org.uk |
| Steve Wood | Facility Manager | facilities@christchurchchineham.org.uk |
| John Woodmansey | Caretaker | hello@christchurchchineham.org.uk |

---

## 8. Content Inventory (from old Drupal site)

### Community Programmes
- **Sparklers** — mother and child group, Mondays and Thursdays (led by Tonya Butler)
- **The Well** — community programme (details TBC)
- **Repair Café** — community programme (run by external volunteers; not a church-run event — may belong on Hire page rather than What's On)
- **EcoChurch** — environmental initiative
- **Tuesday Lunches** — midweek community meal
- **Craft Group** — Tuesdays 2–4pm, community crafting/knitting/crochet
- **Twinklers** — (details TBC, likely toddlers group)
- **Wednesday service** — midweek worship

### Sunday Ministry
- Welcome ministry, main service, prayer ministry, creche, children and youth ministries, refreshment ministry, pantry and fellowship
- Occasional extra services: Praise and Prayer, Songs of Praise

### Small Groups / Home Groups
- Fortnightly, hosted in local homes (not all in Chineham)
- Contact: dedicated home groups coordinator email (TBC)

### Rooms Available for Hire
| Room | Capacity | Notes |
|---|---|---|
| Wesley Hall | 150+ | Carpeted; parties, exercise, concerts; includes Hannah More Room + small kitchen |
| Hannah More Room | Up to 20 | Washable floor; children's groups; hatch to small kitchen |
| Shaftesbury Room | Up to 50 | Carpeted; blackout blinds; hatch to main kitchen |
| William Tyndale Room | Up to 20 | Upstairs, carpeted; meetings |
| Worship Area | 150 (seated) | Services, rehearsals, concerts |

**Hire Rates:**

| Room | Community | Party <6pm | Party >6pm | Commercial |
|---|---|---|---|---|
| Wesley Hall | £21.50/hr | £24/hr | £28/hr | £28/hr |
| Shaftesbury | £21.50/hr | £24/hr | £28/hr | £28/hr |

| Room | Community | Commercial |
|---|---|---|
| William Tyndale | £13.50/hr | £17.50/hr |
| Hannah More | £11/hr | £14.50/hr |
| Worship Area | £38/hr | £49/hr |

Current regular hirers include: Willowdene (Breakfast/After School/Holiday Club), BATS (Basingstoke Amateur Theatrical Society), U3A, Home Schooling group, boardgaming group.

### Media / Sermons
- No sermon archive on the website. Services are live-streamed and recorded on YouTube. A "Watch Online" button/link in the header or footer points to the YouTube channel. No weekly maintenance required.

### Rites of Passage / Contact
- Thanksgiving/blessing for babies
- Baptism (infant and believers'/full immersion)
- Weddings
- Funerals

---

## 9. Safeguarding

- **Safeguarding information must appear on the homepage** (required by Church of England / Archdeacon's visitation)
- Safeguarding Officer: Liz Lang — safe@christchurchchineham.org.uk / 07544833471
- WCAG 2.1 AA accessibility minimum (Church of England guidance)

---

## 10. Editorial Notes (from Katie Garner's review)

- Homepage logo must be clearly clickable to return to homepage
- "Plan a Visit" should be a single form, not a multi-step click-through sequence
- Home groups button link was broken — fix on rebuild
- Craft group button link was broken — fix on rebuild
- Access/disability info should not be in column format
- 16+ group: note it is in development — update page once group launches
- Toilet facilities: two areas, both have disabled toilets with drop-down bars and changing tables
- Visual impairment: large-print Bibles, large screens, large-print service sheets available on request
- Giving page: mention offertory plate and card terminals (not just online giving)
- "Next Steps" page: include Christianity Explored / Alpha — describe what CCC does/intends to do
- Repair Café is not a church-run event — consider listing it under Hire page as a current hirer rather than in What's On

---

## 11. Action Items (as of April 2026)

- [ ] Create site map — **Fernando** (this task)
- [ ] Email Rebecca about signing up with Hostinger — **Fernando**
- [ ] Investigate design options — **Akin** (reference Figma and YouTube link in Action items.md)
- [ ] Work on content wording — **Katie**
- **Next meeting: 23 April 2026**

---

## 12. Migration Plan (10-Week Phased)

| Phase | Weeks | Focus |
|---|---|---|
| Foundation | 1–2 | Hosting setup, WordPress install, Blocks4CS plugin, theme, staging domain |
| Structure & Design | 3–5 | Site map, page templates, component library, ChurchSuite widgets |
| Content Migration | 6–8 | Community pages, media library, room hire page, jobs, 301 redirects |
| Testing & Launch | 9–10 | UAT, integration tests, accessibility, DNS cutover, retire Drupal site |

---

## 13. Technical Notes

- **WordPress install:** Standard self-hosted WordPress.org on Hostinger
- **ChurchSuite plugin:** `Blocks4CS` — from WordPress plugin directory
- **Accessibility:** WCAG 2.1 AA minimum
- **Fernando's background:** Build engineering (Jenkins, Groovy, Python, Shell, Java) — comfortable with CLI, SSH, version control, scripting
- **No CI/CD in scope initially** — could add GitHub → deploy hook later
- **Staging environment** must be set up before design/content work
- **301 redirect map** required before launch (old Drupal URLs → new WP URLs)

---

## 14. Open Decisions

- [ ] Theme / page builder — Elementor, Bricks, Kadence, GeneratePress, or other?
- [ ] Web designer scope — theme customisation only, or bespoke design?
- [ ] Content migration ownership — designer / Fernando / shared?
- [ ] Sermon/media archive format — audio-only, YouTube/Vimeo embed, or self-hosted?
- [ ] Hard launch deadline — any fixed date?
- [ ] Budget envelope — hosting + designer fees total?
- [ ] Home groups coordinator email address
- [ ] Site map — final structure (in progress)

---

*Last updated: April 2026.*
