### Welcome to Simple Telegram Sign-In wiki!
The asset provides Telegram sign-in for Android, iOS, Windows, macOS, Universal Windows Platform (UWP) and WebGL apps made with Unity.

### Benefits
* Cross-platform user auth for cross-platform games and apps
* No plugins, no 3rd party libs, no dependencies
* No impact to build size
* [SFSafariViewController](https://developer.apple.com/documentation/safariservices/sfsafariviewcontroller) is used on iOS (required by App Store review)
* Deep linking for Windows (UNITY_STANDALONE_WIN)

### Terminology
* `URI` is a uniform resource identifier.
* `URL` is a uniform resource locator. URL is the subset of URI, it identifies the web address or location of a unique resource.
* `Custom URI scheme` is the first part of a URI before `:`, it's used to determine an app that should be activated with **deep linking**. The second part of a URI is `path`, it can be used to pass additional parameters to the app. For example, `simple.oauth:/oauth2/telegram` has `simple.oauth` scheme and `/oauth2/telegram` path. Note that `path` should begin with a single slash, which is different from regular HTTP URLs.
* `Protocol` for Universal Windows Platform is the same thing as `Custom URI scheme` for Android and iOS.
* `Authorization Middleware` is my implementation of an intermediary between Telegram and your app.

### Understanding how it works
* Your app navigates users to `Authorization Middleware` using a default web browser (embedded webviews are not allowed)
* `Authorization Middleware` shows `Telegram Widget` or performs silent auth call (depending on `ShowTelegramWidget` setting)
* Users perform sign-in inside Telegram popup
* `Telegram Widget` returns auth data to `Authorization Middleware`
* `Authorization Middleware` redirects auth data to your app with deep linking (when possible)
* `Authorization Middleware` returns data by app request when deep linking is not possible (Editor, WebGL)

### Preconditions
* For **Android, iOS, macOS, Windows and UWP** (platforms that support deep linking): **COME UP WITH** your `Custom URI scheme` (or `Protocol`). It MUST contain the period symbol `.` and small alphanumeric symbols only (no spaces, no undercores). In my example it is `simple.oauth`, but it can be ` jelly.bean` (**note** that `Custom URI scheme` is not the same as your actual package name or bundle id).
* For **Android, iOS, UWP**: enable deep linking as described in Unity [documentation](https://docs.unity3d.com/Manual/deep-linking.html) or as described below.
* For **Android**: create `AndroidManifest.xml` inside `Assets/Plugins/Android/`, **SET** your `Custom URI scheme` inside, like `<data android:scheme="simple.oauth" />`. You can use `AndroidManifestExample.xml` from the asset as an example, just copy, rename and edit. **AGAIN, DON'T FORGET TO REPLACE** `simple.oauth` with your `Custom URI scheme`!
* For **iOS and macOS**: navigate to `Player Settings > Other > Configuration` and add your `Custom URI scheme` to `Supported URL schemes`. In Xcode, make sure that the URL scheme is added ([Register your URL scheme](https://developer.apple.com/documentation/xcode/defining-a-custom-url-scheme-for-your-app#Register-your-URL-scheme)).
* For **Universal Windows Platform**: navigate to `Player Settings > Publishing Settings` and set `Protocol` (it **MUST** contain a period symbol, for example `simple.oauth`), then enable `InternetClient` in `Capabilities`.
* For **Windows**: refer to [Settings for Windows](https://github.com/hippogamesunity/SimpleTelegramSignIn/wiki/Settings-for-Windows) section

### Setup steps
1) Add [@BotFather](https://web.telegram.org/a/#93372553) on Telegram
2) Create a new bot with `/newbot` command, provide name and `username`
3) Execute `/setdomain` command and add `https://hippogames.dev` (`Authorization Middleware`)
4) Configure `Resources/TelegramAuthSettings.asset`
	* Set `Bot Id` (digits only, without #) which is displayed in Telegram conversation with your bot
	* Set `Bot Name` (without @) which is `username` from step 2
	* Set `Custom Uri Scheme` picked in Preconditions
	* Set `ShowTelegramWidget` if needed (otherwise silent auth will be called)
	
### Checklist
- [x] `Custom URI scheme` is picked, and it has a different value than `simple.oauth`
- [x] `Custom URI scheme` is set in 2 places: [1] Resources/TelegramAuthSettings.asset, [2] your application manifest (AndroidManifest.xml for Android, `Supported URL schemes` for iOS, `Protocol` for UWP)
- [x] `Bot Name` is copied to Resources/TelegramAuthSettings.asset

### Usage
1) Check our `Example` scene and C# code of `Example.cs`
2) Create an instance of `TelegramAuth`
3) Call `TelegramAuth.SignIn`
4) Create `OnSignIn` callback as the first argument for `TelegramAuth.SignIn` to obtain `UserInfo`
5) Build and test
6) Write a review on the Asset Store :)

### Best practices
* Call `TelegramAuth.SignIn` with `caching: true` to return cached `UserInfo`
* Call `TelegramAuth.SignIn` with `caching: false` to request `UserInfo` from Telegram each time
* You can use `TelegramAuth.SavedAuth` to get `UserInfo` (don't forget to check all values for null)
* Call `TelegramAuth.SignOut` when 'Sign out` button is pressed (optional)
* Disable debug logs for production by setting `TelegramAuth.DebugLog = false`

### Next steps (optional)
* It's recommended to deploy your own trusted `Authorization Middleware` to handle sensitive data. Please refer to [Authorization Middleware](https://github.com/hippogamesunity/SimpleSignIn/wiki/Authorization-Middleware) article.
* You can use this asset with `async` methods, just refer to `TelegramAuthAsync.cs` for examples

### Notes
* Don't use default credentials that come with the asset in production, they are for test purposes only and can be disabled/blocked
* Check [Manual cancellation](https://github.com/hippogamesunity/SimpleTelegramSignIn/wiki/Manual-cancellation) if needed

### Known issues
* Some web browsers may block deep links by default. Test on another device or browser if redirecting doesn't happen.
* For security reasons Telegram allows OAuth in trusted browsers only. Requests from embedded browsers (web views) and emulators may be blocked.
* When using deep linking for **Windows**, `Force Single Instance` should be enabled in `Player Settings`.
* The App Store review team may reject your app with the reason "poor user experience" if you're using `Sign in with Telegram` as a primary method. Implement [Sign in with Apple](https://docs.unity.com/ugs/manual/authentication/manual/platform-signin-apple) as a primary method or implement the functionality to create user accounts inside the app.
* When `ShowTelegramWidget` is set to False some browsers may block popups or promt a user.

### Support
* [FAQ & Troubleshooting](https://github.com/hippogamesunity/SimpleTelegramSignIn/wiki/FAQ-&-Troubleshooting)
* [Discord](https://discord.gg/4ht2AhW)

### Links
* [Telegram Widget](https://core.telegram.org/widgets/login)