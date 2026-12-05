# winlogoncfg architecture

This is a legacy native Windows GUI around selected values in HKLM/SOFTWARE/Microsoft/Windows NT/CurrentVersion/Winlogon. It was designed around Windows NT/2000/XP/Server 2003-era behavior, not a current policy-management framework.

| Component | Responsibility |
| --- | --- |
| winlogoncfg.cpp | GUI/dialog handling, local/remote target selection, registry reads and writes, unsaved-state handling |
| winlogoncfg.rc, winlogoncfg.rc.h, icon | Dialog/menu resources and identifiers |
| HLP/CNT and RTF/HPJ files | Original WinHelp documentation and source |
| Makefile | Historical Windows executable build |

The UI loads the selected target registry into the form. RegConnectRegistry is used for remote access with the caller's existing permissions; no separate credential management or elevation is supplied. Saving iterates the form's fields, individually writing or deleting registry values. It is not a minimal changed-field update and there is no transaction, rollback or validation of future logon behavior.

The displayed values cover automatic logon defaults, session startup, logon-dialog settings and historical Windows File Protection. The WFP controls depend on readable existing values. A familiar value name does not establish that contemporary Windows honors it or that policy does not take precedence.

Plaintext DefaultPassword is a security boundary: hiding characters in the UI is not encrypted storage. The application can write a password even when automatic logon is disabled. Userinit/Shell modifications can disrupt logon. Keep those limitations explicit and avoid using real secrets in tests or diagnostics.

Shared WinStructured helpers and native libraries provide supporting Windows operations; application-specific registry policy and UI belong here. Historical compatibility options and help artifacts should not be mechanically modernized. No current OS support matrix is implied by compiler configuration or build success.
