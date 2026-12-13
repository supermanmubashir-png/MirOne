# MirOne

**MirOne 4.2.1 — The Ultimate Customisation Update**

Home Experience 2.0 turns Home into a per-account, multi-page workspace with an app launcher, personal dashboard, activity, discovery, favourites, random app/game, Surprise Me, statistics, collections, quick search, news ticker, calendar, clock, greeting, theme switcher, quick actions, app count, milestone counter, custom text, featured app and random collection widgets. The Home Studio provides widget management, presets, page management, layout columns and spacing, app hiding, collection management, widget-level width/radius/font controls, and account-local saving. Every app profile also has a direct MirOne deep link in the `?AppName` format, such as `?MirOS`.

The Home experience uses the existing root `icon.png`; no replacement icon is included. The 23-app catalogue and existing local-account model are retained.

**One Ecosystem. Endless Possibilities.**

MirOne is the central discovery and launch hub for the MirOne ecosystem. Explore app profiles, descriptions, features, links and announcements, use Ask UtiliX to find the right app, and launch experiences from one place.

## Catalogue

MirOne 4.2.1 includes 23 apps: NumberLab, DocHub, 67 (Shayaan’s favourite number), Minecraft Website, MirOS, SyncBee, UtiliX, AyahAI, Quran Reader+, Quran Hub, Noor Al Quran, Smart Notes, Windows 12, Speedometer, Speedometer+, Filics, Camera, Compass, Flashlight, Clock, Real Life Simulator, Troll Devil and Calculator.

The newest apps open at their live GitHub Pages destinations. App details provide a single launch action. Apps open in a new browser tab by default; the in-app workspace remains an optional setting.

## Features

- MirOne 4.2.1 catalogue expansion: DocHub is app 22 and NumberLab is app 23, with individual app profiles and dedicated news announcements.
- About → Milestones: a filterable timeline records MirCodeStudio's journey up to 11 apps and MirOne's growth from 11 to 23 apps, including dates, versions, app icons and short descriptions.
- MirOne 4.2.1 Home upgrade remains included: dual-entry visual Home Editor (Home button and Settings), drag-and-drop section ordering, visibility controls, presets, undo/reset, quick appearance controls and per-account layout persistence.
- Explore opens on Apps by default, with News second; newest-first is the default across Home and the complete app catalogue.
- 126 additional searchable, automatically saved preferences across 12 settings groups.
- 13 December 2026 release announcement describing the 4.1.3 upgrade.

- MirOne 4.1.3 Settings organised into Personalisation, Apps & Experience, Account & Privacy, and Help & Information groups, with 13 dedicated category pages, 30 additional preferences, instant search, Back navigation and automatic per-account saving
- Expanded Explore, Notifications, Accessibility, Performance and Language & Region settings, alongside Privacy & Security, Storage & Backup, and About & Support pages

- Smooth tab transitions and coordinated interface animations, with reduced-motion support

- Day-wise news archive: separate daily announcements, including the restored 6 and 7 November 2026 entries and the December additions

- Home, Explore, Settings and About; the UtiliX-powered app finder is embedded in Home
- Search, category filters, favourites, a persistent 23-app launch history and per-app launch counts
- Confirmed Created sorting (newest first by default; oldest first remains available), name sorting, recently opened and most-opened sorting
- MirOne 4.1.3 Mega Home with immersive hero, rotating spotlight, quick launch, recently opened apps, previews of the four newest apps and two latest news items, statistics and embedded app finder
- DocHub (#22), NumberLab (#23), and 67 app profiles and announcements: Shayaan’s favourite number
- Local Ask UtiliX matching for all 23 apps; no API key or backend
- App detail pages with descriptions, features, direct website links, optional repository links and one fixed Open action
- Screenshot galleries removed from app details
- Mandatory device-local accounts, instant account switching and separate per-account preferences/favourites/history
- Manual JSON backup export and validated import
- Ratings and reviews removed in MirOne 4.1.3
- Explore has a One UI 9-inspired upper tab bar for News and Apps, keeping the two discovery areas separate
- Four selectable Explore layouts: category sections with rectangular cards, continuous catalogue, category-based browsing and Play Store-style rows
- Explore opens on Apps by default; the Apps tab contains search, filters, sorting and the complete catalogue. Home previews only the newest four apps and latest two news items
- App launches default to a new browser tab, with an optional in-app workspace setting
- 18 selectable themes, Simple Mode, accent colours, card icon size, spacing, roundness and interface density
- Adjustable glass blur, reflections, particles, ambient effects, motion, text size and high contrast
- One UI 9-inspired Settings with dedicated category pages, Back navigation, instant settings search, and per-account automatic saving
- Responsive One UI-inspired bottom navigation
- Per-account local preferences, favourites and recent-app storage, including an optional remember-last-tab setting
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
    ├── clockicon.png / clock1.png / clock2.png
    ├── rlsicon.png / rls1.png / rls2.png
    ├── trolldevilicon.png / trolldevil1.png / trolldevil2.png
    └── calculatoricon.png / calculator1.png / calculator2.png
```

## Assets

- Keep MirOne's existing PWA `icon.png` at the project root.
- Each app uses a static icon at `assets/<app>icon.png`.
- Screenshot assets are not displayed by MirOne 4.1.3 app detail pages.
- Keep the `assets` folder beside `index.html`.
- Missing app artwork displays a text fallback until the matching image is uploaded.

## Privacy

Favourites, recent apps and appearance preferences are stored locally in the browser. Ask UtiliX performs local catalogue matching only. Each destination app remains an independent website with its own permissions and privacy practices.


## Project history

- MirCodeStudio's recorded app-count history ends at **11 apps**. Its 11-app milestone and later MirOS launch announcement are preserved in the About → Milestones timeline.
- MirOne succeeds MirCodeStudio and continues the catalogue from 11 apps to 23.
- DocHub: https://supermanmubashir-png.github.io/DocHub/
- NumberLab: https://supermanmubashir-png.github.io/NumberLab

