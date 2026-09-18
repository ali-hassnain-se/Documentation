# 8086 Assembly Language Setup Guide

## VS Code + DOSBox + MASM/TASM

A comprehensive guide to configuring a **free and practical 8086 Assembly Language environment** for **Computer Organization and Assembly Language (COAL)** using Visual Studio Code, DOSBox, and MASM/TASM.

---

## 📌 Prerequisites

Before starting, make sure you have:

* [Visual Studio Code](https://code.visualstudio.com/) installed.
* Basic understanding of running commands in **Terminal / Command Prompt**.
* A working internet connection for downloading the required tools.

---

# 🛠️ Step 1: Install VS Code Extension

1. Open **Visual Studio Code**.

2. Open the **Extensions** tab using:

   ```text
   Ctrl + Shift + X
   ```

3. Search for:

   ```text
   MASM/TASM
   ```

4. Install the **MASM/TASM** extension developed by **clcxsrolau**.

> **Note:** Make sure you select the correct extension before installing.

---

# ⚙️ Step 2: Environment Configuration

There are two possible setups depending on how you are using VS Code.

* **Case A:** VS Code is running through **WSL (Ubuntu)**.
* **Case B:** VS Code is running directly on **Windows**.

---

## 🔹 Case A: Using WSL (Ubuntu)

If you are using VS Code with WSL and you can see:

```text
WSL: Ubuntu
```

at the bottom-left corner of VS Code, follow these steps.

### 1. Install DOSBox in WSL

Open the WSL terminal inside VS Code and run:

```bash
sudo apt update && sudo apt install -y dosbox
```

If you are asked for a sudo password, enter your Linux user's password.

---

### 2. Verify DOSBox Installation

After installation, run:

```bash
dosbox
```

If DOSBox is installed correctly, a DOSBox window should open.

Inside DOSBox, type:

```text
exit
```

to close it.

---

### 3. Configure the VS Code Extension

Open VS Code Settings:

```text
Ctrl + ,
```

Search for:

```text
masmtasm.dosbox.path
```

If you are working inside the WSL environment, make sure the setting is configured for the **Remote [WSL: Ubuntu]** environment.

Set the DOSBox command/path according to your installation. For example:

```text
dosbox
```

---

# 🔹 Case B: Using VS Code Directly on Windows

If you are **not using WSL**, and VS Code is running normally on Windows, follow this setup.

### 1. Install DOSBox on Windows

Download and install DOSBox for Windows.

Use the default installation location if offered, for example:

```text
C:\Program Files (x86)\DOSBox-0.74-3
```

> **Note:** The exact installation path may be different depending on the DOSBox version and your installation choices.

---

### 2. Configure MASM/TASM Extension

Open VS Code Settings:

```text
Ctrl + ,
```

Search for:

```text
masmtasm
```

Under the extension settings, configure:

* **Mode:** DOSBox
* **Default Assembler:** MASM-v6.11

You can also select **TASM** if your course or setup uses Turbo Assembler.

> **Important:** The exact available assembler options depend on the MASM/TASM extension and the assembler files installed on your system.

---

# 🧪 Step 3: Create a Test Assembly Program

Create a new file in VS Code named:

```text
test.asm
```

Paste the following code:

```asm
.model small
.stack 100h

.data
    msg db 'Assembly setup is running successfully!$'

.code
main proc

    mov ax, @data
    mov ds, ax

    mov dx, offset msg
    mov ah, 09h
    int 21h

    mov ah, 4Ch
    int 21h

main endp
end main
```

---

# ▶️ Step 4: Run the Assembly Program

After saving `test.asm`:

1. Right-click inside the Assembly code.

2. Look for:

   ```text
   Run ASM code
   ```

3. Select it.

Depending on the extension configuration, you may also be able to use:

```text
Shift + F5
```

If everything is configured correctly, DOSBox should open and execute the program.

You should see:

```text
Assembly setup is running successfully!
```

---

# 🐛 Step 5: Debug the Assembly Program

If your extension supports debugging, you can use:

```text
Debug ASM code
```

This can help you inspect things such as:

* Registers
* Memory
* Instructions
* Program execution

This is particularly useful when learning **8086 Assembly Language** because you can observe how instructions affect registers and memory.

---

# 🧠 Understanding the Test Program

The test program demonstrates some basic 8086 Assembly concepts.

### `.model small`

Defines the memory model used by the program.

```asm
.model small
```

---

### `.stack 100h`

Reserves stack space for the program.

```asm
.stack 100h
```

`100h` is hexadecimal for **256 bytes**.

---

### `.data`

Starts the data segment.

```asm
.data
```

The message is stored here:

```asm
msg db 'Assembly setup is running successfully!$'
```

The `$` is important because DOS interrupt `21h` function `09h` uses `$` as the end-of-string marker.

---

### `.code`

Starts the code segment:

```asm
.code
```

---

### Initialize the Data Segment

```asm
mov ax, @data
mov ds, ax
```

These instructions initialize the `DS` register so the program can access variables stored in the data segment.

---

### Display the Message

```asm
mov dx, offset msg
mov ah, 09h
int 21h
```

Here:

* `DX` receives the address of `msg`.
* `AH = 09h` selects the DOS function for displaying a `$`-terminated string.
* `int 21h` calls the DOS interrupt.

---

### Exit the Program

```asm
mov ah, 4Ch
int 21h
```

`AH = 4Ch` selects the DOS function used to terminate the program.

---

# ✅ Expected Output

If the setup is working correctly, DOSBox should display:

```text
Assembly setup is running successfully!
```

---

# 🔧 Common Problems

## DOSBox Does Not Open

Make sure DOSBox is installed correctly and that the extension is configured to use the correct DOSBox executable/command.

---

## `Run ASM code` Is Not Available

Check that:

1. The **MASM/TASM** extension is installed.
2. Your file has the `.asm` extension.
3. The extension is configured correctly.
4. An assembler such as MASM or TASM is available to the extension.

---

## Assembly Code Does Not Compile

Check the following:

* Correct assembler is selected.
* MASM/TASM files are available.
* Your source code uses syntax supported by the selected assembler.
* There are no spelling or syntax errors.

---

# 📁 Recommended Project Structure

You can organize your Assembly projects like this:

```text
8086-Assembly/
│
├── README.md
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
    ├── loops.asm
    ├── arrays.asm
    └── strings.asm
```

---

# 🎯 Final Checklist

Before starting your COAL Assembly programming, make sure:

* [ ] VS Code is installed.
* [ ] MASM/TASM extension is installed.
* [ ] DOSBox is installed.
* [ ] MASM or TASM is configured.
* [ ] A `.asm` file can be created.
* [ ] `Run ASM code` works.
* [ ] The test program executes successfully.
* [ ] DOSBox displays the expected message.

---

## 🚀 You're Ready!

If the test program displays:

```text
Assembly setup is running successfully!
```

then your **8086 Assembly Language environment is ready for COAL programming**.

You can now start practicing:

* Registers
* MOV instruction
* ADD / SUB
* MUL / DIV
* Loops
* Conditional jumps
* Arrays
* Strings
* Procedures
* DOS interrupts
* Memory addressing
* Stack operations
