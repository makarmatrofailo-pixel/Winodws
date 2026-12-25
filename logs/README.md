# Windows logs

This folder is reserved for carefully redacted diagnostic notes.

## Planned collection

- Windows Boot Log: `C:\\Windows\\ntbtlog.txt`
- Relevant System event entries around the failed startup
- Relevant Kernel-Boot and Startup Repair event details

## Before sharing

This repository is public. Review and redact logs before uploading them. Never upload:

- BitLocker recovery keys
- Passwords, access tokens, or session cookies
- Serial numbers or device identifiers that are not needed
- Personal file paths, usernames, email addresses, or unrelated event data
- Raw memory dumps

Prefer short, relevant excerpts with timestamps and event IDs.