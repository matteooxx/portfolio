# AI Handbook: Portfolio

Read this file before changing or publishing the project.

## Status

This personal project is a public-ready static portfolio with an optional
provider-free local contact service. Content was refreshed from the NAS
career briefings, the canonical targeted-CV facts, and the LinkedIn audit
through 11 September 2026, and realigned on 20 October 2026 to the canonical
CV README and the master CV rebuilt from it on 15 October 2026 - which is the
source of truth whenever this file or a page disagrees with it. A defect pass
on 21-22 October 2026 fixed the fake SemiBold face, converted every internal
link to its clean URL, gave each page its own structured data, associated the
contact form's errors with their fields, added rate limiting to the contact
endpoint, and raised non-text contrast to the 3:1 floor. See Operational
Invariants below for what must not be undone. On 14 December 2026 the pages
gained the Deloitte role, a status line that no longer says "available now",
the plan-council project, and corrected King of Meal Prep (3.2.0) and Vedetta
(six adapters) claims, from the canonical CV README and the project briefings
refreshed that day.

The public pages are:

- `index.html`
- `about.html`
- `experience.html`
- `projects.html`
- `cv.html`
- `contact.html`
- `work/king-of-meal-prep.html`, `work/recsbot.html`,
  `work/taste-platform.html`, `work/home-server.html`, `work/vedetta.html`,
  `work/plan-council.html` (added 14 December 2026)

## Claim Boundaries

- Current role (since 9 November 2026): **Junior Cloud Infrastructure
  Architect, Deloitte Italia - NextHub Bari**, permanent contract, Technology
  and Transformation, Platform Development and Integration team. "Analyst" is
  the internal grade and is never written as the title. The site carries the
  canonical CV README's bullets 1 and 2 only: support of a production AWS
  platform for a multi-bank client (manual OS and software updates on EC2,
  site maintenance windows with redirects to maintenance pages) and
  infrastructure and CI/CD troubleshooting **with the team** (a Jenkins
  pipeline failure traced to an indentation error). The platform was already
  designed and running: never "designed", "built", "automated patching" or a
  solo win. Never name a client; "multi-bank client" is the most specific
  wording allowed. No metrics. The proposed automation and the Azure AI + AWS
  onboarding stay off the site, and so does the probation period.
- Status line: "Employed, open to roles in Ireland" (operator's choice,
  14 December 2026). "Available now" and "available to start immediately"
  were retired from the home, CV and contact pages the same day.
- AWS employment is `Support Engineer Intern - Deployment`, March-August 2026.
- AWS claims cover what the operator confirmed on 12 October 2026 and the
  canonical CV README records: **real customer cases** resolved through the
  support contact channels (phone, email, chat) with root-cause
  troubleshooting; **tools and scripts built for AWS Support Engineers**;
  **support content written** to improve processes and reduce repeat contacts;
  the programme's structured Cloud Support training; and hands-on work with the
  Deployment-profile services - CloudFormation, CodePipeline, CodeBuild and
  CodeDeploy, Elastic Beanstalk, ECS and EKS, Control Tower and Service
  Catalog - plus blue/green and rolling deployments and Amazon Q Business and
  Developer. The pages said "sandboxed" and "simulated scenarios" until
  20 October 2026, which understated the role; that wording is retired.
  Still not supported, and not to be written: any metric (case counts, CSAT,
  resolution times, numbers of tools or users), customer names, case details,
  internal tool or process names beyond the public AWS service names, AWS
  OpsWorks, Amazon Q for QuickSight, Amazon RDS, production ownership, formal
  on-call, and any AWS certification.
- Evolumia's one supported metric is more than 20 server/NAS systems
  maintained. The **30% downtime reduction is retired** (operator's decision,
  20 October 2026): it was his own estimate and the co-founder never confirmed
  it, so it is off the site and must not come back. What may be said is the
  work itself - SMART disk monitoring, RAID health checks and automated log
  analysis put in place - with no claimed effect attached to it.
- Outlier AI work covers model-output evaluation and structured feedback.
- King of Meal Prep, recsbot, Taste Platform, Vedetta, Home Server NAS
  Platform, plan-council, and this portfolio are personal work.
- King of Meal Prep facts follow its briefing at `821ee77` (v3.2.0,
  14 December 2026): open source under MIT; **no in-app sign-in since 3.0.0**
  (never write authentication, login or multi-user isolation for it); email
  removed in 3.0.0; an optional AI layer with registered tasks, schema-checked
  replies, daily caps and privacy tests, released in 3.2.0; 881 tests at
  3.2.0; CI with a dependency audit, a container boot check and CodeQL. Local
  AI providers (4.0.0) are in development and must not be listed. Never claim
  users, medical accuracy, or that every line was hand-written.
- plan-council (`matteooxx/plan-council`, MIT) is a Claude Code plugin. Its
  only source is the public README: blind parallel plans, a parallel
  cross-attack, a read-only arbiter, risk-based task assignment, and the
  execution rules. No users, stars, adoption, or measured quality gains.
- Tensei, SafeZone, Project ARIA, and the IoT Traffic Control System must retain
  explicit group attribution.
- SafeZone is a high-level public narrative only. Never add its source,
  screenshots, internal identifiers, live endpoints, or internal artifacts.
- SafeZone team leadership is third-party attested (a public LinkedIn
  recommendation by the operator's AWS mentor for the internship projects,
  15 October 2026) and may be stated: led the five-person intern team, set
  goals, timeline and a weekly cadence, coordinated with managers and mentors,
  stood up the S3 and CloudFront hosting and a deployment target early, and
  integrated every teammate's pages into one working application. Write "led",
  never "managed" - a team lead among peers, not a people manager - never
  "sole architect", never name a specific pipeline tool, and keep each domain
  feature credited to the teammate who built it. The attestation covers
  SafeZone only.
- Project ARIA architecture judgement and the interactive simulation teammates
  adopted are third-party attested (a public LinkedIn recommendation by the
  operator's AWS TechU mentor, 15 October 2026) and may be stated. ARIA stays
  a **concept**: the words "concept" and "simulation" stay in the wording, and
  nothing on the site may say ARIA, a kiosk, or any of its services was
  deployed or ran on live infrastructure - only the browser simulation was
  hosted. Leadership on ARIA and Tensei is self-declared, not attested, and
  stays off the site.
- Tensei and Project ARIA repositories remain private pending rights approval.
- A prototype is not a production service. Do not invent adoption, accuracy,
  latency, cost, availability, customer, or business-impact metrics.
- Training and exam preparation are not earned certifications. Do not mention
  AWS certification preparation.
- **No grades, marks or classifications anywhere on the site.** The
  secondary-school diploma mark (90/100, IISS E. Majorana) was removed on
  23 October 2026 at the operator's request. The school, the qualification
  and the dates may stay; the mark may not come back, and no degree
  classification, GPA or module mark may be added. "NFQ Level 7" is a
  qualification level, not a grade, and stays.
- The degree is the three-year NFQ Level 7 BSc in Computing Systems and
  Operations (Software Development and DevOps), completed in May 2026 and
  already awarded: write it as a degree held, never as pending, expected or
  conferring. October 2026 is only the date of the in-person ceremony and
  belongs on the site nowhere. Never call it an Honours
  degree. The AWS internship was its Stage 3 work placement. Availability to
  start immediately is no longer stated on the site (see the status line
  above).
- The AWS internship ended in August 2026 and may be described as completed.
  Collaboration with EMEA and Americas teams is supported; formal on-call or
  incident ownership is not.
- IoT Traffic Control: Matteo owned the data and observability layer and the
  AKS deployment (Python image automation, Kustomize overlays, two cloud-only
  defect fixes). CI/CD and ArgoCD belonged to teammates. Never claim GitOps
  ownership or leading the infrastructure workstream.
- Do not list OpenAI APIs; the evidenced model integrations are Ollama and
  Bedrock concepts.
- Coursework skills come from the official DkIT module descriptors for the
  three completed stages (read on 11 September 2026). They belong in skills
  lists and the education section only, never in project or employment
  claims. The operator confirmed hands-on coursework use of Terraform,
  CloudWatch, EventBridge, SNS, CloudTrail, AWS Config, VPC Flow Logs, ELK,
  Fluentd, and Prometheus; other tools the descriptors name only as examples
  (such as Nmap, Scrapy, and boto3) stay off the site, and Stage 4 modules
  were not taken.
- Source links may point only to the public personal repositories
  `king-of-meal-prep`, `recsbot`, `taste-platform`, `vedetta`,
  `plan-council`, and `portfolio`. Never link group, private, or legacy repositories. The three
  archived utility repositories (`House-scraper`, `whisper-transcriber`,
  `yt-mp3-downloader`) stay off the site: the portfolio does not describe
  them.
- Vedetta is published under MIT at `matteooxx/vedetta` with its design
  record. Its watchlist, profile and targeting rules are private and live
  only on the operator's server: never publish an employer name, a rule, or
  anything from `private-ops/vedetta/`. The public numbers are the ones in
  its own README (36 confirmed sources across 40 employers, reached by the
  first four adapters; six run in production since 9 December 2026). Since
  14 December 2026 the build is described as "designed, built (AI-assisted)
  and operated", without naming the tool. Never claim `robots.txt`
  compliance or conditional requests: its README says no `Disallow` rule is
  evaluated and no request is conditional. About 1,250 tests and 19 ADRs at
  `ed02dd0`; deployments since 29 November 2026 keep a snapshot and a
  rollback image.
- Vedetta's operation may be described as it is in its briefing: a cron-run
  throwaway container with a read-only root filesystem, all capabilities
  dropped, `no-new-privileges` and resource limits, a separate loopback-bound
  interface published only over the private tailnet, an outbox that retries an
  undelivered digest, an alert on a failed run, and a network-free pytest suite
  in GitHub Actions on Python 3.11 and 3.12. Do not claim users, stars,
  adoption, job-search outcomes, time saved, the unwritten Lever adapter (Ashby
  was written in December 2026), the designed-only interface for AI agents, an implemented AI worker, or authentication in the web interface -
  it has none by design.

- **He lives in Italy and is targeting the Irish market. Write both, never
  swap one for the other.** The site may say he is based in Italy, moving to
  Ireland, holds an Irish degree (Dundalk Institute of Technology, NFQ Level
  7) and as an EU citizen needs no work permit there. It must never state or
  imply that he currently lives or is based in Ireland: that is the one claim
  on this site a recruiter disproves on the first call, and it would undo the
  credibility every other boundary in this file protects. The UK remains a
  secondary target, where an employer provides visa sponsorship.
- The primary job title is **"Cloud and platform engineer"**, used in every
  `<title>`, the home page hero and the JSON-LD `jobTitle`. "Solutions
  engineer" was retired from the hero on 21 October 2026: no role or
  attestation supports it, and `contact.html` already lists solutions
  architecture and presales among the roles he is interested in, which is the
  honest place for them. Do not promote an interest into a title.
- Skills lists must keep coursework visibly separate from work that has a role
  bullet, a case study or a named project behind it - `cv.html` does this with
  a "Coursework, hands-on" row and `about.html` with an explicit "From the
  degree's lab work" clause. On 21 October 2026 the three `about.html` lists
  were cut back to items with that backing; EC2, VPC, Windows Server, Type 1
  hypervisors, canary releases, MPLS, QoS, SNMP, spanning tree and PAT came
  off because nothing on the site evidenced them. A technology named nowhere
  else on the site does not belong in a skills list.
- The SafeZone leadership caveat - "A team lead among peers, not a people
  manager." - travels with the claim on all three pages that make it
  (`experience.html`, `projects.html`, `cv.html`). SafeZone's hosting is
  "static hosting", never named services.

## Visual Assets

`assets/king-meal-prep.webp`, `assets/recsbot-interface.webp` and
`assets/vedetta-interface.webp` were captured from isolated local copies of the
sanitized personal projects. All three used fresh databases and synthetic
content. They may be published with this portfolio.

The Vedetta capture came from a throwaway clone with its own virtualenv and an
empty database: the two real employers in the shipped example watchlist were
deleted before seeding, and every employer, posting and location in the image
is invented. Never capture it from the server runtime, which holds the real
watchlist and targeting rules. It is stored lossless (VP8L) because a flat
interface screenshot is both smaller and sharper that way than as lossy VP8;
`webp_size` in `tests/test_static_site.py` reads both headers.

Do not replace them with screenshots from private NAS runtimes or real user
data. Do not add screenshots from SafeZone, Tensei, Project ARIA, customer
systems, cloud consoles, or employer-managed tools.

`assets/og-card-2026-12.png` is the 1200x630 link-preview card (redrawn and renamed
on 14 December 2026: the old `og-card.png` still said "solutions engineer", a
title retired in October, and the file is cached `immutable` for 30 days, so a
replacement needs a new name). It is a text-only design
with no screenshot or embedded metadata. Every page except `404.html` declares
it with a `canonical` link and `og:url` set to the clean URL
(`https://matteomastore.com/about`, not `about.html`), because Cloudflare
redirects `.html` URLs. `404.html` is `noindex` and has no own URL.

Each page must be one complete document. Editing a page in the GitHub web
editor once pasted a new copy above the old one, so `projects.html` and
`contact.html` rendered every section twice; `tests/test_static_site.py` now
fails on repeated document elements, IDs, or meta tags.

Icons are inlined as SVG in the pages, and the two menu icons live in
`script.js`; the Lucide runtime is not shipped. Their paths come from Lucide
0.468.0 (ISC), whose licence stays at `assets/LUCIDE-LICENSE.txt` and is
published with the site. Take new icons from that release and keep the same
`data-lucide` attribute, so the existing `svg` styling applies.

`robots.txt` and `sitemap.xml` are published; the sitemap lists the clean URL
of every page except `404.html`. Each indexable page carries one JSON-LD
block, identical across pages. `script-src` has no `'unsafe-inline'`, so that
block is allowed by the `sha256-` hash in `cloudflare/_headers`: change the
block and the hash must change with it. `tests/test_static_site.py` enforces
both, and no external script, font, or stylesheet may be added.

## Design System

The site is a specification sheet, not a landing page. `style.css` is the whole
system: no framework, no CSS build step, every value a token in `:root`.

Ground and ink: white paper (`--paper`), a light tint for wells and banded
rows (`--paper-2`), a blue-black ink in three weights (`--ink`, `--ink-2`,
`--ink-3`), two rule greys, and one deep blue accent (`--accent`) used only for
links, the current page and focus. No dark ground, no fluorescent accent, no
shadows, blurs or gradients - those read as a generated template.

Type: IBM Plex Sans for text and headings, IBM Plex Mono for
data - dates, counts, record labels, field names - always with
`font-variant-numeric: tabular-nums` so columns align. Both are self-hosted in
`assets/fonts/` under the OFL and subset to the characters the site uses, which
is why they are about 37 KB in total; regenerate with `fontTools.subset` if a
character is missing. **Only the 400 faces are bundled. `font-weight: 600` is
produced by the browser's own bold synthesis, and must stay that way unless a
genuine SemiBold subset is added.** Until 21 October 2026 a file named
`plex-sans-600.woff2` was a byte-identical copy of the Regular, declared at
`font-weight: 600`. Declaring a weight promises the browser that face exists,
so synthesis was switched off and every heading, `<strong>`, button and active
nav item rendered at Regular on all 12 pages. Never declare a `@font-face`
whose file does not carry the weight it claims;
`test_bundled_fonts_are_distinct_and_declared` now fails the build if two
declared weights resolve to one file, or if any two font files are
byte-identical. Headings stay at document sizes: the largest is under
3rem. Never set a page in one giant display face.

Layout: a label column (`--label`) holds the section label, dates or record
type; the wide column holds the content. Rows are separated by rules, not
boxed into cards. The home page opens with a title block - identity on the
left, a ruled field list (location, work rights, status, degree, current role) on the
right - the same shape as `assets/og-card-2026-12.png`. The last field is the
current role since 14 December 2026. Ownership is structural: a
solid ink rule on personal work, a dashed grey rule on group work.

Motion: none beyond state feedback on hover and focus, all of it listed
property by property, never `transition: all`. `prefers-reduced-motion` is
honoured. A print stylesheet drops the chrome so the pages print as sheets.

Quality floor for any change: text contrast at least 4.5:1 (currently 4.52
and above - `--ink-3` on `--paper-2` clears it by 0.02, so `--paper-2` must
not be darkened), non-text contrast at least 3:1 on the visual boundary of
anything interactive, which is what `--control-edge` (#828b95, 3.46:1 on
`--paper` and 3.19:1 on `--paper-2`) exists for. Use it for borders on inputs,
buttons and controls; `--rule` and `--rule-2` are decorative and exempt. Also
a visible focus ring, a layout that holds from 375px to 1920px,
`[hidden]` still beating the layout rules so the project filter works, and
Lighthouse at 100 for accessibility, best practices and SEO.

## Operational Invariants

These four are non-obvious, easy to break, and each one has already cost
something. Read them before editing the pages, the headers or the worker.

**Clean URLs are the required link form.** `wrangler.jsonc` sets
`html_handling: auto-trailing-slash`, so the live site serves `/about` from
`about.html` and `/` from `index.html`. Every internal link must be written
root-relative and extensionless - `/about`, `/work/vedetta`, `/` - never
`/about.html`. A `.html` href costs a redirect before the next page loads and
hands crawlers a redirect where the canonical URL belongs; 180 of them shipped
until 21 October 2026. `test_internal_links_use_the_clean_url` enforces it,
and `local_server.py` maps clean URLs the way Cloudflare does so the preview
still works. A plain `python3 -m http.server` does not, and cannot follow the
navigation.

**The CSP carries one script hash per page, not one for the site.** `script-src`
has no `'unsafe-inline'`, so each page's inline JSON-LD is allowed only by its
own `sha256-`. Since the structured data became per-page there are 12 hashes (one per indexable page, as of 14 December 2026)
listed in `cloudflare/_headers`. Changing any page's JSON-LD by even one byte
means regenerating that page's hash, which is what
`python3 scripts/refresh-csp-hashes.py` is for;
`test_structured_data_matches_the_content_security_policy` fails the build
when they fall out of step, and `test_structured_data_is_valid` separately
rejects an unknown `@type` or a dangling `@id`.

**Header rules in `cloudflare/_headers` merge, and duplicates are joined with a
comma.** A URL matching two rules receives both, so
`Cache-Control: ...max-age=0...` and `...max-age=31536000...` would be emitted
together and neither would mean anything. No two rules may set `Cache-Control`
for the same URL, which is why each served path is listed explicitly instead
of using a `/*` catch-all. Fonts get a year with `immutable`; images and the
OG card get 30 days; `style.css` and `script.js` deliberately revalidate
because their filenames are **not** content-hashed, so any positive max-age
could hand fresh HTML to a browser still holding the old stylesheet.

**The contact endpoint is rate limited, and it fails open.** `wrangler.jsonc`
declares a top-level `ratelimits` binding (`CONTACT_RATE_LIMIT`, namespace
1001): five requests per 60 seconds, keyed on `CF-Connecting-IP`, with one
shared bucket when the header is absent. Over the limit returns 429 with
`Retry-After`. If the binding is missing or throws, the request is allowed
through and a code is logged - deliberate, because a silently refused message
on a job-seeker's only contact route is worse than an extra one getting
through, and Turnstile still verifies unconditionally and still fails closed.
Platform limit worth knowing: `period` accepts only 10 or 60, so a per-hour or
per-day quota is not achievable with this binding and would need KV or a
Durable Object. Requires Wrangler 4.36.0 or later.

## Contact Modes

The public site posts the contact form to `/api/contact`, handled by the
Cloudflare Worker in `worker/index.mjs`. Only `/api/*` runs the Worker
(`run_worker_first`); every page and asset is still served statically. The
Worker accepts JSON from the `ALLOWED_ORIGINS` origin only, applies the same
field rules and limits as `local_server.py`, verifies a Cloudflare Turnstile
token (action `contact`, hostname in `TURNSTILE_HOSTNAMES`), and emails the
message through the `CONTACT_EMAIL` send_email binding, which can reach only
the single verified destination address. It stores nothing and logs no message
content or addresses.

`contact-config.js` keeps `window.PORTFOLIO_CONTACT_ENDPOINT = "/api/contact"`.
An empty value restores the mailto draft for a host without the Worker.

`local_server.py` serves the same files and handles `/api/contact` locally. It
validates, rate-limits, and stores submissions in private SQLite storage
outside the document root; it does not verify Turnstile.

Never commit contact submissions, runtime databases, deployment logs, or
visitor data. A public backend must not be claimed as live unless its actual
deployment and end-to-end flow have been verified.

## Verification

Run:

```bash
make check
python3 local_server.py
```

Then verify desktop and mobile layouts, active navigation, menu keyboard
behavior, project filters, full-size screenshots, one real contact message on
the live site, local contact submission, focus visibility, reduced motion, the browser console, and
that no phone number or CV download is published.

### Prerequisites

Node 22 and Python 3.12, the versions `.github/workflows/ci.yml` pins. Nothing
is installed: there is no `requirements.txt` and no `package.json`, every
import is standard library, and `node --test` is built in. `make check` also
needs `bash`, because `tests/test_cloudflare_export.py` shells out to
`scripts/build-cloudflare-pages.sh`. A host with Python but no Node runs only
`python3 -m unittest discover -s tests`, not `make check`.

`scripts/build-cloudflare-pages.sh` is tracked mode `100755`. An archive
extraction that drops the exec bit shows up as a `git status` modification with
zero insertions and deletions; restore it with `chmod u+x` rather than
committing the loss. The Makefile invokes it as `bash scripts/...`, so the
build still works without the bit - which is precisely why losing it is easy to
miss.

### Disposable Verification

Two throwaway paths, sources mounted read-only so a run cannot write into the
checkout. `local_server.py` binds `127.0.0.1` by default, so a container needs
`PORTFOLIO_HOST=0.0.0.0`, and `CONTACT_DB_PATH` must point outside the mount or
the SQLite open fails on the read-only filesystem.

Path A, the supported entry point in a container:

```bash
CID=$(docker run -d -p 127.0.0.1:18100:18100         -e PORTFOLIO_HOST=0.0.0.0 -e PORTFOLIO_PORT=18100         -e CONTACT_DB_PATH=/tmp/contacts.db         -v "$PWD":/site:ro -w /site         python:3.12-slim python3 local_server.py)
curl -s -o /dev/null -w '%{http_code}
' http://127.0.0.1:18100/api/health
curl -s http://127.0.0.1:18100/index.html | grep -c 'Matteo Mastore'
docker rm -f "$CID"
```

Expected: `200` for `/api/health`, and `10` for the home page - a bare status
code cannot tell an empty 200 from a rendered page, so assert the text. All 32
public URLs answer `200` with a non-empty body: `/` and the seven root pages,
the six `work/*.html` case studies, `style.css`, `script.js`,
`contact-config.js`, `robots.txt`, `sitemap.xml`, the three icons, the four
`assets/` images and `LUCIDE-LICENSE.txt`, the three subset fonts and
`OFL-IBM-Plex.txt`, and `/api/health`. `POST /api/contact` with a valid JSON body returns
`{"success": true, ...}` and a `submissionId`; a malformed address returns
`400`. Every page carries `X-Content-Type-Options`, `Referrer-Policy` and
`X-Frame-Options`. Resolving each `href`/`src` against its own page and
fetching it gives 194 links, 0 broken (measured 14 December 2026) - worth running, because
`test_local_references_exist` skips any reference starting with `/` and the
`work/` pages use nothing else.

Use `python3 -m http.server` only as a fallback: it has no `/api/contact`, no
`/api/health` and none of the response headers.

Path B, a clean stock runtime:

```bash
docker run --rm -v "$PWD":/src:ro -w /work --tmpfs /work:rw,exec,size=1g   node:22-slim sh -c '
    set -e
    export DEBIAN_FRONTEND=noninteractive
    apt-get update -qq && apt-get install -y -qq make python3
    cp -r /src/. /work/ && chmod -R u+rwX /work
    make check'
```

Expected: `node --check` clean on `script.js` and `worker/index.mjs`,
`# pass 17 / # fail 0` from `node --test tests/worker.test.mjs`, the five
`test -f` asset lines, then `Ran 26 tests ... OK` from unittest, with
`Cloudflare Pages export ready` and `Files: 30` printed by the export test.
43 tests in total (measured 14 December 2026). `make cloudflare-build` prints the same `Files: 30`.
Splitting the paths also works and needs no `apt-get`: `python:3.12-slim` for
`python -m unittest discover -s tests -v` (26 tests) and `node:22-slim` for the
three Node lines (17 tests).

Mount read-only and copy to a tmpfs. `python:3.12-slim` and `node:22-slim` both
default to root, which matters because every archive file is mode `0660`: a
container running as a non-root user cannot read the sources at all.

### Why The 404 Regression Was Invisible

`assets.not_found_handling` is `404-page`, so Cloudflare returns the same
`404.html` for any unmatched path at any depth. Its relative references
therefore resolved against the request URL: `/nope` was fine, but `/work/nope`
asked for `/work/style.css`, `/work/script.js`, both preloaded fonts and all
seven navigation links. Nothing caught it - `test_local_references_exist`
resolves relative references against the repository root, which is correct for
every page except the one served from arbitrary paths, and a manual check of a
root-level miss renders perfectly. `test_the_not_found_page_is_depth_independent`
now rejects any relative local reference in `404.html`.

### This Archive Copy Deploys Nothing

`https://matteomastore.com` is served by Cloudflare Workers, deployed by
Workers Builds from the `main` branch of `github.com/matteooxx/portfolio`.
This NAS archive copy has no Git remote and publishes nothing: editing here
does not change the live site, and nothing in this handbook asks for a
`wrangler` login, a Cloudflare API call, or a deployment.

## Publication

Run working-tree and history secret scans before publication. Publish only the
sanitized `main` branch. Keep deployment state, credentials, contact data,
private career documents, and generated archives out of Git.

Cloudflare Workers Static Assets, deployed by Workers Builds from `main`, is
the approved public architecture. `wrangler.jsonc` must keep
`assets.directory` pointed at the output of `scripts/build-cloudflare-pages.sh`;
never point it at the repository root. The only server-side code is
`worker/index.mjs` behind `/api/*`: do not add other routes, storage, Pages
Functions, or third-party form services without the operator's approval, and
do not add a telephone number or downloadable CV to a public export.

The Turnstile secret lives only as the Worker secret `TURNSTILE_SECRET_KEY`.
Email Routing on the zone, the verified destination address, and the
Turnstile widget (Managed mode, hostname `matteomastore.com`, public sitekey in
`contact.html`) are operator-managed in the Cloudflare dashboard.

Cloudflare login, the GitHub connection, and custom domains require the
operator. Keep Wrangler and API credentials out of this repository, its build
variables, and any deployment bundle.

Host-specific operations, such as retiring an earlier self-hosted route, live
in the operator's private runbook and not in this repository. Cloudflare
publication does not authorize changing or deleting legacy AWS resources.
