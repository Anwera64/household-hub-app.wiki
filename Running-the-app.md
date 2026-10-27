
```powershell
.\gradlew.bat :androidApp:installDebug
adb shell am start -n com.homelab.household.dev/com.homelab.household.MainActivity
```

On iOS, generate the Xcode project first — `project.yml` is the source of truth, and both the
`.xcodeproj` and the `Info.plist` it writes are generated and git-ignored:

```bash
cd iosApp
xcodegen generate
open HouseholdHub.xcodeproj   # then run on an iPhone simulator
```

Three things that wiring needs, none of which produce a useful error if missing:

* **`CADisableMinimumFrameDurationOnPhone`** in the plist — Compose Multiplatform 1.12 throws from
  `PlistSanityCheck` before drawing its first frame without it.
* **The plist is written explicitly** by `project.yml`, because Xcode silently drops
  `INFOPLIST_KEY_*` settings it does not recognise, and that key is one of them.
* **`ENABLE_USER_SCRIPT_SANDBOXING: NO`** — on by default since Xcode 15, and it denies Gradle every
  write outside DerivedData, so the framework build phase fails.

