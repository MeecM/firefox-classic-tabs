# Firefox Nova → classic tab strip

A `userChrome.css` that restores the pre-Nova tab strip and tones down the
rounding elsewhere, for Firefox 161/162 and later.

## What's happening

- Firefox 157 (September 2026) shipped **Nova** as the default desktop UI.
  The only off switch was the hidden `browser.nova.enabled` preference.
- Mozilla announced in November 2026 that the preference is being removed in
  December 2026, so anyone who set it to `false` will get Nova anyway:
  - [Mozilla Connect — "Firefox's new design: Your feedback and what's changing in December"](https://connect.mozilla.org/t5/discussions/firefox-s-new-design-your-feedback-and-what-s-changing-in/m-p/147462)
  - [Bug 2071454 — remove the Nova pref checks and pre-Nova assets](https://bugzilla.mozilla.org/show_bug.cgi?id=2071454)
- Firefox 162 is scheduled for 8 December 2026 and is the release where the
  old code path goes away.
- Mozilla's official alternatives are the flat **Classic Themes** added in 161
  (including a grey Proton-like one) and compact mode. Themes can only change
  colours, not geometry, so they cannot undo the pill-shaped tabs.
- Firefox ESR 115/140-era UI stays classic for a while longer, but that means
  running an older branch.
- Mozilla staff and community moderators point people at `userChrome.css` for
  changing the shape:
  <https://connect.mozilla.org/t5/discussions/firefox-s-new-design-your-feedback-and-what-s-changing-in/m-p/148537>

This is an unsupported customization: a future Firefox update can rename the
internal CSS variables and break it. Keep the file backed up.

## What the stylesheet changes

| Area | Nova | This file |
| --- | --- | --- |
| Tab height | 32px | 36px |
| Space above/below tabs | 6px | 4px |
| Tab corner radius | 24px (pill) | 4px (tunable: 0–8px) |
| Active tab | violet→orange gradient frame | flat fill + soft shadow |
| Toolbar | violet→orange gradient | none |
| Hover tint | 17% | 11% |
| URL bar / buttons | 24px pill | 8px |
| Menu items | 16px | 4px |

The active-tab background is only reset when no third-party theme is active,
so an installed theme keeps control of its own colours.

## Install

1. Open `about:config` and set
   `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. Open `about:support` → **Profile Folder** → **Open Folder**.
3. Create a folder called `chrome` in the profile folder.
4. Copy `userChrome.css` into it.
5. Restart Firefox completely (quit and reopen; `about:profiles` → Restart also
   works).

If you do not already have one, create a `user.js` in the profile folder with:

```js
user_pref("toolkit.legacyUserProfileCustomizations.stylesheets", true);
```

## Tuning

Edit the variables at the top of `userChrome.css`:

- `--uc-tab-radius` — `0` square, `4` default, `8` matches Firefox 156 exactly.
- `--uc-tab-height` — `36px` is the pre-Nova default; `32px` matches Nova's height.
- `--uc-tab-margin-block` — space above/below tabs.
- `--uc-corner-radius` — toolbar buttons and URL bar.

There is also a commented-out block at the bottom that swaps Nova's violet
accent for the old Photon blue.

## Undo

Delete `chrome\userChrome.css` (or rename it to `userChrome.css.disabled`) and
restart. To also stop loading the stylesheet, set
`toolkit.legacyUserProfileCustomizations.stylesheets` back to `false` and remove
the `user.js` file if it only contains that pref.
