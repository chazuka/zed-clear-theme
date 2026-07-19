# Clear

A theme for [Zed](https://zed.dev) that I made for myself and figured I might as well share.

I've been using the "Clear Dark" profile in macOS Terminal for a long time and I wanted my editor to look the same, so I ported the palette over to Zed. Then I made a light variant to match, mostly for when I'm working outside or on a bright screen.

It comes in two variants:

- **Clear Dark** — the original one, dark blue-gray background, soft colors, nothing screams at you
- **Clear Light** — same palette adapted for light background

The whole idea is in the name. No neon, no super saturated colors, comments are muted and italic, and the syntax colors are picked so you can still tell things apart without the screen looking like a fruit salad.

## Screenshots

_(coming soon, or just try it, it takes 10 seconds)_

## Install

### Manual (easiest)

Copy the theme file into your Zed themes folder:

```sh
mkdir -p ~/.config/zed/themes
curl -o ~/.config/zed/themes/clear.json https://raw.githubusercontent.com/chazuka/zed-clear-theme/main/themes/clear.json
```

Then open Zed, hit `cmd-k cmd-t` (theme selector) and pick **Clear Dark** or **Clear Light**.

### As a dev extension

Clone this repo, then in Zed open the command palette and run `zed: install dev extension`, point it at the cloned folder.

## Colors

If you want the quick reference, main colors in the dark variant:

| what | color |
| --- | --- |
| background | `#191d27` |
| foreground | `#e0e0e0` |
| blue (functions) | `#67b5ed` |
| green (strings) | `#6caa71` |
| yellow (constants) | `#c4ac62` |
| purple (keywords) | `#bd7bcd` |
| cyan (types) | `#7ccbcd` |
| red (errors) | `#df6c5a` |

The light variant uses the same hues, just darkened so they hold up on a light background.

## Notes

- Terminal colors are included and match the editor, that was kind of the whole point
- Both variants set `system` friendly appearance, so if your Zed follows the OS theme it will switch between dark and light automatically if you set them as your dark/light pair
- If something looks off in a language I don't use, open an issue, happy to fix it

## License

[Unlicense](https://unlicense.org), public domain. It's a color scheme, take it, change it, sell it, I don't care.
