# SDODS Scoop bucket

```powershell
scoop bucket add sdods https://github.com/YarlisAISolutions/scoop-sdods
```

```powershell
scoop install sdods
```

Installs the **SDODS desktop app** — BDD test automation for UI, API and hybrid flows,
<https://sdods.com>. For the command line on Windows, use npm (`npm install -g @sdods/cli`) or the
PowerShell installer at <https://sdods.com/install>.

## This repository holds the manifest only

`bucket/sdods.json` is generated in the SDODS repository by `scripts/sync-channels.ts`, which
computes each SHA-256 from the release installer it downloads, never from a transcribed checksum.
Do not edit it here — a hand-edited manifest is one that drifts from the release it claims to
install.
