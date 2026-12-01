# 8086 Assembly Language Setup Guide

## VS Code + MASM/TASM + DOSBox

A practical guide to setting up an 8086 Assembly Language development environment for Computer Organization and Assembly Language (COAL).

This guide covers two environments:

1. Windows (Recommended)
2. WSL Ubuntu (Optional)

The primary workflow uses VS Code, the MASM/TASM extension, TASM and DOSBox.

---

# 1. Understanding the Required Tools

Before installing anything, understand the purpose of each tool.

| Tool | Purpose |
|---|---|
| Visual Studio Code | Writing and editing Assembly code |
| MASM/TASM Extension | Assembly language support, assembling, linking and running |
| TASM | Turbo Assembler, converts `.asm` source code into object code |
| TLINK | Links object files and creates executable programs |
| DOSBox | Emulates a DOS environment for running 8086 programs |

**Important:** DOSBox is not an assembler. Installing DOSBox alone does not allow you to compile Assembly programs.

The extension provides built-in DOS assembly workflows. Depending on the selected emulator and assembler, it can use bundled tools or external DOSBox installations.

---

# 2. Required Downloads

## 2.1 Visual Studio Code

Download:

https://code.visualstudio.com/

Install VS Code using the normal Windows installer.

## 2.2 DOSBox

Download from the official DOSBox website:

https://www.dosbox.com/download.php?main=1

For Windows:

1. Open the download page.
2. Select Windows 0.74-3 Win32 Installer.
3. Download the installer.
4. Run the installer.
5. Follow the installation wizard.
6. Keep the default installation location.

A typical installation location is:

`C:\Program Files (x86)\DOSBox-0.74-3`

To verify installation, open DOSBox from the Windows Start menu.

At this stage, DOSBox should open and display its DOS prompt.

## 2.3 MASM/TASM VS Code Extension

Open VS Code.

Press:

`Ctrl + Shift + X`

Search for:

`MASM/TASM`

Install:

**Basic Support for MASM/TASM**

Publisher: `xsro`

Official Marketplace:

https://marketplace.visualstudio.com/items?itemName=xsro.masm-tasm

Official GitHub repository:

https://github.com/dosasm/masm-tasm

This extension provides:

- Assembly syntax support
- Code formatting
- Basic diagnostics
- Emulator selection
- Assembler selection
- Run ASM Code
- Debug ASM Code

**Important:** Do not assume that installing the extension installs a separate system-wide TASM installation. The extension provides its own DOS assembly workflows and bundled resources.

---

# 3. Windows Setup (Recommended)

This is the primary setup for Windows users.

## Step 1: Install the Required Software

Make sure these are installed:

- Visual Studio Code
- DOSBox
- Basic Support for MASM/TASM extension

You do not need to install Ubuntu or WSL for this workflow.

## Step 2: Create an Assembly Project

Create a folder:

`Documents/Assembly`

Open this folder in VS Code.

Create a file:

`test.asm`

Your project structure:

```text
Assembly/
│
├── test.asm
│
├── programs/
│   ├── addition.asm
│   ├── subtraction.asm
│   ├── multiplication.asm
│   └── division.asm
│
└── practice/
    ├── conditions.asm
    ├── loops.asm
    ├── arrays.asm
    └── strings.asm
```

## Step 3: Configure the MASM/TASM Extension

Open VS Code.

1. Open Extensions.
2. Confirm that Basic Support for MASM/TASM is installed.
3. Open an `.asm` file.
4. Check the extension's status bar controls.
5. Select the appropriate emulator and assembler.

For the traditional COAL workflow, use:

- Emulator: DOSBox
- Assembler: TASM

The extension also documents a MASM + js-dos workflow.

The available choices depend on the installed extension version.

**Note:** You do not need to manually create a TASM directory or download random TASM executables before testing the extension's built-in workflow.

## Step 4: Create a Test Program

Open `test.asm` and write:

```asm
.MODEL SMALL
.STACK 100H

.DATA
    MSG DB 'Assembly setup is working!$'

.CODE
MAIN PROC

    MOV AX, @DATA
    MOV DS, AX

    LEA DX, MSG
    MOV AH, 09H
    INT 21H

    MOV AH, 4CH
    INT 21H

MAIN ENDP
END MAIN
```

Save the file using:

`Ctrl + S`

## Step 5: Run the Assembly Program

Do not use the normal C++ Play button for this workflow.

Instead:

1. Open `test.asm`.
2. Right-click inside the code editor.
3. Select `Open Emulator` if you want to open the DOS environment first.
4. Right-click again.
5. Select `Run ASM Code`.

The extension performs the required assemble, link and execution steps.

Expected output:

```text
Assembly setup is working!
```

## Step 6: Debugging

To debug an Assembly program:

1. Open the `.asm` file.
2. Right-click inside the editor.
3. Select `Debug ASM Code`.

The extension provides a debugging workflow for supported DOS assembly programs.

---

# 4. Understanding the Normal VS Code Play Button

The normal VS Code Play button does not automatically know how to compile `.asm` files.

C++ works because its compiler and execution tasks are configured separately.

Assembly requires its own assembler, linker and emulator workflow.

For this extension, the documented way to execute programs is:

`Right-click → Run ASM Code`

You can also configure custom VS Code tasks later if you want a keyboard shortcut or a custom build command.

Do not assume that pressing the C++ Play button will run Assembly code.

---

# 5. Optional: WSL Ubuntu Setup

This section is for users who want to work inside WSL Ubuntu.

**Important:** Installing DOSBox in WSL is different from installing it in Windows.

A DOSBox installation inside Windows is not automatically the same as a Linux DOSBox installation inside WSL.

## Step 1: Open WSL Ubuntu

Open your Ubuntu terminal.

Update package information:

```bash
sudo apt update
```

## Step 2: Install DOSBox

Run:

```bash
sudo apt install -y dosbox
```

This installs the Linux version of DOSBox.

## Step 3: Verify Installation

Run:

```bash
dosbox
```

If DOSBox opens successfully, the Linux installation is working.

To exit DOSBox:

```text
exit
```

**Important:** If DOSBox cannot open a graphical window, your WSL graphical environment needs to be configured.

Windows 11 with WSLg generally provides Linux GUI support. On Windows 10, graphical application support may require a separate X server such as VcXsrv.

Do not continue with the graphical extension workflow until DOSBox can open successfully inside WSL.

## Step 4: Install the VS Code Extension in WSL

Open your WSL project in VS Code.

From the Extensions panel:

1. Search for `Basic Support for MASM/TASM`.
2. Install or enable it in the WSL Ubuntu environment.
3. Open an `.asm` file.
4. Check whether the extension is active in the remote environment.

The extension must be available to the environment in which VS Code runs its extension host.

## Step 5: Create a WSL Assembly Project

In Ubuntu:

```bash
mkdir -p ~/Assembly/programs
cd ~/Assembly
```

Open the folder in VS Code:

```bash
code .
```

Create:

`test.asm`

Use the same test program from the Windows section.

## Step 6: Configure the DOSBox Emulator

The extension needs access to a DOSBox executable in the environment where it is running.

For WSL, the executable is normally:

```text
dosbox
```

Check its location:

```bash
which dosbox
```

Example output:

```text
/usr/bin/dosbox
```

If the extension requires an executable path, use the path returned by this command.

Also ensure that the WSL graphical display is working.

## Step 7: Run the Program

Once the extension recognizes the DOSBox executable:

1. Open `test.asm`.
2. Right-click inside the editor.
3. Select `Open Emulator` if available.
4. Select `Run ASM Code`.

The extension should assemble, link and execute the program using its configured DOS assembly workflow.

**WSL limitation:** WSL setup depends on graphical display support and the extension's compatibility with the remote environment. If it does not work, use the Windows-native setup in Section 3. Both environments do not need to be installed simultaneously.

---

# 6. Manually Understanding TASM Commands

The extension can automate the build process, but understanding the manual commands is useful for COAL.

In a DOS environment with TASM and TLINK available:

```dos
TASM test.asm
```

This assembles the source file and generates:

```text
test.obj
```

Next:

```dos
TLINK test.obj
```

This links the object file and generates:

```text
test.exe
```

Finally:

```dos
test.exe
```

This executes the program.

The complete manual workflow is:

```text
Source Code (.asm)
        |
        v
     TASM
        |
        v
   Object File (.obj)
        |
        v
     TLINK
        |
        v
 Executable (.exe)
        |
        v
     DOSBox
        |
        v
    Program Output
```

These commands require TASM and TLINK to be available in the DOS environment. DOSBox alone does not provide them.

---

# 7. Understanding the Test Program

### .MODEL SMALL

Defines the small memory model.

### .STACK 100H

Reserves 256 bytes for the stack.

### .DATA

Defines the data segment.

### MSG DB

Stores the message in memory.

The `$` character marks the end of a string for DOS interrupt 21H function 09H.

### .CODE

Defines the code segment.

### MOV AX, @DATA

Loads the address of the data segment into AX.

### MOV DS, AX

Initializes the data segment register.

### MOV AH, 09H

Selects DOS function 09H to display a string.

### INT 21H

Calls the DOS interrupt.

### MOV AH, 4CH

Selects the DOS function to terminate the program.

---

# 8. Common Problems and Solutions

## Problem 1: Coding Language Not Supported

**Reason:** The normal VS Code Play button does not have an Assembly execution configuration.

**Solution:**

Use:

`Right-click → Run ASM Code`

## Problem 2: DOSBox Does Not Open

Check:

- DOSBox is installed.
- The executable path is correct.
- The extension is configured to use DOSBox.
- The graphical environment is available.

## Problem 3: TASM Command Not Found

**Reason:** DOSBox does not include TASM automatically.

**Solution:**

Check the extension's selected assembler and bundled workflow.

If using manual DOS commands, ensure TASM and TLINK are available in the DOS environment.

## Problem 4: Extension Options Are Missing

Check:

- The extension is enabled.
- The file extension is `.asm`.
- The editor is using the `assembly` language mode.
- The extension is installed in the correct VS Code environment.
- The installed extension version supports the selected workflow.

## Problem 5: Code Does Not Compile

Check:

- Assembler selection.
- Correct Assembly syntax.
- Proper labels and directives.
- Correct program structure.
- Whether the code is compatible with the selected assembler.

---

# 9. Recommended Project Structure

For academic practice, use:

```text
8086-Assembly/
│
├── README.md
│
├── programs/
│   ├── addition.asm
│   ├── subtraction.asm
│   ├── multiplication.asm
│   ├── division.asm
│   └── comparison.asm
│
├── conditions/
│   ├── if_else.asm
│   ├── conditional_jumps.asm
│   └── nested_conditions.asm
│
├── loops/
│   ├── basic_loop.asm
│   ├── nested_loop.asm
│   └── counter_loop.asm
│
├── arrays/
│   ├── array_input.asm
│   └── array_sum.asm
│
└── practice/
    ├── test.asm
    └── larger_number.asm
```

---

# 10. Final Checklist

## Windows

- [ ] VS Code installed.
- [ ] DOSBox installed.
- [ ] MASM/TASM extension installed.
- [ ] Emulator selected.
- [ ] Assembler selected.
- [ ] `.asm` file created.
- [ ] `Run ASM Code` option available.
- [ ] Test program executes successfully.

## WSL Ubuntu (Optional)

- [ ] WSL Ubuntu installed.
- [ ] DOSBox installed using APT.
- [ ] DOSBox GUI opens successfully.
- [ ] MASM/TASM extension installed in WSL.
- [ ] Correct emulator executable configured.
- [ ] `.asm` file created.
- [ ] Test program executes successfully.

---

# Useful Resources

1. VS Code: https://code.visualstudio.com/
2. DOSBox: https://www.dosbox.com/download.php?main=1
3. MASM/TASM Extension: https://marketplace.visualstudio.com/items?itemName=xsro.masm-tasm
4. Extension GitHub: https://github.com/dosasm/masm-tasm

---

## Final Recommendation

For regular 8086 Assembly coursework, Windows + VS Code + MASM/TASM extension + DOSBox is the recommended starting point.

Use the extension's `Run ASM Code` command rather than the standard C++ Play button.

Keep WSL as an optional environment for Linux-based development and experimentation.