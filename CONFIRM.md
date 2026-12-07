# CONFIRM.md — items PDH must confirm before launch

Every item here shows a visible `[TO CONFIRM]` or `Sample` marker on the prototype. Nothing below was invented; where a value is shown, it comes from the current pdh.com.ph (crawled 25 Nov 2026) but has not been verified by PDH.

## Contact numbers

| Item | What the prototype shows | Where it came from | Status |
| --- | --- | --- | --- |
| Emergency (ER) line | 8776 0645 local 8106; mobile 0921 572 0589 | Contact page on current site | [TO CONFIRM] — shown on every page per the brief |
| Main information line | (02) 8776 0644, 46 to 51 local 7000; mobiles 0998 520 7286 / 7295 | Homepage slides print this consistently; the footer prints two other spellings | [TO CONFIRM] |
| Messenger link | Facebook page URL used instead | No m.me link in the scrape | [TO CONFIRM] |
| Visiting hours | "Not published" | Not on the current site | [TO CONFIRM] |

## Lists the current site shows only as images or not at all

| Item | What the prototype shows | Status |
| --- | --- | --- |
| Accepted HMOs (hospital-wide) | 32 partners with PDH's own logo files | Validated 25 Nov 2026 against the logo strips Sue supplied; marker removed |
| Per-doctor accredited HMOs | As listed on each doctor's page; 113 doctors show "TBD" or nothing | [TO CONFIRM] for those doctors |
| Packages | 12 packages/promos with prices, transcribed from the homepage carousel slides (Nov 2026) | Published by PDH — confirm promo validity dates and the Sunday Ultrasound discount amount |
| Room rates | Not shown | [TO CONFIRM] |
| PhilHealth process | 3 sample steps | Sample — PDH to supply |
| HMO approval steps | 4 sample steps | Sample — PDH to supply |
| "How to prepare" per service | Sample text on 16 services | Sample — PDH to supply |
| Multi-Diagnostic Center hours | Our Services page: Echo Mon–Fri 7–5, Sat–Sun 7–4; homepage slide: Echo Mon–Sun 6 AM–7 PM, Vascular Mon–Sat 8–5 | [TO CONFIRM] — two schedules published |
| Doctor schedule codes | Our reading: M T W TH F S; TTHS = Tue/Thu/Sat | [TO CONFIRM] — PDH does not define the codes |
| How to book (doctor profiles) | 3 generic steps | Sample |
| Per-service HMO coverage | Points to HMO Hub | [TO CONFIRM] |

## Services listed on the current site without details

| Service | Missing on current site |
| --- | --- |
| Animal Bite Center | Location and schedule (TBD) |
| Chemo Infusion Center | Location and schedule (TBD) |
| Patient Experience Department | Location and schedule (TBD) |
| Neurology Center, Women's Health Center, Cardiac Rehabilitation Facility | Named only; no description, floor or hours |

## Doctor data

| Item | Detail |
| --- | --- |
| Roster | 288 doctors extracted from the site's own listing (`npm run extract`); site claims 320 doctors |
| One page with no data | `/doctor/dr-michael-john-pabalate/` on the current site is empty; skipped |
| Schedules | 3 doctors have no schedule on the site |
| Photos | 89 doctors have a photo on pdh.com.ph; those are used. The other 199 show initials. |

## Assets

| Item | Detail |
| --- | --- |
| Logo | PDH's horizontal lockup (2048 px, from the current site) in the header; official square logo for favicon and social image |
| Photos | 42 of PDH's own images from pdh.com.ph now used (façade, lobby, pillars, rooms, news, MPH map, NPC seal, 19 promo slides); placeholders remain on 14 service pages with no PDH photo |
| Room photos | 20 photos of the Ward, Semi-private, Private, Suite and Isolation rooms, cropped from screenshots of PDH's current site (low resolution). PDH to confirm use and supply originals |
| Premium Labor Room | Marked "Soon to open" with PDH's own banner, as on the current site. PDH to confirm opening status |
| Domain | `astro.config.mjs` uses the Vercel address `https://pdhcomph.vercel.app` until PDH chooses a domain |

## Not confirmed but shown as published (verify at sign-off)

- DOH level: PDH's About page says "Level 2", but the site does not state it (removed 25 Nov 2026 at Sue's request) until PDH confirms the classification
- Founded May 8, 2007; MPH member since 2024 (About page)
- Stats 94 beds / 320 doctors / 410 employees (homepage)
- Floors and hours for every service (Our Services page)
- Leadership team names and roles (About page)
- Data Privacy Notice text and date 10/8/2026 (Privacy Policy page)
- "PDH is DPO/DPS registered at NPC, valid until June 30, 2027" (Privacy Policy page; from the notice pop-up on the current site)
- Online lab results: mobile number + case number, OTP, 15 days of online viewing (Services page; from lis.pdh.com.ph)

## Decisions to mention at the demo

- The homepage motion uses GSAP, self-hosted and bundled at build time. The site makes no calls to any outside server, loads no fonts, analytics or widgets from third parties. Say this in one line so nobody reads "GSAP" as an external dependency.

## Sourced from the homepage carousel slides (screenshots, 25 Nov 2026)

- Hero copy: "PDH is a pillar of Trust" and its paragraph are PDH's own words and now replace our paraphrased headlines on all three options.
- Rehabilitation: Laser Therapy, Cryotherapy, Shockwave, sports injury, pain management, strength and conditioning, assistive device training; laser and shockwave condition lists; appointments local 8211.
- Hemodialysis: "for as low as Php 6,700.00, inclusive of PhilHealth".
- Diagnostic prices: 2D Echo 3,959; CT scan 7,220; whole abdomen ultrasound 4,261; ECG 623; chest X-ray (PA) 515.
- Payment methods: cash, GCash, credit card, debit card; HMO accepted. TikTok handle paranaquedoctorshospital.
- Legal name on signage and the official logo: UHBI-Parañaque Doctors Hospital, Inc. (the site uses "Parañaque Doctors Hospital").

## Photo mapping to confirm with PDH

- Room photos: PDH's room-gallery images are assigned to Ward, Semi-private, Private, Suite, Isolation (anteroom) and Premium Labor Room by what each picture shows. PDH should confirm which photo belongs to which room type.
- News photos: the cardiovascular-talk photo is certain; the photos on the IM Family Health Talk and Barangay Partnership items are PDH event photos matched by content and should be confirmed.
- Essential Lab Package (Promo 9), PHP 1,500, was added from a slide that is in PDH's site files but not in the live carousel we screenshotted; confirm it is current.

## PDH feedback round 1 (25 Nov 2026)

| Item | What the prototype shows | Status |
| --- | --- | --- |
| Package prices | 13 packages and promos as published on the homepage slides, Nov 2026 | [TO CONFIRM] prices and validity dates |
| Statistics | 94 beds, 320 doctors, 32 HMO partners, 27 MPH hospitals | [TO CONFIRM] against PDH's current figures |
| Contact numbers | As listed in "Contact numbers" above | [TO CONFIRM] |
| Doctor schedules | 288 doctors, clinic days spelled out from PDH's day codes; no time range failed a start-before-end check | [TO CONFIRM] the day-code reading (TTHS etc.) |
| Preparation instructions | Sample text on 16 services | Sample, PDH to supply |
| Appointment request form | Removed; /book/ lists PDH's channels | Scope to be agreed with PDH |
| Chatbot | Launcher and panel are a labelled placeholder; the working demo is a separate link | Done |
| Hero and people photos | PDH doctors' published photos; staff and patient photos cropped from PDH's own slides | [TO CONFIRM] PDH approves these for the homepage |
| Loading performance | Images re-encoded (cut-outs 2.2 MB to 0.2 MB); not yet measured on a slow connection | Test pending |
| Department photos | Every service and facility shows PDH's own photo, cropped from screenshots of pdh.com.ph/our-services (26 Nov 2026, about 430 px wide); Animal Bite Center, Chemo Infusion Center and Patient Experience show PDH's Soon to open banner | PDH to supply full-resolution originals and confirm opening dates |
| Neurology Center, Women's Health Center, Cardiac Rehabilitation Facility | Shown on PDH's Our Services page (the first two as Soon to open) but not in the prototype's service list; PDH to confirm whether to list them | [TO CONFIRM] |
| Doctor counts | The directory lists 288 doctors (PDH's doctor pages); PDH's own figure is 320. The site labels the figure "Doctors, per PDH" and the directory count "in the directory" | PDH to confirm which figure to publish |
| "The only Nuclear Medicine Department in Parañaque" | PDH's own wording on its Nuclear Medicine page, shown as published | [TO CONFIRM] a claim PDH must stand behind |

## Added 26 Nov 2026

- About page photos: barangay partner and Core Values photos are crops from screenshots of PDH's About Us page (low resolution). No photo was available for Barangay Don Bosco or Barangay Marcelo Green. PDH to supply originals.
- Explanatory labels removed from the pages at Sue's request (video note, "as published by PDH", "as listed on pdh.com.ph", prototype notes). The sources are still recorded in each data file's `_note`.
- "How to prepare" text on service pages is still sample content. The on-page note now reads "Please confirm preparation instructions with the department before your visit." PDH to supply real instructions.
- Data breach reporting form: the live site publishes it only as a QR image; the Privacy page points to the DPO email until PDH supplies the link.

## Feedback round 3 (27 Nov 2026) — to confirm before the client presentation

- Doctor count: the directory holds 288 doctors (from PDH's own listing); PDH's homepage says 320. PDH to confirm which figure to show.
- Department contacts: service cards show the trunk line plus a local number only where PDH's site prints one. PDH to supply verified direct numbers for the rest.
- Package prices and promo validity: prices are as shown on PDH's banners in November 2026; no end dates are published. PDH to confirm each price and whether each promo is still running.
- Schedule typos corrected at extraction: "12;30NN" is read as "12:30NN" (Dr. Jason Mutuc). The source page still has the typo.
- Service categories (Emergency and critical care, Tests and imaging, Treatment and therapy, Clinics and consultations, Admission and patient support) are Iozera's grouping of PDH's service list. PDH to confirm the grouping, in particular Nuclear Medicine (tests) and Pulmonary (treatment).
- Ultrasound: search results label diagnostic scans and ultrasound therapy differently. Wording is ours; PDH to confirm.
- KRISS: since 7 Dec 2026 the launcher opens the working chatbot (paranaque-hospital-chatbot.vercel.app) inside the panel, at Sue's instruction. The chatbot's answers come from that separate app; PDH to review what it says before the presentation.
- Doctor contact numbers: 107 doctor pages on the current site end with a cut-off "local 2". The prototype shows the trunk line only for those doctors; PDH to supply the full local numbers.
- ER and Admitting service cards now show their own lines from PDH's Contact page (8776 0645 local 8106; 8776 0646 local 8728). Other departments show the trunk line until PDH supplies verified numbers.
- Noon times written "12:00nn" / "12:30NN" on the current site are shown as "12:00 PM" / "12:30 PM".

## Calls to action and engagement (28 Nov 2026)

- Trust line under the booking buttons: "Book by phone, Messenger or email. HMO accepted. Emergency Room open 24/7." All three come from PDH's own pages; PDH to confirm the wording.
- Patient quote beside the closing action is an anonymous comment from PDH's Patient Stories carousel, credited as "PDH patient". PDH to confirm it may be reused.
- Plan your visit tool: the payment answer for "Cash or card" lists Cash, GCash, Credit card and Debit card, which PDH's package banners state. PDH to confirm these apply hospital-wide. The PhilHealth answer only says PDH is accredited and to call Information.
- Not built, pending PDH: WhatsApp or Viber contact (no number published), response-time promises, review ratings or patient counts (none published), and any measurement of clicks (needs analytics, which the project rules exclude).

## Homepage redesign and footer (7 Dec 2026)

- Hero headline is now "Care that feels like home", from PDH's own tagline. It replaces "PDH is a pillar of Trust" (PDH's hero slide). PDH to confirm the headline.
- "Doctors hold clinic today" counts doctors whose published schedule names that weekday (Mon 115, Tue 101, Wed 109, Thu 100, Fri 103, Sat 109, Sun 1). On-call doctors and unlisted schedules are not counted. It reflects the directory, not who is actually in on a given day; PDH to confirm the wording.
- "Open right now" uses each service's published hours. OB Ultrasound, Multi-Diagnostic, Nuclear Medicine and OPD clinics are left out because their hours do not state days or are by appointment. Holidays are not accounted for.
- Footer: NPC DPO/DPS seal (links to the Privacy Policy) and "How Was Our Service?" (opens PDH's existing feedback form).
