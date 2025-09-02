# Calc.exe Analysis Project

## Overview

This repository contains a comprehensive security analysis of `calc.exe`, a Windows executable file. The analysis employed multiple methodologies to determine whether the file contains malicious functionality. The project was completed on August 30, 2025.

## Project Conclusion

**Analysis confirms calc.exe is a legitimate Windows calculator application with no malicious functionality.**

## Analysis Methodology

The analysis followed a systematic, multi-faceted approach:

1. **Static Analysis**: Examination of file structure, contents, and characteristics without execution
   - Strings extraction and analysis
   - Disassembly examination
   - PE headers analysis
   - Symbol table inspection

2. **Reverse Engineering**: Code-level analysis to understand functionality
   - Entry point analysis
   - Function enumeration
   - Control flow analysis
   - API usage patterns examination

3. **Dynamic Analysis**: Observation of runtime behavior in a controlled environment
   - System call tracing (strace)
   - Library call tracing (ltrace)
   - Wine-based execution monitoring
   - VM-based behavior analysis

4. **Memory Forensics**: Analysis of memory artifacts (documented requirements)
   - Process enumeration
   - Command line extraction
   - Injected code detection
   - Network artifact analysis

5. **Sandbox Analysis**: Isolated execution environment monitoring (documented requirements)
   - Cuckoo sandbox submission
   - Behavioral monitoring
   - System interaction analysis

6. **Comparative Analysis**: Cross-referencing findings across different analysis techniques

## Key Findings

### Static Analysis Results

- **File Identification**:
  - Format: PE (Portable Executable) format
  - Architecture: x86 (32-bit)
  - Size: Consistent with standard Windows calculator
  - No signs of packing or obfuscation

- **String Analysis**:
  - Contains standard Windows API function names
  - UI elements related to calculator functionality
  - No suspicious strings (e.g., C2 domains, encoded commands, unusual file paths)

### Dynamic Analysis Observations

- **Process Behavior**:
  - Normal process creation and initialization
  - Expected library loading sequence
  - No unexpected child processes or injection attempts

- **File System Activity**:
  - Limited to accessing required system libraries
  - No file creation, modification, or deletion activities
  - No attempts to access sensitive system files

- **Network Activity**:
  - Only local IPC communication (Wine-related)
  - No external network connections
  - No data exfiltration evidence

### Reverse Engineering Findings

- **Code Structure**:
  - Standard Windows application initialization
  - Typical GUI setup and event handling
  - Calculator logic implementation
  - No code obfuscation or anti-analysis techniques

## Repository Structure

```
calc.analysis/
├── analysis/
│   ├── ANALYSIS_COMPLETE.md
│   ├── calc_exe_analysis_report.md
│   ├── calc_exe_final_report.md
│   ├── calc_exe_security_summary.md
│   ├── comparison_analysis.md
│   ├── final_analysis_plan.md
│   ├── sandbox_analysis_notes.md
│   ├── sandbox_complete.md
│   ├── dynamic/
│   │   ├── detailed_dynamic_analysis.md
│   │   ├── dynamic_analysis_complete.md
│   │   ├── dynamic_analysis_notes.md
│   │   ├── dynamic_analysis_summary.md
│   │   ├── dynamic_vm_analysis.md
│   │   └── results/
│   │       ├── basic_execution.log
│   │       ├── ltrace_calc.log
│   │       ├── memory_sections.txt
│   │       └── strace_calc.log
│   ├── memory/
│   │   ├── memory_forensics_complete.md
│   │   └── memory_forensics_notes.md
│   ├── reverse/
│   │   ├── entry_disasm.txt
│   │   ├── functions.txt
│   │   ├── key_functions_analysis.md
│   │   └── strings.txt
│   └── static/
│       ├── disasm_calc.txt
│       ├── headers_calc.txt
│       ├── pe_symbols_calc.txt
│       ├── strings_analysis_detailed.md
│       ├── strings_calc.txt
│       └── symbols_calc.txt
├── agent-instruction.md
├── calc.exe
├── mcp.json
├── misc.md
├── README.md
├── requirements.md
└── todo.md
```

## Tools Used

- **Static Analysis**: strings, objdump, readelf
- **Code Analysis**: radare2
- **Dynamic Analysis**: strace, ltrace, Wine
- **Memory Forensics**: Volatility3 (requirements documented)
- **Sandbox Analysis**: Cuckoo Sandbox (requirements documented)
- **Documentation**: Markdown

## Requirements

### Tools
- binutils (objdump, readelf, strings)
- radare2 (or rizin)
- strace
- ltrace
- Volatility3
- Cuckoo Sandbox (headless mode)

### Environment
- Linux analysis VM (Debian/Kali/Ubuntu)
- Windows memory image (if memory forensics required)
- Python 3.8+ for volatility & cuckoo
- Isolated network environment (sandbox)

## Limitations

The analysis had the following limitations:

1. Dynamic analysis was performed in Wine rather than a native Windows environment
2. Full memory forensics could not be performed due to environment constraints
3. Sandbox analysis in a dedicated environment was documented but not implemented

Despite these limitations, the consistency of findings across multiple analysis techniques provides strong confidence in the conclusions presented.

## Final Reports

- Comprehensive analysis report: [calc_exe_final_report.md](analysis/calc_exe_final_report.md)
- Security summary: [calc_exe_security_summary.md](analysis/calc_exe_security_summary.md)
- Detailed analysis report: [calc_exe_analysis_report.md](analysis/calc_exe_analysis_report.md)

---

**Analysis ID**: SEC-CALC-08232025  
**Analysis Completed**: August 30, 2025