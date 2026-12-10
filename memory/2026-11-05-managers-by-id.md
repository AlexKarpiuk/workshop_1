# Managers are found by Employee API id, not by name

2026-11-05 · dev-c · verified 2026-12-10 (merged with the 2026-11-08 note, which was wrong about leavers)

The Employee API returns `managerId` and `hrManagerId`. It matches the manager's name to an employee itself, and leaves the id empty when the name is ambiguous. LeoHR works with ids only:

- `ManagerId` / `HrManagerId` go `EmployeeJson` → `ApiEmployee` → `EmployeeRef`.
- `EmailService` resolves the HR manager and the project manager with `IEmployeeLookup.GetByIdAsync`, which returns **active** people only. No id, or a manager who has left → that recipient is dropped with the warning `Email {TemplateId} for employee {EmployeeId} is sent without {Role}`. If no To recipient is left, the send fails with 400.
- The name lookups (`GetEmailsByFullNamesAsync`, `GetActiveByFullNameAsync`, `FindSingleEmailByName`) are gone. Names are kept only for display, filters and the promotion's `HrManager` snapshot.
- Need leavers (history screens)? `IEmployeeLookup.GetNamesByIdsAsync` and `GetActiveFlagsByIdAsync` include them; don't loosen `GetByIdAsync`.

Known gap: a renamed manager is still missed, because the HR spreadsheet keeps the old name. Accepted for now.

IPR-4126.
