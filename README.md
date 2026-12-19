# Framezero

Framezero is a lightweight Android browser for private, full-screen browsing and hands-on web testing. It offers a zero-frame display mode, isolated temporary browsing profiles where supported by Android System WebView, and developer tools in a compact interface.

Framezero is distributed as a closed-source application. This repository is intended for public release notes, documentation, and APK release artifacts; it does not publish the application source or build project.

Official repository: [github.com/Kblv37/framezero](https://github.com/Kblv37/framezero).

## Features

- **Edge-to-edge browsing:** use a distraction-free full-screen view or choose a layout with visible system bars and browser controls.
- **Three visual themes:** Light Minimal, Dark Obsidian, and Pure OLED Black.
- **Private local data:** bookmarks, browsing history, credentials, and session information are stored on the device. Saved credentials use Android Keystore-backed encryption when available.
- **Per-site session controls:** review detected site data and clear a site's cookies and web storage, including selected Google or GitHub OAuth data.
- **Temporary containers:** open a Temp Tab with a separate WebView profile, cookies, and local storage on WebView versions that support profiles. Its profile is removed when the last tab using it is closed.
- **Built-in tools:** inspect page diagnostics, test network speed, manage content blocking, and review console, network, storage, and element inspection details.

## Control panel

The panel has seven navigation tabs:

1. **Home** — address bar, quick links, navigation, theme and layout controls, content blocking, session status, and browser preferences.
2. **Bookmarks** — save, edit, organize, search, and open favorite pages.
3. **Tabs** — manage open pages, create regular tabs, or start a **Temp Tab** for an isolated browsing profile when supported.
4. **Keys** — manage **Saved Logins** and review **Saved Data** detected for sites, with per-site sign-out controls.
5. **History** — search and revisit recently opened pages, or clear history by time period.
6. **SpeedTest** — run a built-in network test or open the LibreSpeed web client.
7. **DevTools** — view page console and network activity, inspect web storage, run JavaScript, and select page elements for inspection.

**Diagnostics** is the built-in start page. It reports browser and viewport details, network addresses, and quick links.

## Latest release: v1.0.2

Download [Framezero-v1.0.2.apk](https://github.com/Kblv37/framezero/releases/download/v1.0.2/Framezero-v1.0.2.apk).

SHA-256: `b3e43ff5f54ba8cef646f8016a899438c7827f08837c699145474d04c239f99e`

Release highlights:

- Fixed link opening and search engine redirects in AdBlocker Strict mode.
- Added a compact `‹` return-to-opener button for tabs opened from another tab; regular Back and Forward stay within the current tab's history.
- Improved in-app updates: the package installer launches after download, and matching downloaded APKs offer **Install**, with unknown-app install permission handling.
- Improved the Home URL/search bar: taps place the cursor at the end, and the bordered `×` clear and `→` Go buttons are cleanly separated.
- Polished bookmarks: moved actions to long-press, added **Copy link** and **Open in Temp tab**, and aligned bookmark URLs.
- Replaced the Temp tab glasses emoji with a minimal vector icon and added distinct tinted styling.
- Reworked DevTools → Console with a full-height scrollable log, styled Clear/Copy controls that respect the active filter, and a separate bottom input and Run button.

## Install

1. Open the [Framezero GitHub Releases page](https://github.com/Kblv37/framezero/releases).
2. Download [`Framezero-v1.0.2.apk`](https://github.com/Kblv37/framezero/releases/download/v1.0.2/Framezero-v1.0.2.apk), or choose a different release from the Releases page.
3. Open the downloaded APK on your Android device. If prompted, allow your file manager or browser to install apps from this source.
4. Confirm installation, then launch **Framezero**.

To install a newer release, download and open its APK. Android will update the existing app when the package and signing certificate match.

## System requirements

- Android 8.0 (Oreo) or later.
- A current **Android System WebView** implementation. Keep Android System WebView or the browser provider selected by the device manufacturer up to date for site compatibility and security fixes.
- Internet access for browsing and online speed-test endpoints. Local pages and LAN sites can be used when connected to the corresponding network.

Some features depend on capabilities exposed by the installed WebView provider. In particular, isolated Temp Tab profiles require WebView multi-profile support.

Framezero checks the latest release through the [GitHub Releases API](https://api.github.com/repos/Kblv37/framezero/releases/latest). The Home tab shows the update status and lets you check manually; when a newer version is available, Framezero can download its APK from the [release page](https://github.com/Kblv37/framezero/releases).

## Privacy

Framezero has no Framezero cloud account or synchronization service. Browser data remains in the app's local storage unless a website itself transmits information during normal use. Web content can still use network connections, cookies, and site storage according to that site's behavior and the browser settings.

## License

**All Rights Reserved.** Framezero is proprietary, closed-source software. The application, its name, branding, and implementation may not be copied, modified, redistributed, or used to create derivative works without prior written permission from the rights holder. Public APK distribution is limited to releases published by the rights holder.
