# tools-screenshot

A Windows command-line tool and Node.js API for capturing a specific window at high resolution. It removes the browser toolbar automatically.

## What it does

- Captures one window instead of the whole screen.
- Removes the navigation bar from Firefox, Chrome, Edge, Brave, Opera, Vivaldi, Arc, and Zen.
- Enlarges and sharpens the result.
- Handles multiple monitors.
- Saves PNG, JPG, or WebP.

## Requirements

Windows and Node.js 20.9 or later.

## Install

```bash
npm install -g tools-screenshot
```

This installs `sw` and `screenshot-win`.

## Usage

```bash
# Pick a window from a menu
sw

# List open windows
sw --list

# Capture an app
sw --app firefox
sw --app chrome --scale 3

# Choose the output file and format
sw --app firefox --output ./shot.webp

# Keep the browser toolbar
sw --app firefox --no-trim-nav
```

Images are saved in `./captures/` and scaled 2x by default. If several windows belong to the same app, use the id from `--list`:

```bash
sw --id 12345678
```

| Option | Purpose |
|---|---|
| `--app <name>` | App or window name to capture |
| `--id <id>` | Exact window id from `--list` |
| `--scale <n>` | Enlargement factor, default `2` |
| `--width <n>` | Target width in pixels, overrides scale |
| `--output <path>` | Output file, `.png`, `.jpg`, or `.webp` |
| `--trim-nav` | Force toolbar removal |
| `--no-trim-nav` | Keep the toolbar |
| `--list` | List open windows |

## Use from code

```js
const { capture, listWindows } = require('tools-screenshot');

const windows = listWindows();
// { id, title, process, isBrowser }

const result = await capture({
  app: 'firefox',
  scale: 2,
  output: './firefox.png',
});

console.log(result.finalWidth, result.finalHeight);
console.log(result.output);
```

Main options: `app`, `windowId`, `scale`, `width`, `output`, and `trimNav`.

## Notes

- Windows only.
- A window behind another one can often be captured directly, but keeping it visible gives better results.
- A window spread across monitors is captured from the monitor where most of it is.
- Minimized windows cannot be captured.

## Development

```bash
npm install
npm test
npm run check
```

## License

MIT. See LICENSE.
