# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

XSS Radar is a **Google Chrome extension (Manifest V2)** for fuzzing reflected cross-site scripting (XSS) vulnerabilities. It detects URL/form parameters on the current page, probes which ones are reflected in the response, picks payloads based on the reflection context, and reports any that trigger `alert()`. It only detects **reflected** XSS — not DOM-based, stored, or self-XSS.

There is **no build system, package manager, test runner, or linter**. The extension is plain ES6 (classes, no modules/bundler) loaded directly by Chrome.

## Development workflow

**Load / reload the extension:**
1. Open `chrome://extensions/`
2. Enable Developer Mode
3. "Load Unpacked Extension" → select the inner `extension/` folder (the one containing `manifest.json`), not the repo root
4. After editing any source, click the reload icon on the extension card, then reload the target page (content scripts only inject on page load)

**Run it:** open a target page, click the toolbar icon, press **Fuzz!**. Results open in a separate popup window. Most diagnostic output (found parameters, payloads being tested, context matches) goes to the **page's DevTools console** — that is the primary debugging surface.

**Test changes** against `playground/playground.php`, served by any PHP host. It echoes the `injection` query param across 12 scenarios selected via `test=1..12` (raw reflection, attribute breakouts with single/double/no quotes, tag/script-tag stripping, inside `<script>` string contexts, AngularJS template injection, `href` link injection). Use it to verify a new context/payload actually fires.

## Architecture

The extension has three execution layers that communicate via `chrome.tabs.sendMessage` / `chrome.runtime.onMessage`:

- **Popup** (`src/browser_action/`) — the Fuzz button sends `{ function: 'scan' }` to the active tab.
- **Background** (`src/bg/background.js`) — minimal; persistent page that shows the page action. Most of it is commented-out boilerplate.
- **Content scripts** (`src/inject/` + `src/payloads/`) — injected into every page (`*://*/*`); contain all scanning logic.

**Content script load order matters and is defined in `manifest.json`.** These files are plain scripts sharing one global scope, not modules. `inject.js` creates the global `xssRadar = new XssRadar()`, and every payload file then mutates `xssRadar.scanner.payloads.*` / `contexts.js` mutates `xssRadar.scanner.contexts` at load time. Reordering or renaming entries in `manifest.json`'s `content_scripts.js` array will break these implicit global dependencies.

**Scan pipeline** (`src/inject/scanner.js`, `Scanner.fuzz()`):
1. `Parameters` (`parameters.js`) collects candidate parameter names from the page URL plus every element's `href`, `name`, and `action` attributes.
2. For each parameter, `Url` (`url.js`) appends a random 8-char token to that parameter's value, and the URL is fetched to see **where** the token reflects.
3. `getReflectedInstances` parses the response with `DOMParser`, walks the DOM, and matches each reflection site against the registered `contexts`. A context maps a tag name + matching attribute (or `*`) to a payload file; matched files contribute their payloads. `general` and `angular` payloads are also added on any reflection.
4. `test()` re-fetches the URL with each chosen payload (`credentials: 'include'`), writes the response into a **hidden iframe** whose `alert()` is overridden to `postMessage("xss_" + id, "*")`. The iframe also auto-clicks `javascript:` links and triggers `onmouseover` handlers.
5. `Scanner.fuzz()`'s `message` listener catches `xss_*` messages and calls `Report.add()` with the firing URL.
6. `Report` (`report.js`) renders findings into a separate `window.open` results window.

**Payloads and contexts (the main extension point):**
- Each file in `src/payloads/` registers an array onto `xssRadar.scanner.payloads.<basename>` (e.g. `link.js` → `xssRadar.scanner.payloads.link`). `{id}` placeholders are substituted with a unique numeric id used to correlate the fired `alert()` back to the URL.
- `contexts.js` is the dispatcher: `{ type: <tagName|'general'|...>, matches: [<attr>|'*'], file: '<name>.js' }`. The Scanner maps a context to payloads via `file.split('.')[0]`, so the `file` basename **must match** the `payloads.<name>` key the payload file registers.
- To add a new payload class: create `src/payloads/<name>.js` assigning to `xssRadar.scanner.payloads.<name>`, add a matching entry to `contexts.js`, and add the file path to `content_scripts.js` in `manifest.json`.

## Conventions & known constraints

- This is a security tool; payload arrays intentionally contain XSS vectors and obfuscated injection strings — that is the point, not a bug.
- Manifest V2 only (`chrome.extension`, persistent background page, `browser_action`). There is no MV3 migration.
- Reflection probing currently only manipulates **GET query parameters** (`url.js`); POST bodies and header-based reflection are not handled (see `TODO`s in `scanner.js`/`url.js`).
- Several heuristics are loose/buggy by design-debt (e.g. the AngularJS detection in `getReflectedInstances` uses a non-evaluating `window.location=` assignment, so angular payloads are effectively always added). Preserve existing behavior unless a change is explicitly requested.
