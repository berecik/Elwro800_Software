# Elwro 800 Junior: ROMs and system disks

Files for the [Elwro 800 Junior core for MiSTer FPGA](https://github.com/berecik/Elwro800_MiSTer), kept apart from the core.
The core's scripts download and check them; you can also copy them by hand.

**Please read the [legal notice](LEGAL.md) first.** No license is granted for these files.

| File | Contents | Goes to |
|---|---|---|
| `roms/boot.rom` | the three 8 KB ROMs together (BAS0, BAS1, BOOT) | `games/Elwro800/` |
| `roms/*.epr`, `roms/tv_2716.e11`, `roms/junior_*_prom.bin` | the separate ROMs, the video sync EPROM and the decoder PROMs | not needed by the core |
| `dyski/CP-J 2.23 - system i narzedzia.dsk` | bootable CP/J 2.23, JUNET, GSJ graphics, assembler, debuggers, editor | `games/Elwro800/Dyski/` |
| `dyski/Siec - start CP-J 2.23.dsk`, `2.24.dsk` | start disks for SD card folders over JUNET | `games/Elwro800/Dyski/` |
| `siec/system223.net`, `siec/system224.net` | pupil systems sent by `junetd` | `games/Elwro800/Siec/` |

---

ROM-y i dyski systemowe dla [rdzenia Elwro 800 Junior](https://github.com/berecik/Elwro800_MiSTer). Pobierają je i sprawdzają
skrypty rdzenia; można je też skopiować ręcznie. **Najpierw przeczytaj [notę prawną](LEGAL.md).**
