# ⌨️ Keylogger (Educational)

A simple keylogger written in **C** for Windows, built to learn how keyboard input hooking works at a low level.

> ⚠️ **Educational / authorized use only.** This project exists to understand how input-capturing malware works so it can be *detected and defended against*. Only run it on a machine you own or have explicit written permission to test. Using it to capture other people's keystrokes without consent is illegal in most places. You are responsible for how you use it.

## What it does

- Polls keyboard state using the Windows API (`GetAsyncKeyState`)
- Writes captured keys to a local `key.txt` file
- Runs as a console program you start and stop yourself

## Controls

- Press **F1** or **ESC** to stop the program
- `key.txt` is created in the same folder as the compiled `.exe`

## Build

With GCC (e.g. MinGW / MSYS2):

```bash
gcc Code -o keylogger.exe
```

Then run `keylogger.exe` from a folder you own.

## What it teaches

- The Windows input API
- File I/O in C
- Why endpoint protection flags this kind of behaviour — and how defenders spot it

## License

[MIT](LICENSE)
