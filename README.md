<h1 align="center">Segger Embedded Studio - ARM and RISC-V C/C++ IDE on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-06b6d4?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Segger Embedded Studio - embedded C/C++ IDE, J-Link debugger, ARM Cortex toolchain, RISC-V firmware</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Segger Embedded Studio on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://geraldarora.github.io/segger-embedded-studio/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Segger Embedded Studio

Segger Embedded Studio is a commercial C/C++ integrated development environment from SEGGER Microcontroller for ARM and RISC-V microcontrollers. It bundles a compiler toolchain, project system, and debugger integration, with native support for J-Link probes and a range of vendor device packs used in embedded firmware work.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core x86-64 | Quad-core x86-64 |
| RAM | 4 GB | 8 GB or more |
| GPU | Any DirectX 9 capable adapter | 1080p display adapter |
| Storage | 2 GB free for IDE and toolchain | 10 GB free SSD |
| Debug probe | SEGGER J-Link (any model) | J-Link with latest firmware |

## Recipes

### Recipe 1: Create a new executable project for a Cortex-M target

Start a bare-metal firmware project from a vendor device package.
​
1. Open **File > New Project** and choose **Create New Project**.
2. Pick a target from the device tree, for example a Cortex-M4 part from the vendor list.
3. Select **Executable** as the project type and name the solution.
4. Confirm the toolchain and linker script defaults, then click **Finish**.

**Gotcha:** If your exact part is missing, pick the closest family member and edit the memory map in the linker script before building.

### Recipe 2: Attach a J-Link probe and start a debug session

Connect the target and step through firmware under the debugger.

1. Open **Target > Options** and confirm the J-Link connection settings.
2. Power the board and connect the probe over USB.
3. Choose **Debug > Start Debugging** to build and download.
4. Use **Debug > Step Over** and set breakpoints from the editor gutter.

**Gotcha:** J-Link firmware must match the installed IDE version; run **J-Link > Update Firmware** if the session refuses to start.

### Recipe 3: Build with Ninja or Make instead of the internal builder
​
Switch to an external build system for CI or scripted builds.

1. Open **Project > Options** and select the **Build** category.
2. Set the build system to **Makefile** or **Ninja**.
3. Point the project at your generated makefile or build.ninja file.
4. Rebuild with **Build > Build Solution** to confirm the mapping.

**Gotcha:** External build systems bypass the IDE's dependency scan, so changed headers may need a clean rebuild.

### Recipe 4: Import an existing IAR or Keil project

Bring an existing workspace into Segger Embedded Studio.

1. Choose **File > Import Project** and select the IAR or Keil project file.
2. Review the detected source files and include paths in the import dialog.
3. Fix any toolchain-specific macros or startup files flagged in the log.
4. Build and resolve remaining compiler warnings before debugging.

**Gotcha:** Intrinsic functions and pragmas from other toolchains usually need manual replacement; the importer does not translate them.

### Recipe 5: Add a source file to an existing project and rebuild

Extend a project with new C or C++ sources.

1. Right-click the source folder in the **Project Explorer**.
2. Choose **Add New File** or **Add Existing File** and pick the .c or .cpp.
3. Confirm the file appears under the correct build target.
4. Press **F7** to compile the changed file only.

**Gotcha:** Files added to a folder outside the target's group may not compile; check the target membership in the file's properties.

### Recipe 6: Set up flash download and run without debugging
​
Program the target and let it run free.

1. Open **Target > Options > Debug** and select the correct J-Link.
2. In the **Loader** section, choose the target flash algorithm.
3. Use **Target > Download** to write the built image.
4. Reset the board with **Target > Reset** and observe the output.

**Gotcha:** A flash algorithm for the wrong part can leave the device unresponsive; verify the algorithm against the exact part number.

## FAQ

### Can I use Segger Embedded Studio with a non-SEGGER debug probe?

Debug support is built around J-Link. Other CMSIS-DAP or vendor probes may work through GDB server, but the integrated debugger expects a J-Link connection.

### Does Segger Embedded Studio generate its own makefiles?

Yes. The project system can export a makefile and Ninja build files, which is useful for CI pipelines that build outside the IDE.

### Where does the IDE store downloaded device packages?

Device support packs are installed under the SEGGER installation directory and updated through the package manager in the IDE.

### Can I open the same solution on Windows and Linux?

Solution and project files are cross-platform. Keep absolute paths out of the settings so the workspace resolves on both systems.

## Notes

Segger Embedded Studio and J-Link are products of SEGGER Microcontroller GmbH. ARM, Cortex, RISC-V, IAR, and Keil are trademarks of their respective owners. This page provides task guidance only and is not affiliated with SEGGER.

<!-- m:e96f5f8e61 -->

