# Diagnostics

## Completed checks

| Check | Result | Notes |
|---|---|---|
| CrystalDiskInfo | Good, 99% health | Critical Warning = 0; Media/Data Integrity Errors = 0; Percentage Used = 1%; temperature about 35 °C |
| Windows Memory Diagnostic | Pass | 0 bad pages reported |
| `chkdsk C: /scan` | No problems found | No bad sectors reported by this scan |
| `sfc /scannow` | No integrity violations | Protected system files passed |
| WHEA-Logger | No events found | No WHEA events were found in the checked log |

## Important interpretation

These results are reassuring but do not prove that every hardware component is fault-free. There is currently no sufficient evidence to recommend replacing the SSD or RAM.

## Pending

- Enable Windows Boot Log using `msconfig` → Boot → Boot log.
- After the next affected boot, inspect `C:\\Windows\\ntbtlog.txt`.
- Treat individual "Did not load driver" lines cautiously; they are not automatically errors.