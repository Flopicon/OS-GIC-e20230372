# Lab 4 — Redirection and Pipelines: individual report

- Name / student ID: Hour Samnang / e20230372
- Linux account: gic-hour-samnang
- Personal status and other word: clear and pass

## Commands I Used

My actual commands are saved in `evidence/commands.txt`.

| Stage | My command | Input received | Output produced |
|---|---|---|---|
| Select exact first field | `grep '^clear,' data/events.csv \| tee evidence/selected.txt` | Original CSV records | clear,2; clear,2; clear,4 |
| Extract field 2 | `grep '^clear,' data/events.csv \| cut -d, -f2 \| tee evidence/fields.txt` | Matching CSV records | 2, 2, 4 on separate lines |
| Count selected records | `grep '^clear,' data/events.csv \| wc -l > evidence/normal.txt` | Matching records | 3 |
| Save stdout and stderr separately | `cat data/missing.csv > evidence/stdout.txt 2> evidence/stderr.txt` | Missing CSV file | Empty stdout and a missing-file diagnostic on stderr |
| Save exit status immediately | `echo $? > evidence/status.txt` | Exit status of the previous cat command | 1 |

## What My Tests Show

| Test | Expected | Observed | Mistake it would catch |
|---|---|---|---|
| Original records | 3 exact matches | 3 records | Incorrect filtering or adding quantities instead of counting records |
| No match | 0 records | 0 records | Selecting records that do not match the required status |
| One added match plus a look-alike | 4 records | 4 records | Incorrect prefix matching or overwriting the previous result instead of appending |
| Missing input | Empty stdout, diagnostic on stderr, nonzero status | Empty stdout, missing-file diagnostic on stderr, exit status 1 | Incorrect stream redirection or checking the exit status too late |

## Explain the Commands

1. **Why does the comma in `grep '^WORD,'` matter?**

   The comma marks the end of the first field. It ensures that only the exact status is selected. For example, `clear-late` is excluded when searching for `^clear,`.

2. **Why does `wc -l` count records here, rather than add quantities?**

   `wc -l` counts the number of lines in its input. Each matching record occupies one line. It does not add the numerical values in those lines.

3. **Where did you use `>>`, and what would `>` do instead?**

   I used `>>` to append the second observation to `practice.txt`, add new records to `changed.csv`, and append the second test result to `edge.txt`. Using `>` instead would overwrite the existing contents.

4. **What does `tee` do that `>` alone does not?**

   `tee` displays the output in the terminal while saving the same output to a file. The `>` operator redirects output to a file without displaying it in the terminal.

5. **Why must `echo $?` immediately follow the command being checked?**

   `$?` stores the exit status of the most recently executed command. Running another command first would replace the exit status that I wanted to check.

6. **Why can `cat missing-file | wc -l` report pipeline status 0?**

   By default, the pipeline reports the exit status of its last command. Although `cat` fails because the file is missing, `wc -l` can successfully count zero input lines and return status 0.

## Limits and Evidence

These commands assume simple comma-separated text without quoted commas. Saved results describe one run; they do not prove every future input works or who typed a command.

All five milestones passed using `oslab check lab4`. The submission includes the required evidence files and `checkpoint.txt`, including the empty `stdout.txt`. No script is required.

## Optional Work / AI Note

