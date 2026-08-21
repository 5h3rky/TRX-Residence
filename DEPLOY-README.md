# TRX Residences — Deploy Notes

## Before you upload

Search the whole folder for `REPLACE_ME` and fill in every hit. Nothing should
ship with a placeholder still in it.

| Token | What to put in |
|---|---|
| `REPLACE_ME_EMAIL` | A domain email, e.g. `kristy@zeonproperties.my`. **Do not ship a Gmail address.** |
| `REPLACE_ME_SSM` | Zeon Properties SSM company registration number |
| `REPLACE_ME_ENUMBER` | BOVAEP agency licence, e.g. `E (3) 1234` |
| `REPLACE_ME_DEVLICENCE` | Developer's licence number (from the developer/Lendlease) |
| `REPLACE_ME_APDL` | Advertising permit number (from the developer) |
| `REPLACE_ME_PERMIT_VALIDITY` | Permit validity dates |
| `REPLACE_ME_DOMAIN` | Final live domain, e.g. `https://zeonproperties.my` |
| `REPLACE_ME_DATE` | Date the privacy policy goes live |
| `REPLACE_ME_ANALYTICS_PARAGRAPH` | Describe any GA4 / Meta Pixel / Google Ads tag you install. If none, write: "We do not run any additional analytics or advertising tracking on this site." |
| `REPLACE_ME_RETENTION_PERIOD` | e.g. `24 months` |
| `REPLACE_ME_BM_NOTICE` | Either a BM translation, or: "Salinan Bahasa Malaysia boleh diperolehi dengan menghubungi kami di [email]." |

Also update the `canonical`, `og:url` and `og:image` URLs to the final domain,
and add a real `og-image.jpg` (1200×630) — none is included in this folder yet.

## Unit sizes & pricing — now filled from public listings, still verify

The fact-strip and unit-grid on `index.html` no longer carry `REPLACE_ME`
tokens for price/size — they're filled from figures reported across
PropertyGuru, iProperty and a third-party TRX Residences marketing page (see
next section), as of August 2026:

- **Sizes:** 2BR ~850–1,076 sq ft, 3BR ~1,184 sq ft, largest 3BR up to
  ~1,636 sq ft. A compact 1BR tier (~474 sq ft) also exists but was left off
  the page since it doesn't fit the large-format brief.
- **Price:** project entry price from RM960,000 (~RM2,200 psf, smallest
  unit); 3-bedroom units reported in the low-RM2 million range up to roughly
  RM3.6 million for the largest layout.
- **Completion:** shown as "Recently Completed" — sources disagree on the
  exact TOP year (2024 vs. 2025), but the photography (operating gym, pool,
  installed tower signage) confirms Phase 1 is built and handed over. Get the
  exact TOP date from the developer before quoting one.

None of this is an official price list. Confirm every number against current
developer/agent-portal data before this page goes live — these are
third-party-reported figures, not developer-confirmed ones.

## Images — where they came from

All photos in `images/` were pulled from the official TRX district website
(`trx.my/ourdistrict/residential/`) and are confirmed to be from the **TRX
Residences** gallery specifically (verified against the page's own section
structure, and cross-checked against the "TRX RESIDENCES I" signage visible in
`trx-residence-02.jpg`).

**Deliberately excluded:** that same page also has a gallery for **Core
Residences @ TRX**, a separate, sibling development within the district. Those
images (aerial shots and interiors carrying "CORE RESIDENCE" signage) were
downloaded, checked, and discarded — using them here would misrepresent which
building is actually being sold. If you add more images later, check for the
same signage/branding tell before assuming an image belongs to TRX Residences.

`trx-location-map.png` is the TRX City Park masterplan (Merdeka Tree, Forest
Trail, Event Lawn) — district-level, not building-specific, safe to use as
context. `trx-district-logo.png` was fetched but is not used on the page; it's
the TRX district's own logo, not TRX Residences' or Zeon's, so treat it as
reference-only unless you get explicit permission to display it.

**Before going live:** get written confirmation from your appointing party
that you're authorised to use these images commercially, the same way you did
for the Pavilion Square site. Public availability on the developer's own
marketing site is a good sign but is not the same as a licence.

## Do NOT upload

- `.git/` — exposes full source history at `yourdomain.com/.git/`
- `__MACOSX/`, `.DS_Store`

## After you upload (Hostinger)

1. Force HTTPS and confirm the SSL certificate is issued.
2. Set the www / non-www redirect and make sure `canonical` matches whichever
   you pick.
3. Open `yourdomain.com/.git/config` in a browser. You should get a 404. If you
   get a file, delete the directory from the server immediately.
4. Open `yourdomain.com/privacy.html` and check every link works.
5. Submit a test enquiry and confirm the email arrives with the consent
   timestamp included, and that it lands in the right inbox — this site
   currently reuses the **same Web3Forms access key as the Pavilion Square
   site**, so TRX Residences enquiries and PSQ enquiries will arrive in the
   same place. If that's not what you want, generate a new key at
   web3forms.com and swap `WEB3FORMS_ACCESS_KEY` in `trx-script.js`.

## Still needs a human decision

- **Domain & branding.** This build reuses Zeon Properties' name, phone
  (+60 12-678 6593), WhatsApp link, email and office address from the Pavilion
  Square site. Confirm that's actually correct for this client engagement
  before publishing.
- **Logo files.** The nav and footer currently use a text-only wordmark (no
  `<img>` logo) for both "TRX Residences" and "Zeon Properties", since no
  logo image files were supplied for this project. Swap in real logo files by
  editing the `.brand` markup in `index.html` and `privacy.html` if you have
  them.
- **Written authorisation.** Get the developer's/Lendlease's letter (or your
  appointing party's letter) confirming you're authorised to market this
  development and to use the photography referenced above.
- **Unit data & pricing.** Now filled from public listings, not placeholders
  — see the section above. Still confirm against current official figures
  before publishing; these are third-party-reported, not developer-confirmed.
- **A same-named competing/related site already exists.** While researching
  pricing, one source (`trxklccproperty.com`) turned out to be an
  independent TRX Residences marketing page run by "Ryan Tan (REN 39046) at
  Zeon Properties International" — a different negotiator, but the **same
  agency name** used on this site. It explicitly states no affiliation with
  the developer. Find out whether this is a colleague within the same
  brokerage (in which case you may want to coordinate messaging/pricing) or
  an unrelated party also trading as "Zeon Properties" (in which case there's
  a naming collision worth resolving before you spend on ads). Either way,
  this needs a decision from you — it wasn't something I could resolve on my
  own.
- **Press section.** The "Why TRX Holds Value" cards are unattributed general
  context, not press coverage — deliberately, to avoid the same publisher
  impersonation risk flagged on the Pavilion Square site. A template for
  adding genuine, linked press coverage is in an HTML comment at the bottom of
  `index.html`.
- **Ad copy.** Check no headline says "Official Site", "Developer Direct" or
  quotes a price the landing page does not display.
