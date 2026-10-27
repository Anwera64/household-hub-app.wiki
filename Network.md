
* **Two apps, two hubs (#134):** debug builds are the dev app (`com.homelab.household.dev`, "HyggeHub
  Dev", the terracotta icon) and talk to `hub.devUrl`; release builds are the household's
  (`com.homelab.household`, "HyggeHub") and talk to `hub.prodUrl`. Both install side by side. The
  addresses are in `gradle.properties`, with `telemetry.devUrl` and `telemetry.prodUrl` for the logs.
  Android puts them in `BuildConfig.HUB_URL` per build type; iOS reads `HubBaseUrl` from Info.plist,
  which `project.yml` sets per configuration. `:core:data`'s `DEFAULT_BASE_URL` is the dev address,
  the SDK's default for tests and tools. Override one per build with `-Phub.devUrl=...`.
* **Version:** `app.version` in `gradle.properties`, for both apps; the build number is derived from
  it (1.2.3 becomes 10203). `project.yml` repeats both numbers, because Xcode can't read
  `gradle.properties`; `AppVariantsTest` fails when they differ. Merging a change to `app.version`
  releases it.
* **API prefix:** `/api/v1`
* The Android engine runs with **no read or call timeout**: a long answer pauses between tokens, and
  OkHttp's 10-second default would cut the stream. An on-device test holds that line.
* The iOS engine needs the same fix in Apple's terms: NSURLSession's default
  `timeoutIntervalForRequest` is 60 seconds and measures the gap *between bytes*, so it would cut a
  pausing answer just the same. `PlatformModule.ios.kt` sets it to 3600 s, and
  `timeoutIntervalForResource` to 86400 s. Unlike OkHttp, `0` does **not** mean "no timeout" there —
  hence large finite values. `DarwinSseLongPauseTest` holds that line.
