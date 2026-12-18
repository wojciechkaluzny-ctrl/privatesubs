# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.0.4] – 2026-12-18

### Fixed
- Subtitles disappeared too quickly, especially long translated sentences. A line now stays on screen at least as long
  as it takes to read it (based on its length), and short pauses before the next line are bridged, like film subtitles.
  Long silences still leave the screen empty.

## [1.0.3] – 2026-12-13

### Fixed
- The `>>` speaker-change marks from YouTube captions are no longer shown (also removed from already cached translations).
  In auto-generated captions a speaker change now starts a new subtitle line.

## [1.0.2] – 2026-12-13

### Added
- When YouTube shows its own machine translation into the target language (auto-translate), PrivateSubs fetches the
  original subtitles and translates them with the local model instead, which gives much better quality.
  Option: "When YouTube auto-translates subtitles, translate the original with the local model instead" (on by default).

### Changed
- Auto-generated subtitles that are already in the target language (for example YouTube's auto-translation when the
  option above is off, or if the original can't be fetched) are no longer left to YouTube's word-by-word display. PrivateSubs shows them as whole sentences, like normal movie
  subtitles, without using the model. Option: "Show auto-generated subtitles already in my language … as whole sentences" (on by default).

### Fixed
- Repeated fragments in rolling auto-caption windows are no longer duplicated.

## [1.0.1] – 2026-11-14

### Added
- Option "Hide sound descriptions such as [Music] or [Applause]" (on by default).

### Fixed
- Sound descriptions from auto-generated captions (`[Music]`, `[Applause]`, `♪` …) were translated and shown as
  e.g. `[muzyka]`. They are now removed before translation, and from cached or translated text on display.

## [1.0.0] – 2026-11-14

First public release.

### Added
- Language button in the YouTube player (next to CC) that toggles translation for the current video and shows the target language code.
- Translation of the whole subtitle track through a local Ollama server, starting from the current playback position.
- Rebuilding word-by-word auto-generated captions into sentences before translation.
- TranslateGemma prompt mode, plus a JSON mode with an exact line count for general chat models. A batch whose line count comes back wrong is split and retried automatically.
- About 40 target languages. The default follows the browser language, and subtitles already in the target language are left untouched.
- Local cache of translations per video, source language and target language. The on/off choice is remembered per video.
- Setup wizard: downloads and launches the Ollama installer, detects Ollama, downloads the model with progress, runs a test translation.
- Popup with status, target language, Ollama address, model, subtitle size, dual subtitles and auto-translate.
- Keyboard shortcut `Alt+Shift+P`.
- English and Polish user interface. It follows the browser language by default and can be changed in the popup.
- Unit and end-to-end tests (Playwright, mocked YouTube page and Ollama).

[Unreleased]: https://github.com/wojciechkaluzny-ctrl/privatesubs/compare/v1.0.4...HEAD
[1.0.4]: https://github.com/wojciechkaluzny-ctrl/privatesubs/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/wojciechkaluzny-ctrl/privatesubs/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/wojciechkaluzny-ctrl/privatesubs/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/wojciechkaluzny-ctrl/privatesubs/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/wojciechkaluzny-ctrl/privatesubs/releases/tag/v1.0.0
