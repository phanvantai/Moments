# Littlemark 1.0 — Release Checklist

Status: In progress · Started 2026-10-29

Decisions (2026-10-29):

- iCloud sync **off** for 1.0 — data stays on device; sync is a v1.x feature.
- **iPhone only** for 1.0 (`TARGETED_DEVICE_FAMILY = 1`).
- **Grid view stays in** — re-enable the toggle and test pagination.

## Phase A — Code (Claude, TDD)

Do these in order. Each item: write tests → implement → targeted tests → full suite → commit.

- [x] **A1. Safe persistence**
  - [x] `VersionedSchema` (V1) + `SchemaMigrationPlan` for `SDMoment` / `SDMediaItem` / `SDUser` (`LittlemarkSchema.swift`)
  - [x] `ModelConfiguration(cloudKitDatabase: .none)` (`ModelContainerFactory.swift`)
  - [x] No `fatalError` on store load — `AppLaunchViewModel` + `StoreErrorView` with retry
  - [x] Remove CloudKit / `aps-environment` entitlements and the `remote-notification` background mode
  - Optional later: turn off iCloud + Push Notifications on the App ID in the developer portal
- [x] **A2. Stream videos to disk** — videos and voice recordings are moved into place by URL (`importMedia` / `importVoiceNote`); removed the unused `GalleryPickerView`
- [x] **A3. No orphan media files** — `removeMedia` / `removeVoiceNote` delete their files (+ video thumbnails); leaving the capture flow calls `discardDraft()`
- [x] **A4. Speech recognition** — `SpeechRecognitionPolicy`: on-device only, locale follows the app language; no on-device model → saved without transcript
- [x] **A5. Apple Weather attribution** — `WeatherAttributionView` (mark + "Other data sources") under the weather on Review and Detail
- [x] **A6. iPhone only** — `TARGETED_DEVICE_FAMILY = 1`
- [x] **A7. Grid view** — toggle back on; fixed grid order (was reversed) and the jump-to-end when older pages load (grid + timeline)
  - [x] Checked paging in the app with 80 demo moments (grid + timeline)
- [x] **A8. Privacy manifest** — `PrivacyInfo.xcprivacy` (UserDefaults reason `CA92.1`, no tracking, no collected data)
- [x] **A9. Cleanup** — remove `[Gallery]` debug `print`s and other leftover logging
- [x] **A11. Privacy policy + support links in Settings** (guideline 5.1.1)
- [x] **A12. Found while testing:** category labels were Vietnamese in every language; timeline stopped after 2 pages; grid could open at the top; review date row was off-center
- [x] **A10. Dynamic Type** — the fixed-size text labels (timeline date/time, grid category badges) use text styles, capped at xxxLarge; remaining fixed sizes are icons/emoji

## Phase B — Store & device

- [x] Privacy policy, support and landing pages written (`littlemark-landing/`, en/vi/ja)
- [ ] **Host the site**: repo made public (2026-11-27), GitHub Pages deployed via Actions —
  live at https://phanvantai.github.io/Moments/. Still needs DNS `littlemark CNAME
  phanvantai.github.io` (DNS-only) on Cloudflare (taiphanvan.dev) for the custom domain.
- [x] App Store metadata en/vi/ja (`APP_STORE_METADATA.md`) and saved as the Shipdeck listing draft
  (name, subtitle, promo, keywords, description, URLs, copyright, review contact + notes, manual release)
- [x] Push the listing draft to App Store Connect — store text pushed 2026-11-27; only the 5 review-contact fields remain, held back until contactPhone is set
- [ ] Review contact phone number (App Review needs one; still missing — the last listing blocker)
- [x] Category: Lifestyle / Photo & Video · content rights declared · age-rating questionnaire answered (all none) · Free · all countries
- [ ] App Privacy "Data Not Collected" in App Store Connect (no API — web UI only) · EU trader status
- [x] Screenshots 6.9" en/vi/ja (`screenshots/appstore/`, taken by `AppStoreScreenshots` UI test)
- [x] Upload screenshots to App Store Connect (APP_IPHONE_67, en/vi/ja, 2026-11-27)
- [x] **Upload build 9** (2026-11-27): the "No Accounts" note was stale — the Xcode account was
  signed in all along. Shared the `Littlemark` scheme, archived with `xcodebuild archive
  -allowProvisioningUpdates` and uploaded via `-exportArchive` (destination upload).
  `develop` merged to `main` via PR #6/#7.
- [x] Select build 9 for version 1.0 (attached 2026-11-27; build 3 expired)
- [ ] TestFlight on a real device + device QC (launch < 1s, smooth scrolling with hundreds of moments)
- [ ] Optional: turn off iCloud + Push Notifications on the App ID (the app no longer uses them)

## Phase C — Submit

- [ ] Submit 1.0 for review
- [ ] Release (manual release is set — release when you're ready after approval)
