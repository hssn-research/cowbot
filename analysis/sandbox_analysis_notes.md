# Sandbox Analysis Requirements

The following requirements are needed for sandbox analysis:
- Cuckoo Sandbox environment
- Isolated network setup
- VM snapshot configuration

## Commands to execute when sandbox environment is available:

```bash
# Submit sample to cuckoo
cuckoo submit calc.exe

# Check status of the analysis
cuckoo status

# Process results after analysis completes
cuckoo process <TASK_ID>
```

Note: Sandbox analysis requires:
1. A properly configured Cuckoo Sandbox environment
2. At least one analysis VM (typically Windows)
3. Network isolation for safe execution
4. VM snapshots for reverting to clean state after analysis
