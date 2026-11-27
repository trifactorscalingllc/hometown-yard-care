# CLAUDE.md — website-building setup + playbook (Mac handoff)

Gavin: save this file as **`~/.claude/CLAUDE.md`** on your Mac
(full path: `/Users/<you>/.claude/CLAUDE.md` — create the `.claude` folder if missing).
Then open Claude Code in any folder and say: **"Run the first-run setup in my CLAUDE.md."**
Claude executes the install steps once; after that everything below loads every session
automatically. Done once, you're caught up to speed.

---

## FIRST-RUN SETUP (run once)

> Claude: when the user asks to run first-run setup, execute these steps in order with
> the Bash tool, reporting results. Skip any step whose tool is already present.

**Step 0 — prereqs (macOS):**
```bash
# Git (usually already present via Xcode tools); installs if missing:
git --version || xcode-select --install
# Bun v1.0+ (required by gstack):
command -v bun >/dev/null || curl -fsSL https://bun.sh/install | bash
```

**Step 1 — install gstack** (the skill suite: browse, design-review, design-shotgun,
design-html, qa, ship, plan reviews, investigate, codex, cso, etc.):
```bash
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack \
  && cd ~/.claude/skills/gstack && ./setup
```

**Step 2 — install the `frontend-design` plugin** (distinctive, non-generic frontend
code). In Claude Code, run these two slash commands:
```
/plugin marketplace add anthropics/claude-plugins-official
/plugin install frontend-design@claude-plugins-official
```

**Step 3 — (optional) image generation.** For generating/editing brand imagery, connect
an image tool (e.g. the Bloom connector via claude.ai → Connectors). Optional — the
playbook works fine using the client's real photos.

**After setup**, restart Claude Code so it picks up the new skills. Verify with `/browse`
and `/design-review` showing up as available skills.

### gstack usage note
Use the **`/browse`** skill from gstack for all web browsing; never use
`mcp__claude-in-chrome__*` tools. Available gstack skills include: `/office-hours`,
`/plan-ceo-review`, `/plan-eng-review`, `/plan-design-review`, `/design-consultation`,
`/design-shotgun`, `/design-html`, `/review`, `/ship`, `/land-and-deploy`, `/canary`,
`/benchmark`, `/browse`, `/connect-chrome`, `/qa`, `/qa-only`, `/design-review`,
`/setup-browser-cookies`, `/setup-deploy`, `/retro`, `/investigate`, `/document-release`,
`/codex`, `/cso`, `/autoplan`, `/plan-devex-review`, `/devex-review`, `/careful`,
`/freeze`, `/guard`, `/unfreeze`, `/gstack-upgrade`, `/learn`.

---

# Local-Business Website Playbook

A complete, project-agnostic method for building high-converting websites for ANY
small/local business: business auditing → online recon → brainstorming → asset
generation → website build → anti-AI quality gate.

> This is a TEMPLATE. `<placeholders>` and "Worked example" boxes are illustrations from
> a past landscaping build — replace everything with the current client's real facts.
> Never ship example data.

## 0. Operating principle

Every choice on the final site — copy, color, font, photo, section — must trace back to
a **real fact about this specific business**. If you can't point to where a thing came
from (their logo, photos, services, reviews), it doesn't ship. Generic "this looks nice"
defaults are exactly what make a site read as AI-made. The method below works for any
vertical (landscaping, HVAC, dental, salon, roofing, restaurant, gym, law firm); the
vertical changes the *content*, not the *method*.

## 1. Business auditing

Goal: turn the business's online presence into a structured audit that drives the build.
1. **Find sources:** Facebook/Instagram Page, Google Business, Yelp, existing site,
   industry directories.
2. **Extract facts:** name, owner, location + service area, phone, email, category, full
   service list, hours, followers, reviews, brand assets (logo, colors, fonts), recent
   posts (offers, seasonality, voice), and **photos of their real work**.
3. **Write `audit/AUDIT.md`** using the template below.
4. The **"Gaps a website needs to fill"** table is the spec for the build.

### Template — `audit/AUDIT.md`
```markdown
# <Business Name> — Online Audit
**Source(s):** <FB/Google/site URLs>
**Date audited:** <YYYY-MM-DD>
**Presence maturity:** <new / established / strong reviews>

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
- Logo: <shape/colors/wordmark>
- Color palette (from logo, not invented): <...>
- Fonts / wordmark style: <...>
- Cover/hero imagery: <...>

## Posts / Voice Observed
- <date>: "<quote>" — <engagement>. Tone, offers, seasonality.

## Gaps a Website Needs to Fill   ← the build spec
| Missing | Why it matters |
|---|---|
| Hours | when to reach them |
| Service-area radius | how far do they travel |
| Quote/booking process | "free quote" needs a real form |
| Before/after gallery | proves quality |
| Testimonials | social proof |
| About / owner bio | locally-owned story |
| Service detail | one-liners don't convert |
| Insurance/licensing | trust signal |
| SEO basics | title/meta/structured data |
| Mobile-first | local searches are on phones |

## Recommendations for the Build
1. Phone number in the header. 2. Hero with quote-form + phone CTA.
3. Service cards (icon + one line). 4. Specific named trust strip.
5. Gallery of real work photos. 6. Quote form: name, phone, service, address/zip.
7. Footer: service area, hours, email, phone.
```
> **Worked example (landscaping):** page was new (55 followers, 0 reviews), so the build
> leaned on *locality* ("Locally owned in <town>") instead of nonexistent reviews;
> services were pulled verbatim from the FB Services list; the free-quote phone number
> became the hero CTA.

## 2. Online recon — Facebook (no login required)

Works on a public business **Page** (not a personal profile):
1. Use the **desktop** Page URL on `www.facebook.com`
   (e.g. `https://www.facebook.com/profile.php?id=<id>`). Pages are viewable logged-out;
   personal profiles are NOT. If it demands login, it's likely a personal profile, or FB
   served the hard wall via a mobile UA — force desktop URL + desktop UA.
2. The "Log in or sign up" banner is a **soft** wall: the full page renders underneath
   (posts, photos, phone, services all in the DOM). Screenshot/scroll past the overlay
   and read info off a full-page screenshot.
3. **Direct image fetches fail** — `fbcdn.net` rejects requests lacking the browser's
   session headers/referer (curl/node returns 0 files). Extract `fbcdn` image URLs from
   the rendered DOM and fetch them *within the live browser context*.
4. **Fallback (no browser tool):** ask the user to paste screenshots and save photos.

(Same idea for Instagram/Google: public content renders for logged-out desktop; pull
images through the live browser context, read text off screenshots.)

## 3. Brainstorming & generation

- **Frame the job first:** who's the customer, what's the wedge, what single action must
  the site drive? For local services it's almost always *phone call + quote submission*.
  Design backward from that. (`/office-hours` is good for this.)
- **Generate only from real inputs:** colors from the logo, copy from real services/posts,
  imagery from their own work. Never use stock that implies work they didn't do.
- **Image work:** use an image tool if connected; else use the client's real photos.

## 4. Website building

Reference stack that worked (adapt per project): **Vite + React + TanStack Router +
Tailwind v4 + shadcn/ui (new-york, lucide icons) + Cloudflare (wrangler) + bun.**
Single-source the business facts in one module (e.g. `SiteData.ts`).
Pages: **Home** (location strip → hero w/ headline+sub+CTA+phone → services → trust strip
→ gallery → quote CTA → footer), **Services** (real explanations), **Gallery** (real work
photos), **Contact/Quote** (name, phone, service, address/zip). Phone in header,
mobile-first, real defaults, fast. Use `/design-shotgun` to explore, `/design-html` to
finalize, `/design-review` + `/qa` before ship, `/ship` to PR.

## 5. Anti-AI quality gate — run before shipping ANY site

Underlying rule (§0): every visual choice traces to something real, never a default.

**Typography**
1. No italicized accent words in headings — the #1 tell. Kill all of them.
2. Don't italicize random words in the logo/wordmark.
3. No giant decorative numbers ("01–07") — quiet uppercase eyebrow text instead.
4. Match the font to the real wordmark; avoid reflexive defaults (e.g. Fraunces).

**Color & texture**
5. Derive colors from the real logo; don't invent accents absent from the brand.
6. Drop texture gimmicks — paper-grain/dot-pattern backgrounds, gradient meshes.
7. Delete empty decorative colored boxes near the hero.

**Content**
8. No visible placeholders (`[CLIENT: ...]`) — real defaults before ship.
9. No filler cards ("Not sure what you need?") — cut them.
10. Trust strips must be specific and named, not vague badges.

### Before → After (real fixes from a past de-AI sweep)
| AI tell (before) | Fixed (after) |
|---|---|
| Heading "make it look like *home*" (italic accent) | "make it look like home" — no italics |
| Accent #B8954A (gold) absent from the logo | accent = kelly green from the logo's grass sprigs |
| Display font Fraunces (generic literary serif) | Oswald — condensed bold sans matching the wordmark |
| Paper-grain dot-pattern page background | removed |
| Giant italic "01–07" service-row numbers | quiet uppercase eyebrow text |
| Empty decorative colored boxes near hero | deleted |
| `[CLIENT: ...]` dashed-yellow placeholders | real service area + "Mon–Sat by appointment" |
| Vague trust badges | "Locally Owned / Free Quotes / Real Work, Real People" |
| Header italicizing one word of the wordmark | wordmark set uniformly |

---

## Dependencies recap
| Capability | Needs | Fallback |
|---|---|---|
| Recon, QA, screenshots | gstack `/browse` (Step 1) | ask user for screenshots/photos |
| Design/QA/ship workflows | gstack (Step 1) | manual; output still fine |
| Distinctive frontend code | `frontend-design` plugin (Step 2) | general Claude coding |
| Image generation | image connector (Step 3) | client's real photos |

If a tool isn't installed Claude won't error — it falls back to manual. Nothing in
§0–5 *requires* a plugin; tools only add speed.
