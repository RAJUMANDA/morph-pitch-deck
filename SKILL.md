---
name: "morph-pitch-deck"
description: "Build investor- and grant-ready startup pitch decks (.pptx): pop-up intake, a content-first 13-section startup story with real data and validation, then logo colours, premium presenting styles, fast Morph and interactive animation."
---

# Premium Morph Pitch Deck (Startup → Investors, Grants, Corporates)

## PRIMARY GOAL (read first)

The deliverable is a **startup pitch that wins funding**. In 7–10 minutes an investor or grant committee must understand who the startup is, what problem it solves, why its solution works, how it makes money, how big it can get, what impact it creates and what it asks for. Design and Morph motion only make that story look premium. **A deck that looks animated but does not tell this startup's story with its real facts has failed**, however good the effects are.

Non-negotiable rules:
1. **Content before code.** Workflow steps 1–7 (intake, materials, extraction, gap check, validation, storyboard) come before any python-pptx code. The content storyboard (§2a) is a written table of headline + proof points for every slide; no deck code is written before it exists.
2. **Every slide headline is a takeaway sentence** about this startup ("Hill farmers lose 30% of the harvest within 48 hours"), never a bare label ("Problem"). The section name goes in small eyebrow text.
3. **Every content slide carries at least one startup-specific fact** (number, place, name, date, customer, result) from the user's data, with its source. Missing facts become amber placeholders and go in the gap list; never invent them and never fill a slide with generic text.
4. **All 13 sections, in order**, each with its required sub-content (§2, §2a). Never merge away or drop a section.
5. **An uploaded old deck is source material, not the output.** Rebuild it as the 13-section startup pitch (keep all its facts, fix the order, sharpen headlines, fill gaps). Only keep the user's slides and add transitions if they explicitly choose that in the Round 1a pop-up.
6. Speaker notes on every slide (60–100 words, pitch voice) unless the user declines.
7. Put the effort into the story and the numbers; use the helper code (§9–§9d) as-is for design and motion.
8. **Slide 1 is always animated** (§6).

The look follows premium Morph templates (PlacePlate-style): logo reveal, orbit rings, section markers, presenting patterns, growing charts, fast Morph and interactive animation. The result is a real **.pptx** with native Morph transitions.

Requests for this skill are for a PowerPoint with Morph, so the file format is named. Morph exists only in PowerPoint (Microsoft 365, 2019 or later; Mac and Windows), so **always deliver .pptx**, not a Slides artifact. In Google Slides or Keynote, Morph falls back to Fade. Mention this in one line when you deliver.

Also load the `pptx` skill's SKILL.md (Skill tool) before building, for the general python-pptx rules. This skill adds the design system, motion system and intake on top of it.

---

## 0. Workflow at a glance

1. **Intake pop-ups** (AskUserQuestion, rounds 1, 1b, 2, 3). Never start building before round 1 and the logo question are answered.
2. **Collect materials.** Ask for the **logo**, team photos, product photos/screenshots, old decks, business plan, financial sheets and annexure documents. Send the intake form (§1) for anything not in files.
3. **Extract** every uploaded file with `extract.py` (§2b, code in §9b) into a fact sheet with sources (file › slide). If an uploaded deck already contains a logo, use it.
4. **Gap check.** Compare the fact sheet with the intake form field by field. Send ONE message listing every missing ❌ and conflicting ⚠️ item, grouped by section. Wait for answers when the user is present. Never silently skip information.
5. **Validate** the numbers with `validate.py` (§2c) and resolve or flag every issue.
6. **Brand decision.** Palette from the logo or the sector library; one signature motif and one style preset (§6b).
7. **Content storyboard** (§2a): one row per slide — section · takeaway headline · 3–5 proof points with numbers and sources · visual · then layout (§7), presenting pattern (§6b) and motion signature (§6), never the same twice in a row. Show it to the user as the outline; wait for an OK when they are present. **No deck code before this table exists.**
8. **Build** with `morphkit.py` (§9), `morphstyles.py` (§9c) and `morphmotion.py` (§9d), slide by slide from the storyboard: the storyboard text goes on the slides, slide 1 gets the animated opening, Morph is fast, every slide gets its own motion signature.
9. **QA.** Render, inspect every slide, re-run hygiene and consistency checks on the final deck text.
10. **Deliver** the .pptx with SendUserFile (and into the user's folder if linked), plus a short **validation report** and placeholder list.

---

## 1. Intake: pop-up forms (mandatory, before any design work)

Use the **AskUserQuestion** tool. It shows a pop-up form with up to 4 questions per call and 2–4 options each, and the user can always type "Other". Ask the rounds in order. Skip any question the user already answered in their message. If AskUserQuestion is unavailable or the run is unattended, ask the same questions in plain text, or take sensible defaults and state them.

**Round 1: purpose and look**
| header | question | options |
|---|---|---|
| Pitch type | Who is this deck for? | Investors (VC/angel) · Incubator grant (RKVY-RAFTAAR / RIC) · Government / CSR grant · Corporate / competition |
| Stage | What stage is the startup at? | Idea / prototype · MVP with pilots · Early revenue · Scaling / growth |
| Sector | Which sector fits best? | Agritech / food / rural · Fintech / B2B SaaS / AI · Health / biotech / medtech · Climate / cleantech / EV |
| Look | Which visual direction? | Match my logo colours (Recommended) · Dark premium (night, glow) · Light clean corporate · Bold & vibrant |

**Round 1a: only when the user uploaded an existing deck**
| header | question | options |
|---|---|---|
| Your deck | What should I do with the deck you uploaded? | Rebuild it as a full startup pitch with my data (Recommended) · Keep my slides, only add Morph & animation |

Default (no answer): rebuild as the full 13-section startup pitch, using every fact from the uploaded deck.

**Round 1b: programme details** (only for incubator / government grant pitches)
| header | question | options |
|---|---|---|
| Programme | Which programme is this pitch for? | AIP – up to ₹25 L · AOP – up to ₹5 L · SOP – up to ₹4 L · Other scheme |
| Entity | What is the legal entity? | Private Limited · LLP · Partnership firm · Proprietorship / not yet registered |
| Women-led | Is the startup women-led (woman founder or majority women shareholding)? | Yes · No |
| Slot | How long is the pitch slot? | 7–10 min online (screen share) · 10–15 min in person · Longer investor meeting |

Use the answers: programme sets the grant ceiling in the fund table; women-led adds the guideline note (+10% in RKVY-RAFTAAR RIC); a 7–10 min online slot means 13–16 main slides, large type, details pushed to the annexure.

**Round 2: assets and impact**
| header | question | options |
|---|---|---|
| Logo | Can you upload the startup logo now? (PNG/SVG with transparent background is best) | Uploading logo now (Recommended) · No logo yet, create a wordmark |
| Content | How will you give the startup details? | Upload pitch doc / business plan · Fill the intake form in chat · Both |
| Impact | Who benefits socially? (multiSelect) | Farmers / rural communities · Public / citizens / communities · Women / youth / jobs · Environment / climate |
| Funding | Funds or grants received till date? | Grants received · Equity / angel raised · Both · None yet |

**Round 3: format details** (only if not already clear)
| header | question | options |
|---|---|---|
| Currency | Which currency for financials? | INR (₹ Lakh / Cr) · USD ($K / $M) · Both INR and USD |
| Extras | Add any of these? (multiSelect) | Speaker notes · Detailed financial table in annexure · Logo-reveal intro animation |
| Annexure | What goes in the annexure? (multiSelect) | Licenses / registrations · Certifications (ISO, DPIIT, etc.) · Patents / IP · Awards / LOIs / MoUs |
| Length | How long should the main deck be? | Standard 13–16 slides (Recommended) · Compact 13 slides · Detailed 18–22 slides |

After round 2, **if the logo is being uploaded, wait for the file** before you choose colours. Say: "Please attach your logo (PNG/SVG/JPG). I'll pull the brand colours from it." If team photos, product screenshots or annexure documents are available, ask for them in the same message.

### Content intake form (send as one message; the user can paste it back filled in)

```
STARTUP INTAKE FORM: fill what you have; I'll pull the rest from your files and ask only for gaps
1. INTRODUCTION: Company name (as registered) · Legal entity (Pvt Ltd / LLP / Partnership / Proprietorship) · Promoters with shareholding % (must total 100%) · Brand name · Registered address & area of operation · One-line business model (who · what · how you earn) · Founded / project start date · Tagline (≤8 words) · Website, email, phone
2. MANAGEMENT TEAM: Each member: name · role · qualification (degree, institute, year) · relevant experience · LinkedIn · photo. Advisors / mentors with institute. Total manpower (direct / indirect)
3. PROBLEM: Who suffers and where (state / district) · the pain · 2–3 numbers with source (title + year) · current alternatives and why they fail
4. SOLUTION & INNOVATION: What you built · how it works (3 steps) · what is NEW (process / product / technology) · validation: lab reports, field trials (crop, area, location, result), institutes that validated it · IP status (patent / trademark / copyright: filed or granted, number, date)
5. PRODUCT / SERVICE DEMO: Photos / screenshots / video · variants, pack sizes & MRP · top 3 revenue-generating products (share of sales) · product licences needed (FSSAI, AYUSH, GMP, BIS, organic, DGCA…)
6. BUSINESS MODEL: Revenue streams · price per unit / pack · unit economics per unit or order (cost lines + price + margin) · channel split (% B2B / D2C / marketplace) · current customers, LOIs, pre-orders
7. MARKET & COMPETITION: TAM · SAM · SOM with method and source · target segment & geography · 3–6 competitors with price / feature comparison · your edge
8. GO-TO-MARKET & MILESTONES: Phase plan with dates · channels & partners (FPOs, SHGs, distributors, institutions) · first focus (one product / one crop / one geography) · Quarter 1 and Quarter 2 deliverables (measurable)
9. FINANCIALS: Financial progress (manpower no., area of operation, start date, sales till date, last FY sales, profit/loss till date, profit/loss last FY, patent/trademark status) · year-wise sales & net profit for past FYs · 5-year projection (revenue, total cost, EBITDA / PAT, volume, key assumptions) · investment till date (own / others) · the ask and fund-utilisation table (head-wise Q1 / Q2 + owner's contribution)
10. SOCIAL IMPACT: Farmers impacted (number, location, FPO / SHG) · employment direct / indirect (now and in 2 years) · farmer benefit per commodity: your price vs mandi / competitor price, transport, net benefit ₹ and % · women / tribal / differently-abled inclusion · environment (waste diverted, CO₂, chemicals avoided) · SDGs
11. FUNDS, GRANTS & DECLARATION: Every grant / investment: source · scheme · amount · date · status (sanctioned / disbursed / completed) · Declaration: (a) director in any other company? (b) shareholder / partner in any other company? (c) any govt grant-in-aid taken? — Yes / No + details
12. ANNEXURE: Registrations & licences (Udyam, GST, FSSAI, trade licence, DPIIT, incorporation) with number + validity · certifications · patent / trademark filings · lab / validation reports · awards, MoUs, LOIs, media · operation photos
13. THANK YOU: Contact person · email · phone · website · social handles · closing line · references (sources used)
```

**Extraction path:** if the user uploads a business plan, old deck, PDF or spreadsheet, run the pipeline in §2b, fill the form yourself, and ask only for what's missing. Pull usable photos, the logo and certificate images out of the uploaded files.

**Gap check: never skip information.** After extraction, mark every field of the form ✅ found (with source file › slide), ⚠️ conflicting, or ❌ missing. Send ONE message listing all ❌ and ⚠️ items grouped by section (use AskUserQuestion where the answer is a choice). If the user is present, wait for the answers before building. If they want to go ahead anyway, build with amber placeholders. Never drop a section or a template field silently, never shorten a table to make it fit (move it to the annexure instead), and never hide missing data in speaker notes.

**Never invent facts or numbers.** Missing data goes in as a visible placeholder like `[₹ X Cr — add FY27 revenue]`, styled in amber (`#FFB020`) so it can't be missed. List every placeholder in the final message. Market sizes may be researched (WebSearch) if the user agrees. Cite the source on the slide in 9 pt muted text.

**Flag risks you notice** in the final message: expired licences, claims without proof (e.g. "certified organic" with no certificate), mismatches between the user's answers and their documents, and totals that don't add up.

**Privacy:** never show ID numbers (Aadhaar, PAN, bank details) on slides. Crop certificate thumbnails to the header area or blur those fields.

**Grant decks:** Social Impact (10) and Funds/Grants (11) are mandatory and carry more weight. Add beneficiary counts, SDG icons (as numbered tiles: "SDG 2 · Zero Hunger") and fund-utilisation splits. Indian grant schemes often seen include Startup India Seed Fund, BIRAC BIG, NIDHI-PRAYAS/EIR, state startup grants, CSR. Only show the schemes the user actually received.

---

## 2. Mandatory deck structure (follow this order exactly)

A section may span 1–3 slides (e.g. a logo-reveal plus cover, team > 4 people, several demo screens, many annexure docs), but the order never changes and none is skipped. If the user has no data for a section, keep the slide with placeholders. If they say "no grants yet", show "Bootstrapped / self-funded till date" plus the ask.

| # | Section | Must contain | Signature layout | Motion |
|---|---|---|---|---|
| 1 | **Introduction** | Logo, startup name, tagline, one-line pitch, pitch type & date, contact strip; optional "at a glance" stat slide | *Slide 1a (optional reveal):* tiny logo centred on soft neutral → *1b cover:* logo disc left inside glowing rings, name + tagline middle, hero photo in a rounded frame right | Animated opening on slide 1 (§6): rings zoom, logo pop, name word by word, one-liner drifts in, ask pill pops + pulses; 1a→1b Morph 1.1 s |
| 2 | **Management Team** | 3–6 people: photo (circle) or initials, name, role, 1-line credential; advisors optional | 2×2 or 1×4 cards with avatar circle | Cards rise in staggered |
| 3 | **Problem Statement** | 1 headline insight + 3–4 cards (hero word or big number + caption + source) | Tall cards named card0..2 | Morph from previous slide; cards fade-up 90 ms stagger |
| 4 | **Solution** | Statement + 3–4 benefit tiles, or a 3-step "How it works" | Same card grid as Problem with the same names, so the cards morph into the solution tiles | Cards stay, content swaps; number dots turn accent |
| 5 | **Product / Service Demo** | Photo or device mockup with real screenshots, 3–4 feature callouts, price chip | Image in a rounded frame with thin offset accent outline; dark price chip over the photo; feature list with accent bars | Fade-up; multiple screens slide horizontally via Morph (push-carousel) |
| 6 | **Business Model** | Revenue streams, pricing, unit economics, customer flow | Flow of 3 nodes with arrows (middle node outlined in accent) + 2×2 unit-economics tiles | Fade-up stagger |
| 7 | **Market Scope: TAM / SAM / SOM** | 3 values + definitions + source + target segment + edge line | Concentric bottom-aligned circles (TAM faintest → SOM solid accent) with values listed on the right | Circles scale up; values fade-up |
| 8 | **Go-to-Market Strategy** | Phased roadmap (3–4 phases), channels, partnerships, milestones | Horizontal timeline with node dots (phase 1 filled) + partnership strip | Fade-up; place the next slide's bars flat just below the slide edge so they rise into the financials |
| 9 | **5-Year Financial Projections** | Revenue bars (monthly Y1 or FY1–FY5), KPI tiles (revenue, cost, profit/margin, volume), 5-year strip, the ask + use-of-funds rings | Shape-built bars (`morph_bars`) + KPI tiles; second slide with year strip, "The Ask" card, `ring()` per fund bucket | Bars grow via Morph; rings and tiles fade-up |
| 10 | **Social Impact** | Beneficiaries, 3 impact metrics, SDG chips, a human photo if available | Photo in a rounded frame + big-number impact tiles + SDG pill chips | Fade-up |
| 11 | **Funds / Grants Received** | Cards: source, amount, date, status; total raised; current ask | 2×2 cards + "Raising now" strip | Cards rise in staggered |
| 12 | **Annexure** | Thumbnails of documents (licences, certifications, registrations, patents, MoUs) + issuer, number, date; chips for trademarks/awards | Cream document cards with top-cropped thumbnails + pill chips (amber outline for missing items) | Grid fade-up |
| 13 | **Thank You** | Closing line, contact person, email, phone, website, socials | **Bookend:** logo disc and rings centred (same !! names), "Thank You" 46 pt, ghost "Questions?" behind in a near-background colour | Morph 1.1 s; Ghost + drop signature, "Back to agenda" button |

**Persistent anchor:** from slide 2 onward the logo sits in a small disc top-left inside faint rings, named `!!logo`/`!!disc`/`!!ring0-2` on every slide. Section-opener slides (layout L1, §7) have a left column: huge section number ("01"–"13", ~104 pt, accent) named `!!secnum`, the title (30 pt) named `!!title`, and a one-line subtitle named `!!sub`. Other slides keep `!!secnum` as a small label beside the logo ("03 · Problem", 14 pt) so it still morphs, and use the rotating layouts in §7. Never build every slide on the same left-column layout.

**Required sub-content (incubator / RKVY-RAFTAAR format, used by the AFBIC Cohort-II decks):**
- 1 Introduction: company name, promoters with shareholding %, location, one-line business model, brand name.
- 4 Solution: a "What's new" line (the innovation) and a validation strip (trials, lab reports, institutes).
- 5 Product: visual graphics + description of product/services; top revenue products.
- 7 Market: TAM/SAM/SOM **and** competitor analysis / competitive advantage.
- 8 GTM: phases, channels, a "Focus" line (first product · crop · geography) and Q1/Q2 milestones with deliverables.
- 9 Financials (2–3 slides): financial progress fields · financial status table by FY (sales, net profit/loss, investment own/others, IPR) · 5-year projections · fund-utilisation table (heads × Q1/Q2 + owner's contribution + total).
- 10 Social impact: farmers impacted, employment direct/indirect, farmer-benefit table per commodity in ₹ and %.
- 11 Funds/grants received **and** the declaration of common shareholding & directorship (three Yes/No questions).
- 12 Annexure before 13 Thank You; references go on the last annexure slide.

---

## 2a. Pitch content playbook (what each slide must say)

Write the storyboard from this table. Each slide answers its question with the startup's own facts.

| # | Section | The question it answers | Headline formula (takeaway) | Must show | Typical gap to chase |
|---|---|---|---|---|---|
| 1 | Introduction | Who are you, in 10 seconds? | "[Brand] helps [customer] [outcome] by [how]" | name, logo, one-liner, location, stage, the ask (₹ amount + type) | no clear one-liner or ask |
| 2 | Team | Can this team execute? | "[N] founders with [X] years in [domain]" | each founder: role + why they fit this problem; advisors; key hire planned | credentials without relevance |
| 3 | Problem | Is the pain real, big and urgent? | "[Who] lose [quantified pain] because [cause]" | who and where, 2–3 numbers with sources, today's alternatives and why they fail | pain not quantified, no source |
| 4 | Solution | Why does this solve it better? | "[Product] cuts [pain] by [result] through [how]" | how it works in 3 steps, what is new, validation (trials, labs, institutes), IP/moat | innovation not stated |
| 5 | Product / demo | Does it exist and work? | "[MVP/product] is live with [usage / customers]" | real photos or screens, features → benefits, price, top revenue products, a customer quote | stock photos, no proof of use |
| 6 | Business model | How do you make money, profitably per unit? | "We earn [₹/unit] at [margin]% via [channels]" | revenue streams, price, unit economics (cost lines → margin), channel split, customers / LOIs | no unit economics |
| 7 | Market | Is it big enough, and why do you win? | "A ₹[SAM] market we enter through [beachhead]" | TAM/SAM/SOM with method and source, competitor table, our edge, why now | top-down only; no competitors |
| 8 | Go-to-market | How do you get customers? | "[Beachhead] first: [N] customers by [date] through [channel]" | focus (one product · crop · geography), channels & partners, phases with dates, Q1/Q2 milestones, traction so far | no dates, no focus |
| 9 | Financials (2–3 slides) | Is the plan believable, and what does the money do? | "₹[Y5 revenue] by FY[x], EBITDA-positive in FY[y]" | 5-year revenue/cost/profit + assumptions, actuals so far, the ask, use of funds (₹ and %), milestones it funds | projections without assumptions |
| 10 | Social impact | Who benefits, by how much? | "[N] farmers earn [₹/%] more" | beneficiaries count and location, income uplift ₹ and %, jobs (women), environment, SDGs, how measured | impact not quantified |
| 11 | Funds & grants | Who already backed you? | "₹[total] raised from [sources]" | each grant/investment: source, amount, date, status; declaration (grants) | missing dates/status |
| 12 | Annexure | Can the claims be verified? | "Registrations, certifications and proof" | licences with numbers and validity, certificates, IP, lab reports, MoUs, photos, references | unlabelled scans |
| 13 | Thank you | What do you want from us? | "Partner with us: [the ask]" | the ask restated, contact person, email, phone, website | no ask |

**Story arc**: hook (1) → pain (3) → answer (4–5) → money (6) → size (7) → path (8) → numbers (9) → impact (10) → proof (11–12) → ask (13). The ask appears three times: slide 1 (teaser), financials (use of funds), slide 13.

**Emphasis by audience**: investors weigh traction, market size, team and return; grant committees weigh innovation, validation, farmer impact, the fund-utilisation table and compliance (§2d).

**Storyboard format** (show it before building):

| Slide | Section | Headline (takeaway sentence) | Proof points (with source) | Visual | Layout · pattern · motion |
|---|---|---|---|---|---|
| 1 | Intro | Hills Shiitake brings hill-grown shiitake to metro kitchens in 24 h | Darjeeling · MVP selling · Seed ask ₹1.5 Cr (old deck p.1) | logo + product | L2 · logo reveal · Opening |

**Content scorecard** (QA and the delivery message): per slide — takeaway headline ✅/❌ · startup-specific fact ✅/❌ · source ✅/❌ · answers its question ✅/❌. Fix every ❌ or list it as a placeholder for the user.

## 2b. Extracting content from uploaded files

Run `extract.py` (§9b) on every PPTX/PDF: `python3 -I extract.py deck.pptx deck.md rendered.pdf` (render the PPTX first with LibreOffice so image-only slides can be OCR'd). For spreadsheets use openpyxl/pandas; for images, view them with Read.

Lessons from the Cohort-II decks (each happened):
- **Image-only slides.** Canva/Google exports are often pictures (one deck had 27 of 30 slides as images). `extract.py` flags them and OCRs the render. If tesseract is missing, view the rendered PNG with Read and transcribe.
- **Hidden numbers.** One deck kept TAM/SAM/SOM only in the speaker notes; others kept data in 3D pie charts python-pptx can't open. `extract.py` reads notes and chart XML.
- **Broken PDF fonts** produce garbage text; `extract.py` detects it and OCRs instead.
- **OCR mangles numbers** (₹ becomes "%" or "2", decimals vanish). Never use an OCR'd number that matters without a second source or the user's confirmation.
- **Duplicate slides** and template instruction text ("Example:", "Kindly specify if") are not content.
- Images: python-pptx `shape.image.blob` for decks, `pdfimages -png` for PDFs. Crop out personal ID numbers.

Write a fact sheet (`facts.json`): `[{section, field, value, unit, source: "file › slide N"}]`. Same field from two places with different values → a conflict for the gap message.

## 2c. Data validation (before building and again on the final deck)

Use `validate.py` (§9b). Every rule below caught a real error in a Cohort-II deck.

**Arithmetic**
- Fund-utilisation table (`check_fund_table`): rows add up to the Q1, Q2, grant, owner and total cells; Q1/Q2 split 50/50 unless the guideline says otherwise; owner's contribution ≥ 15% of the grant; each head within its suggested maximum (default Manpower 25%, Capital expenditure 40%, Working capital 30%, Marketing & trials 30%, Contingency 10% — confirm with the incubator's current format); grant ≤ programme limit (AIP ₹25 L, AOP ₹5 L, SOP ₹4 L). Seen: Q1 rows adding to ₹14.75 L under a "₹12.5 L" header; a total row of 12/8 when rows were 10/10; capital expenditure at 48%.
- Projections (`check_projection`): revenue − cost = profit every year; 5 years present (decks had 3 or 6); one year convention (FY vs calendar) in table and chart; price × volume uses the realistic average price after pack-size discounts; tax rate consistent.
- Unit economics: cost lines add to the total; margin = price − cost.
- Shareholding adds to 100% (`check_shares`).
- Farmer-benefit table (`check_benefit_row`): benefit = ours − alternative; % = benefit ÷ alternative; no % when the alternative is nil.
- Market (`check_market`): TAM ≥ SAM ≥ SOM; SOM between Year-5 revenue and ~20× it; one currency (convert USD and state the rate).

**Consistency across slides** (`consistency`): the same metric has the same value everywhere: last-FY sales, net profit, farmers engaged, employment, ask, start date, shareholding, legal entity. Seen: sales ₹92.35 L vs ₹92,65,760; "profit ₹30 L" vs a loss of ₹3.87 L; farmers 275 vs 300; an ask of ₹30 L against a ₹25 L limit; "Pvt Ltd" on the cover but GST as a proprietorship.

**Labels**: profit/loss ≠ investment; value of free samples ≠ sales; gross ≠ net profit; pre-revenue says "Pre-revenue", never blank.

**Plausibility (flag, don't change)**: revenue growth > 4× a year; Year 1 > 10× the current run-rate; milestone claims contradicting the projection table ("₹10 Cr by 2027" vs ₹1.8 Cr); impact counts far above operations; competitor tables where the startup ticks every box.

**Hygiene** (`hygiene`, `duplicate_contacts`): lorem ipsum, template instructions, AI artifacts ("[cite: 57]", "utm_source=chatgpt.com"), stock-photo credits, leftover Canva filler, misspellings (Lunch→Launch, form→from, gamil.com), the same phone/email under two people, slide counters that don't match ("09/10" on slide 8), Thank You before the annexure, Google Photos/Drive links used as content.

**Tone**: never describe a founder negatively; unverifiable superlatives ("India's first", "unicorn by 2027") need a source or softer wording.

**Fix policy**: fix spelling and formatting silently. For numbers, never choose a value yourself: ask which is right. If the user is away, use the most conservative, best-sourced value, mark it amber and list it. End with a short **validation report**: ✅ passed · 🔧 fixed · ❓ needs your input.

## 2d. How evaluators read these decks (RIC Cohort-II minutes)

- 7–10 minutes plus Q&A, often online via screen share: one idea per slide, large type, details in the annexure.
- Recommended when they saw revenue in the last quarter, measurable farmer impact, clear innovation and validated technology.
- Recurring remarks: focus on one product / one crop / one geography / one service first; name the top 3 revenue products; show impact on the home state's farmers; get the technology validated by at least 2 institutes; show a working MVP; Q1 must show significant progress (due diligence); 10% extra for women entrepreneurs; link to local GI-tagged produce where relevant.
- Rejected for "No innovation found" or unclear focus.
- So every grant deck gets: a "What's new" line (Solution), a validation strip (Product), a "Focus" line and measurable Q1/Q2 milestones (GTM), and quantified farmer benefit (Social impact).

---

## 3. Design language learned from the reference decks

Studied: the `Startup Pitch Deck.mp4` (Teal Orbit), `Nike Product ppt.mp4` (Diamond Anchor), `PP-46 Steel Blue` .pptx, and ~45 PlacePlate templates (Teal Orbit, Steel Blue, Obsidian Star, Red Forge, Green Signal, Crimson Diamond, Slate Clarity, Dark Gold, Cobalt Plan, Neumorphic Aqua, and others).

What makes them look **premium**:
- **One hero motif repeated everywhere** (rings, diamond, wheel, chevron). It's the thread the Morph pulls through the deck.
- **Restraint:** 1 brand accent + 1 light tint + neutrals. Brand colour is used on < 15% of the canvas. Big empty space.
- **Huge numerals** (96–140 pt) for section numbers and key stats; small, calm body text (12–14 pt).
- **Layered depth without drop shadows:** stacked translucent shapes (5–35% opacity), soft glow blobs, neumorphic discs. No heavy outlines and no clip-art.
- **Rounded geometry:** pills, rounded cards (corner radius about 7–8% of the short side), circles. One sharp diagonal or chevron for energy.
- **Bookends:** the intro and outro share the same composition.
- **Photos treated, not dumped:** cropped into rounded frames with a thin offset outline, or shown as a 20–40% background behind a colour panel.

### Pick ONE signature motif

| Motif | Seen in | Best for | Build recipe |
|---|---|---|---|
| **A. Orbit Rings** | Teal Orbit / Startup video | AI, SaaS, deeptech, fintech, agritech | Logo in a light disc, 3 concentric ovals in accent at 6/10/15% opacity, soft-edge glow behind. Rings are large on the cover, then shrink into the top-left anchor. |
| **B. Chevron Section Marker** | Startup video sections | Any investor deck | Two rounded pill bars crossed into an "X/‹" at the left edge (grey at 60%, plus a dark accent triangle) with a huge "01/02/03" beside it. Between sections, rotate the pills ±15° and swap the number. |
| **C. Rotating Wheel Navigator** | PP-46 Steel Blue | Grant decks, corporate, light themes | 4–6 pie or block-arc segments with icons forming a ring. The active section's segment is in accent and the others are grey (`#D9D9D9`/`#BFBFBF`). Each section slide rotates the wheel so the active segment is on top. Content card with an image overlapping its top edge and an "↗" chip. |
| **D. Diamond Anchor** | Nike video | Consumer product, D2C, hardware | Logo in a 45°-rotated rounded square with 2–3 offset translucent frames. A diagonal chevron splits the slide: white panel left, muted photo right at 25–40%. Product carousel cards slide sideways with frosted caption boxes; small translucent squares float as particles. |
| **E. Bold Corporate Blocks** | Red Forge, Green Signal | Logistics, manufacturing, agritech, B2B | Big colour blocks, giant numbers ("850+", "17 yrs"), pill tags with TAM values, black/white cards with one acid accent (lime `#9BD34B` or red `#C8102E`), concentric-circle market chart. |

Default mapping: AI/SaaS/fintech → A (+B for sections) · agritech/social/grant → A-dark-green, C or E-green · corporate/industrial → E-red · consumer/hardware → D. If the user picked "Match my logo" or "best colours", keep the motif mapping but recolour it with the logo palette.

---

## 4. Colour system

### 4a. From the logo (preferred whenever a logo is available)
1. `logo_palette(path)` returns the dominant non-neutral colours (neutrals and near-duplicates are removed).
2. `derive_palette(primary, mode)` builds the full system: `bg, bg2, card, ink, muted, line, accent, accent2 (tint), pop, pop2 (analogous ±30° for chart series)`. If the derived background looks muddy (e.g. a yellow-green logo gives olive), hand-pick a cleaner background in the same family (e.g. forest `#0D1A13 → #1B3527`) and keep the logo colour as the accent.
3. Mode: if the logo is dark or monochrome, or the user chose "Dark premium", use `dark`. If they chose "Light clean corporate", use `light`.
4. If the logo has 2 strong colours, use the second as `pop` (charts, highlights) instead of the derived analogous colour.
5. Monochrome or black logo: use the grayscale ladder (`#111111 #3A3A3A #BDBDBD #F5F5F5`) plus ONE accent from the sector palette below (the Nike deck pattern).
6. Place the logo on a light disc (match the logo's own background colour) on dark themes, so the original logo colours stay readable. Never recolour the user's logo. Round badge logos can be masked to a circle with PIL.

### 4b. Sector palette library (when there's no logo, or as the accent source)
| Theme | bg → bg2 (gradient 135°) | accent | accent2 / pop | ink / muted | Mood |
|---|---|---|---|---|---|
| Teal Orbit (AI/SaaS) | `#0B1418 → #123A3F` | `#00A896` | `#7FE3D4` / `#3B9DDC` | `#FFFFFF` / `#9FB3B8` | tech, calm confidence |
| Steel Blue Clarity (enterprise, grant) | `#F4F8FC → #E3EEF9` | `#1F5FA8` | `#4A90E2` / `#A9CBEF` | `#0E2841` / `#5B6B7F` | trustworthy, institutional |
| Green Signal (agritech, rural) | `#FFFFFF → #F3F7EE` + black blocks `#0F1A12` | `#2E7D32` | `#9BD34B` / `#C8A165` (earth) | `#0F1A12` / `#5E6B5F` | growth, land, farmers |
| Forest Lime (agritech, dark premium) | `#0D1A13 → #1B3527` | `#BECE46` | `#E3EAA8` / `#C8A165` | `#FFFFFF` / `#A8B8AD` | natural, premium, investor-grade |
| Red Forge (logistics, industrial) | `#FFFFFF` + blocks `#C8102E → #7A0A1C` | `#C8102E` | `#FF4D5E` / `#1C1C1E` | `#1C1C1E` / `#6B6B6B` | strength, scale |
| Obsidian Gold (fintech, wealth) | `#0A0A0B → #1A1712` | `#D4AF37` | `#F1E3B3` / `#8C7A4A` | `#FFFFFF` / `#8C8578` | luxury, premium finance |
| Aqua Care (health, medtech) | `#F2FBFC → #DDF3F5` | `#0E7C86` | `#36C2CE` / `#FF7A6B` | `#0B2E33` / `#55747A` | clinical, caring |
| Violet Prism (edtech, creator) | `#140F2D → #2A1F5C` | `#8B5CF6` | `#C4B5FD` / `#F59E0B` | `#FFFFFF` / `#A79FC9` | imaginative, youthful |
| Emerald Energy (climate, EV) | `#04211A → #0B3D2E` | `#10B981` | `#A7F3D0` / `#FACC15` | `#FFFFFF` / `#8FB8A8` | clean, optimistic |
| Coral Pop (D2C, consumer) | `#FFF7F3 → #FFE8DE` | `#FF5A36` | `#FFB703` / `#1F1A17` | `#1F1A17` / `#7A6A63` | energetic, friendly |
| Mono Diamond (brand-led) | `#F5F5F5 / #3A3A3A / #111111` | one product colour | its tint | `#111111` / `#7A7A7A` | editorial, iconic |

### 4c. Gradient recipes
- **Background:** linear 135°, `bg → bg2`. Keep the luminance difference subtle.
- **Aurora glow:** 1–3 large ovals (6–9 in) in `accent`/`pop` at 10–25% opacity with `soft_edge(…, 80–100 pt)`, partly off-canvas, behind content.
- **Accent pill / button:** 0°, `accent → accent2`, dark text if contrast ≥ 4.5.
- **Bars:** vertical, `accent` (base) → `accent2` (top).
- **Photo overlay:** solid `bg` at 55–70% over an image, for text on photos.

### 4d. Contrast rules (check with `contrast()`)
Body text needs ≥ 4.5:1 against its background, and large text (≥ 24 pt bold) needs ≥ 3:1. In **light** mode `accent2` is a fill tint only. Use `accent` or `ink` for text there. Placeholder amber `#FFB020` works as text on dark; on light backgrounds put it on a dark chip.

---

## 5. Typography and grid
- Fonts: **Poppins** (headings, Bold) + **Inter** (body). Fallbacks are Montserrat / Segoe UI. Mention in delivery that installing Poppins and Inter (free, Google Fonts) gives the intended look.
- Scale: section number 96–120 pt · slide title 30–40 pt · hero stat 24–48 pt · card heading 16–21 pt · body 14–16 pt (never below 12 pt) · source/footnote 10 pt. Decks are often shown over screen share, so anything smaller is unreadable.
- Tables on a main slide: at most 6 rows × 6 columns at ≥ 12 pt, our row/column highlighted in accent. Larger tables go to the annexure with a summary on the main slide.
- Canvas 13.333 × 7.5 in (16:9). Margins 0.6 in. Left column 0.6–4.9 in for section number/title/subtitle; content zone 5.3–12.75 in.
- Body text: at most 3–4 lines per card and about 40–60 words per slide on content slides. Numbers do the talking.
- Never write marketing claims the source doesn't support; soften medical/health claims.

---

## 6. Motion system (fast Morph, animated opening, varied and interactive animation)

Tested feedback: 1.2–2 s Morphs felt slow, the same fade-up on every slide felt repetitive, and slide 1 was static. Use `morphmotion.py` (§9d). Motion serves the story (PRIMARY GOAL); it never replaces content.

**Slide 1 is always animated.** Give it `transition(s1, "fade", 600)` (or `"zoom"`) so it animates in when the show starts, plus an automatic `Motion` build of at least 4 effects within ~1.6 s: background rings `zoom`/`circle` cascade → logo `pop` → startup name `words` → one-liner `drift_r` or `typewriter` → the ask pill `pop` + `pulse` (repeat 2). If the deck starts with a separate logo-intro slide, that slide animates too (logo `pop`, rings `zoom`) and uses `auto_advance(s1, 1400)` to play into the cover.

**Morph basics**
- Call `morph(slide, speed)` on every slide except the first. Speeds: `"hero"` 1.1 s (logo → cover, outro) · `"section"` 0.9 s (new section) · `"content"` 0.7 s (inside a section) · `"micro"` 0.5 s (only a tab, dot or highlight moves). Never longer than 1.1 s. Option `"byWord"` when the title text changes; `"byChar"` when one word or number turns into another.
- Morph pairs objects by **name**. Give anything that should glide, resize, recolour or rotate the same `!!key` on consecutive slides with `morph_name(shape, "key")`. Objects with no partner fade in or out automatically.
- Use matching shape types (an oval stays an oval) for the cleanest morph. Text morphs between text boxes with the same `!!` name.
- Keep z-order consistent: add the disc *before* the logo on every slide, or the disc will cover the logo.
- To make something **grow** (bars, rings, circles, accent lines), build a "before" state where it's tiny or zero (0.02 in, pct = 0.001) and an "after" slide at full size. The "before" state can sit just below the bottom edge of the previous slide (y = 7.6 in) so no extra slide is needed.
- To make something **slide in from off-canvas** (carousel, panels), place it outside the slide edges on the previous slide, with the same name.
- Rotation morphs: set `shape.rotation = 15` on the next slide to swing chevrons, diamonds and wheels.

**More Morph choreography** (morphmotion)
- `push(prev, next, "left"|"right"|"up"|"down")`: pan. The previous slide's content slides out, the new content slides in; shared `!!` anchors stay put. Call it after both slides are built and before `Motion.build()`. Shapes with an entrance effect don't pan in; they build afterwards.
- `carry(shape, src, dst, dx, dy, scale, rot)`: copy a partner onto another slide, off-canvas or at another size (product photo flying from a thumbnail to full size; cards leaving off the edge).
- `zoom_into(prev, shape, next, scale=6)`: the camera flies into a card or photo.
- `transition(slide, "push"|"wipe"|"split"|"zoom"|"fade", dur, dir)`: non-Morph transition for slide 1 and at most 1–2 deliberate breaks.

**Animation library** (`m = Motion(slide)` … `m.build()`; real PowerPoint preset IDs, editable in the Animation Pane)
- Entrances: `fade`, `rise`, `sink`, `drift_l`, `drift_r`, `fly_left/right/top/bottom`, `zoom`, `pop`, `grow_turn`, `swivel` (card flip), `drop` (falls and bounces), `wipe_left`, `wipe_up`, `wipe_down`, `split`, `wheel`, `circle`, `dissolve`, `unfold` (grows from its left edge: bars, lines), `rise_up` (grows from the bottom: columns), `typewriter` (letters), `words` (word by word).
- Emphasis: `pulse`, `grow`, `spin`, `teeter`, `dim` / `undim`, `recolor`, `textcolor`. Exits: `fade_out`, `disappear`, `zoom_out`, `sink_out`.
- Count-up numbers: `frames = counter(slide, 68, x, y, w, h, fmt="{:.0f}%", text_fn=..., bg=<colour behind>)` then `m.count_up(frames, start, total=900)`.
- Timing: entrances 300–550 ms, stagger 70–120 ms, build done ~1.5 s after the Morph; emphasis 400–600 ms; typewriter only on one short line. Animate content, never anchors (logo frame, `!!title`), except on slide 1.

**Motion signature per slide**: one per slide, never the same on two consecutive slides, at least 6 per deck.

| Signature | Recipe | Good for |
|---|---|---|
| Opening | rings `zoom`, logo `pop`, name `words`, one-liner `drift_r`, ask pill `pop` + `pulse` | slide 1 (always) |
| Statement | title `words`, subtitle `drift_r`, CTA `pop` + `pulse` | mission, the ask |
| Pop grid | tiles `drop` / `pop` cascade, text `fade` 300 ms later | agenda, bento |
| Side drift | cards `drift_r` cascade, hero stat `count_up` | problem, comparisons |
| Draw line | line `wipe_left`, dots `pop` + cards `rise`/`sink` in rhythm | process, timeline, GTM |
| Callouts | product photo carried in, connector lines `wipe_left`, labels `drift_l/r` | product demo |
| Rings | rings `wheel` / `circle`, one level per click | TAM / SAM / SOM |
| Grow data | columns `rise_up` or bars `unfold`, values `sink`, total `count_up`, key bar `pulse` | financials, use of funds |
| Flip cards | photos `swivel`, names `rise`, bios on click | team, product range |
| Counters | 2–3 `count_up` together, underline `unfold` | impact, traction |
| Pan | `push(prev, next)` + light entrances | section changes |
| Ghost + drop | ghost word `sink`, logo `drop`, contact `typewriter`, back button `pop` + `pulse` | thank you |

**Interactivity** (Slide Show / F5; say so when delivering)
- Clickable agenda: `link(tile, section_slide)` on every agenda tile or tab (card and its text box) and a "↩ Back to agenda" pill on the last slide. Set links after all target slides exist.
- Click-to-reveal: `m.on(card).add(detail, "unfold").add(text, "fade", at=200)` then `m.main()` (problem cards, team bios, features, pricing). Also add the same reveals as presenter clicks (`m.click()`) so a clicker or keyboard works too.
- Click builds (`m.click()`): only on storytelling slides (problem, market, milestones), max 3–4 per slide; for a 7–10 min online grant pitch only on problem and market.
- Attention cue: `pulse` with `repeat=2` on the clickable element or key number ~1.5 s after the build, plus a small "Click a card to reveal" hint.

---

## 6b. Presenting patterns and style presets (from 42 PlacePlate preview videos)

PlacePlate templates are built from repeatable Morph *patterns*, coded in `morphstyles.py` (§9c) as **state builders**: call the same function on consecutive slides with the same `key` and a different state, and Morph animates between them. Use 4–6 patterns per deck, one style preset, never the same pattern on two consecutive slides. Choose the pattern that best shows the slide's content (§2a), not the other way round.

| Pattern | Function | States / how to use | Best for |
|---|---|---|---|
| Logo reveal | `logo_frame(s, S, logo, state, kind)` | `tiny` → `big` → `left` (cover) → `anchor` (every slide) → `outro`; kind ring / diamond / squircle | intro, outro, persistent anchor |
| Circle wipe | `circle_wipe(s, S, state, origin)` | `start` on slide N (off-canvas), `full` on N+1 → dark slide | light ↔ dark section change |
| Panel slide | `panel(s, S, state, side)` | `off` → `on` (half) → `full` | new section, dark stats slide |
| Tiles → tab bar | `tiles()` then `tabbar(..., active)` (same key) | agenda tiles shrink into a progress bar; active pill in accent | agenda + navigation |
| Rotary agenda | `rotary(s, S, labels, active)` | labels on an arc; the dial turns to the active item | agenda, section openers |
| Segment wheel | `wheel(s, S, n, active, icons)` | ring segments rotate; active segment in accent | grant decks, 4–6 sections |
| Accordion carousel | `accordion(s, S, items, active, imgs)` | active card expands with photo + text, others collapse and slide left | product features, services |
| Vertical stack | `vstack(s, S, items, active)` | rows scroll up, active row centred | traction numbers, milestones |
| Card stack | `card_stack(s, S, cards, front)` | front card drops away, next comes forward | revenue streams, business model |
| Dot timeline | `dot_timeline(s, S, nodes, active)` | glow dot travels to the next node; card under it | GTM phases, Q1/Q2 milestones |
| Stepper | `stepper(s, S, steps)` | vertical numbered steps, alternating light/dark cards | how it works |
| Radial callouts | `radial(s, S, center, items)` | centre statement with 4–6 cards around | why now, ecosystem |
| Bars grow | `hbars(..., grow=False)` then `grow=True`; `morph_bars()` for columns | bars grow from zero | use of funds, financials |
| Team spotlight | `spotlight(s, S, people, active, imgs)` | active portrait large, others thumbnails | team |
| Ghost word | `ghost_word(s, S, word)` | giant translucent word behind content | section openers, thank you |
| Tilt swing | `tilt(shape, 'in')` on N, straight on N+1 | card swings in and straightens | quotes, single feature |
| Hero travel | `photo(..., name='hero')` at a new size/position each slide | the product moves and scales across slides | product demo |
| Light/dark flip | alternate `S` and `D = dict(S, bg=S['dark'], ink='#FFFFFF', muted='#A3A3A3', card='#1C1C1C')` | background alternates between sections | rhythm in long decks |

**Style presets** (`STYLES`); pick one from the sector/logo, then let logo colours override it with `style_from_palette(P, base)`:

| Preset | Look | Fits |
|---|---|---|
| `mono_lime` | off-white + black + lime, solid cards with soft shadow | SaaS, AI, modern investor decks |
| `dark_luxe` | charcoal + gold, light beams | fintech, premium |
| `glass` | violet gradient + frosted cards, colour mesh | consumer, wellness, edtech |
| `neumorphic` | soft pale blue, embossed cards | health, grant / academic |
| `cinematic` | black + red vignette | media, D2C, bold brands |
| `mesh_pastel` | white with pastel blobs, light glass | company profile, B2B services |
| `forest_lime` | forest green + lime, faint grid | agritech, food, rural impact |

**Editable like PlacePlate templates**: call `apply_theme(prs, S)` last, so *Design › Variants › Colors* (or changing Accent 1) recolours the whole deck. Missing photos: `placeholder_image()` inserted as a real picture (right-click › *Change Picture* keeps crop, corners and Morph name). Every Morph partner has a unique `!!` name per slide.

## 7. Slide recipes (coordinates in inches, 13.333 × 7.5)

### Layout library and rotation (inside the chosen motif)
The left-column layout is for **section openers** only. Content slides rotate through the layouts below: never the same layout on two consecutive slides, and at least 6 different layouts in a 15-slide deck. Every layout keeps the persistent anchors and the palette, so the deck still reads as one PlacePlate-style system.

| ID | Layout | Use for |
|---|---|---|
| L1 | Section opener: left column number + title, content right | first slide of a section |
| L2 | Hero statement: one huge number or sentence centred, small caption, lots of space | problem headline, total raised, the ask |
| L3 | Split photo: photo bleeding off one edge (50–60% width, rounded inner corner), text opposite | product, social impact, founder |
| L4 | Card row: 3–4 tall cards | problem → solution morph, features |
| L5 | Bento grid: one big tile + 3–4 smaller tiles of mixed sizes | snapshot, impact metrics, unit economics |
| L6 | Comparison table: styled, max 6×6, our column in accent | competitors, farmer-benefit table |
| L7 | Orbit / concentric circles | TAM-SAM-SOM, ecosystem, value chain |
| L8 | Timeline: line with nodes, active node in accent | GTM phases, Q1/Q2 milestones, journey |
| L9 | Chart + KPI rail: morph bars or native chart, KPI tiles in a vertical rail | financials |
| L10 | Flow: 3–5 nodes with arrows | business model, process, supply chain |
| L11 | Wheel navigator (motif C) | agenda, section transitions |
| L12 | Document wall: cream cards with thumbnails + chips | annexure |
| L13 | Quote: large quote marks + photo circle | farmer or customer voice |
| L14 | Full-bleed photo with 60–70% colour overlay and one line | section break, mission |

In the storyboard, write a table: slide → layout → anchors that morph. Check the rotation rule before building.

- **Cover:** rings d = 9.0 / 6.5 / 4.5 centred at (2.55, 3.75), disc d = 3.0, logo 0.9 × disc · kicker "INVESTOR PITCH · YEAR" 12 pt accent at (5.55, 1.55) · name 38 pt two lines at (5.5, 2.0) · tagline 14.5 pt muted · gradient pill with location/year · hero photo 3.0 × 6.0 at (9.75, 0.75) with offset outline.
- **Section slide:** rings d = 4.6 / 3.3 / 2.2 centred at (0.95, 0.95), disc d = 1.15 · `!!secnum` at (0.6, 2.25) 104 pt · `!!title` at (0.62, 3.85) 30 pt · `!!sub` at (0.64, 5.05) 13.5 pt muted · content zone x ≥ 5.3.
- **Stat grid:** 3 × 2 cards 2.3 × 2.5 at x = 5.3 + i·2.5, y = 1.0 / 3.75 · number 21–30 pt accent · label 14 pt bold · caption 11.5 pt muted.
- **Three cards (problem/solution):** w = 2.3, h = 4.6, x = 5.3 + i·2.5, y = 1.0 · number dot 0.6 · heading 21 pt · body 13.5 pt.
- **TAM/SAM/SOM:** circles bottom-aligned at y ≈ 6.15, centre x ≈ 7.7, d = 5.4 / 3.7 / 2.0, opacity 18 / 35 / 100% · values at x = 10.7.
- **Financials:** `morph_bars` area (5.4, 1.5, 4.9 × 4.2) · KPI tiles 2.1 × 1.2 at x = 10.65.
- **Ask + use of funds:** year strip of 6 cards 1.12 × 1.45 · "The Ask" card 3.0 × 3.6 with accent outline · `ring()` d = 0.5 per bucket at x ≈ 8.9 with label to the right.
- **Annexure:** cream cards 1.38 × 3.25 (5 across) with top-cropped thumbnails · pill chips below, amber outline for missing items.
- **Thank you:** anchors centred at (6.67, 2.75), rings 7.5 / 5.4 / 3.8, disc 2.3 · "Thank You" 46 pt at y = 4.45 · contact lines below · ghost "Questions?" 150 pt in a near-background colour behind.

Images: use only the user's photos, screenshots and documents. Don't download photos of real people from the web. For missing team photos, use initials in an accent-outlined circle. For missing product shots, use a labelled rounded placeholder frame "Add product screenshot". Crop photos to fill frames (centre crop) and round the corners via `pic.auto_shape_type = MSO_SHAPE.ROUNDED_RECTANGLE`.

---

## 8. Build steps
1. Get the helper files. If this chat is linked to the user's computer and `D:\Morph PPT Skills Business\Skill Build\tools\` exists, stage `morphkit.py`, `morphstyles.py`, `morphmotion.py`, `extract.py`, `validate.py` and `motioncheck.py` from there instead of retyping them. Otherwise write them verbatim from §9–§9d. Use them as-is.
2. Copy the user's uploads (logo, photos, docs) into the working directory. Extract images from uploaded decks with python-pptx (`shape.image.blob`). Convert SVG logos to PNG. Trim transparent borders.
3. Palette: `pal = logo_palette("logo.png")` → `P = derive_palette(pal[0], mode)` (or a hand-tuned palette in the same family). Print it and check the contrasts.
4. Write `build_deck.py`: helpers `photo()`, `section()`, `card()`, `ph()` (amber placeholder), then one block per section, sharing the palette `P` and the anchor names.
5. Speaker notes (if requested): `slide.notes_slide.notes_text_frame.text = "..."`, 50–100 words per slide in a pitch voice; placeholders in brackets.
6. Build every slide from its storyboard row: headline, proof points and visual first, then the presenting pattern (§6b) with the style preset, then motion: slide 1 gets `transition(...)` + the Opening signature; every other slide gets `morph(slide, speed)` and one `Motion(slide)` with its signature; `m.build()` last (after `push`/`carry`). Missing photos: `placeholder_image()`.
7. Set agenda links, call `apply_theme(prs, S)`, then save as `<StartupName>_Pitch_Deck.pptx` and run `motioncheck.py` (§9d).

---

## 9. morphkit.py (write this file verbatim, then import it)

```python
"""morphkit — helpers for premium Morph pitch decks with python-pptx."""
from copy import deepcopy
from lxml import etree
from pptx import Presentation
from pptx.util import Inches, Pt, Emu
from pptx.dml.color import RGBColor
from pptx.enum.shapes import MSO_SHAPE
from pptx.enum.text import PP_ALIGN, MSO_ANCHOR
from pptx.oxml.ns import qn

W, H = Inches(13.333), Inches(7.5)
NS_P = "http://schemas.openxmlformats.org/presentationml/2006/main"
NS_A = "http://schemas.openxmlformats.org/drawingml/2006/main"


def rgb(h):
    h = h.lstrip("#")
    return RGBColor(int(h[0:2], 16), int(h[2:4], 16), int(h[4:6], 16))


def new_deck():
    prs = Presentation()
    prs.slide_width, prs.slide_height = W, H
    return prs


def blank(prs, bg="#FFFFFF"):
    s = prs.slides.add_slide(prs.slide_layouts[6])
    fill = s.background.fill
    if isinstance(bg, tuple):
        gradient(fill, bg[0], bg[1], bg[2] if len(bg) > 2 else 90)
    else:
        fill.solid(); fill.fore_color.rgb = rgb(bg)
    return s


def gradient(fill, c1, c2, angle=90):
    fill.gradient(); fill.gradient_angle = angle
    st = fill.gradient_stops
    st[0].color.rgb, st[0].position = rgb(c1), 0.0
    st[1].color.rgb, st[1].position = rgb(c2), 1.0


def alpha(shape, pct):
    """Set fill transparency: pct = opacity 0-100 (e.g. 8 for a ghost ring)."""
    sf = shape.fill._xPr.find(qn("a:solidFill"))
    clr = sf[0]
    for a in clr.findall(qn("a:alpha")):
        clr.remove(a)
    el = etree.SubElement(clr, qn("a:alpha")); el.set("val", str(int(pct * 1000)))


def shape(slide, kind, x, y, w, h, fill=None, line=None, radius=None, name=None, grad=None):
    """kind: MSO_SHAPE.*; x,y,w,h in inches; radius 0-0.5 for rounded rects."""
    sh = slide.shapes.add_shape(kind, Inches(x), Inches(y), Inches(w), Inches(h))
    if grad:
        gradient(sh.fill, *grad)
    elif fill:
        sh.fill.solid(); sh.fill.fore_color.rgb = rgb(fill)
    else:
        sh.fill.background()
    if line:
        sh.line.color.rgb = rgb(line[0]); sh.line.width = Pt(line[1])
    else:
        sh.line.fill.background()
    if radius is not None and len(sh.adjustments):
        sh.adjustments[0] = radius
    sh.shadow.inherit = False
    if name:
        morph_name(sh, name)
    return sh


def text(slide, s, x, y, w, h, size=18, color="#FFFFFF", bold=False, font="Poppins",
         align="l", anchor="t", name=None, spacing=1.0):
    tb = slide.shapes.add_textbox(Inches(x), Inches(y), Inches(w), Inches(h))
    tf = tb.text_frame; tf.word_wrap = True
    tf.margin_left = tf.margin_right = tf.margin_top = tf.margin_bottom = 0
    tf.vertical_anchor = {"t": MSO_ANCHOR.TOP, "m": MSO_ANCHOR.MIDDLE, "b": MSO_ANCHOR.BOTTOM}[anchor]
    for i, line in enumerate(s.split("\n")):
        p = tf.paragraphs[0] if i == 0 else tf.add_paragraph()
        p.alignment = {"l": PP_ALIGN.LEFT, "c": PP_ALIGN.CENTER, "r": PP_ALIGN.RIGHT}[align]
        p.line_spacing = spacing
        r = p.add_run(); r.text = line
        r.font.size, r.font.bold, r.font.name = Pt(size), bold, font
        r.font.color.rgb = rgb(color)
    if name:
        morph_name(tb, name)
    return tb


def morph_name(sh, key):
    """Give a shape the same '!!key' name on consecutive slides so Morph pairs them."""
    sh._element.xpath("./*[1]/p:cNvPr")[0].set("name", "!!" + key)
    return sh


_MORPH = (
    '<mc:AlternateContent xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006">'
    '<mc:Choice xmlns:p159="http://schemas.microsoft.com/office/powerpoint/2015/09/main" Requires="p159">'
    '<p:transition xmlns:p="%s" spd="slow" xmlns:p14="http://schemas.microsoft.com/office/powerpoint/2010/main" p14:dur="{dur}">'
    '<p159:morph option="{opt}"/></p:transition></mc:Choice>'
    '<mc:Fallback><p:transition xmlns:p="%s" spd="slow"><p:fade/></p:transition></mc:Fallback>'
    '</mc:AlternateContent>' % (NS_P, NS_P)
)


def add_morph(slide, dur=700, option="byObject"):  # prefer morphmotion.morph(slide, speed)
    """Morph transition into this slide. option: byObject | byWord | byChar."""
    sld = slide._element
    for old in sld.findall("{http://schemas.openxmlformats.org/markup-compatibility/2006}AlternateContent"):
        sld.remove(old)
    el = etree.fromstring(_MORPH.format(dur=dur, opt=option))
    timing = sld.find(qn("p:timing"))
    if timing is not None:
        timing.addprevious(el)
    else:
        ext = sld.find(qn("p:extLst"))
        (ext.addprevious(el) if ext is not None else sld.append(el))


def fade_up(shapes, slide, start=300, stagger=150, dur=600, rise=0.035, dx=0.0):
    """Entrance animation (auto, after the Morph lands): fade + short decelerated rise."""
    sld = slide._element
    old = sld.find(qn("p:timing"))
    if old is not None:
        sld.remove(old)
    ids = iter(range(3, 10000))
    pars = []
    for i, sh in enumerate(shapes):
        spid, d = sh.shape_id, start + i * stagger
        a, b, c, e = next(ids), next(ids), next(ids), next(ids)
        pars.append(f'''
<p:par><p:cTn id="{a}" presetID="10" presetClass="entr" presetSubtype="0" fill="hold" grpId="0" nodeType="withEffect">
 <p:stCondLst><p:cond delay="{d}"/></p:stCondLst><p:childTnLst>
 <p:set><p:cBhvr><p:cTn id="{b}" dur="1" fill="hold"><p:stCondLst><p:cond delay="0"/></p:stCondLst></p:cTn>
  <p:tgtEl><p:spTgt spid="{spid}"/></p:tgtEl><p:attrNameLst><p:attrName>style.visibility</p:attrName></p:attrNameLst></p:cBhvr>
  <p:to><p:strVal val="visible"/></p:to></p:set>
 <p:animEffect transition="in" filter="fade"><p:cBhvr><p:cTn id="{c}" dur="{dur}"/><p:tgtEl><p:spTgt spid="{spid}"/></p:tgtEl></p:cBhvr></p:animEffect>
 </p:childTnLst></p:cTn></p:par>
<p:par><p:cTn id="{e}" presetID="42" presetClass="path" presetSubtype="0" decel="100000" fill="hold" grpId="1" nodeType="withEffect">
 <p:stCondLst><p:cond delay="{d}"/></p:stCondLst><p:childTnLst>
 <p:animMotion origin="layout" path="M {dx} {rise} L 0 0" pathEditMode="relative" ptsTypes="AA">
  <p:cBhvr><p:cTn id="{next(ids)}" dur="{dur + 200}" fill="hold"/><p:tgtEl><p:spTgt spid="{spid}"/></p:tgtEl>
  <p:attrNameLst><p:attrName>ppt_x</p:attrName><p:attrName>ppt_y</p:attrName></p:attrNameLst></p:cBhvr>
 </p:animMotion></p:childTnLst></p:cTn></p:par>''')
    blds = "".join(f'<p:bldP spid="{sh.shape_id}" grpId="0"/>' for sh in shapes if sh.has_text_frame and sh.text_frame.text)
    xml = f'''<p:timing xmlns:p="{NS_P}"><p:tnLst><p:par><p:cTn id="1" dur="indefinite" restart="never" nodeType="tmRoot"><p:childTnLst>
<p:seq concurrent="1" nextAc="seek"><p:cTn id="2" dur="indefinite" nodeType="mainSeq"><p:childTnLst>
<p:par><p:cTn id="{next(ids)}" fill="hold"><p:stCondLst><p:cond delay="indefinite"/><p:cond evt="onBegin" delay="0"><p:tn val="2"/></p:cond></p:stCondLst><p:childTnLst>
<p:par><p:cTn id="{next(ids)}" fill="hold"><p:stCondLst><p:cond delay="0"/></p:stCondLst><p:childTnLst>
{"".join(pars)}
</p:childTnLst></p:cTn></p:par></p:childTnLst></p:cTn></p:par>
</p:childTnLst></p:cTn><p:prevCondLst><p:cond evt="onPrev" delay="0"><p:tgtEl><p:sldTgt/></p:tgtEl></p:cond></p:prevCondLst>
<p:nextCondLst><p:cond evt="onNext" delay="0"><p:tgtEl><p:sldTgt/></p:tgtEl></p:cond></p:nextCondLst></p:seq>
</p:childTnLst></p:cTn></p:par></p:tnLst>{"<p:bldLst>" + blds + "</p:bldLst>" if blds else ""}</p:timing>'''
    el = etree.fromstring(xml)
    ext = sld.find(qn("p:extLst"))
    (ext.addprevious(el) if ext is not None else sld.append(el))


def logo_palette(path, k=5):
    """Dominant non-neutral colours of a logo, most frequent first, as hex."""
    from PIL import Image
    import colorsys
    im = Image.open(path).convert("RGBA"); im.thumbnail((200, 200))
    px = [p[:3] for p in im.getdata() if p[3] > 200]
    q = Image.new("RGB", (len(px), 1)); q.putdata(px)
    q = q.quantize(colors=k + 4, method=Image.Quantize.MEDIANCUT)
    pal, out = q.getpalette(), []
    for count, idx in sorted(q.getcolors(), reverse=True):
        r, g, b = pal[idx * 3: idx * 3 + 3]
        h, l, s = colorsys.rgb_to_hls(r / 255, g / 255, b / 255)
        if s > 0.18 and 0.12 < l < 0.9 and all(
                sum((x - y) ** 2 for x, y in zip((r, g, b), o)) > 45 ** 2 for o in out):
            out.append((r, g, b))
    return ["#%02X%02X%02X" % c for c in out[:k]]


def contrast(c1, c2):
    """WCAG contrast ratio between two hex colours (aim >= 4.5 body, >= 3 large)."""
    def lum(h):
        v = [int(h.lstrip('#')[i:i + 2], 16) / 255 for i in (0, 2, 4)]
        v = [x / 12.92 if x <= 0.03928 else ((x + 0.055) / 1.055) ** 2.4 for x in v]
        return 0.2126 * v[0] + 0.7152 * v[1] + 0.0722 * v[2]
    a, b = sorted([lum(c1), lum(c2)], reverse=True)
    return (a + 0.05) / (b + 0.05)


def derive_palette(brand_hex, mode="dark"):
    """Full deck palette from one brand colour (usually logo_palette()[0])."""
    import colorsys
    r, g, b = [int(brand_hex.lstrip('#')[i:i + 2], 16) / 255 for i in (0, 2, 4)]
    h, l, s = colorsys.rgb_to_hls(r, g, b)
    hx = lambda hh, ll, ss: "#%02X%02X%02X" % tuple(int(x * 255) for x in colorsys.hls_to_rgb(hh % 1, ll, ss))
    acc = hx(h, min(max(l, 0.42), 0.58), max(s, 0.55))
    p = dict(accent=acc, accent2=hx(h, 0.78, max(s, 0.5)),
             pop=hx(h + 0.083, 0.55, 0.7), pop2=hx(h - 0.083, 0.5, 0.6))
    if mode == "dark":
        p.update(bg=hx(h, 0.07, 0.35), bg2=hx(h, 0.17, 0.45), card=hx(h, 0.12, 0.25),
                 ink="#FFFFFF", muted=hx(h, 0.72, 0.12), line=hx(h, 0.25, 0.2))
    else:
        p.update(bg="#FFFFFF", bg2=hx(h, 0.95, 0.45), card=hx(h, 0.97, 0.3),
                 ink=hx(h, 0.12, 0.45), muted=hx(h, 0.42, 0.12), line=hx(h, 0.88, 0.2))
    return p


def soft_edge(sh, pt=60):
    """Feather a shape's edges -> 'aurora' glow blobs behind content."""
    spPr = sh._element.spPr
    eff = spPr.find(qn("a:effectLst"))
    if eff is None:
        eff = etree.SubElement(spPr, qn("a:effectLst"))
    se = etree.SubElement(eff, qn("a:softEdge")); se.set("rad", str(int(Pt(pt))))


def bar_chart(slide, cats, series, x, y, w, h, colors, text_color="#FFFFFF", grid="#3A4A50", stacked=False, line=False):
    """Native, editable chart. series = {"Revenue (₹ Cr)": [..], "EBITDA": [..]}."""
    from pptx.chart.data import CategoryChartData
    from pptx.enum.chart import XL_CHART_TYPE, XL_LEGEND_POSITION, XL_TICK_LABEL_POSITION
    cd = CategoryChartData(); cd.categories = cats
    for k, v in series.items():
        cd.add_series(k, v)
    kind = (XL_CHART_TYPE.LINE_MARKERS if line else
            XL_CHART_TYPE.COLUMN_STACKED if stacked else XL_CHART_TYPE.COLUMN_CLUSTERED)
    gf = slide.shapes.add_chart(kind, Inches(x), Inches(y), Inches(w), Inches(h), cd)
    ch = gf.chart
    ch.has_legend = len(series) > 1
    if ch.has_legend:
        ch.legend.position = XL_LEGEND_POSITION.TOP; ch.legend.include_in_layout = False
        ch.legend.font.color.rgb = rgb(text_color); ch.legend.font.size = Pt(11)
    ch.font.size = Pt(11); ch.font.color.rgb = rgb(text_color)
    va = ch.value_axis; va.has_major_gridlines = True
    va.major_gridlines.format.line.color.rgb = rgb(grid); va.major_gridlines.format.line.width = Pt(0.25)
    va.format.line.fill.background(); ch.category_axis.format.line.fill.background()
    ch.category_axis.tick_label_position = XL_TICK_LABEL_POSITION.LOW
    for i, s in enumerate(ch.plots[0].series):
        f = s.format
        if line:
            f.line.color.rgb = rgb(colors[i % len(colors)]); f.line.width = Pt(2.5)
        else:
            f.fill.solid(); f.fill.fore_color.rgb = rgb(colors[i % len(colors)])
    if not line:
        ch.plots[0].gap_width = 60
    return gf


def _set_adj(sh, **vals):
    geom = sh._element.spPr.find(qn("a:prstGeom"))
    av = geom.find(qn("a:avLst"))
    for g in list(av):
        av.remove(g)
    for k, v in vals.items():
        gd = etree.SubElement(av, qn("a:gd")); gd.set("name", k); gd.set("fmla", "val %d" % v)


def ring(slide, cx, cy, d, pct, color, track=None, thick=0.14, name=None):
    """Progress ring / donut segment. Starts at 12 o'clock."""
    out = []
    if track:
        t = shape(slide, MSO_SHAPE.DONUT, cx - d / 2, cy - d / 2, d, d, fill=track,
                  name=(name + "_trk") if name else None)
        _set_adj(t, adj=int(thick * 50000)); out.append(t)
    a = shape(slide, MSO_SHAPE.BLOCK_ARC, cx - d / 2, cy - d / 2, d, d, fill=color, name=name)
    start = 270.0; end = (start + 360 * max(min(pct, 0.9999), 0.0001)) % 360
    _set_adj(a, adj1=int(start * 60000), adj2=int(end * 60000), adj3=int(thick * 50000))
    out.append(a)
    return out


def morph_bars(slide, values, x, y, w, h, color, grow=True, labels=None, label_color="#FFFFFF",
               value_fmt="{:g}", key="bar", color2=None):
    """Shape-built bar chart that GROWS via Morph. Build it flat (grow=False) on the previous
    slide (e.g. at y=7.6, just below the edge) and full (grow=True) on this one. Same key."""
    n, vmax = len(values), max(max(values), 1e-9)
    gap = 0.35; bw = w / (n + (n - 1) * gap)
    shapes_ = []
    for i, v in enumerate(values):
        bh = max(h * v / vmax, 0.02) if grow else 0.02
        bx = x + i * bw * (1 + gap)
        g = (color, color2 or color, 90)
        b = shape(slide, MSO_SHAPE.ROUNDED_RECTANGLE, bx, y + h - bh, bw, bh, grad=g, radius=0.12,
                  name=f"{key}{i}")
        shapes_.append(b)
        if labels:
            text(slide, labels[i], bx - 0.1, y + h + 0.1, bw + 0.2, 0.3, size=11, color=label_color,
                 align="c", name=f"{key}lab{i}")
        if grow:
            text(slide, value_fmt.format(v), bx - 0.2, y + h - bh - 0.4, bw + 0.4, 0.35, size=12,
                 bold=True, color=label_color, align="c")
    return shapes_
```

**Picture helper pattern (put in build_deck.py)**

```python
def photo(s, path, x, y, w, h, radius=8000, name=None, frame=True):
    if frame:  # thin offset outline frame
        shape(s, MSO_SHAPE.ROUNDED_RECTANGLE, x + 0.18, y - 0.18, w, h, line=(P["accent"], 1.0), radius=0.06)
    iw, ih = Image.open(path).size
    pic = s.shapes.add_picture(path, Inches(x), Inches(y), Inches(w), Inches(h))
    r, ir = w / h, iw / ih
    if ir > r: c = (1 - r / ir) / 2; pic.crop_left = pic.crop_right = c
    else:      c = (1 - ir / r) / 2; pic.crop_top = pic.crop_bottom = c
    pic.auto_shape_type = MSO_SHAPE.ROUNDED_RECTANGLE
    geom = pic._element.spPr.find(qn("a:prstGeom")); av = geom.find(qn("a:avLst"))
    if av is None: av = etree.SubElement(geom, qn("a:avLst"))
    gd = etree.SubElement(av, qn("a:gd")); gd.set("name", "adj"); gd.set("fmla", "val %d" % radius)
    if name: morph_name(pic, name)
    return pic
```

## 9b. extract.py and validate.py (write verbatim when the user uploads files)

```python
"""Extract everything from a .pptx or .pdf into a markdown dump.
Usage: python3 -I extract.py <file> <out.md> [rendered.pdf]
(for .pptx, pass the LibreOffice-rendered PDF to OCR image-only slides)
PPTX: text (incl. groups, tables, charts via XML), notes, picture coverage per slide
      (image-only slides flagged for OCR), fonts, colours.
PDF:  text per page (pdfplumber); pages with little or garbled text are OCR'd with tesseract.
"""
import sys, re, os, subprocess, collections, tempfile
from lxml import etree

f, out = sys.argv[1], sys.argv[2]
lines = []
W = lines.append


def ocr_png(png):
    try:
        return subprocess.run(["tesseract", png, "-", "--psm", "3"], capture_output=True, text=True,
                              timeout=120).stdout.strip()
    except Exception as e:
        return f"[ocr failed {e}]"


if f.endswith(".pptx"):
    from pptx import Presentation
    p = Presentation(f)
    SW, SH = p.slide_width, p.slide_height
    W(f"# {os.path.basename(f)}  | slides={len(p.slides)} | size={SW/914400:.2f}x{SH/914400:.2f}in")
    fonts, colors = collections.Counter(), collections.Counter()
    img_only = []

    def walk(shapes, depth=0):
        for sh in shapes:
            yield sh, depth
            if sh.shape_type == 6:  # group
                yield from walk(sh.shapes, depth + 1)

    for i, s in enumerate(p.slides, 1):
        W(f"\n## Slide {i}  (layout: {s.slide_layout.name})")
        pic_area, txt_chars = 0, 0
        for sh, d in walk(s.shapes):
            ind = "  " * d
            try:
                x = sh._element.xml
            except Exception:
                x = ""
            fonts.update(re.findall(r'typeface="([^"+][^"]*)"', x))
            colors.update(re.findall(r'srgbClr val="([0-9A-Fa-f]{6})"', x))
            if sh.shape_type == 13 or "p:pic" in x[:60]:
                try:
                    pic_area += (sh.width * sh.height) / (SW * SH)
                except Exception:
                    pass
            if getattr(sh, "has_text_frame", False) and sh.has_text_frame:
                t = " / ".join(pp.text.strip() for pp in sh.text_frame.paragraphs if pp.text.strip())
                if t:
                    txt_chars += len(t)
                    W(f"{ind}- {t}")
            if getattr(sh, "has_table", False) and sh.has_table:
                W(f"{ind}- TABLE:")
                for r in sh.table.rows:
                    row = " | ".join(c.text.strip().replace("\n", " ") for c in r.cells)
                    txt_chars += len(row)
                    W(f"{ind}  | {row} |")
            if getattr(sh, "has_chart", False) and sh.has_chart:
                cx = sh.chart._chartSpace.xml
                kinds = set(re.findall(r"<c:(\w+Chart)>", cx))
                sers = re.findall(r"<c:ser>(.*?)</c:ser>", cx, re.S)
                W(f"{ind}- CHART {kinds}:")
                for se in sers:
                    nm = re.findall(r"<c:tx>.*?<c:v>([^<]*)</c:v>", se, re.S)
                    cats = re.findall(r"<c:cat>.*?</c:cat>", se, re.S)
                    cv = re.findall(r"<c:v>([^<]*)</c:v>", cats[0]) if cats else []
                    vals = re.findall(r"<c:val>.*?</c:val>", se, re.S)
                    vv = re.findall(r"<c:v>([^<]*)</c:v>", vals[0]) if vals else []
                    W(f"{ind}  series {nm[:1]}: {list(zip(cv, vv))[:20]}")
        if s.has_notes_slide:
            nt = s.notes_slide.notes_text_frame.text.strip()
            if nt:
                W(f"- NOTES: {nt[:600]}")
        flag = ""
        if pic_area > 0.6 and txt_chars < 40:
            flag = "  [IMAGE-ONLY SLIDE -> OCR from render]"
            img_only.append(i)
        W(f"- (picture coverage {pic_area:.0%}, text chars {txt_chars}){flag}")
    W(f"\n## Fonts: {fonts.most_common(8)}")
    W(f"## Colours: {colors.most_common(12)}")
    W(f"## IMAGE_ONLY_SLIDES: {img_only}")
    if len(sys.argv) > 3:
        for i in img_only:
            with tempfile.TemporaryDirectory() as td:
                subprocess.run(["pdftoppm", "-r", "130", "-f", str(i), "-l", str(i), "-png", sys.argv[3], td + "/p"],
                               capture_output=True)
                pngs = sorted(os.listdir(td))
                t = ocr_png(os.path.join(td, pngs[0])) if pngs else ""
            W(f"\n## OCR slide {i}\n" + "\n".join(l for l in t.splitlines() if len(l.strip()) > 2))
else:
    import pdfplumber
    with pdfplumber.open(f) as pdf:
        W(f"# {os.path.basename(f)}  | pages={len(pdf.pages)} | size={pdf.pages[0].width/72:.2f}x{pdf.pages[0].height/72:.2f}in")
        low = []
        for i, pg in enumerate(pdf.pages, 1):
            t = (pg.extract_text() or "").strip()
            W(f"\n## Page {i}")
            ls_ = t.splitlines()
            garbled = len(ls_) > 20 and sum(len(l.strip()) <= 2 for l in ls_) > 0.4 * len(ls_)
            if len(t) < 40 or garbled:  # image-only page or broken font encoding -> OCR
                low.append(i)
                with tempfile.TemporaryDirectory() as td:
                    subprocess.run(["pdftoppm", "-r", "150", "-f", str(i), "-l", str(i), "-png", f, td + "/p"],
                                   capture_output=True)
                    pngs = sorted(os.listdir(td))
                    t = "[OCR] " + (ocr_png(os.path.join(td, pngs[0])) if pngs else "")
            W(t)
            try:
                for tb in pg.extract_tables():
                    W("- TABLE:")
                    for r in tb:
                        W("  | " + " | ".join((c or "").replace("\n", " ") for c in r) + " |")
            except Exception:
                pass
        W(f"\n## LOW_TEXT_PAGES (OCR used): {low}")

open(out, "w").write("\n".join(lines))
print(out, len(lines))
```

```python
"""validate.py — data checks for pitch-deck facts. Every check returns a list of issue strings.
Amounts may be numbers (₹) or text like '₹1,87,500', '3.75 Lakhs', '1.2 Cr', '25,00,000'."""
import re


def rupees(v):
    """Parse an Indian money value to rupees (float). None if not a number."""
    if v is None:
        return None
    if isinstance(v, (int, float)):
        return float(v)
    s = str(v).lower().replace("₹", "").replace("rs.", "").replace("rs", "").replace(",", "").strip()
    m = re.search(r"-?\(?\d+(\.\d+)?\)?", s)
    if not m:
        return None
    n = float(m.group(0).strip("()"))
    if "(" in m.group(0) or s.startswith("-"):
        n = -abs(n)
    if re.search(r"\bcr|crore", s):
        n *= 1e7
    elif re.search(r"lakh|lac|\bl\b", s):
        n *= 1e5
    return n


def L(x):
    return f"₹{x / 1e7:,.2f} Cr" if abs(x) >= 1e7 else f"₹{x / 1e5:.2f} L"


def close(a, b, tol=0.015):
    return a is not None and b is not None and abs(a - b) <= max(abs(b) * tol, 1.0)


# RKVY-RAFTAAR style programmes (check the incubator's current guideline; these are defaults)
PROGRAMMES = {"AIP": 25e5, "AOP": 5e5, "SOP": 4e5}
DEFAULT_CAPS = {"Manpower": 0.25, "Capital Expenditure": 0.40, "Working Capital": 0.30,
                "Marketing & Trials": 0.30, "Contingency": 0.10}


def check_fund_table(rows, programme="AIP", caps=DEFAULT_CAPS, owner_min=0.15, split=(0.5, 0.5),
                     stated_totals=None):
    """rows: {head: (q1, q2, owner)}. stated_totals: optional {'q1','q2','grant','owner','total'}."""
    out = []
    q1 = sum(rupees(r[0]) for r in rows.values())
    q2 = sum(rupees(r[1]) for r in rows.values())
    own = sum(rupees(r[2]) for r in rows.values())
    grant = q1 + q2
    cap = PROGRAMMES.get(programme)
    if cap and grant > cap + 1:
        out.append(f"Grant total {L(grant)} exceeds {programme} limit {L(cap)}")
    if cap and grant < cap * 0.8:
        out.append(f"Grant total {L(grant)} is well below the {programme} limit {L(cap)} — confirm the ask")
    if split and grant and abs(q1 / grant - split[0]) > 0.02:
        out.append(f"Q1/Q2 split is {q1 / grant:.0%}/{q2 / grant:.0%}, guideline {split[0]:.0%}/{split[1]:.0%}")
    if grant and own / grant < owner_min - 1e-6:
        out.append(f"Owner's contribution {L(own)} = {own / grant:.0%} of grant, below minimum {owner_min:.0%}")
    for head, (a, b, o) in rows.items():
        share = (rupees(a) + rupees(b)) / grant if grant else 0
        c = caps.get(head)
        if c is not None and share > c + 1e-6:
            out.append(f"{head}: {share:.0%} of grant exceeds suggested max {c:.0%}")
    if stated_totals:
        calc = {"q1": q1, "q2": q2, "grant": grant, "owner": own, "total": grant + own}
        for k, v in stated_totals.items():
            if not close(rupees(v), calc[k]):
                out.append(f"Stated {k} total {v} ≠ rows sum {L(calc[k])}")
    return out


def check_projection(years, revenue, cost=None, profit=None, label="profit", max_yoy=4.0,
                     current_annual=None, n_years=5):
    """Lists in ₹ (or parseable). Checks revenue − cost = profit, YoY growth, horizon, run-rate jump."""
    out = []
    R = [rupees(x) for x in revenue]
    if len(years) < n_years:
        out.append(f"Only {len(years)} projection years; {n_years} requested")
    if cost and profit:
        for y, r, c, p in zip(years, R, [rupees(x) for x in cost], [rupees(x) for x in profit]):
            if None not in (r, c, p) and not close(r - c, p, 0.02) and label == "profit":
                out.append(f"{y}: revenue {L(r)} − cost {L(c)} = {L(r - c)}, but {label} shown {L(p)}")
    for (y0, a), (y1, b) in zip(zip(years, R), zip(years[1:], R[1:])):
        if a and b and a > 0 and b / a > max_yoy:
            out.append(f"{y0}→{y1}: revenue grows {b / a:.1f}× — justify (orders, capacity) or soften")
    if current_annual and R and R[0] and R[0] / rupees(current_annual) > 10:
        out.append(f"Year-1 revenue {L(R[0])} is {R[0] / rupees(current_annual):.0f}× the current annual sales — flag")
    return out


def check_market(tam, sam, som, y5_revenue=None):
    out = []
    t, s, o = rupees(tam), rupees(sam), rupees(som)
    if not (t >= s >= o):
        out.append("TAM ≥ SAM ≥ SOM is violated")
    y5 = rupees(y5_revenue)
    if y5:
        if o > 20 * y5:
            out.append(f"SOM {L(o)} is {o / y5:.0f}× Year-5 revenue {L(y5)} — SOM should be what you can capture")
        if o < y5:
            out.append(f"Year-5 revenue {L(y5)} exceeds SOM {L(o)}")
    return out


def check_shares(holders):
    tot = sum(float(str(v).strip("% ")) for v in holders.values())
    return [] if abs(tot - 100) < 0.05 else [f"Shareholding adds to {tot:g}%, not 100%"]


def check_benefit_row(ours, theirs, stated_diff=None, stated_pct=None):
    """Farmer-benefit table: benefit = ours − theirs; % = benefit / theirs."""
    a, b = rupees(ours), rupees(theirs)
    if b in (None, 0):
        return ["Benefit % cannot be computed when the comparison price is nil — show ₹ only"]
    d, p, out = a - b, (a - b) / b * 100, []
    if stated_diff is not None and not close(rupees(stated_diff), d):
        out.append(f"Benefit should be ₹{d:,.0f}, shown {stated_diff}")
    if stated_pct is not None and abs(float(str(stated_pct).strip('% ')) - p) > 1:
        out.append(f"Benefit % should be {p:.0f}%, shown {stated_pct}")
    return out


def consistency(facts):
    """facts: list of (key, value, source). Same key with different values → conflict."""
    seen, out = {}, []
    for k, v, src in facts:
        seen.setdefault(k, []).append((v, src))
    for k, vals in seen.items():
        nums = [(rupees(v), v, s) for v, s in vals]
        base = nums[0]
        for n in nums[1:]:
            if (base[0] is not None and n[0] is not None and not close(base[0], n[0], 0.001)) or \
               (base[0] is None and str(base[1]).strip().lower() != str(n[1]).strip().lower()):
                out.append(f"'{k}' differs: {base[1]} ({base[2]}) vs {n[1]} ({n[2]})")
    return out


HYGIENE = [
    (r"lorem ipsum", "lorem ipsum filler"),
    (r"\[cite[:\s]?\s*\d+", "AI citation artifact [cite: N]"),
    (r"utm_source=chatgpt", "ChatGPT tracking parameter in a URL"),
    (r"\bExample:", "template instruction 'Example:' left in"),
    (r"Kindly specify", "template instruction left in"),
    (r"This Photo by Unknown Author", "stock-photo attribution left in"),
    (r"Photos of products/business operations\s*/\s*Awards", "annexure template placeholder text"),
    (r"@gamil\.com|@gmial\.com|@gmail\.co\b", "misspelt email domain"),
    (r"\b(Lunch|form rural|Corrainder|Tamrind|POMOGRENATES?|Trasportation|COMPITITOR|ADRESSABLE|MISION|Flipcart|camplementary)\b",
     "spelling"),
    (r"\bunicorn\b|India'?s first|world'?s first|only one in", "unverifiable superlative — needs a source"),
]


def hygiene(text, where=""):
    out = []
    for pat, msg in HYGIENE:
        for m in re.finditer(pat, text, re.I):
            out.append(f"{where}: {msg} → “{text[max(0, m.start() - 20):m.end() + 20].strip()}”")
    return out


def duplicate_contacts(people):
    """people: {name: 'phone/email string'} → same phone/email reused for different people."""
    seen, out = {}, []
    for name, s in people.items():
        for tok in re.findall(r"[\w.+-]+@[\w-]+\.[\w.]+|\b\d{10}\b", s):
            if tok in seen and seen[tok] != name:
                out.append(f"{tok} is used for both {seen[tok]} and {name}")
            seen.setdefault(tok, name)
    return out
```

Usage: `import sys; sys.path.insert(0, "."); from validate import *` then call the checks with the fact-sheet values; print every issue into the gap message or the validation report.

---

## 9c. morphstyles.py (write verbatim next to morphkit.py)

```python
"""morphstyles — style presets, surfaces and Morph presenting patterns learned from the
PlacePlate template previews. Builds on morphkit (import it first).
Every pattern is a state builder: call it on consecutive slides with the same `key`
and a different state (active index, 'off'/'on', ...). Morph animates between states.
Coordinates in inches on a 13.333 x 7.5 slide."""
import math, re, colorsys
from lxml import etree
from pptx.util import Inches, Pt
from pptx.enum.shapes import MSO_SHAPE
from pptx.oxml.ns import qn
from pptx.opc.constants import RELATIONSHIP_TYPE as RT
from morphkit import shape, text, alpha, soft_edge, rgb, morph_name, blank, gradient

SW, SH = 13.333, 7.5

# surface: solid | glass | glass_light | neu ;  backdrop: plain | mesh | beams | vignette | grid
STYLES = {
    "mono_lime":  dict(bg="#F3F3F0", bg2="#FFFFFF", dark="#0E0E0E", card="#FFFFFF", card_dark="#161616",
                       accent="#A3E635", accent2="#D9F99D", pop="#0E0E0E", ink="#111111", ink_inv="#FFFFFF",
                       muted="#6B7280", surface="solid", backdrop="plain", head="Poppins", body="Inter"),
    "dark_luxe":  dict(bg="#111111", bg2="#2B2B2B", dark="#0A0A0A", card="#1C1C1C", card_dark="#0F0F0F",
                       accent="#C9A54C", accent2="#EAD9A2", pop="#8C7A4A", ink="#FFFFFF", ink_inv="#111111",
                       muted="#A8A29E", surface="solid", backdrop="beams", head="Poppins", body="Inter"),
    "glass":      dict(bg="#24124F", bg2="#6D28D9", dark="#1A0B3B", card="#FFFFFF", card_dark="#2E1A63",
                       accent="#F0ABFC", accent2="#FDE68A", pop="#22D3EE", ink="#FFFFFF", ink_inv="#24124F",
                       muted="#DDD6FE", surface="glass", backdrop="mesh", head="Poppins", body="Inter"),
    "neumorphic": dict(bg="#E4ECF3", bg2="#F2F6FA", dark="#0F2F3A", card="#E4ECF3", card_dark="#0F2F3A",
                       accent="#0EA5B7", accent2="#7DD3E0", pop="#F59E0B", ink="#0F2F3A", ink_inv="#FFFFFF",
                       muted="#5B7480", surface="neu", backdrop="plain", head="Poppins", body="Inter"),
    "cinematic":  dict(bg="#0A0A0A", bg2="#3A0707", dark="#000000", card="#181818", card_dark="#0D0D0D",
                       accent="#E50914", accent2="#FF7A7A", pop="#FFFFFF", ink="#FFFFFF", ink_inv="#0A0A0A",
                       muted="#B3B3B3", surface="solid", backdrop="vignette", head="Poppins", body="Inter"),
    "mesh_pastel": dict(bg="#F5FAFF", bg2="#E3F2FF", dark="#0B2540", card="#FFFFFF", card_dark="#0B2540",
                       accent="#0EA5E9", accent2="#FACC15", pop="#34D399", ink="#0B2540", ink_inv="#FFFFFF",
                       muted="#55708A", surface="glass_light", backdrop="mesh", head="Poppins", body="Inter"),
    "forest_lime": dict(bg="#0D1A13", bg2="#1B3527", dark="#08110C", card="#16281E", card_dark="#0B1510",
                       accent="#BECE46", accent2="#E3EAA8", pop="#C8A165", ink="#FFFFFF", ink_inv="#0D1A13",
                       muted="#A8B8AD", surface="solid", backdrop="grid", head="Poppins", body="Inter"),
}


def style_from_palette(P, base="forest_lime", **over):
    """Merge a derive_palette() result (or any dict with bg/accent/...) into a preset."""
    S = dict(STYLES[base]); S.update({k: v for k, v in P.items() if k in S}); S.update(over)
    return S


def is_dark(hexc):
    r, g, b = [int(hexc.lstrip("#")[i:i + 2], 16) / 255 for i in (0, 2, 4)]
    return 0.2126 * r + 0.7152 * g + 0.0722 * b < 0.45


def line_alpha(sh, pct):
    ln = sh.line._get_or_add_ln() if hasattr(sh.line, "_get_or_add_ln") else sh._element.spPr.find(qn("a:ln"))
    clr = ln.find(qn("a:solidFill"))[0]
    for a in clr.findall(qn("a:alpha")):
        clr.remove(a)
    etree.SubElement(clr, qn("a:alpha")).set("val", str(int(pct * 1000)))


def text_alpha(tb, pct):
    """Transparent text (ghost words)."""
    for r in tb._element.iter(qn("a:rPr")):
        sf = r.find(qn("a:solidFill"))
        if sf is not None and len(sf):
            etree.SubElement(sf[0], qn("a:alpha")).set("val", str(int(pct * 1000)))


def shadow(sh, color="#000000", op=35, blur=18, dist=6, angle=45):
    """Soft outer shadow (one per shape, placed before softEdge in effectLst)."""
    spPr = sh._element.spPr
    eff = spPr.find(qn("a:effectLst"))
    if eff is None:
        eff = etree.SubElement(spPr, qn("a:effectLst"))
    for o in eff.findall(qn("a:outerShdw")):
        eff.remove(o)
    sd = etree.Element(qn("a:outerShdw"), blurRad=str(int(Pt(blur))), dist=str(int(Pt(dist))),
                       dir=str(int(angle * 60000)), algn="ctr", rotWithShape="0")
    c = etree.SubElement(sd, qn("a:srgbClr"), val=color.lstrip("#"))
    etree.SubElement(c, qn("a:alpha"), val=str(int(op * 1000)))
    se = eff.find(qn("a:softEdge"))
    (se.addprevious(sd) if se is not None else eff.append(sd))


def send_to_back(sh, after=0):
    tree = sh._element.getparent()
    tree.remove(sh._element)
    tree.insert(2 + after, sh._element)


def backdrop(slide, S, variant=None):
    """Background decoration for a style (named so it holds still across slides)."""
    v = variant or S["backdrop"]
    out = []
    if v == "mesh":
        for i, (x, y, d, c, op) in enumerate([(-2.5, -2.8, 8.5, S["accent"], 45), (8.2, -1.5, 7.5, S["accent2"], 40),
                                               (4.0, 3.6, 8.0, S["pop"], 32)]):
            b = shape(slide, MSO_SHAPE.OVAL, x, y, d, d, fill=c, name=f"mesh{i}"); alpha(b, op); soft_edge(b, 140)
            out.append(b)
    elif v == "beams":
        for i, rot in enumerate((32, -32)):
            b = shape(slide, MSO_SHAPE.RECTANGLE, 1.0, 3.1, 11.3, 1.3, grad=(S["accent"], S["bg"], 90), name=f"beam{i}")
            b.rotation = rot; alpha_grad(b, 60, 0); soft_edge(b, 30); out.append(b)
    elif v == "vignette":
        b = shape(slide, MSO_SHAPE.OVAL, 2.2, 0.2, 9.0, 7.0, fill=S["bg2"], name="vig"); alpha(b, 90); soft_edge(b, 120)
        out.append(b)
    elif v == "grid":
        for i in range(1, 8):
            l = shape(slide, MSO_SHAPE.RECTANGLE, i * SW / 8, 0, 0.01, SH, fill=S["ink"], name=f"gx{i}"); alpha(l, 5)
            out.append(l)
    return out


def alpha_grad(sh, a0, a1):
    for gs, a in zip(sh.fill._xPr.iter(qn("a:gs")), (a0, a1)):
        etree.SubElement(gs[0], qn("a:alpha")).set("val", str(int(a * 1000)))


def surface(slide, x, y, w, h, S, name=None, dark=False, r=0.08, fill=None):
    """A card in the style's material: solid, glass, glass_light or neumorphic."""
    kind = S["surface"]
    if dark:
        return shape(slide, MSO_SHAPE.ROUNDED_RECTANGLE, x, y, w, h, fill=S["card_dark"], radius=r, name=name)
    if fill:
        return shape(slide, MSO_SHAPE.ROUNDED_RECTANGLE, x, y, w, h, fill=fill, radius=r, name=name)
    if kind == "glass":
        c = shape(slide, MSO_SHAPE.ROUNDED_RECTANGLE, x, y, w, h, fill="#FFFFFF", line=("#FFFFFF", 1), radius=r, name=name)
        alpha(c, 12); line_alpha(c, 40)
    elif kind == "glass_light":
        c = shape(slide, MSO_SHAPE.ROUNDED_RECTANGLE, x, y, w, h, fill="#FFFFFF", line=("#FFFFFF", 1.25), radius=r, name=name)
        alpha(c, 72); shadow(c, S["dark"], 10, 24, 6, 90)
    elif kind == "neu":
        c = shape(slide, MSO_SHAPE.ROUNDED_RECTANGLE, x, y, w, h, fill=S["card"], radius=r, name=name)
        shadow(c, "#8FA3B8", 45, 22, 8, 45)
        c.line.color.rgb = rgb("#FFFFFF"); c.line.width = Pt(1.5); line_alpha(c, 70)
    else:
        c = shape(slide, MSO_SHAPE.ROUNDED_RECTANGLE, x, y, w, h, fill=S["card"], radius=r, name=name)
        if not is_dark(S["bg"]):
            shadow(c, "#000000", 8, 20, 4, 90)
    return c


def T(slide, s, x, y, w, h, S, size=14, color=None, bold=False, head=False, **kw):
    return text(slide, s, x, y, w, h, size=size, color=color or S["ink"], bold=bold,
                font=S["head"] if head else S["body"], **kw)


def logo_frame(slide, S, logo, state="anchor", kind="ring", key="lf"):
    """States: tiny, big, left (cover), anchor (top-left on every slide), outro. kind: ring | diamond | squircle.
    Returns [ring0, ring1, ring2, disc, logo] (animate these on slide 1)."""
    cx, cy, d = {"tiny": (6.667, 3.75, 0.9), "big": (6.667, 3.75, 3.2), "outro": (6.667, 3.0, 2.6),
                 "anchor": (0.85, 0.75, 0.9), "left": (3.3, 3.75, 3.6)}[state]
    shp = {"ring": MSO_SHAPE.OVAL, "diamond": MSO_SHAPE.ROUNDED_RECTANGLE, "squircle": MSO_SHAPE.ROUNDED_RECTANGLE}[kind]
    out = []
    for i, k in enumerate((2.6, 1.8, 1.3) if state != "tiny" else (1.25, 1.12, 1.05)):
        o = shape(slide, shp, cx - d * k / 2, cy - d * k / 2, d * k, d * k, fill=S["accent"], radius=0.3, name=f"{key}r{i}")
        alpha(o, (8, 14, 22)[i] if state != "tiny" else 0)
        if kind == "diamond":
            o.rotation = 45
        out.append(o)
    disc = shape(slide, shp, cx - d / 2, cy - d / 2, d, d, fill=S["card"] if not is_dark(S["card"]) else "#FFFFFF",
                 radius=0.28, name=f"{key}disc")
    if kind == "diamond":
        disc.rotation = 45
    out.append(disc)
    ld = d * (0.62 if kind == "diamond" else 0.7)
    lg = slide.shapes.add_picture(logo, Inches(cx - ld / 2), Inches(cy - ld / 2), Inches(ld), Inches(ld))
    morph_name(lg, f"{key}logo")
    return out + [lg]


def circle_wipe(slide, S, state, color=None, origin=(14.2, 3.75), key="wipe"):
    """'start' = small circle at origin (off-canvas); 'full' = covers the slide. Add right after the background."""
    ox, oy = origin
    d = 0.3 if state == "start" else 2.3 * math.hypot(SW, SH)
    return shape(slide, MSO_SHAPE.OVAL, ox - d / 2, oy - d / 2, d, d, fill=color or S["dark"], name=key)


def panel(slide, S, state, side="bottom", extent=0.55, color=None, key="panel", r=0.06):
    """Coloured panel sliding in from an edge: 'off' | 'on' | 'full'."""
    e = {"off": 0.0, "on": extent, "full": 1.0}[state]
    big = 1.15
    if side == "bottom":
        x, y, w, h = -0.3, SH - e * SH, SW + 0.6, SH * big
    elif side == "left":
        x, y, w, h = -SW * big + e * SW, -0.3, SW * big, SH + 0.6
    elif side == "right":
        x, y, w, h = SW - e * SW, -0.3, SW * big, SH + 0.6
    else:
        x, y, w, h = -0.3, -SH * big + e * SH, SW + 0.6, SH * big
    return shape(slide, MSO_SHAPE.ROUNDED_RECTANGLE, x, y, w, h, fill=color or S["dark"], radius=r, name=key)


def tiles(slide, S, labels, key="nav", y=2.6, h=2.2, x0=0.8, gap=0.25, numbered=True, start=1):
    """Agenda tiles. Same key as tabbar() -> the tiles morph into the tab bar."""
    w = (SW - 2 * x0 - gap * (len(labels) - 1)) / len(labels)
    out = []
    for i, lab in enumerate(labels):
        x = x0 + i * (w + gap)
        out.append(surface(slide, x, y, w, h, S, name=f"{key}{i}", r=0.1))
        out.append(T(slide, (f"{i + start:02d}\n" if numbered else "") + lab, x + 0.2, y + 0.25, w - 0.4, h - 0.5, S,
                     size=16, bold=True, head=True, name=f"{key}t{i}", spacing=1.05))
    return out


def tabbar(slide, S, labels, active, key="nav", y=6.75, x0=0.6, h=0.42, gap=0.12, w=None):
    """Pill tab / progress bar; the active pill is filled with accent."""
    w = w or min(2.2, (SW - 2 * x0 - gap * (len(labels) - 1)) / len(labels))
    out = []
    for i, lab in enumerate(labels):
        x = x0 + i * (w + gap)
        on = i == active
        out.append(shape(slide, MSO_SHAPE.ROUNDED_RECTANGLE, x, y, w, h, fill=S["accent"] if on else None,
                         line=None if on else (S["muted"], 0.75), radius=0.5, name=f"{key}{i}"))
        tc = ("#FFFFFF" if is_dark(S["accent"]) else S["dark"]) if on else S["muted"]
        out.append(T(slide, lab, x, y, w, h, S, size=10.5, bold=on, color=tc, align="c", anchor="m", name=f"{key}t{i}"))
    return out


def rotary(slide, S, labels, active, key="rot", cx=-2.2, cy=3.75, r=5.0, step=17, size=22):
    """Agenda items on an arc; the active item points right with a marker."""
    out = [shape(slide, MSO_SHAPE.OVAL, cx - r + 0.6, cy - r + 0.6, 2 * r - 1.2, 2 * r - 1.2, line=(S["muted"], 0.75),
                 name=f"{key}ring")]
    for i, lab in enumerate(labels):
        a = math.radians((i - active) * step)
        x, y = cx + r * math.cos(a), cy + r * math.sin(a)
        on = i == active
        t = T(slide, ("▶  " if on else "") + lab, x, y - 0.3, 4.6, 0.6, S, size=size if on else size * 0.7, bold=on,
              head=True, color=S["ink"] if on else S["muted"], anchor="m", name=f"{key}{i}")
        t.rotation = math.degrees(a)
        out.append(t)
    return out


def wheel(slide, S, n, active, key="wh", cx=-0.6, cy=3.75, d=6.4, thick=0.22, icons=None):
    """Segmented ring that rotates so the active segment faces the content."""
    from morphkit import _set_adj
    out, seg = [], 360 / n
    rot0 = -active * seg
    for i in range(n):
        a0 = (rot0 + i * seg - seg / 2 + 2) % 360
        a1 = (rot0 + i * seg + seg / 2 - 2) % 360
        s = shape(slide, MSO_SHAPE.BLOCK_ARC, cx - d / 2, cy - d / 2, d, d,
                  fill=S["accent"] if i == active else S["card_dark" if is_dark(S["bg"]) else "muted"], name=f"{key}{i}")
        if i != active:
            alpha(s, 35 if not is_dark(S["bg"]) else 70)
        _set_adj(s, adj1=int(a0 * 60000), adj2=int(a1 * 60000), adj3=int(thick * 50000))
        out.append(s)
        if icons:
            am = math.radians(rot0 + i * seg)
            rr = d / 2 * (1 - thick / 2)
            ix, iy = cx + rr * math.cos(am), cy + rr * math.sin(am)
            out.append(T(slide, icons[i], ix - 0.3, iy - 0.3, 0.6, 0.6, S, size=16, bold=True,
                         color=S["ink_inv"] if i == active else S["ink"], align="c", anchor="m", name=f"{key}i{i}"))
    return out


def accordion(slide, S, items, active, key="acc", x0=0.6, y=1.5, h=4.9, wa=6.2, wi=1.3, gap=0.18, imgs=None):
    """Expanding-card carousel: active card wide with photo + text; others collapse and slide left."""
    out, x = [], x0 - (active * (wi + gap))
    for i, it in enumerate(items):
        on = i == active
        w = wa if on else wi
        out.append(surface(slide, x, y, w, h, S, name=f"{key}{i}", dark=not on))
        if on and imgs and imgs[i]:
            out.append(photo(slide, imgs[i], x + 0.25, y + 0.25, w * 0.45, h - 0.5, name=f"{key}p{i}"))
            tx = x + w * 0.45 + 0.5
        else:
            tx = x + 0.3
        out.append(T(slide, it[0], tx, y + 0.35 if on else y + h - 1.6, (w - (tx - x) - 0.3) if on else w - 0.4, 1.2, S,
                     size=22 if on else 12, bold=True, head=True, color=S["ink"] if on else "#FFFFFF", name=f"{key}t{i}"))
        if on:
            out.append(T(slide, it[1], tx, y + 1.45, w - (tx - x) - 0.3, h - 1.8, S, size=14, color=S["muted"]))
        x += w + gap
    return out


def vstack(slide, S, items, active, key="vs", x=7.2, yc=3.75, w=5.4, h=1.55, gap=0.25):
    """Vertical scroll stack: rows move up, active row centred and highlighted."""
    out = []
    for i, (big, small) in enumerate(items):
        y = yc - h / 2 + (i - active) * (h + gap)
        on = i == active
        c = surface(slide, x, y, w, h, S, name=f"{key}{i}", dark=not on)
        if not on:
            alpha(c, 55)
        out += [c, T(slide, big, x + 0.35, y + 0.12, w - 0.7, 0.85, S, size=34 if on else 24, bold=True, head=True,
                     color=S["accent"] if on else S["muted"], name=f"{key}a{i}"),
                T(slide, small, x + 0.35, y + 0.95, w - 0.7, 0.5, S, size=13, color=S["ink"] if on else S["muted"],
                  name=f"{key}b{i}")]
    return out


def card_stack(slide, S, cards, front, key="stk", x=5.2, y=1.3, w=6.6, h=4.6, dx=0.42, dy=-0.34):
    """Stacked cards; cards before `front` drop away below the slide."""
    out = []
    for i in reversed(range(len(cards))):
        k = i - front
        if k < 0:
            cx, cy, cw, chh = x, SH + 0.6, w, h
        else:
            cx, cy, cw, chh = x + k * dx, y + k * dy, w - k * 0.2, h - k * 0.15
        c = surface(slide, cx, cy, cw, chh, S, name=f"{key}{i}")
        if k > 0:
            alpha(c, max(35, 80 - k * 22)); shadow(c, "#000000", 10, 16, 3, 90)
        out.append(c)
        if k == 0:
            out.append(T(slide, cards[i][0], cx + 0.4, cy + 0.4, cw - 0.8, 0.7, S, size=24, bold=True, head=True,
                         name=f"{key}t{i}"))
            out.append(T(slide, cards[i][1], cx + 0.4, cy + 1.25, cw - 0.8, chh - 1.6, S, size=14, color=S["muted"]))
    return out


def dot_timeline(slide, S, nodes, active, key="tl", y=3.2, x0=1.0, x1=12.3):
    """Line with nodes; a glow dot travels to the active node, card underneath."""
    out = [shape(slide, MSO_SHAPE.RECTANGLE, x0, y, x1 - x0, 0.03, fill=S["muted"], name=f"{key}line")]
    n = len(nodes)
    for i, (lab, body) in enumerate(nodes):
        x = x0 + i * (x1 - x0) / (n - 1)
        on = i <= active
        out.append(shape(slide, MSO_SHAPE.OVAL, x - 0.11, y - 0.095, 0.22, 0.22, fill=S["accent"] if on else S["bg"],
                         line=(S["accent"], 1.5), name=f"{key}n{i}"))
        w = min(2.6, (x1 - x0) / (n - 1) - 0.2)
        out.append(T(slide, lab, x - w / 2, y - 0.85, w, 0.5, S, size=15, bold=True, head=True, align="c",
                     color=S["ink"] if i == active else S["muted"], name=f"{key}l{i}"))
        if i == active:
            cxx = min(max(x - 1.6, 0.6), SW - 0.6 - 3.2)
            out += [surface(slide, cxx, y + 0.55, 3.2, 2.2, S, name=f"{key}card"),
                    T(slide, body, cxx + 0.2, y + 0.75, 2.8, 1.9, S, size=14, color=S["ink"], name=f"{key}body")]
    ax = x0 + active * (x1 - x0) / (n - 1)
    g = shape(slide, MSO_SHAPE.OVAL, ax - 0.45, y - 0.43, 0.9, 0.9, fill=S["accent"], name=f"{key}glow")
    alpha(g, 35); soft_edge(g, 12)
    return out + [g]


def stepper(slide, S, steps, key="stp", x=6.4, y0=1.2, gap=1.35):
    """Vertical numbered steps with alternating light/dark cards."""
    out = [shape(slide, MSO_SHAPE.RECTANGLE, x + 0.29, y0 + 0.3, 0.03, gap * (len(steps) - 1), fill=S["muted"],
                 name=f"{key}line")]
    for i, (h, b) in enumerate(steps):
        y = y0 + i * gap
        out.append(shape(slide, MSO_SHAPE.OVAL, x, y, 0.6, 0.6, fill=S["accent"], name=f"{key}d{i}"))
        out.append(T(slide, str(i + 1), x, y, 0.6, 0.6, S, size=15, bold=True, color=S["dark"], align="c", anchor="m"))
        cx = x + 0.9 if i % 2 == 0 else x - 4.5
        out += [surface(slide, cx, y - 0.2, 3.6, 1.05, S, dark=(i % 2 == 1), name=f"{key}c{i}"),
                T(slide, h, cx + 0.25, y - 0.1, 3.1, 0.4, S, size=15, bold=True, head=True,
                  color="#FFFFFF" if i % 2 else S["ink"]),
                T(slide, b, cx + 0.25, y + 0.3, 3.1, 0.55, S, size=12.5, color="#D4D4D4" if i % 2 else S["muted"])]
    return out


def radial(slide, S, center, items, key="rad", cx=6.667, cy=3.9, rx=4.6, ry=2.3):
    """Centre statement with callout cards around it."""
    out = [shape(slide, MSO_SHAPE.OVAL, cx - 1.8, cy - 1.8, 3.6, 3.6, fill=S["card"], name=f"{key}c")]
    shadow(out[0], "#000000", 10, 30, 6, 90)
    out.append(T(slide, center, cx - 1.6, cy - 0.7, 3.2, 1.4, S, size=24, bold=True, head=True, align="c", anchor="m",
                 name=f"{key}ct"))
    for i, (h, b) in enumerate(items):
        a = math.radians(-150 + i * 300 / max(1, len(items) - 1)) if len(items) > 1 else 0
        x, y = cx + rx * math.cos(a) - 1.45, cy + ry * math.sin(a) - 0.55
        out += [surface(slide, x, y, 2.9, 1.1, S, dark=(i % 2 == 0), name=f"{key}{i}"),
                T(slide, h, x + 0.2, y + 0.12, 2.5, 0.4, S, size=13, bold=True,
                  color="#FFFFFF" if i % 2 == 0 else S["ink"], name=f"{key}h{i}"),
                T(slide, b, x + 0.2, y + 0.5, 2.5, 0.55, S, size=10.5,
                  color="#D4D4D4" if i % 2 == 0 else S["muted"], name=f"{key}b{i}")]
    return out


def hbars(slide, S, rows, grow=True, key="hb", x=1.2, y=2.0, w=7.5, rh=0.62, unit="₹{:g} L"):
    """Horizontal bars (use of funds): grow=False on one slide, grow=True on the next."""
    vmax = max(v for _, v in rows)
    out = []
    for i, (lab, v) in enumerate(rows):
        yy = y + i * (rh + 0.28)
        out.append(T(slide, lab, x, yy, 2.4, rh, S, size=13, anchor="m", color=S["ink"], name=f"{key}l{i}"))
        bw = max(0.04, (w - 2.6) * v / vmax) if grow else 0.04
        out.append(shape(slide, MSO_SHAPE.ROUNDED_RECTANGLE, x + 2.6, yy + 0.08, bw, rh - 0.16,
                         fill=S["accent"] if i == 0 else S["dark"] if not is_dark(S["bg"]) else S["accent2"],
                         radius=0.5, name=f"{key}{i}"))
        if grow:
            out.append(T(slide, unit.format(v), x + 2.7 + bw, yy, 1.4, rh, S, size=12, bold=True, anchor="m"))
    return out


def ghost_word(slide, S, word, y=4.6, size=150, op=10, key="ghost", align="c"):
    """Giant translucent word behind content."""
    t = T(slide, word, -0.5, y, SW + 1, 2.6, S, size=size, bold=True, head=True, align=align, name=key)
    text_alpha(t, op)
    return t


def tilt(sh, state):
    """'in' = rotated and nudged (entering); leave it straight on the next slide (same name)."""
    if state == "in":
        sh.rotation = -12
        sh.left = sh.left + Inches(0.6); sh.top = sh.top + Inches(0.5)
    return sh


def spotlight(slide, S, people, active, key="tm", imgs=None, x0=5.0, y=1.1):
    """Team spotlight: active portrait large, others as thumbnails."""
    out = []
    bw, bh, sw_, sh_ = 3.2, 4.3, 1.1, 1.45
    tx = x0 + bw + 0.4
    small = [i for i in range(len(people)) if i != active]
    for i, (name, role) in enumerate(people):
        if i == active:
            x, y_, w, h = x0, y, bw, bh
        else:
            j = small.index(i)
            x, y_, w, h = tx + j * (sw_ + 0.15), y + bh - sh_, sw_, sh_
        if imgs and imgs[i]:
            out.append(photo(slide, imgs[i], x, y_, w, h, name=f"{key}{i}"))
        else:
            c = shape(slide, MSO_SHAPE.ROUNDED_RECTANGLE, x, y_, w, h, fill=S["card_dark"], radius=0.08, name=f"{key}{i}")
            ini = "".join(p[0] for p in name.split()[:2]).upper()
            out += [c, T(slide, ini, x, y_, w, h, S, size=40 if i == active else 16, bold=True, head=True,
                         color=S["accent"], align="c", anchor="m", name=f"{key}i{i}")]
    n, r = people[active]
    out.append(T(slide, n, tx, y + 0.1, 4.2, 0.8, S, size=30, bold=True, head=True, name=f"{key}name"))
    out.append(T(slide, r, tx, y + 0.95, 4.2, 1.4, S, size=14, color=S["muted"], name=f"{key}role"))
    return out


def photo(slide, path, x, y, w, h, radius=8000, name=None):
    """Centre-cropped picture with rounded corners."""
    from PIL import Image
    iw, ih = Image.open(path).size
    pic = slide.shapes.add_picture(path, Inches(x), Inches(y), Inches(w), Inches(h))
    r, ir = w / h, iw / ih
    if ir > r:
        c = (1 - r / ir) / 2; pic.crop_left = pic.crop_right = c
    else:
        c = (1 - ir / r) / 2; pic.crop_top = pic.crop_bottom = c
    pic.auto_shape_type = MSO_SHAPE.ROUNDED_RECTANGLE
    geom = pic._element.spPr.find(qn("a:prstGeom"))
    av = geom.find(qn("a:avLst"))
    if av is None:
        av = etree.SubElement(geom, qn("a:avLst"))
    gd = etree.SubElement(av, qn("a:gd")); gd.set("name", "adj"); gd.set("fmla", "val %d" % radius)
    if name:
        morph_name(pic, name)
    return pic


def placeholder_image(path, S, label="Replace photo", w=1200, h=900):
    """Neutral picture the user swaps with right-click › Change Picture (keeps crop, size, Morph name)."""
    from PIL import Image, ImageDraw, ImageFont
    im = Image.new("RGB", (w, h), S["card_dark"] if is_dark(S["bg"]) else "#E5E7EB")
    d = ImageDraw.Draw(im)
    for i in range(0, w + h, 60):
        d.line([(i, 0), (i - h, h)], fill="#2A2A2A" if is_dark(S["bg"]) else "#D9DCE1", width=14)
    cx, cy = w // 2, h // 2 - 40
    d.rounded_rectangle([cx - 90, cy - 60, cx + 90, cy + 60], 18, outline=S["accent"], width=10)
    d.ellipse([cx - 32, cy - 32, cx + 32, cy + 32], outline=S["accent"], width=10)
    try:
        f = ImageFont.truetype("Poppins-Bold.ttf", 46)
    except Exception:
        f = ImageFont.load_default()
    d.text((cx, cy + 120), label, fill=S["accent"], anchor="mm", font=f)
    im.save(path)
    return path


def apply_theme(prs, S, slots=None):
    """Palette + fonts into the theme, then relink matching RGB colours to theme slots, so
    Design › Variants › Colors recolours the whole deck. Call once, after building all slides."""
    slots = slots or {"dk1": S["dark"], "lt1": "#FFFFFF", "dk2": S["bg"] if is_dark(S["bg"]) else S["ink"],
                      "lt2": S["bg"] if not is_dark(S["bg"]) else S["bg2"], "accent1": S["accent"],
                      "accent2": S["accent2"], "accent3": S["pop"], "accent4": S["card"],
                      "accent5": S["muted"], "accent6": S["card_dark"]}
    th = prs.slide_master.part.part_related_by(RT.THEME)
    xml = th.blob.decode("utf8")
    for k, v in slots.items():
        xml = re.sub(rf"<a:{k}>.*?</a:{k}>", f'<a:{k}><a:srgbClr val="{v.lstrip("#").upper()}"/></a:{k}>', xml, flags=re.S)
    xml = re.sub(r'(<a:majorFont>\s*<a:latin typeface=")[^"]*', rf'\g<1>{S["head"]}', xml)
    xml = re.sub(r'(<a:minorFont>\s*<a:latin typeface=")[^"]*', rf'\g<1>{S["body"]}', xml)
    th._blob = xml.encode("utf8")
    m = {}
    for k in ("accent1", "accent2", "accent3", "accent4", "accent5", "accent6"):
        m.setdefault(slots[k].lstrip("#").upper(), k)
    fonts = {S["head"]: "+mj-lt", S["body"]: "+mn-lt"}
    n = 0
    for s in prs.slides:
        for el in list(s._element.iter(qn("a:srgbClr"))):
            slot = m.get(el.get("val", "").upper())
            if slot:
                sc = etree.Element(qn("a:schemeClr"), val=slot)
                for ch in list(el):
                    sc.append(ch)
                el.getparent().replace(el, sc); n += 1
        for el in s._element.iter(qn("a:latin")):
            if el.get("typeface") in fonts:
                el.set("typeface", fonts[el.get("typeface")])
    return n
```

## 9d. morphmotion.py and motioncheck.py (write verbatim next to morphkit.py)

Tested: a 12-slide interactive demo built with this code validates against the ISO 29500 PresentationML schema with 0 errors.

```python
"""morphmotion — fast Morph, transitions, PowerPoint animation effects, click builds,
click-triggered reveals, clickable navigation and number counters.
    transition(slide1, "fade", 600)          # slide 1: animated opening (+ Motion build)
    morph(slide, "content")                 # fast Morph INTO this slide (700 ms)
    m = Motion(slide); m.add(title, "words"); m.cascade(cards, "pop", gap=90)
    m.click(); m.add(stat, "zoom")           # waits for the presenter's click
    m.on(card).add(detail, "fade"); m.main() # click ON card (Slide Show) reveals detail
    m.build()
    link(tile, target_slide); push(prev_slide, slide, "left")
"""
import copy, itertools
from lxml import etree
from pptx.util import Inches, Pt
from pptx.oxml.ns import qn
from pptx.opc.constants import RELATIONSHIP_TYPE as RT

NS_P = "http://schemas.openxmlformats.org/presentationml/2006/main"
NS_MC = "http://schemas.openxmlformats.org/markup-compatibility/2006"
EMU = 914400
SW, SH = 13.333, 7.5
MORPH_MS = {"hero": 1100, "section": 900, "content": 700, "micro": 500}


def morph(slide, speed="content", option="byObject"):
    """Morph into this slide. speed: hero | section | content | micro | <ms>. option: byObject | byWord | byChar."""
    dur = MORPH_MS.get(speed, speed) if isinstance(speed, str) else int(speed)
    spd = "fast" if dur <= 700 else "med" if dur <= 1000 else "slow"
    xml = (f'<mc:AlternateContent xmlns:mc="{NS_MC}">'
           f'<mc:Choice xmlns:p159="http://schemas.microsoft.com/office/powerpoint/2015/09/main" Requires="p159">'
           f'<p:transition xmlns:p="{NS_P}" xmlns:p14="http://schemas.microsoft.com/office/powerpoint/2010/main" '
           f'spd="{spd}" p14:dur="{dur}"><p159:morph option="{option}"/></p:transition></mc:Choice>'
           f'<mc:Fallback><p:transition xmlns:p="{NS_P}" spd="fast"><p:fade/></p:transition></mc:Fallback>'
           f'</mc:AlternateContent>')
    _put_transition(slide, xml)


def transition(slide, kind="fade", dur=600, direction=None):
    """Non-Morph transition (slide 1 opening, deliberate breaks): fade | push | wipe | split | cover | pull | zoom."""
    d = f' dir="{direction}"' if direction and kind in ("push", "wipe", "cover", "pull") else ""
    if kind == "split":
        d = ' orient="vert" dir="out"'
    inner = f'<p:{kind}{d}/>' if kind != "zoom" else '<p:zoom/>'
    xml = (f'<p:transition xmlns:p="{NS_P}" xmlns:p14="http://schemas.microsoft.com/office/powerpoint/2010/main" '
           f'spd="fast" p14:dur="{dur}">{inner}</p:transition>')
    _put_transition(slide, xml)


def _put_transition(slide, xml):
    sld = slide._element
    for old in sld.findall(f"{{{NS_MC}}}AlternateContent") + sld.findall(qn("p:transition")):
        sld.remove(old)
    el = etree.fromstring(xml)
    anchor = sld.find(qn("p:timing")) if sld.find(qn("p:timing")) is not None else sld.find(qn("p:extLst"))
    (anchor.addprevious(el) if anchor is not None else sld.append(el))


def auto_advance(slide, after_ms):
    """Advance automatically (e.g. a logo intro)."""
    for t in slide._element.iter(qn("p:transition")):
        t.set("advTm", str(after_ms))


def _name(sh):
    return sh._element.xpath("./*[1]/p:cNvPr")[0].get("name")


def _ensure_name(sh, key):
    nv = sh._element.xpath("./*[1]/p:cNvPr")[0]
    if not nv.get("name", "").startswith("!!"):
        nv.set("name", "!!" + key)
    return nv.get("name")


def carry(sh, src, dst, dx=0.0, dy=0.0, scale=1.0, rot=None, back=True):
    """Copy shape `sh` from slide src onto slide dst (same !! name), moved by dx/dy inches and scaled
    about its centre. Place a partner OFF-CANVAS so Morph flies it in or out."""
    _ensure_name(sh, f"mv{src.slide_id}_{sh.shape_id}")
    el = copy.deepcopy(sh._element)
    for hl in el.xpath(".//a:hlinkClick | .//a:hlinkHover"):
        hl.getparent().remove(hl)
    xfrm = el.find(".//" + qn("a:xfrm"))
    off, ext = xfrm.find(qn("a:off")), xfrm.find(qn("a:ext"))
    w, h = int(ext.get("cx")), int(ext.get("cy"))
    nw, nh = int(w * scale), int(h * scale)
    off.set("x", str(int(off.get("x")) - (nw - w) // 2 + int(dx * EMU)))
    off.set("y", str(int(off.get("y")) - (nh - h) // 2 + int(dy * EMU)))
    ext.set("cx", str(nw)); ext.set("cy", str(nh))
    if rot is not None:
        xfrm.set("rot", str(int(rot * 60000)))
    for blip in el.iter(qn("a:blip")):
        rid = blip.get(qn("r:embed"))
        if rid:
            blip.set(qn("r:embed"), dst.part.relate_to(src.part.related_part(rid), RT.IMAGE))
    ids = [int(x) for x in dst._element.xpath(".//p:cNvPr/@id")] or [1]
    el.xpath("./*[1]/p:cNvPr")[0].set("id", str(max(ids) + 1))
    tree = dst.shapes._spTree
    (tree.insert(2, el) if back else tree.append(el))
    return el


_OFF = {"left": (-SW - 0.5, 0), "right": (SW + 0.5, 0), "up": (0, -SH - 0.5), "down": (0, SH + 0.5)}


def push(prev, nxt, direction="left", skip_named=True):
    """Pan with Morph: prev's content exits toward `direction`, nxt's enters from the other side.
    Shapes whose !! name exists on both slides (logo, anchors) morph in place."""
    def names(s):
        return {_name(x) for x in s.shapes if _name(x).startswith("!!")}
    shared = names(prev) & names(nxt) if skip_named else set()
    ox, oy = _OFF[direction]
    originals_next = list(nxt.shapes)
    for sh in list(prev.shapes):
        if not getattr(sh, "has_chart", False) and _name(sh) not in shared:
            carry(sh, prev, nxt, dx=ox, dy=oy)
    for sh in originals_next:
        if not getattr(sh, "has_chart", False) and _name(sh) not in shared:
            carry(sh, nxt, prev, dx=-ox, dy=-oy)


def zoom_into(prev, sh_prev, nxt, scale=6.0):
    """Camera zoom: the chosen shape on prev grows past the edges on nxt. Put nxt's content on top."""
    carry(sh_prev, prev, nxt, scale=scale, back=True)


def _tg(spid):
    return f'<p:tgtEl><p:spTgt spid="{spid}"/></p:tgtEl>'


def _set(I, spid, attr, val, delay=0):
    return (f'<p:set><p:cBhvr><p:cTn id="{I()}" dur="1" fill="hold"><p:stCondLst><p:cond delay="{delay}"/>'
            f'</p:stCondLst></p:cTn>{_tg(spid)}<p:attrNameLst><p:attrName>{attr}</p:attrName></p:attrNameLst>'
            f'</p:cBhvr><p:to><p:strVal val="{val}"/></p:to></p:set>')


def _vis(I, spid, on=True, delay=0):
    return _set(I, spid, "style.visibility", "visible" if on else "hidden", delay)


def _anim(I, spid, attr, keys, dur):
    tav = "".join(f'<p:tav tm="{int(t * 1000)}"><p:val><p:strVal val="{v}"/></p:val></p:tav>' for t, v in keys)
    return (f'<p:anim calcmode="lin" valueType="num"><p:cBhvr additive="base"><p:cTn id="{I()}" dur="{dur}" '
            f'fill="hold"/>{_tg(spid)}<p:attrNameLst><p:attrName>{attr}</p:attrName></p:attrNameLst>'
            f'</p:cBhvr><p:tavLst>{tav}</p:tavLst></p:anim>')


def _fx(I, spid, filt, dur, out=False):
    return (f'<p:animEffect transition="{"out" if out else "in"}" filter="{filt}"><p:cBhvr>'
            f'<p:cTn id="{I()}" dur="{dur}"/>{_tg(spid)}</p:cBhvr></p:animEffect>')


def _scale(I, spid, pct, dur, rev=False):
    return (f'<p:animScale><p:cBhvr><p:cTn id="{I()}" dur="{dur}" fill="hold"{" autoRev=\"1\"" if rev else ""}/>'
            f'{_tg(spid)}</p:cBhvr><p:by x="{int(pct * 1000)}" y="{int(pct * 1000)}"/></p:animScale>')


def _rot(I, spid, deg, dur, delay=0):
    return (f'<p:animRot by="{int(deg * 60000)}"><p:cBhvr><p:cTn id="{I()}" dur="{dur}" fill="hold">'
            f'<p:stCondLst><p:cond delay="{delay}"/></p:stCondLst></p:cTn>{_tg(spid)}'
            f'<p:attrNameLst><p:attrName>r</p:attrName></p:attrNameLst></p:cBhvr></p:animRot>')


def _clr(I, spid, hexc, dur, attr="fillcolor"):
    return (f'<p:animClr clrSpc="rgb" dir="cw"><p:cBhvr><p:cTn id="{I()}" dur="{dur}" fill="hold"/>{_tg(spid)}'
            f'<p:attrNameLst><p:attrName>{attr}</p:attrName></p:attrNameLst></p:cBhvr>'
            f'<p:to><a:srgbClr xmlns:a="http://schemas.openxmlformats.org/drawingml/2006/main" val="{hexc.lstrip("#")}"/></p:to></p:animClr>')


def _e_fade(I, s, d, o):      return _vis(I, s) + _fx(I, s, "fade", d)
def _e_appear(I, s, d, o):    return _vis(I, s)
def _e_rise(I, s, d, o):
    k = o.get("dist", 0.06)
    return (_vis(I, s) + _fx(I, s, "fade", d) + _anim(I, s, "ppt_x", [(0, "#ppt_x"), (100, "#ppt_x")], d)
            + _anim(I, s, "ppt_y", [(0, f"#ppt_y+{k}"), (100, "#ppt_y")], d))
def _e_sink(I, s, d, o):
    k = o.get("dist", 0.06)
    return (_vis(I, s) + _fx(I, s, "fade", d) + _anim(I, s, "ppt_x", [(0, "#ppt_x"), (100, "#ppt_x")], d)
            + _anim(I, s, "ppt_y", [(0, f"#ppt_y-{k}"), (100, "#ppt_y")], d))
def _drift(sign):
    def f(I, s, d, o):
        k = o.get("dist", 0.08)
        return (_vis(I, s) + _fx(I, s, "fade", d) + _anim(I, s, "ppt_x", [(0, f"#ppt_x{sign}{k}"), (100, "#ppt_x")], d)
                + _anim(I, s, "ppt_y", [(0, "#ppt_y"), (100, "#ppt_y")], d))
    return f
def _fly(axis, frm):
    def f(I, s, d, o):
        other = "ppt_y" if axis == "ppt_x" else "ppt_x"
        return (_vis(I, s) + _anim(I, s, axis, [(0, frm), (100, f"#{axis}")], d)
                + _anim(I, s, other, [(0, f"#{other}"), (100, f"#{other}")], d))
    return f
def _e_zoom(I, s, d, o):
    return (_vis(I, s) + _anim(I, s, "ppt_w", [(0, "0"), (100, "#ppt_w")], d)
            + _anim(I, s, "ppt_h", [(0, "0"), (100, "#ppt_h")], d) + _fx(I, s, "fade", d))
def _e_pop(I, s, d, o):
    k = o.get("over", 1.08)
    return (_vis(I, s) + _anim(I, s, "ppt_w", [(0, "0"), (70, f"#ppt_w*{k}"), (100, "#ppt_w")], d)
            + _anim(I, s, "ppt_h", [(0, "0"), (70, f"#ppt_h*{k}"), (100, "#ppt_h")], d) + _fx(I, s, "fade", int(d * .6)))
def _e_grow_turn(I, s, d, o):
    return (_vis(I, s) + _anim(I, s, "ppt_w", [(0, "0"), (100, "#ppt_w")], d)
            + _anim(I, s, "ppt_h", [(0, "0"), (100, "#ppt_h")], d)
            + _anim(I, s, "style.rotation", [(0, "90"), (100, "0")], d) + _fx(I, s, "fade", d))
def _e_swivel(I, s, d, o):
    return _vis(I, s) + _anim(I, s, "ppt_w", [(0, "0"), (100, "#ppt_w")], d) + _fx(I, s, "fade", int(d * .5))
def _e_drop(I, s, d, o):
    return (_vis(I, s) + _fx(I, s, "fade", int(d * .4))
            + _anim(I, s, "ppt_y", [(0, "#ppt_y-0.25"), (55, "#ppt_y"), (75, "#ppt_y-0.025"), (100, "#ppt_y")], d)
            + _anim(I, s, "ppt_x", [(0, "#ppt_x"), (100, "#ppt_x")], d))
def _wipe(filt):
    return lambda I, s, d, o: _vis(I, s) + _fx(I, s, filt, d)
def _e_unfold(I, s, d, o):
    return (_vis(I, s) + _anim(I, s, "ppt_w", [(0, "0"), (100, "#ppt_w")], d)
            + _anim(I, s, "ppt_x", [(0, "#ppt_x-#ppt_w/2"), (100, "#ppt_x")], d))
def _e_rise_up(I, s, d, o):
    return (_vis(I, s) + _anim(I, s, "ppt_h", [(0, "0"), (100, "#ppt_h")], d)
            + _anim(I, s, "ppt_y", [(0, "#ppt_y+#ppt_h/2"), (100, "#ppt_y")], d))
def _e_pulse(I, s, d, o):     return _scale(I, s, o.get("pct", 108), d // 2, rev=True)
def _e_grow(I, s, d, o):      return _scale(I, s, o.get("pct", 112), d)
def _e_spin(I, s, d, o):      return _rot(I, s, o.get("deg", 360), d)
def _e_teeter(I, s, d, o):
    q = d // 4
    return _rot(I, s, 4, q) + _rot(I, s, -8, q, q) + _rot(I, s, 8, q, 2 * q) + _rot(I, s, -4, q, 3 * q)
def _e_dim(I, s, d, o):       return _set(I, s, "style.opacity", str(o.get("to", 0.3)))
def _e_undim(I, s, d, o):     return _set(I, s, "style.opacity", "1")
def _e_recolor(I, s, d, o):
    return _set(I, s, "fill.type", "solid") + _set(I, s, "fill.on", "true") + _clr(I, s, o.get("color", "#A3E635"), d)
def _e_textcolor(I, s, d, o): return _clr(I, s, o.get("color", "#A3E635"), d, "style.color")
def _e_fade_out(I, s, d, o):  return _fx(I, s, "fade", d, out=True) + _vis(I, s, False, d - 1)
def _e_disappear(I, s, d, o): return _vis(I, s, False)
def _e_zoom_out(I, s, d, o):
    return (_anim(I, s, "ppt_w", [(0, "#ppt_w"), (100, "0")], d) + _anim(I, s, "ppt_h", [(0, "#ppt_h"), (100, "0")], d)
            + _fx(I, s, "fade", d, out=True) + _vis(I, s, False, d - 1))
def _e_sink_out(I, s, d, o):
    return (_fx(I, s, "fade", d, out=True) + _anim(I, s, "ppt_y", [(0, "#ppt_y"), (100, "#ppt_y+0.06")], d)
            + _vis(I, s, False, d - 1))

# name: (presetID, presetClass, presetSubtype, builder, extra cTn attributes)
EFFECTS = {
    "appear": (1, "entr", 0, _e_appear, ""), "fade": (10, "entr", 0, _e_fade, ""),
    "rise": (42, "entr", 0, _e_rise, ' decel="100000"'), "sink": (42, "entr", 0, _e_sink, ' decel="100000"'),
    "drift_r": (47, "entr", 0, _drift("+"), ' decel="100000"'), "drift_l": (47, "entr", 0, _drift("-"), ' decel="100000"'),
    "fly_left": (2, "entr", 8, _fly("ppt_x", "0-#ppt_w/2"), ' decel="100000"'),
    "fly_right": (2, "entr", 2, _fly("ppt_x", "1+#ppt_w/2"), ' decel="100000"'),
    "fly_top": (2, "entr", 1, _fly("ppt_y", "0-#ppt_h/2"), ' decel="100000"'),
    "fly_bottom": (2, "entr", 4, _fly("ppt_y", "1+#ppt_h/2"), ' decel="100000"'),
    "zoom": (53, "entr", 16, _e_zoom, ' decel="50000"'), "pop": (53, "entr", 16, _e_pop, ""),
    "grow_turn": (31, "entr", 0, _e_grow_turn, ""), "swivel": (19, "entr", 10, _e_swivel, ' decel="100000"'),
    "drop": (26, "entr", 0, _e_drop, ""),
    "wipe_left": (22, "entr", 8, _wipe("wipe(left)"), ""), "wipe_up": (22, "entr", 4, _wipe("wipe(down)"), ""),
    "wipe_down": (22, "entr", 1, _wipe("wipe(up)"), ""), "split": (16, "entr", 21, _wipe("barn(inVertical)"), ""),
    "wheel": (21, "entr", 1, _wipe("wheel(1)"), ""), "circle": (6, "entr", 32, _wipe("circle(out)"), ""),
    "dissolve": (9, "entr", 0, _wipe("dissolve"), ""),
    "unfold": (55, "entr", 0, _e_unfold, ' decel="100000"'), "rise_up": (55, "entr", 0, _e_rise_up, ' decel="100000"'),
    "typewriter": (1, "entr", 0, _e_appear, ""), "words": (10, "entr", 0, _e_fade, ""),
    "pulse": (26, "emph", 0, _e_pulse, ""), "grow": (6, "emph", 0, _e_grow, ""), "spin": (8, "emph", 0, _e_spin, ""),
    "teeter": (32, "emph", 0, _e_teeter, ""), "dim": (9, "emph", 0, _e_dim, ""), "undim": (9, "emph", 0, _e_undim, ""),
    "recolor": (1, "emph", 2, _e_recolor, ""), "textcolor": (3, "emph", 2, _e_textcolor, ""),
    "fade_out": (10, "exit", 0, _e_fade_out, ""), "disappear": (1, "exit", 0, _e_disappear, ""),
    "zoom_out": (53, "exit", 16, _e_zoom_out, ' accel="50000"'), "sink_out": (42, "exit", 0, _e_sink_out, ' accel="100000"'),
}
ITERATE = {"typewriter": ("lt", 40), "words": ("wd", 90)}
DEFAULT_MS = {"appear": 1, "typewriter": 1, "dim": 1, "undim": 1, "disappear": 1,
              "pulse": 500, "teeter": 600, "spin": 900, "drop": 750, "pop": 520, "zoom": 450}


class Motion:
    """Timeline for one slide. Group 0 runs automatically after the transition; click() starts a group
    that waits for the presenter; on(shape) builds a sequence that runs when that shape is clicked."""

    def __init__(self, slide):
        self.slide, self.groups, self.triggers = slide, [[]], {}
        self._cur = self.groups[0]

    def add(self, sh, effect="fade", at=0, dur=None, repeat=None, **opts):
        self._cur.append((sh, effect, at, dur or DEFAULT_MS.get(effect, 450), repeat, opts))
        return self

    def cascade(self, shapes, effect="rise", start=0, gap=90, dur=None, **opts):
        for i, sh in enumerate(shapes):
            self.add(sh, effect, start + i * gap, dur, **opts)
        return self

    def click(self):
        self._cur = []
        self.groups.append(self._cur)
        return self

    def on(self, trigger):
        self._cur = self.triggers.setdefault(trigger.shape_id, [])
        return self

    def main(self):
        self._cur = self.groups[-1]
        return self

    def count_up(self, frames, start=0, total=900):
        step = max(40, total // max(1, len(frames)))
        for i, f in enumerate(frames):
            self.add(f, "appear", start + i * step)
            if i < len(frames) - 1:
                self.add(f, "disappear", start + (i + 1) * step)
        return self

    def _effects_xml(self, items, I, first_node, grp):
        out = []
        for n, (sh, eff, at, dur, repeat, o) in enumerate(items):
            pid, cls, sub, fn, extra = EFFECTS[eff]
            spid = sh.shape_id
            g = grp.setdefault(spid, 0)
            grp[spid] = g + 1
            it = ""
            if eff in ITERATE:
                t, ms = ITERATE[eff]
                it = f'<p:iterate type="{t}"><p:tmAbs val="{ms}"/></p:iterate>'
            rep = f' repeatCount="{int(repeat * 1000)}"' if repeat else ""
            out.append(
                f'<p:par><p:cTn id="{I()}" presetID="{pid}" presetClass="{cls}" presetSubtype="{sub}" fill="hold"'
                f'{extra}{rep} grpId="{g}" nodeType="{first_node if n == 0 else "withEffect"}"><p:stCondLst>'
                f'<p:cond delay="{at}"/></p:stCondLst>{it}<p:childTnLst>{fn(I, spid, dur, o)}</p:childTnLst></p:cTn></p:par>')
            if sh._element.find(qn("p:txBody")) is not None:
                self._bld.add((spid, g, bool(sh.text_frame.text.strip())))
        return "".join(out)

    def build(self):
        sld = self.slide._element
        old = sld.find(qn("p:timing"))
        if old is not None:
            sld.remove(old)
        cnt = itertools.count(3)
        I = lambda: next(cnt)
        self._bld, grp, main = set(), {}, []
        for gi, items in enumerate(self.groups):
            if not items:
                continue
            auto = gi == 0
            cond = ('<p:cond delay="indefinite"/><p:cond evt="onBegin" delay="0"><p:tn val="2"/></p:cond>'
                    if auto else '<p:cond delay="indefinite"/>')
            main.append(f'<p:par><p:cTn id="{I()}" fill="hold"><p:stCondLst>{cond}</p:stCondLst><p:childTnLst>'
                        f'<p:par><p:cTn id="{I()}" fill="hold"><p:stCondLst><p:cond delay="0"/></p:stCondLst>'
                        f'<p:childTnLst>{self._effects_xml(items, I, "afterEffect" if auto else "clickEffect", grp)}'
                        f'</p:childTnLst></p:cTn></p:par></p:childTnLst></p:cTn></p:par>')
        seqs = []
        if main:
            seqs.append(f'<p:seq concurrent="1" nextAc="seek"><p:cTn id="2" dur="indefinite" nodeType="mainSeq">'
                        f'<p:childTnLst>{"".join(main)}</p:childTnLst></p:cTn>'
                        f'<p:prevCondLst><p:cond evt="onPrev" delay="0"><p:tgtEl><p:sldTgt/></p:tgtEl></p:cond></p:prevCondLst>'
                        f'<p:nextCondLst><p:cond evt="onNext" delay="0"><p:tgtEl><p:sldTgt/></p:tgtEl></p:cond></p:nextCondLst></p:seq>')
        else:
            next(cnt)
        for spid, items in self.triggers.items():
            if not items:
                continue
            seqs.append(
                f'<p:seq concurrent="1" nextAc="seek"><p:cTn id="{I()}" restart="whenNotActive" fill="hold" '
                f'evtFilter="cancelBubble" nodeType="interactiveSeq"><p:stCondLst><p:cond evt="onClick" delay="0">'
                f'{_tg(spid)}</p:cond></p:stCondLst><p:endSync evt="end" delay="0"><p:rtn val="all"/></p:endSync>'
                f'<p:childTnLst><p:par><p:cTn id="{I()}" fill="hold"><p:stCondLst><p:cond delay="0"/></p:stCondLst>'
                f'<p:childTnLst><p:par><p:cTn id="{I()}" fill="hold"><p:stCondLst><p:cond delay="0"/></p:stCondLst>'
                f'<p:childTnLst>{self._effects_xml(items, I, "clickEffect", grp)}</p:childTnLst></p:cTn></p:par>'
                f'</p:childTnLst></p:cTn></p:par></p:childTnLst></p:cTn>'
                f'<p:nextCondLst><p:cond evt="onClick" delay="0">{_tg(spid)}</p:cond></p:nextCondLst></p:seq>')
        if not seqs:
            return
        blds = "".join(f'<p:bldP spid="{s}" grpId="{g}"{"" if t else " animBg=\"1\""}/>' for s, g, t in sorted(self._bld))
        xml = (f'<p:timing xmlns:p="{NS_P}"><p:tnLst><p:par><p:cTn id="1" dur="indefinite" restart="never" '
               f'nodeType="tmRoot"><p:childTnLst>{"".join(seqs)}</p:childTnLst></p:cTn></p:par></p:tnLst>'
               f'<p:bldLst>{blds}</p:bldLst></p:timing>')
        el = etree.fromstring(xml)
        ext = sld.find(qn("p:extLst"))
        (ext.addprevious(el) if ext is not None else sld.append(el))
        return el


def link(sh, target_slide):
    """Click this shape in Slide Show to jump to target_slide."""
    sh.click_action.target_slide = target_slide
    return sh


def link_url(sh, url):
    sh.click_action.hyperlink.address = url
    return sh


def counter(slide, final, x, y, w, h, fmt="{:,.0f}", steps=12, ease=3, text_fn=None, name=None, bg=None):
    """Count-up: `steps` stacked text boxes (0 → final); animate with Motion.count_up(). text_fn(slide, s, x, y,
    w, h, name=None) draws one value. bg = colour behind the number, so the final value hides the others."""
    from pptx.dml.color import RGBColor
    frames = []
    for i in range(1, steps + 1):
        v = final * (1 - (1 - i / steps) ** ease)
        tb = text_fn(slide, fmt.format(v if i < steps else final), x, y, w, h, name=name if i == steps else None)
        if bg:
            tb.fill.solid(); tb.fill.fore_color.rgb = RGBColor.from_string(bg.lstrip("#"))
        frames.append(tb)
    return frames
```

```python
"""motioncheck — python3 motioncheck.py deck.pptx : schema check (if pml.xsd is found), animation targets,
timing ids, unique !! names, link targets, and slide 1 animated."""
import sys, re, glob, zipfile, collections
from lxml import etree
from pptx import Presentation

path, probs = sys.argv[1], 0
xsd = (glob.glob("/mnt/skills/**/ISO-IEC29500-4_2016/pml.xsd", recursive=True)
       + glob.glob("/root/.claude/skills/**/ISO-IEC29500-4_2016/pml.xsd", recursive=True))
if xsd:
    MC = "http://schemas.openxmlformats.org/markup-compatibility/2006"
    STD = ("http://schemas.openxmlformats.org/", "http://www.w3.org/XML/1998/namespace")
    schema = etree.XMLSchema(etree.parse(xsd[0]))
    z = zipfile.ZipFile(path)
    for n in z.namelist():
        if not re.match(r"ppt/slides/slide\d+\.xml$", n):
            continue
        doc = etree.fromstring(z.read(n))
        for ac in list(doc.iter(f"{{{MC}}}AlternateContent")):
            fb = ac.find(f"{{{MC}}}Fallback"); par = ac.getparent(); i = par.index(ac)
            for ch in (list(fb) if fb is not None else []):
                par.insert(i, ch); i += 1
            par.remove(ac)
        for el in list(doc.iter()):
            for a in list(el.attrib):
                if a.startswith("{") and not a[1:].startswith(STD):
                    del el.attrib[a]
            if isinstance(el.tag, str) and el.tag.startswith("{") and not el.tag[1:].startswith(STD):
                el.getparent().remove(el)
        if not schema.validate(doc):
            probs += 1
            for e in list(schema.error_log)[:3]:
                print("SCHEMA", n, e.message[:200])
else:
    print("pml.xsd not found - schema check skipped")

p = Presentation(path)
for i, s in enumerate(p.slides, 1):
    el = s._element
    ids = {int(x) for x in el.xpath(".//p:cNvPr/@id")}
    names = [x for x in el.xpath(".//p:cNvPr/@name") if x.startswith("!!")]
    dup = [n for n, c in collections.Counter(names).items() if c > 1]
    tg = {int(x) for x in el.xpath(".//p:timing//p:spTgt/@spid | .//p:timing//p:bldP/@spid")}
    ctn = el.xpath(".//p:timing//p:cTn/@id")
    links = set(el.xpath(".//a:hlinkClick/@r:id")) - {r.rId for r in s.part.rels.values()}
    n_eff = len(el.xpath(".//p:timing//p:cTn[@presetClass]"))
    errs = ([f"duplicate !! names {dup}"] if dup else []) + ([f"missing targets {sorted(tg - ids)}"] if tg - ids else []) \
        + (["duplicate cTn ids"] if len(ctn) != len(set(ctn)) else []) + ([f"broken links {links}"] if links else []) \
        + (["slide 1 is not animated"] if i == 1 and (n_eff < 4 or not el.xpath(".//p:transition")) else [])
    print(f"slide {i:2d}: {n_eff:3d} effects" + ("  !! " + "; ".join(errs) if errs else ""))
    probs += bool(errs)
print("PROBLEMS:", probs)
```

**Slide 1 opening sketch:**

```python
s1 = blank(prs, S["bg"]); backdrop(s1, S)
lf = logo_frame(s1, S, "logo.png", "left")                       # [r0, r1, r2, disc, logo]
name = T(s1, "Hills Shiitake", 6.4, 2.0, 6.5, 1.0, S, size=48, bold=True, head=True, name="cover")
line = T(s1, "Hill-grown shiitake to metro kitchens in 24 h", 6.4, 3.2, 6.3, 0.8, S, size=20, color=S["muted"])
ask = shape(s1, MSO_SHAPE.ROUNDED_RECTANGLE, 6.4, 4.4, 3.4, 0.6, fill=S["accent"], radius=0.5)
T(s1, "Raising ₹1.5 Cr seed", 6.4, 4.4, 3.4, 0.6, S, size=14, bold=True, align="c", anchor="m", color=S["ink_inv"])
transition(s1, "fade", 600)
m = Motion(s1); m.cascade(lf[:3], "zoom", gap=120); m.add(lf[3], "pop", at=250); m.add(lf[4], "pop", at=350)
m.add(name, "words", at=600); m.add(line, "drift_r", at=900); m.add(ask, "pop", at=1200); m.add(ask, "pulse", at=1800, repeat=2)
m.build()
```

---

## 10. QA (always, before delivering)
1. Re-open with python-pptx (it must load) and count slides against the 13-section map.
2. Render: `soffice --headless --convert-to pdf deck.pptx && pdftoppm -r 45 -png deck.pdf s`, then view a contact sheet of all slides. (LibreOffice shows no Morph, only the end state of each slide, which is what you're checking.)
3. Check every slide: no text overflow or overlap, chips not running off-slide, logo visible and not covered, contrast OK, numbers consistent across slides and totals adding up, no lorem ipsum, placeholders amber, no personal ID numbers visible.
4. Check that each slide after the first has a Morph transition: `grep -c p159:morph ppt/slides/*.xml` after unzipping.
5. Run `extract.py` on the finished deck and pass all its text through `hygiene()`; re-run the §2c checks on the numbers actually on the slides (the fund table, projections and market slide must still add up after editing).
6. Check the layout rotation: no two consecutive slides with the same layout ID, at least 6 layouts used, body text ≥ 14 pt.
7. **Content scorecard** (§2a): every slide has a takeaway headline, a startup-specific fact, a source, and answers its section's question; all 13 sections present with their sub-content. This check matters more than any visual one.
8. Motion check: `motioncheck.py` reports 0 problems (incl. slide 1 animated); each slide's motion signature and pattern differ from the previous slide's; no Morph longer than 1.1 s; every click-to-reveal also has a presenter-click path.
9. Fix the problems and re-render. Then deliver: the .pptx file, the content scorecard, a one-line note that card/photo/tile clicks and agenda links work in Slide Show (F5), a one-line note that Morph needs PowerPoint 2019/365, the **validation report** (✅ passed · 🔧 fixed · ❓ needs your input), the list of placeholders to fill, and the fonts to install (Poppins/Inter).