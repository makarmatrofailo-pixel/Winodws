# Crash dump analysis notes

Raw dump files are intentionally not stored in this public repository.

## Findings recorded so far

### CRITICAL_PROCESS_DIED (0xEF)

- Process reported: `svchost.exe`
- No specific faulty driver was identified.
- The available evidence does not establish a root cause.

### PAGE_FAULT_IN_NONPAGED_AREA (0x50)

- Process reported: `dwm.exe`
- Analysis involved `dxgkrnl.sys` (DirectX Graphics Kernel).
- The stack passed through the Windows graphics subsystem.
- NVIDIA kernel driver `nvlddmkm.sys` was present.
- This makes the graphics stack a possible area for further investigation, but does not prove that the NVIDIA driver or GPU is defective.

## Caution

A crash dump is a diagnostic artifact and may contain sensitive information. Do not commit raw `.dmp` files or unredacted debugger output to a public repository.