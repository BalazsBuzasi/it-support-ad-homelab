# IT Support & Active Directory Homelab (`corp.local`)

Hands-on Windows Server 2022 Active Directory homelab documenting real-world **IT Support (L1/L2)** and **Junior SysAdmin** workflows: ADUC/OU design, Group Policy (GPO) troubleshooting, Change/Rollback discipline, and Event Viewer log analysis.

## Lab Environment
- **Domain:** `corp.local` (`DC01.corp.local`)
- **Roles:** AD DS, DNS, DHCP, Group Policy Management
- **Test Context:** `CORP\bela.sales` (`corp.local/Corp/Sales`), `SG_Sales_Users`, `GPO_Sales_Restrictions`

![ADUC corp.local](./assets/01-aduc-corp-local.png)

## Documentation Index

| ID | Type | Description | Link |
|---|---|---|---|
| **BF-LAB-01** | Runbook | GPO Security Filtering & Read permission break-fix (Before/After) | [View Runbook](./docs/runbooks/BF-LAB-01-gpo-filtering.md) |
| **CHG-LAB-01** | Change / Rollback | Temporary DC local logon change & rollback procedure | [View Change Note](./docs/changes/CHG-LAB-01-rollback-note.md) |
| **PM-LAB-01** | Post-Mortem | Timeline, Event 4625 analysis, root cause & prevention | [View Post-Mortem](./docs/post-mortems/PM-LAB-01-gpo-auth.md) |

## Key Evidence
- **Applied GPO (`gpresult /r`):** `assets/BF-LAB-01-gpresult-applied.png`
- **User-Facing Block (`control`):** `assets/BF-LAB-01-control-panel-attempt.png` → `assets/BF-LAB-01-control-panel-blocked.png`
- **Broken vs. Fixed GPO Report:** `assets/BF-LAB-01-broken-report.png` → `assets/BF-LAB-01-fixed-report.png`
- **Rollback Verification (Event ID 4625):** `assets/CHG-LAB-01-rollback-4625.png`

## Key Takeaways
- Structured **Symptom → Check → Root Cause → Fix → Verify** workflow using CLI diagnostics (`gpresult`, `gpupdate`) and Event Viewer.
- Safe **Change & Rollback** mindset with explicit least-privilege hardening notes for Domain Controllers.
- Clean, reproducible documentation designed for rapid triage and team handoff.
