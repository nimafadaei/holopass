# HoloPass

[![CI](https://github.com/nimafadaei/holopass/actions/workflows/ci.yml/badge.svg)](https://github.com/nimafadaei/holopass/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

An interactive simulator for one design problem: how a floating screen translator on Android can show its translations without blocking the app underneath.

![A simulated phone with translated cards over a web page, next to the overlay controls](docs/screenshot.png)

HoloPass is a web demo, not an Android app. The screens and their translations are fixed sample data; nothing is translated live. The interface is mostly in Persian.

## What you can try

- **Four ways to show a translation:** inline cards, small pins, a side panel, and subtitles under each text
- **Touch behaviour:** turn `FLAG_NOT_TOUCHABLE` on and off, and highlight the areas that catch or pass touches
- **Sample screens:** a browser, Android settings, a game, a chat, and a scratchpad for your own text
- **Languages:** Persian, Spanish, German and Japanese
- **Appearance:** five themes, two entrance animations and their duration

The page also shows Kotlin samples for an accessibility service that reads on-screen text, a draggable floating button, and an overlay layout.

## About the Kotlin samples

The samples are starting points and have not been built or tested as an Android app. One of them needs care:

- `TouchPassThroughLayout` returns `false` from `dispatchTouchEvent` for touches outside the cards. In a full-screen overlay this does **not** hand the touch to the app below, because Android has already chosen the overlay's window as the target.
- To let touches through, use one small window per card with `FLAG_NOT_TOUCH_MODAL`, or set `FLAG_NOT_TOUCHABLE` on the whole overlay.
- From Android 12, touches that pass through another app's overlay are blocked if the overlay is too opaque. See [untrusted touch events](https://developer.android.com/about/versions/12/behavior-changes-all#untrusted-touch-events-exceptions).

## Run it locally

Requires Node.js 20 or later.

```bash
git clone https://github.com/nimafadaei/holopass.git
cd holopass
npm install
npm run dev
```

Then open <http://localhost:3000>. Use `npm run lint` to check types and `npm run build` to create `dist/`.

## Project structure

| Path | Purpose |
| --- | --- |
| `src/App.tsx` | Page layout and simulator controls |
| `src/components/AndroidPhone.tsx` | Phone frame, overlays and touch map |
| `src/components/DeveloperHub.tsx` | Kotlin sample viewer |
| `src/data.ts` | Sample screens, translations and Kotlin code |

Built with React 19, TypeScript, Vite and Tailwind CSS.

## License

[MIT](LICENSE) © [Nima Fadaei](https://nimaafadaei.ir)
