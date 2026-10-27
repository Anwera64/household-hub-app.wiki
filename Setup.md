
```bash
git config core.hooksPath .githooks   # once per clone: runs the checks below before every commit
```

The hook runs ktlint and the architecture guards with Gradle when anything but `.github/` and
Markdown is staged, and `node --test .github/tests/*.test.js` when workflows or `renovate.json`
change.

On the Windows PC, Gradle needs `JAVA_HOME=C:\Users\Anwera97\.gradle\jdks\eclipse_adoptium-21-amd64-windows.2`
(`/c/Users/Anwera97/.gradle/jdks/eclipse_adoptium-21-amd64-windows.2` in Git Bash), because Android
Studio's bundled JBR is broken.

Releases: merging a bump of `app.version` in `gradle.properties` releases it, tagged `v<version>`.
Patches for the latest minor go through a `release/x.y` branch (see "Releasing the apps").

