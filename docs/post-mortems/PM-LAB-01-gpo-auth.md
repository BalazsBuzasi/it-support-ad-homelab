# PM-LAB-01: GPO Filtering Failure & Rollback Logon Denial (Event 4625)

- **Date:** December 2026
- **Environment:** `corp.local` (`DC01.corp.local`) — Windows Server 2022 Evaluation
- **Related Docs:** [BF-LAB-01 Runbook](../runbooks/BF-LAB-01-gpo-filtering.md) | [CHG-LAB-01 Rollback Note](../changes/CHG-LAB-01-rollback-note.md)

## Incident Summary
1. `GPO_Sales_Restrictions` failed to apply cleanly after `Read` permissions for `Authenticated Users` were removed during fault injection.
2. Following the `CHG-LAB-01` rollback (removing `SG_Sales_Users` from `Allow log on locally` on `DC01`), interactive sign-in attempts by `CORP\bela.sales` were denied and logged as Security **Event ID 4625**.

## Timeline
- **2026-12-23:** Initial `GPO_Sales_Restrictions` verification confirmed policy application via `gpresult /r` and blocked Control Panel access (`Restrictions` dialog).
- **2026-12-27 06:20:41 AM:** After rollback, `CORP\bela.sales` interactive logon failed on `DC01` (**Event ID 4625**, Logon Type `2`, Audit Failure).
- **2026-12-27 06:35:43 AM:** `gpresult` report captured **1 Errors Detected** on computer policy refresh (Security component warning) with stale user policy timestamp.
- **2026-12-30 06:05:44 AM:** After restoring `Read` permission and temporarily allowing local logon for verification, user-scope `gpresult` confirmed **Success** for both Group Policy Infrastructure and Registry with zero errors.

## Investigation & Logs
- **Event Viewer (Security):** Filtered for `Event ID 4625` to verify that the rollback blocked interactive DC sign-in for `CORP\bela.sales`.
- **Group Policy Results (`gpresult`):** Used both CLI (`gpresult /r`) and HTML reports (`/scope user /h`) to compare broken vs. fixed policy evaluation.

## Root Cause
- **GPO Failure:** Missing `Read` permission for `Authenticated Users` on `GPO_Sales_Restrictions` under GPMC Delegation.
- **Logon Failure (4625):** Expected enforcement of least-privilege hardening after removing `SG_Sales_Users` from `Allow log on locally` on the Domain Controller.

## Resolution & Preventive Actions
- **Resolution:** Restored `Read` access on `GPO_Sales_Restrictions`, ran `gpupdate /force`, and verified clean user-scope processing (`corp.local/Corp/Sales`).
- **Prevention:**
  1. Always capture a baseline `gpresult` report before modifying GPO Delegation or Security Filtering.
  2. Test user-targeted GPOs on a dedicated client VM instead of granting temporary `Allow log on locally` rights on a Domain Controller.
  3. Always revert temporary DC logon exceptions immediately and verify enforcement via **Event ID 4625**.

## Evidence
- Broken report: [BF-LAB-01-broken-report.png](../../assets/BF-LAB-01-broken-report.png)
- Rollback Event 4625: [CHG-LAB-01-rollback-4625.png](../../assets/CHG-LAB-01-rollback-4625.png)
- Fixed report: [BF-LAB-01-fixed-report.png](../../assets/BF-LAB-01-fixed-report.png)
