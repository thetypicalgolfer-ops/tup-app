# Texas United Patriots — the iPhone app

The App Store app for [texasunitedpatriots.org](https://texasunitedpatriots.org): a native Capacitor 8 shell that
opens the live site, so every daily story is in the app the moment it publishes (no app update needed), plus the
things a website can't do:

- **Native breaking-news alerts** (Apple Push Notification service). The site's `/app.js` asks once, gets the
  phone's APNs token and saves it with `/api/push` (`action: "subscribe_native"`).
- **Save story → read offline.** Saved stories live in the phone's own storage (Capacitor Preferences, key
  `tup_saved`). With no internet the app opens `www/offline.html`, the saved-stories reader.
- **The native share sheet** for every Share button on the site.
- App icon and splash from the site's Lone Star logo (`resources/`).

Members sign in with the same email and password as the website. Payments open Stripe in Safari, and the site's
`app_claim` flow signs her in when she comes back. The app counts as its own device (2-device limit). There is no
© back way in inside the app.

App id `org.texasunitedpatriots.app` · home-screen name **TX Patriots** · iPhone only · US App Store only.

## Build (no Mac needed)

Every push to `main` runs `.github/workflows/ios.yml` on GitHub's macOS 26 / Xcode 26 runners:

| Job | What it does | Needs |
| --- | --- | --- |
| `simulator` | Builds unsigned, installs in an iPhone simulator, opens the live site, saves screenshots as the run's `simulator-screens` artifact. | Nothing |
| `testflight` | Signed archive → TestFlight upload (never submits for review). Skips, green, until the secrets exist. | Repo secrets `APPLE_TEAM_ID`, `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8` |

Locally (Linux is fine for everything except compiling):

```bash
npm ci
npx cap sync ios      # after changing capacitor.config.json or plugins
```

## The Apple account (one time)

1. **D-U-N-S number** for Texas United Patriots (free; developer.apple.com/enroll/duns-lookup). Up to 5 business
   days. The legal name, address and phone must match the business records exactly.
2. Rick's **Apple ID** with two-factor authentication on.
3. **Enroll as an Organization** at developer.apple.com/programs/enroll (US$99/year), so the App Store shows
   "Texas United Patriots" as the seller. Apple may phone to verify.
4. **App Store Connect:** New App → iOS, name "Texas United Patriots", bundle id `org.texasunitedpatriots.app`,
   SKU `tup-app`. Availability: **United States only**.
5. Users and Access → Integrations → App Store Connect API → **Generate key** (role: App Manager). Download the
   `.p8` once. Put the four values in GitHub → this repo → Settings → Secrets and variables → Actions.
6. Certificates, Identifiers & Profiles → Keys → **Apple Push Notifications service (APNs) key**. Its `.p8`, Key ID
   and the Team ID go in the **website's** Vercel env (`APNS_KEY_P8`, `APNS_KEY_ID`, `APNS_TEAM_ID`), not here.
7. Push to `main` (or Actions → iOS → Run workflow). The build lands in TestFlight; install it on an iPhone first.

**Never commit** a `.p8`, `.p12` or provisioning profile; `.gitignore` blocks them.

## Before submitting for review

- Payments: the app sends members to the website's Stripe checkout (in Safari). That's allowed on the US App
  Store under the 2025 Epic v. Apple injunction, which is still being fought in court. Re-check Apple's rules
  right before submitting.
- Listing: privacy policy https://texasunitedpatriots.org/privacy.html, App Privacy label (collects contact info
  for members only; no tracking), screenshots for the 6.9" iPhone, the review note explaining the native features
  (alerts, offline saved stories, share).
