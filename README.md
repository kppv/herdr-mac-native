# Mac Native for Herdr

Two macOS-style layouts for the [Herdr](https://github.com/herdrdev/herdr-app)
app: **Mac Native** (neutral greys) and **Mac Native Dark** (deeper, slightly
blue greys). An inset sidebar card, tabs as a segmented control, every
terminal on its own rounded card, SF Mono in the terminals and the system
blue `#0a84ff` as the only accent. Tabs split into several panes show a stack
of pane icons, in the tab bar and in the spaces tree.

![Mac Native](preview.png)

| Mac Native | Mac Native Dark |
|---|---|
| ![Mac Native](layouts/mac-native.png) | ![Mac Native Dark](layouts/mac-native-dark.png) |

## Install

Ask the agent in your Herdr window to add this layout from
`https://github.com/kppv/herdr-mac-native`, or by hand:

1. Copy `layouts/mac-native.json` and `layouts/mac-native-dark.json` (and
   their `.png` previews) into `~/.config/herdr-app/layouts/`.
2. Copy each folder in `mods/` into `~/.config/herdr-app/mods/`.
3. Run `herdr-app check ~/.config/herdr-app/mods/<mod>` for each mod, then
   `herdr-app do layout.switch '{"name":"mac-native"}'`.

`ctrl-shift-l` switches between layouts. The spaces list, like Herdr's own,
runs `git` in each space's folder (branch, ahead/behind), runs
`hc machine ls` and watches each space's repository for changes. No mod
reaches the network.

Built and tested on macOS with Herdr 0.1.18. For the full look install
SF Mono; without it the terminals use JetBrains Mono.

`RECIPE.md` is the brief another agent can build the layouts from.

## License

Apache License 2.0, see [LICENSE](LICENSE). The mods are modified clones of
Herdr's own mods; Herdr's Lucide icons are under the ISC license. Details in
[NOTICE](NOTICE).
