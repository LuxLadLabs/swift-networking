# Dependencies

Every direct dependency: its tier, where it is used and why (ADR 0018 dependency policy,
in `flock-end-docs`). A pull request that adds a dependency updates this file.

Tiers: 1 = Apple platform frameworks (not listed); 2 = Apple-maintained open source;
3 = anything else, which needs an ADR before it ships. Test-only packages and build
tools are listed too.

| Dependency | Version | Tier | Where | Why |
| --- | --- | --- | --- | --- |
