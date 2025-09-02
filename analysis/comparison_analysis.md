# Static vs Dynamic Analysis Comparison

This document compares the findings from both static and dynamic analysis of `calc.exe` to provide a comprehensive view of the file's behavior and characteristics.

## Static Analysis Findings

### Binary Structure
- PE (Portable Executable) file format, typical for Windows applications
- Architecture: x86 (32-bit)
- Normal sections (.text, .data, .rdata, .rsrc) with appropriate permissions
- Standard entry point and import table structure
- No signs of packing or obfuscation

### Strings Analysis
- Contains standard Windows API function names
- UI elements related to calculator functionality
- No suspicious URLs, IP addresses, or encoded commands
- No obfuscated strings or encryption artifacts
- No indicators of malicious capability

### Import Table
- Imports typical Windows libraries:
  - kernel32.dll
  - user32.dll
  - gdi32.dll
  - shell32.dll
- All imported functions are consistent with a calculator application
- No suspicious imports like network, registry manipulation, or process injection functions

### Reverse Engineering
- Standard Windows application initialization routine
- UI setup and event handling code
- Calculator computation logic
- No suspicious code blocks, anti-analysis techniques, or covert communication methods

## Dynamic Analysis Findings

### Process Behavior
- Normal process creation through Wine
- Standard library loading sequence
- No unexpected child processes
- No evidence of process injection or code execution in other processes

### File System Activity
- Only accessed required system libraries and Wine components
- No file creation, modification, or deletion operations
- No attempts to access sensitive system files
- No evidence of dropping additional payloads

### Network Activity
- Only local IPC communication using UNIX domain sockets (Wine-related)
- No external network connections attempted
- No DNS lookups
- No data exfiltration attempts

### System Call Patterns
- Standard syscalls for memory allocation, file access, and process management
- No suspicious system calls related to privilege escalation or system manipulation
- No attempts to hide behavior or evade detection

## Correlation of Findings

### Consistent Behaviors
- Both static and dynamic analysis confirm normal calculator application behavior
- Import functions observed in static analysis align with functions called during execution
- No discrepancies between declared and actual functionality
- Resource usage consistent with expected calculator operations

### Limitations of Analysis
- Wine environment limited full Windows behavior observation
- Some Windows-specific API calls failed in Wine environment
- Complete memory forensics analysis was not possible
- Sandbox analysis in a real Windows environment would provide additional context

## Combined Risk Assessment

Based on the correlation between static and dynamic analysis:

1. **Malicious Intent**: None detected
   - No capabilities for data theft, persistence, or system compromise
   - No covert communication channels
   - No suspicious code execution patterns

2. **Application Integrity**: Verified
   - Code and behavior consistent with a legitimate calculator application
   - No hidden functionality discovered
   - No evidence of tampering or modification

3. **Security Implications**: Minimal
   - Does not attempt privileged operations
   - No evidence of exploitative behavior
   - Operates within expected parameters

## Conclusion

The combined static and dynamic analysis findings strongly indicate that `calc.exe` is a legitimate Windows calculator application with no malicious functionality. The behaviors observed during runtime align with expectations based on static analysis of the code and imported functions. No evidence of malicious capabilities, suspicious communications, or system manipulation was found in either analysis approach.

The analysis results are consistent with a standard Windows utility application that performs calculations as its sole purpose, with no additional hidden functionality or security concerns.
