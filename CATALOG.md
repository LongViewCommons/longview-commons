# Longview Commons Catalog

> A curated catalog of open tools and resources for practical independence —
> things you can own, run, repair, and share. Each entry says plainly what it
> does, what its license means for you, and whether we can build on it or only
> point you to it.

**Status: seed edition.** This catalog is newly started. It is honest about its
own gaps: some areas of independence have strong open tools today, others do
not yet. We would rather mark a gap than pad the list with something we have
not verified.

---

## How to read an entry

Every entry answers three questions:

1. **What is it?** — a plain description, no jargon.
2. **What license?** — and what that license means in practice:
   - **Absorbable** — free to use, modify, and share under the same open terms
     (CC BY-SA or public domain). Longview Commons can build on this directly.
   - **Curate & improve upstream** — open source (MIT, GPL, etc.). You can use,
     study, modify, and share it freely, but improvements flow back to the
     original project. We recommend and verify it; we don't relicense it.
   - **Link only** — free to use but under terms that restrict sharing or
     commerce (e.g. non-commercial). We can point you to it, but cannot fold
     it into the commons.
3. **Is it worth your time?** — an honest note, including when something is
   stalled, early, or only as good as its last update.

We verified every link and license in this seed edition against the project's
own repository on the day of writing. Star counts are a rough signal of
attention, not quality.

---

## Foundation: running your own digital life

These underpin everything else. If you control your own data and services,
the layers below are easier to protect.

### YunoHost
- **What:** An operating system that makes self-hosting your own server simple
  enough for a normal person — one installer, then manage your apps from a
  web panel instead of a terminal.
- **Link:** https://github.com/YunoHost/yunohost
- **License:** AGPL-3.0 — *curate & improve upstream.* Free to use and modify;
  it is not something we relicense, but it is exactly the "self-hosting for
  ordinary people" idea this commons exists around.
- **Worth it:** Yes, if you want to run your own services without becoming a
  sysadmin. Actively maintained (~3,000 stars).

### awesome-selfhosted
- **What:** A massive, actively maintained list of free software you can host
  on your own server — the map of the self-hosting world.
- **Link:** https://github.com/awesome-selfhosted/awesome-selfhosted
- **License:** CC-BY-SA-3.0 — *absorbable.* Same open license family as this
  project; we can build on it directly.
- **Worth it:** Yes — it is the single best starting point for "what can I run
  myself?" (~345,000 stars, updated daily).

---

## 1. Information & data

*Who holds your photos, files, records, and knowledge?*

### awesome-offline-knowledge
- **What:** A curated list of content, tools, and infrastructure for keeping
  knowledge accessible without the internet — offline Wikipedia, libraries,
  archives, and the tools to run them.
- **Link:** https://github.com/gdamdam/awesome-offline-knowledge
- **License:** CC0-1.0 (public domain) — *absorbable.* No restrictions at all.
- **Worth it:** Yes, and it is small enough that we can meaningfully grow it
  ourselves (~10 stars, but exactly our thesis).

### Kiwix
- **What:** Offline versions of Wikipedia and other reference content you can
  run from a drive or a small server — no internet required.
- **Link:** https://github.com/kiwix/kiwix-android
- **License:** GPL-3.0 — *curate & improve upstream.*
- **Worth it:** Yes — the standard for offline knowledge, actively maintained
  (~1,600 stars).

### offgrid-tools
- **What:** A self-contained offline environment: local AI chat, offline
  Wikipedia and content archives, bundled so it runs without a connection.
- **Link:** https://github.com/psyb0t/offgrid-tools
- **License:** WTFPL — *curate & improve upstream.* (Public-domain-equivalent;
  do whatever you want with it.)
- **Worth it:** Worth a look if you want one bundle that covers offline
  reference + local AI (~69 stars, smaller project).

### tonalli-oss
- **What:** An offline-first app for knowledge, maps, notes, and media (Rust +
  React), for Android and desktop.
- **Link:** https://github.com/siskomx/tonalli-oss
- **License:** GPL-3.0 — *curate & improve upstream.*
- **Worth it:** Early days (~1 star). Promising direction, but verify it fits
  before relying on it.

### PrepperPi
- **What:** A plug-and-play offline "survival computer" — a single-board computer
  that hosts its own Wi-Fi network and serves Wikipedia, maps, medical references,
  repair guides, and survival literature with no internet required.
- **Link:** https://github.com/jmarler/prepperpi
- **License:** MIT-0 — *absorbable.* (MIT-0 is public-domain-equivalent: no
  restrictions at all.)
- **Worth it:** Yes — it bundles much of this catalog's "information" layer into
  one box you can own, and it is exactly the kind of thing this commons exists
  to document. Small project (~15 stars) but active and on-thesis.

**The commons' own guide:** the tools above help you *keep* knowledge; for the
household side — backups, passwords, identity protection, and owning the photos,
documents, and files you would miss most — see our plain-language
[Information & Data: Own What You Would Miss Most](INFORMATION.md) guide
(FTC / IdentityTheft.gov / NIST sourced).

---

## 2. Communication

*Can the people who matter reach you if a platform dies?*

### Reticulum MeshChat
- **What:** Messaging over a mesh network — no cell tower, no internet, no
  company in the middle. Uses the Reticulum network stack over radio.
- **Link:** https://github.com/liamcottle/reticulum-meshchat
- **License:** MIT — *curate & improve upstream.*
- **Worth it:** Yes, if you want resilient local communication (~1,300 stars,
  active).

### Haven — MANET IP Mesh Radio
- **What:** A toolkit for building mesh radio networks so devices can talk
  without infrastructure.
- **Link:** https://github.com/buildwithparallel/haven-manet-ip-mesh-radio
- **License:** MIT — *curate & improve upstream.*
- **Worth it:** Yes, for hardware-minded readers (~800 stars, active).

**The commons' own guide:** the tools above are for reaching people when the
networks are down; for the household side — a family communication plan, an
out-of-area contact, contact identity you own, and backup paths — see our
plain-language [Communication: Stay Reachable When It Matters](COMMUNICATION.md)
guide (FEMA Ready.gov sourced).

---

## 3. Money & banking

*What happens if an account is frozen or an app locks you out?*

### Firefly III
- **What:** A personal finances manager you run yourself — track accounts,
  budgets, and categories without handing your data to a bank or a startup.
- **Link:** https://github.com/firefly-iii/firefly-iii
- **License:** AGPL-3.0 — *curate & improve upstream.*
- **Worth it:** Yes — the most complete self-hosted finance tool, very active
  (~25,000 stars).

### Actual Budget
- **What:** A fast, offline-first budgeting app you can self-host. Your money
  data stays on your machine.
- **Link:** https://github.com/actualbudget/actual
- **License:** MIT — *curate & improve upstream.*
- **Worth it:** Yes — popular and actively developed (~30,000 stars).

**The commons' own guide:** the tools above help you *own* your financial data;
for the household side — keeping access to your money when an account or app
fails, a cash buffer, and not keeping everything in one place — see our
plain-language [Money & Banking: Stay Accessible When It Matters Most](MONEY.md)
guide (FEMA financial-preparedness sourced; resilience, not investment advice).

---

## 4. Food

*How much of what you eat can you grow, store, or preserve yourself?*

### Open Garden Planner
- **What:** An open-source desktop garden planner — precise 2D plans, a live 3D
  view, and sun-path tracking.
- **Link:** https://github.com/cofade/open-garden-planner
- **License:** GPL-3.0 — *curate & improve upstream.*
- **Worth it:** Yes, for Windows users who plan beds seriously (active — pushed
  this week; ~38 stars).

### powerplant
- **What:** A tool to help plan and optimize a garden or farm layout.
- **Link:** https://github.com/Ecohackerfarm/powerplant
- **License:** MIT — *curate & improve upstream.*
- **Worth it:** **Stalled.** Last update was 2023. Listed for completeness and
  because its ideas are sound, but do not expect active support (~96 stars).

**The commons' own guide:** the tools above help you *plan*; for actually growing,
preserving, and storing your own food safely, see our plain-language
[Food: Grow It, Preserve It, and Never Guess With Safety](FOOD.md) guide —
safety-first home canning (USDA / National Center for Home Food Preservation /
CDC sourced), plus freezing, drying, fermenting, and storage.

---

## 5. Energy

*What powers your essentials in an outage, and could you generate or store some yourself?*

### OpenEnergyMonitor (emonpi / emonhub)
- **What:** Open hardware and software to monitor and understand your home's
  energy use. emonpi is a Raspberry Pi energy monitor; emonhub links sensors to
  your dashboards. The goal is visibility — you cannot manage what you cannot see.
- **Link:** https://github.com/openenergymonitor/emonpi
- **License:** Fully licensed, though the terms live in each repo's README
  rather than a separate LICENSE file (so automated license checkers miss it):
  hardware designs are **CC BY-SA 3.0** — *absorbable*, the same open family as
  this project; the firmware is **GPL v3** and emonhub is **AGPL** — *curate &
  improve upstream*.
- **Worth it:** Yes — the best open energy-monitoring effort we found, active
  and properly licensed. The hardware is something the commons can build on
  directly (~280 stars on emonpi).

**The commons' own companion:** we have started building the household layer that
complements OEM — a plain-language guide to understanding, reducing, and safely
generating home energy, built on OEM's open CC BY-SA work. See
[Energy: Use Less, Depend Less, and Measure What You Can](ENERGY.md).

---

## 8. Shelter & land

*Can you maintain, modify, and survive in the place you live — and build the tools around it?*

### Open Source Ecology — LifeTrac
- **What:** An open, skidded tractor and a family of machine designs (the
  "Global Village Construction Set") for the equipment a self-reliant homestead
  needs — tractor, brick press, and more, published as buildable designs.
- **Link:** https://github.com/OpenSourceEcology/LifeTrac
- **License:** **Partly formalized.** OSE states that all content on its
  website is **CC BY-SA 4.0** — the same license as this project. But the
  GitHub machine-design repositories (the actual blueprints and CAD files)
  carry **no license file**, so those specific artifacts are not yet clearly
  reusable. *Watch closely* — a candidate for the commons to ask OSE to
  formalize.
- **Worth it:** The most complete homestead-machinery effort that exists, and
  active (pushed this week, ~163 stars). The ideas are sound; formalizing the
  license on the design repos is the missing piece.

**The commons' own guide:** the tool above is for the homestead endgame; for
the household side — knowing what you control in your housing, being ready if
your situation changes, and the honest path toward land — see our plain-language
[Shelter & Land: The Place You Live Is a Layer of Independence Too](SHELTER.md)
guide.

---

## Gaps — where the open world is still missing tools

Honesty matters more than a full-looking list. These areas of independence do
not yet have a strong, verified, properly licensed open *external* tool to
recommend. Rather than pretend they are covered, we have started building the
commons' own plain-language guides for them (linked under each entry below), and
we are still glad to adopt or recommend a good open tool if one appears.

- **Water (6)** — no strong external tool verified yet: storage, filtration, and
  backup guidance is mostly scattered or commercial, and the few "water quality"
  repos we found are student or demo projects, not household tools. In the
  meantime the commons has started filling the gap itself — see our plain-language
  [Water: Storage, Filtration, and Making It Safe](WATER.md) guide — and we are
  still glad to adopt or recommend a good open tool if one exists.
- **Repair (7)** — the big resource (iFixit) is licensed **non-commercial**, so
  we can link to it but not fold it into the commons — which is exactly why the
  commons needs its own. We have started filling this gap ourselves — see our
  plain-language [Repair: Fix It Yourself, and Know When to Call a Pro](REPAIR.md)
  guide. If you know a strong open repair-manual effort, we are glad to adopt or
  recommend it.
- **Community & skills (9)** — the hardest to tool-ify; this is where
  relationships and documented local knowledge matter more than apps. The commons
  has started here too — see our plain-language
  [Community & Skills](COMMUNITY.md) guide on household skills, neighbor
  relationships, and the sharing models (repair cafés, tool libraries, time
  banks) that turn them into infrastructure.

A note on the shelter/land entry above: Open Source Ecology's website content
is already CC BY-SA 4.0, but their GitHub machine-design repositories lack a
license file — so the blueprints themselves are not yet clearly reusable. That
is exactly the situation the commons' product policy describes: *"when nothing
open exists and the need is great, we organize to build it."* Here the work
already exists and only the license is missing, so the first organized effort
is a simple, friendly ask to formalize it.

If you know of a good open tool in any of these areas, the Contributing guide
explains how to add it.

---

## Adding to this catalog

See [CONTRIBUTING.md](CONTRIBUTING.md). In short: a good entry is a real,
active project with a clear license, verified by whoever submits it, with an
honest note about whether it is worth your time. We verify licenses before
accepting an entry — "open" has to mean something.

*Seed edition verified 2026-12-10. Licenses and activity checked against each
project's repository on that date.*