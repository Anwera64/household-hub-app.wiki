
```powershell
# Everything that runs on the JVM (domain, data, presentation, shared, Compose UI tests)
.\gradlew.bat jvmTest

# Architecture and DI guards on their own (also run by the pre-commit hook)
.\gradlew.bat :shared:jvmTest --tests "*CleanArchitectureBoundaryTest*" --tests "*KoinDependencyGraphTest*"

# The same JVM tests with Ktor's dispatcher switch forced on, reproducing Native's semantics in
# seconds. Emitting inside `statement.execute { }` silently dropped every SSE event on iOS; Ktor 4
# makes that switch the default everywhere, so this is how Android stays fixed too.
.\gradlew.bat :core:data:jvmEngineDispatcherTest

# On-device tests (needs a running emulator or a phone)
.\gradlew.bat :core:data:connectedAndroidTest      # Keystore session storage
.\gradlew.bat :androidApp:connectedDebugAndroidTest # launch smoke test + SSE streaming proof
```

```bash
# iOS simulator (macOS only; needs python3 for the SSE fixture server in tools/sse_fixture.py,
# which Gradle starts and stops around these tasks on the fixed port 8749)
./gradlew iosSimulatorArm64Test           # everything on the simulator: core, shared, and the
                                          # 104 Compose UI tests, which run here as well as on the JVM
./gradlew :shared:iosSimulatorArm64Test   # ~10s, includes the Darwin SSE lock-step proof

# SLOW, >75s: the only thing guarding timeoutIntervalForRequest in PlatformModule.ios.kt.
# Opt-in — `check` and `build` skip it, it runs only when named.
./gradlew :shared:iosSimulatorArm64SlowSseLongPauseTest
```

The Keychain is the one thing Gradle cannot test. A bare Kotlin/Native test binary is spawned
outside the simulator's daemon environment, so every `SecItem*` call returns `errSecNotAvailable`
(-25291). `KeychainSessionStorage` is covered instead by an XCTest bundle **hosted by the app**,
which does have the entitlements — run it from Xcode, or:

```bash
cd iosApp
xcodegen generate
xcodebuild test -project HouseholdHub.xcodeproj -scheme HouseholdHub \
  -destination 'platform=iOS Simulator,name=iPhone 17'
```

The two iOS SSE proofs drive the real `Flow<ChatStreamEvent>` the app collects — the Koin Darwin
engine, the real `SessionRepositoryImpl.streamChatTurn`, collected off the engine's dispatcher.
`DarwinSseLockstepStreamingTest` proves incremental delivery causally: the fixture refuses to write
delta N+1 until the client has acked delta N over a second connection, so a buffering engine
deadlocks rather than passing by luck. `DarwinSseLongPauseTest` outlasts NSURLSession's 60-second
default `timeoutIntervalForRequest`, which is why it cannot be made cheap.

`DataLayerBoundaryTest` enforces the rule inside `:core:data` that the layer boundaries cannot
see: a repository never holds an `HttpClient`, Ktor stays inside `datasource/` and `network/`, and
a data source returns DTOs rather than domain models. It is what keeps repository tests mockable —
they run against Mokkery fakes with no engine, no HTTP and no scheduling to race, while the wire is
covered a level down in `Ktor<X>RemoteDataSourceTest`.

The architecture tests enforce: domain has no outward dependencies; presentation never imports data;
data never imports presentation; `commonMain` has no `java.`/`javax.`/`android.`/`platform.`/engine
imports (though for `platform.` the compiler rejects it first — the rule is there to state intent); no
module outside `:core:domain` names a use-case implementation; the
UI module imports only presentation and domain; and every module's **production** Gradle
dependencies point inward. Test source sets are exempt from that last one — the full-stack UI
tests in `:composeApp` wire the real graph from `:shared`, while `composeApp/commonMain` still
can't reach past `:core:presentation`.

`DesignSystemTokenTest` sits beside them and guards the design system instead of the layers: no raw
`dp` in `composeApp/commonMain` outside `app/theme`, which is the only place space and size are
decided, and no reading `DefaultSpacing` / `DefaultSizes` around the theme — `HearthIcon`, whose
vectors are built outside composition, is the one listed exception. Test sources are exempt — an
assertion is free to name a real number.

## On CI

`.github/workflows/ci.yml` runs the same tasks on every push and pull request to `master` and
`release/**`, with no path filter. A `workflow-tests` job runs the node tests that guard the workflows.
The Android and iOS lanes start together:

| Job | Runner | Runs |
| :--- | :--- | :--- |
| `compile` -> `jvm-tests` -> `android-ui-tests` | `ubuntu-latest` | The Android APKs, `jvmTest`, then the on-device tests on an API 36 emulator. Chained, so the emulator only boots for a commit that already builds and passes its JVM tests. |
| `ios-simulator-tests` | `macos-26` | `iosSimulatorArm64Test`, then `:shared:iosSimulatorArm64SlowSseLongPauseTest`. |
| `ios-app-tests` | `macos-26` | `xcodegen generate`, the app-hosted Keychain XCTest bundle, and `:iosApp:linkDebugFrameworkIosArm64`. |

The two iOS jobs declare no `needs:`, so they start alongside `compile` rather than queueing behind
the Android chain — a commit gets both answers in one wall clock. They cannot share the Linux jobs:
the only iOS targets declared are `iosArm64` and `iosSimulatorArm64`, so no Linux or Intel image can
build them, and `shared/src/iosTest` holds proofs about NSURLSession that have no JVM equivalent by
construction. `macos-26` is pinned rather than `macos-latest` for that second reason.

Two things CI does that a local run does not. The long-pause SSE proof is opt-in here but always-on
there — it is the only guard on `timeoutIntervalForRequest`, and a runner is the right place to spend
the 75 seconds. And `:iosApp:linkDebugFrameworkIosArm64` compiles the framework for a real phone,
which nothing else covers: `xcodebuild` only ever builds the simulator slice.

`ios-app-tests` picks its simulator by UDID out of `xcrun simctl list devices available`, never by
device name. The runner image has shipped more than once with an Xcode whose paired simulator runtime
was missing, and a named device fails hard in that window.

`.github/tests/ci-workflow.test.js` (run by `node --test .github/tests/*.test.js`, the `workflow-tests` job and the pre-commit hook) asserts all of the above
about the workflow file itself — that the iOS jobs exist, run on macOS, declare no `needs:`, name
those tasks, and select a simulator by UDID. Change the workflow and that test is what tells you
whether you changed what you meant to.

