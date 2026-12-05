# Building and verifying winlogoncfg

## Legacy build

The repository has a Microsoft NMAKE recipe, not a Visual Studio project or standalone automated test suite. Use a matching Windows C++ compiler, linker and resource compiler. Historical compiler/CRT options may require an older toolchain.

Arrange shared [include](https://github.com/LTRData/include) at ../include and in the compiler's include path. Supply matching winstrct.lib and winstrcp.lib through the linker search path, plus ntdllp.lib and the listed ../lib/minwcrt.lib prerequisite. Related support code resides in [libsrc](https://github.com/LTRData/libsrc). The [props](https://github.com/LTRData/props) repository documents shared historical MSVC settings, but its sheets are not automatically imported by this NMAKE build. Consult those repositories' BUILD.md files. The required compiled libraries and historical tools are not all bundled.

CPU comes from _BUILDARCH when unspecified, otherwise i386. Set the compiler target separately and create the CPU output directory. The makefile distinguishes i386 and ARM64 cases and uses DEBUG to select debug options. For example, from a matching x86 compiler command prompt with the required include/library paths:

```bat
mkdir i386
nmake CPU=i386
```

The executable is i386/winlogoncfg.exe. The resource compiler rebuilds winlogoncfg.res when needed from the dialog/menu/resource definitions and icon. A checked-in RES file is not proof of a current build. Do not run install: its destinations are maintainer-specific and are not needed for development validation.

## Historical help

The HLP/CNT files and original RTF/HPJ sources are retained. The executable calls WinHelp; the viewer is not generally available on modern Windows. Rebuilding the help is a separate historical Help Workshop task, not part of NMAKE. Read the RTF source separately if needed and preserve the original platform context.

## Safe verification

This is a legacy tool with significant modern-Windows limitations. Build success does not establish that the target system interprets its registry values as intended. Use a disposable isolated Windows VM, snapshot it before testing and ensure a recovery path. Avoid production or real remote registry access. Use synthetic values and dummy credentials only.

Where possible exercise form loading, target selection, cancellation, save/error handling and value-type/deletion semantics with controlled fixtures or a registry API harness. Inspect actual values and partial-failure behavior rather than relying on a successful save dialog. If testing actual Winlogon settings, use only a disposable VM and verify that logon remains recoverable. Do not test plaintext storage using actual passwords.

Record commands, revisions, toolchain, OS, architecture, expected and actual results, warnings and limitations. Distinguish compile/link, GUI launch, registry behavior and actual logon behavior. Do not infer modern support from an ARM64 build branch or a successful registry write.
