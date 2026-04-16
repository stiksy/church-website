# Christ Church Chineham — Website Rebuild

This repository is the working space for rebuilding the web presence of **Christ Church Chineham**, a Church of England Local Ecumenical Partnership (LEP) in Chineham, Basingstoke, UK.

---

## Project Goal

Replace two fragmented existing sites with a single, modern, welcoming website that:

- Reflects the warmth and community of the church
- Allows the church secretary to manage all content through **ChurchSuite** — no developer involvement for day-to-day updates
- Integrates live events, small groups, room bookings, and newcomer forms directly from ChurchSuite
- Is accessible, mobile-friendly, and meets WCAG 2.1 AA standards

**Design inspiration:** [St Mary's Basingstoke](https://stmarys-basingstoke.org.uk/)

---

## Current Sites Being Replaced

| Site | Platform | Status |
|---|---|---|
| [christchurchchineham.org.uk](https://www.christchurchchineham.org.uk/) | Drupal | Old, hard to maintain — primary content source |
| [chineham.church](https://www.chineham.church/) | Nucleus | Newer design, content-thin — ruled out as platform |

The new site will live at **chineham.church**, with `christchurchchineham.org.uk` redirecting to it.

---

## Platform

| Decision | Choice |
|---|---|
| Platform | WordPress (self-hosted, WordPress.org) |
| Hosting | Hostinger |
| ChurchSuite plugin | [Blocks4CS](https://wordpress.org/plugins/blocks4cs/) |
| Primary domain | chineham.church |

---

## Repository Contents

| File | Description |
|---|---|
| [`CLAUDE.md`](./CLAUDE.md) | Full project context for Claude Code — platform decisions, content inventory, stakeholders, technical notes |
| [`site-map.md`](./site-map.md) | Proposed site map (v1.0) — navigation structure, sub-pages, open items |
| [`Action items.md`](./Action%20items.md) | Current action items and next meeting date |
| [`christ-church-chineham-website-context.md`](./christ-church-chineham-website-context.md) | Background research document — platform evaluation, hosting comparison, ChurchSuite integration options |
| [`KG updated suggestions for amendments to new website.md`](./KG%20updated%20suggestions%20for%20amendments%20to%20new%20website.md) | Katie Garner's editorial feedback on the current chineham.church site |
| [`People's Profile_CCS_V1.docx.md`](./People's%20Profile_CCS_V1.docx.md) | Staff team profiles (short and full bios, contact details) |

---

## Site Map (v1.0)

Seven top-level navigation items:

1. **Home** — welcome, service times snapshot, safeguarding, Watch Online, upcoming events
2. **About Us** — Who We Are, Our Team, Visit Us, Hire Our Rooms, Safeguarding
3. **What's On** — Calendar (ChurchSuite auto-synced), Special Events
4. **Community** — Sparklers, The Well, EcoChurch, Craft Group, Tuesday Lunches, Twinklers, Wednesday Service
5. **Get Involved** — Small Groups, Christianity Explored / Alpha, Serve With Us
6. **Give** — Online giving, in-person, Parish Giving Scheme, Gift Aid
7. **Contact Us** — Dynamic form (context-sensitive fields), office details

See [`site-map.md`](./site-map.md) for the full breakdown.

---

## Key Stakeholders

| Person | Role |
|---|---|
| Fernando Marquardt | Technical lead — platform setup, integration, build |
| Rebecca Pain | Church Administrator — content owner, ChurchSuite |
| Katie Garner | Church Warden — editorial sign-off |
| Akin | Web designer — theme, templates, visual identity |
| Jonathan Clark | Lead Minister & Pastor — final sign-off |

---

## Action Items

- [ ] Create site map — **Fernando** *(in progress)*
- [ ] Sign up with Hostinger — **Rebecca** *(Fernando to email)*
- [ ] Investigate design options — **Akin**
- [ ] Work on content wording — **Katie**

**Next meeting: 23 April 2026**

---

## Migration Plan (10-Week Phased)

| Phase | Weeks | Focus |
|---|---|---|
| Foundation | 1–2 | Hosting, WordPress install, Blocks4CS plugin, theme, staging |
| Structure & Design | 3–5 | Site map, page templates, ChurchSuite widget configuration |
| Content Migration | 6–8 | Community pages, room hire, 301 redirects from old Drupal URLs |
| Testing & Launch | 9–10 | UAT, accessibility, DNS cutover, retire old sites |

---

*Last updated: April 2026*
