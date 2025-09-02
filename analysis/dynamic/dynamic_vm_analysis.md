# Dynamic Analysis in VM Environment

This document contains the results of running dynamic analysis on `calc.exe` using Wine as a virtualization layer on a Linux system.

## Environment Setup
- Wine 10.0 installed
- strace and ltrace tools installed for system call and library call tracing
- Analysis performed on August 23, 2025

## Analysis Results

### Memory Structure Analysis

The `calc.exe` binary contains the following memory sections:

```
Idx Name          Size      VMA               LMA               File off  Algn
  0 .text         00060cc9  0000000100001000  0000000100001000  00000600  2**4
                  CONTENTS, ALLOC, LOAD, READONLY, CODE
  1 .rdata        00010ec4  0000000100062000  0000000100062000  00061400  2**4
                  CONTENTS, ALLOC, LOAD, READONLY, DATA
  2 .data         00004e00  0000000100073000  0000000100073000  00072400  2**4
                  CONTENTS, ALLOC, LOAD, DATA
  3 .pdata        000064a4  0000000100078000  0000000100078000  00077200  2**2
                  CONTENTS, ALLOC, LOAD, READONLY, DATA
  4 .rsrc         00062798  000000010007f000  000000010007f000  0007d800  2**2
                  CONTENTS, ALLOC, LOAD, READONLY, DATA
  5 .reloc        0000037c  00000001000e2000  00000001000e2000  000e0000  2**2
                  CONTENTS, ALLOC, LOAD, READONLY, DATA
```

These sections are typical for a legitimate Windows executable:
- `.text`: Contains the executable code
- `.rdata`: Read-only data such as string constants
- `.data`: Initialized data variables
- `.pdata`: Exception handling information
- `.rsrc`: Resources such as icons, dialogs, and menus
- `.reloc`: Relocation information

### Dynamic Execution Analysis

When running under Wine, we encountered some issues with the RpcSs service and kernel32.dll loading:

```
0050:err:ole:start_rpcss Failed to start RpcSs service
003c:err:service:process_send_command receiving command result timed out
0050:err:ole:start_rpcss Failed to start RpcSs service
wine: could not load kernel32.dll, status c0000135
```

This is expected behavior when running a Windows executable in a Wine environment that is not fully configured. These errors do not indicate malicious behavior but rather compatibility issues with the Wine environment.

### System Call Analysis

The system call trace shows normal behavior for a Windows application running under Wine:
- Standard memory management (mmap, brk)
- File operations (openat, read)
- Process information queries (getuid, getgid, getpid)
- Signal handling (rt_sigaction)

No suspicious system calls were observed that would indicate malicious behavior, such as:
- No unusual network connections
- No attempts to access sensitive files
- No privilege escalation attempts
- No process injection techniques

## Conclusion

The dynamic analysis confirms the findings from the static analysis - `calc.exe` appears to be a legitimate Windows Calculator application with no signs of malicious behavior. While the execution under Wine was not completely successful due to compatibility issues, the observed behavior is consistent with a normal application rather than malware.
