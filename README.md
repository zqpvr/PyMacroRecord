# PyMacroRecord
<div align="center">
  <a href="https://git.zqpvr.net/zqpvr01/PyMacroRecord/releases"><img src="https://git.zqpvr.net/zqpvr01/PyMacroRecord/raw/branch/main/assets/logo.png" alt="pmr logo"></a>
  <p>
    Free. Easy <br>
    Coded with Python, PyMacroRecord is one of the best free macro recorder you will find. <br>
    No <b>ads</b>, no <b>premium</b>, everything <b>FREE</b>
  </p>
  <a href="https://git.zqpvr.net/zqpvr01/PyMacroRecord/releases"><img alt="PyMacroRecord latest release" src="https://img.shields.io/gitea/v/release/zqpvr01/PyMacroRecord?gitea_url=https://git.zqpvr.net&label=Release"/></a>
</div>

> **Note:** This is a fork of [LOUDO2/PyMacroRecord](https://github.com/LOUDO2/PyMacroRecord), maintained on Forgejo.

# Overview
PyMacroRecord works with a GUI made using tkinter, making it easier for users to interact with it.

<img src="https://git.zqpvr.net/zqpvr01/PyMacroRecord/raw/branch/main/assets/gui.png" alt="image">

# Features
- Very easy to use
- Free, with no limitations or "premium" purchases
- Infinite repeat
- Adjustable playback speed
- Custom interval between repeats
- Run for a set duration
- Scheduled playback
- Save, load, and share macros
- Universal macro files (JSON)
- After-playback options (e.g., standby or shut down computer)
- Choose what to record: mouse movement, clicks, and keyboard input
- Smooth mouse movement recording
- Custom hotkeys to start and stop recording and playback

# How does this work?
To start recording, you simply have to press the red button.
From there, you can move your mouse, click, and type on your keyboard, and everything will be recorded. (You can choose what will be recorded.)

Then, to stop the recording, you simply click on the black square.
To play a recording, you just need to click on the green play icon.
And to stop the playback, press the `f3` key (By default).

# Showcase

## Windows

<video src="https://git.zqpvr.net/zqpvr01/PyMacroRecord/raw/branch/main/assets/windows.mp4" controls width="100%"></video>

## Linux

<video src="https://git.zqpvr.net/zqpvr01/PyMacroRecord/raw/branch/main/assets/linux.mp4" controls width="100%"></video>

# For bug reports or update requests
If you encounter a bug or want to request an update, simply create an issue [here](https://git.zqpvr.net/zqpvr01/PyMacroRecord/issues)

# Running from source

- First, install [Python](https://www.python.org/downloads/)
- Download the last source code release [here](https://git.zqpvr.net/zqpvr01/PyMacroRecord/releases)
- Extract it wherever you want.
- Open the terminal and type `cd <PATH TO SOFTWARE FOLDER>`
- Install dependencies:
  ```bash
  pip3 install -r requirements.txt
  ```
- On **Linux**, you might need to install Tkinter manually: `sudo apt install python3-tk` (or equivalent for your distro)
- On **Linux**, the app requires an **X11** session. Wayland is not supported.
- Run:
  ```bash
  cd src && python3 main.py
  ```

# Build

The project uses **cx_Freeze** to build the application.

## Linux (AppImage)

Requirements: `cx_Freeze`, `imagemagick` (`convert`), `curl`

```bash
./build.sh
```

This will produce a `PyMacroRecord-x86_64.AppImage` (or the current arch) in the project root.

> **Note:** The AppImage runs in X11 mode only. Wayland is not supported.

## Windows

### Folder
Requirements: `cx_Freeze`

```bash
python setup_cx.py build
```

The output will be in the `build/` directory.

### Portable
Requirements: `PyInstaller`

Run
```bash
build.bat
```

The output will be in the `dist/` directory.

# License

This program is under [GNU General Public License v3.0](https://git.zqpvr.net/zqpvr01/PyMacroRecord/src/branch/main/LICENSE.md)

# Special Thanks

- <a href="https://github.com/LOUDO2/PyMacroRecord">LOUDO2</a>, for creating the project.
- Fooinys, who playtested my program.
- <a href="https://github.com/Lenochxd">Lenoch</a>, for code enhancement.
- <a href="https://github.com/takiem">Takiem</a> for the Italian and Brazilian-Portuguese translation.
- <a href="https://github.com/DennyClarkson">DennyClarkson</a> for the Chinese-Simplified translation.
- <a href="https://github.com/SerdarSaglam">SerdarSaglam</a> for the Turkish translation.
- <a href="https://github.com/superstes">superstes</a> for the German translation.
- <a href="https://github.com/SqlWaldorf">SqlWaldorf</a> for the Dutch translation.
- <a href="https://github.com/jorge-sepulveda">jorge-sepulveda</a> for the Spanish translation.
- <a href="https://github.com/expp121">expp121</a> for the Bulgarian translation
- <a href="https://github.com/DvaMishkiLapa">DvaMishkiLapa</a> for the Russian translation.
- <a href="https://github.com/sjw1980">sjw1980</a> for the Korean translation.
- <a href="https://github.com/Mineeagle">Mineeagle</a> for the Esperanto translation.