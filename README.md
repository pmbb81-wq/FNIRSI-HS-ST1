# FNIRSI-HS-ST1
All about this device.

# FNIRSI HS-ST1 – Hardware Teardown & Reverse Engineering

Repozytorium poświęcone analizie sprzętowej, dokumentacji podzespołów oraz pracom nad rozpracowaniem oprogramowania (firmware) inteligentnej pęsety lutowniczej **FNIRSI HS-ST1** (140W).

## 📺 Materiał wideo z demontażu i analizy PCB

[![FNIRSI HS-ST1 - DISASSEMBLY AND TEARDOWN](https://youtube.com)](https://youtu.be)

[![FNIRSI HS-ST1 - DISASSEMBLY AND TEARDOWN](https://youtube.com)](https://youtu.be)

*(Kliknij miniaturę powyżej, aby obejrzeć film na YouTube)*


---

## 🛠️ Specyfikacja zidentyfikowanych podzespołów

Na podstawie analizy płyty głównej oraz odczytu przez programator ST-Link zidentyfikowano następujące układy:

| Oznaczenie na PCB | Układ / Model | Rola w urządzeniu | Dokumentacja (Datasheet) |
| :--- | :--- | :--- | :--- |
| **MCU** *(zatarty)* | **Artery AT32F415CCT7** | Główny mikrokontroler (ARM Cortex-M4, 150 MHz, 256 KiB Flash, 32 KiB SRAM, LQFP-48). CPUID: `0x410FC241`, DEV ID: `70030241` | [AT32F415 Datasheet](https://arterychip.com) |
| **U10** | **XSP16** | Kontroler szybkiego ładowania i negocjacji zasilania (USB Power Delivery 3.1 / 3.0, QC, AFC, FCP) | [XSP16 Datasheet](https://scribd.com) |
| **U5** | **RS2228** | Przełącznik sygnałowy USB (separacja trybu negocjacji zasilania PD od trybu transmisji danych / aktualizacji firmware) | [RS2228 Datasheet](https://run-ic.com) |
| **Q2, Q4** | **WSP4409** | Tranzystory MOSFET mocy sterujące grzaniem lewego i prawego grota | [WSP4409 Datasheet](https://alltransistors.com) |
| **Q3, Q5** | **AO3400A** *(prawdopodobnie)* | Tranzystory sterujące bramkami głównych kluczy MOSFET | [AO3400A Datasheet](https://aosmd.com) |
| **LCD** | **JC01c** | Wyświetlacz podłączony za pomocą delikatnej taśmy ZIF (podklejony do obudowy) | — |

---

## 🔒 Status Firmware & Reverse Engineering

* **Zabezpieczenie odczytu:** Pamięć Flash mikrokontrolera `AT32F415CCT7` jest fabrycznie zabezpieczona przed odczytem (Readout Protection). Próba standardowego zgrania wsadu przez interfejs SWD (ST-Link) grozi wyczyszczeniem pamięci.
* **Cel projektu:** Zebranie dokumentacji sprzętowej, pinoutu oraz znalezienie metody na zrzut (dump) oryginalnego wsadu w celu stworzenia alternatywnego, otwartego oprogramowania (Custom Firmware).

---

## ⚠️ Uwagi przy demontażu (Teardown Notes)

1. **Ukryte śruby:** Oprócz dwóch widocznych śrub imbusowych, dwie kolejne znajdują się pod dolną naklejką znamionową (zalecane podgrzanie jej gorącym powietrzem do ok. 80–100°C przed odklejeniem).
2. **Taśma wyświetlacza:** Przed podniesieniem płyty głównej należy ostrożnie odpiąć zatrzask taśmy LCD pod spodem PCB, aby uniknąć jej przerwania.

---

## 🔗 Przydatne linki
* [Oficjalna strona produktu FNIRSI HS-ST1](https://fnirsi.com)
* [Strona główna producenta FNIRSI](https://fnirsi.com)


## 🔗 Przydatne linki
* [Oficjalna strona produktu FNIRSI HS-ST1](https://fnirsi.com)
* [Strona główna producenta FNIRSI](https://fnirsi.com)

