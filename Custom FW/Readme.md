# FNIRSI HS-ST1 · Custom Firmware 3.7 · wgrywanie przez ST-Link

> [!CAUTION]
> ## Wszystko robisz na własną odpowiedzialność
> - **Tracisz gwarancję producenta.** Trzeba otworzyć obudowę i zmienić oprogramowanie.
> - **Fabrycznego programu nie da się w pełni przywrócić.** Zdjęcie ochrony pamięci bezpowrotnie kasuje fabryczny bootloader, firmware i kalibrację. Kopii nie da się zrobić wcześniej, bo ochrona blokuje odczyt.
> - **Możesz trwale uszkodzić stację.** Autor nie odpowiada za uszkodzenia, straty, oparzenia ani pożar.
> - **Ten firmware steruje grzaniem do 450 °C.** Nie zostawiaj włączonej stacji bez nadzoru.
> - CF 3.7 sprawdzono na komputerze i w emulatorze. Pierwsze grzanie zrób ostrożnie, według punktu 7.
>
> To nieoficjalny projekt, niezwiązany z firmą FNIRSI. Jeśli się na to nie zgadzasz, niczego nie wgrywaj.

## Pliki

| Plik | Co to jest | Adres |
| --- | --- | --- |
| `HS_ST1_BOOT_v14.bin` | Bootloader 1.4 | `0x08000000` |
| `HS_ST1_CF_v370.bin` | Custom Firmware 3.7 | `0x08006000` |

**Nie zamień adresów.** Firmware tylko dla płytki `HS-ST1-MainBoard-V2.0` z układem AT32F415CCT7 i grotów C211.

Sumy SHA-256:

```text
c480495b94eef0de2c9d6e1cbeb1c3f1dc8fc7e8fcea092b1fd548f345dbfe41  HS_ST1_BOOT_v14.bin
35cd646829745a2251474b1b7a590a69f546fe124eff733a5546ab69c76c47bb  HS_ST1_CF_v370.bin
```

## 1. Co przygotować

- ST-Link V2 i 3 przewody
- komputer z Windows i [sterownik ST-Link](https://www.st.com/en/development-tools/stsw-link009.html)
- zasilacz 5 V DC, najlepiej z ograniczeniem prądu do ok. 200 mA
- OpenOCD w wersji rozwojowej: ze strony [OpenOCD Releases](https://github.com/openocd-org/openocd/releases) pobierz plik o nazwie podobnej do `openocd-xxxxxxx-i686-w64-mingw32.tar.gz`

Zwykłe OpenOCD 0.12.0 nie zadziała, bo nie obsługuje układów Artery. Sprawdzona wersja to `0.12.0+dev-g3afb6b9`.

## 2. Folder na komputerze

1. Utwórz folder `C:\HSST1`.
2. Skopiuj do niego oba pliki `.bin` i pobrane archiwum OpenOCD.
3. Otwórz Wiersz polecenia (`cmd`, nie PowerShell) i wpisz:

```bat
cd /d C:\HSST1
mkdir openocd
tar -xf openocd-xxxxxxx-i686-w64-mingw32.tar.gz -C openocd
certutil -hashfile HS_ST1_BOOT_v14.bin SHA256
certutil -hashfile HS_ST1_CF_v370.bin SHA256
```

Zamiast `xxxxxxx` wpisz nazwę swojego pliku. Obie sumy muszą być takie same jak wyżej. Jeśli nie są, pobierz pliki jeszcze raz.

## 3. Podłączenie

1. **Wyjmij oba groty** i odłącz zasilanie.
2. Otwórz obudowę. Opis jest w [głównym README](../README.md).
3. Połącz ST-Link z polami `J1` na płytce:

| ST-Link | J1 na płytce |
| --- | --- |
| SWDIO | DIO |
| SWCLK | CLK |
| GND | GND |

4. **Nie podłączaj 3,3 V ani 5 V z ST-Linka.**
5. Zasil stację z wejścia DC napięciem 5 V. USB-C stacji ma być odłączone.
6. Podłącz ST-Link do komputera.

## 4. Sprawdzenie połączenia (niczego nie zapisuje)

W tym samym oknie wpisz:

```bat
set OCD=openocd\bin\openocd.exe -s openocd\share\openocd\scripts -f interface/stlink.cfg -c "transport select swd" -f target/artery/at32f4x.cfg -c "adapter speed 100"
%OCD% -c "init; reset halt; flash probe 0; echo [concat FAP = [artery fap state 0]]; shutdown"
```

Szukaj w wyniku układu `AT32F415CCT7` i pamięci `256 KiB`. **Jeśli widzisz inny układ albo błąd, zatrzymaj się** i niczego nie zapisuj.

Polecenie `set OCD=...` działa tylko w tym oknie. Po otwarciu nowego wpisz ponownie `cd /d C:\HSST1` i `set OCD=...`.

## 5. Ochrona pamięci (FAP)

W wyniku z punktu 4 znajdź linię `FAP = 1` albo `FAP = 0`.

**`FAP = 0`: ochrona wyłączona** (stacja była już odblokowana): pomiń odblokowanie i zrób kopię całej pamięci.

```bat
%OCD% -c "init; reset halt; flash probe 0; dump_image kopia_256k.bin 0x08000000 0x40000; shutdown"
```

Plik `kopia_256k.bin` musi mieć 262 144 bajty. Schowaj go w bezpiecznym miejscu.

**`FAP = 1`: ochrona włączona** (stacja fabryczna): trzeba ją zdjąć.

> [!WARNING]
> **Od tego polecenia nie ma odwrotu.** Kasuje całą pamięć razem z fabrycznym bootloaderem i kalibracją.

```bat
%OCD% -c "init; reset halt; flash probe 0; artery fap disable 0; shutdown"
```

Potem odłącz zasilanie stacji na kilka sekund, podłącz je ponownie i powtórz sprawdzenie z punktu 4. Teraz ma być `FAP = 0`. Ekran stacji pozostanie pusty, to normalne.

## 6. Wgranie bootloadera i firmware

Nie odłączaj zasilania ani przewodów w trakcie zapisu.

**Najpierw bootloader:**

```bat
%OCD% -c "init; reset halt; flash probe 0; flash write_image erase HS_ST1_BOOT_v14.bin 0x08000000 bin; verify_image HS_ST1_BOOT_v14.bin 0x08000000 bin; shutdown"
```

**Potem Custom Firmware:**

```bat
%OCD% -c "init; reset halt; flash probe 0; flash write_image erase HS_ST1_CF_v370.bin 0x08006000 bin; verify_image HS_ST1_CF_v370.bin 0x08006000 bin; reset run; shutdown"
```

Po każdym poleceniu sprawdź, czy nie ma linii `Error`. Jeśli jest, nie odłączaj zasilania i powtórz to samo polecenie.

Na koniec odłącz zasilanie i ST-Link, złóż stację i włącz ją. W `Settings → System → About` powinno być `CF 3.7` i `Boot 1.4`.

> [!IMPORTANT]
> Jeśli stacja była już odblokowana, **nie używaj pełnego kasowania pamięci** (`mass_erase`, „Full chip erase”). Skasowałoby też ustawienia fabryczne.

## 7. Pierwsze uruchomienie

1. Włącz stację bez grotów i sprawdź ekran oraz przyciski.
2. Wyłącz ją, włóż groty i ustaw **100 °C**. Obserwuj temperaturę obu grotów.
3. Jeśli jest w porządku, ustaw **200 °C**.
4. **Od razu odłącz zasilanie**, jeśli temperatura przekroczy cel o ponad 25 °C, rośnie bez końca albo czujesz spaleniznę.
5. Ustaw kalibrację w menu `Handle`, najlepiej z miernikiem temperatury grota.

`Current Limit` powyżej 3 A ustawiaj tylko wtedy, gdy zasilacz, kabel i płytka PD na pewno wytrzymają taki prąd. **Nigdy nie podłączaj naraz zasilania DC i USB-C PD.**

## Problemy

| Objaw | Co zrobić |
| --- | --- |
| `LIBUSB_ERROR_ACCESS`, `open failed` | Zamknij inne programy używające ST-Linka, zainstaluj sterownik, podłącz ST-Link ponownie |
| Brak połączenia z układem | Sprawdź DIO, CLK, GND i zasilanie 5 V. Użyj krótkich przewodów |
| Nie ma pliku `at32f4x.cfg` | Masz stabilne OpenOCD. Pobierz wersję rozwojową z punktu 1 |
| `Protection cannot be modified when FAP is active` | Ochrona jest nadal włączona. Wróć do punktu 5 |
| Na ekranie `Firmware changed` | Przytrzymaj OK przez 2 sekundy |
| Pusty ekran po zapisie | Powtórz oba polecenia z punktu 6 i sprawdź adresy |

## Kolejne aktualizacje

Z bootloaderem 1.4 następne wersje wgrasz przez USB-C, bez otwierania obudowy i bez ST-Linka. Wyjmij groty, odłącz DC, przytrzymaj OK i podłącz stację do komputera. Na ekranie pojawi się `Waiting for PC`. Plik wgrywa program **HS-ST1 Flasher 1.4**.
