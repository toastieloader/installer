# Changelog

## 1.0.12

- The window is smaller and plainer: the mark, one folder row, two shortcut
  ticks and the button. The box with three tick rows and the separate close
  button are gone.
- The download shows what it is doing: a real percentage, how many megabytes
  have arrived, the speed and the time left, instead of a bar that only slid
  along for the whole wait.
- Toastie is fetched as a compressed file and unpacked in place, about 40 MB
  instead of 100 MB. A release without that file falls back to the plain one.
- Closing the window during a download cancels it and leaves the window ready
  again, instead of closing over a transfer that kept going.

## 1.0.11

- The loader and the CLI now get a folder each, `loader` and `cli`, inside the
  folder you pick. They used to share one folder, where Windows treated
  `Toastie.exe` and `toastie.exe` as the same file: installing both left only the
  CLI, and the Start menu shortcut opened a program that did nothing.
- A `mods` folder from an older install moves next to the loader, so the mods in
  it keep loading.
- The CLI folder goes on PATH instead of the install folder, and the old entry
  is taken back off.

## 1.0.10

- The install is listed in Settings, Apps, Installed apps as Toastie Loader, so
  its three dots menu can uninstall it.
- Uninstalling asks first, then removes the shortcuts, the PATH entry, the folder
  and the mods, and the entry itself. If the game is running it says to close it
  and keeps the entry so Uninstall can be pressed again.

## 1.0.0

- First release. Installs the newest Toastie into Program Files, adds a Start
  menu shortcut, and offers a desktop shortcut.
- No console window.
