# CHG-LAB-01: Change & Rollback Note — DC01 (`corp.local`)

- **Change (CHG-LAB-01):** Temporarily added `SG_Sales_Users` to **Allow log on locally** in **Default Domain Controllers Policy** to test `GPO_Sales_Restrictions` locally on `DC01` without a separate client VM.
- **Verification:** `gpresult /r` confirmed `GPO_Sales_Restrictions` applied to `bela.sales`; `control` triggered the *Restrictions* block dialog.
- **Rollback:** Sign in as `CORP\Administrator` → `gpmc.msc` → **Default Domain Controllers Policy** → **Edit...** → *Computer Configuration\Policies\Windows Settings\Security Settings\Local Policies\User Rights Assignment\Allow log on locally* → remove `SG_Sales_Users` (restore default) → run `gpupdate /force`.
- **Risk Note:** Keeping standard users in *Allow log on locally* on a Domain Controller violates hardening best practices; revert immediately after testing.
- **Rollback Verification / Evidence:**

![Rollback 4625 Audit Failure](../../assets/CHG-LAB-01-rollback-4625.png)
