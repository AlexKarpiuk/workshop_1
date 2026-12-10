# CarriedFromPromotionId means two different things

2026-10-16 · dev-a · verified 2026-12-10

The two meanings (carry-over clone from `AddCarryOverAsync`, adopted activity from `AdoptOrphanedAsync`) are described in `README.md`, "Carry-over clones and adopted activities". The code comments still describe only clones. What that means when you change the code:

- Reads that filter `CarriedFromPromotionId == null` (`EmployeeActivitiesService.GetAll`, `EmployeeActivityData.FindUserActivity`, `IntegrationOwned`) hide adopted activities from the employee too, not just clones.
- A flagged `SelfReported` row is adopted, never a clone. A flagged `Approved` row may be either, because an adopted activity can be approved later on the promotion page.
- Don't block write paths on the flag alone. Known bug: `PromotionActivitiesService.RevertApprovalAsync` refuses any flagged row, so an adopted activity that was approved later can't be reverted.
- If a write turns an adopted activity back into an editable one, clear the flag.

Found on 2026-10-16: a run that followed the "exclude carry-over clones" comments refused to change an adopted activity; the run that cleared the flag was right.
