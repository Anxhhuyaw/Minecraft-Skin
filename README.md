<div align="center">

# Minecraft Skin Studio — 2026 Edition

**Turn any real-world photo into a shaded, NameMC-style Minecraft skin powered by Gemini AI.**

![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-1EA6B8?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.12+-2E9E47?style=for-the-badge)
![Powered by](https://img.shields.io/badge/Powered%20By-Gemini%20AI-7A52C7?style=for-the-badge)
![Minecraft](https://img.shields.io/badge/Minecraft-Java%20%26%20Bedrock-39B555?style=for-the-badge)

</div>

---

## ✨ Overview

**Minecraft Skin Studio** is a standalone Windows desktop app wrapped in a **2026 Minecraft Ore UI Dark + Vibrant Visuals** interface. Upload a photo, pick a skin direction and arm rig, and Gemini Vision analyzes the person's hair, skin tone, eyes, outfit, and accessories—feeding a structured blueprint into a custom 7-stop hue-shifted pixel-art renderer that outputs a ready-to-use `.png` Minecraft skin with full 3D outer layers.

> **Bring Your Own Key (BYOK):** The app connects directly to Google's Gemini API using your own free or paid API key. Your key stays strictly on your PC inside `mc_skin_config.json` and is never sent anywhere else.

---

## 🚀 Features

| Feature | Details |
| :--- | :--- |
| **🎨 7-Stop Hue-Shifted Shading** | Custom `Ramp7` shading engine lifts pure blacks into sculpted obsidian-charcoal and shades whites with cool-silver tones so hair tufts, folds, and seams stay readable. |
| **🤖 Photo-to-Blueprint AI** | Uses Gemini Vision (`google-genai`) to extract natural hair volume, bangs, eye style, headwear, layered jackets/hoodies, bottoms, shoes, and wrist accessories—with an AI summary readout. |
| **🧑‍🎨 6 Curated Styles** | `NameMC Aesthetic (2026)` · `Streetwear / Hoodie` · `Dark Tech / Cyber` · `Anime / Sparkle` · `PvP / Minimalist` · `Faithful / Modern` |
| **🧍 Dual Arm Rigs** | Supports both **Slim (Alex - 3px)** and **Classic (Steve - 4px)** Minecraft UV layouts. |
| **🖼️ 64×64 & 128×128 HD Export** | Export crisp **64×64** skins for Java & Bedrock, or **128×128 HD** skins with sub-pixel eyes, catchlights, thin drawstrings, zipper teeth, silky hair shimmer, and crossed shoelaces. |
| **🧊 Live Multi-View Preview** | Switch between **3D View** (angled walking pose with outer layers), **Front & Back**, **Side Views**, and raw **UV Map**, plus a live **3D Layer ON/OFF** toggle and extracted hex color swatches. |
| **⚡ Smart Model Auto-Discovery** | Automatically calls `models.list()` to pick the fastest active Gemini model available on your key (starting with `gemini-3.5-flash-lite`) with 8s connection / 45s generation timeouts, fallbacks, and a **Cancel** button. |
| **🌌 2026 Ore UI Interface** | Procedural twilight voxel sunset backdrop, beveled 3D Ore UI buttons, photo thumbnail slot, and a dark modern launcher hub. |

---

## 🧭 App Flow

1. **API Key Screen** — Paste your Gemini API key (with **Show / Hide** toggle), verify connectivity, and save locally to `mc_skin_config.json`.
2. **Home Hub** — Choose **Photo into Skin** (available now) or preview **Convert Locations into Minecraft World** (coming soon).
3. **Photo into Skin Studio** —
   - **01 · Upload Person Photo** (`PNG`, `JPG`, `JPEG`, or `WEBP`)
   - **02 · Choose Style** (6 modern presets)
   - **03 · Model Rig & HD Skin Format** (`Slim` / `Classic` + `HD Skin` switch)
   - Click **Generate Skin**, inspect **3D View / Front & Back / Side Views / UV Map**, then hit **Download Skin (.PNG)** to save `minecraft_skin_2026.png`.

---

## 📥 Download & Run (Windows `.exe`)

No Python installation is required to run the packaged release.

1. Open the **Releases** section of this GitHub repository.
2. Download `MinecraftSkinStudio.exe`.
3. Double-click `MinecraftSkinStudio.exe` to launch.
4. Enter your Gemini API key from **Google AI Studio** and click **Continue to Studio**.

> **Windows SmartScreen Note:** Because `MinecraftSkinStudio.exe` is an unsigned indie build, Windows SmartScreen may show *"Windows protected your PC"* on first launch. Click **More info → Run anyway** if you downloaded it directly from this repository's Releases page.

---

## 🎮 Uploading Your Skin to Minecraft

* **Minecraft Java Edition (Official Launcher / Fabric / Modded Launchers):** Turn **HD Skin OFF** before generating to export a **64×64** `.png`. In your launcher's **Skins** tab, upload `minecraft_skin_2026.png` and match the arm model you chose (**Slim** or **Classic**).
* **Minecraft Bedrock / Pocket Edition:** Both **64×64** and **128×128 HD** `.png` skins work—toggle **HD Skin ON** for sub-pixel eye, hair, drawstring, and lace details.

---

## 🛠️ Run from Source (Developers)

### Prerequisites
* Windows 10/11 (recommended for `Segoe UI` / `Consolas` UI styling)
* Python **3.12+**
* A valid Gemini API key

### Setup & Launch
```powershell
python -m pip install customtkinter google-genai pillow
python mc_skin_app.py
```

### Build the Standalone `.exe`
```powershell
python -m pip install --upgrade pyinstaller

# Optional: generate the voxel cube .ico icon
python -c "import mc_skin_app; mc_skin_app.make_2026_app_icon(256).save('app_icon.ico', sizes=[(256,256),(128,128),(64,64),(48,48),(32,32),(16,16)])"

# Package into dist\MinecraftSkinStudio.exe
python -m PyInstaller --noconfirm --clean --onefile --noconsole --name "MinecraftSkinStudio" --icon="app_icon.ico" --collect-all customtkinter --collect-data certifi --hidden-import="PIL._tkinter_finder" mc_skin_app.py
```

> If your project lives inside OneDrive and PyInstaller hits a file-lock error on `build\` or `dist\`, pause syncing briefly or build from a local folder outside OneDrive.

---

## 🔧 Troubleshooting

* **Skin looks scrambled in Java Edition launcher:** Check that **HD Skin** is turned **OFF** before generating. Java Edition expects a `64×64` PNG rather than a `128×128` HD PNG.
* **Connection failed / Incorrect API Key:** Confirm you copied the full Gemini API key from Google AI Studio with no extra spaces, and check that your internet connection can reach Google's API endpoints.
* **Model not found (`404`):** The app auto-discovers active models enabled for your API key via `models.list()`, skipping deprecated models. If a temporary error happens during generation, it automatically tries the next fallback model.
* **Slow ping or busy server:** Click **Cancel** to abort a slow connection attempt, or wait a moment and retry if Google's API returns temporary rate limits (`429` / `503`).

---

## 🔒 Privacy & Security

* Your Gemini API key is saved only locally in `mc_skin_config.json` in the same folder as the app.
* Never share or commit `mc_skin_config.json` to GitHub—each user enters their own key on first launch.
* Photos you select are sent solely to the Gemini API using your own key to generate the skin JSON blueprint; the skin image itself is rendered locally on your PC using Pillow.

---

## 🗺️ Roadmap

* [x] Multi-screen 2026 Ore UI Dark + Vibrant Visuals interface
* [x] Fast Gemini model auto-discovery with timeout protection & cancel control
* [x] 7-stop `Ramp7` shading engine, 3D hair tufts, low-eye styles & 6 presets
* [x] Interactive **3D View**, **Front & Back**, **Side Views**, and **UV Map** preview
* [x] Standalone Windows `.exe` packaging via PyInstaller
* [ ] Default HD switch to **OFF (`64×64`)** for instant Java Edition compatibility
* [ ] Manual color-tweaker sliders before downloading
* [ ] **Convert Locations into Minecraft World** mode

---

## 🧰 Built With

* [Python](https://www.python.org/)
* [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter)
* [Google GenAI SDK (`google-genai`)](https://github.com/googleapis/python-genai)
* [Pillow (PIL)](https://python-pillow.org/)
* [PyInstaller](https://pyinstaller.org/)

---

<div align="center">

Made with blocks & pixels by **Ansh Kumar (`@Not4fx`)** · **THE NOT4**

</div>
