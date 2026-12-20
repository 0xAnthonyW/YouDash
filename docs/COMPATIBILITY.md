# Compatibility and known limits

## iOS compatibility

**YouDash does not work on iOS 27.2.** There is no verified workaround. The earlier 26.4–27.2 range overstated compatibility. These observations apply to specific setups.

| iOS | What we know |
| --- | --- |
| 26.6 | One user [reported success](https://github.com/sa4hnd/YouDash/issues/3) before switching to 27.2. |
| 26.7 | [Audio without an icon or window](https://github.com/sa4hnd/YouDash/issues/9). Signing and vehicle support are unverified. |
| 27.0.1 | Demonstrated with an iPhone and Apple’s standalone CarPlay Simulator. |
| 27.2 | Unsupported. Reports include [a template without a window](https://github.com/sa4hnd/YouDash/issues/3) and [a grey screen with no scene on 27.2 RC](https://github.com/sa4hnd/YouDash/issues/7). |
| 27.3 beta | [A template appeared without a window](https://github.com/sa4hnd/YouDash/issues/3) on the Standard Video Playback preset. No verified fix. |

## Demonstrated baseline

Actual YouTube 21.42.4 + YouMod 2.0.0, reporting 21.45.4, with the native YouTube player and this CarPlay module. UI and playback success were reported on a development iPhone running iOS 27.0.1 with several CarPlay display profiles. This is not certification for every head unit or every account.

The source targets iOS 17.0. A compilation target is not a promise that every target OS supports the required drawable CarPlay scene, entitlement, or vehicle behavior.

| Area | Behavior / limitation |
| --- | --- |
| Native phone scene | Preserved rather than replaced with a guessed initializer |
| Display sizes | Scale derives from the safe viewport; landscape supports split watch layout |
| CarPlay routing | Requires an authorized drawable window; templates alone cannot show arbitrary native views |
| Playback | Uses YouTube's existing engine; service behavior may vary by account/version |
| Reported version | 21.45.4 workaround; actual executable stays 21.42.4 |
| App updates | May rename private classes/selectors or alter layouts; compatibility is not automatic |
| Input | Native fields need to expose standard text-input APIs |
| Optional tweaks | Removed by default to reduce conflicts |
| Installation | Appropriate personal signing and capabilities required |

## Diagnosing a missing display

The development setup used an iPhone running **iOS 27.0.1**, **Xcode 27.2**, and Apple's standalone **CarPlay Simulator**, including duplicated/custom display configurations. The exact standalone simulator build number was not recorded.

While parked, open YouDash on the car display. Check the app’s `Documents/YouTubeCarPlay.log` for the last step that succeeded.

- **Audio only, no icon.** Check that the final app signature and embedded profile both authorize `com.apple.developer.carplay-video`. Confirm the vehicle supports video playback while parked. Ordinary CarPlay audio can work independently.
- **Icon, then a grey screen.** If the log shows the integration loaded but no CarPlay `Route scene`, `Template connected` or `Window connected` lines, the app has no observed CarPlay scene to update. This is the case reported on a wired 2019 Mercedes GLA in #7. The cause remains unconfirmed.
- **“CarPlay interface unavailable” or the older “Waiting for a CarPlay window.”** A `Template connected: window=none` line without a later `Window connected` means the app received only a template. Opening the phone app cannot force a window. Current source updates the status if a window arrives or disappears.
- **Window connected, then blank video.** Include the next few redacted handoff or playback messages. This is a separate failure after window delivery.

Apple documents the [template callback that supplies a CPWindow](https://developer.apple.com/documentation/carplay/cptemplateapplicationscenedelegate) for navigation apps. YouDash is a video integration. Its native interface needs a drawable window, which a video entitlement or template alone does not guarantee. The project has no supported navigation-entitlement mode.

For simulator comparisons, record the exact profile and whether it was duplicated or customized. Switching presets has not been verified as a workaround.

## Playback error 14

“Something went wrong. Refresh and try again later” is a generic playback failure. Reloading on every failure can create an interruption loop; it does not repair the cause. In the development session, restoring native request-signal/ad-coordinator methods did not fix it and introduced ads, so that experiment was reverted. Incognito also failed. Reporting version 21.45.4 was then observed to resolve playback on that device.

These are observations, not a guarantee. Upstream reports remain relevant:

- [YouMod #172 — playback stops during viewing](https://github.com/Tonwalter888/YouMod/issues/172)
- [YouMod #86 — playback-fix failures and error 14](https://github.com/Tonwalter888/YouMod/issues/86)
- [uYouEnhanced #903 — version-related workaround discussion](https://github.com/arichornlover/uYouEnhanced/issues/903)
- [YTLite #364 — mixed results across versions and configurations](https://github.com/dayanch96/YTLite/issues/364)

An AVPlayer-backend replacement was considered but **not included** in this baseline. It is not necessary to build this project.

## Report a useful issue

Include actual and reported versions, OS version, viewport dimensions, whether the issue affects phone/car/both, and exact reproduction steps. A cropped screenshot may help, but remove account names, notifications, location, and unrelated desktop content. Do not upload your provisioning profile, account state, raw app container, or unreviewed logs.
