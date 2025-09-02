# Dynamic Analysis Requirements

The following tools were not available in the environment to perform dynamic analysis:
- strace (for system call tracing)
- ltrace (for library call tracing)
- wine (for running Windows executables on Linux)

## Commands to execute when tools are available:

```bash
# System call tracing
strace -f -o trace_calc.log ./calc.exe
strace -e open,read,write ./calc.exe

# Library call tracing
ltrace -o ltrace_calc.log ./calc.exe

# Running in Wine environment
wine calc.exe
```

Note: Windows executables like calc.exe typically require a Windows environment or Wine to run properly on Linux systems.
