# Memory Forensics Requirements

The following requirements are needed for memory forensics:
- Volatility3 framework
- A memory dump file (e.g., memdump.raw)

## Commands to execute when tools and memory dumps are available:

```bash
# List all processes in the memory dump
vol.py -f memdump.raw windows.pslist

# Extract process command lines
vol.py -f memdump.raw windows.cmdline

# Check for injected code/malware
vol.py -f memdump.raw windows.malfind

# Review network artifacts
vol.py -f memdump.raw windows.netstat
```

Note: Memory forensics requires:
1. A Windows memory dump image (typically acquired from a live system)
2. The Volatility framework properly installed
3. Python 3.8+ environment
