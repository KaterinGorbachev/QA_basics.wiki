# Requirements review for a mobile application

Use this checklist during backlog refinement and design review, before development starts.
Record every unanswered question as an open question and a risk on the user story.
Turn every answer into an acceptance criterion and, later, into a test case based on the [testing checklist](CHECKLIST-MOBILE-TESTING.md).

----

## General questions

- [ ] For which platforms will the application be developed, and which OS versions will be supported? It is essential to always keep the minimum supported OS version in mind.
- [ ] On which devices should the application be tested? For example, the application should work on both smartphones and tablets. Or perhaps there should be support for the Apple Watch.
- [ ] Which screen orientations does the app support: portrait, landscape, or both? A potential issue: just because screen orientation switching works well on smartphones doesn't mean it will behave the same way on tablets.
- [ ] Which devices are best to test on (Xiaomi, Samsung, iPhone, iPad, etc.)?
- [ ] Is a pixel-perfect implementation required, or are some deviations allowed?
- [ ] How responsive must the layout be, or does each device size have its own layout?
- [ ] Are there other client applications, for example a web version?
- [ ] How does the application interact with external devices such as printers and headphones?
- [ ] What is the target audience for the app?
- [ ] Why was this minimum OS version chosen? What share of target users does each supported version cover, and what does testing each one cost?
- [ ] What happens when support for an OS version is dropped (message to users, last supported app version)?
- [ ] Is a tablet or large-screen layout planned? (Android apps targeting API 36 cannot lock the orientation on large screens.)
- [ ] What are the non-functional requirements, with numbers (startup time, battery use, app size, crash-free rate)?
- [ ] Which accessibility standard applies (WCAG 2.1/2.2 AA, EN 301 549)? Does the European Accessibility Act apply to the product?
- [ ] What is the offline strategy: online only, offline reading, or full offline work with synchronization?
- [ ] What personal data is collected? What are the consent, data retention and store privacy label requirements? Are children users?
- [ ] Which analytics events and properties are needed, and who validates them?
- [ ] What is the release strategy: staged rollout, feature flags, forced update policy? How many old app versions must the backend support?
- [ ] How is the app monetized: in-app purchases, subscriptions or payment for physical goods and services?

Documentation: [Apple OS adoption data](https://developer.apple.com/support/app-store/), [Android `minSdk` and `targetSdk`](https://developer.android.com/guide/topics/manifest/uses-sdk-element)

----

## Testability

- [ ] Are there separate environments (development, staging, production), and can test builds switch between them?
- [ ] Are there test accounts for each role, region and subscription state?
- [ ] Can backend mocks or feature flags force states (empty, error, maintenance, forced update)?
- [ ] Do UI elements have stable accessibility identifiers or test tags for automation?
- [ ] Do test builds have a debug menu (clear data, change environment, show push token, force a crash)?
- [ ] Can QA access logs and crash reports?
- [ ] Which test levels are automated (unit, integration, UI, snapshot), and what runs in CI on every pull request?

Documentation: [Android testing fundamentals](https://developer.android.com/training/testing/fundamentals), [Compose testing](https://developer.android.com/develop/ui/compose/testing), [Espresso](https://developer.android.com/training/testing/espresso), [XCUIAutomation](https://developer.apple.com/documentation/xcuiautomation)

----

## Analysis of the app screen by screen

- [ ] Screen composition and possible actions.
    1. What elements make up the screen?
    2. What actions can be performed?
    3. What states can the screen be in?
    4. What transitions exist, and which screens do they lead to?
    5. What should be displayed when returning to this screen?
- [ ] Interaction with the server on a given screen. What requests are made from this screen? Understanding which requests are sent to the server helps identify requirements that the server might be unable to fulfill for one reason or another.
- [ ] Timer-based activity. For example, sending important analytics every two minutes or performing a data update.
- [ ] Data caching. Loading the same data every time a screen is accessed can be frustrating for users. When implementing caching, you need to consider:
    1. When should the information on the screen be updated?
    2. When should the cache be cleared?
- [ ] Placeholders. What is displayed when there is no data?
- [ ] Behavior in the event of an error. What should be displayed when an error occurs, for example when there is no Internet connection, a server-side issue, or an undocumented error?
- [ ] Slow data loading. What should happen when data loads slowly? Loaders, blocking of user actions, custom animations.
- [ ] Actions that affect the behavior of other screens. How does an action on one screen influence behavior on others? Before testing, visualize cross-screen actions with a state transition matrix.
- [ ] Updating data on the screen. When does an update occur?
    1. Each time the screen is opened (the data exists only while the screen is open for the user).
    2. Each time the application is launched (data persists only while the user has the application running).
    3. Via pull-to-refresh, a dedicated refresh button, or a timer (data is stored in the device's local storage and restored when the application is restarted).
- [ ] Does the design include every state: default, loading, empty, partial data, error, offline, no permission and logged out?
- [ ] Does the design cover long text, large font sizes, right-to-left languages and dark mode?
- [ ] Is accessibility annotated in the design (reading order, icon labels, touch target sizes, contrast)?
- [ ] Which analytics events are triggered on this screen?
- [ ] Can the screen be opened directly (push notification, link, widget, shortcut)? What does the back stack look like then?

Documentation: [Apple loading guidelines](https://developer.apple.com/design/human-interface-guidelines/loading), [Material progress indicators](https://m3.material.io/components/progress-indicators/overview)

----

## Navigation in the app

- [ ] What does the navigation map look like? List the top-level (root) sections, the screens nested inside each, and the screens that open on top (modals, bottom sheets, full-screen flows such as checkout and login). Ask developers for the navigation graph (Android Navigation component graph, iOS coordinator or storyboard) to compare it with the actual navigation.
- [ ] For each screen, write down what the stack should look like (Android describes navigation state as a stack of destinations with a fixed start destination: every forward move pushes a screen and every Back pops one). What should Back, Up, Close and Swipe do? Check that the stack is not too long (duplicate screens), too short (a lost step) or wrong (the login screen still in history).
- [ ] State transition testing: treat screens as states, and taps, gestures and system events as transitions. Cover every transition at least once, and add exploratory charters for the messy parts (interruptions, deep links, rotation).
- [ ] Is the transition history reset between root sections?
- [ ] Does the app use a navigation drawer or an expanded navigation rail? Why? (Material 3 Expressive recommends the expanded rail instead of the drawer.)
- [ ] Does the tab bar stay on screen when you go deeper into a section?
- [ ] If the iOS tab bar minimizes on scroll, can you always get it back, and does nothing hide behind it?
- [ ] Does the tab bar stay above the keyboard, or hide correctly when typing?
- [ ] Rapid repeated Back presses: no crash, no skipped confirmation dialog, no blank screen?
- [ ] On iOS, which has no system Back button: does the edge swipe back still work on every pushed screen, including ones with a custom back button?
- [ ] A sheet or modal with unsaved input: is there a warning on dismiss, or is data lost silently?
- [ ] After login, Back must not return to the login screen; splash and onboarding screens must not be in the history.
- [ ] After logout, Back must not reveal any screen with personal data.
- [ ] Session expiry mid-flow: after logging in again, are you returned to where you were?
- [ ] Round trips to the camera, gallery, share sheet, browser, payment app or system Settings (for a permission): do you return to the same screen with its data?
- [ ] Slow network: can you navigate away from a loading screen, and does a late response push an unexpected screen?
- [ ] Android predictive back: are custom back handling and "unsaved changes" dialogs implemented with the current APIs?
- [ ] For each deep link and notification, which screens should Back lead through?
- [ ] Which screen does the user see after the OS has closed the app in the background?
- [ ] On large screens, does navigation change (bottom bar to rail, single pane to list and detail)?

Documentation: [Principles of navigation](https://developer.android.com/guide/navigation/principles), [Tasks and the back stack](https://developer.android.com/guide/components/activities/tasks-and-back-stack), [Navigation rail](https://m3.material.io/components/navigation-rail/overview), [Apple tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars), [Apple modality](https://developer.apple.com/design/human-interface-guidelines/modality)

----

## Localization

- [ ] Are texts bundled in the app?
- [ ] Does the text language follow the system language (or an in-app language setting)?
- [ ] Are texts delivered by the server? In which language, and what is the fallback?
- [ ] Which languages and regions are supported at launch? Are any right-to-left?
- [ ] Who translates, and do translations arrive early enough for the release?
- [ ] Do date, currency and unit formats follow the device locale or the account country?
- [ ] Are server error messages localized?
- [ ] Are there images with embedded text that need localization?

----

## Permissions

- [ ] Access requests for the camera, location, photo library, notifications, SMS, etc.: is it a custom screen or a system dialog?
- [ ] The user denies access. How does the app behave? Is there logic to repeat the request?
- [ ] The user turns off access in the system settings. How does the app behave? Is there logic to repeat the request?
- [ ] When is each permission requested? (Ask in context, not all at the first launch.)
- [ ] What does the app do when access is partial (selected photos only, approximate location)?
- [ ] Is there an option that needs no permission (photo picker, document picker, share sheet)?
- [ ] When the system dialog can no longer be shown (after two denials on Android, one on iOS), how does the app guide the user to Settings?
- [ ] What happens when the user returns from Settings after the app was closed by the system?
- [ ] Are the purpose texts clear and translated?

Documentation: [Android permissions](https://developer.android.com/guide/topics/permissions/overview), [Request runtime permissions](https://developer.android.com/training/permissions/requesting), [Notification permission](https://developer.android.com/develop/ui/views/notifications/notification-permission), [Photo picker](https://developer.android.com/training/data-storage/shared/photo-picker), [iOS protected resources](https://developer.apple.com/documentation/uikit/requesting-access-to-protected-resources), [Apple privacy guidelines](https://developer.apple.com/design/human-interface-guidelines/privacy)

----

## Forms

- [ ] The list of fields with their descriptions and properties.
- [ ] Conditions for saving and clearing data in each field. Which fields must keep their data? When must it be cleared?
- [ ] Limits on the number and type of characters?
- [ ] Keyboard for data input: which keyboard type (numeric, email, phone, etc.)? Should the content move up when the keyboard opens? What closes the keyboard?
- [ ] How does the user move between fields: with a Next button in the app or on the keyboard?
- [ ] Input validation: on the server or on the client?
- [ ] Automatic requests to the server under certain conditions, for example when the user has entered a 6-digit confirmation code.
- [ ] Which autofill content type does each field have (email, password, new password, one-time code, address, card number)?
- [ ] Is pasting allowed in all fields, including passwords and one-time codes?
- [ ] Where are error messages shown? Are they specific, and announced by screen readers?
- [ ] Is input kept after rotation, backgrounding, closing of the app by the system and navigating back?
- [ ] How are emoji, leading and trailing spaces, Chinese/Japanese/Korean input, right-to-left text and over-long pasted text handled?
- [ ] Is double submission prevented while a request is in progress?
- [ ] Do input masks (phone, card, date) work with paste, autofill and deleting from the middle?

Documentation: [Apple data entry guidelines](https://developer.apple.com/design/human-interface-guidelines/entering-data), [Android Autofill](https://developer.android.com/guide/topics/text/autofill), [iOS text content types](https://developer.apple.com/documentation/uikit/uitextcontenttype), [WCAG accessible authentication](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html)

----

## Lists

- [ ] Initial load. How many items load at once? What happens while the list is loading? What is the maximum time the list may take to load?
- [ ] Paging. Do more items load as you scroll, or does the whole list load at once? (When loading on scroll, check that items are not repeated at page boundaries.)
- [ ] What is the page size? Does the server use page numbers (offset) or a "continue from here" marker (cursor)? (With page numbers, items can be duplicated or skipped at page boundaries.)
- [ ] Refreshing the list (check that items are not repeated at page boundaries).
- [ ] Is there a cache or offline mode?
- [ ] Does it have sections with headers?
- [ ] Filters and sorting. A filter can run in the app (local) or on the server. Lists that load in full or are built into the app usually have local filters. Lists that load as you scroll need more checks.
- [ ] What does each item contain? This can be anything from plain text to a whole screen with its own logic.
- [ ] Interacting with items. Adding a new item, deleting, hiding, dragging to reorder. Which actions are allowed (swipe, reorder, select several)? Is there an undo?
- [ ] Syncing the list across devices.
- [ ] Keeping the scroll position when you switch between sections or come back to the list screen.
- [ ] Do swipe and drag actions have accessible alternatives (buttons, screen reader actions)?
- [ ] How do memory use and image loading behave in very large lists (thousands of items)?

----

## Searching a list

- [ ] Online or offline search. Offline is simple; online needs many more test cases.
- [ ] Searching as you type or only when the search button is tapped. If the app searches as you type, there must be a limit on the number of requests. Otherwise the server may start ignoring the flood of requests from the app.
- [ ] Clearing the search field. The full list comes back, and any pending request is cancelled.
- [ ] Suggestions (autocomplete).
- [ ] Search history.
- [ ] Race condition: type "pho" quickly, and use a proxy to delay the response for "p". The results for "p" must not replace the results for "pho".
- [ ] Input: spaces before or after the text, upper and lower case, accents (València vs Valencia, е vs ё), special characters such as %, _ and ', pasted text, and the keyboard's Search key.
- [ ] History: a maximum length; repeated queries move to the top instead of appearing twice; you can delete one entry or all of them; and the history is cleared on logout or account switch. That last point is a privacy issue on shared devices.
- [ ] What are the delay before sending a request (debounce) and the minimum query length?
- [ ] What does the "no results" state show?
- [ ] Is voice search supported?

----

## Accounts

- [ ] Requirements for user registration and authorization. Can users register outside the mobile app?
- [ ] Account recovery when the user has forgotten their password.
- [ ] Logout: clearing the account's data (unregistering the push token, clearing the cache).
- [ ] Authorization via SMS: take into account the phone number, its format and the country code. Resending the SMS.
- [ ] Authorization via social media.
- [ ] Authorization on several devices at the same time: automatic logout or synchronization?
- [ ] Handling authorization errors and expired auth tokens.
- [ ] Updating account data, for example changing the password.
- [ ] Account deletion in the app: what happens to the user's data, subscriptions and content?
- [ ] Are passkeys and biometric login supported? What is the fallback when biometrics change or fail?
- [ ] If third-party login is offered on iOS, is Sign in with Apple or an equivalent option needed?
- [ ] SMS codes: automatic filling without SMS read permission, resend timer, request limits and international number formats.
- [ ] On logout, is the token invalidated on the server, and are search history and secure storage cleared, so the next user sees nothing?
- [ ] What happens when the session expires in the middle of a flow?

Documentation: [Credential Manager (passkeys)](https://developer.android.com/identity/sign-in/credential-manager), [Biometric authentication](https://developer.android.com/identity/sign-in/biometric-auth), [SMS Retriever API](https://developers.google.com/identity/sms-retriever/overview), [Apple passkeys](https://developer.apple.com/documentation/authenticationservices/supporting-passkeys), [Apple account guidelines](https://developer.apple.com/design/human-interface-guidelines/managing-accounts)

----

### Registration via social media

- [ ] Creating an account on the first authorization via social media. If the email already exists, do not create a duplicate account. If an account was created via social media, define whether its email can be changed and what happens to the social media link.
- [ ] Getting data from social media (with the user's permission and consent). Synchronization when user data changes on the social network (name, photo).
- [ ] Revoking the app's access to social media data (withdrawal of earlier consent).

----

### Roles

- [ ] Description of each role and its set of actions.
- [ ] Interactions between users with different roles. Interactions between users with the same role.
- [ ] Changing from one role to another: under what conditions?
- [ ] Approximate share of users in each role. Which role is most important?
- [ ] Is there a permission matrix (roles × actions)?
- [ ] Is every role restriction enforced on the server, not only hidden in the UI?
- [ ] When a role changes while the user is logged in, when does the app update?

----

## Map

- [ ] Initial map load. Which part should be loaded first? What are the default center and scale? Is there an orientation (compass) button?
- [ ] Loading and drawing elements. Must loaded elements be cached? When must elements be updated?
- [ ] Element behavior: pins, pop-ups, pin cards, routes on the map, orientation.
- [ ] Location (location permissions): revoking permissions in the app and in the system settings, and repeating requests. Sending the location when the app is closed or minimized.
- [ ] Support for zooming, rotating and tilting the map.
- [ ] Is precise or approximate location required? Is background location justified and declared in the store?
- [ ] Are offline maps needed, and what happens when map tiles fail to load?
- [ ] What are the map provider's quotas and costs, and what happens when a quota is exceeded?
- [ ] Is the map content available to screen readers, or is there an alternative list view?
- [ ] How often and how accurately is the location updated (battery impact)?

----

## Chats

- [ ] How are messages handled when sent over poor Wi-Fi, with no Internet connection, or with an unstable connection? Resending messages.
- [ ] Group chats: logic for adding and removing participants; maximum number of participants.
- [ ] Message sent, delivered and read statuses (especially in group chats: when is a message considered *read*?).
- [ ] Loading chat history (same questions as for lists).
- [ ] Additional features: deleting messages, showing the "[name] is typing" status, preview of files to be sent, resending a message, editing a message.
- [ ] Transport mechanism for chats (WebSocket, long polling, push?).
- [ ] How are message order and duplicates handled when a message is resent after a timeout?
- [ ] How does the connection recover after a network switch or a return from the background?
- [ ] New messages while in the background: notification content, badge count and opening the correct chat.
- [ ] How can users report and block others and filter content?
- [ ] Attachments: file picker, size limits, upload progress and cancelling.

Documentation: [Google Play user-generated content policy](https://support.google.com/googleplay/android-developer/answer/9876937), [App Store Review Guidelines (1.2)](https://developer.apple.com/app-store/review/guidelines/)

----

## Uploading files to the server and downloading files to the device

- [ ] File formats: which formats must the system support, and for which must it show an error?
- [ ] Resuming an interrupted upload or download: automatic, or after user confirmation?
- [ ] Maximum number and size of files uploaded or downloaded at once.
- [ ] Insufficient device storage for downloading a file. In practice, there have been cases where there wasn't enough space not only to download a file but even to write an entry to the database. Such issues had to be handled.
- [ ] Cancelling a file upload or download.
- [ ] Replacing one file with another.
- [ ] Where are downloaded files stored, and can the user access them (Downloads / MediaStore on Android, Files app on iOS)? Is external storage (SD card) in scope? (Android scoped storage restricts access.)
- [ ] Downloading in the background when the application is minimized.
- [ ] What happens to a transfer when the app is closed during it?
- [ ] Is there a notification with progress and a cancel option?
- [ ] What happens on a metered (cellular) network?
- [ ] Are files validated on the server as well as in the app?

Documentation: [Android data storage](https://developer.android.com/training/data-storage), [User-initiated data transfers](https://developer.android.com/develop/background-work/background-tasks/uidt), [iOS background downloads](https://developer.apple.com/documentation/foundation/downloading-files-in-the-background)

----

## External devices

- [ ] Connecting and disconnecting a device. The communication channel through which it interacts with the application (Wi-Fi/Bluetooth).
- [ ] The influence of an external device on application logic.
- [ ] External device configuration. Are there any systems that manage the external device?
- [ ] The maximum distance at which an interaction occurs.
- [ ] Signal strength/power. Consider what factors might influence these parameters. For example, if a device is hidden inside a metal container, the likelihood of losing its signal increases significantly.
- [ ] Connecting multiple external devices simultaneously. For instance, switching from one device to another can lead to some interesting scenarios.
- [ ] Connecting to an external device while the app is minimized or the screen is locked.
- [ ] Which Bluetooth permissions are needed, and what happens when they are denied?
- [ ] What background connection behavior is required, given the platform limits?
- [ ] Is the firmware of the external device updated through the app?
- [ ] Will QA have hardware samples or simulators?

Documentation: [Android Bluetooth permissions](https://developer.android.com/develop/connectivity/bluetooth/bt-permissions), [Core Bluetooth](https://developer.apple.com/documentation/corebluetooth)

----

## Audio player

- [ ] Supported file formats.
- [ ] Caching of the content being played. It is essential to determine the amount of data that needs to be cached to ensure a good user experience.
- [ ] Background playback. Is it necessary to continue loading data when the app is running in the background?
- [ ] Player notifications in the system notification shade.
- [ ] Integration with Bluetooth headsets, CarPlay, and other external systems.
- [ ] How does playback react to calls, other apps' audio and navigation prompts (pause or lower the volume)?
- [ ] Does playback pause when headphones are unplugged?
- [ ] Which lock screen and notification controls are needed?
- [ ] Are Android Auto and CarPlay in scope?

Documentation: [Android media playback controls](https://developer.android.com/media/media3/session/control-playback), [Apple audio guidelines](https://developer.apple.com/design/human-interface-guidelines/playing-audio)

----

## Payment by bank card

- [ ] Linking and removing a bank card in the user profile: is there a verification hold for a small amount (for example, €1) that is voided or released?
- [ ] Payment using a linked card: is additional confirmation (3-D Secure) required for subsequent payments?
- [ ] Error handling during card linking or payment attempts.
- [ ] Synchronization of the list of cards when multiple clients are used within the system (e.g., a web version and an iOS version).
- [ ] Scanning and recognizing card numbers using the camera.
- [ ] Is card payment allowed by store rules (physical goods and services), or must store billing be used (digital goods)?
- [ ] Are Apple Pay and Google Pay supported?
- [ ] Is it confirmed that the app never stores full card numbers and uses the payment provider's SDK and tokens (PCI DSS)?
- [ ] Are provider test cards available for success, decline, 3-D Secure, insufficient funds and expired card?
- [ ] How is a duplicate payment prevented on a retry or double tap?
- [ ] How is the payment status recovered if the app is closed or the network is lost after the bank has confirmed?

Documentation: [Google Pay for Android](https://developers.google.com/pay/api/android/overview), [Apple Pay](https://developer.apple.com/apple-pay/)

----

## In-app purchases and subscriptions

- [ ] What are the products, prices, regions, free trials and introductory offers?
- [ ] How are purchases restored?
- [ ] What happens on renewal, cancellation, grace period, billing retry, refund, upgrade and downgrade?
- [ ] Can a purchase made on one platform be used on another (web, Android, iOS)?
- [ ] Are purchases validated on the server?
- [ ] Which test tools are available (StoreKit testing in Xcode, sandbox accounts, Google Play license testers)?

Documentation: [StoreKit](https://developer.apple.com/documentation/storekit), [Apple In-App Purchase](https://developer.apple.com/in-app-purchase/), [Google Play Billing](https://developer.android.com/google/play/billing), [Test Google Play Billing](https://developer.android.com/google/play/billing/test)

----

## Time, calendar, timer

- [ ] Calendar/time. Does an incorrectly set date or time affect the application's logic? Is it possible to select a specific time period? What is the range of valid values?
- [ ] Timer. Is it local or server-based? How is the server-side timer synchronized? For instance, an Android application could rely on the device's uptime (time since the device was powered on) rather than the time set in the system settings. This ensures that the timer remains unaffected by any changes the user might make to the system clock.
- [ ] Does the server store time in UTC? Which time zone is displayed: the device's, the event's or the account's?
- [ ] How are daylight saving time changes and recurring events handled?
- [ ] Which locale formats apply (12/24-hour clock, first day of the week)?
- [ ] How are long timers validated after a device reboot, which resets the uptime? (On iOS, check which monotonic clock is used.)

----

## Notifications

- [ ] Types of notifications. Are there notifications for specific events that are hard-coded into the application, or are there push notifications sent by the server?
- [ ] Actions available via notifications. What happens when you tap on a notification? What if you dismiss it? What happens if a notification becomes outdated and is no longer valid?
- [ ] Linking notifications to a specific user account. What actions signal to the server that one user has logged out and another has logged in?
- [ ] When is notification permission requested, and how does the app work if the user declines?
- [ ] Which Android notification channels exist?
- [ ] What happens on tap when the app is in the foreground, in the background or closed, and what is the back stack?
- [ ] What content may appear on the lock screen?
- [ ] How is the push token handled on refresh, reinstallation and change of user?
- [ ] Are rich notifications needed (images, action buttons, reply from the notification)?
- [ ] How will QA send test notifications?

Documentation: [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging), [Notification channels](https://developer.android.com/develop/ui/views/notifications/channels), [iOS notification permission](https://developer.apple.com/documentation/usernotifications/asking-permission-to-use-notifications), [Apple notification guidelines](https://developer.apple.com/design/human-interface-guidelines/notifications)
