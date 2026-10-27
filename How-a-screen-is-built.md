
`App()` is the theme and the platform's `ExternalApps`, and nothing else; `AppNavHost` owns the back
stack and is the only place that navigates. It wraps every destination in `WithEntryViewModels`, so
a screen's ViewModels go when it leaves the stack and a screen opened again starts fresh. Space
and size come off the theme like the palette does — `HearthTheme.spacing.lg`,
`HearthTheme.size.iconMd` — and a screen never writes a `dp` of its own; `DesignSystemTokenTest`
fails the build if it does. Every screen follows the same four files:

| File | What it is |
| :--- | :--- |
| `presentation/<screen>/<Screen>ViewModel.kt` | `StateFlow<<Screen>UiState>` for what is drawn, `Channel<<Screen>Event>` for what happens once (navigation, a toast). Never Compose. |
| `app/screens/<screen>/<Screen>Screen.kt` | **No dependencies in its signature** beyond navigation callbacks and a `Modifier`. It resolves its own ViewModel with `koinViewModel()`, collects the state with `collectAsStateWithLifecycle()`, collects the events with `ObserveEvents` and calls the content. |
| `app/screens/<screen>/<Screen>Content.kt` | Stateless: state in, lambdas out. Holds the `@Preview` functions. |
| `app/screens/<screen>/<Screen>UiStateProvider.kt` | A `PreviewParameterProvider` listing every state the screen can be in, so the previews and the screen test cover all of them from one list. |

Shared components in `app/components/` keep their previews beside them, in `<Component>Preview.kt`,
drawn inside `ComponentPreview` so they sit on the canvas; the icon set's grid is
`icons/HearthIconPreview.kt`. A new component gets one.

Events go through a `Channel`, not state: a `Channel` is consumed once, so a recomposition can't
navigate twice, and `ObserveEvents` only collects at `STARTED`, so a backgrounded screen can't
navigate behind the user's back.

Every string the UI writes lives in
`composeApp/src/commonMain/composeResources/values/strings.xml`, read with `stringResource` (or
`pluralStringResource` for counts). A reusable component takes its text as a `String` parameter and
the caller resolves it; only strings a component writes itself become resources. Nothing that
reaches a screen from below is a sentence — `HubStatus.Unavailable` carries a `HubFailure` and the
screen picks the wording, so the copy is translatable and the data layer stays out of the
language business.

## How a screen is tested

**One test file per screen**, in `composeApp/src/commonTest` so Android and iOS reuse it as they
are added. `<Screen>Test` composes the screen inside `TestApp`, which starts the app's real Koin
graph and overrides only the two seams `platformModule` binds — the HTTP engine and where tokens
are kept — plus a counting `FakeExternalApps`. Everything between the screen and the network is
the production wiring, so one test
covers the drawing, the ViewModel, the use case, the repository and the error mapping at once.

| Piece | Where | What it is |
| :--- | :--- | :--- |
| `TestApp`, `runScreenTest` | `app/testing/` | Shared, and screen-agnostic. `runScreenTest` installs a Main dispatcher and stops the global Koin context `KoinApplication` leaves behind — per composition, so one test can compose more than once. |
| `Fake<Screen>Hub` | beside the screen's tests | A `MockEngine` speaking only the endpoints that screen calls, with a swappable answer so a test can change the hub's mind halfway through. Named for its screen; a hub two screens share moves to `app/testing/` — `FakeSignInHub` serves both "Who's here?" and the PIN pad. |
| `<Screen>Robot` | beside the screen's tests | Every string the screen shows, named once — as the **resource**, resolved with `getString`, never as a second copy of the text. Each assertion **waits** for its text: the hub answers on its own coroutine, so `waitForIdle` — which only waits for Compose — can run first. |

**Every UI test goes through a robot**, not only screen tests: components and navigation have
theirs beside them too. `TestsGoThroughRobotsTest` fails the build when a `*ScreenTest.kt` has no
`*Robot.kt` in its folder, or when any test outside a robot looks a node up itself — `onNode…`,
`onAllNodes…`, `onRoot`, or a wait that names a node. Waiting on the fake hub
(`waitUntil { hub.… }`) stays in the test, since it is the hub being waited on, not the screen.

Navigation is tested on its own: `AppNavHostTest` passes `StubScreens` to `AppNavHost` and reads
the hoisted back stack, so it covers where the app goes with no Koin, no hub and no real screen.
Where it *opens* is `AppStartTest`: the host's own back stack reads the stored session through
Koin, so that one runs the stubs inside `TestApp` — home with a token kept on the phone, launch
without, and the hub never asked.

Because both the screen and its robot read the same resource, editing `strings.xml` can't fail a
test — that is the point, and it means copy is not what these tests are about. What they do pin is
the wiring, so prove a change by mutating that instead: swap two resource keys, or render the
wrong one, and the tests should fail.

These tests run on **both** the JVM and the iOS simulator — the same 104, name for name — which is
why `commonTest` holds no JVM-only library. The core modules mock with **Mokkery**, a compiler
plugin rather than a bytecode rewriter, which is why it works on Native; MockK is gone from the
client entirely. `:composeApp` still uses no mocking library at all, but the reason has changed:
not that a mock would nail the suite to the JVM, but that `MockEngine` plus hand-written fakes is
simply the better test for a screen wired to the real graph.

