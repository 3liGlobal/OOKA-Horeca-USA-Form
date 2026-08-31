# OOKA-Horeca-USA-Form

> 3LI Global — AIR Global integration estate. Generated 2026-08-31 by the US-Infrastructure audit. Facts below are drawn from this repo's code; anything not directly evidenced is marked _unverified_.

## Connected Resource
- **Azure resource:** none — static HTML/CSS/JS page (no `.github/workflows`, no Azure Function config in the repo)
- **Deploy trigger:** _unverified_ — no CI/CD workflow is committed; hosting is external to this repo
- **Talks to:**
  - **Zoho Forms** — the form `POST`s (multipart) to `https://forms.zohopublic.com/airglobal/form/OOKAHorecaForm/formperma/pMITcKEny-VmgrumsKfq7XSLp7l6gIeuahBIvFLKyU4/htmlRecords/submit`, which feeds the AIR Global (`airglobal`) Zoho tenant / Zoho CRM
  - Links out to `https://us.ooka.com/content/terms-and-conditions`

## What It Does
A public web lead-capture form for OOKA's USA HoReCa (hotel/restaurant/café) channel. Visitors fill in their details and submit; the submission is recorded in AIR Global's Zoho Forms/CRM.

## Why It Exists
It is the front-end capture point for OOKA HoReCa prospects in the US market, feeding leads into the same Zoho CRM ecosystem that the ERP/Zoho service-bus functions integrate with. It is a static exported form (Zoho Forms "HTML Records" export) bundled with the OOKA brand fonts (Brandon Grotesque) so it can be hosted/embedded on an OOKA property rather than served from Zoho directly.

## How It Works
1. `index.html` renders a Zoho Forms export titled "OOKA Horeca Form"; field `name` attributes are Zoho-generated and must not be changed or submissions come through empty.
2. Client-side `js/validation.js` runs `zf_ValidateAndSubmit()` on submit to validate fields.
3. On success the browser `POST`s directly to the Zoho `formperma` submit URL; Zoho records the entry (and can push to Zoho CRM per the tenant's form→CRM integration).
4. Hidden Zoho fields `zf_referrer_name`, `zf_redirect_url`, `zc_gad` are present but empty (no post-submit redirect configured; a terms checkbox links to us.ooka.com).
- **Operator note:** the submit target and field names are hard-wired to the specific Zoho form `formperma`; changing the form in Zoho requires re-exporting the HTML. `Fonts/` holds the Brandon Grotesque family used by the layout.

---
_Environment:_ Production (single public form; no environment suffix in the repo — inferred)
_Runtime:_ static HTML/CSS/JS (jQuery via googleapis CDN; no server component)
