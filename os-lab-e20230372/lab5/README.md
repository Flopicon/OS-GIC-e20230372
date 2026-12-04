# Lab 5 — Threads and Completion: individual report

- Student name/ID: Hour Samnang / e20230372
- Ubuntu username and environment: gic-hour-samnang, Ubuntu server
- My values (`oslab values lab5`): id_a = 5, id_b = 9, steps_a = 4, steps_b = 2
- Files: `two_workers.c`, `evidence/normal.txt`, `evidence/changed.txt`

## What I Did

| Step | My line or command | What it printed |
|---|---|---|
| The program before I added any join | `timeout 5 ./threads/two_workers` | `main finishing` |
| The join of worker A and the test of its return code | `rc = pthread_join(ta, NULL);` followed by `if (rc)` | No join error |
| The join of worker B and the test of its return code | `rc = pthread_join(tb, NULL);` followed by `if (rc)` | No join error |
| The report line, and where it is in the program | `printf("A result=%d B result=%d\n", a.result, b.result);` after both joins | `A result=20 B result=18` |
| The changed case (A 0 steps, B 1 step): my prediction and the result | Expected A = 0 and B = 9 based on `oslab check lab5`. Ran `timeout 5 ./threads/changed` | `A result=0 B result=9` |

## Explanation

It is safe for main to read `a.result` after a successful join because worker A has finished executing and its result is available to main.
The 20 ms delay is not a lock because it only pauses the worker and does not prevent other threads from accessing shared memory.
If both workers updated the same field, a race condition could occur. In `threads/trace.csv`, both workers read 0 before writing 1, causing a lost update.
A mutex could protect the shared field and prevent this problem.

## What My Tests Do Not Prove

Even if a program produces the correct result three times, it can still contain a race condition. The program may produce incorrect results under a different thread execution order.

## Plus / Challenge

Skipped

## AI Note


