# Building from Source

## Requirements

- Python 3.10 or newer
- PySide6
- cryptography
- py7zr
- zstandard
- PyInstaller for native executable builds

## Run from source

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install -e ".[dev]"
kwi-explorer
```

On Windows:

```powershell
py -3 -m venv .venv
.venv\Scripts\python.exe -m pip install -e ".[dev]"
.venv\Scripts\kwi-explorer.exe
```

## Linux executable

```bash
./build-linux.sh
```

Output: `dist/linux/UniversalFirmwareExplorer`

## Windows executable

Run from PowerShell:

```powershell
.\build-windows.ps1
```

Output: `dist\windows\UniversalFirmwareExplorer.exe`
