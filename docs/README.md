# Cooqee CMP — Documentation Index

This folder contains everything a Cooqee customer needs to integrate and
configure Cooqee with Google's Consent Mode v2, IAB TCF v2.2, and Google
Tag Manager. Every page here is referenced in Cooqee's CMP Partner
Program audit submission.

## Pages

- [**installation.md**](installation.md) — How to install the Cooqee
  GTM template on a new site, including script tag, GTM configuration,
  and verification steps.
- [**consent-mode-basic-vs-advanced.md**](consent-mode-basic-vs-advanced.md)
  — The difference between Basic Consent Mode (tag blocking) and
  Advanced Consent Mode (U+C). Explains when to pick each and how to
  switch.
- [**google-banner-requirements.md**](google-banner-requirements.md) —
  How to build a Cooqee banner that meets Google's CMP Partner Program
  banner requirements, including the mandatory Google Business Privacy
  link and the recommended template wording.
- [**gtg-and-consent-mode.md**](gtg-and-consent-mode.md) — How Google
  Tag Gateway (GTG) interacts with Cooqee Consent Mode, how to verify
  whether a tag is enrolled in GTG, and what to do when Cooqee's debug
  mode detects a "late consent" signal.

## Official Google documentation referenced by Cooqee

- [Consent Mode v2 Developer Guide](https://developers.google.com/tag-platform/security/guides/consent)
- [Consent Mode Advanced (U+C) Implementation](https://developers.google.com/tag-platform/security/guides/consent-advanced)
- [Google Tag Gateway Overview](https://support.google.com/tagmanager/answer/15161513)
- [GTM Community Template Gallery — Submission Guide](https://developers.google.com/tag-platform/tag-manager/templates/gallery-submission)
- [Google Business Privacy](https://business.safety.google/privacy/)
- [IAB TCF v2.2 Policy](https://iabeurope.eu/tcf/)
- [CMP Partner Program Overview](https://developers.google.com/tag-platform/security/guides/cmp-partner-program)

## Support

If any step is unclear or you need a configuration we don't cover,
email `contact@cooqee.com.tr` with your customer id and we will reply
within one business day. Technical escalations and Google-related
audit questions can be sent to the dedicated inbox:
`google-support@cooqee.com.tr`.

## Change log

- **2026-12-01** — Added Basic vs Advanced Consent Mode doc; added
  Google-banner-requirements walkthrough; expanded index; added the
  Google Business Privacy link to the banner footer in
  `cooqee-banner.js` (v1.4+).
- **2026-10-27** — Added GTG + Consent Mode doc; initial docs folder.
