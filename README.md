# Autonomous Fire Detection and Response Rover

Projekt autonomicznego robota gąsienicowego przeznaczonego do wykrywania i lokalizowania źródeł ognia oraz ich gaszenia, realizowany w ramach **Koła Naukowego Robotyka Automatyka Informatyka (KN RAI)** na Politechnice Poznańskiej.

---

## Spis treści
- [Opis projektu](#opis-projektu)
- [Architektura sprzętowa i BOM](#architektura-sprzętowa-i-bom)
- [Zasilanie i układ napędowy](#zasilanie-i-układ-napędowy)
- [Schemat połączeń](#schemat-połączeń)
- [Struktura repozytorium](#struktura-repozytorium)
- [Uruchomienie i konfiguracja](#uruchomienie-i-konfiguracja)
- [Autorzy](#autorzy)

---

## Wizualizacja
![Wizualizacja 1](https://github.com/IgorTyrajski/Autonomous-Fire-detection-and-response-rover-/blob/main/vis/rover_photo_1.png "Wizualizacja 1")

![Wizualizacja 2](https://github.com/IgorTyrajski/Autonomous-Fire-detection-and-response-rover-/blob/main/vis/rover_photo_2.png "Wizualizacja 2")

![Wizualizacja 3](https://github.com/IgorTyrajski/Autonomous-Fire-detection-and-response-rover-/blob/main/vis/rover_photo_gen.jpeg "Wizualizacja 3")

---

## Opis projektu
Celem projektu jest zbudowanie mobilnej platformy gąsienicowej zdolnej do autonomicznego patrolowania terenu, wykrywania płomieni w podczerwieni, omijania przeszkód oraz precyzyjnego skierowania strumienia wody na źródło ognia z jednoczesną sygnalizacją dźwiękową.

**Główne funkcjonalności:**
* **Wykrywanie ognia:** Wielokierunkowa detekcja płomieni za pomocą matrycy 8 analogowych czujników IR (760–1100 nm) oraz monitorowanie temperatury otoczenia.
* **Nawigacja i unikanie przeszkód:** Pomiar odległości w czasie rzeczywistym z wykorzystaniem czujników ultradźwiękowych.
* **System gaśniczy:** Pompa wodna sterowana przekaźnikiem z optoizolacją oraz dysza kierunkowa osadzona na serwomechanizmie.
* **Sygnalizacja:** Komunikaty głosowe i alarmy dźwiękowe odtwarzane przez moduł MP3.

---

## Architektura sprzętowa i BOM

Pełny kosztorys wraz z linkami do komponentów znajduje się w arkuszu kalkulacyjnym:
**[Kosztorys projektu – Google Sheets](https://docs.google.com/spreadsheets/d/1thVooKLwJ0NB4sLATd_aFECPfqUEAC1ZAvLQsDwI24E/edit?gid=0#gid=0)**

| Kategoria | Komponent / Model | Ilość | Rola w systemie |
| :--- | :--- | :---: | :--- |
| **Mikrokontroler** | ESP32-S3-DEV-KIT-N8R8 (Waveshare) | 1 | Jednostka centralna, logika sterowania, Wi-Fi / BLE |
| **Podwozie i napęd** | DFRobot Black Gladiator (ROB0153) | 1 | Gąsienicowa platforma jezdna z silnikami DC |
| **Sterownik silników** | Pololu TB6612FNG (13,5V / 1A) | 1 | Dwukanałowy mostek H sterujący napędem gąsienic |
| **Detekcja ognia** | Czujnik płomieni 760–1100 nm (Waveshare 9521) | 8 | Wykrywanie kierunku i natężenia płomienia |
| **Pomiar odległości** | Ultradźwiękowy czujnik HY-SRF05 (2–400 cm) | 2 | Wykrywanie i omijanie przeszkód |
| **Pomiar temperatury** | Cyfrowy czujnik DS18B20 (1-Wire) | 2 | Kontrola temperatury w pobliżu źródła ciepła |
| **Układ gaśniczy** | Pompa wodna 6V + przekaźnik 5V z optoizolacją | 1 | Podawanie środka gaśniczego |
| **Pozycjonowanie dyszy** | Serwomechanizm TowerPro MG90S | 1 | Precyzyjne kierowanie strumienia wody |
| **Sygnalizacja audio** | DFPlayer Mini + głośnik 5W 8Ω (Waveshare) | 1 | Odtwarzanie alertów dźwiękowych z karty microSD |
| **Zasilanie** | 4× ogniwo Li-Ion 18650 (2200 mAh) + 2× przetwornica step-down LM2596 | 1 | Niezależne szyny zasilania dla logiki i elementów wykonawczych |

---

## Zasilanie i układ napędowy
System zasilany jest z pakietów ogniw **18650 Li-Ion** umieszczonych w dedykowanych koszykach. Napięcie jest obniżane i stabilizowane przez dwie niezależne przetwornice **step-down LM2596** (do 3A), co pozwala odseparować zasilanie wrażliwej elektroniki (ESP32-S3, czujniki, DFPlayer) od zakłóceń generowanych przez silniki napędu, serwomechanizm oraz pompę wody.

---

## Schemat połączeń
![Schemat połączeń robota](vis/schemat_polaczen_v2.png "Schemat połączeń")

Projekt KiCad: [vis/Schemat_elektryczny_ogniorobota_v2](vis/Schemat_elektryczny_ogniorobota_v2)

---

## Struktura repozytorium

```text
├── hardware/           # Schematy elektryczne (KiCad), projekty PCB oraz modele 3D
├── firmware/           # Kod źródłowy dla ESP32-S3
├── docs/               # Dokumentacja techniczna i diagramy połączeń
└── README.md           # Opis projektu i dokumentacja główna
