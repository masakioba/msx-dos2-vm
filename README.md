**English** | [日本語 (Japanese)](README_ja.md)  
# MSX-DOS2 VM with BDS C for Web Ver 0.3

[Open MSX-DOS2 Virtual Machine](https://masakioba.github.io/msx-dos2-vm/msxdos2vm.html)

### I finally did something I should have done over 20 years ago.

## [NonromMSXweb](https://github.com/masakioba/NonromMSXweb) might serve as an alternative.
A new MSX-compatible environment project, "[NonromMSXweb](https://github.com/masakioba/NonromMSXweb)", has incorporated the components of this project, excluding the machine-language monitor.
NonromMSXweb includes an MSX-BASIC-compatible interpreter, offers enhanced MSX-BIOS support, and provides compatibility for FM and PSG sound sources as well as VDP9938-based graphics, aiming to run a wide range of MSX programs.

The current project, "MSX-DOS2 VM with BDS C for Web", provides only a minimal MSX environment—sufficient for running MSX-C 1.2.
This project is suitable for executing CP/M applications that do not rely on machine-specific features.
For applications that utilize MSX-specific features, please use NonromMSXweb.

## Version 0.1
December 26, 2026.  
- Added support for MSX-C 1.2, which requires MSX-DOS 2.
- Added support for the CP/M version of SLR Systems Z80ASM.
- Tested Z80 and 8080 instruction behavior and fixed the DAA instruction.
- Improved the shell, the vi-style editor, and the user interface.

## Overview

This browser-based MSX-DOS 2 compatible environment is intended for R800 and Z80 development, including C and assembly programming. It comes with a machine-code monitor, the BDS C compiler, and a full-screen text editor. It also supports MSX-C 1.2 and Microsoft M80.

The VM is designed to run text-based applications without the original MSX-DOS system files or MSX ROMs. MSX-BASIC is unsupported. The shell, built-in commands, text editor, and machine-code monitor run directly in JavaScript.

[![Screenshot](jpeg/msxdos2vm.jpeg)](jpeg/msxdos2vm.jpeg)

## Highlights

- A browser-based MSX-DOS 2 compatible environment that requires no original MSX ROMs or system files. It may be the first publicly available implementation of this kind.
- Support for MSX-C 1.2, which requires MSX-DOS 2 and has historically been harder to run outside that environment.
- An R800/Z80 machine-code monitor.
- A full-screen editor that implements a subset of the standard Unix editor vi.
- A built-in BDS C toolchain.
- Text copy and paste through the host clipboard, including on Windows.
- Drag-and-drop import of individual files and export with the DOWNLOAD command.
- A shell that takes cues from MS-DOS, Windows cmd.exe, and Unix.
- A virtual disk saved in the browser.

## Tested software

| Software | Target OS | Developer / Version | Status |
| --- | --- | --- | --- |
| BDS C | CP/M | BD Software | Tested |
| M80 / L80 | CP/M | Microsoft | Tested |
| ZSM | CP/M | Zilog/Mostek Z80 Assembler 3.4 | Tested |
| Z80ASM 1.32 | CP/M | SLR Systems | Tested |
| MSX-C 1.2 | MSX-DOS 2 | ASCII | Tested |
| ASM | MSX-DOS 1 | MSX Self Assembler Rev 1.4 , K.Nagai | Tested |

## What is the R800?

The R800 is a high-speed, Z80-compatible CPU with a 16-bit internal arithmetic unit. ASCII developed it for the MSX turbo R. These machines use the R800 by default when they start MSX-DOS 2.

| Computer | Brand | MSX standard | Release year |
| --- | --- | --- | --- |
| FS-A1ST | Panasonic | MSXturboR | 1990 |
| FS-A1GT | Panasonic | MSXturboR | 1991 |

## R800 multiply instructions

MULUB multiplies two unsigned 8-bit values and stores the 16-bit result in HL. MULUW multiplies two unsigned 16-bit values and stores the 32-bit result in DE:HL, with the high word in DE and the low word in HL.

| Instruction | Opcode | R800 hardware | MSX-DOS2 VM |
| --- | --- | --- | --- |
| MULUB A,B | ED C1 | Guaranteed by the manual | Supported |
| MULUB A,C | ED C9 | Guaranteed by the manual | Supported |
| MULUB A,D | ED D1 | Guaranteed by the manual | Supported |
| MULUB A,E | ED D9 | Guaranteed by the manual | Supported |
| MULUB A,H | ED E1 | Not guaranteed. Correct products reported on real hardware | Supported |
| MULUB A,L | ED E9 | Not guaranteed. Correct products reported on real hardware | Supported |
| MULUB A,A | ED F9 | Not guaranteed. Correct products reported on real hardware | Supported |
| MULUW HL,BC | ED C3 | Guaranteed by the manual | Supported |
| MULUW HL,SP | ED F3 | Guaranteed by the manual | Supported |
| MULUW HL,DE | ED D3 | Not guaranteed. Hardware tests did not yield the expected product | Unsupported |
| MULUW HL,HL | ED E3 | Not guaranteed. Hardware tests did not yield the expected product | Unsupported |

For the supported forms, the CPU clears S and P/V, preserves H and N, and sets Z if the full product is zero. It sets C if the product exceeds 8 bits for MULUB or 16 bits for MULUW.

[R800 User's Manual, multiply instruction table](https://download.file-hunter.com/Manuals/R800%20User%20Manual.pdf#page=47)

## CPU emulation

- **R800** — Implements the multiply instructions listed as supported above.
- **Z80** — Passed all groups in Frank D. Cringle's ZEXALL.COM instruction test from YAZE (Yet Another Z80 Emulator).
- **Intel 8080** — Supports 8080 software. The ZEXALL result is for the Z80 instruction tests.

## CP/M compatibility

The VM supports text-based CP/M applications. Its shell has its own commands. The CP/M USER areas are unsupported, and the shell provides directories for organizing files. CP/M system calls work within the current directory.

CP/M ran on many different computers. Programs that access machine-specific hardware may fail. Many assemblers, compilers, and interpreters use standard CP/M services and can also run under MSX-DOS 2.

## MSX-DOS 1 compatibility

The original product name was MSX-DOS. The VM's shell follows some MSX-DOS conventions and is intended for text-based applications. MSX-DOS 1 provides CP/M-compatible system calls, so many text-based programs can run in both environments.

Applications that access MSX VRAM will fail. Programs that depend on the MSX BIOS or its work area may also fail. MSX-C 1.1 has not been tested.

## MSX-DOS 2 compatibility

The VM supports directories and targets text-based applications. Its shell follows some MSX-DOS 2 conventions. Applications that access MSX VRAM will fail, and programs that depend on the MSX BIOS or its work area may also fail. MSX-C 1.2 has been tested.

## Shell

The shell is implemented in JavaScript and supports hierarchical directories, with commands such as cd, md, and rd. Its command set is designed for use in the VM. Terminal escape sequences and pipes are unsupported.

## Built-in shell commands

Command names are case-insensitive.

```text
DIR [path|mask] [/AD], LS [...]  List files (/AD: directories only)
COPY src [dst], CP src [dst]     Copy a file (default: current directory)
COPY CON filename                Create a text file (^Z + Enter)
TYPE filename                    Display a text file
DUMP filename                    Display a hexadecimal file dump
CR0D0A filename                  Convert lone LF to CRLF in place
IHEX2COM filename[.HEX]          Convert Intel HEX to a binary .COM file
DEL mask, ERASE mask             Delete files
MD dir, MKDIR dir                Create a directory
CD [dir], CHDIR [dir]            Change or show the current directory
RD dir, RMDIR dir                Remove an empty directory
DOWNLOAD filename                Save a file to the host computer
VI [filename]                    Open the editor (:help, :set all, :se nu,
                                 :set ff=dos|unix, :w, :q!)
LOADBDSC                         Load BDS C from bdsc.js
CLS                              Clear the console
name[.BAT] [args]                Run a batch file (%0 through %9, %% for a percent sign)
SET [NAME[=value]]               List, show, set, or clear session variables
SET INCLUDE=A:\INCLUDE           Example. Use %INCLUDE% in commands and batch files.
REM text                         Add a batch comment. Ctrl+C stops a batch.
ECHO text / ECHO ON|OFF          Print text or toggle batch command display
                                 (prefix a command with @ to hide it)
Up / Down arrows                 Recall the last 100 commands in this session
HELP                             Show the command list
```

Use either slash or backslash as a path separator. Only drive A: is available.

## Basic UNIX vi Editor Commands

If you're new to vi, press `i` first.  
The built-in vi-style editor starts in command mode (`NORMAL`).

### Moving the cursor

| Key | Action |
| --- | --- |
| `h` | Move one character left. |
| `j` | Move one line down. |
| `k` | Move one line up. |
| `l` | Move one character right. |

### Searching for text

In command mode, enter the search command and press `Enter`.

| Command | Action |
| --- | --- |
| `/text` | Search forward for `text`. |
| `?text` | Search backward for `text`. |
| `n` | Repeat the last text search in the same direction. |
| `N` | Repeat the last text search in the opposite direction. |

### Entering text

| Key | Action |
| --- | --- |
| `i` | Enter insert mode and start typing before the cursor. |
| `a` | Enter insert mode and start typing after the cursor. |
| `Esc` | Leave insert mode (`INSERT`) and return to command mode. |

### Saving and quitting

If you are in insert mode, press `Esc` first. In command mode, type a command starting with `:` and press `Enter`.

| Command | Action |
| --- | --- |
| `:q` | Quit the editor. If there are unsaved changes, the editor stays open. |
| `:q!` | Quit and discard unsaved changes. |
| `:w` | Save the current file and keep the editor open. |
| `:wq!` | Force the write and quit if the file is saved successfully. |

If you opened `vi` without a filename, use `:w filename` to save the file under that name.

## Getting started

1. Open msxdos2vm.html in your web browser.
2. Enter HELP to view the available commands.
3. Click **Load BDS C** to load the development tools from bdsc.js.

## Transferring files

Drag files onto the console to import them into the virtual disk. Use DOWNLOAD filename to save a file from the virtual disk to your computer.

## Limitations

The VM lacks MSX video and audio hardware emulation, including VRAM. Software that accesses MSX hardware directly may fail.

## BDS C

BDS C is a C compiler for CP/M-80 and MSX-DOS that targets the Intel 8080. Lifeboat released an MSX-DOS edition in Japan. BDS C also runs under MSX-DOS and MSX-DOS 2 through their CP/M compatibility. Leor Zolman developed BDS C and released it into the public domain in 2002. [BDS C official website](https://www.bdsoft.com/resources/bdsc.html)

### Load the bundled tools

Run LOADBDSC to load the BDS C tools into the current directory.

### Compile with BDS C

Compile and link ABC.C as follows.

```text
A:\>cc abc.c
A:\>clink abc
```

These commands can also go in bdscc.bat.

```bat
cc %1.c
clink %1
```

Run the batch file with bdscc abc. Run the resulting program with abc.

```text
A:\>bdscc abc
A:\>abc
```

### An Othello game that can be compiled with BDS C
http://cpmarchives.classiccmp.org//cpm/Software/rlee/T/TINY_C/OTHELLO.C

## MSX-C 1.2

Put the MSX-C headers in A:\INCLUDE, separate from the BDS C version of STDIO.H. Microsoft M80 and L80 are required for assembly and linking. The CP/M versions have been tested. The versions included with MSX-DOS TOOLS and MSX-DOS2 TOOLS have not been tested.

To build ABC.C, save the following as msxcc.bat. Adjust the commands as needed for your project.

```bat
SET INCLUDE=A:\INCLUDE
cf -t %1
cg -k %1
m80 =%1/z
del %1.mac
l80 ck,%1,clib/s,crun/s,cend,%1/n/e
```

```text
A:\>msxcc abc
```

## Microsoft M80 and L80

M80 is a Z80 macro assembler and L80 is a linker. The VM has been tested with the CP/M versions. The versions included with MSX-DOS TOOLS and MSX-DOS2 TOOLS have not been tested. M80 source files use the .MAC extension.

Save this example as HELLO.MAC.

```asm
        .Z80
        CSEG

START:  LD DE,MSG
        LD C,9
        CALL 5

        RET

MSG:    DB 13,10
        DB 'Hello World!'
        DB 13,10,'$'

        END START
```

Assemble, link, and run the program.

```text
A:\>M80 =HELLO/Z
A:\>L80 HELLO,HELLO/N/E
A:\>HELLO
```

You can automate the assembly and link steps with a batch file.

```bat
m80 =%1/z
l80 %1,%1/n/e
```

## ZSM 3.4 for CP/M

The Zilog/Mostek Z80 Assembler uses the .ZSM extension. Save this example as TEST1.ZSM. It displays the letter A.

```asm
        ORG     0100H
        LD      C,2
        LD      E,41H
        CALL    0005H
        RET
```

Assemble the source and convert the resulting .HEX file to .COM.

```text
A:\>ZSM TEST1
A:\>IHEX2COM TEST1.HEX
```

You can also put the commands in a batch file.

```bat
zsm %1
ihex2com %1.hex
```

IHEX2COM is a built-in JavaScript shell command.

## SLR Systems Z80ASM 1.32 for CP/M

Z80ASM uses the .Z80 extension. Save this example as TEST1.Z80. It displays the letter A.

```asm
        ORG     0100H
        LD      C,2
        LD      E,41H
        CALL    0005H
        RET
        END
```

Use /A to assemble the source in absolute mode and generate TEST1.COM directly.

```text
A:\>Z80ASM TEST1/A
```

To do the same in a batch file, use the following command.

```bat
Z80ASM %1/A
```

## License

MIT License

