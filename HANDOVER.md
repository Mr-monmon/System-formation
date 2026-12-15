# Handover — what is still needed

Everything below is either a value only you have, a decision only you can make,
or a check that can only run against the live domain. Nothing here blocks the
site from running locally.

## 0. The tashkeel tech rebrand — decisions to confirm

The site now carries the tashkeel tech identity from the brand kit (navy
canvas, neon accent, Cairo, the official logo files) and the tashkeeltech.com
domain. These are the calls made along the way; each is a one-line change if
you want it the other way.

| Decision | What the site does now | Why |
|---|---|---|
| **Where enquiries arrive** | **info@tashkeeltech.com** — contact page, footer, FAQ, form errors, structured data, llms.txt, security.txt, and the form's `CONTACT_TO` default (switched 2026-09-27, on the owner's instruction) | The mailbox must exist and receive mail, or enquiries bounce — see DEPLOY.md §0.5. |
| **Where mail is sent from** | `website@tashkeeltech.com` | It is the site's own domain, so it is the one to verify in Resend. Sending and receiving domains can differ. |
| **Legal entity** | **System Formation Co. Ltd — شركة تشكيل النظم المحدودة** stays in the footer, the legal pages, and as `legalName` in the structured data | The brand kit says so. The legal pages introduce the brand as a trading name ("System Formation Co. Ltd, trading as tashkeel tech"). |
| **Name in running text** | Lowercase **tashkeel tech**, even at the start of a sentence (e.g. the About page) | The kit writes it lowercase throughout. |
| **Logo placement** | Header: the English lockup, on both languages. Footer: the Arabic lockup on /ar/, the English lockup on /en/ | The kit's own website mockup puts the English lockup in the Arabic header; the kit reserves the Arabic lockup for where the brand is shown in Arabic. |
| **Hero headline** | Unchanged value proposition; the brand taglines go into the metadata and structured data | The taglines name the brand; the headline sells the offer. The kit's hero illustration is a brand application, not a copy spec. |

### The brand kit still names the old domain

`brand/tashkeel/BRAND.md` says **Domain: systemformation.com**, its head-snippet
points `og:image` at systemformation.com, and the business card in the PDF
shows systemformation.com. The site follows your instruction — tashkeeltech.com
— and leaves the kit files untouched, as the kit asks. **Ask the designer to
update BRAND.md and the business card** so the kit and the site agree.

## 1. Placeholders in the copy

Each one appears in **both** `src/i18n/ar.json` and `src/i18n/en.json`. Search
for the bracketed text and replace it in both files.

None left. `[ANALYST COST]` / `[تكلفة المحلّل]` in the estimator's
assumption line is not a placeholder: the page replaces it at build time with
the figure from `src/scripts/estimator.ts` (§2).

The commercial registration and VAT numbers are deliberately **not shown**
anywhere on the site (owner's decision, 2026-09-27). The site sells nothing
online; add them back to the footer if that changes.

## 2. The savings estimator's one assumption

`src/scripts/estimator.ts` assumes **SAR 18,000/month fully loaded per
analyst** (confirmed by the owner, 2026-09-27). The figure is displayed to the
visitor rather than hidden in the maths, and the whole model is documented at
the top of that file. Change the number there and the text follows.

The estimator is deliberately conservative: the result is a *range* whose lower
bound is 65% of the modelled saving, and the whole thing is hard-capped at 60%
of the baseline, so it can never promise more than the claim the company makes
in writing. It is labelled "Indicative" and carries "book an assessment for a
real model" under the result.

If you would rather not publish a cost-per-analyst assumption at all, the
alternative is to drop the analyst input and ask only for current monthly
spend — say the word and I will switch it.

## 3. Email delivery — Resend (decided)

Resend is implemented and the outbound payload has been verified end to end
against a local mock: correct endpoint, bearer auth, and a body carrying
`from`, `to`, `reply_to`, `subject` and `text`, with Arabic field labels when
the enquiry came from the Arabic form. Replying to the notification replies to
the enquirer.

**What is left is account setup**, in [DEPLOY.md](./DEPLOY.md) §3: verify
**tashkeeltech.com** in Resend, add its DNS records to that zone, and set
`RESEND_API_KEY`.

> ⚠️ **One thing to watch.** If the domain already sends mail (Google
> Workspace, Microsoft 365, anything), a domain may have only **one SPF
> record**. Adding Resend's as a second `v=spf1` TXT record breaks
> authentication for all your mail. Send me the current SPF record and I will
> give you the merged value.

Until the key is set the form does not fail silently: it returns an error, logs
the submission, and shows the visitor the email address and WhatsApp link.

## 4. Secrets to set

All of them go in **Pages → Settings → Environment variables**, for Production
and Preview both. The build-time vs runtime distinction matters — see
[DEPLOY.md](./DEPLOY.md) §2.

| Variable | Kind | Notes |
|---|---|---|
| `PUBLIC_TURNSTILE_SITE_KEY` | build-time, plaintext | Baked into the HTML; needs a redeploy to take effect |
| `PUBLIC_CF_ANALYTICS_TOKEN` | build-time, plaintext | Web Analytics token, Production only — DEPLOY.md §8.1 |
| `TURNSTILE_SECRET_KEY` | runtime, encrypted | Without it the bot check is skipped |
| `RESEND_API_KEY` | runtime, encrypted | Without it no email is sent |
| `CONTACT_TO` / `CONTACT_FROM` | runtime, plaintext | `CONTACT_FROM` must be on the Resend-verified domain |

## 5. Deployment — the domain move

The Pages build settings are correct and systemformation.com is live. Moving to
tashkeeltech.com is a Cloudflare-side job, step by step in
[DEPLOY.md](./DEPLOY.md) §0:

1. Put tashkeeltech.com on Cloudflare (same account as the Pages project) —
   an apex custom domain on Pages requires it.
2. Attach `tashkeeltech.com` and `www.tashkeeltech.com` to the Pages project.
3. Check the new domain works **before** redirecting the old one.
4. One Redirect Rule on the systemformation.com zone sends every path, on
   `http`/`https` and apex/`www`, to tashkeeltech.com with a 301.
5. Add tashkeeltech.com to Turnstile's hostnames, verify it in Resend, and run
   Search Console's Change of Address.

**Keep systemformation.com registered** for as long as it is on business cards,
signatures or in search results.

Rate limiting still needs the **WAF rate-limiting rule** from DEPLOY.md §5 — on
the tashkeeltech.com zone now.

## 6. Checks that need the live domain

- **securityheaders.com** and **Mozilla Observatory**: the header set is built
  for A+ (CSP with per-script hashes and no `unsafe-inline`, HSTS with preload,
  `frame-ancestors 'none'`, Referrer-Policy, Permissions-Policy, COOP/CORP),
  but the scan can only run against the live site. Run both after the first
  deploy and send me the results.
- **HSTS preload**: `max-age=63072000; includeSubDomains; preload` is set. Only
  submit to hstspreload.org once you are certain every subdomain is HTTPS.

## 7. Legal review

`/privacy/` and `/terms/` no longer carry the "draft for legal review" notice
(owner's decision, 2026-09-27). The privacy policy is written around PDPL
principles (what the form collects, why, retention, transfer conditions, data
subject rights, SDAIA as the complaint route). A review by a qualified Saudi
lawyer is still recommended. Enquiries are kept for 12 months from the last
contact (owner's decision, 2026-09-27).

## 8. Regulatory framework versions

The compliance page cites ECC-2:2024, CCC-2:2024, DCC-1:2022, CSCC-1:2019,
OTCC-1:2022, SAMA CSF and BCM, PDPL and its Implementing Regulations, and CST's
CCRF and CRF (RT08).

These were checked against a current reference set, and ECC-2:2024 was
confirmed as the live version (there is no ECC-3). The regulators' own sites —
nca.gov.sa, sama.gov.sa, sdaia.gov.sa, cst.gov.sa — are unreachable from the
environment this was built in, so the confirmation is second-hand.
**Have someone open each regulator's page and tick the version numbers off
before launch.** A stale version on a compliance page is exactly the detail
your clients will notice.

The page states plainly that tashkeel tech is not certified, accredited or
endorsed by any authority named on it.

## 9. Optional / your call

- **Analytics**: Cloudflare Web Analytics is wired in and switches on with
  `PUBLIC_CF_ANALYTICS_TOKEN` (DEPLOY.md §8.1). The Privacy Policy now says so.
- **Social profiles**: LinkedIn (`linkedin.com/company/tashkeeltech`) is in
  the footer, in `sameAs` in the Organization JSON-LD, and in `llms.txt`.
  Send me any other official profiles (X and so on) and they go in the same
  places — they tie the brand together for search and AI engines.
- **AI training**: `robots.txt` allows search, AI answers *and* model
  training (`ai-train=yes`), which helps the brand appear in AI assistants'
  own knowledge. Say if you would rather opt out of training only.
- **FAQ wording**: `/ar/faq/` and `/en/faq/` restate facts already on the
  site. Read them once as the company's official answers.
- **Google Business Profile**: the national address (2829 Prince Nayef Bin Abdulaziz
  Street, King Fahd District, Riyadh 12271) is now on
  the site and in the structured data. A Business Profile with the same name,
  address and phone strengthens local search and map results.
- **A story for the mark**: the brand book explains the symbol — the T of
  Tashkeel, the three ش dots as hexagonal cubes, the two halves of a shield.
  It would make a strong short section on the About page. Not added, since it
  was not asked for; say the word.
