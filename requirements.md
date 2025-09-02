# Requirements for calc.exe Analysis

## Tools
- binutils (objdump, readelf, strings)
- radare2 (or rizin)
- strace
- ltrace
- Volatility3
- Cuckoo Sandbox (headless mode)

## Environment
- Linux analysis VM (Debian/Kali/Ubuntu)
- Windows memory image (if memory forensics required)
- Python 3.8+ for volatility & cuckoo
- Isolated network environment (sandbox)

## Notes
- All commands should be run in terminal (no GUI).
- Ensure sandbox VM is reverted to snapshot before each cuckoo run.
- Redirect logs to files for later review.
