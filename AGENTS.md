# Speedyt — agent guide

Ad-free speed test for Android TV and Google TV. It measures from the TV and says what the line can carry. Open source (MIT), on Google Play.

Read first: `README.md` ("How it measures" and Develop), `CONTRIBUTING.md`.

## Check your work

```
./check.sh          # :app:testDebugUnitTest, :app:lintDebug, :app:assembleDebug
./check.sh usage    # prints telemetry=none
```

Needs JDK 17 or newer and the Android SDK (`local.properties`, gitignored). Run `./check.sh` before you push.
`git config core.hooksPath .githooks` once per clone turns on the repo's commit and push hooks.

## Layout

One Gradle module, `app/`. Kotlin sources are in `app/src/main/kotlin/com/fabriquefutur/speedyt/`:

- `engine/` — pure Kotlin. The transport sits behind an interface and the clock is injected, so tests run in virtual time.
- `analysis/` — the judgement: bufferbloat grade, Wi-Fi band and signal, tips, `Thresholds.kt`.
- `net/` — `ConnectionReader.kt`. `data/` — history storage. `ui/` — Compose for TV screens.
- `docs/` — `index.md`, `privacy.md`, `PLAY-STORE.md`, `play/` (store listing and screenshots).
- `tools/make-banner.swift` redraws the TV banner (macOS).

## Conventions

- Measurement and verdict logic stays in `engine/` and `analysis/`, with a unit test. The UI only shows results.
- Change a threshold only in `analysis/Thresholds.kt`, and update `AnalysisTest.kt` with it.
- The app has no analytics, no ads and no accounts. The test talks only to the speed-test endpoints named in `README.md`.
- Everything committed is in English. Exception: `app/src/main/res/values-es`, `values-ru` and `docs/play/listing/<lang>/` stay in their language. Never translate them.
- Add a new UI string to `values`, `values-es` and `values-ru` together.

## Do not touch

- `docs/readme/*.svg` — drawn from `docs/readme/spec.json`. Edit the spec, not the SVGs.
- `.github/made-by.svg`, `.github/egg/xmas.svg` and the `Made by` footer in `README.md`.
- `.githooks/` — written by a tool. Never bypass hooks with `--no-verify`.
- Signing files, `*.jks`, `*.keystore`, `local.properties`. Never commit a key or a secret.
- `docs/PLAY-STORE.md` and `docs/play/` are the store answers. Change them only with the feature they describe.

## Pull requests

Open a pull request; the owner merges. One logical change per PR. Merge commits, never squash. Never force-push.
