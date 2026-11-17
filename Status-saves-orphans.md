# status, saves, orphans

A game's setup at a glance, its save folders, and what Steam left behind.

```bash
istar-gamescripts status "/mnt/games/Some Launcher"     # Proton, launch options, PROTON_LOG set?, prefix and shader cache size; GPU, ntsync, free space
istar-gamescripts saves 1234560 --zip ~/Documents/saves  # candidate save folders, newest first; the zip has a MANIFEST.txt with the original paths
istar-gamescripts orphans                                # compatdata/shadercache folders nothing refers to - deletes nothing
```

`saves` lists every folder in the prefix's Documents, Saved Games and AppData plus Steam Cloud's local copy
(`userdata/<user>/<appid>/remote`) - games do not save in the same place, so it does not guess which one is the save.
A game that saves beside its exe is not found.
