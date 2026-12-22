<p align="center">
  <img src="docs/minaros-logo.svg" width="300" alt="MinarOS Logo">
</p>

# MinarOS Screen

MinarOS Screen is an Android TV prayer-time display for mosque staff and congregations.<br>
It reuses the MinarOS web dashboard in a native kiosk-style shell and caches dashboard data so a brief network drop doesn't have to blank the screen.

## 2. Demo and screenshots

There is no public interactive demo. This recording shows the app running on a TV in a UK mosque.

https://github.com/user-attachments/assets/62656a51-760f-43bf-9338-854918ad578a

[App walkthrough](https://github.com/user-attachments/assets/43858c8e-715e-432e-bca7-ad5f20c04171) · [Setup screen](docs/screenshots/welcome.jpeg) · [Settings](docs/screenshots/settings.jpeg)

![MinarOS prayer-time dashboard on the display](docs/screenshots/dashboard.jpeg)

## 3. The technical problem

A prayer-time dashboard needs to stay useful without someone standing beside the TV. A browser tab can lose the page on restart, and the page can stay open while its data requests fail. The challenge was to reuse the existing dashboard without turning local Wi-Fi outages, power cycles, or remote-only navigation into regular maintenance.

## 4. Stack and why

| Choice | Why it fits |
|---|---|
| Kotlin and Android SDK | The TV shell needs native access to boot broadcasts, network callbacks, full-screen windows, and display settings. |
| Jetpack Compose and Navigation Compose | Setup, settings, and the drawer need focus-aware controls a TV remote can use without touch. The native controls are separate from the dashboard. |
| Android WebView | The same web dashboard can render on TV without maintaining a separate native implementation of the prayer-time UI. A JavaScript bridge lets the shell cache responses the page already requests. |
| `SharedPreferences` | One device's mosque selection and display settings are small key-value records. The app also stores cached JSON there, trading simplicity for limited control over freshness and eviction. |

## 5. Architecture

```text
BootReceiver ── attempts launch ──► MainActivity
                                      │
                                 Splash / setup
                                      │ saved mosque selection
                                      ▼
                         Compose TV shell + remote controls
                                      │
                                  WebView ◄──── live web dashboard
                                      │
                           fetch/XHR → native cache bridge
                                      │
                              SharedPreferences

ConnectivityManager ── connection returns ──► WebView refresh
```

## 6. Hard parts and trade-offs

- **Losing the connection mid-display.** WebView page caching and API data caching are separate. The opt-in WebView cache can reuse page assets, while a JavaScript bridge stores JSON responses from the dashboard's `fetch` and XHR calls. The bridge can supply a cached response when a supported request fails offline. A first-time setup still needs a connection, and cached prayer times may be stale. The app refreshes when connectivity returns.
- **Keeping the dashboard visible through native navigation.** The dashboard reuses a WebView instance rather than recreating it every time it is attached. That preserves the page during normal navigation, but a long-lived WebView needs careful lifecycle management. The drawer uses explicit D-pad focus so staff can reach Refresh and Settings with a remote.
- **Recovering after a restart.** The app persists the mosque ID and display preferences, then uses a boot receiver to attempt to relaunch. Full-screen mode and keep-screen-on address display behavior; automatic launch still depends on the TV's OS and device policies.

## 7. Run locally and test

Install Android Studio, select JDK 17 for Gradle, and install Android SDK 36. The wrapper uses Gradle 8.13; the app supports Android API 23 and later.

```bash
git clone https://github.com/Ash1ik/MinarOS-Android-TV-Kiosk-Display.git
cd MinarOS-Android-TV-Kiosk-Display
./gradlew :app:assembleDebug
./gradlew :app:installDebug
```

On Windows, use `gradlew.bat` in place of `./gradlew`. Run `installDebug` with an Android TV emulator or a compatible device connected through ADB. Open the app and enter a valid test mosque ID you have permission to use.

There is no automated test suite or CI workflow in this repo. Use these manual checks on a test device:

1. Configure a test mosque online. Verify that the correct dashboard loads and the D-pad can open the drawer and reach Settings and Refresh.
2. Enable WebView caching, load the dashboard online, then disconnect. Check whether already-loaded data stays visible, whether a warm-cache restart can render the page, and whether reconnecting refreshes it. Separately try a clean, offline instance to verify the cold-start behavior.
3. Change orientation and the keep-screen-on setting, then reopen the app. Reboot a supported TV to check whether it relaunches without intervention.

## 8. AI-assisted work

This README rewrite used ChatGPT to inspect the repository and turn the launch, cache, and recovery paths into a short explanation. The nine-section outline was the spec; the Kotlin source, Android manifest, Gradle files, and existing demo assets were the evidence. I have not documented any historical AI use for the implementation here.

## 9. What I would improve next

- Show the timestamp of cached data and a clear offline state when the cache is empty or stale.
- Bound the cache, define expiry and keys, and limit the JavaScript bridge to trusted dashboard content.
- Add cache and navigation tests, then run them with a debug build in GitHub Actions. Verify boot and reconnect behavior on the target TV models.

No license has been selected; all rights reserved.
