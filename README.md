# Operating Systems Lab — Scheduling Program

A small C-language Operating Systems lab repository. The current default branch contains a Round Robin CPU scheduling program.

## Program

| File | Topic | Output |
| --- | --- | --- |
| `Round_Robin.c` | Round Robin CPU scheduling | Completion time, turnaround time, waiting time, average turnaround time, and average waiting time |

## Requirements

- GCC or another compatible C compiler
- A C execution environment (Linux, Windows with MinGW, or macOS with Clang)

## Compile and run

Linux / macOS:

```bash
gcc Round_Robin.c -o round_robin
./round_robin
```

Windows (MinGW):

```bash
gcc Round_Robin.c -o round_robin.exe
round_robin.exe
```

Enter the process count, each process's arrival and burst times, and the time quantum when prompted. The current implementation uses fixed arrays sized for up to 20 processes.

## Scheduling metrics

For each process:

- Completion Time (CT): time at which the process finishes
- Turnaround Time (TAT): `CT - Arrival Time`
- Waiting Time (WT): `TAT - Burst Time`

The program also prints the average TAT and WT.

## Important implementation note

This is a compact classroom exercise, not a complete operating-system scheduler. It scans the process list repeatedly rather than implementing a full ready queue. For complex arrival-time patterns, compare its behaviour with the strict queue-based Round Robin algorithm taught in your course. Keep the process count within the array limit and use a positive time quantum.

## Repository status

Only one scheduling program is present on the current default branch. Additional algorithms should be added as separate, clearly named source files with their own input assumptions and sample runs.
