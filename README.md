# tcg-miner_twa

Android app that ships the `tcg-miner_website` PWA to Solana Seeker (dApp Store / sideload). It
holds no product code: the app is a WebView that opens the website full screen, so a web deploy is
an app update.

Generated with the Solana Mobile WebView shell (`npx solana-mobile webshell`). No CI/CD: builds are
made locally.

## Why not a TWA

This repo used Bubblewrap (Trusted Web Activity, rendered by Chrome). Chrome's Local Network
Access blocks the page from reaching the wallet over the local socket, so Mobile Wallet Adapter
hangs inside a TWA. The webshell renders the site in the app's own WebView, which has no such
check ([docs](https://docs.solanamobile.com/recipes/general/publishing-a-web-app)). Side effect:
no Digital Asset Links or `assetlinks.json` are needed any more.

## Environments

| Env | Opens | Package id |
| --- | --- | --- |
| `production` | `https://tcgminer.fun/?platform=seeker` | `fun.tcgminer.app` |

`?platform=seeker` lets the site tell a launch from the Seeker app. Links to another host open in
the system browser; `solana-wallet:` links open the wallet.

## Layout

```
env/<env>.env           # per-environment config, the file you edit
scripts/configure.sh    # generates ./webshell for that env (webshell init)
scripts/build.sh        # webshell build + checks the signing fingerprint
webshell/               # generated Android project, git-ignored: regenerate, never patch
```

Colors and the launcher icon come from the site's `/manifest.webmanifest` at generation time
(`#63BFE6`, the maskable icon). `configure.sh` resets the CLI's 18dp launcher-foreground inset to 0dp,
otherwise the full-bleed maskable icon renders shrunk (72/108dp) inside the adaptive mask.
It also patches `MainActivity.kt` with `scripts/patches/ScrollUpBridge.kt`: the site scrolls inside child
containers, so without it pull-to-refresh fires whenever the finger pulls down, even mid-list.

## Requirements

Node (for `npx`), JDK 17 as `JAVA_HOME`, Android SDK as `ANDROID_HOME` with platform 37 and
build-tools. The CLI version is pinned in `scripts/cli-version` (the one the build was verified with); `SOLANA_MOBILE_CLI_VERSION` overrides it.

## Signing key

One keystore per environment at the repo root (`tcg-miner-<env>.keystore`), never committed, backed
up with its password outside the repo. Losing it means installed apps can no longer be updated.
`configure.sh` refuses to run without it, because `webshell init` would silently create a new key.

```bash
keytool -genkeypair -keystore tcg-miner-production.keystore -alias tcg-miner-production \
  -keyalg RSA -keysize 2048 -validity 20000 \
  -dname "cn=TCG Miner, ou=TCG Miner, o=Pando, c=US"
keytool -list -v -keystore tcg-miner-production.keystore -alias tcg-miner-production | grep "SHA256:"
```

Copy the fingerprint into `SHA256_FINGERPRINT` in `env/<env>.env`. Pass no `-storepass`, so it
never lands in shell history.

## Configure and build

```bash
read -rs SOLANA_MOBILE_KEYSTORE_PASSWORD; export SOLANA_MOBILE_KEYSTORE_PASSWORD   # key password = same
export ANDROID_HOME=... JAVA_HOME=...
./scripts/configure.sh production
./scripts/build.sh production [output-dir]
```

The APK is `webshell/app/build/outputs/apk/release/app-release.apk` (copied to `output-dir` when
given). `build.sh` fails when its signing fingerprint differs from `SHA256_FINGERPRINT`, or when
`webshell/` was configured for another env. There is no `.aab`: the webshell builds an APK only.

## Install on a Seeker

```bash
adb install -r app-release.apk
```

## Known differences from the old TWA

- Splash is the Android 12 splash: the site's maskable icon on `#63BFE6`, not `assets/splash.png`.
- The app draws edge to edge inside system-bar padding; the status bar is not tinted `#63BFE6` and
  the navigation bar is not forced white (they follow the system theme).
- `minSdk` is 28 (was 21); the APK carries arm64-v8a, armeabi-v7a, x86 and x86_64 libs.

## Release checklist

1. The website is deployed with its manifest and icons.
2. The keystore exists and is backed up.
3. Bump `APP_VERSION_NAME` and `APP_VERSION_CODE` in `env/<env>.env`.
4. `scripts/configure.sh <env>`, then `scripts/build.sh <env>`.
5. Install, open, and connect a wallet.
