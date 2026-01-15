# Fees Management System (Python)

This repository contains a small Tkinter-based Fees Management GUI. The main entry point is `index.py`.

## How to run (Windows, PowerShell)

1. Install Python 3.x if it's not already installed:
   - Download from https://www.python.org/downloads/ and run the installer.
   - IMPORTANT: During installation, check "Add Python to PATH".

2. Verify Python is available in PowerShell:

```powershell
python --version
# or
py --version
```

3. From the project folder, run:

```powershell
python "index.py"
```

4. The GUI is interactive (Tkinter). Use the login window:
   - Username: `TBG`
   - Password: `tbg@123`

## Troubleshooting

- If you see: "Python was not found; run without arguments to install from the Microsoft Store" — install Python and ensure "Add Python to PATH" is checked.
- If `python` is not recognized but `py` is available, use `py index.py`.
- If the GUI doesn't appear, check for crash tracebacks by running the command in a terminal and capturing stdout/stderr.

## Quick launcher and VS Code tasks

I added a small PowerShell launcher and VS Code configuration to make running the project easier from this workspace:

- `run_index.ps1` — tries `py -3` then `python` and runs `index.py` if one is available.
- `.vscode/launch.json` — a debug configuration to run `index.py` from VS Code (requires the Python extension).
- `.vscode/tasks.json` — a task that runs the PowerShell launcher.

Usage (from project folder in PowerShell):

```powershell
# try the launcher
powershell -NoProfile -ExecutionPolicy Bypass -File "run_index.ps1"

# or run index.py directly if python is on PATH
python "index.py"
```

If you want, I can also add a small `run.bat` or help you configure the Python interpreter in VS Code.
