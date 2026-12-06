---
name: mini-app-sdk
description: Contract and build recipe for mini apps that the host app loads as single-file JavaScript bundles. Use this skill whenever generating or editing a mini app in this workspace - it defines mount/unmount, the SDK surface, the required Vite lib build, plugin access through the host import map, offline rules and the dev harness.
---
# Mini App SDK

A mini app ships its frontend as a **single ES module bundle**. The host app
(Capacitor) stores the bundle on the device and mounts it inside its own WebView. The
host owns the native shell; the mini app owns only its UI and data handling.

## When to Use

Use this skill when building a mini app that runs inside Appify.ai or testing that app in a browser.

## Contract (v1)

`src/main.ts` must export exactly:

```ts
import { MINI_APP_API_VERSION, injectStyles, type MiniAppSdk } from "@kaushikgs/mini-app-sdk";

export const apiVersion = MINI_APP_API_VERSION;

export async function mount(root: HTMLElement, sdk: MiniAppSdk): Promise<void> {
  // build the UI inside `root`; attach listeners
}

export async function unmount(): Promise<void> {
  // release listeners, timers, subscriptions
}
```

Rules:

- Named exports only (`apiVersion`, `mount`, `unmount`). Default exports are rejected.
- Import-side-effect-free at module top level: no DOM access outside `mount()`.
- `mount` is called once per launch with a fresh, empty container element.
- `unmount` is called before the container is cleared; clean everything up.
- The host removes `<style>` elements injected via `injectStyles()` and revokes
  the bundle URL after `unmount()`.
- Only one mini app runs at a time.

### The `sdk` object

| Field | Purpose |
| --- | --- |
| `sdk.app` | `{ id, name }` of this mini app |
| `sdk.platform` | `"ios" \| "android" \| "web"` |
| `sdk.storage` | per-app key/value storage (`get`/`set`/`remove`/`keys`, async) |
| `sdk.ui` | `showToast({ text, duration? })` |

Never use `localStorage`/`IndexedDB` for app data - they are shared with the
host and other mini apps. Use `sdk.storage`.

## Workspace layout

```
index.html            dev harness page (loads src/dev.ts)
src/main.ts           bundle entry (the contract above)
src/dev.ts            standalone dev entry (mountDevApp + createDevSdk)
vite.config.ts        lib build -> dist/mini-app.js
package.json          pins @kaushikgs/mini-app-sdk from GitHub Packages
```

## vite.config.ts (copy this shape)

```ts
import { defineConfig } from "vite";

export default defineConfig({
  build: {
    target: ["safari16.4", "chrome89"],
    lib: {
      entry: "src/main.ts",
      formats: ["es"],
      fileName: () => "mini-app.js",
    },
    // Everything must end up in the single bundle...
    assetsInlineLimit: 100 * 1024 * 1024,
    rollupOptions: {
      // ...except Capacitor packages, which the host provides at runtime.
      external: [/^@capacitor\//, /^@capgo\//],
      output: { inlineDynamicImports: true },
    },
  },
});
```

`npm run build` must produce exactly `dist/mini-app.js` (no CSS, no assets, no
extra chunks). The generator rejects bundles that import anything outside the
host's package list. Run `tsc --noEmit && vite build` as the build script.

## Dev harness

`index.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Mini App</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/dev.ts"></script>
  </body>
</html>
```

`src/dev.ts`:

```ts
import { createDevSdk, mountDevApp } from "@kaushikgs/mini-app-sdk/dev";
import * as app from "./main";

const root = document.getElementById("root")!;
void mountDevApp(app, root, createDevSdk({ appId: "dev", appName: "Development" }));
```

`npm run dev` serves the harness in a plain browser. Plugin imports work there
too: Capacitor packages ship web implementations, so most APIs function
without the native host.

## Styles

Import CSS as a string and inject it once inside `mount`:

```ts
import styles from "./styles.css?inline";
import { injectStyles } from "@kaushikgs/mini-app-sdk";

export async function mount(root, sdk) {
  injectStyles(styles);
  const app = document.createElement("div");
  app.className = "my-app";        // scope all CSS under this class
  root.appendChild(app);
  // ...
}
```

A normal `import "./styles.css"` is rejected: it emits a separate file.
Note that injected styles are global while the app is mounted - prefix every
selector with your wrapper class (e.g. `.my-app button`) so nothing leaks into
the host UI.

## Capacitor plugins

Import them normally; the host resolves the import to its own plugin instance:

```ts
import { Capacitor } from "@capacitor/core";
import { Camera, CameraResultType } from "@capacitor/camera";

async function takePhoto() {
  if (!Capacitor.isPluginAvailable("Camera")) {
    return undefined; // not available on this platform
  }
  try {
    return await Camera.getPhoto({ quality: 80, resultType: CameraResultType.Uri });
  } catch {
    return undefined; // user cancelled / unimplemented on web
  }
}
```

- The `packages` object in `node_modules/@kaushikgs/mini-app-sdk/host-capabilities.json`
  maps supported npm package roots to the exact versions installed by the host.
  Install each package you import at that version for typechecking and browser development.
- Import from package roots. The host WebView resolves static imports, re-exports and
  literal dynamic imports such as `await import("@capacitor/camera")` through its import map.
  Vite bundles other frontend npm dependencies into the mini app.
- `@capacitor/app` is mediated by the host and works like in a full app:
  backButton listeners receive the system back event; the host closes the mini
  app only when no backButton listener exists, so at your navigation root call
  `App.exitApp()` to return to the host. `App.getInfo()` returns this mini
  app's id and name, and `appStateChange`/`pause`/`resume` describe the host
  app's state (which is also your state while the mini app runs).

```ts
import { App } from "@capacitor/app";

App.addListener("backButton", () => {
  if (canGoBack()) history.back();
  else App.exitApp(); // returns to the host
});
```

## Splash screen

The host shows its own launch splash. For a splash effect that belongs to the
mini app, render a full-screen HTML overlay at the start of `mount()` and
remove it when the app is ready. `SplashScreen.show()/hide()` from
`@capacitor/splash-screen` control the host's launch screen, not the mini app's.

## Offline rules

- The UI must render offline, always: no CDN scripts/styles/fonts/images, no
  remote UI dependencies of any kind. Everything ships in the bundle.
- Prefer direct public APIs and device storage. When shared state, private credentials or off-device work require a backend, call the URL configured by the generator. Keep all private credentials on the backend.
- Degrade gracefully: cache what matters with `sdk.storage`, show friendly
  empty states when fetches fail.

## Generated full-stack apps

The app-generator seeds a React/TypeScript frontend, with Ionic UI preferred.
Its workspace instructions define the backend architecture manifest and optional
Fastify starter. For full-stack apps use the seeded backend client and its
build-time URL for HTTP and realtime connections. Docker Compose runs backend
services on the development machine. The frontend renders in the existing host,
including when the phone cannot reach that machine. Release sockets and
subscriptions in `unmount()`.

## Data fetching example

```ts
async function loadItems(sdk: MiniAppSdk): Promise<Item[]> {
  try {
    const response = await fetch("https://api.example.com/items");
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const items = (await response.json()) as Item[];
    await sdk.storage.set("items", JSON.stringify(items));
    return items;
  } catch {
    const cached = await sdk.storage.get("items");
    return cached ? (JSON.parse(cached) as Item[]) : [];
  }
}
```

On device, the host patches `fetch` through native HTTP, so CORS does not
block public APIs. On the web platform normal CORS rules apply.

## Pitfalls checklist

- Default export instead of named exports -> rejected.
- `import "./styles.css"` -> rejected (use `?inline` + `injectStyles`).
- Importing a package the host does not provide (check `packages` in
  `node_modules/@kaushikgs/mini-app-sdk/host-capabilities.json`) -> rejected.
- TypeScript checks named imports against the installed package declarations.
- Bare imports left external in the bundle (missing `external` config) -> rejected.
- DOM access at module top level -> the host import fails; keep it in `mount()`.
- Remote fonts/icons/images -> breaks the offline guarantee.
- Using `localStorage` directly -> shared with the host; use `sdk.storage`.
