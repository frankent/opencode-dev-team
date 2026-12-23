# Try it in a scratch project

1. `/dev-team setup` → Custom → select one connected ID for each role, no backups. Cancel. Check that no preferences changed.
2. Repeat and save. In another session `/dev-team status` should show all five choices without dispatching workers.
3. `/dev-team Add a function that converts minutes to hours. Test 0, 30 and 120.` Expect separate review and test evidence, including 0.5 for 30 minutes.
4. If a role loses access without a backup, expect a pause, not a switch to another provider.
