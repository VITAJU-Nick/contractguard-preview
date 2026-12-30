# 10-minute documentation walkthrough

This is a **reading exercise**, not an API client, web demo or signup. No account or network call is needed.

1. (2 min) Open example-input.json and compare the old and next descriptions. The same query parameter switches from optional to required.
2. (2 min) Ask whether existing callers that omit the parameter might fail. Decide your expected finding before looking at the result.
3. (2 min) Open example-expected-output.json. Notice the distinction between a potential breaking change and compatibility certification (always false in this example).
4. (2 min) Consider whether a reference, an auth rule or client SDK behavior would require additional review. The preview makes no promise about those cases.
5. (2 min) Read FEEDBACK.md and note which types of changes matter for your testing checklist. Use no private contract data.
