[Türkçe](README.md) | English

<div class="sag">
    <th><img alt="GitHub License" src="https://img.shields.io/github/license/suleymangunel/VirusLab?style=plastic&label=License"></th>
    <th><img alt="Static Badge" src="https://img.shields.io/badge/Language-QuickBASIC-red?style=plastic"></th>
    <th><img alt="Static Badge" src="https://img.shields.io/badge/Platform-x86-blue?style=plastic"></th>
    <th><img alt="Static Badge" src="https://img.shields.io/badge/OS-MS─DOS-black?style=plastic"></th>
</div>

# Virus Laboratory (VL)

I wrote VL in 1999 for MS-DOS, in QuickBASIC. It generates the assembly skeleton (`.ASM`) of a computer virus from the
behaviours you pick in a menu. The generated file was then compiled into a `.COM` virus with Turbo Assembler and Turbo
Link.

I haven't tried to dress this repository up. I describe it as it is, because it's a piece of its time and my own past
work.

## ⚠️ Read this first

- **This is a tool that really produces destructive code.** The `.ASM` it generates compiles into a `.COM` program that
  deletes files, wrecks the boot sector and partition table, resets the CMOS and locks up the system. It is not a
  "harmless skeleton".
- **It is kept here as a historical record.** Do not assemble or run the output. If you are curious, read only the source
  and look at the interface.
- **It won't work on today's computers.** VL and the code it makes rely on direct BIOS interrupts and hardware access.
  NT-based Windows (2000, XP and later) does not allow those.

## What it did

The main screen is a table. Each row is an **activity**, with **triggers** next to it (date, time, a counter) that decide
when it runs. The activities include deleting and corrupting files, erasing the boot sector and partition table, resetting
the CMOS, locking the keyboard and the system, a cold reset, and writing messages to the screen and the printer. Based on
your choices, the program wrote the assembly for these behaviours into a `.ASM` file.

## How I built it

I wrote it in QuickBASIC 4.5. It reaches the hardware and the BIOS through `INTERRUPTX`, and since DOS screens of the time
didn't come with Turkish letters, it loads its own font through `INT 10h`. It has a full-screen text interface in Turkish.
It is all in one file: [`VL.BAS`](VL.BAS).

## Screens

Captured while VL ran under DOSBox-X with QuickBASIC 4.5 on Windows. Only the program's interface is shown; the virus it
generates was not compiled.

| Splash | Disclaimer | Generator menu | Help |
|:---:|:---:|:---:|:---:|
| <img src="docs/screens/splash.png" alt="Splash screen" width="320"> | <img src="docs/screens/disclaimer.png" alt="Disclaimer screen" width="320"> | <img src="docs/screens/menu.png" alt="Generator menu" width="320"> | <img src="docs/screens/help.png" alt="Help screen" width="320"> |

## License

GPL v3. The details are in [`LICENSE`](LICENSE).

I'm Süleyman Günel. To see what I wrote in later years, have a look at [LOCKUP](https://github.com/suleymangunel/LOCKUP),
[SIMan](https://github.com/suleymangunel/SIMan) and
[OnlineBillingMobileClient](https://github.com/suleymangunel/OnlineBillingMobileClient).
