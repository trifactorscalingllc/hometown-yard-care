# Local-Business Website Playbook — portable Claude Code brief

A complete, project-agnostic method for building high-converting websites for ANY
small/local business: business auditing → online recon → brainstorming → asset
generation → website build → anti-AI quality gate. Hand this single file to another
Claude Code instance and it can run the whole workflow on any client.

**Install:** save as the global config so it loads every session:
- Windows: `C:\Users\<you>\.claude\CLAUDE.md`
- Mac/Linux: `~/.claude/CLAUDE.md`
(Or drop in a project root as `CLAUDE.md` for a single project.)

> Knowledge vs. capability: this file carries *what to do and how*. A few steps need
> *tools* installed on that machine (a headless browser, image generation, the gstack
> skill plugin). See **Dependencies** at the bottom — where a tool is missing, the
> fallback is given so nothing hard-blocks.

> This is a TEMPLATE, not a record of one client. `<placeholders>` and the "Worked
> example" boxes are illustrations from a past landscaping build — replace everything
> with the current client's real facts. Never ship example data.

---

## 0. Operating principle

Every choice on the final site — copy, color, font, photo, section — must trace back
to a **real fact about this specific business**. If you can't point to where a thing
came from (their logo, their photos, their services, their reviews), it doesn't ship.
Generic "this looks nice" defaults are exactly what make a site read as AI-made.

This playbook generalizes to any local business: landscaping, HVAC, dental, salon,
roofing, restaurant, gym, law firm, etc. The vertical changes the *content*; the
*method* below stays the same.

---

## 1. Business auditing

Goal: turn the business's online presence into a structured audit that drives the build.

Steps:
1. **Find sources.** Facebook/Instagram Page, Google Business Profile, Yelp, any
   existing site, their listing on industry directories.
2. **Extract facts:** legal/brand name, owner, location + service area, phone, email,
   category, full service list, hours, followers, reviews/ratings, brand assets
   (logo, colors, fonts), recent posts (offers, seasonality, voice), and **photos of
   their real work**.
3. **Write `audit/AUDIT.md`** using the template below.
4. The **"Gaps a website needs to fill"** section is the most valuable output — it's
   the spec for the build.

### Template — `audit/AUDIT.md`

```markdown
# <Business Name> — Online Audit

**Source(s):** <FB/Google/site URLs>
**Date audited:** <YYYY-MM-DD>
**Presence maturity:** <new page / established / strong reviews / etc.>

## Business Info
| Field | Value |
|---|---|
| Name | <...> |
| Owner | <...> |
| Location / Service area | <...> |
| Phone | <...> |
| Email | <...> |
| Category | <...> |
| Followers / Reviews | <...> |
| Hours | <...> |

## Services
- <service 1> … <service n>

## Brand Assets Observed
- Logo: <describe shape/colors/wordmark>
- Color palette (from logo, not invented): <...>
- Fonts / wordmark style: <...>
- Cover/hero imagery: <...>

## Posts / Voice Observed
- <date>: "<quote>" — <engagement>. Notes on tone, offers, seasonality.

## Gaps a Website Needs to Fill   ← the build spec
| Missing | Why it matters |
|---|---|
| Hours | customers need to know when to reach them |
| Service-area radius | how far do they travel? |
| Quote/booking process | "free quote" needs a real form, not just a number |
| Before/after gallery | proves quality; trust signal |
| Testimonials | social proof (esp. if few/no reviews) |
| About / owner bio | locally-owned story beats big competitors |
| Service detail | one-line bullets don't convert |
| Insurance/licensing | standard home-services trust signal |
| SEO basics | title, meta, structured data — FB gives none |
| Mobile-first | most local searches are on phones |

## Recommendations for the Build
1. Lead with the phone number in the header.
2. Hero with a clear primary CTA (quote form + phone).
3. Service cards (icon + one line) for each service.
4. Trust strip — specific, named (see anti-AI rule #10).
5. Gallery of their real work photos.
6. Quote form: name, phone, service, address/zip.
7. Footer: service area, hours, email, phone.
```

> **Worked example (landscaping):** owner inferred from the email handle; page was new
> (55 followers, 0 reviews) so the build leaned on *locality* ("Locally owned in
> <town>") instead of nonexistent review counts. Services pulled verbatim from the FB
> "Services" list. The free-quote phone number became the hero CTA.

---

## 2. Online recon — Facebook (no login required)

Works on a public business **Page** (not a personal profile):
1. Use the **desktop** Page URL on `www.facebook.com`
   (e.g. `https://www.facebook.com/profile.php?id=<id>`). Pages are viewable
   logged-out; personal profiles are NOT. If it demands login, it's likely a personal
   profile, or FB served the hard wall via a mobile UA — force desktop URL + desktop UA.
2. The "Log in or sign up" banner is a **soft** wall: the full page renders underneath
   (posts, photos, phone, services all in the DOM). Don't respect the overlay —
   screenshot/scroll past it and read the info off a full-page screenshot.
3. **Direct image fetches fail.** `fbcdn.net` rejects requests lacking the browser's
   session headers/referer — a standalone curl/node fetch returns 0 files. To get the
   real full-res photos: extract `fbcdn` URLs from the rendered DOM and fetch them
   *within the live browser context*.
4. **Fallback (no browser tool):** ask the user to paste page screenshots and to save
   the work photos manually, then proceed from those.

(Same idea for Instagram/Google: public content renders for logged-out desktop; grab
images through the live browser context, read text off screenshots.)

---

## 3. Brainstorming & generation

- **Frame the job before building:** who's the customer, what's the wedge, what single
  action must the site drive? For local services it's almost always *phone call +
  quote-form submission*. Design backward from that.
- **Generate only from real inputs:** colors from the actual logo; copy from real
  services/posts; imagery from their own work photos. Never use stock that implies work
  they didn't do.
- **Image work** (generate/edit/upscale/remove-bg): use an image MCP if available
  (e.g. Bloom); otherwise use the client's real photos and request more from the user.

---

## 4. Website building

Reference stack that worked (adapt per project — the method matters more than the stack):
**Vite + React + TanStack Router + Tailwind v4 + shadcn/ui (new-york, lucide icons) +
Cloudflare (wrangler) + bun.** Single-source the business facts in one module
(e.g. `SiteData.ts`) so every page reads from one place.

Typical page set:
- **Home:** location strip → hero (headline + sub + primary CTA + phone) → services →
  trust strip → gallery → quote CTA → footer.
- **Services:** each service gets a real explanation, not a one-liner.
- **Gallery:** their real work photos.
- **Contact/Quote:** form = name, phone, service of interest, address/zip.

Rules: phone number in the header, mobile-first, real defaults (no placeholders), fast.

---

## 5. Anti-AI quality gate — run before shipping ANY site

Underlying rule (section 0): every visual choice traces to something real — the actual
logo, brand colors, business facts — never a generic default.

**Typography**
1. No italicized accent words in headings — the #1 tell. Kill all of them.
2. Don't italicize random words in the logo/wordmark.
3. No giant decorative numbers ("01–07") — use quiet uppercase eyebrow text.
4. Match the font to the real wordmark; avoid reflexive defaults (e.g. Fraunces).

**Color & texture**
5. Derive colors from the real logo; don't invent accents that never appear in the brand.
6. Drop texture gimmicks — paper-grain/dot-pattern backgrounds, gradient meshes.
7. Delete empty decorative colored boxes near the hero.

**Content**
8. No visible placeholders (`[CLIENT: ...]`) — replace with real defaults before ship.
9. No filler cards ("Not sure what you need?") — cut them.
10. Trust strips must be specific and named, not vague badges.

### Before → After (real fixes from a past de-AI sweep)
| AI tell (before) | Fixed (after) |
|---|---|
| Heading: "make it look like *home*" (italic accent word) | "make it look like home" — no italics |
| Accent color #B8954A (wheat/gold) that never appeared in the logo | accent = the kelly green pulled from the logo's grass sprigs |
| Display font Fraunces (generic literary serif) | Oswald — condensed bold sans matching the blocky wordmark |
| Paper-grain dot-pattern page background | removed |
| Giant italic "01–07" numbers on service rows | quiet uppercase eyebrow text |
| Empty decorative colored boxes near hero | deleted |
| `[CLIENT: ...]` dashed-yellow placeholders | real service area + "Mon–Sat by appointment" hours |
| Vague trust badges | "Locally Owned / Free Quotes / Real Work, Real People" |
| Header italicizing one word of the wordmark | wordmark set uniformly |

---

## Dependencies (install for full capability)

| Capability | Needs | Fallback if missing |
|---|---|---|
| Online recon, QA, screenshots | headless/automation browser (gstack `browse` skill, or a browser MCP) | ask user to paste screenshots + save photos manually |
| Design/QA/ship one-command workflows | the **gstack** skill plugin | Claude does it manually; output still fine |
| Distinctive frontend code | `frontend-design` skill | general Claude coding still works |
| Image generation/editing | an image MCP (e.g. Bloom) | use the client's real photos |

If a skill/MCP isn't installed, the other Claude simply won't see it — no error, it
falls back to manual. Nothing in sections 0–5 *requires* a plugin; tools only add speed.
