**🇬🇧 English** | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Denoise

![Denoise: noisy audio in, clean WAV out](docs/screenshot-denoise-en.png)

![Denoise demo: import, low cut and hum, compare, export — step by step](docs/demo-denoise-en.gif)

Web app, your **local audio cleanup bench**: import any audio, pick a preset (clean voice, outdoors, mains hum), A/B the result, tune low/high cuts, hum removal and volume, export a clean WAV. All processing runs on your device. Runs on **Mac, PC, iOS and Android**. ★ BoduareLabs ©.

## Features

- 🎚️ Presets + sliders: low cut, high cut, 50Hz hum notch, volume
- 🆚 Original vs cleaned A/B playback, offline-rendered WAV export (16-bit)
- 💾 Jobs keep settings (audio is re-linked, never stored), CSV archive, search
- 🌐 5 UI languages, zero dependencies, installable, 100% offline

## Quick start

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Denoise.git
cd BoduareLabs-NEW-Denoise
```

1. Open `index.html` (or `python3 server.py`).
2. + Bench: import audio, pick a preset, compare.
3. Save the job, Export WAV.

## Privacy

Everything stays on your device (localStorage for settings; audio is never uploaded or stored). Internal docs are in Italian.

## License

**MIT © 2026 BoduareLabs** — full text in [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
