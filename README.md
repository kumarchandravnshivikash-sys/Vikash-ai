# Vikash AI — Android Content & Incognito Blocker App

**App Name:** Vikash AI  
**Package ID:** `com.vikash.ai`

## Features
1. **Keyword & Incognito Auto-Close (`BlockerAccessibilityService`):** Chrome, Google App, aur baaki browsers (Incognito mode sahit) me `porn`, `sex`, `sexy`, `xxx`, etc. search karte hi browser turant band (cut) hokar Home screen par aa jayega.
2. **Phone-Wide Adult Website Blocker (`DnsBlockVpnService`):** Cloudflare Family (`1.1.1.3`) aur CleanBrowsing (`185.228.168.10`) DNS ke through pure phone me adult websites block karta hai.
3. **Custom Blocklist:** App ke andar se aap apne naye blocked words bhi add kar sakte hain.

## APK Kaise Banaye (2 Tarike)

### Tarika 1: Mobile se bina Laptop ke (GitHub Actions - Free)
1. [GitHub.com](https://github.com) par free account banayein aur ek **New Repository** create karein (naam: `Vikash-AI`).
2. Is ZIP ko unzip karke saari files us repository me upload kar dein (`.github/workflows/build_apk.yml` zaroor upload karein).
3. Repository ke **Actions** tab me jayein → **"Build Vikash AI APK"** par click karein → **"Run workflow"** dabayein.
4. 2-3 minute me build complete ho jayega — neeche **Artifacts** me **`Vikash-AI-APK`** par click karke `.apk` download karein aur phone me install kar lein!

### Tarika 2: Laptop/PC me Android Studio se
1. Is ZIP ko extract karein.
2. **Android Studio** open karein → **Open** → `VikashAI` folder select karein.
3. Gradle sync complete hone dein.
4. Upar menu me **Build → Build Bundle(s) / APK(s) → Build APK(s)** par click karein.
5. `app/build/outputs/apk/debug/app-debug.apk` file ko apne phone me copy karke install karein.

## Install Karne ke Baad Setup
1. **Vikash AI** app kholein.
2. **Enable Accessibility Shield** par tap karein → Installed Apps me **Vikash AI Safe Shield** ko **ON** karein.
3. **Start DNS Shield** par tap karein aur VPN permission allow karein.
