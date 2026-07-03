# Typst standalone EXE (Windows x64)

Fertige `typst.exe` (aus offiziellem Typst Release) für Windows x64 (ohne Cargo/Rust auf dem Zielsystem nötig).

## Enthalten
- `typst.exe`

- `SHA256SUMS.txt`
- `LICENSE`, `NOTICE`

## Version
- Typst: `v0.15.0`
- Quelle: https://github.com/typst/typst/releases/tag/v0.15.0
- Download-Asset: typst-x86_64-pc-windows-msvc.zip

## Nutzung
```powershell
./typst.exe compile input.typ output.pdf
```

## Hash prüfen (PowerShell)
```powershell
Get-FileHash .\typst.exe -Algorithm SHA256
```
Mit `SHA256SUMS.txt` vergleichen.
