# Mac Native

A dark Herdr window that reads like a native macOS app, in three layouts
that share one set of mods: **Mac Native** (neutral greys), **Mac Native
Dark** (deeper, slightly blue greys) and **Mac Native Glass** (black glass
over the blurred desktop). All have no system title bar,
a sidebar that sits straight on the window background (in Glass, a
black-glass card), tabs as a
segmented control of capsules, every terminal on its own rounded card, a slim
status capsule along the bottom, SF Mono in the terminals and the system UI
font everywhere else. All use the system blue `#0a84ff` as the only
accent: the selected space, tab and agent turn blue, and
so does the spinner of a working agent.

![Mac Native](preview.png)

## What you see

Left to right, on the `canvas` window background with 8px padding and 8px
between the two columns. The two layouts differ only in three surfaces:

| | Mac Native | Mac Native Dark |
|---|---|---|
| `canvas` (window behind the cards) | `#232728` | `#15171a` |
| `chrome` (status capsule) | `#1f1f21` | `#131518` |
| `background` (terminal cards) | `#1f2020` | `#17191d` |

**Mac Native Glass** is Mac Native Dark with `window_blur: true` and these
changes (the frosted look is the system's blur behind translucent fills):

| | Mac Native Glass |
|---|---|
| `canvas` (gaps between cards) | `#00000066`, black 40% |
| theme `background` | `#17191d00`, fully transparent; `terminal_opacity: 0` |
| `chrome` and the `sidebar` / `status` node fills | `#00000059` |
| terminal card fill (`pane.background`) | `#00000073` |
| side panel node (`panel`) | fill `#00000073`, radius 14, border `#ffffff24` |
| sidebar / status border | `#ffffff2e`; no sidebar shadow |
| terminal card border / focus | `#ffffff24` / `#ffffff40` |

Measured on the window frame, the sidebar and status bar come out about 75%
opaque and the terminal cards and side panel about 85%. With glass on, the
tab bar mod draws the track and the round buttons on `#00000059` with a
`#ffffff2e` hairline, darker `#0000008c` on hover; the active tab is
`#ffffff1f` (no shadow) with a `#ffffff38` border; an open panel's button is
`#2b2c30b3` (`#36373bbf` on hover).


- **Sidebar**, 268px wide (min 44, max 480, not drag-resizable), no fill,
  border or shadow of its own: it sits on `canvas`. Glass keeps a card:
  fill `#00000059`, radius 18, `#ffffff2e` border.
  Top to bottom:
  - **Brand row**, 38px: Herdr mark and name, a search button (opens the
    picker) and a sidebar toggle, 28px each with a round hover. The macOS
    window buttons sit over its left edge at (20, 20), as in Finder: the
    same margin from the left and the top. Dragging it moves the window.
  - **Spaces**, half of the remaining height (min 90): heading "Spaces"
    12px semibold in `muted` (`#ffffff8c`), list 13.5px. Spaces grouped by
    machine, each with a coloured letter badge and its tabs as a tree. The
    active space's name and the selected tab's icon and title are `#0a84ff`.
    A tab row with several panes shows the same icon stack as the tab bar,
    smaller: 18px chips, 10px apart, 10px glyphs, the focused pane's first
    and on top, ringed in the row's fill (the sidebar's, i.e. `canvas`,
    lightened 7% on the selected row) and filled with it lightened 9% (16%
    when selected); the glyphs take the row's text color.
  - Between them a 1px `border` hairline inset 16px on each side, drawn
    by the agents mod (block props `{divider: true}`).
  - **Agents**, the other half (min 90): heading "Agents" 12px semibold in
    `muted`, a sort button, the agents grouped into Working / Idle sections,
    13.5px. The focused agent's name is `#0a84ff`.
  - **Footer**, 69px: Settings and Add machine.
  - The lists have no visible scrollbar: a 6px rounded `#ffffff59` thumb
    appears at the right while scrolling and fades out (0.9s, then 0.35s).
    Rows fade out over 16px at the bottom edge while more is below, and at
    the top edge once scrolled (not in Glass: over a translucent fill the
    fade would only darken the glass).
  - No section has a fill of its own: the window background shows through.
- **Work column**, the rest, 6px between its rows:
  - **Tab bar**, 36px, transparent (dragging it moves the window). On the
    left a segmented control: a 34px capsule (radius 17, fill `#ffffff0a`,
    1px `#ffffff0d` border, 2px inside padding) holding one capsule per tab,
    radius 15, 13px text, 14px side padding, program icon and title (max
    200px, truncated). A tab split into several panes shows a stack of
    round 20px chips instead of the one icon, one per pane, each next chip
    11px to the right (9px overlap): the focused pane's chip first and on
    top, then the other panes oldest first, each tucked under the chip to
    its left; moving the focus brings that pane's chip to the front; a
    plain shell shows the `>_` terminal glyph; more than three panes show
    three chips and a "+N" chip. Chips are filled `#3a3b40` (active tab)
    or `canvas` lightened 10% (inactive), each with a 1.5px ring in the
    tab's own fill (`#2f3034`, or `canvas` lightened 4%), so it looks cut
    out of the chip under it. The active tab is `#2f3034` with a 1px `#ffffff24`
    border, a small shadow, semibold white text and a close ×; inactive tabs
    are `muted` text with no fill, `#ffffff0d` on hover. On the right, round
    32px buttons with a 1px `border` outline: `+` (new tab menu), then
    capsules "Files" and "Changes" (32px tall, radius 16, 13px) that open
    the side panel; the open one is filled `selected` with blue text.
  - **Terminals**, the rest: each pane is a card, fill `background`, radius
    14, 1px `#ffffff14` border (`#ffffff2e` while it has the keyboard), 6px
    between panes, a single pane framed too. Each card has the shipped 30px
    pane header on top (program, title, folder). Text SF Mono 13, padding
    14×12.
  - **Side panel** on the right of the terminals, 368px (280–900), hidden
    until Files or Changes is clicked; a stack of the shipped `files` and
    `changes` panels.
  - **Status capsule**, 30px, fill `chrome`, radius 12, 1px `#ffffff17`
    border, 11.8px `muted` text: machine ("This computer" or its name), git
    branch, agent count with "· N need you" in the blocked colour, and the
    ⌘⇧P hint on the right (click opens the palette).

Colors (the layout's `colors`, on top of the `graphite` theme), besides the
three in the table: `surface #262626`,
`popover #2c2c2e`, `raised #3a3a3c`, `hover #ffffff0a`, `selected #ffffff12`,
`border #ffffff14`, `input #ffffff24`, `muted #ffffff8c`, `dim #ffffff47`,
`accent`/`solid`/`working #0a84ff` with white foregrounds, text selection
`#3e638c`. Terminal ANSI colors follow macOS system colors:
`#1a1a1a #cc372e #26a439 #cdac08 #0869cb #9647bf #479ec2 #98989d` and bright
`#464646 #ff453a #32d74b #ffd60a #0a84ff #bf5af2 #76d6ff #ffffff`.

## How it behaves

- **Working**: a blue (`#0a84ff`) spinner, one turn per 900ms, next to the
  tab, in the space tree and in the agents list.
- **Blocked**: in the agents list a "Needs you" chip (blocked colour at 15%
  alpha behind blocked-coloured text, "!" when the sidebar is compact), a
  7px blocked dot in the space tree and a 6px dot on the tab; the status
  capsule adds "· N need(s) you".
- **Done**: a 7px dot in the done colour in the space tree, a 6px dot on
  the tab; the agents list files it under Idle.
- **Idle**: a hollow 7px ring (1.5px stroke, `dim`); idle agent names are
  `muted` unless focused.
- Clicks: a tab row selects it; a click on another space's row shows that
  space and opens its tabs if folded, a click on the shown space's row folds
  or opens its tabs (as its chevron does); dragging a space row reorders; a tab capsule selects the tab, its
  × closes it (`tab.close`); `+` opens the shipped `new-menu` popup; Files /
  Changes toggle the side panel (`layout.select` on `panel-body`, then
  `layout.show` / `layout.hide` on `panel`), and which one is open is kept
  per space. The search button runs `mod.open {name: "picker"}`; the
  sidebar button folds the sidebar to a rail.
- Hovers: inactive tabs get `#ffffff0d`, round buttons go from `hover` to
  `selected` fill with `foreground` text, the close × brightens.
- The mouse wheel over the tab bar scrolls the tabs; it does not switch tabs.
- `ctrl-shift-l` switches layouts; nothing else is rebound.

## Built from

- `layouts/mac-native.json`, `layouts/mac-native-dark.json` and
  `layouts/mac-native-glass.json`, the same tree; dark and grey differ only
  in `canvas`, `chrome`, `background` and `preview`; glass as in the table
  above (`preview`: `layouts/mac-native-glass.png`). Root `row` with `titlebar: "none"`,
  `traffic_lights: [20, 20]`, `theme: "graphite"`, `padding: 8`, `gap: 8`,
  `background: "canvas"`, `divider` width 0, `font: "SF Mono"`,
  `font_size: 13`, `toast: "mac-native-toast"`, `ui_font: ".SystemUIFont"`, `terminal_padding: [14, 12]`,
  `terminal_opacity: 0` (the terminal paints no square fill of its own, so
  the card's rounded `pane.background` shows at its bottom corners),
  the colors above (ANSI as `ansi0`…`ansi15`).
  - `sidebar` column (look above): `brand` block (`mac-native-chrome`,
    38px, `window_drag`), `sidebar-lists` column (`spaces` →
    `mac-native-spaces`, `agents` → `mac-native-agents`, weight 1 each, min
    90), `sidebar-footer` block (`mac-native-chrome`, props
    `{footer: true}`, 69px).
  - `work` column, `gap: 6`, not resizable: `tabs` block
    (`mac-native-tabs`, 36px, `window_drag`), `work-body` row (`gap: 6`):
    `main` block `{tab: "active", pane: {...}}` with the card look above and
    `header: {content: {mod: "mac-native-pane"}, reveal: "always", height: 30,
    position: "top"}`, `lone: true`; `panel` column (hidden) holding the
    stack `panel-body` with blocks `files` (mod `files`) and `changes` (mod
    `changes`); then the `status` block (`mac-native-status`, 30px, chrome
    fill, radius 12, border).
- Mods, each a clone of a shipped one with only look changes:
  - `mac-native-chrome` ← `workspace-chrome`: no `bg(chrome)` and no top
    border on the header and footer (the card draws them), footer text
    13.5px, its own icon paths.
  - `mac-native-spaces` ← `spaces-tabs`: no own background, heading 12px
    semibold `muted`, list 13.5px, active names and icons in `accent`, the
    overlay scrollbar (`overlay-scroll.js`) instead of the always-on one,
    the tree's last bend overlapped by 1px, and the pane icon stack on tab
    rows (`paneIcons`, `iconStack`, `lighten`, same rules as the tab bar).
  - `mac-native-agents` ← `agents`: same changes; focused agent in
    `accent`; its sort popup opens itself (`openOverlay({mod:
    "mac-native-agents", ...})`).
  - `mac-native-tabs` ← `tabs`: the segmented control, round buttons,
    panel capsules and pane icon stack above (`iconStack`: chips absolutely
    placed in a `relative` box of width `20 + (n - 1) * 11`, sorted
    focused first, then by terminal id age (`parseInt(id.slice(1), 36)`),
    and painted in reverse so the first chip lies on top; `lighten(hex, alpha)` mixes white
    into `theme().canvas` for the inactive colors), no wheel-to-switch, no own background or bottom
    border, no left padding beyond the traffic lights.
  - `mac-native-status` ← `workspace-status`: no own background or top
    border.
  - `mac-native-toast` ← `toast`: notifications like macOS: a 34px
    rounded icon tile on the left (the agent's icon; Herdr's own agent
    toasts carry no `icon`, so it is looked up in `panes()` by
    `action.args.terminal`; otherwise a level dot with ✓, ! or i), the
    title semibold 13px, the body one line in `#ebebf5a6`, "now" at the
    top right that turns into a round × on hover (closes without running
    the action). Click runs the action and closes, as shipped. Herdr draws
    the frame (radius, `border`, `popover` fill); the mod fills it.
  - `overlay-scroll.js` (in spaces and agents): `overlayScroll(handle, cx)`
    returns `{wheel, thumb, fades(color)}`; a `cx.timer.every(50)` repaints
    only while the thumb is visible or fading. `fades` paints the edge fades
    over the list as 1px bands of rising alpha (smoothstep), since element
    fills take no gradient; the bands are pressed to the list's edge so zoom
    rounding leaves any gap on the clear side. Its color is the sidebar
    node's fill, else `canvas` (`sidebarFill(t)` in both mods).
  - `mac-native-pane` ← `pane`: the pane header without a fill of its
    own, so the card's rounded fill shows through (the shipped header's
    square fill pokes out of the card's top corners).
- Shipped mods used as they are: `files`, `changes`, `new-menu`,
  `picker`, and icons from `mods/workspace-chrome/` and `mods/pane/`.
- `herdr` calls: `spaces`, `panes`, `agents`, `theme`, `settings`,
  `window`, `layout`, `shared("workspace.panels")`, `openOverlay`, `run`
  (`tab.close`, `layout.show`, `layout.hide`, `layout.select`, `mod.open`,
  `space.new`, `app.palette`, `window.*`). Programs: `mac-native-spaces`
  keeps the shipped `spaces-tabs` code that runs `git rev-parse`,
  `git symbolic-ref` and `git rev-list` in each space's folder (`exec`),
  `hc machine ls` and `watchFolder` on the repository. No network calls.

## Watch out

- The look lives on the layout, so the theme picker overrides it: picking
  another theme in Settings replaces `graphite`. The `colors` stay hex and
  dark-only; there is no light variant.
- SF Mono is not installed system-wide on macOS by default. Without it the
  terminals fall back to JetBrains Mono. To get it, install SF Mono from
  Apple; its fonts may not be redistributed, so they are not in this folder.
- The mods draw no backgrounds of their own: they rely on the layout node's
  `background` + `radius`. Leaving the shipped `bg(t.chrome)` /
  `border_t` in place gives square inner strips over the rounded card.
- Several tab bar colors are literal hex (`#2f3034`, `#ffffff24`,
  `#ffffff0a`, `#ffffff0d`), not theme names, so they don't follow a theme
  change.
- The icon stack: `panes()` returns new objects on every call, so compare
  panes by `pane` id, not by identity, or the lead pane is counted twice.
  Shells have no `program.icon`; without a fallback they drop out of the
  stack. A negative margin (`ml(-7)`) in a flex row does not reserve the
  stack's width and the title runs over the chips: use absolute chips in a
  box of explicit width.
- Glass: Herdr only lets a node show through when what is under it is
  transparent enough. With `canvas` at 30% or more, the sidebar and
  terminal cards over it render fully opaque: the canvas stacks under them.
  Raise `canvas` and lower the panels' own alpha together. Keep the theme
  `background` fully transparent (a partly transparent one keeps the window
  opaque) and give the cards their color on the pane frame instead, with
  `terminal_opacity: 0`. Mods that paint `t.background` (Files, Changes)
  then turn clear: give the `panel` node its own fill. Node shadows fill
  under the node and make it nearly opaque: no shadows on glass nodes.
  `herdr-app shot` keeps the alpha channel but not the desktop, so judge
  the glass on screen.
- On glass the tab bar sits on the blurred desktop: its muted text needs
  the dark backing (`layout().window_blur` switches it on); a translucent
  white fill alone turns light over a light wallpaper.
- Clone mods keep icon paths of the mod they came from; after renaming a
  clone, every `mods/<name>/...` path and self-opening overlay name must
  follow, or icons go blank.
- The toast frame's radius is Herdr's and a mod can't change it;
  `frame: "none"` in `mod.json` is ignored for toasts. Don't draw a second
  rounded card inside it.
- The tab bar shows a panel capsule only for ids that exist in the layout
  and are in `shared("workspace.panels")` (default `["files", "changes"]`).
- Built and tested on macOS with Herdr 0.1.18. On Linux and Windows the
  tab bar draws its own window buttons; `traffic_lights` does nothing there.

## Done when

- `herdr-app check mods/<each mac-native-* mod>` passes, and no
  `layouts/*.error` appears after `layout.switch {"name": "mac-native"}`
  and `layout.switch {"name": "mac-native-dark"}`.
- `ctrl-shift-l` between Mac Native and Mac Native Dark changes only the
  three surface colors; every size, radius and control stays put.
- In Mac Native Glass the desktop shows, blurred, in the gaps and through
  the sidebar, status bar, terminal cards and the open side panel; the tab
  track and buttons are dark glass with a light hairline, and their muted
  text stays readable over a light wallpaper; hovering a round button makes
  it darker, not lighter.
- The window has no system title bar; the macOS window buttons sit inside
  the sidebar's top-left corner, not over the tabs.
- The sidebar has no card (Glass: a black-glass card): its lists sit on
  the window background, split by an inset hairline; the status bar is a rounded capsule under the
  terminals.
- The active tab is a raised grey capsule inside a darker segmented track;
  the `+`, Files and Changes buttons are round outlined capsules at the
  right end of the tab bar.
- Starting an agent shows a blue spinner on its tab, in the space tree and
  in the agents list; clicking Files opens the side panel and turns that
  capsule's text blue; clicking it again closes it.
- Scrolling a long spaces or agents list shows a thin thumb that fades out
  about a second after scrolling stops.
- A single terminal is still drawn as a rounded card with its header.
- Clicking the shown space's name hides its tabs and clicking it again
  brings them back; clicking a folded other space switches to it with its
  tabs open.
- Splitting a Claude Code tab with a shell turns its tab icon into two
  chips, the focused pane's chip on the left and on top; moving the focus
  to the other pane swaps them; the tab's row in the
  spaces tree shows the same two chips in the same order; a third split adds a third chip, a fourth
  shows "+1"; closing back to one pane restores the single icon.
