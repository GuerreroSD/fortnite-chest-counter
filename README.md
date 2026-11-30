# Fortnite Chest Counter

Automatic counter for the chests you open in Fortnite. It works **by watching the screen**: it doesn't read the game's memory, inject anything or touch any Fortnite files. A small floating window shows the chests opened this match and your all-time total, and it opens on its own every time you launch the game.

> The app's interface is in Spanish ("Total histórico" = all-time total).

## Yes, you can get the token!

![Pirate Shop Access token found while using the counter](images/token.png)

After **4113 chests** (230 in this last match) it finally dropped: **YOU FOUND PIRATE SHOP ACCESS**. The counter in the top-left corner kept track of every single one.

If you're hunting for the token and you've already lost count of how many chests you've opened, don't give up. It's pure luck and it can take a long time, but it does drop. Keep opening chests, yours is coming too. 🏴‍☠️

## Features

- **Automatic detection** of the chest prompt ("E SEARCH") using image recognition (OpenCV).
- **Opens and closes by itself** together with Fortnite.
- **Starts with Windows** with no delay (scheduled task at logon).
- **Match counter and all-time total**, saved between sessions.
- **OBS-friendly**: writes `cofres.txt` with the text `Cofres: N`, so you can show it on stream with a text source.
- **Floating window**: semi-transparent, always on top and draggable.

## Installation

### Option A: Executable (no Python needed)

1. Download **[ContadorCofres-v1.0.0-windows.zip](https://github.com/GuerreroSD/fortnite-chest-counter/releases/latest)** and extract it anywhere you like (or build it yourself, see [Building](#building)).
2. Double-click `ContadorCofres.exe` **just once**.
3. A *"¡Listo!"* ("Done!") message appears. From then on the counter opens by itself every time you launch Fortnite, even after restarting your PC.

> If Windows shows "Windows protected your PC", click **More info → Run anyway** (the program isn't digitally signed).
> If Windows Defender deletes it (a common PyInstaller false positive), add the `ContadorCofres` folder as an exclusion in *Windows Security → Virus & threat protection → Exclusions*.

### Option B: From source with Python

```bash
pip install -r requirements.txt
python app.py
```

## First run: calibration

1. In Fortnite, walk up to a **closed chest** until the prompt to open it appears.
2. Press **F6**: the screen freezes.
3. Drag a tight rectangle over **"E SEARCH"** (just the text, not the chest). If your game is in another language, select that prompt instead (for example "E ABRIR" in Spanish).

The calibration is saved to `plantilla_cofre.png` and you don't need to repeat it.

> The repository includes a `plantilla_cofre.png` already calibrated for **1920×1080 with the game in English** ("E SEARCH"). If you play with that setup, copy it next to `ContadorCofres.exe` (or leave it next to `app.py` if you use Python) and you can skip calibration. With a different resolution or language, calibrate with F6.

> Run Fortnite in **"Windowed Fullscreen"** mode so the counter window shows on top of the game.

## Controls

| Key | Action |
|---|---|
| **F5** | Pause / resume automatic detection |
| **F6** | Calibrate |
| **F7** | Subtract 1 chest (correction) |
| **F8** | Add 1 chest (manual) |
| **F9** | Reset the match counter |
| **F10** / right-click | Close the counter |
| Drag with the mouse | Move the window |

The small line at the bottom of the window shows the detection status: how closely the screen matches the prompt (0 to 1), whether the prompt is visible and whether **E** was pressed.

## How it works

1. It captures the center of the screen about 15 times per second (`mss`).
2. It keeps only the white pixels (the prompt's letters) and looks for the calibrated template with `cv2.matchTemplate`.
3. If the prompt was visible, you pressed **E** and the prompt disappears within 3 seconds, it counts **+1 chest**.

A background **watcher** checks every 5 seconds whether `FortniteClient-Win64-Shipping*.exe` is running: it opens the counter when you launch the game and closes it when you quit. If the counter crashes, the watcher reopens it (up to 3 times). If you close it with F10, it leaves it closed until your next session.

## Files

| File | Description |
|---|---|
| `app.py` | Entry point of the executable (picks which mode to run) |
| `contador_cofres.py` | Counter window and screen detection |
| `vigilar_fortnite.pyw` | Watcher: detects Fortnite and sets up auto-start |
| `build.bat` | Builds the `ContadorCofres/` folder with the executable |
| `plantilla_cofre.png` | Calibration template (1920×1080, English) |

Files the program creates (next to the `.exe`):

| File | Description |
|---|---|
| `cofres_data.json` | All-time total |
| `cofres.txt` | Text for OBS |
| `plantilla_cofre.png` | Calibration |
| `vigilante.log` / `contador_error.log` | Logs for troubleshooting |

## Command-line options

```text
ContadorCofres.exe                 Opens the counter (the first time, it also sets up auto-start)
ContadorCofres.exe --probar        Diagnostics
ContadorCofres.exe --instalar      Forces the auto-start setup
ContadorCofres.exe --desinstalar   Removes auto-start
```

The program folder also contains `Diagnostico.bat` (diagnostics) and `Quitar de inicio.bat` (remove from startup).

## Building

Requires Python 3.11+ on Windows:

```bash
pip install -r requirements.txt pyinstaller
build.bat
```

The result goes to `ContadorCofres/`. You can move that folder anywhere; after moving it, open the `.exe` once to update auto-start.

## Settings

At the top of `contador_cofres.py` you can change:

| Variable | Default | Description |
|---|---|---|
| `TECLA_INTERACTUAR` | `"e"` | Key used to open chests |
| `UMBRAL` | `0.80` | Minimum match score to consider the prompt visible |
| `FPS` | `15` | Captures per second |
| `ESCALA` | `1.0` | Lower it to `0.5` if your PC is slow |
| `REQUERIR_TECLA` | `True` | `False` to play with a controller (counts when the prompt disappears) |
| `MONITOR` | `1` | Monitor the game is on |

## Uninstall

1. Run `Quitar de inicio.bat` (or `ContadorCofres.exe --desinstalar`).
2. Delete the `ContadorCofres` folder.

## Disclaimer

Personal project, not affiliated with Epic Games. It only captures the screen and listens to the keyboard, just like recording or streaming software. Use it at your own risk.
