# Employee API client caches the employee list

2026-10-27 · dev-b · verified 2026-12-10

`EmployeeApiClient.GetAllAsync` returns the whole employee list; `GetByIdAsync` and every `IEmployeeLookup` method read from it.

- The cache is behind the `EmployeeDataCache` feature flag: on in Production (`appsettings.json`), off in Development and Test.
- Flag on: key `employee-api:all`, lifetime `EmployeeApi:CacheExpirationMinutes` (60). `EmployeeCacheRefresher` replaces it in the background every half lifetime. A stale copy `employee-api:all:stale` is kept 12 hours: if a fetch fails it is served with a warning; with no copy the exception goes to the caller. A static semaphore stops concurrent refreshes.
- Flag off: the list is fetched once per request (the client is scoped).
- `IEmployeeApiClient.GetByIdAsync` swallows a failure and returns `null`, so "unknown id" and "API down with no cache" look the same.

So in Production an Employee API outage shorter than about 12 hours doesn't reach users. Calling `GetAllAsync` several times in one request is cheap either way: don't pass an already fetched list through services just to save a call. `OnboardingFlowData` catches a directory failure and shows flows without warnings.
