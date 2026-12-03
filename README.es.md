[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | **🇪🇸 Español** | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Denoise

![Denoise: audio ruidoso dentro, WAV limpio fuera](docs/screenshot-denoise-es.png)

![Demo Denoise: importa, graves y zumbido, compara, exporta — paso a paso](docs/demo-denoise-es.gif)

Web app, tu **banco de limpieza de audio local**: importa un audio, elige un preset (voz limpia, exteriores, zumbido), compara A/B, ajusta cortes, zumbido y volumen, exporta un WAV limpio. Todo corre en tu dispositivo. Funciona en **Mac, PC, iOS y Android**. ★ BoduareLabs ©.

## Funciones

- 🎚️ Presets + controles: corte de graves/agudos, notch 50Hz, volumen
- 🆚 Escucha A/B original vs limpio, WAV renderizado offline (16-bit)
- 💾 Los trabajos guardan ajustes (el audio se re-enlaza, nunca se guarda), CSV, búsqueda
- 🌐 5 idiomas de interfaz, cero dependencias, instalable, 100% sin conexión

## Inicio rápido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Denoise.git
cd BoduareLabs-NEW-Denoise
```

1. Abre `index.html` (o `python3 server.py`).
2. + Banco: importa el audio, elige preset, compara.
3. Guarda el trabajo, Exporta WAV.

## Privacidad

Todo queda en tu dispositivo (localStorage para ajustes; el audio nunca se sube ni se guarda). La documentación interna está en italiano.

## Monterey en Mac Pro 2013 (Trashcan): TIPS y SOLUCIONES

Pensado para este Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon de 6 núcleos, 64 GB de RAM, doble AMD FirePro D500 — con macOS Monterey (12.x)**, el último macOS oficial para esta máquina. Catalina sigue siendo compatible: abajo hay notas adicionales para Monterey.

- **Navegador**: en Monterey usa Chrome o Firefox actualizados (Safari 16 vale para lo básico; micrófono y dictado van mejor en Chrome). Todo corre en local: abre `index.html` o `python3 server.py 808X` y ve a http://localhost:808X.
- **Micrófono**: concédelo al navegador en Ajustes del Sistema → Privacidad y Seguridad; el dictado usa la voz integrada del navegador.
- **Instalable y offline**: en iPhone/Android Compartir → Añadir a inicio; en Mac/PC funciona como página offline. Sin cuenta, sin nube.
- **WORKAROUND puertos**: si el puerto está ocupado cámbialo (`python3 server.py 8085`) o cierra la otra app — el Trashcan Pack usa 8081–8098.

## Licencia

**MIT © 2026 BoduareLabs** — texto completo en [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
