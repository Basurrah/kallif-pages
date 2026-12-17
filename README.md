# kallif-pages

Static pages for **Kallif («كلّف»)**, the Salla app and mobile app. Served by GitHub Pages at
`https://basurrah.github.io/kallif-pages/`.

These are static pages only: plain HTML and one shared `styles.css`. There is no framework, no build
step, no analytics and no cookies. The only page with a script is `connect.html`.

| File | What it is |
|---|---|
| `index.html` | One line about Kallif and links. Store links are placeholders. |
| `privacy.html` | Privacy policy. Must match exactly what Kallif collects. |
| `terms.html` | Terms of use (template, to be reviewed by a lawyer). |
| `support.html` | Support contacts and a short FAQ. |
| `connect.html` | Meta WhatsApp Embedded Signup page, opened from the app. |
| `404.html` | Not-found page (GitHub Pages uses it automatically). |
| `styles.css` | Shared styles. Brand colour `#0E5E4E`, font IBM Plex Sans Arabic. |
| `kallif-mark.svg` | The Kallif mark. |

## Placeholders to fill before going live
`[SUPPORT_EMAIL]`, `[SUPPORT_WHATSAPP]` (digits only, used in a `wa.me` link), `[WORKING_HOURS]`,
`[HOSTING_REGION]`, `[EMAIL_PROVIDER]`, `[SALLA_APP_STORE_URL]`, `[GOOGLE_PLAY_URL]`, `[APP_STORE_URL]`.

## connect.html
The app opens it as
`connect.html?state=…&app=<Meta app id>&config=<Embedded Signup config id>&fn=<wa-onboard URL>`.

- `fn` must match `https://<project>.supabase.co/functions/v1/wa-onboard`; anything else is refused.
- The page loads the Facebook JS SDK, runs `FB.login` with the WhatsApp Business app coexistence option,
  and POSTs `{action:'finish', state, code, waba_id, phone_number_id, business_id, coexistence}` to `fn`.
- The page holds no secrets. All text it inserts uses `textContent`.
- The page's domain (`basurrah.github.io`) must be added to the Meta app's allowed domains
  (Facebook Login for Business > Allowed domains for the JavaScript SDK).

When the privacy inventory changes in the product, update `privacy.html` and the store data-safety
answers (`bas-hub-cloud/docs/store-listing.md`) together.
