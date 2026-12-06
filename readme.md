# MirOne

**One Ecosystem. Endless Possibilities.**

MirOne is the central discovery and launch hub for the MirOne ecosystem. Explore app profiles, screenshots, features and announcements, use Ask UtiliX to find the right app, and launch experiences from one place.

## Catalogue

MirOne includes 16 apps: MirOS, SyncBee, UtiliX, AyahAI, Quran Reader+, Quran Hub, Noor Al Quran, Smart Notes, Windows 12, Speedometer, Speedometer+, Filics, Camera, Compass, Flashlight and Clock.

The five newest apps open at their live GitHub Pages destinations. Their GitHub source repositories are linked separately from each app's detail page. Embedded viewing depends on whether the destination permits framing; use the external fallback if needed.

## Features

- Day-wise news archive: new ecosystem announcements continue from 31 October through 5 November 2026, one dated update per day

- Home, Explore, Ask UtiliX, Settings and About
- Search, category filters, favourites and recent apps
- Local Ask UtiliX matching for all 16 apps; no API key or backend
- App detail pages with one floating, fixed-position Open action
- Square app cards and wide rectangle app cards
- 18 selectable themes, Simple Mode, accent colours, card icon size, spacing, roundness and interface density
- Adjustable glass blur, reflections, particles, ambient effects, motion, text size and high contrast
- Responsive One UI-inspired bottom navigation
- Local preferences, favourites and recent-app storage, including an optional remember-last-tab setting
- PWA manifest and service worker

## Project structure

```text
MirOne/
├── index.html
├── manifest.json
├── sw.js
├── readme.md
├── icon.png
└── assets/
    ├── mirosicon.png / miros1.png / miros2.png
    ├── syncbeeicon.png / syncbee1.png / syncbee2.png
    ├── utilixicon.png / utilix1.png / utilix2.png
    ├── ayahaiicon.png / ayahai1.png / ayahai2.png
    ├── quranproicon.png / quranpro1.png / quranpro2.png
    ├── quranhubicon.png / quranhub1.png / quranhub2.png
    ├── nooralquranicon.png / nooralquran1.png / nooralquran2.png
    ├── smartnotesicon.png / smartnotes1.png / smartnotes2.png
    ├── windows12icon.png / windows121.png / windows122.png
    ├── speedometericon.png / speedometer1.png / speedometer2.png
    ├── speedometerplusicon.png / speedometerplus1.png / speedometerplus2.png
    ├── filicsicon.png / filics1.png / filics2.png
    ├── cameraicon.png / camera1.png / camera2.png
    ├── compassicon.png / compass1.png / compass2.png
    ├── flashlighticon.png / flashlight1.png / flashlight2.png
    └── clockicon.png / clock1.png / clock2.png
```

## Assets

- Keep MirOne's existing PWA `icon.png` at the project root.
- Each app uses a static icon at `assets/<app>icon.png`.
- Each app detail page expects two screenshots at `assets/<app>1.png` and `assets/<app>2.png`.
- Keep the `assets` folder beside `index.html`.
- Missing app artwork displays a text fallback until the matching image is uploaded.

## Privacy

Favourites, recent apps and appearance preferences are stored locally in the browser. Ask UtiliX performs local catalogue matching only. Each destination app remains an independent website with its own permissions and privacy practices.
