<p align="center"><img src="assets/toastie-320.png" alt="Toastie" width="150"></p>

# Toastie installer

The setup program for Toastie, the mod loader for Toast Flipper.

The website, with the mod list and the docs, is at
**[toastieloader.github.io](https://toastieloader.github.io)**.

[Download ToastieSetup.exe](../../releases/latest), run it, and press Install.
That is the whole thing.

## What it does

1. Downloads the newest Toastie from the [loader releases](https://github.com/toastieloader/toastie/releases),
   as the compressed `Toastie.zip` (about 40 MB) rather than the 100 MB exe,
   and unpacks it. A release without the zip is fetched as the plain exe.
2. Puts it in `%LOCALAPPDATA%\Toastie\loader`, inside your own user folder, with
   a `mods` folder next to it. Nothing asks for an administrator password.
3. Creates a shortcut in your Start menu called Toastie. There is a tick box for
   a desktop shortcut as well.

The loader goes in a folder of its own inside `%LOCALAPPDATA%\Toastie`, so a
stray copy of the exe in the install folder is never the one the shortcut opens.

The window is the installer.

## Removing it

Open Settings, go to Apps, Installed apps, find **Toastie Loader**, click the
three dots and choose Uninstall. It asks first, then removes the shortcuts, the
folder and the mods inside it, and its own entry in the list. A `cli` folder put
on PATH by an older build is cleared out as well.

The game itself was never touched.

## If something fails

The installer writes what it did to `%TEMP%\toastie-installer.log`. A failed
download usually means the network blocked github.com, and it can be tried again
straight away.

## Licence

Closed source, free to use. See [LICENSE](LICENSE).
