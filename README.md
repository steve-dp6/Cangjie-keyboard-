# 倉頡拆碼鍵盤 — iPhone Cangjie 3 Custom Keyboard

A native iPhone **Custom Keyboard Extension + Companion App** (`Swift 5.9+` / `SwiftUI` / `UIKit`) for **Cangjie 3 (倉頡第三代 · Traditional Chinese Hong Kong / Big5 + HKSCS)** with a live **Character Component & Auxiliary-Shape Breakdown Panel** directly above the keyboard.

## Key Features

- **English QWERTY Keycaps (`Q`–`P`, `A`–`L`, `Z`–`M`)**: Familiar iPhone QWERTY letter keycaps by default, with an optional in-keyboard toggle to display small Cangjie radical sub-labels and category color dots.
- **Live Component Breakdown Panel (Top Zone A)**:
  - Displays the highlighted candidate's **IDS structural split** (`⿰ 左右`, `⿱ 上下`, `⿲ 左中右`, `⿳ 上中下`, `⿴ 包圍`, `獨 獨體`) and visual parts (e.g. `港 = 氵 + 巷`, `想 = 相 + 心`).
  - Splits Cangjie 3 roots into color-coded **字首 (Head)** and **字身 (Body)** chips, pairing each Chinese radical with its **English key letter** and matched **auxiliary shape hint** (e.g. `水 · E·氵`, `廿 · T·卄`, `金 · C·八`, `山 · U·乚`).
  - Live progress highlight distinguishes already-typed keys, the next expected key, and remaining codes.
  - Tapping any root chip or **long-pressing any letter key** opens an inline **Auxiliary Shape Drawer (`輔助字形`)**.
  - When idle, automatically inspects the Chinese character immediately preceding the cursor (`documentContextBeforeInput`).
- **Cangjie 3 HK (Big5 + HKSCS)**:
  - Authentic Cangjie 3 codes (`面 → MWYL`, `非 → LMYYY`, `鬼 → HI`, `作 → OHS`, `嘅 → RHPU`, `咗 → RKM`, `佢 → OSS`, `喺 → ROHF`, `邨 → PUNL`, `啲 → RHAI`, `冇 → KB`).
  - Long-press `X` to insert wildcard `*` (e.g. `E*U` → `港`).
  - Standard CJ3 `ZX` punctuation (`ZXAB` → `，`, `ZXAD` → `。`) plus dedicated `123` HK full-width punctuation and `中/En` English layers.
- **100% Offline & Low-Memory Architecture**:
  - `RequestsOpenAccess = false` by default (zero network access, zero telemetry).
  - Read-only indexed SQLite3 (`cangjie3_hk.sqlite`) with ~512 KB page cache cap to stay comfortably below iOS Keyboard Extension memory ceilings.

---

## Project Layout

```text
CangjieKeyboard/
├── CangjieKeyboard.xcodeproj/       # Ready-to-open Xcode 15+ project + shared schemes
├── project.yml                      # Optional XcodeGen mirror
├── Packages/CangjieCore/            # Shared Swift Package (Models, SQLite3 DB, Engine, XCTest)
├── KeyboardExtension/               # iOS Custom Keyboard Extension (UIInputViewController + SwiftUI)
│   └── Resources/cangjie3_hk.sqlite # Bundled indexed dictionary
├── App/                             # Companion iPhone App (Practice Pad, Lookup, Setup, Radical Chart)
└── Scripts/
    ├── build_dictionary.py          # Compiles cangjie3_hk.sqlite (offline core or --fetch-full)
    ├── verify_dictionary.py         # Verifies CJ3 codes, IDS invariants, and latency
    ├── generate_xcodeproj.py        # Regenerates CangjieKeyboard.xcodeproj
    └── verify_xcode_project.py      # Validates pbxproj, plists, schemes, and Swift sources
```

---

## Opening & Running in Xcode (macOS)

1. **(Optional) Expand to Full 20,000+ Big5 + HKSCS + CJK Dictionary**
   The repository includes a pre-built verified HK Traditional + HKSCS core SQLite database so the app runs immediately offline. On an internet-connected Mac, run:
   ```bash
   python3 Scripts/build_dictionary.py --fetch-full
   python3 Scripts/verify_dictionary.py
   ```
   This downloads `Cangjie3-Plus` (`cj3-special.txt`, MIT License) and `cjkvi-ids` (`ids.txt`), tags Big5 Level 1 / Level 2 / HKSCS priorities, computes IDS structural decompositions & auxiliary shape hints, and updates `KeyboardExtension/Resources/cangjie3_hk.sqlite` and the test fixture.

2. **Open in Xcode 15+**
   ```bash
   open CangjieKeyboard.xcodeproj
   ```
   - Select both **`CangjieKeyboard`** and **`CangjieKeyboardExtension`** targets under *Signing & Capabilities* and choose your Apple Development Team (update bundle IDs if needed while keeping the extension ID prefixed by the app ID).

3. **Run Unit Tests**
   - In Xcode, open `Packages/CangjieCore/Package.swift` or run:
     ```bash
     swift test --package-path Packages/CangjieCore
     ```

4. **Install & Enable on iPhone / Simulator**
   - Build & Run the **`CangjieKeyboard`** scheme on your iPhone or iOS Simulator.
   - On iPhone, go to **Settings → General → Keyboard → Keyboards → Add New Keyboard… → 倉頡拆碼**.
   - Return to the Companion App's **練習區** tab (or open Notes / WhatsApp), tap the Globe key `🌐` to switch to **倉頡拆碼**, and start typing English letters (`e t c u` → `港`).
