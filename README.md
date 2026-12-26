# Elwro 800 Junior: ROMs and system disks

[Wersja polska](README.pl.md)

Original system software of the **Elwro 800 Junior**, the Polish school computer of 1986, for the
[Elwro 800 Junior core for MiSTer FPGA](https://github.com/berecik/Elwro800_MiSTer). It is kept apart from the core because the core's GPL
license does not cover it.

**Please read the [legal notice](LEGAL.md) first.** No license is granted for these files.

## How to get the files

- **With the core's scripts (recommended).** Run `get_elwro800_roms` and, for the network, `elwro800_network` from the MiSTer Scripts menu.
  They download the files, check their SHA-256 sums and put them in the right folders.
- **By hand.** Copy the files according to the table below. `sha256sum -c SHA256SUMS` checks the files that the core uses.

## Contents

| File | What it is | Folder on the MiSTer card |
|---|---|---|
| `roms/boot.rom` | the three 8 KB ROMs together: BAS0, BAS1, BOOT | `games/Elwro800/` |
| `dyski/CP-J 2.23 - system i narzedzia.dsk` | CP/J 2.23 system disk: network, GSJ graphics, assembler, debuggers, text editor | `games/Elwro800/Dyski/` |
| `dyski/Siec - start CP-J 2.23.dsk`, `dyski/Siec - start CP-J 2.24.dsk` | small disks that start CP/J over the network | `games/Elwro800/Dyski/` |
| `siec/system223.net`, `siec/system224.net` | CP/J for pupils' computers, sent by the `junetd` program | `games/Elwro800/Siec/` |
| `siec/GSJ.COM`, `siec/NOGSJ.COM` | the GSJ graphics driver, repaired: works in CP/J 2.23 and 2.24 (the originals are on the system disk) | `games/Elwro800/Siec/Dysk A/` |

The core does not need these; they are here to document the hardware:

| File | What it is |
|---|---|
| `roms/bas04.epr`, `roms/bas14.epr`, `roms/bootv.epr` | the three ROMs as separate files |
| `roms/junior_mem_prom.bin`, `roms/junior_io_prom.bin` | memory and port decoder PROMs |
| `roms/tv_2716.e11` | video sync EPROM |

## How to use them

See the core's documentation: [user guide](https://github.com/berecik/Elwro800_MiSTer/blob/main/docs/USER_GUIDE.md),
[network](https://github.com/berecik/Elwro800_MiSTer/blob/main/docs/JUNET.md),
[history of the computer](https://github.com/berecik/Elwro800_MiSTer/blob/main/docs/HISTORY.md).

Games, and programs by Microsoft, Borland and other foreign companies, are not included.
