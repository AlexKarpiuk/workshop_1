# The English app sends no email

2026-10-28 · verified 2026-12-10 (LeoHR side only; the English app's code isn't in this repo)

`leo-english-blazor` has no email code at all. It reports events to LeoHR (`POST api/integrations/events`), and LeoHR sends every English email from a template HR can edit. The LeoHR side (event types, templates, parameters, errors) is documented in `LeoHR.Server/README.md`, "Employee events from other apps". What that README doesn't cover:

- The English app calls LeoHR after its own save, once, with no retry. If LeoHR is down, that email is lost.
- It sends plain text; LeoHR builds all the HTML.
- A new English email means a new LeoHR event type and template, not code in the English app.
- Release order: LeoHR first, then the English app, or its new events fail with 400.
- If a student says the email never came, search the LeoHR log for the employee id and the event type (`Employee event {EventType} for employee {EmployeeId} could not be emailed`).

Decided in IPR-4091.
