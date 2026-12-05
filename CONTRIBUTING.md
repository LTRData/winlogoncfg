# Contributing to winlogoncfg

Read [AGENTS.md](AGENTS.md), [BUILD.md](BUILD.md) and [ARCHITECTURE.md](ARCHITECTURE.md). This is a legacy application with significant limitations on modern Windows. Prefer narrowly scoped, justified maintenance; new policy-management features or a redesign require maintainer agreement.

Describe the affected setting, registry type, target Windows version, local/remote behavior and compatibility effect. Reference applicable Windows documentation or target-specific observations; distinguish actual policy/logon behavior from a successful registry operation. Preserve historical documentation and do not claim modern support without evidence.

Test only against synthetic data or disposable isolated VMs with snapshots. Do not use real credentials, production registries or real remote computers. Review full-form save behavior, deletions, partial failures, access-denied paths and recovery before changing registry operations. Report actual commands, revisions, toolchain, results and unavailable configurations.

Preserve resource IDs, existing MIT attribution, shared dependency boundaries and warning policy. Avoid unrelated modernization, formatting or help rewrites. Maintain release and signing boundaries; maintainers decide merges and publication.
