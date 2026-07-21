<!-- Keep a Changelog guide -> https://keepachangelog.com -->

# Mermaid Preview Changelog

## [Unreleased]

## [0.0.2] - 2026-07-21

### Fixed

- Declare the JCEF plugin/module dependencies required since IDE build 262 — fixes `NoClassDefFoundError: com/intellij/ui/jcef/JBCefApp` when opening Mermaid files in 2026.2 IDEs
- Remove invalid `<url>`/`<icon>` elements from plugin.xml (flagged as "Unknown element" by the platform plugin parser)

### Changed

- Minimum supported IDE is now 2026.2 (build 262.8117); on 2025.2 – 2026.1 use plugin version 0.0.1, where JCEF is still part of the core platform

## [0.0.1] - 2026-07-21

### Added

- Mermaid file type registration for .mmd and .mermaid extensions
- Split-view editor with text editor on left and live preview on right
- Real-time preview using JBCefBrowser (Chromium Embedded Framework)
- Throttled document updates (300ms) for smooth editing experience
- Automatic IDE theme detection (Light/Dark mode integration)
- Interactive preview with pan and zoom controls
- Syntax error feedback with detailed error messages
- Support for all Mermaid diagram types
- Fallback to text-only editor when JCEF is not supported
- Basic Mermaid language support with syntax highlighter framework

### Fixed

- Fixed critical crash when opening Mermaid files (AsyncFileEditorProvider implementation)
- Plugin name changed from "idea-mermaid-preview" to "Mermaid Preview" to comply with JetBrains guidelines
- Moved preview HTML resource loading off the EDT to a background thread, fixing a blocking I/O violation during browser initialization
- Wrapped document access in read actions and fixed disposal-order issues (Alarm double-cancellation, unreliable disposed-state check)

### Removed

- Template demo files (MyBundle.kt, MyBundle.properties)
- Unused resource-bundle configuration

[Unreleased]: https://github.com/kohlerdominik/idea-mermaid-preview-plugin/compare/0.0.2...HEAD
[0.0.2]: https://github.com/kohlerdominik/idea-mermaid-preview-plugin/compare/0.0.1...0.0.2
[0.0.1]: https://github.com/kohlerdominik/idea-mermaid-preview-plugin/commits/0.0.1
