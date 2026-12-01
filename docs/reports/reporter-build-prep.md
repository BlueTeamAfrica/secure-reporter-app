# Reporter build prep (no build run)

Date: 2026-12-01. Branch `release/reporter-build`, from `feat/phase2b` @ 9190619. Nothing was built and no EAS or Expo settings were changed. No secrets were printed.

## Summary

| # | Item | Result |
|---|---|---|
| 1 | Screen-capture protection | **ON.** `usePreventScreenCapture()` is active in `RootLayout` (`app/_layout.tsx:69`). The only thing that could turn it off was the Diagnostics switch (`src/diagnostics/screenCaptureToggle.ts`), now deleted. Nothing in `app/` or `src/` calls `allowScreenCapture*` any more, and no flag gates the hook. |
| 2 | Diagnostics removed | Deleted: `app/settings/storage-check.tsx`, `src/diagnostics/` (incl. "Simulate interrupted erase" + test), `src/state/storageDiagnostics.ts`, `src/lib/vault/kdfBenchmark.ts` + test, `src/lib/env/testBuild.ts` (`IS_TEST_BUILD`), `getLastUnlockDurationMs` and its timing in `src/state/device.ts`. Settings: 3 s long-press on the title and the Diagnostics row removed. `diagnostics`/`diagnosticsHint` strings removed (en + ar). |
| 3 | `reporter` profile | Already present and correct (unchanged): `{"environment":"production","distribution":"internal","autoIncrement":true,"android":{"buildType":"apk"}}`. No `env` block, so no `EXPO_PUBLIC_TEST_BUILD`. `src/config.test.ts` asserts that. |
| 4 | console stripping | Applies. `babel.config.js` has `env.production` → `transform-remove-console`. The Android release bundle step `expo export:embed` (non-dev) runs `setNodeEnv("production")` (`@expo/cli/build/src/utils/nodeEnv.js:67-69`: `NODE_ENV = NODE_ENV \|\| mode; BABEL_ENV = BABEL_ENV \|\| NODE_ENV`). Local check: Babel on `src/lib/submissions.ts` leaves 0 `console.` calls with NODE_ENV=production and 1 with development. |
| 5 | Anonymous sign-in before each submission | **NOT DONE: needs your decision.** See below. |
| 6 | Payload / encryption | Unchanged. `src/lib/submissions.ts` and `src/lib/crypto/` untouched. |
| 7 | Obsolete EAS variables | No code reads them (grep over the repo excluding docs/node_modules: 0 hits outside docs). Commands below. |
| 8 | Checks | `npx tsc --noEmit` OK; `npx expo lint` exit 0, no warnings; `npm run test:vault`: 155 tests, 155 pass, 0 fail. |

## Item 5: why it is not done

The app has **no Firebase Auth at all**: no `firebase/auth` import, and no `signInAnonymously` in code or git history. Submissions go through an unauthenticated Firestore REST POST with only the API key (`src/lib/submissions.ts:76,102-108`). Supabase uses the anon key with `persistSession:false` (`src/lib/supabase/client.ts`). So:
- The deleted anonymous users have **no effect** on build 1.0.0 (2) or on this branch. There is no stored Firebase identity to go stale.
- "Sign in again when the stored user is gone" would mean **adding** an auth layer, which is new design, not prep. That means: `firebase/auth` with React Native persistence (or no persistence: a new anonymous user on every start), getting an ID token before each send, and an `Authorization: Bearer` header on the REST call. It needs no payload or encryption change, so step 6 doesn't block it. But it changes what the server learns: a persistent anonymous uid is a stable per-device identifier for every submission, which is a privacy decision for this app. It also needs Anonymous sign-in enabled in the Firebase console, and the desk's create rule changed in step with it.
- Interaction: the desk task `fix/firestore-create-rules` planned `request.auth != null`. Deployed without item 5 shipped, it would block **every** reporter submission (see blueteam-secure-desk `docs/reports/firestore-create-rules.md`).

## Commands for you

Build (once item 5 is decided): `npx eas-cli build --platform android --profile reporter`

Tag after the build: `reporter-1.0.0-N` on the commit built, where N is the build number EAS assigns (≥ 3, since 1.0.0 (2) was the last preview build).

Delete obsolete EAS variables. List first, then delete per environment where each one exists:
- `npx eas-cli env:list production`
- `npx eas-cli env:delete production --variable-name EXPO_PUBLIC_ATTACHMENT_RELAY_BASE`
- `npx eas-cli env:delete production --variable-name EXPO_PUBLIC_ATTACHMENT_RELAY_KEY`
- `npx eas-cli env:delete production --variable-name XPO_PUBLIC_SUPABASE_ANON_KEY`
- Repeat with `preview` / `development` if `env:list` shows them there. Add `--scope account` if a variable is account-scoped.

## Post-build APK checks (in addition to checklist §3/§4)

- `aapt dump badging` / `apkanalyzer manifest print`: no `android:debuggable="true"`; `allowBackup=false`; permissions match checklist §3.
- Bundle (`assets/index.android.bundle`, Hermes bytecode, so use `strings`): none of "Storage counts and speed test", "Simulate interrupted erase", "Screenshot blocking", "Diagnostics", "storage-check"; none of the log tags `[SYNC]`, `[SEND:supabase]`, `[firebase] init`, etc.
- FLAG_SECURE on the phone: a screenshot on the PIN screen, home, editor and the notes (cover) app is refused; the recent-apps thumbnail is blank; screen recording shows black.
- Settings: no Diagnostics row; a 3 s hold on the title does nothing.
- Settings shows version `1.0.0 (N)` with N ≥ 3.

## Checklist update (`docs/final-build-checklist.md`)

- §1 check: the grep is now expected to return **nothing** (testBuild.ts removed). Added a status line: items 1–5 done on this branch.
- §2: added how console stripping applies (don't set `NODE_ENV` in the profile or EAS vars), and that no earlier build used `reporter`, so N ≥ 3.

## Diff stat

13 files changed, 6 insertions(+), 951 deletions(-): `app/_layout.tsx`, `app/settings/index.tsx`, `app/settings/storage-check.tsx` (deleted), `docs/final-build-checklist.md`, `src/diagnostics/*` (3 deleted), `src/i18n/strings.ts`, `src/lib/env/testBuild.ts` (deleted), `src/lib/vault/kdfBenchmark{,.test}.ts` (deleted), `src/state/device.ts`, `src/state/storageDiagnostics.ts` (deleted).

## Not verified

- EAS `production` environment values ("production endpoints only"). Only the profile was checked. Values live in EAS and were not read.
- FLAG_SECURE on a device, and the bundle contents of a real APK (no build run).
- `compareImplementations` in `src/lib/vault/scryptSelect.ts` is now only used by its tests (Diagnostics was the only app caller). Left in place; harmless.
