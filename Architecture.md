
```
:androidApp ─┐
             ├─► :composeApp (UI) ──► :core:presentation ──► :core:domain ◄── :core:data
:iosApp ─────┘                                                                  ▲
     │                                                                          │
     └────────► :shared (DI coordinator) ───────────────────────────────────────┘
```

* **`:core:domain` (pure Kotlin core):** entities, repository protocols, use cases. Zero dependencies
  on Android, JVM, Ktor, serialization or UI frameworks.
* **`:core:data` (network & persistence):** depends only on `:core:domain`. **A repository never
  does the call itself** — it orchestrates data sources and maps what they return, and
  `DataLayerBoundaryTest` fails the build if one reaches for Ktor.

  | Package | What lives there |
  | :--- | :--- |
  | `network/` | The HTTP plumbing, and the only place outside `datasource/remote/` that holds Ktor: `HubConfig` (the one hub address, injected), `KermitKtorLogger`, `PublicEndpoints`, `signOutOnUnauthorized`, `NetworkExceptionHelper`, and `HubResponse` — `reachingHub`, `ensureJsonSuccess`, `throwIfSignInRefused`, `throwIfPinRefused`, `codeGuessesLocked`, which is where every one of the hub's answers becomes a domain exception, named once. |
  | `datasource/remote/` | One `<X>RemoteDataSource` protocol and one `Ktor<X>...` implementation each for auth, members, sessions, agents, spaces, memories, gossip and server status. A call in, a DTO out. `sse/DefensiveSseStreamReader` — token-by-token SSE with prompt-delimiter sanitisation — belongs to the session one. |
  | `datasource/local/` | What the phone keeps: `StoredSessionLocalDataSource` (the token and the member it belongs to, one implementation per platform), `AuthEventsLocalDataSource` (the sign-out relay), `SessionCacheLocalDataSource` (each conversation's messages, and which secret ones are locked). |
  | `repository/` | Orchestration and mapping. Zero Ktor imports. |

  **DTOs below the repository, domain models above it** — a data source speaks `dto/` and throws
  domain exceptions, and `mapper/` turns one into the other in the repository. Two data sources are
  exempt, each for a reason written in the file: `ServerStatusRemoteDataSource`, because "is the hub
  reachable?" has no failure case and `ServerStatus` already *is* the answer; and
  `SessionRemoteDataSource`, because `ChatStreamEvent`'s variants are the SSE protocol's `type`
  field one for one.

  Session storage holds the token **and the member the hub last said it belongs to**, in one item,
  with one implementation per platform and all the same semantics — a `null` refresh token leaves
  the stored one alone, saving a token never disturbs the stored member, `clear()` wipes both,
  anything unreadable reads as signed out, and nothing throws: `FileSessionStorage` (JVM),
  `KeystoreSessionStorage` (Android, AES-256-GCM key in the Android Keystore, file in
  `noBackupFilesDir`) and `KeychainSessionStorage` (iOS, a generic-password item marked
  `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` so it never syncs to iCloud or restores onto
  another device — the Apple equivalent of `noBackupFilesDir`. It keeps no cache; the
  read-modify-writes in `saveTokens` and `saveUser` need the `NSLock`).

  The member is kept there, rather than in memory, because the profile has to draw a name and a
  colour on a cold start with no hub to ask — `getCurrentUser()` reads the phone, and asks the hub
  only when there is a token with no member beside it.
* **`:core:presentation` (state & ViewModels):** depends only on `:core:domain`. One package per
  screen (`presentation/launch/`, `firstrun/`, `profilepicker/`, `pinentry/`), each holding that
  screen's `ViewModel`, its `UiState` and its `Event` — for example `LaunchViewModel` with
  `HubStatus` (`Checking` / `Unavailable`).
* **`:composeApp` (UI):** depends only on `:core:presentation` and `:core:domain`. Hearth theme
  (Copenhagen Day / Midnight Espresso), 31 Hearth icons (the sheet's 30 and the PIN pad's delete),
  shared components, the screens and the Nav3 host. `ExternalApps` is the seam for handing the
  user to another app (Tailscale, from the offline screen). Never imports `data`, `di`, `sdk` or
  Ktor — enforced by a test.
* **`:shared` (DI coordinator):** Koin graph, `platformModule` (`expect`/`actual`: HTTP engine and
  session storage per platform), `HouseholdHubSdk` entry point, and the architecture tests.
* **`:androidApp`:** the Android application — `HouseholdHubApplication` (starts Koin with the
  Android context), `MainActivity` (`installSplashScreen()`, then
  `setContent { App(AndroidExternalApps(this)) }`), the system splash (`Theme.HyggeHub.Starting`:
  the launch tile, `drawable/splash_tile`, on the canvas, day and night), and the on-device tests.
* **`:iosApp`:** the iOS application, mirroring `:androidApp` — the only iOS-side module allowed to
  depend on both `:composeApp` and `:shared`, so `MainViewController` (`ComposeUIViewController { App() }`)
  can start Koin without `:composeApp` ever importing `sdk` or `di`. It produces the
  `HouseholdHubKit` framework, and holds the Swift app and the Keychain XCTest.

**Use cases are protocols.** `usecase/<Name>UseCase.kt` is the interface, `usecase/impl/<Name>UseCaseImpl.kt`
the implementation, and `DomainModule` is the only place an implementation is ever named —
`use_case_implementations_are_named_only_by_the_di_module` enforces that. It is what makes a
ViewModel's collaborators mockable at all: a final class cannot be mocked by any library that builds
its mocks at compile time, which every Native-capable one does. 8 of the 36 are plain `interface`
rather than `fun interface`, because Kotlin forbids a default parameter value on a functional
interface's abstract method.

