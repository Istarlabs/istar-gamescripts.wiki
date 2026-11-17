# whereis

Which Steam game a folder belongs to.

```bash
istar-gamescripts whereis "/mnt/games/SteamLibrary/steamapps/common/Some Game"
```

Prints APPID, name, install folder, compatdata path, the Proton version (`config.vdf`) and the launch options
(`shortcuts.vdf` / `localconfig.vdf`). A non-Steam game has no manifest; Steam keeps it in
`userdata/<user>/config/shortcuts.vdf` (binary VDF), and its `appid` there is the compatdata folder name. A folder is
matched against each shortcut's `StartDir` and the folder of its `Exe`. Steam derives that id from Exe and name, so
renaming the shortcut or changing its Exe gives a new id - and a new, empty prefix.
