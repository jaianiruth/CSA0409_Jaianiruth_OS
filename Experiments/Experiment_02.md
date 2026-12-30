# Experiment 2 — Shell Script for System Information and Resource Monitoring

**Name:** N Jaianiruth  
**Register No.:** 1911260130

## Aim
To develop a shell script that displays OS version, kernel details, hostname, uptime, user and disk usage.

## Procedure
1. Create `sysinfo.sh` with the line `#!/bin/bash`.
2. Add `uname -a`, `hostname`, `whoami`, `date`, `uptime`, `df -h` and `free -h`.
3. Print headings using `echo`.
4. Give permission using `chmod +x sysinfo.sh`.
5. Run `./sysinfo.sh`.

**Note:** macOS has no `free` command, so `sw_vers`, `sysctl` and `vm_stat` are used.

## Input
No keyboard input.

## Output
The source experiment PDF describes an output image generated from a Linux test run.

## Result
Thus, the shell script to display system information and resource statistics was developed and executed successfully.

> Source note: The supplied PDF's Program section contains no extractable program text. This Markdown record preserves the experiment details available in the source PDF.
