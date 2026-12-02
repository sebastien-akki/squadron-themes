# Squadron themes

Themes for Squadron: six dark ones inspired by PhpStorm and by popular JetBrains themes, a Christmas one, a Matrix one and a white one, Paphoua. Each theme is its own extension, in its own folder:

| Extension | Inspired by |
| --- | --- |
| `theme-darcula` | Darcula, PhpStorm's classic dark theme |
| `theme-new-ui-dark` | The dark theme of PhpStorm's new UI |
| `theme-high-contrast` | PhpStorm's High Contrast theme |
| `theme-dracula` | Dracula |
| `theme-one-dark` | One Dark |
| `theme-nord` | Nord |
| `theme-noel` | Christmas, with snow falling over Squadron and a little Santa now and then |
| `theme-matrix` | The Matrix films, with green code raining over Squadron's header |
| `theme-paphoua` | White and dark chocolate, with chocolates rolling through Squadron's header |

## Use

Install the theme you want from Settings › Extensions › Discover, or add its folder (Add an extension › A folder on this computer), then pick it in Settings › Theme. Pick Default there to go back to Squadron's copper theme.

Several themes can stay installed and on: since Squadron 0.68.0, Settings › Theme picks the one that applies. Before 0.68.0, Squadron merged the colors of every active extension, so turn on one theme at a time.

Each theme keeps Squadron's color roles: the accent marks what waits for you (permissions, questions, badges), green is a working agent, red an error. The terminal, the code editor and a few fixed colors listed in Squadron's `DESIGN.md` keep Squadron's own colors, since an extension cannot reach them. Squadron is built dark, so in Paphoua, the one white theme, a few texts that Squadron colors itself stay light and read poorly on white: secondary and icon buttons, the window buttons, the code editor and code blocks in the message field and in your messages.

## What it asks Squadron for

Nothing: no WebAssembly, no program, no network. Each extension is an `extension.json` with `contributes.theme` and a logo. `theme-noel`, `theme-matrix` and `theme-paphoua` also have:

- an `overlay.html` page that Squadron lays over its window while the theme is picked (`contributes.overlay`, Squadron 0.69.0 and later). It gets no clicks and Squadron removes it when the system asks for less motion;
- an option on their extension page (Settings › Extensions) to choose where the snow or the code falls: the whole window, the header only, or nowhere. The snow covers the window by default, the code only the header. Paphoua has no option: its chocolates always roll behind the header's tabs and buttons (`layer: behind`, Squadron 0.70.0 and later).

## Change a theme

The palettes live in `build.mjs`: about twenty colors per theme, from which it derives Squadron's 68 color variables, toward white for a dark theme and toward black for one marked `light: true`. It checks the contrast of text, the main button, waiting cards and errors, and writes nothing when one is too low.

```sh
node build.mjs
```

All themes share `VERSION` in `build.mjs`, unless a theme sets its own `version` (and `squadron`, the Squadron versions it needs). Bump it, add a section to the `CHANGELOG.md` and `CHANGELOG.fr.md` of each theme, and publish each one with the tag `<id>/v<version>`.
