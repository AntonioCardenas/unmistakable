# Privacy Policy

Unmistakable is an instructions-only Claude plugin. It ships one skill and Markdown reference files. It does not include scripts, executables, hooks, MCP servers, accounts, analytics, or telemetry.

## Data the plugin collects

None. The plugin does not collect, store, sell, or transmit personal data.

## Data Claude may read

When you invoke the skill, Claude may read the UI files, screenshots, and URLs you point it at, under the permissions you have already granted in Claude. That reading is done by Claude, not by a server operated by this plugin.

## Data the plugin writes

The skill writes only the files a command names, inside your project: `PRODUCT.md`, `DESIGN.md`, `design/tokens.css`, `design/design-system.html`, `design/brand-book-a4.html`, and the UI files you ask Claude to edit.

## Network

The plugin fetches nothing on its own. If you give `/unmistakable system` a URL, Claude reads that page with its own web tools. Generated design-system pages may link a brand typeface from a font host such as Google Fonts. You can self-host those fonts instead.

The optional offline scanner in the main repository runs locally with the Python standard library and makes no network requests.

## Contact

Questions about this policy: [GitHub Issues](https://github.com/AntonioCardenas/unmistakable/issues).
