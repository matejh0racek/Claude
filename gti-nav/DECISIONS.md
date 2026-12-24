# GTI Nav: why things are the way they are

Notes from building the app, so the reasons survive. Covers the iPhone/CarPlay app (`gti-nav/`) and the Android/Android Auto app (`gti-nav-android/`).

## Stack

- iOS: Mapbox Navigation SDK v3.32.1 (UIKit), Mapbox Maps 11.32.1, Swift 5 mode, iOS 16+.
- Android: Mapbox Navigation SDK v3 "navigationcore" 3.30.7 (pairs with Maps 11.30.7), `androidx.car.app` 1.7.0, AGP 8.10.1, Kotlin 2.1.21, minSdk 26.
- The Mapbox token is never committed. iOS keeps it in the local `Info.plist` (`run.sh` patches files in place and doesn't overwrite it); Android has a placeholder in `res/values/mapbox_access_token.xml`.

## Look

- Route red is `#E8122E` everywhere (route line, phone ETA). Alternatives are grey.
- Map style is `gti-dark-style.json`, shared by both apps, with 3D buildings added on top.
- Bars are Liquid Glass on iOS (`addGTIGlass`) and dark cards (`0xE6121216`) on Android.
- The blue Mapbox street-name pill was made transparent (`WayNameView.appearance` for phone, pad and CarPlay traits) and given a glass capsule instead.
- The Mapbox logo and attribution stay: Mapbox's terms require them.

## Car puck

- The puck is a 3D model of a white 2025 Polo GTI (`polo-gti.glb`), edited to have a white roof, a panoramic sunroof and white mirror caps.
- Model credit: "2023 Volkswagen Polo GTI" by tonielpro520, CC-BY-4.0.
- The scale is viewport-based. Phone uses `carScale = 3.4` (Waze-sized). CarPlay uses `carPlayCarScale = 2.4` because 3.4 looked too big on the car screen. Android uses the same values (`PHONE_CAR_SCALE`, `CAR_SCREEN_CAR_SCALE`).

## Camera (Waze-style)

- Pitched about 62°, close zoom (Android: 16.4–18.4). No extra pitching near manoeuvres and no framing past the manoeuvre, so the view stays steady like Waze.
- The car sits at about 70% of the screen height. On the phone the street-name pill covered it, so the car is placed at least 70 pt/dp above the pill's actual frame (`applyWazeFraming` on iOS, camera padding on Android).

## Bottom bar

- The bar shows three even columns: time left, ARRIVAL and distance. Only the emphasised value is red; captions are white at 55%.
- The ✕ (end) button moved onto the map. Mute and feedback buttons were removed, and voice is off.

## CarPlay

- **The CarPlay ETA is white, not red.** CarPlay only accepts system `CPTimeRemainingColor` values, and the closest one to red came out orange. White was the agreed fallback. The SDK keeps resetting it to green on every progress update, so `CarPlay.swift` re-sends the estimates with `.default` on the main queue right after the SDK does (`startWhiteETA`).
- **The car screen has no controls.** End, Unmute, Alternatives and route overview are removed while navigating (button delegates return `[]`); everything is controlled from the phone. Ending on the phone also ends CarPlay (`exitNavigation(byCanceling:)`).
- **The "Go" button colour can't be changed**, so the CarPlay "Test drive" button skips the preview screen and starts the trip directly.
- **Running in a real car needs Apple's `com.apple.developer.carplay-maps` entitlement.** That means a paid developer account and a request to Apple, and there's no workaround. Simulator testing works through `carplay.sh` with the Xcode 26 Simulator. Use `GTI_IOS=26.0`, because the 26.4 simulator's CarPlayTemplateUIHost crashes (an Apple bug).
- "CarPlay AI boxes" are Android devices that pretend to be a CarPlay phone. They can't run this iOS app.

## Android / Android Auto

- **Android Auto needs no permission for personal use.** Sideload it: open Android Auto settings, tap Version about 10 times, then turn on Developer settings → Unknown sources. Use the DHU to emulate a car screen on a computer.
- **Phone and car share one `MapboxNavigationApp`.** A drive started on the phone shows on the car screen.
- **The app uses its own car screen and route renderer.** Mapbox's `ActiveGuidanceScreen` and `CarRouteLineRenderer` can't be restyled red. `NavigationTemplate` requires at least one action, so there's a no-op "GTI" action. Unlike CarPlay, Android Auto allows a custom red ETA (`CarColor.createCustom`).
- The drive starts in the observer's `onAttached`, because `MapboxNavigationApp.current()` is null in `onCreate`. Real GPS starts only once the location permission is granted.
- The APK is limited to arm64-v8a and x86_64 (161 MB instead of 282 MB).
- The Mapbox maven repo needs no secret token for these artifacts.

## Real GPS and search

- iPhone: real GPS on a device; a simulated drive from a test origin in the simulator (`usesRealGPS`). "Where to?" uses `MKLocalSearchCompleter`. The test drive goes to Výstaviště Brno.
- Android: "Where to?" uses the Android Geocoder, biased to about ±0.5° around the last known location. "Start test drive" replays the route.

## Not verified

- The iOS GPS/search changes and the whole Android app compile in theory, but neither was run on a device. Android `assembleDebug` succeeded; iOS was not compiled where these notes were written.
