# Creating a Banner That Meets Google's CMP Requirements

This page walks a Cooqee customer through the specific banner-content
requirements Google checks during its CMP Partner Program audit, and how
to satisfy each one from the Cooqee Ajans panel. If you follow this guide
end to end your banner will pass every Google CMP banner check.

## Reference

- Google CMP Partner Program banner guidelines:
  <https://developers.google.com/tag-platform/security/guides/cmp-partner-program>
- Google Business Privacy page (the mandatory link):
  <https://business.safety.google/privacy/>
- Consent Mode v2 reference:
  <https://developers.google.com/tag-platform/security/guides/consent>

## The three required banner elements

Google's audit explicitly checks that every banner you publish contains:

1. **A plain-language explanation that data is collected for
   personalisation and analytics purposes.** This can be the banner's main
   message or the preferences centre description. Hiding it behind a
   "Learn more" link is allowed as long as the explanation is reachable
   without leaving the banner.
2. **A visible link to <https://business.safety.google/privacy/>.** The
   link must be *inside* the banner surface — not just on a linked privacy
   policy page. Cooqee renders this link automatically on every banner;
   you do not need to add it manually.
3. **An affirmative consent option.** A clearly labelled "Accept All"
   button (or equivalent per language) that grants consent to all
   non-mandatory categories in one click.

## Step-by-step setup in Cooqee

### Step 1 — Write the explanation

1. Open **Ajans → Web Sitelerim → <your site> → Banner Editör**.
2. In the *Çoklu Dil* tab, pick a language.
3. Fill the **Mesaj** (Message) field with wording that covers:
    - The fact that cookies / similar technologies are used.
    - The purposes: personalised advertising, analytics / measurement, and
      functional needs.
    - A note that the visitor can configure or reject non-essential
      cookies.
4. Example Turkish copy (copy–paste, then adapt to your brand voice):

   > "Sitemiz, kullanıcı deneyimini geliştirmek, trafik analizi yapmak ve
   > kişiselleştirilmiş reklam içerikleri sunmak için çerezler kullanır.
   > Google gibi iş ortaklarımız bu amaçlarla verilerinizi
   > işleyebilir. Yalnızca gerekli çerezleri kabul etmeyi seçebilir veya
   > tercihlerinizi yönetebilirsiniz. Daha fazla bilgi için Google
   > Gizlilik Politikası'na ve altta yer alan Çerez Politikamıza
   > bakabilirsiniz."

5. Repeat for each language you support. Cooqee's auto-detect falls back
   to Turkish if the visitor's browser language is missing.

### Step 2 — Confirm the Google link is enabled

The Google Business Privacy link is rendered by Cooqee automatically on
every banner. It appears in the footer area of the banner next to your
own Çerez Politikası link. You do not configure it per site.

To verify:

1. Open any of your sites in a fresh incognito window.
2. Confirm the banner shows two links at the bottom: your *Çerez
   Politikası* and *Google Gizlilik Politikası*.
3. Click *Google Gizlilik Politikası* — it must open
   <https://business.safety.google/privacy/> in a new tab.

If you do not see this link, update Cooqee to the latest banner script
(`/scripts/cooqee-banner.js`) — the link shipped from 2026-12 onward.

### Step 3 — Confirm the Accept button exists

1. Open **Ajans → Banner Editör → *Çoklu Dil* tab**.
2. Verify **Kabul Butonu** (Accept Button) has a value in every language.
   Suggested default: *"Tümünü Kabul Et"* / *"Accept All"*.
3. In the *Özellikler* tab, keep **"Reddet" butonunu göster** on so the
   banner shows an equally-prominent Reject option next to Accept
   (KVKK-required).

### Step 4 — Enable recommended UI defaults

In the **Ajans Paneli → Temalar** page:

- **Position**: `bottom` or `modal-center`. Either is allowed; both make
  the banner unmissable.
- **Theme**: `light` or `dark` — pick what matches your site. Keep a
  **4.5:1 contrast ratio** between text and background so the buttons
  read clearly.
- **Hide "Powered by Cooqee"**: off, unless your contract explicitly
  removes the credit.

In the **Özellikler** tab:

- **"Reddet" butonunu göster**: **on** (KVKK-required and Google-recommended).
- **"Tercihleri Yönet" butonunu göster**: **on** — granular consent is
  required for every non-mandatory category.
- **Otomatik çerez tablosunu tercihler penceresinde göster**: **on** —
  lists the vendor, purpose, and retention for every detected cookie.
- **Çerez Ayarları Butonu (Yüzen Simge)**: **on** — KVKK Art. 7(3)
  requires withdrawal of consent to be as easy as granting it.

## Recommended template in the Cooqee UI

When you are enabling Consent Mode without a TCF integration (i.e. a
Turkish site that does not sell ads to EEA/UK via IAB-style auctions),
Cooqee's admin panel actively recommends the template described above
on the *Temalar → Banner Önerisi* card. The recommendation surfaces:

- The three Google-required elements (explanation + Google link + Accept).
- The link to this document for the full checklist.
- A one-click **"Google-önerilen şablonu uygula"** button that writes the
  default copy into the current language's translation.

## Pre-publish checklist

Before you publish the banner to live traffic, open an incognito browser
and verify:

- [ ] Banner opens on first visit (no prior cookie).
- [ ] Banner text explains personalisation + analytics purposes.
- [ ] The *Google Gizlilik Politikası* link is visible and opens
      `business.safety.google/privacy/`.
- [ ] *Tümünü Kabul Et* / Accept All button is present and labelled.
- [ ] *Reddet* / Reject All button is present with equal visual weight.
- [ ] *Tercihleri Yönet* opens a granular panel with one toggle per
      category.
- [ ] When TCF is enabled for the site, the preferences panel shows the
      *IAB Ayrıntılı İzinler* (IAB Purposes) tab with 11 purposes.
- [ ] A floating *Çerez Ayarları* icon reopens the banner after consent.

If every box is checked, the banner meets Google's CMP banner
requirements.

## What auditors will do

When Google's CMP Partner audit team visits your test site they will:

1. Open the site from a fresh browser profile.
2. Inspect the banner for the three required elements above.
3. Look for the Google link inside the banner (NOT just on a linked
   privacy policy page).
4. Open the preferences centre to confirm granular toggles exist and that
   mandatory categories are clearly marked.
5. Open the IAB purposes tab if TCF is enabled.
6. Confirm the floating settings icon lets them re-open the banner.

If any of these checks fail, the audit returns *Fail / Need More Work*
and the full partner-program review is paused.

## Troubleshooting

**"The Google link is missing."**
Deploy the latest `cooqee-banner.js` — the link was added in the
December 2026 release. Hard-refresh the test page with Ctrl+Shift+R to
bust the browser cache.

**"The banner says 'Analitik' and 'Pazarlama' only."**
That is fine — those are the four Cooqee categories. The IAB TCF
purposes are a *separate* surface, reached from the left side panel in
the preferences centre. If the panel is not visible, open
**Ajans → TCF Settings** and toggle **"IAB TCF v2.2'yi Etkinleştir"**
on. From 2026-12 onward, the IAB panel shows regardless of visitor
location when TCF is enabled.

**"The Accept button goes to a spinner but never finishes."**
Open browser DevTools → Network tab, refresh, and watch for the
`/ConsentApi/Save` call. If it returns a non-200 status, the first-party
cookie is still written locally but the server record isn't; email us a
screenshot of the network response at `contact@cooqee.com.tr`.

For any other issue, write to `contact@cooqee.com.tr` with the URL and a
3-5 second screen recording — we reply within 1 business day.
