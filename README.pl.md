# Elwro 800 Junior: ROM-y i dyski systemowe

[English version](README.md)

Oryginalne oprogramowanie systemowe **Elwro 800 Junior**, polskiego komputera szkolnego z 1986 roku, dla
[rdzenia Elwro 800 Junior dla MiSTer FPGA](https://github.com/berecik/Elwro800_MiSTer). Leży osobno, bo licencja GPL rdzenia go nie obejmuje.

**Najpierw przeczytaj [notę prawną](LEGAL.md#nota-prawna-rom-y-i-obrazy-dysków).** Na te pliki nie jest udzielana żadna licencja.

## Jak pobrać pliki

- **Skryptami rdzenia (zalecane).** Uruchom `get_elwro800_roms`, a dla sieci także `elwro800_network` z menu Scripts MiSTera.
  Skrypty pobierają pliki, sprawdzają ich sumy SHA-256 i umieszczają je we właściwych katalogach.
- **Ręcznie.** Skopiuj pliki według tabeli poniżej. Pliki używane przez rdzeń sprawdza `sha256sum -c SHA256SUMS`.

## Zawartość

| Plik | Co to jest | Katalog na karcie MiSTera |
|---|---|---|
| `roms/boot.rom` | trzy ROM-y po 8 KB razem: BAS0, BAS1, BOOT | `games/Elwro800/` |
| `dyski/CP-J 2.23 - system i narzedzia.dsk` | dysk systemowy CP/J 2.23: sieć, grafika GSJ, asembler, debuggery, edytor tekstu | `games/Elwro800/Dyski/` |
| `dyski/Siec - start CP-J 2.23.dsk`, `dyski/Siec - start CP-J 2.24.dsk` | małe dyski, które uruchamiają CP/J przez sieć | `games/Elwro800/Dyski/` |
| `siec/system223.net`, `siec/system224.net` | CP/J dla komputerów uczniowskich, wysyłany przez program `junetd` | `games/Elwro800/Siec/` |
| `siec/GSJ.COM`, `siec/NOGSJ.COM` | sterownik grafiki GSJ, naprawiony: działa w CP/J 2.23 i 2.24 (oryginały są na dysku systemowym) | `games/Elwro800/Siec/Dysk A/` |

Tych plików rdzeń nie potrzebuje; dokumentują sprzęt:

| Plik | Co to jest |
|---|---|
| `roms/bas04.epr`, `roms/bas14.epr`, `roms/bootv.epr` | te same trzy ROM-y osobno |
| `roms/junior_mem_prom.bin`, `roms/junior_io_prom.bin` | PROM-y dekoderów pamięci i portów |
| `roms/tv_2716.e11` | EPROM synchronizacji obrazu |

## Jak ich używać

Zobacz dokumentację rdzenia: [jak używać](https://github.com/berecik/Elwro800_MiSTer/blob/main/docs/USER_GUIDE.pl.md),
[sieć](https://github.com/berecik/Elwro800_MiSTer/blob/main/docs/JUNET.pl.md),
[historia komputera](https://github.com/berecik/Elwro800_MiSTer/blob/main/docs/HISTORY.pl.md).

Nie ma tu gier ani programów firm Microsoft, Borland i innych firm zagranicznych.
