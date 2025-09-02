# Memory Forensics Analysis of calc.exe

## Memory Acquisition Tools
- DumpIt (Windows)
- FTK Imager (Windows)
- LiME (Linux Memory Extractor)
- win32dd/win64dd
- Memory acquisition through virtualization snapshots

## Memory Dump Analysis

### Volatility Commands and Expected Outputs

#### Process Listing and Analysis
```bash
# List all processes in the memory dump
vol.py -f memdump.raw windows.pslist
# Expected output: List of all processes including calc.exe with PID, PPID, start time

# List process tree to understand parent-child relationships
vol.py -f memdump.raw windows.pstree
# Expected output: Hierarchical view showing which process launched calc.exe

# List processes with hidden/unlinked properties (potential malware)
vol.py -f memdump.raw windows.pslist --physical
vol.py -f memdump.raw windows.psscan
# Expected output: May reveal hidden processes not shown in regular pslist
```

#### Command Line Information
```bash
# Extract command line arguments
vol.py -f memdump.raw windows.cmdline
# Expected output: Command line used to launch calc.exe and other processes

# Retrieve environment variables
vol.py -f memdump.raw windows.envars --pid <calc_pid>
# Expected output: Environment variables set for the calc.exe process
```

#### Memory and Code Injection Detection
```bash
# Detect injected code/malware
vol.py -f memdump.raw windows.malfind
# Expected output: Suspicious memory regions with potential code injection

# Dump suspicious sections for further analysis
vol.py -f memdump.raw windows.malfind --dump
# Expected output: Creates files containing suspicious memory sections

# Scan for malicious code patterns
vol.py -f memdump.raw yarascan --yara-rules="malicious_pattern"
# Expected output: Memory regions matching specific malicious patterns
```

#### Network Artifacts
```bash
# Network connections
vol.py -f memdump.raw windows.netstat
# Expected output: Active/recent network connections established by processes

# Network artifact scanning
vol.py -f memdump.raw windows.netscan
# Expected output: Comprehensive view of network artifacts in memory
```

#### Advanced Analysis
```bash
# Analyze loaded DLLs
vol.py -f memdump.raw windows.dlllist --pid <calc_pid>
# Expected output: List of DLLs loaded by calc.exe

# Extract memory-resident files
vol.py -f memdump.raw windows.filescan
vol.py -f memdump.raw windows.dumpfiles --physaddr <addr>
# Expected output: Files cached in memory and extraction of specific files

# Check for API hooks
vol.py -f memdump.raw windows.apihooks
# Expected output: Any API hooks that might indicate malicious activity
```

## Analysis Methodology
1. Acquire memory dump using appropriate tools
2. Identify calc.exe process in the memory dump
3. Analyze process details, loaded modules, and execution context
4. Check for signs of code injection or manipulation
5. Examine network connections established by the process
6. Look for unexpected behavior or suspicious patterns
7. Dump suspicious memory regions for further analysis
8. Correlate findings with static analysis results

## Key Indicators of Malicious Activity
- Unexpected DLLs loaded by calc.exe
- Evidence of code injection into or from calc.exe
- Unusual memory permissions or allocations
- Network connections established by calc.exe
- Suspicious parent-child process relationships
- Hidden or obfuscated process artifacts
