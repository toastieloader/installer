<p align="center"><img src="assets/toastie-320.png" alt="Toastie" width="150"></p>

# Toastie installer

The setup program for Toastie, the mod loader for Toast Flipper.

[Download ToastieSetup.exe](../../releases/latest), run it, and press Install.
That is the whole thing.

## What it does

1. Downloads the newest `Toastie.exe` from the [loader releases](https://github.com/toastieloader/toastie/releases).
2. Puts it in `%LOCALAPPDATA%\Toastie\loader`, inside your own user folder, with
   a `mods` folder next to it. Nothing asks for an administrator password.
3. Creates a shortcut in your Start menu called Toastie. There is a tick box for
   a desktop shortcut as well.
4. The CLI tick box downloads `toastie.exe` into `%LOCALAPPDATA%\Toastie\cli` and
   puts that folder on your PATH.

The two exes have names that differ only in case, so Windows would treat them as
one file if they shared a folder: the CLI would write over the loader. Each one
has a folder of its own for that reason.

The window is the installer.

## Removing it

Open Settings, go to Apps, Installed apps, find **Toastie Loader**, click the
three dots and choose Uninstall. It asks first, then removes the shortcuts, the
PATH entry, the folder and the mods inside it, and its own entry in the list.

The game itself was never touched.

## If something fails

The installer writes what it did to `%TEMP%\toastie-installer.log`. A failed
download usually means the network blocked github.com, and it can be tried again
straight away.

## Licence

Closed source, free to use. See [LICENSE](LICENSE).
