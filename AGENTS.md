# winlogoncfg agent instructions

Read [README.md](README.md), [BUILD.md](BUILD.md), [ARCHITECTURE.md](ARCHITECTURE.md) and [CONTRIBUTING.md](CONTRIBUTING.md). This is a legacy Windows registry-editing application with significant limitations on current Windows versions. Keep maintenance scoped; do not turn it into a modern policy or credential-management application without explicit maintainer direction.

- Preserve the historical context of the Winlogon registry interface and WinHelp documentation. Verify target-specific Windows behavior before making compatibility claims. Saving a registry value successfully does not establish that Windows honors it.
- Treat registry edits as consequential system changes. Save processes the whole form, including unedited controls; empty fields and indeterminate states can delete values. Individual writes can partially succeed. Do not silently change these semantics or claim transactional behavior.
- The DefaultPassword value is plaintext, and the password mask only affects display. Never expose real credentials in tests, logs, screenshots or reports. Do not broaden automatic-logon behavior or weaken access controls.
- Preserve local/remote target identification, registry types, access checks, error handling and handle lifetimes. Remote access uses the caller's existing rights. Changes to Shell and Userinit can prevent normal logon.
- Verify with disposable Windows VMs and synthetic registry data. Never exercise real logon, security or remote-machine configuration changes on a production system. Report actual build and runtime coverage, and unverified platforms.
- Preserve resource IDs, historical help sources, existing MIT terms, native interface and shared dependency conventions. Follow local code style and warning policy; coordinate shared fixes in include/libsrc/props.
- Do not change release/signing/publishing policy or merge PRs without authorization.
