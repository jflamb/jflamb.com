<!-- repo-minder:shared-review-rules:start -->
## Shared code review rules

These rules draw on [Alibaba Open Code Review](https://github.com/alibaba/open-code-review). Apply them alongside this repository’s own review instructions.

- Review the changed behavior. Read the callers and related configuration, migrations or tests before reporting a defect that depends on them.
- Report a concrete failure you can trace. Point to the changed line, explain what triggers the problem and say who or what it affects.
- Look for missing companion changes across files. Check what happens to existing data, on a retry, and when one step fails if the change affects those paths.
- Prioritize security issues, data loss, broken behavior and material performance problems. Skip style preferences and findings already covered by this repository’s automated checks.
<!-- repo-minder:shared-review-rules:end -->
