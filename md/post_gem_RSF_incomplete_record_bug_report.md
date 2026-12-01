# Bug report: `editfst` crashes (SIGSEGV) on an invalid RSF record in the GEM output read by `post_gem`

Experiment `G0IC5DA3V1E25`, task `/main/assimcycle/prog/forecast/loop_post_gem/post_gem` (loop_post_gem=144), date 20250623120000, job 154140395.ppp8pbs-01-ib. Report date: 2026-12-01.

Related report: *editfst does not keep the element size of RSF records, so post_gem retries forever* (suite snh-b03-rsfiosvr2-e25). The two issues have different causes; see section 7.

| Field | Value |
|---|---|
| Component(s) | editfst 7.13.1-b3 (fst-tools 20.1.0-b6, Intel oneAPI 2025.1.0 build) with rmn 20.1.0-b9; GEM output in RSF format; post_gem task script |
| SSM domain | `/fs/ssm/eccc/mrd/rpn/utils/20260922-beta/` |
| Platform | ppp8cn-094, RHEL 9.4 (kernel 5.14.0-427), x86_64 |
| Failing file | `.../forecast/gem/output_144/model/2025062312_012` (RSF), the last file in the list |
| Symptom | RSF read error on record 106 (key 0x6a), then editfst segmentation fault; maestro abort |
| Severity | High: post_gem aborts and the remaining output is not post-processed. The crash gives no clear error status or message. |

## 1. Summary

`post_gem` copies each GEM output file with `editfst -e`. The first 15 files (`2025062312_-003` to `2025062312_011`) were copied on the first try (2,007 records each, 2,030 for `_000`). On the last file, `2025062312_012`, editfst read and copied 105 records. It then found an invalid record: where record 106 should start, the RSF reader found zeros instead of the start-of-record marker. The rmn read call returned an error (`ier = -9`), and editfst then crashed with a segmentation fault instead of stopping with an error.

Two problems are involved:

- (a) **Invalid input:** the source RSF file contains a directory entry for a record whose data is not there (zeros at its position). The file was most likely incomplete when post_gem read it; see section 4.
- (b) **editfst does not handle the read error:** after `fst24_read_record` fails, editfst continues and crashes (SIGSEGV), leaving the destination file open.

## 2. Observed behaviour

- Job started 19:11:10 UTC. Copies of files `_-003` to `_011` succeeded between 19:11:12 and about 19:13:50.
- `r.fstliste -izfst .../2025062312_012 -col 1-20 -liste` ran without error, so the file's directory could be read.
- editfst started on `_012` at 19:13:54 and copied 105 records normally, all with 32-bit elements (`f 12 32`, `f 16 32`).
- Reading record 106 failed, editfst crashed, and the maestro trap reported CODE ABORTS.
- No "Missing fields … retry" messages appear in this log.

### Error sequence (from the log)

```
(fst) Read :  GZ   P  G0IC5DA3V1E2  3124 2084 1 481986800  86931152 12 0 300 144 f 16  32
(INFO) FST|Write: GZ  P  G0IC5DA3V1E2  3124 2084 1 481986800  86931152 12 0 300 144 f 16  32
(INFO) FST|RSF_Check_record_type: Invalid start-of-record, bad record_start marker, expected 00fe, got 0000
(ERROR) FST|RSF_Read_record: Record does not seem valid
(ERROR) FST|RSF_Get_record: Error while reading record from disk.
(ERROR) FST|fst24_read_record_rsf: Could not get record corresponding to key 0x6a
(ERROR) FST|fst24_read_record: Could not read record, ier = -9
forrtl: severe (174): SIGSEGV, segmentation fault occurred
You must link with libunwind to use traceback functionality
(WARNING) FST|RSF_Finalize: File ".../post_gem+144/work/2025062312_012.local.editfst.0" is still open,
          so we will close it now to avoid corruption.
CODE ABORTS - JOB_ID=154140395.ppp8pbs-01-ib - Check lines before trap statement for error.
```

### Copy results per file

| File | Records copied | Result |
|---|---|---|
| `2025062312_-003`, `_-002`, `_-001` | 2,007 each | Ok |
| `2025062312_000` | 2,030 | Ok |
| `2025062312_001` to `_011` | 2,007 each | Ok |
| `2025062312_012` | 105 read, then failure on record 106 | SIGSEGV |

## 3. What the error means

- An RSF record starts with a marker; the reader expects `00fe`. It found `0000` at the position the file's directory gives for record 106 (key `0x6a` = 106).
- So the directory lists the record, but its bytes are zeros. This usually means space was reserved or the directory updated, but the data was never written, or not yet written, at the time of reading.
- The other 105 records read correctly, so the problem is limited to the end part of the file, not the whole file.

## 4. Probable cause of the invalid record

The log alone cannot tell which of these happened; section 6 lists the checks.

| Hypothesis | For | Against / to check |
|---|---|---|
| **H1. File still being written** (GEM or the IO server had not finished hour 012 when post_gem read it) | It is the last file; it stops after 105 of about 2,007 records; zeros where data should be. post_gem lists the files with `ls` and processes all of them, with no visible "file complete" check. | Check whether GEM was still running at 19:13:54 and the modification time of `_012`. |
| **H2. GEM stopped while writing** (crash, walltime, node failure) | Same signs as H1 | Check the GEM task status and its listing. |
| **H3. Writer bug** (RSF directory entry written before the data, data never flushed) | Would explain zeros even after the writer finished | If GEM finished normally and `_012` is still invalid now, the writer (rmn RSF backend or IO server) is at fault. |
| **H4. File system problem** (lost or delayed write on `/fs/site7`) | Possible with zeros at the end | Unlikely if H1–H3 explain it; check other files and system logs. |

## 5. Possible fixes

### Fix A: handle read errors in editfst (fst-tools)

- Check the return status of every `fst24_read_record` (and equivalent) call. On error, stop the copy, print the record key and file name, close the destination, and exit with a non-zero status. editfst must never continue with an invalid record buffer.
- Optionally, add a key to skip invalid records with a warning (copy what is valid), for recovery work.
- Link with libunwind (or build with traceback support) so a future crash shows where it happens; the log says traceback was not available.
- Regression test: copy an RSF file whose last record's data has been overwritten with zeros, and check that editfst exits cleanly with an error.

### Fix B: make sure a file is complete before post_gem reads it (post_gem / GEM)

- Have GEM or the IO server signal when an output file is complete: for example, write to a temporary name and rename when done, or create a `.done` / flag file. post_gem should only process files that are marked complete.
- If such a signal already exists, check that post_gem waits for it for every file, including the last one in the list.
- Alternatively, make loop_post_gem depend on the GEM step for that output hour, so it only starts once that hour is written.

### Fix C: fix the writer if the file stays invalid (rmn RSF / IO server)

- If `_012` is still invalid after GEM finished normally (H3), the RSF writer is updating the directory without the data reaching disk. The directory entry should only be written after the record data, and the file closed properly (flushed) at the end.
- Provide the file `_012` to the rmn developers; it is the most direct test case.

### Fix D: make the post_gem check fail clearly (post_gem)

- Check editfst's exit status and the record count before going further, and log a clear message ("editfst failed on file X") instead of relying only on the maestro trap.
- Optionally, run a quick validity check of the source (for example `r.fstliste` plus a full read) before copying, and wait and retry a few times if the file is incomplete (case H1). Limit the number of tries, as in the related report.

## 6. How to confirm the cause

1. Check the GEM task for date 20250623120000 (output_144): did it finish normally, and when?
2. Compare the modification time of `.../gem/output_144/model/2025062312_012` with the time editfst started on it (19:13:54 UTC).
3. Run on `_012` now:
   ```bash
   f=.../gem/output_144/model/2025062312_012
   r.fstliste -izfst $f | wc -l                 # about 2,007 records expected if complete
   editfst -s $f -d /tmp/test_012 -i 0 -e       # does it still fail on record 106?
   ```
4. Interpret the result:
   - Now copies cleanly with about 2,007 records: **H1**, post_gem read the file too early (Fix B), plus Fix A for the crash.
   - Still fails and GEM ended abnormally: **H2**.
   - Still fails although GEM ended normally: **H3**, a writer bug (Fix C), plus Fix A.

## 7. Relation to the first report

| | First report (snh-b03-rsfiosvr2-e25) | This report (G0IC5DA3V1E25) |
|---|---|---|
| Symptom | Endless "Missing fields … retry", killed by SIGTERM | RSF read error, then editfst SIGSEGV |
| Element sizes | 16 in source, 32 in copy | 32 everywhere; no change |
| Input file | Valid | Invalid record (zeros) in the last file |
| Root cause | editfst does not keep the RSF element size; strict check | Incomplete or badly written RSF file; editfst does not handle the read error |
| Shared | Same beta tools (editfst 7.13.1-b3, rmn 20.1.0-b9), RSF output, same post_gem copy step | |

Fixing one issue will not fix the other.

## 8. Attachment

Abort listing: `post_gem_G0_abort.txt` (63,073 lines). Key lines: list of files at 1092–1107; editfst on `_012` at 62829 (start 62841); RSF errors at 63054–63058; SIGSEGV at 63059; abort trap at 63064.
