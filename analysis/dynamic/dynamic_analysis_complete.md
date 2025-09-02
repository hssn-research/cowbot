# Dynamic Analysis of calc.exe

## Tools Required
- strace: for system call tracing
- ltrace: for library call tracing
- Wine: to execute Windows binaries on Linux

## Dynamic Analysis Commands

### System Call Tracing
```bash
# Full system call trace with output to file
strace -f -o analysis/dynamic/trace_calc.log wine calc.exe

# Trace only file operations
strace -e open,read,write,close -o analysis/dynamic/io_trace_calc.log wine calc.exe

# Trace network operations
strace -e socket,connect,accept,bind -o analysis/dynamic/network_trace_calc.log wine calc.exe

# Trace process operations
strace -e process -o analysis/dynamic/process_trace_calc.log wine calc.exe
```

### Library Call Tracing
```bash
# Trace all library calls
ltrace -o analysis/dynamic/ltrace_calc.log wine calc.exe

# Trace specific library calls (e.g., memory allocation)
ltrace -e malloc+free+realloc -o analysis/dynamic/memory_ltrace_calc.log wine calc.exe
```

### Behavior Analysis
```bash
# Run with Wine and capture Wine debug output
WINEDEBUG=+all wine calc.exe > analysis/dynamic/wine_debug_output.log 2>&1
```

## Expected Findings
1. System calls made during execution
2. File operations (reads/writes)
3. Network connections established
4. Libraries loaded
5. API functions called
6. Memory allocation patterns
7. Process creation and termination

## Analysis Workflow
1. Execute baseline trace to understand normal behavior
2. Focus on specific aspects (files, network, memory)
3. Look for suspicious patterns:
   - Unexpected file access
   - Network connections
   - Process injection attempts
   - Privilege escalation attempts
   - Anti-debugging techniques

## Alternative Tools
If strace/ltrace are unavailable, consider:
- Process Monitor (Windows)
- API Monitor (Windows)
- WinDbg (Windows debugger)
- Frida for dynamic instrumentation
