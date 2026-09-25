# App name and icon

## Name

`productName` in `package.json` plus `app.setName()` at load time give the menu
bar, the About panel and the window title "NetOS Debug".

Unpackaged, macOS still reports the *process* as "Electron" — in the dock
tooltip, the Force Quit list and Activity Monitor. That name is `CFBundleName`
inside the vendored `node_modules/electron/dist/Electron.app`, so only a packaged
build fixes it.

## Icon

`resources/icon.icns` and `resources/icon.png` are generated from the
"NetOS Debug App Icon" canvas:

```bash
npm run icon
```

`build/icon/icon.html` is the 1024x1024 source (824px squircle inset by 100px,
leaving that margin for the baked shadow, per Apple's icon grid).
`build/icon/render.mjs` renders it in an offscreen Electron window and builds the
iconset with `sips` and `iconutil`, so what ships is exactly the CSS rendering.

Following the canvas' own note, the two mark bars use the gradient fills at 256px
and up, and flat 55% fills at 128px and below so the mark still reads at 32px.

The dock icon is set at runtime because an unpackaged macOS app otherwise shows
Electron's own. A packaged build takes the icon from the bundle instead
(electron-builder: `mac.icon`).
