# MeiserFEM — DIN EN 1317 Crash-Validierung (TB11 – TB81)

🌐 **Live GitHub Pages:** **https://frankurueckert.github.io/MeiserFEM-EN1317-Validation/**

Interaktive Validierungsseite der 100-%-Pure-Quad-Fahrzeugflotte (**ANSYS LS-DYNA R14.1.1 SMP Double Precision**, `v0002`) im direkten Vergleich mit realen **YouTube-Crashtests** (Euro NCAP, CTS, AISICO, CIDAUT, DTC):

- **TB11** — Opel Corsa B (`900 kg`, AISICO #2519 Meiser Rail 4.0 Baseline, `1.150 ms`)
- **TB32** — BMW 525i E39 (`1.500 kg`, `V1` 90°-Wand, `V1b` 40-%-Offset Euro NCAP, `V2` 20° starr, **`V6` reale verformbare Meiser Rail 4.0**)
- **TB42** — Renault Midlum 220 dCi (`10.000 kg`, `V3` H1 15°, `360 ms`, `0` erodierte Schalen)
- **TB51** — Volvo B10R-59 (`13.000 kg`, `V4` H2 20°, `560 ms` inkl. `THD101GD`-Heckmotor-Tail-Slap, `0` Gegenseiten-Defekte)
- **TB81** — MAN TGA 18.430 + 3-Achs-Auflieger (`38.000 kg`, `V5` H4b-W2 20°, `420 ms`, Königszapfen `Δψ = 3,0°`)

### Highlights
- **7 / 7 Läufe `Normal termination`** (`0` Fehler, `HG_min = +0,0 kJ`, `ER = 0,9991–1,0018`)
- **`−96,9 %` Gegenseiten-Defekte** (`1.277 → 39` Quads mit `ε_pl > 5 %`) durch `1,00×`-Dichten, `ELFORM=16 + IHQ=8` und duktile `ELFORM=3`-Truss-Welds
- **14 H.264-MP4-Crash-Animationen** direkt neben eingebetteten YouTube-Prüfstandsvideos
- Interaktiver **Vorher/Nachher-Slider** (`v0001` vs. `v0002`), **18 Pure-Quad-Gitterbilder**, **4-Panel-Dashboards** & filterbarer **30-Quellen-Videokatalog**

Siehe auch: [MeiserFEM-Crash-Movies (Opel Corsa HD-Filme)](https://frankurueckert.github.io/MeiserFEM-Crash-Movies/)
