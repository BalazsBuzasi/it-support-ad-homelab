# BF-LAB-01: Group Policy Security Filtering & Read Permission Troubleshooting

- **Domain:** `corp.local` (`DC01.corp.local`)
- **Target Object / User:** `GPO_Sales_Restrictions` / `CORP\bela.sales` (`Corp/Sales` OU)
- **Status:** Resolved (Read permission restored and user-scope `gpresult` verified with zero errors)

## Problem
`GPO_Sales_Restrictions` fails to apply cleanly to the target Sales context, simulating a real-world L1/L2 support and Windows Server GPO filtering issue.

## Symptom
- Group Policy Results for `CORP\bela.sales` on `CORP\DC01` report **1 Errors Detected** under the last **Computer Policy** refresh (`12/27/2026 6:35:43 AM`), with a **Security** component warning stating that policy settings must be reprocessed.
- The last **User Policy** refresh timestamp remained stale (`12/23/2026 12:11:09 PM`) because no new interactive session was opened for `bela.sales` after the `CHG-LAB-01` rollback (verified via Security **Event ID 4625**, Audit Failure, Logon Type `2`).
- Evidence: `assets/BF-LAB-01-broken-report.png` (and prior rollback audit proof: `assets/CHG-LAB-01-rollback-4625.png`).

## Root Cause
During fault injection, `Read` access for `Authenticated Users` was removed from `GPO_Sales_Restrictions` under **GPMC → Delegation → Security Settings**, preventing proper GPO read/evaluation behavior alongside the DC's existing policy-reprocessing warning.

## Command / Log Verification
```powershell
gpresult /r
gpupdate /force
gpresult /scope user /h %USERPROFILE%\Desktop\fixed-report.htm
```

## Resolution & Verification
1. Restored `Read` permission for `Authenticated Users` on `GPO_Sales_Restrictions` in **GPMC → Delegation**.
2. Temporarily granted `Allow log on locally` to `CORP\bela.sales` in `Default Domain Controllers Policy` solely for single-host homelab validation (to be reverted after verification).
3. Ran `gpupdate /force` and generated a user-scope HTML report (`gpresult /scope user /h %USERPROFILE%\Desktop\fixed-report.htm`).
4. Confirmed in the report that **Group Policy Infrastructure** and **Registry** both show **Success** with no errors under `corp.local/Corp/Sales`.

## Evidence (Before / After)

### Before (Broken)
![Broken Report](../../assets/BF-LAB-01-broken-report.png)

### After (Fixed)
![Fixed Report](../../assets/BF-LAB-01-fixed-report.png)
