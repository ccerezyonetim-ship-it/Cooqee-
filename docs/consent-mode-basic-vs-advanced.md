# Consent Mode: Basic vs Advanced

This page explains the two Consent Mode implementation modes Cooqee supports,
how they differ in behaviour, and how to switch between them. The modes map
directly to Google's own terminology:

- **Basic Consent Mode** — Google tags are *blocked from loading* until the
  visitor has made a consent decision. Nothing fires before the Cooqee banner
  receives Accept / Reject.
- **Advanced Consent Mode** (also called U+C, "Update + Consent") — Google
  tags are *allowed to load* from the first page view, but they run under
  the Consent Mode default state (all denied, except security_storage).
  When the visitor accepts, an update command upgrades them in place; no
  tag restart is needed.

Both modes are KVKK- and GDPR-compliant. The difference is purely how Google
tags behave while they are waiting for the visitor's decision.

## Reference

- Google Consent Mode overview:
  <https://developers.google.com/tag-platform/security/guides/consent>
- Google Consent Mode advanced (U+C):
  <https://developers.google.com/tag-platform/security/guides/consent-advanced>
- Google Tag Manager — Consent Mode template guide:
  <https://developers.google.com/tag-platform/tag-manager/templates/consent-apis>

## Basic Consent Mode (blocking)

Behaviour on the page:

1. Cooqee injects the Consent Mode default command (`ad_storage=denied`,
   `analytics_storage=denied`, `ad_user_data=denied`, `ad_personalization=denied`,
   `security_storage=granted`) **before** any Google tag runs.
2. Google tags are **blocked** (they do not send any request to Google) until
   the visitor clicks Accept / Reject or makes a granular selection.
3. On Accept: Cooqee fires the Consent Mode update command, Google tags
   load for the first time, and they read the granted state.
4. On Reject: no Google tags load at all. Only the default signal is on
   the page.

**When to pick Basic**

- You never want any Google request sent before consent (strictest KVKK
  interpretation).
- You accept a small measurement loss — Google can't model conversions
  from rejected visitors because it never saw them at all.

**Trade-offs**

- Guaranteed no tag firing pre-consent.
- Conversion modelling loses ~15–30% of signal, because denied / pre-consent
  pageviews are invisible to Google.
- Cannot be used with Google Tag Gateway (GTG) — GTG injects tags before
  Cooqee can block them. See `gtg-and-consent-mode.md`.

**How to configure in Cooqee**

- In your Ajans panel → *Consent Mode Settings* → set **Mode** to **"Basic"**.
- In your GTM container, keep "URL passthrough" **on** and "Ads data redaction"
  **on** so the browser reconstructs some signal via URL parameters.
- Make sure the Cooqee GTM template tag fires on *Consent Initialization — All
  Pages* (not on *All Pages*), so it is the very first thing that runs.

## Advanced Consent Mode (U+C, non-blocking)

Behaviour on the page:

1. Cooqee injects the Consent Mode default command exactly like Basic.
2. Google tags **do** load, but they run in "denied" mode: no cookies, no
   user ids, only cookieless pings used for conversion modelling.
3. On Accept: Cooqee fires the update command, Google tags upgrade in place
   and start sending full signals (cookies, user ids, etc.).
4. On Reject: tags keep running in denied mode. They continue sending
   cookieless pings so Google can model conversions behavioural-ly.

**When to pick Advanced**

- You run Google Ads / GA4 and need conversion modelling to fill in the
  gap from visitors who never clicked Accept.
- Your site is enrolled in Google Tag Gateway (GTG) — see the GTG doc
  for why Basic is incompatible there.
- You use Data Transmission Controls or Global Consent Defaults in your
  Google Ads account.

**Trade-offs**

- Google still makes cookieless requests pre-consent — technically a
  "network connection" to Google. Some strict KVKK interpretations treat
  that as needing prior consent; discuss with your DPO.
- Conversion signal recovery is 70–95% vs. a pre-GDPR baseline.
- Easier integration — no load-order constraints with other tags.

**How to configure in Cooqee**

- In your Ajans panel → *Consent Mode Settings* → set **Mode** to **"Advanced
  (U+C)"**.
- Enable **Data Transmission Controls** in your Google Ads account.
- Enable **Global Consent Defaults** in GA4 → Admin → Data collection and
  modification → Data streams → your stream → Consent settings.
- Keep "URL passthrough" **on** and "Ads data redaction" **on** in the
  Cooqee template.

## Switching between modes without re-building the banner

Both modes are produced by the same GTM template. The checkbox in the
template's *Advanced* group literally only decides which Consent Mode
default command gets fired first. No other tag has to change.

To switch:

1. Open your GTM container.
2. Edit the tag that uses the Cooqee CMP template.
3. In the *Advanced* group, flip **Advanced Consent Mode (U+C)** on or off.
4. Publish the container.

That is the only operation. The same banner, the same cookies, the same
IAB TCF string, the same Cooqee admin panel.

## Picking a mode — decision tree

```
Is your site using Google Tag Gateway (GTG) today, or do you plan to
enable it in the next quarter?
├── Yes  ──► Advanced (U+C). Basic is incompatible with GTG.
└── No
    ├── Do you run Google Ads conversions where recovered signal
    │   from modelled conversions is material to your reporting?
    │   ├── Yes  ──► Advanced (U+C).
    │   └── No
    │       └── Does your DPO require that NO Google request be made
    │           before explicit consent?
    │           ├── Yes  ──► Basic.
    │           └── No   ──► Advanced (U+C) is Google's recommendation.
```

## FAQ

**Can we start Basic and migrate to Advanced later?**
Yes — the Cooqee cookie that records the visitor's choice is mode-agnostic.
Visitors who already accepted keep their consent valid after you flip the
mode. Visitors who rejected keep their rejection too; in Advanced they will
simply see cookieless pings from that point on.

**Does Cooqee's banner change between modes?**
No. The visible banner, categories, and granular TCF purposes are identical.
Only the way Google tags behave while they wait changes.

**What about non-Google tags (Meta Pixel, LinkedIn Insight, etc.)?**
Those are controlled by the Cooqee script-blocking mechanism and are
independent of Consent Mode's basic / advanced split. They are blocked
pre-consent in both modes. See `installation.md` for how to wrap them.

If your situation is not covered here, email `contact@cooqee.com.tr` with
the URL and your Google Ads customer id and we will reply with a
specific recommendation.
