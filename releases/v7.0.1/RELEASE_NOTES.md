# 👁️ Netra `v7.0.1` — Bug Fixes, Security Hardening & Performance Improvements

**Release Date:** December 26, 2026  
**Application ID:** `com.suryatech.browser.netra`  
**Version:** `7.0.1` (`versionCode = 26`)  
**Min SDK:** `24` (Android 7.0+) &nbsp;•&nbsp; **Target SDK:** `36`

---

## 📦 Signed Release APK Details

| Property | Value |
| :--- | :--- |
| **APK Asset** | `Netra-v7.0.1-release.apk` |
| **SHA-256 Checksum File** | `Netra-v7.0.1-release.apk.sha256` |
| **Exact File Size** | `__APK_SIZE__ bytes` (**__APK_SIZE_KB__ KB** / `~__APK_SIZE_MIB__ MiB`) |
| **APK SHA-256 Digest** | `__APK_SHA256__` |
| **Signing Keystore** | `upload` alias (RSA 2048-bit, APK Signature Scheme v2/v3) |
| **Signing Cert SHA-256** | `__CERT_SHA256__` |
| **Build Optimization** | R8 Full Mode (`isMinifyEnabled = true`, `isShrinkResources = true`, `isCrunchPngs = true`) |

---

## ✨ What's New in `v7.0.1`

### 1. 🐛 Bug Fixes
- **Clear Browsing Data Swap Fixed (`NetraBrowserApp.kt`):** Fixed swapped `clearCookies` and `clearCache` parameters between `ClearBrowsingDataDialog` and `BrowserViewModel.clearBrowsingData`.
- **Downloads Engine Reliability (`NetraDownloadHelper.kt`):** Added HTTP `Range` resume support (`206` / `200` / `416`), filename collision avoidance (`_1`, `_2`, ...), active connection tracking & cancellation on pause/delete, notification cleanup, synchronous DB progress writes inside IO coroutines, and synchronized WebView byte-stream sessions.
- **Ad-Blocker Custom Rules & Syntax (`AdBlocker.kt`, `BrowserRepository.kt`, `BrowserSheets.kt`):** Fixed the triple-pipe typo in the Meta Tracking Pixel rule, persisted custom ad-block rules across restarts with add/delete controls, enforced custom rules in both network interception and cosmetic CSS injection, and split `:has()` selectors into separate CSS blocks for compatibility with older WebViews.
- **Partial Media Permissions (`BrowserViewModel.kt`, `NetraBrowserApp.kt`):** Accurately handles partial camera/microphone runtime permission grants instead of treating any single granted permission as allowing all requested resources.
- **Bookmark Editing & Downloads Folder (`BrowserSheets.kt`, `NetraDatabase.kt`, `NetraDownloadHelper.kt`):** Wired bookmark editing in Edit mode and connected the **Open folder** button to open `/Download/Netra/Videos` (with fallback to `ACTION_VIEW_DOWNLOADS`).
- **Base64 Video Posters & Tab Back Handling (`VideoLongPressSheet.kt`, `BrowserSheets.kt`):** Added `data:image` base64 poster decoding and handled Back press to dismiss the tab group popup before closing the Tabs sheet.

### 2. 🔒 Security & Incognito Privacy Hardening
- **Keystore AES-256-GCM Password Vault (`PasswordCrypto.kt`, `NetraDatabase.kt`):** Encrypts saved passwords at rest via Android Keystore (with transparent migration of legacy plaintext rows and Robolectric fallback).
- **Removed Permissive TLS Fallback (`NetraDownloadHelper.kt`):** Removed trust-all `SSLSocketFactory` / `HostnameVerifier` fallback on SSL failures.
- **Domain-Verified Autofill & Sensitive Clipboard (`BrowserViewModel.kt`, `NetraBrowserApp.kt`):** Checks active domain before autofilling saved credentials (navigating to the saved site on mismatch) and marks copied passwords with `ClipDescription.EXTRA_IS_SENSITIVE`.
- **Strict Incognito Isolation (`TabPreviewCache.kt`, `NetraWebViewPool.kt`):** Prevented incognito tabs from caching previews/favicons to disk, calling external thumbnail services, flushing cookies, or clobbering global cookie settings when running in the background.
- **Backup Exclusions & Scoped File Access (`backup_rules.xml`, `data_extraction_rules.xml`, `NetraWebViewPool.kt`):** Excluded local database and preferences from cloud backup/transfer and scoped `allowFileAccess` to `file://` URLs only.

### 3. ⚡ Performance, Memory & Lifecycle Improvements
- **Faster Cold Start (`MainActivity.kt`):** Removed the blocking 680ms `OnPreDrawListener` delay while keeping the 180ms splash exit fade animation.
- **Off-Main-Thread DB & Bounded Reads (`NetraDatabase.kt`, `AdBlocker.kt`, `ShortcutIconCache.kt`, `TabPreviewCache.kt`):** Serialized DB operations on a dedicated single-thread IO dispatcher, capped history rows at 500, pruned preview disk cache to 40 files / 2 MB, and bounded all network/image/source reads.
- **WebView Lifecycle & Script Throttling (`NetraWebViewPool.kt`, `video_detector.js`, `devtools_inspector.js`):** Added active-tab `onResume()`/`onPause()` syncing, pending preview runnable cancellation, `destroyAll()` in `onCleared()`, 10s popup cleanup timeout, duplicate JS injection guard, throttled progress/resource script injection, and skipped binary `fetch` response body cloning in DevTools.
- **Per-Tab DevTools & Main-Frame Guards (`BrowserViewModel.kt`, `NetraWebViewPool.kt`):** Scoped DevTools console/network logs per tab ID (without collapsing repeated network requests), skipped ad-blocking on main-frame navigations, and restricted desktop URL rewrites to GET requests.

### 4. 🧹 Cleanup & CI Release Automation
- Removed unused `DownloadFilterTab`, `ActiveSheet.QR_SCANNER`, and duplicate `formatBytes`.
- Updated `README.md` with accurate ad-block rule counts (`58 / 235 / 267`) and architecture details.
- Updated GitHub Actions (`release.yml`) to run unit tests, build a fresh R8-optimized signed release APK, verify v2/v3 signatures, archive the APK as a workflow artifact, and publish to GitHub Releases with exact dynamic size/checksum metadata.
