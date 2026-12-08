# MeiserFEM — DIN EN 1317-2 & DIN EN 16303:2020 Crash-Zertifizierung (`TB11` – `TB81` · Phase 4 `v0004`)

🌐 **Live GitHub Pages:** **https://frankurueckert.github.io/MeiserFEM-EN1317-Validation/**

Interaktive Validierungs- und Zertifizierungsseite der 100-%-Pure-Quad-Fahrzeugflotte (**ANSYS LS-DYNA R14.1.1 SMP Double Precision**, `v0004`) im direkten Vergleich mit realen **YouTube-Crashtests** (Euro NCAP, CTS, AISICO, Margaritelli, Metalesa, Musilli, DTC):

- **TB11** — Opel Corsa B (`900 kg`, AISICO #2519 Meiser Rail 4.0 Baseline `1.150 ms` + **`V7` N2-Teilprüfung 1 an Meiser Rail 2.0 + Box + Langloch, `550 ms`**)
- **TB32** — BMW 525i E39 (`1.500,05 kg`, `V1` 90°-Wand, `V1b` 40-%-Offset Euro NCAP, `V2` 20° starr, `V6/V6b/V6c` A/B/C-Studie, **`V6e` 2×2-Kausalitäts-Ablation `FS=0,18`**, **`V6d` N2-Teilprüfung 2 `550 ms`**)
- **TB42** — Renault Midlum 220 dCi (`9.999,37 kg`, `V3` H1 15° starr + **`V8` erster 3D-Deformations-Schwerlasttest H1 an Meiser Rail 2.0 + Box + Langloch, `920 ms`, `0` erodierte Schalen!**)
- **TB51** — Volvo B10R-59 (`12.999,92 kg`, `V4` H2 20°, `560 ms` inkl. `THD101GD`-Heckmotor-Tail-Slap, `0,00 %` Hourglass, nur `1` Gegenseiten-Quad `> 5 %`)
- **TB81** — MAN TGA 18.430 + 3-Achs-Auflieger (`38.010,08 kg`, `V5` H4b-W2 20°, `780 ms`, alle 3 Impulse bis `5.334 kN` CFC60, `0,00 %` Hourglass!)

### Highlights Phase 4 (`v0004`)
- **13 / 13 aktive Showcase-Läufe `Normal termination`** (`0` Fehler, `5,15 Mio.` explizite DP-Zyklen, `ER = 0,9991–1,0078`)
- **DIN EN 16303:2020 Numerik-Konformität:** **`0,00 %` Hourglass** auf allen Schwerlastfahrzeugen (`TB42`, `TB51`, `TB81` durch `100 % ELFORM=16 + IHQ=8`; `V5`: `1.106,8 → 0,00 kJ`, `SL`: `−980,1 → +190,8 kJ`), `V6d`: **`3,26 % ≤ 5,0 %`**, `V8`: **`1,09 % ≤ 5,0 %`**, exakte `d3hsp`-Massen (`< 0,03 %` Fehler)
- **Vollständige DIN EN 1317-2 Tab. 2 `N2`-Doppelqualifikation (`TB11` + `TB32`):** Auf identischer Hardware bestehen **`V7` (`TB11`, `ASI = 0,75 [A]`, `THIV = 21,9 km/h`, `D_m = 647 mm [W3]`)** und **`V6d` (`TB32`, `ASI = 0,73 [A]`, `THIV = 18,7 km/h`, `D_m = 1.179 mm [W5]`)** inkl. offizieller **10-m-CEN-Austrittsbox (`§4.3`)**
- **Wissenschaftliche `2×2`-Ablation (`V6e`):** Horizontales `±14 mm`-Langloch (`MAT_068`) verhindert auch bei hohem Reibwert `FS = 0,18` jeglichen Schrauben-Zipper (`10/48` statt `48/48` Bolzen, `ASI = 0,61 [A]`, `D_m = 1.139 mm [W5]`)
- **Erster 10-t-LKW-Schutzplankentest `H1` (`V8`, `920 ms`):** `D_m = 1.369 mm (W5)`, `VI = 2,12 m (VI7)`, Wanken `φ = 1,6°`, `ASI = 0,09 (A)`, `0` erodierte Schalen, 20-m-CEN-Austrittsbox bestanden
- **24 H.264-MP4-Crash-Animationen**, interaktiver **Vorher/Nachher-Slider**, **18 Pure-Quad-Gitterbilder**, **CEN-Austrittsbox- & EN-16303-Tafeln** sowie filterbarer **30-Quellen-Videokatalog**

Siehe auch: [MeiserFEM-Crash-Movies (Opel Corsa HD-Filme)](https://frankurueckert.github.io/MeiserFEM-Crash-Movies/)
