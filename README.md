# Windows troubleshooting

This repository tracks troubleshooting notes for a Windows 11 startup/restart issue on an Acer Nitro V15.

## Current symptom

After a cold power-on, the Acer logo appears, the Windows loading spinner runs briefly, and the laptop restarts. Windows then enters Automatic Repair. Choosing **Continue to Windows 11** usually allows Windows to start. A normal restart from within Windows usually works.

The issue reportedly persisted after a clean Windows reinstall and began before any Chris Titus Tech / WinUtil tweaks.

## Device overview

- Laptop: Acer Nitro V15 (ANV15-41)
- CPU: AMD Ryzen 5 7535HS
- GPU: NVIDIA GeForce RTX 3050
- RAM: 16 GB
- Storage: 512 GB NVMe SSD
- OS: Windows 11 Pro

Do not add serial numbers, account identifiers, recovery keys, passwords, or unredacted personal logs to this repository.

## Repository layout

- [Master diagnostic map](diagnostics/MASTER_DIAGNOSTIC_MAP.md) — canonical case history, every check, results, interpretations, pending steps, and rules for future updates
- [diagnostics](diagnostics/README.md) — concise test results and current findings
- [crash-dumps](crash-dumps/README.md) — notes about crash dump analysis (not raw dumps)
- [logs](logs/README.md) — instructions and notes for collected Windows logs

## Current status

No confirmed hardware or software root cause has been identified. The SSD SMART report, Windows Memory Diagnostic, CHKDSK scan, and SFC check did not report errors.

The next planned diagnostic step is to enable Windows Boot Log and inspect `C:\\Windows\\ntbtlog.txt`.

See the individual folders for details.