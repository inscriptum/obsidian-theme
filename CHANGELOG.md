# Changelog

## [Unreleased]

## [0.4.0] - 2026-12-03

- Refine text and list spacing, align task checkboxes, and use muted links that highlight on hover or keyboard focus.
- Match Inscriptum table fonts and property value sizes to the interface.

## [0.3.0] - 2026-11-30

- Buttons and accent labels ("Update", "Installed") in the dark palette are readable again: their text now follows the same light-accent rule Obsidian itself uses for custom accent colors.
- Buttons and form fields in both palettes gain a clearly visible outline, so they no longer blend into the background before you hover them.
- Misspelled words in the editor are marked with a soft, wavy dusty-red underline instead of the browser's default dotted mark. Android's WebView does not flag spelling at all, so nothing changes there.

## [0.2.0] - 2026-11-29

- Give Inscriptum task checkboxes a larger, transparent design with a high-contrast checkmark and keyboard focus indicator.
- Improve article readability and task-list rhythm while respecting the Obsidian accent color and text-size setting.
- Restore monochrome default accents, keep dark formatting menus readable, and match checkbox marks to the selected accent.
- Brighten dark-theme text and underline Markdown links on hover and focus.

## [0.1.0] - 2026-11-23
- A calm reading theme for Obsidian: neutral light and dark palettes, 18 px article text and a 700 px reading column.
- Inter for interface and headings ships embedded offline (Cyrillic and Latin variable subsets), so documents render the same without network access.
- Inscriptum `.note` and `.um` documents pick up the theme automatically, with no change to the plugin.
- Obsidian's own font and size settings keep priority over the theme defaults.
- Faint text in both palettes and dark highlights now meet WCAG AA contrast.
- Cover text keeps its own fixed sizes and no longer scales with your article font-size setting.
- Releases are harder to break: the version tag is verified in CI, automation is locked to fixed tool versions, and a failed check no longer leaves local changes behind.
