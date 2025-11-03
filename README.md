# Kernel Exploitation Boilerplate

Lightweight boilerplate for kernel-exploitation research and PoC development.
Contains helper code to query system handle information, walk kernel structures, and other small utilities useful when analysing Windows kernel objects in a lab environment.

> [!NOTE]  
> This repository is intended only for defensive security research, education, and authorized testing in isolated lab environments. Do not use it to attack systems you do not own or have explicit permission to test. The authors are not responsible for any misuse.

# Features

- Small, focused C examples for working with SystemHandleInformation, EPROCESS tokens, etc.
- Minimal dependencies — designed to build with Visual Studio / MSBuild on Windows.
- Intended as a starting point; adapt and extend for your lab-only experiments.

# Requirements

- Windows (x64 recommended)
- Visual Studio / MSBuild with the Windows SDK installed
- Developer command prompt (optional, but convenient)

# Build

Open a Developer Command Prompt for Visual Studio (or PowerShell with MSBuild on PATH) and run:
```console
msbuild exploit.vcxproj /p:Configuration=Release
```
Or open the exploit.vcxproj in Visual Studio and build the Release configuration.

# Project layout
```console
.
├─ exploit.c             # main PoC / examples
├─ exploit.vcxproj       # MSBuild project file
├─ README.md
└─ LICENSE (optional)
```

# Usage
- This code is sample/research code. Read the source and comments before running anything.
- Use in a controlled VM or isolated lab environment only.
- Ensure offsets (e.g. EPROCESS token offsets) are correct for the target Windows build — these change between Windows versions and updates.

# Third-party headers / attribution

This project uses header files and helper definitions sourced from the [winsiderss / systeminformer project](https://github.com/winsiderss/systeminformer/tree/master).




# Safety & Legal

- You are responsible for ensuring you have authorization to test any target system.
- Kernel-level experimentation can crash systems and corrupt data — take snapshots and backups before testing.
