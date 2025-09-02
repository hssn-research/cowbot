# Malware Analysis Report: calc.exe

## Executive Summary

This report documents the analysis of `calc.exe`, which appears to be a Windows PE32+ executable. Based on our analysis, this appears to be the legitimate Windows Calculator application rather than malware. The binary contains standard Windows libraries and no suspicious indicators were identified during static analysis.

## Analysis Methodology

The following analysis techniques were applied:
1. **Static Analysis**: Examined file headers, strings, and disassembly
2. **Reverse Engineering**: Used radare2 to analyze functions, strings, and entry points
3. **Dynamic Analysis**: Documented requirements (tools unavailable)
4. **Memory Forensics**: Documented requirements (memory dump unavailable)
5. **Sandbox Analysis**: Documented requirements (sandbox environment unavailable)

## Key Findings

### File Properties
- **File Type**: PE32+ executable for MS Windows (64-bit)
- **Compilation Time**: Mon Jul 13 19:57:08 2009
- **Entry Point**: 0x000000010001b9b8
- **Size of Code**: 0x60e00 (396,800 bytes)
- **Characteristics**: executable, large address aware

### Static Analysis
- The binary imports standard Windows libraries including:
  - SHELL32.dll
  - USER32.dll
  - GDI32.dll
  - msvcrt.dll
  - KERNEL32.dll
  - ole32.dll
- No suspicious strings or obfuscated code was identified
- No indicators of packed or encrypted code were observed

### Reverse Engineering
- Entry point function is relatively small (610 bytes)
- Function naming conventions are standard for Windows executables
- No suspicious API calls were identified

## Conclusions

Based on the limited analysis that could be performed with the available tools, `calc.exe` appears to be a legitimate Windows Calculator application from approximately 2009. The file shows no indicators of malicious behavior, unusual imports, or suspicious characteristics.

## Recommendations

1. Complete the dynamic analysis with appropriate tools (strace, ltrace, Wine) when available
2. If higher confidence is needed, submit to an online sandbox service for behavioral analysis
3. Compare hash values with known-good Windows calculator versions
4. Consider this file low-risk based on current findings

---

*Analysis performed on: August 23, 2025*
