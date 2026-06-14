# ePartsGlobal.com — B2C Storefront Rollout Plan

> **Status:** In development, pending approval
> **Last updated:** 2026-06-14
> **Owner:** Pete (channel/marketing strategy) · Dillon (infrastructure)
> **Decision of record:** [ADR 0058 — ePartsGlobal B2C storefront strategy](https://github.com/arcreactorco/company-docs/blob/main/decisions/0058-epartsglobal-b2c-storefront-strategy.md)

This is the **execution playbook** for launching epartsglobal.com as a
direct-to-consumer (B2C) automotive-electrical storefront. The *why* and the
locked decisions live in ADR 0058; this doc is the *how* and the *in-what-order*.
It is a living document — update it as phases complete and as the build-vs-buy
call (ADR 0058 §3, open) is made.

## TL;DR — the strategy in five lines

1. **B2C, not B2B.** chargingsystemsinc.com stays B2B; epartsglobal.com is the consumer channel.
2. **Specialist, not generalist.** We are THE charging-system store (starters, alternators, regulators, solenoids). We cannot out-Amazon Amazon or out-RockAuto RockAuto as a generalist.
3. **Fitment is the product.** YMME + interchange search, fed from ICC → PIM, is the conversion engine. Everything else is packaging.
4. **Launch narrow + perfect.** A few thousand pristine-data SKUs, not the whole catalog.
5. **SEO + Google Shopping are the whole acquisition job.** There is no sales team driving B2C — content authority and paid search are it.

---

## Phase 0 — Positioning & economics *(on paper, do now)*

No code. These decisions unblock everything downstream and are cheap to get
right now / expensive to retrofit later.

- [ ] **Confirm specialist positioning** (ADR 0058 §2) — charging-system depth over breadth.
- [ ] **Decide the direct-vs-marketplace pricing rule** (ADR 0058 §4). Proposed: price 5–8% below our own eBay/Amazon list, passing part of the saved ~12–15% marketplace fee to the buyer as the reason to buy direct. Protect MAP floor; cap at single-unit quantities to prevent arbitrage resale into our own listings.
- [ ] **Model unit economics honestly.** B2C AOV, return rate (electrical parts run high), freight (alternators are heavy), CS cost per order, blended CAC. This tells us whether paid acquisition can ever be profitable or whether we are SEO-or-bust. Output: a one-page contribution-margin model per hero SKU.
- [ ] **Build-vs-buy decision** (ADR 0058 §3, OPEN — needs Dillon co-sign). Custom headless on Vercel vs. Shopify. This gates all of Phase 2. Record the choice as a ratification comment on the ADR 0058 PR.

**Exit criteria:** ADR 0058 moves to Accepted; pricing rule and build platform are decided.

---

## Phase 1 — Catalog foundation *(parallel to Dillon's infra build)*

The real work. A B2C parts site is only as good as its fitment data.

- [ ] **Define the "launch-ready SKU" criteria** (see checklist below).
- [ ] **Select the launch cohort** — run the criteria against PIC's completeness
      dashboard. Target: the highest-velocity starters/alternators with complete
      data. Aim for quality over count (a clean 500–2,000 beats a messy 20k).
- [ ] **Verify fitment coverage** (ACES/PIES) for the cohort — see fitment checklist.
- [ ] **Confirm imagery** — at least one real product image per SKU (no placeholder/stock-only).
- [ ] **Confirm interchange cross-references** per SKU (reuse the existing
      interchange / alt-SKU model — the `-2/-3/-FBA` suffixes are alt-SKUs for
      the *same physical part*, not pack quantities; do not multiply price).
- [ ] **Apply the pricing rule** to the cohort in PIM before any SKU is published.

**Exit criteria:** a published-ready cohort exists in PIM with fitment + image +
interchange + direct price, all passing the launch-ready checklist.

---

## Phase 2 — MVP storefront *(build; platform per Phase 0 decision)*

Ruthless scope. Ship the conversion path, nothing else.

- [ ] **Vehicle selector** (Year → Make → Model → Engine) returning compatible SKUs.
- [ ] **Part-number / interchange search** — OEM #, competitor #, prior-purchase # → our SKU.
- [ ] **Category + product detail pages** with a clear fitment table and specs (amperage, etc.).
- [ ] **Cart + frictionless checkout** — guest checkout mandatory (forced account creation kills B2C conversion). Shop Pay / Apple Pay / PayPal / card.
- [ ] **Payments + tax** (Stripe + TaxJar/Avalara, or the platform-native equivalent if Shopify).
- [ ] **Mobile-first + fast** — Core Web Vitals are both a ranking factor and a conversion factor. Techs order from the bay on phones.
- [ ] **Fulfillment wired to Veeqo** (orders route through the existing allocation authority, ADR 0038).

**Exit criteria:** a real test order completes end-to-end — search → cart →
pay → tax → Veeqo fulfillment → confirmation.

---

## Phase 3 — Trust layer *(make-or-break for a new domain)*

On a brand-new domain with zero reviews, trust signals do more for conversion
than anything else. These are launch blockers, not post-launch polish.

- [ ] **Reviews infrastructure** live at launch (Judge.me / Yotpo or equiv.), even with zero reviews — collect from sale #1.
- [ ] **Warranty statement** — prominent, specific (e.g. "X-year / lifetime").
- [ ] **Returns policy** — dead simple, linked from every product page. The #1 question on an electrical part is "what if it's wrong?"
- [ ] **Secure-checkout / payment trust badges.**
- [ ] **Visible support contact** (phone + email).
- [ ] **Real product photography** (not just stock).

**Exit criteria:** a first-time visitor can answer "who are these people, what
if the part is wrong, and is checkout safe?" without leaving a product page.

---

## Phase 4 — Acquisition *(no sales team — this IS the job)*

- [ ] **SEO foundation (start day one, compounds for months):**
  - Indexable fitment / interchange / vehicle landing pages.
  - Schema.org `AutoPart` + ACES application structured data on every PDP.
  - Specialist content engine: troubleshooting guides ("battery vs. alternator?", "bad starter solenoid symptoms"), install notes. This is the top-of-funnel SEO + trust moat Amazon can't copy.
- [ ] **Google Merchant Center** account created + domain-verified for epartsglobal.com.
- [ ] **Google Shopping / Performance Max** feed live at launch — the vehicle-fitment filter is the primary acquisition surface for a specialist parts site.
- [ ] **Marketplace halo** — tasteful brand presence via our existing Amazon/eBay footprint, within marketplace ToS.
- [ ] **Email** — to our *own* CSI/account customer list only. Never scraped marketplace-buyer contacts (ToS + PII policy).

**Exit criteria:** organic pages indexing; a Shopping feed approved and serving;
first non-direct traffic converting.

---

## Phase 5 — Launch sequencing

Do **not** buy traffic into an unproven funnel.

1. [ ] **DNS cutover** — move apex + `www` off the old Shopify mapping to the new build *before* publishing catalog content (not a stealth cutover while the old mapping is live). Leave `privacy.epartsglobal.com` untouched.
2. [ ] **Soft launch** — site live, real test orders run through checkout/tax/Veeqo/returns.
3. [ ] **Let SEO index** — submit sitemap, confirm Google is crawling fitment pages.
4. [ ] **Then** turn on paid spend (Shopping/PMax).
5. [ ] **Measure** — track conversion rate, return rate, CAC, contribution margin against the Phase 0 model. Kill or scale spend based on real numbers.

---

## Catalog readiness snapshot *(live ICC/PIC query, 2026-06-14)*

Read-only scoping of `catalog.*` in Neon (`arcreactor` db). The single most
important finding: **structured YMME fitment data already exists** — it does not
have to be acquired from scratch, which is normally the hardest, most expensive
part of standing up a parts site.

**Catalog size:** 6,764 active SKUs total. Charging-system specialist core =
**5,692** (Alternator 2,590 · Starter 2,549 · Solenoid 544 · Regulator 9),
plus repair components (Pulley 307, Drive 302, Armature, etc.).

**Launch-ready funnel (5,692 hero SKUs):**

| Criterion | SKUs | % |
|---|---|---|
| Has ≥1 YMME fitment application (`catalog.applications`, 73k rows) | 3,614 | 63% |
| Has ≥1 product image (`catalog.images`, by SKU) | 2,987 | 52% |
| Has ≥1 interchange (`catalog.interchanges`, 90k rows) | 4,413 | 78% |
| **Launch-ready (fitment + image + interchange)** | **1,383** | **24%** |

Launch-ready split: **Starter 696 · Alternator 687.** That ~1,400-SKU cohort is
a ready-made Phase 1 launch set that already satisfies the core SKU criteria.

**The real gaps (not fitment):**
- **Product copy = 100% missing.** `short_description` and `long_description` are empty for every hero SKU; titles exist for 83%. Descriptions are an AI-generation / content project, gated on fitment + specs (which we have).
- **Images = 48% missing** on hero SKUs, and the `images.approved` flag is **unused** (0 approved) — so there's no human-reviewed image gate yet; "has an image" ≠ "has a good, approved image."
- **Price not in `catalog.products`** (`master_price` is null) — pricing lives in the ICC/PIM pricing layer, so this is a join, not a gap. The direct-channel pricing rule (Phase 0) operates there.
- **Data-quality noise:** ~150+ SKUs have price-like values ("79.9", "119.9") mis-mapped into `part_type` — clean before they pollute category nav/SEO.

**Implication for Phase 1:** the launch cohort is image- and copy-bound, not
fitment-bound. Sequence Phase 1 as: (1) take the 1,383 ready SKUs as the v1
target, (2) generate descriptions from fitment+specs, (3) close image gaps to
grow the cohort, (4) stand up an image-approval gate (wire the unused
`approved` flag). Fitment — the expensive part — is largely done.

## Checklists

### Launch-ready SKU criteria

A SKU may be published to epartsglobal.com only if **all** of:

- [ ] ≥1 row of structured YMME fitment data (ACES-compatible)
- [ ] ≥1 real product image (not placeholder / not stock-only)
- [ ] ≥1 interchange cross-reference (OEM or competitor part #)
- [ ] Spec fields populated (e.g. amperage, voltage, mounting) for the category
- [ ] Direct price set per the pricing rule, above MAP floor where MAP applies
- [ ] In stock / sourceable (live availability from ICC → Veeqo)

### Fitment-data checklist (per launch category)

- [ ] YMME coverage verified against a known sample of vehicles
- [ ] Interchange table indexed and searchable (not just stored)
- [ ] Structured data (Schema.org `AutoPart` + ACES) emitted on the PDP
- [ ] Fitment source is ICC → PIM → PIC (no separate fitment DB; stays in sync with eBay/Amazon listings)
- [ ] Wrong-fit edge cases reviewed (year-boundary engines, regional variants)

### Trust-layer checklist (launch blocker)

- [ ] Reviews provider integrated (collecting from sale #1)
- [ ] Warranty statement published + linked
- [ ] Returns policy published + linked from every PDP
- [ ] Support phone + email visible site-wide
- [ ] Payment / secure-checkout badges present
- [ ] Real product photography in place for the launch cohort

---

## Open dependencies (tracked in ADR 0058 §Open items)

| # | Item | Owner | Blocks |
|---|------|-------|--------|
| 1 | Build-vs-buy decision (Vercel custom vs Shopify) | Dillon co-sign | Phase 2 |
| 2 | DNS cutover off old Shopify mapping | Dillon | Phase 5 |
| 3 | Launch SKU selection via PIC completeness dashboard | Pete | Phase 1 |
| 4 | Google Merchant Center domain verification | Pete | Phase 4 |
| 5 | Pricing rule implemented in PIM | Pete/eng | Phase 1 |

---

## Related

- [ADR 0058](https://github.com/arcreactorco/company-docs/blob/main/decisions/0058-epartsglobal-b2c-storefront-strategy.md) — strategy decision of record
- [ADR 0029](https://github.com/arcreactorco/company-docs/blob/main/decisions/0029-gated-b2b-commerce-portal.md) — the B2B counterpart on chargingsystemsinc.com
- [ADR 0038](https://github.com/arcreactorco/company-docs/blob/main/decisions/0038-veeqo-routing-engine-as-allocation-authority.md) — Veeqo order routing (B2C orders route here)
- [ADR 0047](https://github.com/arcreactorco/company-docs/blob/main/decisions/0047-sas-launch-structure-dillon-principal-unlinked-from-csi.md) — SAS structural separation (Amazon-channel sibling strategy)
