# Master Login Monitor

A background process that checks the Master Login heartbeat. Package versions are identical to Speed Optimization's.

## Logic (all values come from Config.json)
1. Read the `heartbeatAssetName` asset (format `heartbeatFormat`).
2. If the heartbeat is no older than `staleMinutes` (30), log "HEALTHY" and stop.
3. If it is stale, missing or unreadable:
   1. `Kill_Running_Job.xaml` finds Pending, Running, Suspended or Resumed jobs of `masterLoginReleaseName`.
      - If one of those jobs started less than `startupGraceMinutes` (60) ago, it may still be cycling through accounts and OTP waits. The monitor does nothing this run.
      - Otherwise it kills them and waits until they have stopped (`killWaitTimeoutSeconds`). If they will not stop, it throws, sends a failure email, and releases nothing.
   2. It releases every row with `status = 'in use'` whose `locked_by` starts with `lockOwner`, back to `free`. This happens whether or not a job was killed. `password expired` and `otp trials finished` rows are never touched.
   3. `Start_Job.xaml` looks up the release key by process name and calls StartJobs, only after the release in step 2.
   4. It emails `notifyTo` with the last heartbeat, the killed job ids or "No", the released accounts, the new job id, and the free-account count (with a warning if it is 0).
4. Any failure is logged, and a "Monitor FAILED" email is sent.

## Orchestrator setup
- Deploy it in the same folder as Master Login (`organizationUnitId` 28). The `GetAuthenticationToken7.xaml` credentials need permission to view, start and stop jobs and to view processes in that folder.
- Trigger: a time trigger **every 10 minutes**. A Master Login that dies is then restarted 30–40 minutes after its last heartbeat.
- It reads the `MasterLogin_Heartbeat` asset. Robot asset access is enough; it writes no assets.
