
Three files are canonical, and everything else is a copy of them.
`app/theme/HearthColors.kt` decides every colour in the palette; `app/icons/HearthIcon.kt`'s
`HearthIcon.Household` decides the household glyph's path data; `tools/hearth_app_icon.svg` is the
icon artwork's vector source, its `<path>` `d` values kept byte-identical to `HearthIcon.Household`'s.

The glyph is hand-copied into five further places: Android's `drawable/splash_tile.xml` and
`drawable/ic_launcher_foreground.xml`, the two `HearthLaunchTile.imageset` SVGs on iOS (day and
night), and `tools/hearth_app_icon.svg` itself. An SVG → Android-vector → asset-catalog generator
was considered and rejected — it would be a larger program than the two path strings it would
deduplicate.

**Nothing enforces that the copies agree.** A guard comparing them all was written and then removed
as overkill: 1295 lines to protect 93 lines of artwork that changes almost never, and most of what
it checked the iOS XCTests already cover on the macOS CI runners — the colour set resolving, the
tile's day and night colours, the launch-screen plist, the icon's corner. Change the glyph or a
palette colour and it is on you to change every copy; the comments in each file name the others.

Two gaps the XCTests genuinely cannot see, worth knowing when editing artwork by hand. An app icon
PNG carrying an alpha channel is rejected by Apple outright, even a fully opaque one — rasterising
through a bitmap context hides that, so only the file's own PNG header tells you; `make_app_icon.sh`
checks it. And dropping `preserves-vector-representation` from `HearthLaunchTile.imageset`'s
`Contents.json` makes Xcode silently rasterise the SVG, which nothing detects at all.

Regenerating the app icons' PNGs needs `tools/make_app_icon.sh`, which rasterises
`tools/hearth_app_icon.svg` twice with `rsvg-convert`: `AppIcon` on Hearth's primary for the household's
app, `AppIcon-Dev` on its tertiary for the dev app. It refuses to leave behind a PNG carrying an alpha
channel — Apple rejects an app icon that has one outright, even a fully opaque one. That script
needs librsvg (`brew install librsvg`), but this is a **developer-machine dependency only**:
both PNGs are committed, CI never regenerates them, and nobody cloning the repo needs librsvg
installed to build or test anything.

**Re-checking the launch screen or the icon on a simulator:** run
`xcrun simctl uninstall booted com.homelab.household.dev` (the Debug app) before reinstalling. iOS caches the
launch-screen snapshot and the home-screen icon per install, so without the uninstall you're
looking at the previous artwork and will chase a phantom.

