# LiveTranslateOverlay (WinUI 3 Starter)

This is a Windows app starter for a **live translation overlay**:

- Pick a window (OBS-style).
- Place a transparent, click-through overlay over it.
- Overlay renders placeholder “translated” text boxes.
- Ready to be extended with OCR + translation APIs.

---

## 🚀 Getting Started

### Requirements
- Windows 10 20H1 (19041) or newer
- [Visual Studio 2022](https://visualstudio.microsoft.com/) with:
  - **.NET Desktop Development**
  - **Desktop development with C++**
  - **Windows App SDK workload**
- [.NET 8 SDK](https://dotnet.microsoft.com/download)

### Build & Run
1. Clone repo
   ```bash
   git clone <your_repo_url>
   cd LiveTranslateOverlay
   ```
2. Open `LiveTranslateOverlay.sln` in Visual Studio.
3. Build and run.
4. In the app:
   - Click **Pick Window** → choose a window or display.
   - Click **Start Overlay** → overlay aligns to that window.
   - You’ll see three dummy “translated lines”.

---

## 🛠 Next Steps
- Add Windows Graphics Capture loop to grab frames.
- Run OCR on subtitle/text regions.
- Call translation API (DeepL/Google/Azure).
- Replace `RenderPlaceholders()` with dynamic overlay drawing.

---

## 📜 License
MIT
