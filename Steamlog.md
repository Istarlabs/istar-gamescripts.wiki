# steamlog

A Proton log without the Wine noise.

Proton writes `~/steam-<gameid>.log` when the game's launch options contain `PROTON_LOG=1 %command%`. Hundreds of
thousands of lines, nearly all exception tracing.

```bash
istar-gamescripts steamlog                    # the newest ~/steam-*.log
istar-gamescripts steamlog --grep "net|dns|http"
```

It does **not** show network traffic - Wine only sees what a game prints for a debugger. A launcher's own logs are the
better source, and they live in the prefix ([[prefix|Prefix]]).
