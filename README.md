# zen_mods

Personal [Zen Browser](https://zen-browser.app) mods, in the same layout as the
Zen Mods registry (`chrome.css`, `preferences.json`, `readme.md`, `theme.json`, `image.png`).

| Mod | What it does |
| --- | --- |
| [Chevron Nav Buttons](chevron-nav-buttons) | Thin chevron back/forward icons and adjustable button spacing |
| [Clean Address Bar](clean-address-bar) | Full-width minimal address bar, no pill, no copy URL button |

Tested on Zen 1.24.3b.

## Before publishing

- Replace `YOUR_GITHUB_USERNAME` in each `theme.json`.
- Add a 600x400 PNG screenshot as `image.png` in each mod folder.

## Installing manually

1. Close Zen and set `zen.themes.disable-all` to `false` in `about:config`.
2. Copy a mod folder to `<profile>/chrome/zen-themes/<id>/` (the `id` from its `theme.json`)
   and add its entry to `<profile>/zen-themes.json`, following an existing entry.
3. Start Zen and configure it in Settings → Mods.

## Submitting to the Zen Mods registry

The registry's repository (`zen-browser/theme-store`) was archived on 2026-07-23 and no
longer accepts submissions. Its documented flow was an issue from the `create-theme`
template, which a bot turned into a pull request. Until Zen announces a replacement,
share these mods from this repository, and ask the Zen team (GitHub Discussions in
`zen-browser/desktop`, or their Discord) how mods are listed now.
Submission guidelines (last known): name unique and under 25 characters, description under
100 characters, 600x400 PNG screenshot, a README, open source.

## License

[CC BY-NC-SA 4.0](LICENSE), the license the Zen Mods registry requires.
