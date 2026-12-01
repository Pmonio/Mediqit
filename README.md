# Mediqit

A healthcare supplies and home diagnostics startup website with a pre-launch waitlist. This repository demonstrates web product development, API integration and privacy-conscious subscriber handling.

## Engineering features

- Responsive website and progressive web app with offline navigation.
- Waitlist API with input validation, consent records and duplicate rejection.
- Brevo contact synchronization and private Blob persistence.
- Instance-local throttling and automated validation tests.

## Local verification

```sh
npm ci
npm test
```

Tests cover validation, consent, throttling and persistence failures without writing live subscriber data.

## Maintenance and verification

- `npm ci` installs the locked dependencies; `npm test` tests validation, plus-address emails, consent records, local throttling and persistence failures without writing live subscriber data.
- Brand images are static HTML. `assets/mediqit-wordmark-small.webp` is the approved wordmark resized to 435 × 145 for the 145px display size.
- `styles.css` owns shared and scoped homepage rules. Page-specific CSS remains separate. Do not reintroduce JavaScript image/style overrides.
- Update the asset version in HTML and `sw.js`, and bump the `mediqit-pwa-` cache name whenever a cached resource changes. Offline navigation uses cached pages or `/offline.html`; API requests are never cached.
- Waitlist summaries remain private at `waitlist/<email-hash>.json`. Consent submissions are preserved separately at `waitlist-consents/<email-hash>/<event-id>.json`. Deletion/retention requests must include both prefixes for that email hash. Exports should read only `waitlist/`, not the consent archive.
- The in-memory limiter is instance-local defence in depth, not a global abuse quota. Configure a narrowly scoped platform rate-limit rule for `POST /api/waitlist` before paid acquisition; log first and review shared-IP traffic before enforcing.
- Launch-list signups require `BREVO_API_KEY` and `BREVO_WAITLIST_LIST_ID`. The API synchronizes a contact to Brevo before creating the private Blob record so a provider outage cannot produce a false-success response. Brevo contact updates are idempotent; the Blob record remains create-once for duplicate rejection.
