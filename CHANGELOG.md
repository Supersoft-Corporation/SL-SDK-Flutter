# Changelog

## 0.1.1

- `triggerEvent` now accepts an optional `mode` parameter (`SoftlinkEventsMode.test` or `SoftlinkEventsMode.live`). Pass `SoftlinkEventsMode.test` to record a trigger as a QA/test action — excluded from live analytics and quota, capped at the last 100 most recent per event, and auto-deleted after 3 days. Omitting it is unchanged from previous versions (recorded as live).

## 0.1.0
* Added Swift Package Manager support for iOS (CocoaPods is still supported)
* Added an iOS privacy manifest (`PrivacyInfo.xcprivacy`)
* Fixed Android `device_id`: it was the OS Build ID (shared by devices on the same firmware). It is now a unique app-generated UUID, stored locally
* Existing Android installs get a new `device_id` after updating
* Raised the minimum versions to Flutter 3.41 and Dart 3.11, which SwiftPM's `FlutterFramework` dependency requires
* `SoftLink.setUserData()` now accepts `userData` (`Map<String, dynamic>`): `firstName`, `lastName`, `city`, `state`, `zip`, `country`, `gender`, `dob` are SHA256 hashed; other keys are sent as-is
* Deprecated the `maid` parameter of `SoftLink.setUserData()`: the SDK now reads the advertising ID itself (Android GAID, iOS IDFA passed to `init`)
* Install (`fingerprint/update`) and app-open events now send device model, brand, OS version, locale, screen size and a device user agent
* Android `device_model` is now the model only (e.g. `Pixel 7`), with the brand sent separately as `device_brand`; iOS sends the hardware identifier (e.g. `iPhone15,2`)
* Phone numbers are now normalised to digits only (country code included, no `+`) before SHA256 hashing, as Snapchat requires
* An advertising ID that is empty or all zeros (Android opt-out or missing AD_ID, iOS ATT denied) is no longer sent as MAID, and a zeroed IDFA no longer becomes the iOS `device_id`
* The SDK remembers the token of the last opened link for the duration set for the app in the SoftLink portal and adds it to `SoftLink.triggerEvent()` when no `linkToken` is passed
* A `linkToken` passed to `triggerEvent` replaces the remembered token; no token is sent when none is remembered or it has expired
* Needs the matching SoftLink backend (`/api/sdk/config`); without it nothing is remembered and events behave as before
* `SoftLink.triggerEvent()` now sends a `trigger_type` with every event: `inorganic` (token passed by the app), `indirect-inorganic` (token added by the SDK from storage) or `organic` (no token)
* `resolveToken` now sends the app API key (`X-API-Key`) so SoftLink can check that the link belongs to the app

## 0.0.13
* Added the platform info to enhance the analytics of an event


## 0.0.12
* Added `SoftLink.triggerEvent()` method for tracking custom events defined in SoftLink portal
* Added `eventKey`, `linkToken`, `sequence`, `lastEventKey`, and `metadata` parameters to event trigger
* Events are associated with deep link tokens for attribution tracking
* Events without `linkToken` are tracked as organic
* Added `SoftLinkEventName` class with standard event name constants
* Added `SoftLinkConversionMetadata` class for structured conversion metadata
* Added `SoftLink.setUserData()` method for improved ad platform signal quality — email and phone are SHA256 hashed before sending, never in plain text
* Added automatic `reportAppOpen()` call on SDK initialization for APP_OPEN event tracking on ad platforms
* Added `getDeviceDetails()` to capture real device info (OS version, device model, locale) for improved Snapchat signal quality
* Added `crypto` dependency for SHA256 hashing of user data
* Updated README with Trigger Events documentation


## 0.0.11
* Added `idfa` parameter to `SoftLink.init()` for iOS IDFA support
* When IDFA is provided (ATT authorized), it takes priority over IDFV for deferred deep linking
* Improved iOS deferred deep linking accuracy when user grants ATT permission

## 0.0.10

* Fixed Universal Links not incrementing click count and app open count on subsequent app opens
* Restored correct stream listener behavior from 0.0.6
* Fixed the `AndroidManifest.xml`file to include the `xmlns:android`tag

## 0.0.9

* Pass utm_source from URI to resolveToken for accurate traffic source tracking via Universal Links

## 0.0.8

* Fixed deep link re-triggering after first use by removing `_initialUriHandled` flag from stream check
* Added HTTP 201 status code support alongside 200 for runtime link generation response
* Fixed Android manifest: removed deprecated `package` attribute, added `queries` block for Play Install Referrer API support on Android 11+

## 0.0.7

* Updated the configuration to handle the `initial_uri` utilized twice
* Added the `Google Referrer API` and the `SKAdNetwork` Support

## 0.0.6

* Updated `device_info_plus` constraint to `^13.2.0`
* Added the Platform Support
* Added the fallback URL, and made the URL field optional

## 0.0.5

* Updated `device_info_plus` constraint to `^11.5.0`
* Updated `app_links` constraint to `^7.2.0`
* Fixed example `pubspec.yaml` SDK constraint
* Added `generateReferralLink` method for runtime dynamic link generation
* Added dartdoc comments to all public API elements
* Added example app
* Updated repository URL to `https://github.com/Supersoft-Corporation/SL-SDK-Flutter`

## 0.0.4

* Updated the README.md file to the correct version
* No code changes from 0.0.1

## 0.0.3

* Published under verified publisher supersoft.com.pk
* No code changes from 0.0.1

## 0.0.2

* Published under verified publisher supersoft.com.pk
* No code changes from 0.0.1

## 0.0.1

* Initial public release
* Deep linking support (app already installed)
* Deferred deep linking via IP + device fingerprinting
* Device-level install attribution (Android ID / iOS IDFV)
* Automatic duplicate URI deduplication
* GetStorage-based persistent storage
* Snapchat CAPI integration support via SoftLink backend
* `onDeepLink` callback for custom navigation handling
* Support for static and dynamic link types