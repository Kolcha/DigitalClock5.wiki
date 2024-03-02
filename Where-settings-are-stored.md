Sometimes it may be required to reset the settings, it is very easy to achieve when the settings storage location is known, so all possible places (platform-specific) where my app can store its settings are listed below.

It is completely safe to remove single variables or the whole content, in such cases app will just start with defaults for missing variables. The only thing worth mentioning - the app must be not running when you try to delete these settings.

### Windows

Windows case is a bit special, as two kinds of apps are provided: installer and portable. Everything is clear with the portable version - settings are stored in the app folder in a file called `settings.ini` (plain text file).

The installer-based version uses a system-default way for storing app settings - Windows Registry. All app settings are stored under this key:

```
HKEY_CURRENT_USER\SOFTWARE\NickKorotysh\DigitalClockNext
```

Please note, that there are also a few more extra values created by the installer under this key, but this is not a big deal if they are deleted.

### macOS

On macOS my app uses only the system-default way for storing app settings - everything is stored in the .plist file at the standard place:

```
~/Library/Preferences/com.github.kolcha.DigitalClockNext.plist
```

Please note, that the file is binary, also it contains some additional data (written by macOS itself). If you would like to edit (or just view) it, you can use the `defaults` command (see `man defaults` for details). Deleting the file is completely safe, but user logout (or system restart) may be required for changes to take effect - it seems macOS caches these files and does not track their manual changes). Changes made using the `defaults` command take effect immediately.

### Linux

Here app also uses the system-default way - settings are stored as plain text document under the .config directory in your "home":

```
~/.config/NickKorotysh/DigitalClockNext.conf
```

Please note, even if the file is a plain text document, it is barely readable, it is not intended to manually edit it (but some variables definitely can be changed manually).
