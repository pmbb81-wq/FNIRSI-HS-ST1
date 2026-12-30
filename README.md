# FNIRSI HS-ST1 · Demontaż i analiza PCB

Co steruje grzaniem obu grotów i jak pęseta negocjuje zasilanie przez USB-C? W tym repozytorium dokumentuję budowę pęsety lutowniczej **FNIRSI HS-ST1 (140 W)**, identyfikuję układy na płytce i zbieram informacje potrzebne do opracowania otwartego firmware.

➡️ **[Pinout procesora: do czego idzie każda nóżka](#pinout-procesora)**

➡️ **[Menu Custom Firmware 3.7: ekrany i opis wszystkich opcji](#-menu-custom-firmware-37)**

## 🎬 Demontaż krok po kroku

[![FNIRSI HS-ST1 — obejrzyj demontaż i analizę płytki na stronie projektu](https://i.ytimg.com/vi/Nn4rchDQel8/hqdefault.jpg)](https://pmbb81-wq.github.io/FNIRSI-HS-ST1/)

**[▶ Odtwórz film na stronie projektu](https://pmbb81-wq.github.io/FNIRSI-HS-ST1/)** · [Wersja na YouTube](https://youtu.be/Nn4rchDQel8)

## 🔧 Jak dostać się do płytki

1. Odłącz zasilanie i poczekaj, aż groty ostygną.
2. Wykręć dwie widoczne śruby imbusowe. Dwie kolejne znajdziesz pod naklejką znamionową na spodzie obudowy.
3. Po rozchyleniu obudowy sprawdź położenie taśmy LCD. Wyświetlacz jest przyklejony do obudowy, a złącze znajduje się od spodu PCB. Zanim wyjmiesz płytkę, zwolnij zatrzask ZIF i wysuń taśmę.

## 🔬 Mapa układów na PCB

Zestawienie dotyczy płytki `HS-ST1-MainBoard-V2.0`. **(?)** oznacza przypuszczenie: układ nie ma czytelnego napisu albo jego rola wynika tylko z położenia na płytce.

![Strona z procesorem](Images/HS-ST1_PCB_PROCESOR.jpg)

![Strona z zasilaniem](Images/HS-ST1_PCB_ZASILANIE.jpg)

### Układy scalone

| Na płytce | Układ | Co robi w stacji | Datasheet |
| --- | --- | --- | --- |
| **U7** | **Artery AT32F415CCT7** | Główny procesor: mierzy temperaturę, steruje grzaniem, ekranem i przyciskami. ARM Cortex-M4 do 150 MHz, 256 KB Flash, 32 KB RAM, zasilanie 2,6–3,6 V. Napis na obudowie jest zatarty, model odczytano przez SWD. Każda nóżka jest opisana w [pinoucie](#pinout-procesora). | [PDF, Artery](https://www.arterychip.com/download/DS/DS_AT32F415_V2.02_EN.pdf) |
| **U10** | **XSP16** (Huimingda, QFN-16) | Uzgadnia napięcie z ładowarką USB-C. Obsługuje PD 2.0/3.0/3.1, QC 2.0/3.0, FCP i AFC, do 28 V i 5 A. Procesor wybiera napięcie trzema liniami, a układ odsyła mu napięcie i prąd przez UART. | [Podgląd, book118 (chiński)](https://max.book118.com/html/2023/0601/8115112030005074.shtm) · [opis układu, eefocus (chiński)](https://www.eefocus.com/article/1808462.html) |
| **U8** | **RS2228** (Runic, MSOP-10) | Przełącza linie danych gniazda USB-C. Steruje nim nóżka `PB4` procesora: stan niski łączy USB z procesorem i pozwala wgrać firmware. | [PDF, Runic](https://www.run-ic.com/upload/goods/20240528/202405281640346888.pdf) |
| **U9** | **Akcelerometr 3-osiowy** (?) | Wykrywa ruch: budzi stację, obraca ekran i włącza Boost. Pracuje na I²C pod adresem `0x13`. Model nieustalony, rejestry pasują do rodziny QST QMA. | Podobny układ: [QMA7981, PDF](https://www.eetree.cn/wiki/_media/qma7981datasheet.pdf) |
| **U2** | **Przetwornica obniżająca** (?), 6 nóżek | Razem z cewką L1 robi z napięcia wejściowego około 3,3 V dla procesora. | brak, napis nieczytelny |
| **U5, U6** | **Wzmacniacze pomiarowe** (?), 8 nóżek | Najpewniej wzmacniają słabe sygnały z termopar i boczników, zanim zmierzy je procesor. | brak, napis nieczytelny |
| **U3** | **Zabezpieczenie ESD** (?) | Leży przy gnieździe USB-C i chroni jego linie przed wyładowaniami. | brak, napis nieczytelny |
| **LCD** | **JC01c**, sterownik zgodny z **ST7735** | Kolorowy ekran 160 × 80 pikseli, podłączony taśmą do J2. | [ST7735S, PDF](https://cdn.sparkfun.com/assets/9/0/2/5/8/ST7735S_v1.1.pdf) |

### Tranzystory

| Na płytce | Układ | Co robi w stacji | Datasheet |
| --- | --- | --- | --- |
| **Q2** (lewy), **Q4** (prawy) | **WSP4409** (Winsok, SOP-8) | Główne tranzystory grzania. MOSFET z kanałem P, 30 V, 17,6 A. Każdy leży przy złączu swojego grota. | [LCSC, strona z PDF](https://lcsc.com/datasheet/lcsc_datasheet_2409302301_Winsok-Semicon-WSP4409_C148421.pdf) |
| **Q3** (lewy), **Q5** (prawy) | **AO3400A** (AOS, SOT-23) | Małe tranzystory pośrednie: procesor steruje nimi, a one bramkami Q2 i Q4. MOSFET z kanałem N, 30 V, 5,7 A. Napis `X0VL` na płytce pasuje do kodu `X0` tego modelu. | [PDF, AOS](https://www.aosmd.com/res/datasheets/AO3400A.pdf) |
| **Q7, Q8, Q9, Q10** | nieustalone, SOT-23 | Leżą przy złączach grotów. Rola niesprawdzona. | brak |
| **Q6** | nieustalony, SOT-23 | Leży przy złączu ekranu, najpewniej włącza podświetlenie. (?) | brak |
| **Q1** | nieustalony, SOT-23 | Leży przy brzęczyku, najpewniej nim steruje. (?) | brak |

> [!WARNING]
> Tranzystory Q2–Q5 mają granicę **30 V**, a największe napięcie z ładowarki to 28 V. Zapas jest mały, więc nie podłączaj do gniazda DC wyższego napięcia.

### Pozostałe elementy

| Na płytce | Co to jest |
| --- | --- |
| **R22, R35** | Boczniki 10 mΩ (napis `R010`) przy złączach grotów, do pomiaru prądu grzałek |
| **C10, C13** | Kondensatory 100 µF / 35 V, wygładzają zasilanie przy grzaniu |
| **Y1** | Kwarc 8 MHz, zegar procesora |
| **B1** | Brzęczyk |
| **SW1, SW2, SW3** | Przyciski: OK i dwie strzałki |
| **J1** | Złącze programowania, kolejno: `3V3`, `DIO`, `GND`, `CLK`, `TX`, `RX` |
| **J2** | Złącze taśmy ekranu |
| **J3** | Gniazdo zasilania DC |
| **J4** | Gniazdo USB-C |
| **J5** (左, lewy), **J6** (右, prawy) | Pola do podłączenia grotów |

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

### Pinout procesora

![Pinout procesora AT32F415CCT7 w FNIRSI HS-ST1](Images/HS-ST1_CPU_pinout.png)

Opis powstał na podstawie pomiarów płytki, analizy oryginalnego firmware i działającego CF 3.7. **(?)** oznacza przypuszczenie, którego jeszcze nie sprawdzono.

| Grupa | Nóżki | Do czego idą i za co odpowiadają |
| --- | --- | --- |
| **Grzanie** | 12 `PA2` (lewy), 13 `PA3` (prawy) | Sterują tranzystorami MOSFET, które włączają grzałki grotów. Moc reguluje PWM, czyli bardzo szybkie włączanie i wyłączanie (25 kHz w CF). **Nie wymuszaj na nich stanu ręcznie: włączysz grzałkę bez kontroli temperatury.** |
| **Temperatura grotów** | 11 `PA1` (lewy), 15 `PA5` (prawy) | Odczyt termopary w każdym grocie. Na tej podstawie procesor dobiera moc grzania i wykrywa brak grota. |
| **Prąd grotów (?)** | 10 `PA0` (lewy), 14 `PA4` (prawy) | Prawdopodobnie pomiar prądu grzałek przez boczniki R22 i R35. CF nie używa ich do sterowania grzaniem. |
| **Napięcie wejściowe** | 16 `PA6` | Pomiar napięcia zasilania przez dzielnik 11:1. To wartość `VIN` na ekranie. |
| **Temperatura płytki** | 17 `PA7` | Termistor NTC 10 kΩ na płytce. |
| **Przyciski** | 18 `PB0` (OK), 19 `PB1`, 20 `PB2` | Wciśnięty przycisk zwiera nóżkę do masy. `PB1` i `PB2` to strzałki, ich kierunek zależy od Hand Mode. |
| **Ekran LCD** | 25 `PB12` CS, 26 `PB13` SCK, 27 `PB14` DC, 28 `PB15` MOSI, 29 `PA8` reset | Obraz idzie przez SPI do sterownika ST7735 (160 × 80 pikseli). |
| **Podświetlenie** | 45 `PB8` | Jasność ekranu przez PWM. Stan niski włącza podświetlenie. |
| **Brzęczyk** | 46 `PB9` | Dźwięki przycisków, ostrzeżenia i budzik. |
| **Czujnik ruchu** | 21 `PB10` SCL, 22 `PB11` SDA | Akcelerometr na I²C, adres `0x13`. Budzi stację, obraca ekran i włącza Boost. |
| **Wybór napięcia PD** | 41 `PB5`, 42 `PB6`, 43 `PB7` | Idą do układu U10 (XSP16). Procesor zwiera wybrane linie do masy i tak prosi ładowarkę o napięcie. Kombinacje są w tabeli niżej. |
| **Dane z układu PD** | 31 `PA10` | Tędy U10 podaje uzgodnione napięcie i prąd (UART 9600). |
| **Dane USB** | 32 `PA11` D−, 33 `PA12` D+ | Służą do wgrywania firmware przez USB-C. |
| **Przełącznik USB** | 40 `PB4` | Steruje układem RS2228. Stan niski łączy linie danych gniazda USB-C z procesorem (wgrywanie firmware). W zwykłej pracy jest stan wysoki. |
| **Programowanie** | 34 `PA13` SWDIO, 37 `PA14` SWCLK | Pola DIO i CLK na złączu J1. Tu podłącza się ST-Link. |
| **Zegar i start** | 5 `PD0`, 6 `PD1`, 7 `NRST`, 44 `BOOT0` | Kwarc 8 MHz, reset i wybór trybu startu. |
| **Zasilanie** | 1 `VBAT`, 24 i 48 `VDD`, 9 `VDDA`, 23 i 47 `VSS`, 8 `VSSA` | Zasilanie około 3,3 V i masa. **Wyższe napięcie na tych nóżkach zniszczy procesor.** |
| **Nieużywane przez CF** | 2–4 `PC13`–`PC15`, 30 `PA9`, 35 `PF6`, 36 `PF7`, 38 `PA15`, 39 `PB3` | CF niczym na nich nie steruje. `PA9` to wyjście UART, które pozostaje odłączone, żeby nie zakłócać układu PD. |

**Jak procesor prosi o napięcie USB-C PD**

| Napięcie | `PB5` | `PB6` | `PB7` |
| --- | --- | --- | --- |
| bez prośby (start) | – | – | – |
| 9 V | masa | – | – |
| 12 V | – | masa | – |
| 15 V | masa | masa | – |
| 20 V | – | – | masa |
| 28 V | masa | – | masa |

„–” oznacza, że linia jest puszczona wolno.

### Kolejne etapy projektu

- [ ] Udokumentować połączenia pinów MCU z wyświetlaczem, złączem USB i układami sterowania grzałkami.
- [ ] Potwierdzić oznaczenia Q3 i Q5 oraz przypisać każdy tor grzania do właściwego grota.
- [ ] Zebrać dokumentację potrzebną do opracowania alternatywnego, otwartego firmware.

## 📟 Menu Custom Firmware 3.7

Poniżej są ekrany stacji z CF 3.7 i opis każdej opcji. Pliki i poradnik wgrywania znajdziesz w folderze [Custom FW](Custom%20FW/). Obrazy wygenerowano z kodu firmware, wartości na nich są przykładowe.

**Przejdź do:** [Przyciski](#przyciski) · [Ekrany pracy](#ekrany-pracy) · [Sleep](#menu-sleep) · [Handle](#menu-handle) · [System](#menu-system) · [Ostrzeżenia](#ostrzeżenia-i-błędy)

### Przyciski

Długie przytrzymanie trwa około 1 sekundy.

| Gdzie | Przycisk | Co robi |
| --- | --- | --- |
| Ekran główny | `+` / `−` krótko | zmienia temperaturę o krok ustawiony w Step Adj |
| Ekran główny | `OK` krótko | przełącza preset 1 → 2 → 3 |
| Ekran główny | `+` długo | **włącza grzanie**, kasuje też błąd |
| Ekran główny | `−` długo | **wyłącza grzanie** |
| Ekran główny | `+` i `−` razem | pokazuje lub zamyka wykres temperatury |
| Ekran główny | `OK` długo | Standby |
| Standby | `OK` krótko | powrót do pracy |
| Standby | `OK` długo | menu Settings |
| Menu | `+` / `−` | wybór pozycji lub zmiana wartości |
| Menu | `OK` krótko | wejście, zatwierdzenie albo następne pole |
| Menu | `OK` długo | powrót |

> [!WARNING]
> Stacja pamięta, czy grzanie było włączone. Jeśli tak, groty zaczną grzać od razu po przejściu ze Standby na ekran główny.

### Ekrany pracy

| Ekran | Nazwa | Co pokazuje |
| --- | --- | --- |
| <img src="Images/LCD_3.7/start_notice.png" width="240" alt="start_notice"> | Pierwsze uruchomienie | Przypomina, żeby **nigdy nie podłączać naraz USB-C PD i zasilania DC**. OK potwierdza. |
| <img src="Images/LCD_3.7/standby.png" width="240" alt="standby"> | Standby | Groty nie grzeją. Licznik pokazuje, jak długo trwa Standby. Stacja zawsze startuje w tym trybie. |
| <img src="Images/LCD_3.7/standby_clock.png" width="240" alt="standby_clock"> | Standby z zegarem | Po ustawieniu zegara widać godzinę, a pod nią czas Standby. Jeśli budzik jest włączony, na dole jest jego godzina. |
| <img src="Images/LCD_3.7/home_off.png" width="240" alt="home_off"> | Grzanie wyłączone | `HEAT OFF` na dole. Duże cyfry to temperatura lewego (L) i prawego (R) grota. |
| <img src="Images/LCD_3.7/home_max.png" width="240" alt="home_max"> | Start grzania | Przez pierwsze 2 sekundy `MAX` pokazuje największą moc dla obecnego napięcia i ustawionych limitów. |
| <img src="Images/LCD_3.7/home_heating.png" width="240" alt="home_heating"> | Praca | U góry preset, napięcie wejściowe, rodzaj zasilania i głośnik. W środku szacowana moc obu grotów. Paski pod cyframi pokazują moc każdego grota, a na dole jest ustawiona temperatura. |
| <img src="Images/LCD_3.7/home_graph.png" width="240" alt="home_graph"> | Wykres | Temperatura lewego i prawego grota na żywo. Linia przerywana to cel. `+` / `−` zmienia zakres czasu, `OK` zamyka wykres. |
| <img src="Images/LCD_3.7/home_boost.png" width="240" alt="home_boost"> | Boost | Chwilowe podniesienie temperatury. Widać pozostałe sekundy i malejący pasek. |
| <img src="Images/LCD_3.7/home_sleep.png" width="240" alt="home_sleep"> | Sleep | Stacja nieużywana trzyma niższą temperaturę. Ruch albo dowolny przycisk ją budzi. |
| <img src="Images/LCD_3.7/home_left.png" width="240" alt="home_left"> | Jeden grot | Tak wygląda ekran, gdy w Heating Mode wybrano Left albo Right. |

### Menu Settings

<img src="Images/LCD_3.7/settings.png" width="240" alt="settings">

Trzy działy: **Sleep** (oszczędzanie grotów), **Handle** (grzanie i groty) oraz **System** (ekran, dźwięk, zegar i informacje).

### Menu Sleep

<img src="Images/LCD_3.7/sleep_menu.png" width="240" alt="sleep_menu">

| Ekran | Opcja | Co robi |
| --- | --- | --- |
| <img src="Images/LCD_3.7/sleep_time.png" width="240" alt="sleep_time"> | **1. Sleep Time** | Po ilu minutach bez ruchu i przycisków temperatura spada do Sleep Temp. Zakres 1–30 min, `OK` włącza i wyłącza. Domyślnie 5 min. |
| <img src="Images/LCD_3.7/standby_time.png" width="240" alt="standby_time"> | **2. Standby Time** | Po ilu minutach bez ruchu i przycisków grzanie wyłącza się całkowicie. Zakres 1–30 min, `OK` włącza i wyłącza. Domyślnie 10 min. Podniesienie stacji wraca wtedy do pracy. |
| <img src="Images/LCD_3.7/sleep_temp.png" width="240" alt="sleep_temp"> | **3. Sleep Temp** | Temperatura w trybie Sleep, 50–200 °C. Domyślnie 100 °C. Nigdy nie będzie wyższa niż ustawiona temperatura pracy. |

### Menu Handle

<img src="Images/LCD_3.7/handle_menu_1.png" width="240" alt="handle_menu_1"> <img src="Images/LCD_3.7/handle_menu_2.png" width="240" alt="handle_menu_2"> <img src="Images/LCD_3.7/handle_menu_4.png" width="240" alt="handle_menu_4">

| Ekran | Opcja | Co robi |
| --- | --- | --- |
| <img src="Images/LCD_3.7/preset_temp.png" width="240" alt="preset_temp"> | **1. Preset Temp** | Trzy zapamiętane temperatury, 50–450 °C. `OK` wybiera CH1, CH2 lub CH3, `+` / `−` zmienia wartość. Domyślnie 250, 300 i 350 °C. |
| <img src="Images/LCD_3.7/power_limit.png" width="240" alt="power_limit"> | **2. Power Limit** | Limit mocy pobieranej przez stację, 10–100 W co 5 W. Przydatny przy słabszym zasilaczu. `OK` włącza i wyłącza. Domyślnie wyłączony. |
| <img src="Images/LCD_3.7/current_limit.png" width="240" alt="current_limit"> | **3. Current Limit** | Limit prądu pobieranego przez stację, 1–5 A. Na dole widać największą moc grzania przy tym ustawieniu. Domyślnie 3 A. **Więcej ustaw tylko wtedy, gdy zasilacz, kabel i płytka PD na pewno to wytrzymają.** |
| <img src="Images/LCD_3.7/step_adj.png" width="240" alt="step_adj"> | **4. Step Adj** | O ile stopni zmienia się temperatura po jednym naciśnięciu `+` lub `−`, 1–50. Domyślnie 5. |
| <img src="Images/LCD_3.7/temp_cal_l.png" width="240" alt="temp_cal_l"> | **5. Temp Cal(L)** | Korekta lewego grota od −10 do +10 °C w trzech punktach: 150, 250 i 350 °C. `OK` zmienia punkt. **Korekty się sumują:** powyżej 150 °C dochodzi druga, a powyżej 250 °C trzecia. |
| <img src="Images/LCD_3.7/temp_cal_r.png" width="240" alt="temp_cal_r"> | **6. Temp Cal(R)** | To samo dla prawego grota. |
| <img src="Images/LCD_3.7/heating_mode.png" width="240" alt="heating_mode"> | **7. Heating Mode** | **Auto** grzeje włożone groty, wystarczy jeden. **Both** wymaga obu. **Left** i **Right** grzeją tylko jeden. Domyślnie Auto. |
| <img src="Images/LCD_3.7/boost.png" width="240" alt="boost"> | **8. Boost** | Mocne potrząśnięcie stacją w czasie grzania podnosi temperaturę o 10–100 °C na 10–120 s, najwyżej do 450 °C. Drugie potrząśnięcie kończy Boost. `OK` przełącza stopnie i czas, 0 °C wyłącza funkcję. Domyślnie wyłączony. |
| <img src="Images/LCD_3.7/graph_time.png" width="240" alt="graph_time"> | **9. Graph Time** | Ile czasu mieści się na wykresie: 10, 15, 30 lub 60 s. Domyślnie 60 s. |
| <img src="Images/LCD_3.7/voltage_adj.png" width="240" alt="voltage_adj"> | **10. Voltage Adj** | Napięcie, o które stacja prosi ładowarkę USB-C PD: 9, 12, 15, 20 lub 28 V. Nie działa przy zasilaniu DC ani przez osobną płytkę PD trigger. Domyślnie 20 V. |

### Menu System

<img src="Images/LCD_3.7/system_menu_1.png" width="240" alt="system_menu_1"> <img src="Images/LCD_3.7/system_menu_2.png" width="240" alt="system_menu_2"> <img src="Images/LCD_3.7/system_menu_3.png" width="240" alt="system_menu_3"> <img src="Images/LCD_3.7/system_menu_5.png" width="240" alt="system_menu_5">

| Ekran | Opcja | Co robi |
| --- | --- | --- |
| <img src="Images/LCD_3.7/hand_mode.png" width="240" alt="hand_mode"> | **1. Hand Mode** | Obrót ekranu dla lewej (Left) lub prawej (Right) ręki. **Auto** obraca ekran samo. Za pierwszym razem stacja prosi, by potrzymać ją w prawej, a potem w lewej ręce i nacisnąć `OK`. |
| <img src="Images/LCD_3.7/motion_sensor.png" width="240" alt="motion_sensor"> | **2. Motion Sensor** | Czułość czujnika ruchu, który budzi stację i nie pozwala jej zasnąć podczas pracy: OFF, Low, Mid, High. Domyślnie Mid. |
| <img src="Images/LCD_3.7/unit.png" width="240" alt="unit"> | **3. Unit** | Jednostka temperatury: °F, °C lub K. |
| <img src="Images/LCD_3.7/sound.png" width="240" alt="sound"> | **4. Sound** | Dźwięki i głośność 1–10. `OK` włącza i wyłącza. |
| <img src="Images/LCD_3.7/brightness.png" width="240" alt="brightness"> | **5. Brightness** | Jasność ekranu, 10–100. |
| <img src="Images/LCD_3.7/theme.png" width="240" alt="theme"> | **6. Theme** | Tło: Dark (czarne), Navy (granatowe) lub Light (jasne). |
| <img src="Images/LCD_3.7/color.png" width="240" alt="color"> | **7. Color** | Kolor ramek i napisów: Blue, Green, Yellow, Amber, Purple, Pink lub Cyan. |
| <img src="Images/LCD_3.7/clock.png" width="240" alt="clock"> | **8. Clock** | Ustawienie godziny. `OK` przełącza godziny i minuty. Stacja nie ma baterii, więc **po odłączeniu zasilania zegar trzeba ustawić od nowa**. |
| <img src="Images/LCD_3.7/alarm.png" width="240" alt="alarm"> | **9. Alarm** | Budzik. `OK` przechodzi kolejno: godziny, minuty, ON/OFF. Działa tylko przy podłączonym zasilaniu i ustawionym zegarze. |
| <img src="Images/LCD_3.7/pd_info.png" width="240" alt="pd_info"> | **10. PD Info** | Dane zasilania do diagnostyki: napięcie wejściowe i odpowiedź układu USB-C PD. `+` / `−` ręcznie zmienia żądane napięcie, `OK` wraca do automatu. Przy zwykłej pracy nic tu nie zmieniaj. |
| <img src="Images/LCD_3.7/firmware_update.png" width="240" alt="firmware_update"> | **11. Firmware Update** | Uruchamia bootloader, żeby wgrać nowy firmware przez USB-C. |
| <img src="Images/LCD_3.7/about.png" width="240" alt="about"> | **12. About** | Wersja firmware i bootloadera oraz typ grotów. |
| <img src="Images/LCD_3.7/factory_reset.png" width="240" alt="factory_reset"> | **13. Factory Reset** | Przywraca domyślne ustawienia CF, także kalibrację i presety. Firmware zostaje bez zmian. |

### Ostrzeżenia i błędy

Po większości błędów grzanie się wyłącza. Usuń przyczynę i przytrzymaj `+`, żeby włączyć je ponownie.

| Ekran | Napis | Co oznacza |
| --- | --- | --- |
| <img src="Images/LCD_3.7/no_tips.png" width="240" alt="no_tips"> | **No tips detected** / **Tip not detected** | Brak grota albo grot źle włożony. Ekran wskazuje stronę i sam znika po włożeniu grota. |
| <img src="Images/LCD_3.7/weak_psu.png" width="240" alt="weak_psu"> | **WEAK** | Zasilacz nie nadąża i napięcie spada. Stacja sama zmniejsza moc i **grzeje dalej**. Liczba to napięcie pod obciążeniem. |
| <img src="Images/LCD_3.7/low_vin.png" width="240" alt="low_vin"> | **LOW** | Za niskie napięcie, poniżej 7,5 V. Grzanie wyłączone. Sprawdź zasilacz i kabel. |
| <img src="Images/LCD_3.7/hot.png" width="240" alt="hot"> | **HOT L** / **HOT R** | Grot za bardzo przekroczył ustawioną temperaturę. Liczba to temperatura w chwili wyłączenia. |
| <img src="Images/LCD_3.7/no_heat.png" width="240" alt="no_heat"> | **NO HEAT L** / **NO HEAT R** | Grot dostaje moc, ale się nie nagrzewa. Sprawdź, czy jest dobrze włożony i sprawny. |
| <img src="Images/LCD_3.7/alarm_ring.png" width="240" alt="alarm_ring"> | **ALARM** | Dzwoni budzik. Dowolny przycisk go wyłącza, sam cichnie po 10 minutach. |

Rzadsze napisy, już bez obrazków:

| Napis | Co oznacza |
| --- | --- |
| `WAIT` | Stacja sprawdza zasilanie zaraz po włączeniu. To nie błąd. |
| `TIMEOUT` | 30 minut grzania bez ruchu i przycisków. Grzanie wyłączone. |
| `SIDE ERR` | Nagrzewa się grot, który miał być wyłączony. **Odłącz zasilanie i sprawdź stację.** |
| `ADC ERR` | Błąd pomiaru. Odłącz i podłącz zasilanie. |
| `LIMIT` | Przekroczony najwyższy dopuszczalny limit temperatury. **Odłącz zasilanie.** |

## 📚 Materiały i współpraca

- [FNIRSI HS-ST1 — strona produktu i specyfikacja producenta](https://www.fnirsi.com/products/hs-st1)
- [Artery — producent mikrokontrolera](https://www.arterychip.com/)

Masz inną wersję płytki lub udało Ci się odczytać zatarte oznaczenie? [Dodaj zgłoszenie](https://github.com/pmbb81-wq/FNIRSI-HS-ST1/issues/new) ze zdjęciem, numerem rewizji PCB i oznaczeniem elementu.
