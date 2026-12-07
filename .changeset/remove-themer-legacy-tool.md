---
'@sanity/themer-legacy': minor
---

**Breaking:** remove the `@sanity/themer-legacy/tool` export and its `themerTool` Studio plugin, leaving just the theme generator. `@sanity/ui` is now its only dependency, a regular one at `^4.2.7`, and the package has no peer dependencies anymore: `react`, `sanity` and `styled-components` are no longer peers, and `@sanity/icons` is no longer a dependency.

To migrate, remove `themerTool()` from your Studio's `plugins`. To keep editing your hues, use [themer.sanity.build](https://themer.sanity.build) and pass the URL it gives you to `buildThemeFromUrl`, or switch to `themerTool` from [`@sanity/themer/tool`](https://www.npmjs.com/package/@sanity/themer), which edits the current `buildTheme` themes.
