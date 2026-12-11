# Workspace numbers for the Omarchy bar

A restyled workspace switcher for the [Omarchy](https://omarchy.org) shell bar.

![Workspace numbers](screenshots/bar.png)

- Every workspace shows its number. The active one is at full contrast, with a thin underline in your theme's cyan, softened toward the bar text.
- Workspaces with windows are dimmed less than empty ones.
- Clicking the active workspace cycles its layout, as Super + L does. The layout icon the stock widget shows in its place is not shown.

## Install

```bash
omarchy plugin add https://github.com/KRQQN/omarchy-minimal-workspaces.git
```

Then swap it in for the stock widget, in the same place on the bar (`shell.json` reloads on save):

```bash
f=~/.config/omarchy/shell.json
jq '.bar.layout |= with_entries(.value |= map(if .id == "omarchy.workspaces" then {id: "krqqn.minimal-workspaces"} else . end))' "$f" > "$f.tmp" && mv "$f.tmp" "$f"
```

## Remove

Put the stock widget back first, then remove the plugin:

```bash
f=~/.config/omarchy/shell.json
jq '.bar.layout |= with_entries(.value |= map(if .id == "krqqn.minimal-workspaces" then {id: "omarchy.workspaces"} else . end))' "$f" > "$f.tmp" && mv "$f.tmp" "$f"
omarchy plugin remove krqqn.minimal-workspaces
```

## Credits

Based on `omarchy.workspaces` from [Omarchy](https://github.com/omacom/omarchy). Workspace numbering, monitor blocks, scrolling and focus handling are Omarchy's code; this plugin changes how the numbers are drawn.

## License

MIT, see [LICENSE](LICENSE).
