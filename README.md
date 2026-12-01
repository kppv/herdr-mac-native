# Mac Native for Herdr

Three macOS-style layouts for the [Herdr](https://github.com/herdrdev/herdr-app)
app, sharing one set of mods: **Mac Native** (neutral greys), **Mac Native
Dark** (deeper, slightly blue greys) and **Mac Native Glass** (translucent
panels over the blurred desktop). A sidebar without a card (a glass one in Glass), tabs as a segmented
control, every terminal on its own rounded card, SF Mono in the terminals and
the system blue `#0a84ff` as the only accent. Tabs split into several panes
show a stack of pane icons, in the tab bar and in the spaces tree.
Notifications look like macOS ones, with the agent's icon.

![Mac Native](preview.png)

| Mac Native Dark | Mac Native Glass |
|---|---|
| ![Mac Native Dark](layouts/mac-native-dark.png) | ![Mac Native Glass](layouts/mac-native-glass.png) |

## Glass

Pick **Mac Native Glass** for a frosted window: the desktop shows through,
blurred, behind the sidebar, the tabs, the terminals and the side panel
(the picture on the right above).

- The gaps between the cards are black at 40%; the sidebar, the status bar,
  the terminal cards and the side panel are black glass at about 75–85%.
- The tab track and the round buttons get a dark glass backing and a light
  hairline border, like macOS controls; the active tab and an open panel's
  button are a lighter glass.
- The blur is the system's: Herdr asks for it where the system can blur
  (macOS, Windows, some Wayland compositors). Tested on macOS.
- On very light wallpapers the terminal text has less contrast; switch to
  Mac Native Dark (`ctrl-shift-l`) for a solid window.

## Install

Ask the agent in your Herdr window to add this layout from
`https://github.com/kppv/herdr-mac-native`, or by hand:

1. Copy `layouts/mac-native.json`, `layouts/mac-native-dark.json` and
   `layouts/mac-native-glass.json` (and their `.png` previews) into
   `~/.config/herdr-app/layouts/`.
2. Copy each folder in `mods/` into `~/.config/herdr-app/mods/`.
3. Run `herdr-app check ~/.config/herdr-app/mods/<mod>` for each mod, then
   `herdr-app do layout.switch '{"name":"mac-native"}'` (or
   `mac-native-dark`, `mac-native-glass`).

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
