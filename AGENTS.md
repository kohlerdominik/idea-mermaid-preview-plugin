# Agent Instructions: Mermaid Preview Plugin

## Project Overview

IntelliJ Platform plugin that renders live Mermaid diagram previews in a split-view editor. The plugin provides a TextEditorWithPreview layout: text editor on the left pane, live JCEF-powered preview on the right. Built in Kotlin with Gradle (IntelliJ Platform Gradle Plugin 2.x), version catalog at `gradle/libs.versions.toml`, JVM toolchain 21. Bundles mermaid.min.js as a resource with CDN fallback (`https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.min.js`). JCEF (Chromium Embedded Framework) is platform-dependent; plugin gracefully falls back to text-only editor if unavailable.

## Repository Layout

- `build.gradle.kts` — IntelliJ Platform Gradle Plugin 2.x configuration; declares test framework, signing, publishing
- `gradle.properties` — plugin metadata (name, version, sinceBuild, platformVersion, etc.)
- `gradle/libs.versions.toml` — dependency & plugin version catalog
- `src/main/kotlin/com/github/kohlerdominik/ideamermaidpreview/editor/`
  - `MermaidSplitEditorProvider.kt` — FileEditorProvider; accepts .mmd/.mermaid files, creates split editor
  - `MermaidPreviewEditor.kt` — FileEditor wrapper; holds JBCefBrowser lifecycle
  - `MermaidPreviewPanel.kt` — Disposable component; manages JBCefBrowser, document listener, theme detection
- `src/main/resources/META-INF/plugin.xml` — plugin manifest (id, extensions, dependencies)
- `src/main/resources/mermaid/index.html` — bundled Mermaid HTML (loads mermaid.min.js); defines window.renderMermaid()
- `.github/workflows/` — build.yml (test, verify, inspect, draft release), release.yml (publish on GitHub release), run-ui-tests.yml (manual dispatch)
- `qodana.yml`, `codecov.yml` — static analysis & coverage configuration
- `.github/dependabot.yml` — daily Gradle & Actions updates

## Build & Test

Use `./gradlew`:

- `build` — compile & package (triggers first-run IntelliJ Platform download; slow)
- `test` — run unit tests from src/test/kotlin
- `runIde` — launch IntelliJ sandbox IDE with plugin loaded (manual testing)
- `buildPlugin` — generate .zip distribution
- `verifyPlugin` — validate plugin structure & IntelliJ compatibility
- `koverXmlReport` — generate coverage report (build/reports/kover/report.xml)
- `check` — test + coverage report (Qodana and verifyPlugin run as separate CI jobs)
- `runIdeForUiTests` — launch IDE with robot-server for UI tests (port 8082)

First build is slow (downloads ~1 GB IntelliJ Platform). Use Gradle build cache (enabled in gradle.properties).

## Code Style

Kotlin official style. Follow IntelliJ Platform SDK conventions:
- Prefer Kotlin idioms (val, sealed classes, extension functions, lambdas)
- Use platform APIs from `com.intellij.*` packages
- Document public APIs with KDoc
- Incorporate guidance from `.github/copilot-instructions.md`: use JBCefBrowser correctly, implement FileEditorProvider, throttle updates, detect theme with EditorColorsManager

## Threading Rules (Critical)

**EDT (Event Dispatch Thread) hazards:**
- Never block EDT with I/O, network, or long computation
- Never call Document.getText() or modify PSI outside a read action
- JCEF initialization must happen on EDT via invokeLater (see MermaidPreviewPanel.scheduleBrowserInit)

**Safe patterns:**
- Throttled updates: use Alarm with Alarm.ThreadToUse.POOLED_THREAD (see MermaidPreviewPanel.updateAlarm)
- Document changes: listen via DocumentListener, schedule updates on pooled thread
- DOM/PSI reads: wrap in ReadAction.compute()
- JavaScript execution: wrap in UIUtil.invokeLaterIfNeeded() to ensure EDT (see MermaidPreviewPanel.renderCurrentContent)
- Register all listeners with a parent Disposable to auto-unregister on cleanup

## Testing

Tests go in `src/test/kotlin/`. IntelliJ Platform test framework is configured via build.gradle.kts (TestFrameworkType.Platform). Run tests:

```bash
./gradlew test
```

CI jobs (build.yml):
- build: ./gradlew buildPlugin
- test: ./gradlew check (includes koverXmlReport)
- inspectCode: Qodana static analysis
- verify: ./gradlew verifyPlugin
- ui-tests: manual dispatch, runs on Linux/Windows/macOS

## Release & Versioning

**Plugin description extraction** — build fails if missing. In README.md, keep these comment markers:
```
<!-- Plugin description -->
...content...
<!-- Plugin description end -->
```

**Version & sinceBuild** — in gradle.properties:
- `pluginVersion` — SemVer (e.g., 0.0.1); supports pre-release (e.g., 1.0.0-alpha.1)
- `pluginSinceBuild` — minimum IntelliJ build number (262.8117+: JCEF is a separate plugin since build 262, and plugin.xml declares `com.intellij.modules.jcef` + `intellij.platform.ui.jcef` + `intellij.libraries.jcef` — do not lower sinceBuild below 262.8117 or remove those dependencies)

**Changelog** — CHANGELOG.md uses Keep a Changelog format. Maintain [Unreleased] section:
```markdown
## [Unreleased]
### Added
- Feature name
### Fixed
- Bug fix
```

**Release flow** — distributed as GitHub release assets only, NOT via JetBrains Marketplace:
1. Publish GitHub release (manually create or use draft from build.yml)
2. release.yml triggers on release publish: patchChangelog, buildPlugin, uploads the zip as a release asset, opens a changelog PR
3. The signing/publishing config in build.gradle.kts is unused template leftover — do not wire up Marketplace secrets

## Commit & PR Guidelines

- Write small, focused commits with imperative subject lines (match existing log: "Add feature", "Fix bug", "Update docs")
- For user-visible changes, update CHANGELOG.md [Unreleased] section
- Before pushing, run `./gradlew build` to catch issues early
- Dependabot handles dependency bumps; approve & merge when CI passes
