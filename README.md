# Simple Keylogger

## What it does
Records keystrokes to a local `keylog.txt` file.
Each session is timestamped. Special keys (Enter, Backspace, etc.) are labeled.
Buffer flushes every 10 keypresses and on exit, so minimal data is lost on crashes.

## Requirements
```
pip install pynput
```

## How to run
```
python keylogger.py
```

## Stopping
Press **ESC** while the logger is active, or Ctrl+C in the terminal.

## Ethical notice
> This tool is strictly for **educational purposes** or use on systems you own.
> Deploying a keylogger on someone else's device without explicit consent is
> **illegal** under computer fraud laws in most jurisdictions.
> Prodigy Infotech requires this task to understand how keyloggers work
> from a defensive security perspective.

## File structure
```
task04_keylogger/
├── keylogger.py    ← main script
└── keylog.txt      ← created automatically when logging starts
```
