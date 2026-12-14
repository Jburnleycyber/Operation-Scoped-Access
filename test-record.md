# Password reset delegation test record

| Field | Record |
| --- | --- |
| Scenario | Verify scoped least privilege for a Help Desk security group |
| Test date | December 13, 2026 |
| Operator | ADLAB\taylor.brooks, verified with whoami on ADLAB-CLIENT01 |
| Approved scope in the lab design | Password resets and force-change-at-next-logon on Support-Users |
| Out of scope | Finance-Users |
| Result 1 | Jamie Rivera: password changed; DC01 Security Event 4724 (Audit Success) |
| Result 2 | Morgan Reed: Access is denied in Active Directory Users and Computers |
| Audit time | December 13, 2026 at 5:31:39 p.m. as displayed on DC01; time zone unverified |
| Decision | Control passed for both test cases; no wider access granted |

**Reason for the control:** Help Desk can resolve password-reset tickets for the assigned team without receiving domain-wide administrative privileges. A Finance reset should go to the authorized owner under the organization’s normal identity-verification and approval process. No real ticketing system, manager authorization, or production action was involved.
