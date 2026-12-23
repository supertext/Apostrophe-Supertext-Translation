# Changelog

All notable changes to this project are documented here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Version reports and the ping answer name the plugin by its slug, `apostrophe-supertext-translation`: the GitHub repository name in lower case, the identifier Supertext uses for it everywhere (admin plane, platform-api, Plugin Health). It sent `Apostrophe-Supertext-Translation` before; Plugin Health maps the old name, so the installation keeps its history. Requests to the Supertext API keep their User-Agent.
- node-html-parser 9.0.22 (was 9.0.7). The demo image runs on Debian 13 "trixie" (`node:26-trixie-slim`, was bookworm).
- Supertext SDK 0.8.3 (was 0.7.0; the module keeps using API v1, nothing changes for editors). The demo stays on ApostropheCMS 4.34.1 (its *Localize…* wizard is what the end-to-end test and the screenshots drive; 4.35 redesigned it) on a refreshed `node:26-trixie-slim` image; Playwright 1.66.1 for the docs screenshots and the end-to-end test.

### Security

- Export and import no longer show the text of unexpected server errors to editors; they get a plain message (all four interface languages) and the details stay in the server log.

## [1.1.0] - 2026-11-26

### Added

- Indonesian, Romanian, Thai and Vietnamese (`id`, `ro`, `th`, `vi`) can be chosen as Supertext languages, all with formal and informal address (Supertext SDK 0.7.0).
- *Send configuration to Supertext* on the Supertext status screen (administrators): sends the installed npm modules and the language mapping to Supertext support in one report (Supertext Plugin Health 0.4.0). Nothing is sent while version reports are off.

### Changed

- Version reports go to `https://pluginhealth.supertext.com` (Supertext Plugin Health 0.4.0).
- The docs screenshots show real Supertext translations: CI takes them with the live API (secret `SUPERTEXT_API_KEY`); the stand-in API translates only without the key. Version reports still go to the stand-in.
- Language lists name Supertext's languages the way Supertext's own language list does, in the interface language: *German (Switzerland)*, *Deutsch (Schweiz)*, *allemand (Suisse)*, *tedesco (Svizzera)* instead of *Swiss High German*, *Schweizer Hochdeutsch*, *allemand suisse*, *alto tedesco svizzero* (likewise *French (Switzerland)*, *English (United States)* …).

### Security

- The development setup and the demo take the fixed versions of Apostrophe's dependencies within their ranges (`dompurify` 3.4.17, `multer` 2.5, `body-parser` 1.20.9, `qs` 6.16.2, `undici` 7.30.2, `markdown-it` 14.3.3, `fast-uri`, `vite`, `fast-xml-parser` 5.12): no high or critical advisories left. No change to the module itself.

### Changed

- English UI text: *Localize…* is written with an ellipsis, as Apostrophe's menu shows it; a missing API key is "not set" in all three messages that report it, with the environment variable named the same way round; "Supertext couldn't translate …" matches the other error messages. German, French and Italian are unaffected.
- README: the feature paragraph is split into one sentence per idea, and the version report now states what the UI already said, that no personal data is sent.
- Demo: dotenv 17 → 18.
- Demo: runs on Node.js 26, the current LTS (was Node 22), and Apostrophe 4.34.1; CI and the end-to-end tests use PostgreSQL 19 (was 16). The module still supports Node.js 22.12+ and Apostrophe 4.13+.

## [1.0.0] - 2026-11-09

First stable release. Every plugin release is now tested end to end against the live Supertext API (`.github/workflows/e2e.yml`).

### Added

- **Translation review** on/off per locale (admin bar → Supertext → Languages, a checkbox next to the Supertext language): translations into a locale with *Translation review* ticked go through Supertext's review service (Supertext Localization Review), where customers and Supertext linguists correct them on the website with a Chrome extension; corrections come back into Apostrophe with the next translation, and texts translated before keep their (reviewed) wording. Same API key, billing, languages and messages; other locales keep going directly to Supertext. Off by default for every locale (existing installations included). New option `reviewUrl` (defaults to Supertext's review service; `''` turns review off everywhere; `SUPERTEXT_REVIEW_URL` overrides it), and `review: true|false` in the `languages` option. All four interface languages.
- Requests to Supertext name the plugin's version in the User-Agent as `Apostrophe-Supertext-Translation/<version>` (was `supertext-apostrophe-translation/<version>`).
- Export for translation (XLIFF 1.2 or HTML) and import of translated files; Supertext SDK 0.5.0. *Export for translation* and *Import translation* in the More Options menu of pages and pieces: download a document's texts for one or more locales, have them translated in a translation tool, by a translator or in Supertext's web app, and import the file again as drafts (with a summary: imported, skipped because the source changed, untranslated, formatting changed, not in the file).

- Supertext as a translation provider for Apostrophe's own *Localize…* step: with *Translate text content* ticked, pages and pieces (single or batch, and their related documents) are translated by Supertext AI before Apostrophe saves them as drafts.
- An unknown language (e.g. `xx-YY`) is now reported as an unsupported language pair too, not as "resource not found" (Supertext answers it with HTTP 404).
- Translates string fields, rich text (one paragraph, heading, list item or table cell at a time, formatting and links kept), the fields of other widgets, arrays and objects at any depth. `translate: false` fields and HTML widgets are skipped.
- New localizations get a slug from the translated title; re-translating keeps the existing slug.
- Options `languages` (Supertext language and formal/informal address per locale), `translateSlugs`, `skipWidgets`, `environment`, `apiUrl`, `timeout`, `pollInterval`; API key from `SUPERTEXT_API_KEY` or `apiKey`.
- *Supertext* status screen for administrators (version, API key, API address, connection test, languages), with links to create a Supertext account and to generate the API key.
- Tasks `supertext-apostrophe-translation:check` and `supertext-apostrophe-translation:translate`.
- Interface in English, German, French and Italian.
- Docs: demo movie in the README (`docs/images/demo.gif`, recorded from the demo against the stand-in with `npm run docs:movie`; the MP4 version, not committed, is narrated with the Piper voice “alba”).
- Docs: install and configuration movie (`npm run docs:movie:install`): `npm install`, the module in `app.js`, the locales, `SUPERTEXT_API_KEY`, the `check` task, the Supertext screen with *Test connection* and the language mapping, and *Localize…* for editors; narrated MP4, not committed.
- Retries when Supertext's per-second rate limit is hit; the API key works with or without the `Supertext-Auth-Key ` prefix.
- Tested on Node.js 26 as well (CI runs the unit tests on Node 22, 24 and 26).
- Support: the Supertext support form is linked in the README, the user guide and GitHub's "New issue" page.

### Changed

- Tested with ApostropheCMS 4.34 (the demo runs 4.34).
- **Language mapping on the Supertext screen** (admin bar → Supertext → Languages): one combo box per locale with Supertext's languages (*Name (code)*, names in the admin's language) and, where Supertext offers it, the form of address; **Save languages** stores the choice in the database (checked against Supertext's list on the server) and applies it without a restart. The module option `languages` stays as an override for automated setups (those locales are read-only on the screen); existing `languages` options keep working unchanged.
- **Default target languages** (Supertext SDK 0.4.0): a locale nobody mapped uses the obvious default (`de` → `de-DE`, `en` → `en-US`, `fr` → `fr-FR`, `it` → `it-IT`, `pt` → `pt-PT`, `zh` → `zh-Hans`, `es-ES` → `es`, …) instead of being unsupported; the combo box preselects it. Locales without a default (`en-IE`, `de-LI`, `gsw`, …) show *— choose —* and stay unsupported until a language is chosen. The *unsupported language* message now points to Supertext → Languages.
- Version reports, the API key check result and the reachability ping now use [Supertext Plugin Health](https://github.com/Supertext/Commando-Center-Supertext-Translation/tree/main/plugin-health) 0.1.0 (bundled in `vendor/supertext-plugin-health`); Supertext SDK updated to 0.3.0. No change for sites: settings and stored state stay as they are.
- The connection to Supertext now uses the shared [Supertext SDK](https://github.com/Supertext/Supertext-API-SDK-and-Guide) (TypeScript SDK 0.3.0, shipped with the module in `vendor/supertext-sdk`, so nothing else needs installing; its API is in the `v1` folder). The file at Supertext is also deleted after errors, and `check` shows the SDK version.
- **Language codes are no longer guessed.** Each locale's Supertext language comes from the `languages` option (`code`, used as target and, without region, as source), else from the locale name if it is exactly a Supertext code (`es`, `nl`, `de-CH`), else the locale is unsupported and nothing is sent. There are no default regions any more: locales such as `de`, `fr`, `it`, `en` or `pt` need a `code` (e.g. `de: { code: 'de-CH' }`). The *Localize…* wizard says automatic translation isn't available for unsupported locales, and the editor gets *The locale … has no Supertext language* naming where to map it. `languages` also takes the short form `{ de: 'de-CH' }`.
- The form of address (`politeness`) is only sent for languages where Supertext offers it (not for English, for example); the status screen says when it is ignored.
- Error messages for editors are now in their interface language (English, German, French, Italian) for every Supertext error, including the new *unsupported language* and *unsupported form of address*.

### Added (Commando Center)

- **Send version information to Supertext** (option `versionReports`, on by default; `SUPERTEXT_VERSION_REPORTS=0` turns it off): the site URL and the versions of the module, ApostropheCMS and Node.js go to Supertext after an update and when the API key changes. No content, no API key, no personal data.
- **Automatic API key check** (free, nothing translated): when the key changes, on *Test connection* and when Supertext rejects a translation. The status screen shows the last result with its time, the account and API key links where they help, the ping address and whether version information is sent.
- Public ping address `GET /api/v1/supertext-apostrophe-translation/ping` (only while version reports are on), so Supertext can see whether the site is reachable.
- The status screen and `check` show per locale whether it has a Supertext language (and mark codes Supertext doesn't list); `check` also sends a version report.
