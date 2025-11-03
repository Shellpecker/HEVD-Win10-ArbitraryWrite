# HEVD Arbitrary Write - PoC

This repository contains a compact, lab-focused proof‑of‑concept demonstrating an arbitrary write primitive against the HackSys Extreme Vulnerable Driver (HEVD). It provides small, well-documented C examples and helper utilities commonly useful when exploring kernel objects, handles and tokens in a controlled research environment.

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

# Recommended workflow
1. Create a VM snapshot.
2. Confirm the target Windows build (`winver`) and gather kernel symbol information if needed.
3. Update offsets/constants in exploit.c to match the target build.
4. Build with MSBuild or Visual Studio.
5. Run the PoC inside the VM and observe behavior. If the kernel crashes, revert to the snapshot and iterate.

# Usage
- This code is sample/research code. Read the source and comments before running anything.
- Use in a controlled VM or isolated lab environment only.
- Ensure offsets (e.g. EPROCESS token offsets) are correct for the target Windows build — these change between Windows versions and updates.

# Third-party headers / attribution

This project uses header files and helper definitions sourced from the [winsiderss / systeminformer project](https://github.com/winsiderss/systeminformer/tree/master).




# Safety & Legal

- You are responsible for ensuring you have authorization to test any target system.
- Kernel-level experimentation can crash systems and corrupt data — take snapshots and backups before testing.
