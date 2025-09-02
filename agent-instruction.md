# Agent Instructions for Analyzing calc.exe

1. Run static analysis commands and save outputs into `analysis/static/`.
2. Run radare2 reverse engineering commands and export results into `analysis/reverse/`.
3. Run strace/ltrace on `calc.exe` and log outputs into `analysis/dynamic/`.
4. If memory dump is provided, run volatility plugins and export results into `analysis/memory/`.
5. If sandbox is configured, submit `calc.exe` and fetch results in JSON format.
6. Combine all outputs into a single structured report.
