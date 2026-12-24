# FNIRSI HS-ST1 · Demontaż i analiza PCB

Co steruje grzaniem obu grotów i jak pęseta negocjuje zasilanie przez USB-C? W tym repozytorium dokumentuję budowę pęsety lutowniczej **FNIRSI HS-ST1 (140 W)**, identyfikuję układy na płytce i zbieram informacje potrzebne do opracowania otwartego firmware.

## 🎬 Demontaż krok po kroku

[![FNIRSI HS-ST1 — obejrzyj demontaż i analizę płytki na stronie projektu](https://i.ytimg.com/vi/Nn4rchDQel8/hqdefault.jpg)](https://pmbb81-wq.github.io/FNIRSI-HS-ST1/)

**[▶ Odtwórz film na stronie projektu](https://pmbb81-wq.github.io/FNIRSI-HS-ST1/)** · [Wersja na YouTube](https://youtu.be/Nn4rchDQel8)

## 🔧 Jak dostać się do płytki

1. Odłącz zasilanie i poczekaj, aż groty ostygną.
2. Wykręć dwie widoczne śruby imbusowe. Dwie kolejne znajdziesz pod naklejką znamionową na spodzie obudowy.
3. Po rozchyleniu obudowy sprawdź położenie taśmy LCD. Wyświetlacz jest przyklejony do obudowy, a złącze znajduje się od spodu PCB. Zanim wyjmiesz płytkę, zwolnij zatrzask ZIF i wysuń taśmę.

## 🔬 Mapa układów na PCB

Zestawienie dotyczy rozebranego egzemplarza. Role układów opisuję na podstawie oględzin płytki. Przypuszczenia wymagające sprawdzenia zaznaczam w tabeli.

| Oznaczenie | Układ | Funkcja i uwagi |
| --- | --- | --- |
| MCU | **Artery AT32F415CCT7** | Główny mikrokontroler. Oznaczenie na obudowie jest zatarte. Identyfikację opisuję poniżej. |
| U10 | **XSP16** | Negocjacja parametrów zasilania przez USB-C, w tym USB Power Delivery. |
| U5 | **RS2228** | Przełącznik sygnałów USB. Prawdopodobnie przełącza linie między układem negocjacji zasilania a interfejsem danych. |
| Q2, Q4 | **WSP4409** | Tranzystory MOSFET w torach zasilania grzałek obu grotów. |
| Q3, Q5 | **AO3400A** (do potwierdzenia) | Prawdopodobnie sterują bramkami Q2 i Q4. |
| LCD | **JC01c** | Wyświetlacz połączony z płytką taśmą w złączu ZIF. |

## 🧩 Mikrokontroler i firmware

Podczas diagnostyki przez **ST-Link / SWD** odczytałem identyfikatory procesora i urządzenia.

| Parametr | Wartość |
| --- | --- |
| CPUID | `0x410FC241` |
| DEV ID | `70030241` |
| Typowany model | AT32F415CCT7 · ARM Cortex-M4 · LQFP-48 |
| Parametry typowanego wariantu | 150 MHz · 256 KiB Flash · 32 KiB SRAM |

Sam CPUID identyfikuje rdzeń. Dokładny wariant mikrokontrolera wymaga dodatkowego potwierdzenia.

> [!WARNING]
> W badanym egzemplarzu pamięć Flash jest zabezpieczona przed odczytem. Wyłączenie ochrony może spowodować skasowanie oryginalnego firmware. Odczyt identyfikatorów nie jest kopią programu.

### Kolejne etapy projektu

- [ ] Udokumentować połączenia pinów MCU z wyświetlaczem, złączem USB i układami sterowania grzałkami.
- [ ] Potwierdzić oznaczenia Q3 i Q5 oraz przypisać każdy tor grzania do właściwego grota.
- [ ] Zebrać dokumentację potrzebną do opracowania alternatywnego, otwartego firmware.

## 📚 Materiały i współpraca

- [FNIRSI HS-ST1 — strona produktu i specyfikacja producenta](https://www.fnirsi.com/products/hs-st1)
- [Artery — producent mikrokontrolera](https://www.arterychip.com/)

Masz inną wersję płytki lub udało Ci się odczytać zatarte oznaczenie? [Dodaj zgłoszenie](https://github.com/pmbb81-wq/FNIRSI-HS-ST1/issues/new) ze zdjęciem, numerem rewizji PCB i oznaczeniem elementu.
