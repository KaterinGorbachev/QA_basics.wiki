# Checklist for mobile testing

Based on the specific aspects of mobile development, with a focus on testing on a real mobile device.
It names the areas that influence how the application is used.
Each check should be expanded into detailed test cases.

If a check does not apply to the product or platform, mark it "N/A" and give the reason.

----

## Device characteristics

- [ ] Is it possible to install the application?
- [ ] Does it behave correctly when there is an incoming call?
- [ ] Does it behave correctly when there is an incoming SMS?
- [ ] Does it behave correctly when a charger is connected?
- [ ] Does it behave correctly when the charger is disconnected?
- [ ] Does it behave correctly when the device goes into sleep mode?
- [ ] Does it behave correctly when the device is woken up from sleep mode?
- [ ] Does it behave correctly when the screen is unlocked?
- [ ] Does it behave correctly when you rotate the device?
- [ ] Does it behave correctly when you shake the device?
- [ ] Does it behave correctly when the user changes the date and time on the device?
- [ ] Does it behave correctly when a notification arrives from another application (calendar reminder, to-do list, alarm clock, etc.)?
- [ ] Does it behave correctly when a push notification arrives from another application (X mentions, WhatsApp messages, etc.)?
- [ ] Does it interact correctly with the GPS sensor (when it is turned on/off and when location data is used)?
- [ ] Is the behavior defined for all hardware buttons of the device?
- [ ] How does the application respond to the system Home, Back and Recent apps (Overview) buttons and gestures?
- [ ] If the device has a physical Back button, does it take the user to the previous screen?
- [ ] If the device has a physical Menu button, does it open the app menu? *(legacy devices only)*
- [ ] If the device has a physical Home button, does it take the user to the home screen when the app is running?
- [ ] If the device has a physical Search button, does it open in-app search? *(legacy devices only)*
- [ ] How does the application interact with the device's AI assistant (voice commands, Siri, Gemini, etc.)?
- [ ] Ensure that pressing buttons not associated with the app's functionality does not cause unexpected behavior.
- [ ] Does it behave correctly when a low-battery warning appears?
- [ ] Does it behave correctly when the device is in airplane mode?
- [ ] Is it possible to uninstall the application?
- [ ] Does it behave correctly after reinstallation?
- [ ] Can the app be found by searching in the store (check after the app has been approved)?
- [ ] Can the user switch between the app and other applications (multitasking), if applicable?
- [ ] Do all interactive areas and buttons work when a screen protector is used?

### Interruptions and app lifecycle

- [ ] During each interruption: do audio and video pause and resume correctly, is typed text kept, are timers correct, and are no requests sent twice?
- [ ] Are the camera and microphone released during an interruption and re-acquired afterwards?
- [ ] Does the app behave correctly when interrupted during payment, file upload, login or onboarding?
- [ ] Does it behave correctly during an incoming internet (VoIP) call (WhatsApp, Teams, FaceTime)?
- [ ] Does it behave correctly when an alarm or timer goes off, the voice assistant is invoked, or Control Center / Quick Settings is opened?
- [ ] Does it work as expected in Focus / Do Not Disturb mode, when notifications are silenced?

Documentation: [Android activity lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle), [iOS app life cycle](https://developer.apple.com/documentation/uikit/managing-your-app-s-life-cycle), [iOS audio interruptions](https://developer.apple.com/documentation/avfaudio/handling-audio-interruptions), [Android audio focus](https://developer.android.com/media/optimize/audio-focus)

### Configuration changes and state restoration

- [ ] Rotate on every screen with input, a scroll position, an open dialog or media playback: is the state kept?
- [ ] Rotate while the keyboard is open, during loading and during an animation.
- [ ] Change the theme, language, font size or display size while the app is open, then return to it.
- [ ] Android: after process death (Developer options → *Don't keep activities*, or `adb shell am kill <package>`), are the screen and its data restored without a crash?
- [ ] iOS: after the app is terminated in the background and relaunched, is the state restored according to the requirements?
- [ ] Android 16: apps targeting API 36 ignore orientation locks on large screens (600 dp and wider). Do the layouts work in both orientations?

Documentation: [Handle configuration changes](https://developer.android.com/guide/topics/resources/runtime-changes), [Save UI states](https://developer.android.com/topic/libraries/architecture/saving-states), [iOS state restoration](https://developer.apple.com/documentation/uikit/restoring-your-app-s-state), [Android 16 behavior changes](https://developer.android.com/about/versions/16/behavior-changes-16)

### System navigation and hardware buttons

- [ ] Android: does Back work in both gesture navigation and 3-button navigation modes?
- [ ] Android: does predictive back show the correct destination, and do "unsaved changes" dialogs still appear?
- [ ] Do in-app gestures near the screen edges (drawers, carousels, maps) work without conflicting with the system Back and Home gestures?
- [ ] Does Back from the root screen leave the app or go to the launcher, as expected on the platform?
- [ ] iOS: does the swipe-from-left-edge back gesture work on every pushed screen?
- [ ] Do the volume, power/side, Action and Camera Control buttons (on supported models) keep their standard behavior?
- [ ] iOS: does shaking while editing text show the Undo dialog, or is this consciously disabled?
- [ ] Is it impossible to open a debug or QA menu (for example, by shaking) in the release build?

Documentation: [Predictive back](https://developer.android.com/guide/navigation/custom-back/predictive-back-gesture), [Android gesture navigation](https://developer.android.com/develop/ui/views/touch-and-input/gestures/gesturenav)

### Date, time and time zone

- [ ] With the date set manually to the past or future: is there a clear message, no crash, and no bypass of expiry or trial logic?
- [ ] After a time zone change while the app is running, are events, timestamps and reminders correct?
- [ ] Are daylight saving time transitions, 12/24-hour format and locale date formats handled?
- [ ] Do scheduled notifications and alarms fire at the right time after a time zone change and after a device reboot?

Documentation: [Android `SystemClock`](https://developer.android.com/reference/android/os/SystemClock), [Schedule alarms](https://developer.android.com/develop/background-work/services/alarms/schedule)

### Location

- [ ] Do "location services turned off" and "app permission denied" show clear and different messages?
- [ ] Does the app degrade gracefully when only approximate location is allowed?
- [ ] After a one-time permission ("Allow once" / "Only this time"), does the next session ask again without errors?
- [ ] How does the app behave with a weak GPS signal, location jumps or mock locations?
- [ ] Does the system location indicator disappear when location is not in use?

Documentation: [Android location permissions](https://developer.android.com/develop/sensors-and-location/location/permissions), [iOS location authorization](https://developer.apple.com/documentation/corelocation/requesting-authorization-to-use-location-services)

### Voice assistants and AI features

- [ ] Does voice dictation work in text fields, including punctuation and editing?
- [ ] If App Intents / App Actions are implemented: does each one open the correct screen on cold and warm start, and handle a logged-out user and missing parameters?
- [ ] Do system writing tools (proofreading, rewriting) work without breaking input validation?

Documentation: [App Intents](https://developer.apple.com/documentation/appintents), [App Actions overview](https://developer.android.com/develop/devices/assistant/overview)

### Device resources and hardware

- [ ] With low storage: can the app be installed, updated and used, with a clear message and no crash or corrupted data?
- [ ] Does the app recover correctly when the device is low on memory?
- [ ] Does the app work in Battery Saver / Low Power Mode?
- [ ] After a device reboot, do notifications, alarms and background sync recover?
- [ ] Are no content or touch targets hidden by a notch, Dynamic Island, camera cutout or rounded corners?
- [ ] Does playback behave correctly when headphones or Bluetooth audio connect and disconnect (pause when unplugged)?
- [ ] How does the app behave when the camera or microphone is already in use by another app or a call?
- [ ] Android: does the app work in a work profile, with multiple users and with app cloning (if relevant)?
- [ ] Android: do push notifications and background sync work with manufacturer battery managers (Xiaomi, Huawei, Samsung, etc.), or does the app explain what to change?
- [ ] Do an external keyboard, mouse, trackpad and stylus work (focus, Tab navigation, shortcuts)?

Documentation: [Doze and App Standby](https://developer.android.com/training/monitoring-device-state/doze-standby), [Edge-to-edge](https://developer.android.com/develop/ui/views/layout/edge-to-edge), [Apple layout guidelines](https://developer.apple.com/design/human-interface-guidelines/layout)

### Installation, update and reinstallation

- [ ] Update from the current store version to the release candidate with real user data: no crash, no lost data and no unintended logout.
- [ ] Update while skipping versions (N-2 → N).
- [ ] After reinstallation, do the login state and restored data (iOS Keychain, Android Auto Backup) match the expected behavior?
- [ ] Does the app install on the minimum supported OS, and is it not offered on older versions?
- [ ] Android: does installation on an SD card or adoptable storage work (if allowed)?
- [ ] Is the app visible in the store on all target devices (check Google Play `uses-feature` filtering)?

Documentation: [Room database migrations](https://developer.android.com/training/data-storage/room/migrating-db-versions), [Android Auto Backup](https://developer.android.com/identity/data/autobackup), [`uses-feature`](https://developer.android.com/guide/topics/manifest/uses-feature-element)

----

## Network characteristics

- [ ] Does it behave as expected when connected to the Internet via Wi-Fi?
- [ ] Does it behave as expected over a 5G connection?
- [ ] Does it behave as expected over a 3G connection (where still available in target markets)?
- [ ] Does it behave as expected over a 2G connection (where still available in target markets)?
- [ ] Does it behave as expected when no Internet connection is available?
- [ ] Does it resume working when network access is restored after an interruption?
- [ ] Does it update transactions correctly after reconnecting to the network?
- [ ] Does it function normally when the device is tethered or connected to another device via USB?
- [ ] What happens to the app while the device switches between networks (Wi-Fi ↔ cellular)?
- [ ] Does all traffic use HTTPS (TLS 1.2 or later) with no cleartext HTTP? Is any non-443 port documented and tested on major carriers (some block individual ports)?

### Network conditions

- [ ] Good Wi-Fi (about 50 Mbps, 20 ms latency) as the baseline.
- [ ] Typical LTE (about 10 Mbps, 50–100 ms).
- [ ] Poor connection (about 1 Mbps, 300 ms, 1–3% packet loss): timeouts, loaders and retries.
- [ ] Very poor connection (about 100 kbps, 500 ms or more, 10% packet loss): graceful degradation.
- [ ] Unstable connection that drops and returns every few seconds: reconnection and no duplicate requests.
- [ ] Captive portal Wi-Fi (hotel, airport): the app does not hang.
- [ ] VPN and corporate proxy: requests work; a certificate pinning failure shows a clear error.
- [ ] IPv6-only network.
- [ ] Low Data Mode (iOS) / Data Saver (Android): background data and large prefetches are reduced.
- [ ] Roaming: large downloads and streaming warn the user or respect the system settings.

### Server errors and synchronization

- [ ] Do 401, 403, 404, 429, 500, 503, timeout and malformed responses each produce a defined, user-friendly result?
- [ ] Does a retry after a timeout avoid creating a duplicate order, payment or message?
- [ ] When the same item is edited offline on two devices, is the conflict resolved according to the requirements?

Documentation: [iOS App Transport Security](https://developer.apple.com/documentation/security/preventing-insecure-network-connections), [Android network security configuration](https://developer.android.com/privacy-and-security/security-config), [Data Saver](https://developer.android.com/develop/connectivity/network-ops/data-saver), [iOS Low Data Mode](https://developer.apple.com/documentation/network/nwpath/isconstrained)

----

## Application features

- [ ] Has it been tested on different devices/OS versions?
- [ ] Stability checks: if the app has lists (for example, of images), scroll through them quickly.
- [ ] Do large in-app downloads ask for confirmation over cellular, respect Low Data Mode / Data Saver, and offer a "Wi-Fi only" option?
- [ ] Integration: does it connect to social networks correctly (LinkedIn, Facebook, Instagram, etc.)?
- [ ] The app does not interfere with other applications running in the background (navigation, music player, etc.).
- [ ] Can the user print from the app (if applicable)?
- [ ] Search displays relevant results.
- [ ] Do common gestures work as expected in the application?
- [ ] What happens when multiple options are selected at once (accidental multi-touch, selecting several contacts from the address book at once)?
- [ ] The app name is descriptive.
- [ ] Does the app limit the size of its cache or clear it?
- [ ] Reloading data from a remote service is designed not to cause performance issues on the server side (manual refresh can reduce the number of requests to the server).
- [ ] In the background, does the app stop unneeded location, sensor and polling work, and use system schedulers for deferred tasks (to save battery)?
- [ ] The forced update mechanism works correctly.

### Device coverage

- [ ] Is there a coverage matrix: minimum, most popular and newest OS; small phone, large phone, tablet and foldable; a low-end device; key manufacturers for the target market?

### Cache

- [ ] Does the cache stay within the defined limit after heavy use?
- [ ] Android: does the app work after *Clear cache* and after *Clear storage* in system settings?
- [ ] Is cached personal data removed on logout?

### Forced update

- [ ] Version below the minimum: a blocking screen opens the correct store page.
- [ ] Version between the minimum and the latest: an optional prompt that can be dismissed and is not shown too often.
- [ ] The version check while offline does not lock the user out permanently.
- [ ] User data and the session are kept after the update.

### Integrations and sharing

- [ ] Social login with the provider's app installed and not installed.
- [ ] The user cancels on the consent screen, or revokes access on the provider's website.
- [ ] Sharing through the system share sheet.
- [ ] Printing: preview, page size and orientation, no printer available, cancelling a print job.

### Deep links and other entry points

- [ ] Deep links / App Links / Universal Links: cold start, warm start, logged out, app not installed, invalid parameters.
- [ ] Tapping a push notification with the app in the foreground, in the background and closed.
- [ ] Widgets, app shortcuts and Live Activities update and open the correct screen.
- [ ] Copy and paste, text selection and drag and drop work.
- [ ] Features behave correctly with feature flags on and off, and fall back to defaults when remote configuration fails.
- [ ] Each required analytics event fires once, with correct parameters, and only after consent where required.
- [ ] Crashes are reported with readable stack traces.

Documentation: [Android background work](https://developer.android.com/develop/background-work/background-tasks), [iOS Background Tasks](https://developer.apple.com/documentation/backgroundtasks), [In-app updates](https://developer.android.com/guide/playcore/in-app-updates), [Android App Links](https://developer.android.com/training/app-links), [Universal links](https://developer.apple.com/documentation/xcode/supporting-universal-links-in-your-app), [Android printing](https://developer.android.com/training/printing), [iOS printing](https://developer.apple.com/documentation/uikit/uiprintinteractioncontroller)

----

## Interface checks

- [ ] The user can return to the previous screen.
- [ ] The main purpose of the app is clear and self-evident.
- [ ] The action you want the user to take on the screen is visually emphasized (for example, the primary/default button).
- [ ] User input is minimized with pickers, drop-down lists or tables, so the user can choose instead of typing.
- [ ] The app does not store data outside its sandbox.
- [ ] File paths, permissions and internal details are not exposed to the user (UI, error messages, logs).
- [ ] Search is available for long lists.
- [ ] A progress indicator is shown during slow operations, preferably with a clear message.
- [ ] For live filtering, check app performance while the user is typing the search query.
- [ ] Buttons for standard actions (refresh, sort, cart, reply, back) look familiar to the user.
- [ ] Standard icons are not used for functions they don't normally represent.
- [ ] The app responds correctly to changes in device orientation.
- [ ] Touch targets are at least 44 × 44 pt (iOS) / 48 × 48 dp (Android), with enough spacing between adjacent targets.
- [ ] Gestures that perform standard system functions are not reassigned.
- [ ] The app does not ask the user to log in until it is necessary.
- [ ] If the app stops unexpectedly, user data is saved locally and available when the app restarts.
- [ ] When deleting documents, the user is warned about the consequences (or can undo).
- [ ] The keyboard matches the expected input (numbers, email, phone, etc.).
- [ ] Disabled buttons are easy to distinguish from active ones.

### Visual appearance and states

- [ ] Dark mode: all screens are readable, images and logos have suitable variants, and status bar icons are visible.
- [ ] Large text (Android 200%, iOS accessibility sizes): no truncated buttons or overlapping text, and scrolling works.
- [ ] Larger display size / zoom settings.
- [ ] Long names, long translations, large numbers, emoji and missing images.
- [ ] Every screen with data has empty, loading, error and offline states.
- [ ] Placeholders are shown instead of a blank screen, and progress indicators do not flash for very short operations.
- [ ] Haptic feedback is used consistently and not excessively.
- [ ] Splash/launch screen: no white flash in dark mode, and it is not shown longer than needed.

### Platform conventions

- [ ] Navigation follows platform patterns; an iOS design is not copied one-to-one to Android, or the reverse.
- [ ] The primary action is placed consistently across screens.
- [ ] Reversible actions offer undo; confirmation dialogs are kept for actions that cannot be undone.

### Keyboard and autofill

- [ ] Decimal fields accept the separator of the user's locale (comma or period).
- [ ] Autofill, password managers and SMS one-time code suggestions work.
- [ ] Pasting into password and one-time code fields is allowed.
- [ ] The keyboard's return key matches the action (Next, Done, Search, Send).

Documentation: [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/), [Material Design 3](https://m3.material.io/), [Android dark theme](https://developer.android.com/develop/ui/views/theming/darktheme), [Android input types](https://developer.android.com/develop/ui/views/touch-and-input/keyboard-input/style), [Android Autofill](https://developer.android.com/guide/topics/text/autofill), [iOS Password AutoFill](https://developer.apple.com/documentation/security/password-autofill), [Android splash screens](https://developer.android.com/develop/ui/views/launch/splash-screen)

----

## Accessibility

- [ ] Screen reader (TalkBack / VoiceOver): every interactive element has a meaningful label.
- [ ] Screen reader: states (selected, expanded, disabled) are announced, and decorative images are ignored.
- [ ] Screen reader: focus order is logical, and errors and other dynamic changes are announced.
- [ ] Text scaled to the maximum size causes no clipping, overlapping or lost functionality (WCAG 1.4.4).
- [ ] Color contrast is at least 4.5:1 for text, and 3:1 for large text, UI components and icons (WCAG 1.4.3, 1.4.11).
- [ ] Color is not the only way information is conveyed (WCAG 1.4.1).
- [ ] The app is not locked to one orientation unless essential (WCAG 1.3.4).
- [ ] Actions that need dragging (reordering, sliders) have a single-tap alternative (WCAG 2.5.7).
- [ ] Login needs no puzzle or memory test, and paste and password managers are allowed (WCAG 3.3.8).
- [ ] "Reduce motion" / "Remove animations" settings are respected, and nothing flashes (WCAG 2.3.1).
- [ ] All actions are reachable with Switch Access / Switch Control, Voice Access / Voice Control and an external keyboard.
- [ ] Video and audio content has captions or transcripts.
- [ ] Users are warned before a session or code timeout, or can extend it (WCAG 2.2.1).
- [ ] Automated accessibility scans (Android Accessibility Scanner, Xcode Accessibility Inspector, UI test accessibility checks) are run and the findings reviewed.

Note: since 28 June 2025, the European Accessibility Act applies to many consumer products and services in the EU, including their mobile apps.

Documentation: [Android accessibility](https://developer.android.com/guide/topics/ui/accessibility), [Test your app's accessibility](https://developer.android.com/guide/topics/ui/accessibility/testing), [Apple accessibility guidelines](https://developer.apple.com/design/human-interface-guidelines/accessibility), [WCAG 2.2](https://www.w3.org/TR/WCAG22/), [European Accessibility Act](https://eur-lex.europa.eu/eli/dir/2019/882/oj)

----

## Performance, stability and battery

- [ ] Cold start time is within the target on a mid-range device (measured, not estimated).
- [ ] No ANRs (Android) or hangs (iOS) occur during typical flows.
- [ ] Long lists with images scroll smoothly.
- [ ] A long session (30 minutes or more) shows no steady memory growth or crash.
- [ ] Battery use during an hour of typical use and a night in the background is within the target.
- [ ] Download size and installed size are within the target.
- [ ] Core flows work acceptably on a low-end device.
- [ ] Random input (monkey/stress testing) does not crash the app.
- [ ] Release thresholds are agreed and met (for example, crash-free users and ANR rate).

Documentation: [Android vitals](https://developer.android.com/topic/performance/vitals), [App startup time](https://developer.android.com/topic/performance/vitals/launch-time), [Monkey](https://developer.android.com/studio/test/other-testing-tools/monkey), [iOS launch time](https://developer.apple.com/documentation/xcode/reducing-your-app-s-launch-time), [iOS responsiveness](https://developer.apple.com/documentation/xcode/improving-app-responsiveness), [MetricKit](https://developer.apple.com/documentation/metrickit)

----

## Security and privacy

- [ ] No tokens, passwords or personal data are stored in plain files, preferences, logs, screenshots or backups; secrets are kept in the Keystore / Keychain.
- [ ] No custom cryptography or hard-coded keys are used.
- [ ] Sessions time out, and logout invalidates the token on the server.
- [ ] Biometric login is backed by a cryptographic key, not only a yes/no check.
- [ ] Certificate validation is not disabled in the release build; certificate pinning (if used) has a rotation plan.
- [ ] Deep links and exported components cannot be abused (for example, to start a payment without confirmation).
- [ ] WebViews do not expose JavaScript bridges to untrusted content.
- [ ] The release build has no debug flags, test endpoints or verbose logging, and third-party SDKs are up to date.
- [ ] Root/jailbreak detection, tamper detection and obfuscation work (if the risk level requires them).
- [ ] Consent is collected before analytics and ads where the law requires it, and only necessary data is collected.
- [ ] The privacy policy is accessible in the app, and the store privacy information is accurate.
- [ ] Sensitive screens are hidden in the app switcher, and screenshots are blocked where required.
- [ ] Changing an ID in an API request does not expose another user's data (server-side authorization).

Documentation: [OWASP MASVS](https://mas.owasp.org/MASVS/), [OWASP MASTG](https://mas.owasp.org/MASTG/), [Android security tips](https://developer.android.com/privacy-and-security/security-tips), [Android Keystore](https://developer.android.com/privacy-and-security/keystore), [Keychain services](https://developer.apple.com/documentation/security/keychain-services)

----

## Large screens, foldables and multi-window

- [ ] The layout adapts to compact, medium and expanded window widths.
- [ ] Split screen and resizable windows: no crash, correct layout at every size, state kept.
- [ ] Folding and unfolding during use keeps the state.
- [ ] Keyboard, mouse and trackpad input work on tablets (hover, right-click, shortcuts).
- [ ] Drag and drop between apps works (if supported).

Documentation: [Large screen app quality](https://developer.android.com/docs/quality-guidelines/large-screen-app-quality), [Window size classes](https://developer.android.com/develop/ui/compose/layouts/adaptive/use-window-size-classes), [Multi-window support](https://developer.android.com/develop/ui/compose/layouts/adaptive/support-multi-window-mode), [Apple multitasking guidelines](https://developer.apple.com/design/human-interface-guidelines/multitasking)

----

## Localization

- [ ] Pseudo-localization (Android pseudolocales, Xcode pseudolanguages) shows no hard-coded or truncated strings.
- [ ] Longer translations (for example, German or Finnish) do not truncate important words.
- [ ] Right-to-left languages: the layout and directional icons are mirrored, while numbers, phone numbers and media controls are not.
- [ ] Plural forms are correct, including languages with several forms (Russian, Polish, Arabic).
- [ ] Dates, times, numbers, currencies, addresses, phone numbers and name order follow the locale.
- [ ] Changing the per-app language in system settings works.
- [ ] Server-delivered text uses the correct language or a fallback, and no text keys are shown.
- [ ] Fonts support all target scripts, with no missing-glyph boxes.

Documentation: [Localize your app](https://developer.android.com/guide/topics/resources/localization), [Pseudolocales](https://developer.android.com/guide/topics/resources/pseudolocales), [Per-app languages](https://developer.android.com/guide/topics/resources/app-languages), [Apple localization](https://developer.apple.com/localization/), [Right to left](https://developer.apple.com/design/human-interface-guidelines/right-to-left)

----

## Store checks

Checks required for the app to be accepted on the App Store and Google Play.
Store rules change often, so confirm each check against the current official text.

- Acceptance rules: [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/), [Google Play Developer Policy Center](https://play.google.com/about/developer-content-policy/)
- Design guidelines: [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/), [Material Design 3](https://m3.material.io/)

### App Store (Apple)

Numbers in brackets refer to the App Store Review Guidelines.

- [ ] The app does not change the standard behavior of hardware buttons; capturing with the volume or Camera Control buttons uses only the official API (2.5.9).
- [ ] The app does not access data outside the app without the user's permission, for example by copying the address book or reading data from another app (5.1.1, 5.1.2).
- [ ] The app does not access files or folders outside its container directories (2.5.2).
- [ ] The app does not download or execute code that adds or changes features, even with the user's consent; only narrow exceptions apply (2.5.2, 4.7).
- [ ] The app binary is updated only through the App Store (2.5.2).
- [ ] Once downloaded, the app works. It does not stop working after a few days (2.1, 2.2).
- [ ] The app is not a test, beta or demo version; TestFlight is used for betas (2.2).
- [ ] Apps that browse the web use WebKit, unless a regional exception applies (2.5.6).
- [ ] The app, its metadata and screenshots contain no references to other mobile platforms, for example "Also available on Android" (2.3.10).
- [ ] The app uses only public APIs and is built with the currently required SDK (2.5.1).
- [ ] Background modes are used only for their intended purposes (VoIP, audio playback, location, task completion, local notifications, etc.), and the app never closes itself (2.5.4).
- [ ] Functionality matches the description, screenshots and age rating in the App Store (2.3).
- [ ] The app is honest: any diagnostic information it provides is accurate (2.3, 1.4.1).
- [ ] The app does not restrict the user's choice of location or mobile operator. *(To be clarified: no matching current guideline found.)*
- [ ] The app does not send spam, including marketing push notifications without explicit opt-in (4.5.4).
- [ ] The app is not a duplicate or copy of another app (4.3).
- [ ] The app stores as little data in iCloud as possible: only data created by the user. Data that can be downloaded again or recreated is not backed up to iCloud.
- [ ] The app does not use location without permission (5.1.1, 5.1.5).
- [ ] All links in the app work, including the support and privacy policy links (2.1, 1.5).
- [ ] Location services are not used to provide emergency services or autonomous control of vehicles or aircraft; small devices such as drones and toys are an exception (5.1.5).
- [ ] The app does not send notifications without user consent and does not require notifications in order to work (4.5.4).
- [ ] Notifications are sent through the Apple Push Notification service (APNs), using the device token.
- [ ] Notifications contain no sensitive personal or confidential data, including on the lock screen (4.5.4).
- [ ] Advertising banners are hidden if no advertisement is available; advertising follows the current rules (2.5.18).
- [ ] The app respects the intellectual property of Apple and third parties (5.2).
- [ ] Review notes include a demo account, the backend is working, and there is no placeholder content; the app has been checked on iPad (2.1).
- [ ] The app offers more than a wrapped website (4.2).
- [ ] If third-party login is used, an equivalent privacy-focused option such as Sign in with Apple is offered (4.8).
- [ ] If accounts can be created, they can be deleted from within the app (5.1.1(v)).
- [ ] Digital goods and subscriptions use In-App Purchase, subject to regional rules (3.1.1).
- [ ] The App Tracking Transparency prompt is shown before any tracking (5.1.2).
- [ ] Each protected resource has a clear purpose string explaining why it is needed (5.1.1).
- [ ] App privacy details match what the app and its SDKs collect.
- [ ] The privacy manifest declares required-reason APIs and third-party SDK data.
- [ ] User-generated content can be filtered and reported, users can be blocked, and contact information is published (1.2).
- [ ] The age rating questionnaire is answered accurately.
- [ ] Accessibility Nutrition Labels, if declared, match the real features.

Documentation: [Upcoming requirements](https://developer.apple.com/news/upcoming-requirements/), [Quitting apps programmatically](https://developer.apple.com/library/archive/qa/qa1561/_index.html), [Capture with hardware buttons](https://developer.apple.com/documentation/avkit/avcaptureeventinteraction), [iCloud backup](https://developer.apple.com/documentation/foundation/optimizing-your-app-s-data-for-icloud-backup), [APNs registration](https://developer.apple.com/documentation/usernotifications/registering-your-app-with-apns), [Account deletion](https://developer.apple.com/support/offering-account-deletion-in-your-app/), [App Tracking Transparency](https://developer.apple.com/documentation/apptrackingtransparency), [App privacy details](https://developer.apple.com/app-store/app-privacy-details/), [Privacy manifest](https://developer.apple.com/documentation/bundleresources/privacy-manifest-files), [Accessibility Nutrition Labels](https://developer.apple.com/help/app-store-connect/manage-app-accessibility/overview-of-accessibility-nutrition-labels)

### Google Play

- [ ] The app targets the currently required Android API level.
- [ ] New apps are published as an Android App Bundle (AAB).
- [ ] Apps with native code support 16 KB memory page sizes.
- [ ] The Data safety section matches the data collected by the app and all SDKs.
- [ ] Accounts and their data can be deleted both in the app and through a web link.
- [ ] Sensitive permissions and features have a justification or declaration (background location, SMS and call log, all files access, package visibility, exact alarms, full-screen intents, foreground service types, Accessibility API).
- [ ] Apps that only occasionally need photos or videos use the photo picker.
- [ ] Digital goods and subscriptions use Google Play Billing, subject to regional programs.
- [ ] The Families policy is met if children are part of the target audience.
- [ ] New personal developer accounts have completed the required closed test before production access.
- [ ] The pre-launch report has been reviewed.
- [ ] The store listing is not misleading, has no keyword stuffing, and shows the real app.
- [ ] The content rating questionnaire is completed accurately.

Documentation: [Target API level](https://developer.android.com/google/play/requirements/target-sdk), [16 KB page sizes](https://developer.android.com/guide/practices/page-sizes), [Data safety](https://support.google.com/googleplay/android-developer/answer/10787469), [Account deletion](https://support.google.com/googleplay/android-developer/answer/13327111), [Sensitive permissions](https://support.google.com/googleplay/android-developer/answer/9888170), [Photo and video permissions](https://support.google.com/googleplay/android-developer/answer/14115180), [Play Billing](https://developer.android.com/google/play/billing), [Families policy](https://support.google.com/googleplay/android-developer/answer/9893335), [Testing requirements for new accounts](https://support.google.com/googleplay/android-developer/answer/14151465), [Pre-launch report](https://support.google.com/googleplay/android-developer/answer/9842757), [Store listing](https://support.google.com/googleplay/android-developer/answer/9898842)

