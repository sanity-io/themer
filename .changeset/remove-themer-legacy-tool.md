---
'@sanity/themer-legacy': minor
---

**Breaking:** remove the `@sanity/themer-legacy/tool` export and its `themerTool` Studio plugin, leaving just the theme generator. `react` and `styled-components` are no longer peer dependencies, and `@sanity/ui` is its only dependency.

To migrate, remove `themerTool()` from your Studio's `plugins`. To keep editing your hues, use [themer.sanity.build](https://themer.sanity.build) and pass the URL it gives you to `buildThemeFromUrl`, or switch to `themerTool` from [`@sanity/themer/tool`](https://www.npmjs.com/package/@sanity/themer), which edits the current `buildTheme` themes.
