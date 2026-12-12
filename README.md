# Falcon Breadcrumbs

Breadcrumbs adds a clickable folder path below the grid and the viewer in Falcon. Select a parent folder to open it. If the viewer is open, Falcon closes it and shows the selected folder.

![The Symbols grid with a path from Projects through Northwind and Brand assets to Symbols](docs/screenshots/grid.png)

## Installation

Use a Falcon build that includes [native footer support](https://github.com/claudetoprod/falcon/commit/58ec1417618d8d1532a8b840e2a69e76cc02a903). Earlier builds require an HTML file and cannot load this plugin.

1. [Download the plugin](https://github.com/claudetoprod/falcon-breadcrumbs/archive/refs/heads/main.zip) and extract the ZIP file.
2. Keep the extracted project in a permanent location.
3. In Falcon, select **Plugins → Import Local Project…**.
4. Choose the `breadcrumbs` folder that contains `manifest.json`.
5. Select **Plugins → Breadcrumbs** to show the bar.

Select **Breadcrumbs** again to hide the bar. Falcon saves your choice. With one footer plugin, use **Option+Command+P** on macOS or **Ctrl+Alt+P** on Windows and Linux. A shortcut that you already assigned takes priority.

To remove the plugin, select **Plugins → Remove Local Project** and choose **Breadcrumbs**. If you move the project, import it again from the new location.

## Viewer Navigation

The viewer adds the item name to the path. In this example, select **Northwind** to return to that folder. Move the pointer over a segment to see the full path. Scroll horizontally to reach other segments on a long path.

![The Orbit image in the viewer with the folder path and item name below it](docs/screenshots/viewer.png)

## Development

The file [breadcrumbs/manifest.json](breadcrumbs/manifest.json) defines the segments, separator, bar height, and maximum label width. Falcon supplies the folder names, item name, navigation, icons, and theme. The plugin needs no script or separate window.

## Credit and License

Breadcrumbs adapts the path bar design from [Eyestetix’s proposal](https://github.com/Eyestetix/falcon/tree/273a4194b13677cc6bf628aab7d1868f49fbccca) in Falcon PR #19.

You may use the project under the [MIT license](LICENSE-MIT) or the [Apache License 2.0](LICENSE-APACHE).
