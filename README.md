<p align="center">
  <a href="https://www.chromasurf.com/open-source"><img src="assets/images/myelin-icon.svg" width="112" height="112" alt="myelin"></a>
</p>

# myelin

Project site: [chromasurf.com/open-source](https://www.chromasurf.com/open-source)

`myelin` injects JavaScript and CSS into every web session of the [Cog](https://github.com/Igalia/cog) kiosk browser on Nerves. It ships as a WPE WebKit web process extension – a small `.so` that Cog loads via `--web-extensions-dir`.

> [Myelin](https://en.wikipedia.org/wiki/Myelin) is the sheath around a nerve fibre that speeds up electrical impulses along it.

## Not a Chrome extension

The manifest format is loosely modelled on WebExtension MV3, but WebKit only exposes its Safari-style WebExtension API through Cocoa bindings, not GLib. There is no `chrome.*`, no `browser.*`, no background page, and no permissions model. Each script runs as an injected `<script>` in the page.

## Installation

Add `myelin` to your dependencies:

```elixir
# mix.exs
{:myelin, "~> 0.1.1"}
```

Pass `Myelin.browser_args/0` and `Myelin.browser_env/1` when starting Cog:

```elixir
args = ["--platform=drm", url] ++ Myelin.browser_args()
env = [{"XDG_RUNTIME_DIR", runtime_dir}] ++ Myelin.browser_env()

MuonTrap.Daemon.start_link("cog", args, env: env)
```

Enable the scripts you want:

```elixir
# config/runtime.exs
config :myelin,
  scripts: %{
    "keyboard" => %{enabled: true},
    "screensaver" => %{enabled: true}
  }
```

Nothing runs by default – neither bundled scripts nor your own. A kiosk without script configuration stays clean.

_On the Nerves host, the native build is skipped and `browser_args/0` returns `[]`._

## Script search path

`MYELIN_PATH` is a colon-separated list of directories. Each subdirectory containing a `manifest.json` defines one script, and its directory name is the script ID used everywhere else.

| Directory | Purpose |
|---|---|
| `priv/scripts` inside `myelin` | Bundled scripts, included on the search path automatically. |
| `priv/myelin` in your app | Custom scripts and copied bundled scripts. |
| Extra directories such as `/data/myelin` | On-device iteration without rebuilding firmware. |

Later entries override earlier ones completely. A script with the same directory name further right replaces the bundled version, which is how overriding a built-in script works:

```elixir
config :myelin, extra_dirs: ["/data/myelin"]
```

### Bundled scripts

| Script | Description |
|---|---|
| `keyboard` | Touch keyboard (US ANSI or German) with two symbol levels, caps lock, numeric keypad, and light/dark themes. Ignores fields with `inputmode="none"`. |
| `screensaver` | Bouncing Nerves logo with optional clock. |
| `statusbar` | Fixed top strip showing clock, URL, and connection state. |
| `navbar` | Back, forward, home, reload, and address bar. Occupies the top edge like `statusbar` – enable one or the other. |
| `offline-banner` | Banner shown while offline, with an optional probe URL. |
| `domain-block` | Covers pages outside the allowlist. Not a network filter (see below). |
| `debug-overlay` | Shows URL, viewport, FPS, JS heap, loaded scripts, and recent JS errors. Opens with three taps in the bottom-left corner. |
| `tap-to-top` | Tapping the top edge scrolls the page back to the top. |

Four additional prototypes live in `ideas/` and are not shipped with the package.

### Customising a bundled script

You do not need to copy a script just to run it. Copy one only when you want to edit it:

```bash
mix myelin.copy              # list available scripts
mix myelin.copy keyboard     # copy into priv/myelin
```

A copied script belongs to your application, stays untouched on upgrades, and shadows the bundled version because `priv/myelin` sits later on the search path. You still need to enable it in config.

### Iterating on a device

With a writable directory on `extra_dirs`, you can push script changes straight to a running Nerves device over SSH without rebuilding firmware:

```bash
scp -O priv/myelin/keyboard/keyboard.js \
    nerves.local:/data/myelin/keyboard/keyboard.js
```

Create the target directory once in IEx (`File.mkdir_p!/1`), copy the files, and restart Cog so the web process reloads the manifests.

## Configuration

Application config sets the baseline for the whole device:

```elixir
# config/runtime.exs, or config/target.exs in a Nerves project
config :myelin,
  trusted_origins: ["http://localhost:4000"],
  scripts: %{
    "keyboard" => %{enabled: true, layout: "de"},
    "screensaver" => %{enabled: true, idle: 300},
    "statusbar" => %{enabled: true, items: ["clock", "url"]}
  }
```

The keys under `scripts` match script directory names.

Pages you control can override settings per page using `<meta>` tags:

```html
<meta name="myelin-screensaver-idle" content="30">
<meta name="myelin-keyboard-layout" content="de">
<meta name="myelin-enable" content="statusbar">
<meta name="myelin-disable" content="keyboard">
```

Meta tags are read only when the page's origin is listed in `trusted_origins`, which is empty by default. On any other origin, only the device configuration applies, so third-party pages cannot reconfigure the kiosk.

### Precedence

Settings merge key by key from least to most specific:

1. The default passed to `ctx.config/2` in the script
2. Your `config :myelin`
3. `<meta>` tags on a trusted page

## Writing a script

A script is a plain `.js` file. The loader wraps each file in its own function and passes `ctx`:

```js
(function (ctx) {"use strict"; /* your file */ })(prelude("keyboard", true, {…}, ""))
```

Top-level `var` declarations stay scoped to the script and cannot collide with other scripts or the page. `ctx` provides helpers for reading configuration and exchanging events with other scripts and LiveView, though plain `addEventListener` works as well:

```js
/*
 * Configuration
 *   idle    seconds without input before it shows      120
 *   mode    logo | clock | both                        both
 *
 * Events
 *   emits    screensaver:show, screensaver:hide
 *   listens  screensaver:show, screensaver:hide
 */

var IDLE_MS = ctx.config("idle", 120) * 1000;
var MODE = ctx.config("mode", "both");

var overlay = document.createElement("div");
overlay.id = "myelin-screensaver";
overlay.style.background = ctx.config("bg", "#000");
document.body.appendChild(overlay);

function show() {
  overlay.classList.add("is-visible");
  ctx.emit("screensaver:show");
}

ctx.on("screensaver:show", show);
```

| Helper | Behaviour |
|---|---|
| `ctx.config(name, default)` | Reads a setting using the type of `default` (see below). |
| `ctx.on(name, handler)` | Listens for both `myelin:<name>` and `phx:myelin:<name>`, regardless of whether another script or LiveView sent it. |
| `ctx.emit(name, detail)` | Dispatches `myelin:<name>` on `window` and pushes it to LiveView if present. |
| `ctx.css` | Contains the text of any `shadow_css` files declared in the manifest. |

Each script runs once per page load and is never torn down. By the time it executes, the DOM is parsed, though images may still be loading. If you need `load` or LiveView patch hooks, listen for them explicitly.

### `ctx.config` types

The fallback passed to `ctx.config` also determines how string values from `<meta>` tags are parsed, so `%{numbers: true}` in Elixir config and `content="1"` in HTML behave identically:

| Fallback | Parsed as |
|---|---|
| `120` | Number; unparseable values fall back instead of returning `NaN`. |
| `false` | Boolean; `true`, `"1"`, and `"true"` evaluate to `true`. |
| `["clock"]` | Array; strings are split on whitespace and commas. |
| `"auto"` | String, even if the configured value looks like a number. |

### Script-to-script events

`ctx.emit` and `ctx.on` use standard `CustomEvent` instances on `window`. For example, `offline-banner` listens for `statusbar:ready` so it can position itself below the bar, and `statusbar` listens for `screensaver:show` to dim itself.

You pass the bare name (`ctx.emit("screensaver:show")`), and `myelin` prefixes it with `myelin:` so overlay events do not collide with page events.

### LiveView integration

Scripts and LiveView communicate in both directions without a custom JS hook, using the same `myelin:`-prefixed event names.

**Scripts to LiveView:** `ctx.emit` dispatches to other scripts and pushes to LiveView via `liveSocket.js().push`. This requires LiveView 1.1 or newer (which marks the root element with `[data-phx-main]`). On pages without LiveView, the push is a no-op. Replies are not supported; use a regular hook if you need `{:reply, …}`.

**LiveView to scripts:** `push_event/3` arrives on `window` as `phx:<name>`, which `ctx.on` subscribes to automatically.

```elixir
def handle_event("myelin:screensaver:show", _params, socket) do
  File.write("/sys/class/backlight/10-0045/brightness", "0")
  {:noreply, socket}
end

def handle_event("myelin:" <> _event, _params, socket) do
  # statusbar:ready, navbar:ready, and other script events
  {:noreply, socket}
end

# drive a script from Elixir
{:noreply, push_event(socket, "myelin:screensaver:hide", %{})}
```

## Shadow roots

When rendering UI on pages you do not control, mount it inside a shadow root so page styles cannot leak in and your styles cannot affect the page.

List the stylesheet under `shadow_css` instead of `css` in the manifest. `myelin` skips automatic injection and exposes the stylesheet text on `ctx.css`:

```json
{ "shadow_css": ["display-lock.css"] }
```

```js
var host = document.createElement("div");
host.id = "myelin-lock";

var root = host.attachShadow({ mode: "open" });

var style = document.createElement("style");
style.textContent = ctx.css;
root.appendChild(style);

document.body.appendChild(host);
```

## Manifest format

```json
{
  "manifest_version": 3,
  "name": "Onscreen Keyboard",
  "version": "1.0",
  "description": "Touch keyboard for text fields",
  "content_scripts": [
    {
      "matches": ["http://localhost:4000/*"],
      "exclude_matches": ["*://*/admin/*"],
      "js": ["keyboard.js"],
      "css": ["keyboard.css"],
      "shadow_css": [],
      "run_at": "document_end",
      "all_frames": false
    }
  ]
}
```

| Key | Notes |
|---|---|
| `matches` | Chrome match patterns plus `<all_urls>`. Required – without it, the script never runs. |
| `exclude_matches` | Overrides `matches`. |
| `js` / `css` | Paths relative to the manifest directory. Subdirectories are allowed; `..` is rejected. |
| `shadow_css` | Stylesheets delivered as text on `ctx.css` instead of being injected (see *Shadow roots*). |
| `run_at` | Injection timing (see below). Defaults to `document_end`. |
| `all_frames` | Only meaningful with `document_start`. |
| `enabled` | Defaults to `false`. |
| `config` | Default settings. Bundled scripts pass defaults directly to `ctx.config` instead. |

### `run_at`

| Value | Timing | Use for |
|---|---|---|
| `document_start` | Before the page is parsed, once per frame as soon as the JS context exists. | Overriding APIs before page scripts run. No DOM, `document.body`, or `<meta>` tags exist yet. |
| `document_end` | After the DOM is parsed while images may still load. **Default.** | Almost all scripts, including every bundled one. |
| `document_idle` | One event-loop turn after `document_end`. | Heavier setup that should not delay initial interaction. |

Meta tags require `document_end` or later, because `<head>` is not parsed yet at `document_start`.

### Match patterns

`myelin` uses standard Chrome match syntax: `<scheme>://<host><path>`. `*` as the scheme matches `http` and `https`, a leading `*.` in the host also matches the bare domain, and ports are allowed.

## Notes on individual scripts

### `domain-block`

`domain-block` is not a network filter. By `document_end`, the page has already loaded and its requests, scripts, and trackers have run. `domain-block` only prevents someone at the terminal from interacting with the page. For real request blocking, pass `--content-filter` with a `WebKitUserContentFilter` rule set to Cog.

### Skipping pages with their own keyboard

If your own application renders its own touch keyboard while external pages still need `myelin`'s keyboard, exclude your hosts with `skip`:

```elixir
scripts: %{
  "keyboard" => %{
    enabled: true,
    skip: [~S"^localhost$", ~S"^\d{1,3}(\.\d{1,3}){3}$", ~S"^\["]
  }
}
```

### Replacing the keyboard

If you need a different keyboard implementation, drop in a library such as [simple-keyboard](https://github.com/hodgef/simple-keyboard) and wire up the input handling in a custom script.

## Building scripts with the asset pipeline

You can author scripts as plain `.js` and `.css` files with no build step, or compile them with esbuild and Tailwind.

### esbuild

For modern JavaScript or TypeScript:

```elixir
# config/config.exs
config :esbuild,
  myelin: [
    args: ~w(
      js/myelin/branding.js --bundle --format=iife --target=es2020
      --outfile=../priv/myelin/branding/build/branding.js
    ),
    cd: Path.expand("../assets", __DIR__),
    env: %{"NODE_PATH" => Path.expand("../deps", __DIR__)}
  ]
```

```json
{ "js": ["build/branding.js"] }
```

- Use **`--format=iife`** without `--global-name`. Files execute as plain scripts, so top-level `import`/`export` fails and `--global-name` would pollute `window`.
- Write compiled files into a gitignored **`build/`** directory alongside the hand-written `manifest.json`. Manifests may reference subdirectories, but cannot traverse outside the script directory.
- Use **`--sourcemap=inline`** only during development. Inline maps are base64-encoded into every page load, and external maps cannot be fetched because scripts are not served over HTTP.
- `ctx` is a wrapper parameter rather than a global, so esbuild leaves references to it intact. For TypeScript, declare it once:

  ```ts
  declare const ctx: {
    config<T>(name: string, fallback: T): T
    on(name: string, handler: (event: CustomEvent) => void): void
    emit(name: string, detail?: unknown): boolean
    css: string
  }
  ```

### Tailwind

Because styles are injected into arbitrary pages, isolate Tailwind in its own layer and prefix:

```css
@layer theme, utilities;
@import "tailwindcss/theme.css" layer(theme) prefix(myelin);
@import "tailwindcss/utilities.css" layer(utilities) prefix(myelin) source(none);

@source "../js/myelin/**/*.{js,ts}";
```

- **Skip preflight.** Tailwind's reset (`*, ::before, ::after { box-sizing: border-box; margin: 0 }`, heading resets, `img { display: block }`) would alter every visited page. Import `theme` and `utilities` individually rather than `@import "tailwindcss"`. On v3, set `corePlugins: { preflight: false }`.
- **Use a prefix.** Unprefixed utilities such as `.flex`, `.p-4`, and `.fixed` collide with the host page in both directions.
- **Set `source(none)` on v4.** Automatic content detection scans the whole project, and `@source` adds to it rather than replacing it. Without `source(none)`, classes from your Phoenix templates end up in the injected stylesheet. Point `@source` at your script sources (`assets/js/myelin/**/*.{js,ts}`), not the esbuild output.

Tailwind and esbuild run independently; build order does not matter as long as Tailwind's `@source` glob points at the source files.

## Debugging

Set `G_MESSAGES_DEBUG=myelin` in Cog's environment to log configuration sources, discovered manifests, overrides, and every injection:

```
myelin-DEBUG: configuration from MYELIN_CONFIG
myelin-DEBUG: loaded "Onscreen Keyboard" (keyboard) with 1 content script(s) from …
myelin-DEBUG: keyboard: injected keyboard.css
myelin-DEBUG: keyboard: injected keyboard.js
```

If nothing is logged, the `.so` was not loaded – verify that `--web-extensions-dir` points to the directory containing it.

JavaScript exceptions are logged as warnings with a `myelin:///<id>/<file>` source URI, which also appears in the remote inspector's Sources panel. Setup errors are caught and logged with their script ID rather than failing silently.

To inspect a running device, start Cog with `WEBKIT_INSPECTOR_HTTP_SERVER=0.0.0.0:9222` and open `http://<device>:9222` in a desktop browser.

If a script produces no visible effect, test with a minimal manifest matching `<all_urls>` and a one-line `document.body.append(…)`. Once that renders, you know the loader is working and the issue lies in the script itself.

## Development

```bash
make check                        # host unit tests (no cross-toolchain needed)
make -C test/c syntax             # compile WebKit-facing code (needs GLib)
mix test                          # Elixir tests
MIX_TARGET=<target> mix compile   # cross-compile priv/webext/libmyelin.so
```

### Trying the scripts

#### Without a device

```bash
mix myelin.harness
open http://127.0.0.1:8899/test/harness.html
```

#### On a reTerminal DM

See [myelin_demo](https://github.com/chromasurf/myelin_demo).

---

<img src="assets/images/fr_io_logo_signet_red.svg" alt="Formrausch" height="24" align="top"> `myelin` is part of [Chromasurf](https://www.chromasurf.com), built by [Formrausch](https://formrausch.com) – an independent design and engineering studio in Koblenz, Germany.

## License

`myelin` is released under the MIT license. It vendors [jsmn](https://github.com/zserge/jsmn) (MIT) in `c_src/vendor/jsmn.h`.

`navbar` vendors a subset of [IBM Plex Mono](https://github.com/IBM/plex) (SIL OFL 1.1) in `priv/scripts/navbar/` alongside `font/OFL-IBMPlexMono.txt`.

`screensaver` inlines the Nerves logo from [nerves-project.org](https://nerves-project.org).
