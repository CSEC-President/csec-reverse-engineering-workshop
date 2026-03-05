# CSEC Reverse Engineering Workshop

A hands-on introduction to reverse engineering Windows binaries using IDA Free.

## Prerequisites

- Computer with internet connection
- Basic understanding of the lecture materials
- macOS, Windows, or Linux
- ~2GB disk space for IDA Free

## Workshop Structure

This workshop teaches reverse engineering by cracking two Windows binaries of increasing difficulty. You'll use IDA Free to disassemble, analyze, and understand program logic without source code. No prior RE experience required.

---

## Quick Start

### Step 1: Install IDA Free

**Download IDA Free**: https://hex-rays.com/ida-free

IDA Free includes an x86/x64 disassembler and a cloud-based decompiler (F5). This is all you need for the workshop.

**Windows**: Run the installer, accept defaults.

**macOS**: See [macOS Setup](#macos-setup-homebrew--wine) below. You'll need Homebrew and Wine to run the crackmes (IDA itself runs natively on macOS).

**Linux**: Run the installer. You'll need Wine to run the crackmes.

### Step 2: Download the Crackmes

**CrackMe 4** (Trial Period Bypass): https://crackinglessons.com/crackme-4/

**CrackMe 5** (Serial Key Generation): https://crackinglessons.com/crackme-5/

**Password to unzip both files**: `crackinglessons.com`

### Step 3: Run and Analyze

**Windows**:
```bash
# Just double-click the exe, or from terminal:
CrackMe4.exe
```

**macOS/Linux** (requires Wine):
```bash
wine64 CrackMe4.exe
```

Launch the crackme, observe its behavior, then open the binary in IDA Free and start reversing.

---

## macOS Setup: Homebrew + Wine

macOS cannot run Windows `.exe` files natively. Wine is a compatibility layer that lets you run Windows binaries without a VM.

### Install Homebrew

Homebrew is a package manager for macOS. If you already have it, skip this step.

```bash
# Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Follow the instructions printed on your screen to finish setup

# Verify installation
brew --version
```

### Install Wine

```bash
# Install Wine
brew reinstall --cask gcenx/wine/wine-crossover

# Verify installation
wine64 --version
```

**Common Issues**:
- If macOS blocks Wine on first launch: System Settings → Privacy & Security → click "Allow Anyway"
- If `wine64` is not found after installation, close and reopen your terminal
- Apple Silicon (M1/M2/M3) Macs: Wine uses Rosetta 2 translation. If prompted, install Rosetta

### Test Your Setup

```bash
# Navigate to the folder where you extracted the crackme
cd /path/to/crackme

# Run the crackme
wine64 CrackMe4.exe
```

You should see a Windows GUI window appear. If it does, you're ready.

---

## Workshop Exercises

### Exercise 1: CrackMe 4 (Trial Period Bypass)

A GUI-based crackme simulating a 30-day trial period, written in Visual Studio 2017 using the Win32 API.

**Objectives**:
1. Crack it to extend the trial beyond 30 days
2. In the About screen, also extend the display beyond 30 days

```bash
# Windows
CrackMe4.exe

# macOS/Linux
wine64 CrackMe4.exe
```

---

### Exercise 2: CrackMe 5 (Serial Key Generation)

A GUI-based crackme that generates a serial key based on a username, written in Visual Studio 2017 using the Win32 API.

**Objectives**:
1. Enter your first name
2. Crack the software to find a valid serial key for your name

```bash
# Windows
CrackMe5.exe

# macOS/Linux
wine64 CrackMe5.exe
```

---

## Debugging Tips

If you're stuck:
1. Start with Strings (Shift+F12). Success/failure messages are breadcrumbs that lead you to the core logic.
2. Use cross-references (X) religiously. If you find an interesting string, xref it. If you find the function that uses it, xref that function too. Follow the trail.
3. Press F5 to decompile. The pseudocode view is often easier to read than raw assembly, especially for understanding algorithm logic.
4. Rename everything (N). As you figure out what functions and variables do, rename them. It makes the binary dramatically easier to read.
5. If a function has many branches, switch to Graph View (Space) to visualize the control flow.

---

## IDA Free Cheat Sheet

### Annotation

| Shortcut | What it does |
|----------|-------------|
| `N` | Rename a label, variable, or function |
| `:` | Add an inline comment |
| `F5` | Decompile to pseudocode (cloud decompiler) |

### Searching

| Shortcut | What it does |
|----------|-------------|
| `Alt+T` | Text search across the disassembly |
| `Alt+B` | Search for byte sequence or string in hex |

### Navigation

| Shortcut | What it does |
|----------|-------------|
| `G` | Jump to address |
| `Shift+F12` | Open strings window |
| `X` | Show cross-references ("where is this used?") |
| `Space` | Toggle between graph view and linear view |
| `Enter` (or click) | Enter a function |
| `Esc` | Go back (return from function / previous position) |
| `Ctrl+Enter` | Go forward in navigation history |

### Data Conversion

| Shortcut | What it does |
|----------|-------------|
| `R` | Convert value to character |
| `A` | Convert data to ASCII string |
| `H` | Convert value to hexadecimal |
| `B` | Convert value to binary |

---

## Patching Binaries (Optional / Advanced)

If you want to modify the binary directly (not required for the workshop, but useful to know):

### Using IDA

1. Edit → Patch program → Assemble (change an instruction)
2. Edit → Patch program → Apply patches to input file

### Using a Hex Editor

1. Note the offset of the bytes you want to change
2. Open the binary in a hex editor (HxD on Windows, `hexedit` on Linux/macOS)
3. Modify the bytes and save

**Why this matters**: Patching is one approach to cracking. Instead of finding the correct serial key, you can modify the program to accept any key. Both approaches teach you different things about the binary.

---

## Useful x86 Patterns to Recognize

These patterns appear constantly in crackmes:

**String comparison loop**:
```
CMP byte [register + offset], value
JNE failure_label
```
The program is checking characters one by one against expected values.

**Numeric comparison (trial period, key validation)**:
```
CMP EAX, 0x1E        ; 0x1E = 30 in decimal
JG  expired_label     ; Jump if greater than 30
```
A value is being compared against a threshold.

**Function return check**:
```
CALL some_function
TEST EAX, EAX        ; Check if return value is 0
JZ   failure_label    ; Jump to failure if zero
```
A validation function returns 0 for failure, nonzero for success.

**XOR EAX, EAX**:
```
XOR EAX, EAX         ; Set EAX to 0 (common idiom)
```
This zeros out a register. Faster and shorter than `MOV EAX, 0`.

---

## Disclaimer

**Educational Purpose**: This workshop teaches reverse engineering concepts for educational purposes only. The crackmes used are purpose-built challenges designed for learning.

**Your Responsibility**: You are solely responsible for your actions. The instructor and workshop organizers accept no responsibility for:
- System instability, crashes, or data loss from running this software
- Use of these techniques on software you do not have authorization to reverse engineer
- Any consequences arising from misuse of reverse engineering skills

**Legal Note**: Reverse engineering for security research, education, and interoperability is generally protected, but always ensure you have proper authorization before analyzing real-world software.

By participating, you acknowledge understanding these terms and accept full responsibility for your use of these techniques.

---

## Additional Resources

### Practice
- [crackmes.one](https://crackmes.one) - Community-uploaded RE challenges across all difficulty levels, with user-submitted solutions
- [CrackingLessons.com](https://crackinglessons.com/) - Source of this workshop's challenges, with additional crackmes and tutorials
- [picoCTF](https://play.picoctf.org) - Carnegie Mellon's CTF platform with hundreds of beginner-friendly RE challenges
- [Microcorruption](https://microcorruption.com) - Browser-based RE challenges with a built-in debugger, no tools to install (by Trail of Bits)
- [Nightmare](https://guyinatuxedo.github.io/) - 90+ real CTF RE challenges with detailed writeups, progressing from assembly basics through heap exploitation
- [Flare-On Archives](https://github.com/fareedfauzi/Flare-On-Challenges) - All past binaries and solutions from Mandiant's annual RE CTF (2014-2024), considered one of the hardest

### Courses
- [OST2: x86-64 Assembly (Arch1001)](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Arch1001_x86-64_Asm+2021_v1/about) - Foundation x86-64 assembly, prerequisite for all RE work
- [OST2: Introductory IDA (Dbg1101)](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1101_IntroIDA+2024_v1/about) - Hands-on introduction to IDA Pro for disassembly and debugging
- [Malware Unicorn RE101](https://malwareunicorn.org/workshops/re101.html) - Self-paced browser labs covering PE format, x86, and static/dynamic analysis
- [pwn.college](https://pwn.college) - Arizona State University's structured RE and binary exploitation platform with hundreds of challenges

### Books
- "Reverse Engineering for Beginners" by Dennis Yurichev ([free PDF](https://beginners.re/RE4B-EN.pdf)) - 1,000+ pages covering x86, x64, ARM disassembly with compiler output analysis (CC BY-SA 4.0)
- "x86-64 Assembly Language Programming with Ubuntu" by Ed Jorgensen ([free PDF](http://www.egr.unlv.edu/~ed/assembly64.pdf)) - University textbook (367pp) on x86-64 Linux assembly

### Reference
- [Felix Cloutier's x86 Reference](https://www.felixcloutier.com/x86/) - Searchable x86/x64 instruction set reference derived from Intel manuals
- [Corkami PE Visual Posters](https://github.com/corkami/pics) - Visual walkthroughs of PE internals by Ange Albertini
- [IDA Pro Shortcuts PDF](https://hex-rays.com/products/ida/support/freefiles/IDA_Pro_Shortcuts.pdf) - Official Hex-Rays keyboard shortcuts reference

### Tools
- [Ghidra](https://github.com/NationalSecurityAgency/ghidra/releases) - NSA's open-source RE tool with full decompiler, free alternative to IDA Pro
- [x64dbg](https://github.com/x64dbg/x64dbg/releases) - Open-source Windows debugger for dynamic analysis and malware RE
- [Detect It Easy](https://github.com/horsicq/DIE-engine/releases) - Identifies compilers, packers, and protectors, essential for triage
- [CyberChef](https://gchq.github.io/CyberChef/) - Browser-based toolkit for encoding, decoding, and data analysis

### Video
- [LiveOverflow](https://www.youtube.com/@LiveOverflow) - Gold standard for binary exploitation and RE education
- [OALabs](https://www.youtube.com/c/OALabs) - Real-world malware RE using IDA and x64dbg
- [hasherezade](https://www.youtube.com/c/hasherezade) - PE internals, unpacking, and malware analysis

---

Author: Sasha Zyuzin

Good luck! 🔍