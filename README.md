# Operation Scoped Access

![Operation Scoped Access: Active Directory password reset delegation](operation-scoped-access-thumbnail.png)

**Active Directory password-reset delegation | IAM portfolio lab**

I tested whether a Help Desk analyst could reset passwords for one team without getting Domain Admin rights or gaining reset access to another team. In an isolated Windows Server 2025 / Windows 11 lab, I delegated password resets to a security group on the Support OU only. From a separate, domain-joined workstation, the same analyst account reset a Support user's password and was denied for a Finance user.

| Test | Operator | Target | Expected | Observed |
| --- | --- | --- | --- | --- |
| In scope | Taylor Brooks | Jamie Rivera, Support-Users | Reset allowed | Password changed; DC01 logged Event 4724, Audit Success |
| Out of scope | Taylor Brooks | Morgan Reed, Finance-Users | Reset denied | Active Directory returned **Access is denied** |

## What I configured and why

- **Isolated environment:** DC01 hosted Active Directory Domain Services and DNS for `adlab.test`. The Windows 11 Pro workstation, `ADLAB-CLIENT01`, joined that domain over a dedicated VMware network. I used RSAT on the client so the test ran away from the domain controller.
- **Limited delegation:** I placed one fictional standard user in each OU, then gave `GG-HelpDesk-PasswordReset` the password-reset and force-change-at-next-logon task on `Support-Users` only. I did not delegate at the domain root or on the Finance OU.
- **Controlled comparison:** Taylor used the same non-admin session and the same reset workflow for both users. The changed variable was the target OU. I checked the session identity with `whoami` before testing.

## Walkthrough and evidence

### 1. DC01 serves adlab.test

Server Manager shows the lab domain and DC01 at 192.168.142.10.

![DC01 serves adlab.test](01-domain-controller.png)

### 2. Two OUs define the test boundary

Support-Users and Finance-Users sit directly under adlab.test. Neither inherits permissions from the other.

![Two OUs define the test boundary](02-organizational-units.png)

### 3. Taylor is a standard domain user

The Member Of tab shows Domain Users and the Help Desk reset group; no direct Domain Admins membership is listed.

![Taylor is a standard domain user](03-help-desk-membership.png)

### 4. Scope: Support-Users only

The Delegation of Control Wizard names Support-Users and GG-HelpDesk-PasswordReset.

![Scope: Support-Users only](04-delegation-scope.png)

### 5. Task: reset passwords

The wizard summary shows the password-reset task. The right edge of the wizard text is clipped in the original capture.

![Task: reset passwords](05-delegation-task.png)

### 6. A separate Windows 11 workstation

System Properties confirms ADLAB-CLIENT01.adlab.test is joined to adlab.test.

![A separate Windows 11 workstation](06-domain-joined-client.png)

### 7. The tests ran as Taylor

The client command whoami returns adlab\taylor.brooks.

![The tests ran as Taylor](07-test-identity.png)

### 8. In scope: Jamie Rivera

Active Directory confirms the Support user’s password was changed.

![In scope: Jamie Rivera](08-support-reset-success.png)

### 9. Out of scope: Morgan Reed

Active Directory returns Access is denied for the Finance user.

![Out of scope: Morgan Reed](09-finance-reset-denied.png)

### 10. Audit trail on DC01

Event 4724 records Audit Success, with taylor.brooks as actor and jamie.rivera as target. Time shown is the DC01 display time.

![Audit trail on DC01](10-audit-event-4724.png)

## What the evidence proves

The successful Support reset and the Finance denial show that password-reset authority stopped at the intended OU boundary **for these two test accounts**. Event 4724 corroborates the successful reset and ties it to Taylor. The Finance denial is supported by the ADUC dialog, not a 4724 failure event. The lab did not test every permission, verify a subsequent sign-in as Jamie, or change any production directory.

**Files:** [Test record](test-record.md) · [Microsoft: Delegation of Control](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/delegation-control-wizard) · [Microsoft: Event 4724](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4724)

All people and systems shown are fictional lab identities or lab-only infrastructure. The audit session identifier was masked. No passwords, recovery information, or personal accounts are included.
