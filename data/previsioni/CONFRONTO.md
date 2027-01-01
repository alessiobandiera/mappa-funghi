# Previsioni di pioggia contro pioggia misurata (stazioni SIR)

Periodo 2025-04-15 – 2026-12-31. Stazioni: 15. Modelli: Open-Meteo automatico (usato fino al 9/10/2026), ECMWF AIFS (IA), ECMWF IFS, GFS (USA), ICON-D2 2 km, ICON (DWD), ICON-2I ItaliaMeteo 2 km, AROME France HD 1,5 km.
Giorno D = pioggia dalle 9 del giorno prima alle 9 di D (come l'archivio SIR). Ogni tabella usa gli stessi giorni e stazioni per tutti i modelli con quell'anticipo. CSI: 1 = perfetto, 0 = mai preso.

## Verdetto sulla scelta attuale (media AROME + ECMWF + AIFS + ICON-2I)

Pioggia utile per la buttata (≥13 mm in 3 giorni), CSI della scelta attuale e della migliore alternativa per anticipo:

- anticipo 0: 0.72 (migliore alternativa media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS 0.73)
- anticipo 1: 0.69 (migliore alternativa media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS 0.70)
- anticipo 2: 0.66 (migliore alternativa media dei modelli disponibili 0.67)
- anticipo 3: 0.61 (migliore alternativa media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS 0.63)
- anticipo 4: 0.61 (migliore alternativa ECMWF AIFS (IA) 0.62)
- anticipo 5: 0.60 (migliore alternativa ECMWF AIFS (IA) 0.60)
- anticipo 6: 0.55 (migliore alternativa media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS 0.54)
- anticipo 7: 0.50 (migliore alternativa media AROME + ECMWF + AIFS + ICON-2I + GFS 0.49)

**La scelta attuale resta la migliore** (o entro 0,03 dalla migliore) a tutti gli anticipi.

## Anticipo 0 giorni (9124 giorni-stazione)

| modello | ≥3 mm CSI | presi | falsi allarmi | prev./oss. | ≥20 mm CSI | presi | falsi | pioggia utile 3 gg CSI | presi | falsi | errore mm | scarto mm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| media AROME + ECMWF + ICON-2I + ICON | 0.67 | 0.87 | 0.25 | 1.17 | 0.56 | 0.66 | 0.20 | 0.72 | 0.87 | 0.19 | 2.65 | -0.53 |
| media dei modelli disponibili | 0.66 | 0.86 | 0.26 | 1.16 | 0.51 | 0.58 | 0.18 | 0.71 | 0.83 | 0.17 | 2.75 | -0.92 |
| media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS | 0.66 | 0.89 | 0.28 | 1.23 | 0.56 | 0.65 | 0.20 | 0.73 | 0.88 | 0.20 | 2.72 | -0.53 |
| media AROME + ECMWF + ICON-2I | 0.66 | 0.89 | 0.28 | 1.24 | 0.58 | 0.73 | 0.26 | 0.71 | 0.89 | 0.22 | 2.75 | -0.01 |
| media AROME + ECMWF + AIFS + ICON-2I + GFS | 0.65 | 0.90 | 0.30 | 1.28 | 0.56 | 0.69 | 0.25 | 0.72 | 0.90 | 0.21 | 2.80 | -0.22 |
| media AROME + ECMWF + AIFS + ICON-2I | 0.65 | 0.89 | 0.29 | 1.27 | 0.57 | 0.71 | 0.26 | 0.72 | 0.89 | 0.22 | 2.79 | -0.12 |
| AROME France HD 1,5 km | 0.65 | 0.85 | 0.27 | 1.17 | 0.56 | 0.79 | 0.34 | 0.71 | 0.89 | 0.23 | 3.20 | +0.91 |
| ECMWF AIFS (IA) | 0.60 | 0.89 | 0.35 | 1.37 | 0.45 | 0.58 | 0.32 | 0.66 | 0.85 | 0.25 | 3.30 | -0.45 |
| ECMWF IFS | 0.59 | 0.84 | 0.33 | 1.26 | 0.46 | 0.62 | 0.36 | 0.65 | 0.81 | 0.24 | 3.50 | -0.18 |
| GFS (USA) | 0.58 | 0.83 | 0.34 | 1.25 | 0.43 | 0.53 | 0.31 | 0.63 | 0.78 | 0.24 | 3.42 | -0.61 |
| ICON-2I ItaliaMeteo 2 km | 0.57 | 0.72 | 0.26 | 0.97 | 0.43 | 0.56 | 0.34 | 0.59 | 0.73 | 0.24 | 3.44 | -0.74 |
| Open-Meteo automatico (usato fino al 9/10/2026) | 0.52 | 0.59 | 0.20 | 0.74 | 0.32 | 0.36 | 0.28 | 0.50 | 0.56 | 0.17 | 3.51 | -2.06 |
| ICON-D2 2 km | 0.51 | 0.59 | 0.20 | 0.73 | 0.32 | 0.36 | 0.28 | 0.50 | 0.55 | 0.17 | 3.52 | -2.09 |
| ICON (DWD) | 0.51 | 0.59 | 0.20 | 0.73 | 0.32 | 0.36 | 0.28 | 0.50 | 0.55 | 0.17 | 3.52 | -2.09 |

## Anticipo 1 giorno (8614 giorni-stazione)

| modello | ≥3 mm CSI | presi | falsi allarmi | prev./oss. | ≥20 mm CSI | presi | falsi | pioggia utile 3 gg CSI | presi | falsi | errore mm | scarto mm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| media dei modelli disponibili | 0.65 | 0.83 | 0.25 | 1.10 | 0.46 | 0.51 | 0.17 | 0.68 | 0.77 | 0.14 | 3.03 | -1.39 |
| media AROME + ECMWF + ICON-2I + ICON | 0.65 | 0.83 | 0.25 | 1.11 | 0.52 | 0.61 | 0.22 | 0.68 | 0.80 | 0.18 | 2.92 | -0.96 |
| media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS | 0.65 | 0.85 | 0.27 | 1.17 | 0.51 | 0.59 | 0.21 | 0.70 | 0.82 | 0.18 | 2.99 | -0.97 |
| media AROME + ECMWF + AIFS + ICON-2I | 0.65 | 0.87 | 0.28 | 1.21 | 0.53 | 0.67 | 0.28 | 0.69 | 0.86 | 0.22 | 3.02 | -0.42 |
| media AROME + ECMWF + AIFS + ICON-2I + GFS | 0.65 | 0.87 | 0.28 | 1.22 | 0.53 | 0.64 | 0.26 | 0.69 | 0.85 | 0.21 | 3.03 | -0.62 |
| media AROME + ECMWF + ICON-2I | 0.65 | 0.85 | 0.27 | 1.16 | 0.54 | 0.68 | 0.27 | 0.68 | 0.84 | 0.22 | 2.98 | -0.39 |
| AROME France HD 1,5 km | 0.62 | 0.79 | 0.26 | 1.07 | 0.51 | 0.67 | 0.32 | 0.67 | 0.81 | 0.20 | 3.33 | +0.18 |
| ECMWF IFS | 0.60 | 0.83 | 0.31 | 1.20 | 0.43 | 0.55 | 0.35 | 0.63 | 0.77 | 0.24 | 3.65 | -0.65 |
| ECMWF AIFS (IA) | 0.59 | 0.90 | 0.36 | 1.41 | 0.46 | 0.59 | 0.32 | 0.66 | 0.85 | 0.26 | 3.55 | -0.52 |
| ICON-2I ItaliaMeteo 2 km | 0.57 | 0.70 | 0.25 | 0.93 | 0.41 | 0.55 | 0.38 | 0.59 | 0.72 | 0.24 | 3.76 | -0.70 |
| GFS (USA) | 0.56 | 0.78 | 0.33 | 1.16 | 0.34 | 0.41 | 0.32 | 0.62 | 0.72 | 0.19 | 3.66 | -1.43 |
| Open-Meteo automatico (usato fino al 9/10/2026) | 0.44 | 0.50 | 0.22 | 0.64 | 0.27 | 0.30 | 0.27 | 0.42 | 0.46 | 0.16 | 3.83 | -2.67 |
| ICON-D2 2 km | 0.44 | 0.49 | 0.20 | 0.62 | 0.28 | 0.31 | 0.26 | 0.43 | 0.47 | 0.15 | 3.80 | -2.68 |
| ICON (DWD) | 0.44 | 0.49 | 0.20 | 0.62 | 0.28 | 0.31 | 0.26 | 0.43 | 0.47 | 0.15 | 3.80 | -2.68 |

## Anticipo 2 giorni (8674 giorni-stazione)

| modello | ≥3 mm CSI | presi | falsi allarmi | prev./oss. | ≥20 mm CSI | presi | falsi | pioggia utile 3 gg CSI | presi | falsi | errore mm | scarto mm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| media dei modelli disponibili | 0.63 | 0.85 | 0.29 | 1.19 | 0.44 | 0.54 | 0.30 | 0.67 | 0.81 | 0.21 | 3.32 | -0.90 |
| media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS | 0.63 | 0.86 | 0.30 | 1.22 | 0.45 | 0.55 | 0.29 | 0.67 | 0.82 | 0.22 | 3.36 | -0.87 |
| media AROME + ECMWF + ICON-2I + ICON | 0.63 | 0.82 | 0.28 | 1.14 | 0.45 | 0.57 | 0.32 | 0.65 | 0.80 | 0.22 | 3.37 | -0.76 |
| media AROME + ECMWF + AIFS + ICON-2I + GFS | 0.62 | 0.85 | 0.31 | 1.23 | 0.44 | 0.54 | 0.31 | 0.66 | 0.82 | 0.23 | 3.47 | -0.84 |
| media AROME + ECMWF + AIFS + ICON-2I | 0.61 | 0.86 | 0.32 | 1.25 | 0.44 | 0.57 | 0.33 | 0.66 | 0.84 | 0.25 | 3.51 | -0.58 |
| media AROME + ECMWF + ICON-2I | 0.60 | 0.80 | 0.30 | 1.14 | 0.43 | 0.56 | 0.35 | 0.64 | 0.80 | 0.24 | 3.60 | -0.63 |
| Open-Meteo automatico (usato fino al 9/10/2026) | 0.59 | 0.74 | 0.26 | 1.00 | 0.40 | 0.51 | 0.34 | 0.62 | 0.72 | 0.19 | 3.51 | -1.02 |
| ICON (DWD) | 0.59 | 0.74 | 0.26 | 1.00 | 0.40 | 0.51 | 0.34 | 0.62 | 0.72 | 0.19 | 3.51 | -1.02 |
| ECMWF IFS | 0.58 | 0.78 | 0.31 | 1.12 | 0.40 | 0.53 | 0.39 | 0.63 | 0.78 | 0.23 | 3.81 | -0.63 |
| ECMWF AIFS (IA) | 0.58 | 0.89 | 0.38 | 1.44 | 0.41 | 0.53 | 0.35 | 0.64 | 0.86 | 0.28 | 3.75 | -0.48 |
| GFS (USA) | 0.54 | 0.73 | 0.32 | 1.08 | 0.31 | 0.37 | 0.34 | 0.58 | 0.70 | 0.22 | 3.87 | -1.62 |
| ICON-2I ItaliaMeteo 2 km | 0.53 | 0.67 | 0.29 | 0.94 | 0.37 | 0.51 | 0.42 | 0.57 | 0.71 | 0.26 | 4.13 | -0.63 |

## Anticipo 3 giorni (9169 giorni-stazione)

| modello | ≥3 mm CSI | presi | falsi allarmi | prev./oss. | ≥20 mm CSI | presi | falsi | pioggia utile 3 gg CSI | presi | falsi | errore mm | scarto mm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| media dei modelli disponibili | 0.60 | 0.83 | 0.32 | 1.23 | 0.38 | 0.48 | 0.35 | 0.63 | 0.78 | 0.23 | 3.45 | -0.71 |
| media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS | 0.59 | 0.84 | 0.34 | 1.27 | 0.37 | 0.48 | 0.37 | 0.63 | 0.79 | 0.24 | 3.50 | -0.72 |
| media AROME + ECMWF + AIFS + ICON-2I + GFS | 0.58 | 0.85 | 0.35 | 1.32 | 0.36 | 0.46 | 0.39 | 0.61 | 0.78 | 0.26 | 3.67 | -0.75 |
| media AROME + ECMWF + ICON-2I + ICON | 0.58 | 0.78 | 0.31 | 1.14 | 0.40 | 0.54 | 0.39 | 0.61 | 0.77 | 0.25 | 3.51 | -0.61 |
| media AROME + ECMWF + AIFS + ICON-2I | 0.57 | 0.86 | 0.37 | 1.35 | 0.37 | 0.50 | 0.40 | 0.61 | 0.81 | 0.29 | 3.72 | -0.48 |
| Open-Meteo automatico (usato fino al 9/10/2026) | 0.56 | 0.72 | 0.29 | 1.02 | 0.40 | 0.52 | 0.38 | 0.60 | 0.72 | 0.23 | 3.69 | -0.66 |
| ICON (DWD) | 0.56 | 0.72 | 0.29 | 1.02 | 0.40 | 0.52 | 0.38 | 0.60 | 0.72 | 0.23 | 3.69 | -0.66 |
| ECMWF AIFS (IA) | 0.55 | 0.89 | 0.41 | 1.51 | 0.36 | 0.49 | 0.41 | 0.62 | 0.84 | 0.30 | 3.86 | -0.39 |
| ECMWF IFS | 0.55 | 0.78 | 0.35 | 1.21 | 0.34 | 0.47 | 0.45 | 0.59 | 0.76 | 0.27 | 3.86 | -0.56 |
| GFS (USA) | 0.50 | 0.71 | 0.37 | 1.12 | 0.27 | 0.34 | 0.44 | 0.52 | 0.63 | 0.24 | 4.04 | -1.29 |

## Anticipo 4 giorni (8959 giorni-stazione)

| modello | ≥3 mm CSI | presi | falsi allarmi | prev./oss. | ≥20 mm CSI | presi | falsi | pioggia utile 3 gg CSI | presi | falsi | errore mm | scarto mm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS | 0.56 | 0.84 | 0.37 | 1.33 | 0.33 | 0.41 | 0.36 | 0.60 | 0.78 | 0.28 | 3.82 | -0.86 |
| media dei modelli disponibili | 0.56 | 0.82 | 0.36 | 1.29 | 0.33 | 0.42 | 0.37 | 0.61 | 0.78 | 0.26 | 3.80 | -0.91 |
| media AROME + ECMWF + AIFS + ICON-2I + GFS | 0.56 | 0.85 | 0.38 | 1.37 | 0.35 | 0.42 | 0.35 | 0.60 | 0.80 | 0.29 | 3.91 | -0.79 |
| media AROME + ECMWF + AIFS + ICON-2I | 0.56 | 0.86 | 0.39 | 1.41 | 0.37 | 0.49 | 0.39 | 0.61 | 0.81 | 0.29 | 3.94 | -0.51 |
| ECMWF AIFS (IA) | 0.54 | 0.88 | 0.42 | 1.52 | 0.34 | 0.45 | 0.41 | 0.62 | 0.84 | 0.30 | 4.04 | -0.44 |
| media AROME + ECMWF + ICON-2I + ICON | 0.54 | 0.77 | 0.36 | 1.19 | 0.37 | 0.49 | 0.40 | 0.59 | 0.75 | 0.27 | 3.85 | -0.84 |
| ECMWF IFS | 0.53 | 0.77 | 0.37 | 1.22 | 0.37 | 0.50 | 0.42 | 0.56 | 0.73 | 0.30 | 4.12 | -0.58 |
| Open-Meteo automatico (usato fino al 9/10/2026) | 0.50 | 0.68 | 0.35 | 1.05 | 0.32 | 0.42 | 0.44 | 0.56 | 0.70 | 0.27 | 4.04 | -1.09 |
| ICON (DWD) | 0.50 | 0.68 | 0.35 | 1.05 | 0.32 | 0.42 | 0.44 | 0.56 | 0.70 | 0.27 | 4.04 | -1.09 |
| GFS (USA) | 0.46 | 0.68 | 0.41 | 1.14 | 0.22 | 0.29 | 0.49 | 0.50 | 0.64 | 0.30 | 4.38 | -1.33 |

## Anticipo 5 giorni (9079 giorni-stazione)

| modello | ≥3 mm CSI | presi | falsi allarmi | prev./oss. | ≥20 mm CSI | presi | falsi | pioggia utile 3 gg CSI | presi | falsi | errore mm | scarto mm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| media AROME + ECMWF + AIFS + ICON-2I + GFS | 0.53 | 0.80 | 0.39 | 1.32 | 0.27 | 0.33 | 0.40 | 0.58 | 0.74 | 0.27 | 4.02 | -1.18 |
| media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS | 0.52 | 0.81 | 0.41 | 1.38 | 0.27 | 0.34 | 0.41 | 0.58 | 0.74 | 0.28 | 4.09 | -1.07 |
| media AROME + ECMWF + AIFS + ICON-2I | 0.51 | 0.83 | 0.43 | 1.47 | 0.32 | 0.43 | 0.44 | 0.60 | 0.81 | 0.31 | 4.19 | -0.43 |
| ECMWF AIFS (IA) | 0.51 | 0.87 | 0.45 | 1.59 | 0.30 | 0.42 | 0.49 | 0.60 | 0.84 | 0.32 | 4.28 | -0.22 |
| media dei modelli disponibili | 0.51 | 0.79 | 0.42 | 1.36 | 0.27 | 0.34 | 0.43 | 0.56 | 0.73 | 0.29 | 4.19 | -1.00 |
| media AROME + ECMWF + ICON-2I + ICON | 0.48 | 0.74 | 0.43 | 1.31 | 0.30 | 0.40 | 0.45 | 0.56 | 0.74 | 0.31 | 4.40 | -0.68 |
| ECMWF IFS | 0.47 | 0.72 | 0.42 | 1.23 | 0.32 | 0.44 | 0.47 | 0.55 | 0.73 | 0.30 | 4.44 | -0.64 |
| Open-Meteo automatico (usato fino al 9/10/2026) | 0.43 | 0.66 | 0.45 | 1.19 | 0.23 | 0.32 | 0.54 | 0.48 | 0.65 | 0.36 | 4.87 | -0.72 |
| ICON (DWD) | 0.43 | 0.66 | 0.45 | 1.19 | 0.23 | 0.32 | 0.54 | 0.48 | 0.65 | 0.36 | 4.87 | -0.72 |
| GFS (USA) | 0.38 | 0.50 | 0.38 | 0.81 | 0.14 | 0.15 | 0.44 | 0.37 | 0.41 | 0.21 | 4.30 | -2.69 |

## Anticipo 6 giorni (9124 giorni-stazione)

| modello | ≥3 mm CSI | presi | falsi allarmi | prev./oss. | ≥20 mm CSI | presi | falsi | pioggia utile 3 gg CSI | presi | falsi | errore mm | scarto mm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| media AROME + ECMWF + AIFS + ICON-2I + GFS | 0.49 | 0.78 | 0.43 | 1.37 | 0.21 | 0.24 | 0.34 | 0.53 | 0.68 | 0.29 | 4.27 | -1.49 |
| media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS | 0.48 | 0.78 | 0.45 | 1.42 | 0.21 | 0.25 | 0.41 | 0.54 | 0.70 | 0.29 | 4.35 | -1.30 |
| media dei modelli disponibili | 0.47 | 0.77 | 0.45 | 1.39 | 0.22 | 0.26 | 0.43 | 0.54 | 0.69 | 0.29 | 4.45 | -1.18 |
| media AROME + ECMWF + AIFS + ICON-2I | 0.46 | 0.81 | 0.49 | 1.58 | 0.23 | 0.29 | 0.48 | 0.55 | 0.78 | 0.35 | 4.56 | -0.61 |
| ECMWF AIFS (IA) | 0.45 | 0.83 | 0.51 | 1.69 | 0.26 | 0.35 | 0.51 | 0.54 | 0.81 | 0.39 | 4.59 | -0.31 |
| media AROME + ECMWF + ICON-2I + ICON | 0.44 | 0.72 | 0.47 | 1.36 | 0.22 | 0.29 | 0.52 | 0.51 | 0.67 | 0.32 | 4.77 | -0.82 |
| ECMWF IFS | 0.41 | 0.66 | 0.48 | 1.25 | 0.21 | 0.28 | 0.53 | 0.48 | 0.63 | 0.34 | 4.90 | -0.92 |
| ICON (DWD) | 0.38 | 0.62 | 0.50 | 1.23 | 0.21 | 0.30 | 0.59 | 0.46 | 0.63 | 0.36 | 5.15 | -0.72 |
| Open-Meteo automatico (usato fino al 9/10/2026) | 0.38 | 0.62 | 0.50 | 1.24 | 0.21 | 0.30 | 0.59 | 0.46 | 0.63 | 0.36 | 5.15 | -0.72 |
| GFS (USA) | 0.33 | 0.40 | 0.37 | 0.64 | 0.10 | 0.10 | 0.23 | 0.25 | 0.27 | 0.17 | 4.34 | -3.24 |

## Anticipo 7 giorni (9079 giorni-stazione)

| modello | ≥3 mm CSI | presi | falsi allarmi | prev./oss. | ≥20 mm CSI | presi | falsi | pioggia utile 3 gg CSI | presi | falsi | errore mm | scarto mm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| media AROME + ECMWF + AIFS + ICON-2I + GFS | 0.41 | 0.72 | 0.50 | 1.45 | 0.12 | 0.13 | 0.48 | 0.49 | 0.65 | 0.33 | 4.73 | -1.56 |
| media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS | 0.41 | 0.72 | 0.50 | 1.45 | 0.12 | 0.13 | 0.48 | 0.49 | 0.65 | 0.33 | 4.73 | -1.56 |
| media dei modelli disponibili | 0.41 | 0.70 | 0.50 | 1.40 | 0.12 | 0.14 | 0.47 | 0.48 | 0.63 | 0.33 | 4.67 | -1.66 |
| media AROME + ECMWF + AIFS + ICON-2I | 0.41 | 0.76 | 0.53 | 1.61 | 0.19 | 0.25 | 0.55 | 0.50 | 0.73 | 0.39 | 5.04 | -0.67 |
| ECMWF AIFS (IA) | 0.41 | 0.78 | 0.54 | 1.70 | 0.23 | 0.34 | 0.57 | 0.49 | 0.76 | 0.42 | 5.20 | -0.10 |
| ECMWF IFS | 0.36 | 0.61 | 0.54 | 1.32 | 0.13 | 0.18 | 0.68 | 0.42 | 0.59 | 0.41 | 5.28 | -1.25 |
| Open-Meteo automatico (usato fino al 9/10/2026) | 0.34 | 0.51 | 0.50 | 1.02 | 0.15 | 0.19 | 0.56 | 0.36 | 0.46 | 0.38 | 4.86 | -1.96 |
| GFS (USA) | 0.25 | 0.33 | 0.49 | 0.65 | 0.06 | 0.07 | 0.38 | 0.21 | 0.22 | 0.27 | 4.67 | -3.33 |

