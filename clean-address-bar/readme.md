# Clean Address Bar

A minimal address bar for the top toolbar layout: it sits right after the
back/forward/reload buttons, stretches to the extensions, drops its background
while idle and hides the copy URL button.

## Options

- **Gap between reload button and address bar** (default `24px`)
- **Gap between address bar and extensions** (default `32px`)
- **Keep the address bar background while idle** (default off)
- **Show the copy URL button** (default off). The shortcut `Ctrl+Shift+C` still
  copies the URL when the button is hidden.

## Notes

- Layout rules only apply to the top toolbar layout. In the single toolbar
  layout (address bar in the sidebar) Zen keeps its default width.
- Clicking the address bar still opens Zen's normal floating suggestions panel.
- Tested on Zen 1.24.3b. Selectors may need updates after a major Zen UI change.
