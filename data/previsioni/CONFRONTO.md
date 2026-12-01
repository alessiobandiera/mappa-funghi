# Previsioni di pioggia contro pioggia misurata (stazioni SIR)

Periodo 2025-04-15 – 2026-11-30. Stazioni: 15. Modelli: Open-Meteo automatico (usato fino al 9/10/2026), ECMWF AIFS (IA), ECMWF IFS, GFS (USA), ICON-D2 2 km, ICON (DWD), ICON-2I ItaliaMeteo 2 km, AROME France HD 1,5 km.
Giorno D = pioggia dalle 9 del giorno prima alle 9 di D (come l'archivio SIR). Ogni tabella usa gli stessi giorni e stazioni per tutti i modelli con quell'anticipo. CSI: 1 = perfetto, 0 = mai preso.

## Verdetto sulla scelta attuale (media AROME + ECMWF + AIFS + ICON-2I)

Pioggia utile per la buttata (≥13 mm in 3 giorni), CSI della scelta attuale e della migliore alternativa per anticipo:

- anticipo 0: 0.71 (migliore alternativa media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS 0.72)
- anticipo 1: 0.68 (migliore alternativa media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS 0.69)
- anticipo 2: 0.65 (migliore alternativa media dei modelli disponibili 0.66)
- anticipo 3: 0.60 (migliore alternativa media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS 0.62)
- anticipo 4: 0.60 (migliore alternativa ECMWF AIFS (IA) 0.61)
- anticipo 5: 0.59 (migliore alternativa ECMWF AIFS (IA) 0.59)
- anticipo 6: 0.54 (migliore alternativa media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS 0.53)
- anticipo 7: 0.49 (migliore alternativa media AROME + ECMWF + AIFS + ICON-2I + GFS 0.49)

**La scelta attuale resta la migliore** (o entro 0,03 dalla migliore) a tutti gli anticipi.

## Anticipo 0 giorni (8712 giorni-stazione)

| modello | ≥3 mm CSI | presi | falsi allarmi | prev./oss. | ≥20 mm CSI | presi | falsi | pioggia utile 3 gg CSI | presi | falsi | errore mm | scarto mm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| media AROME + ECMWF + ICON-2I + ICON | 0.67 | 0.87 | 0.26 | 1.18 | 0.55 | 0.64 | 0.20 | 0.71 | 0.87 | 0.20 | 2.67 | -0.53 |
| media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS | 0.66 | 0.89 | 0.28 | 1.24 | 0.55 | 0.63 | 0.20 | 0.72 | 0.88 | 0.20 | 2.74 | -0.53 |
| media dei modelli disponibili | 0.66 | 0.86 | 0.26 | 1.16 | 0.50 | 0.55 | 0.18 | 0.70 | 0.83 | 0.18 | 2.76 | -0.91 |
| media AROME + ECMWF + ICON-2I | 0.65 | 0.89 | 0.29 | 1.25 | 0.56 | 0.71 | 0.27 | 0.71 | 0.89 | 0.22 | 2.77 | -0.02 |
| media AROME + ECMWF + AIFS + ICON-2I + GFS | 0.65 | 0.90 | 0.30 | 1.29 | 0.55 | 0.68 | 0.25 | 0.72 | 0.90 | 0.22 | 2.82 | -0.23 |
| media AROME + ECMWF + AIFS + ICON-2I | 0.64 | 0.89 | 0.30 | 1.27 | 0.56 | 0.70 | 0.26 | 0.71 | 0.89 | 0.22 | 2.81 | -0.13 |
| AROME France HD 1,5 km | 0.64 | 0.85 | 0.28 | 1.18 | 0.55 | 0.78 | 0.35 | 0.70 | 0.89 | 0.24 | 3.23 | +0.89 |
| ECMWF AIFS (IA) | 0.59 | 0.89 | 0.36 | 1.38 | 0.44 | 0.56 | 0.33 | 0.66 | 0.85 | 0.26 | 3.31 | -0.45 |
| ECMWF IFS | 0.58 | 0.83 | 0.34 | 1.26 | 0.44 | 0.60 | 0.37 | 0.64 | 0.80 | 0.24 | 3.52 | -0.23 |
| GFS (USA) | 0.57 | 0.82 | 0.35 | 1.26 | 0.41 | 0.51 | 0.32 | 0.62 | 0.77 | 0.25 | 3.43 | -0.64 |
| ICON-2I ItaliaMeteo 2 km | 0.56 | 0.71 | 0.27 | 0.97 | 0.42 | 0.55 | 0.35 | 0.58 | 0.72 | 0.25 | 3.47 | -0.72 |
| Open-Meteo automatico (usato fino al 9/10/2026) | 0.51 | 0.59 | 0.20 | 0.73 | 0.32 | 0.37 | 0.28 | 0.49 | 0.55 | 0.18 | 3.50 | -2.01 |
| ICON-D2 2 km | 0.51 | 0.58 | 0.20 | 0.73 | 0.32 | 0.37 | 0.28 | 0.49 | 0.54 | 0.18 | 3.51 | -2.04 |
| ICON (DWD) | 0.51 | 0.58 | 0.20 | 0.73 | 0.32 | 0.37 | 0.28 | 0.49 | 0.54 | 0.18 | 3.51 | -2.04 |

## Anticipo 1 giorno (8202 giorni-stazione)

| modello | ≥3 mm CSI | presi | falsi allarmi | prev./oss. | ≥20 mm CSI | presi | falsi | pioggia utile 3 gg CSI | presi | falsi | errore mm | scarto mm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| media dei modelli disponibili | 0.65 | 0.83 | 0.25 | 1.11 | 0.45 | 0.49 | 0.18 | 0.67 | 0.76 | 0.15 | 3.05 | -1.39 |
| media AROME + ECMWF + ICON-2I + ICON | 0.65 | 0.83 | 0.25 | 1.11 | 0.51 | 0.60 | 0.23 | 0.67 | 0.79 | 0.19 | 2.93 | -0.97 |
| media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS | 0.64 | 0.85 | 0.28 | 1.18 | 0.50 | 0.58 | 0.21 | 0.69 | 0.82 | 0.19 | 3.01 | -0.96 |
| media AROME + ECMWF + AIFS + ICON-2I | 0.64 | 0.87 | 0.29 | 1.22 | 0.52 | 0.66 | 0.28 | 0.68 | 0.85 | 0.23 | 3.04 | -0.42 |
| media AROME + ECMWF + AIFS + ICON-2I + GFS | 0.64 | 0.87 | 0.29 | 1.23 | 0.52 | 0.63 | 0.26 | 0.69 | 0.84 | 0.21 | 3.05 | -0.62 |
| media AROME + ECMWF + ICON-2I | 0.64 | 0.84 | 0.27 | 1.16 | 0.53 | 0.67 | 0.28 | 0.67 | 0.83 | 0.22 | 3.00 | -0.40 |
| AROME France HD 1,5 km | 0.62 | 0.79 | 0.26 | 1.08 | 0.50 | 0.67 | 0.33 | 0.66 | 0.80 | 0.21 | 3.35 | +0.16 |
| ECMWF IFS | 0.59 | 0.82 | 0.32 | 1.21 | 0.42 | 0.54 | 0.35 | 0.62 | 0.76 | 0.24 | 3.66 | -0.69 |
| ECMWF AIFS (IA) | 0.58 | 0.89 | 0.37 | 1.43 | 0.46 | 0.58 | 0.32 | 0.65 | 0.85 | 0.26 | 3.57 | -0.51 |
| ICON-2I ItaliaMeteo 2 km | 0.56 | 0.69 | 0.25 | 0.93 | 0.40 | 0.54 | 0.39 | 0.58 | 0.71 | 0.25 | 3.79 | -0.66 |
| GFS (USA) | 0.56 | 0.78 | 0.34 | 1.17 | 0.33 | 0.39 | 0.33 | 0.61 | 0.72 | 0.20 | 3.68 | -1.40 |
| Open-Meteo automatico (usato fino al 9/10/2026) | 0.43 | 0.49 | 0.23 | 0.63 | 0.26 | 0.29 | 0.28 | 0.41 | 0.45 | 0.17 | 3.85 | -2.67 |
| ICON-D2 2 km | 0.43 | 0.48 | 0.21 | 0.61 | 0.28 | 0.31 | 0.27 | 0.42 | 0.46 | 0.16 | 3.82 | -2.68 |
| ICON (DWD) | 0.43 | 0.48 | 0.21 | 0.61 | 0.28 | 0.31 | 0.27 | 0.42 | 0.46 | 0.16 | 3.82 | -2.68 |

## Anticipo 2 giorni (8262 giorni-stazione)

| modello | ≥3 mm CSI | presi | falsi allarmi | prev./oss. | ≥20 mm CSI | presi | falsi | pioggia utile 3 gg CSI | presi | falsi | errore mm | scarto mm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| media dei modelli disponibili | 0.63 | 0.85 | 0.29 | 1.20 | 0.42 | 0.52 | 0.30 | 0.66 | 0.81 | 0.21 | 3.35 | -0.90 |
| media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS | 0.62 | 0.85 | 0.30 | 1.22 | 0.44 | 0.53 | 0.29 | 0.66 | 0.81 | 0.22 | 3.40 | -0.87 |
| media AROME + ECMWF + ICON-2I + ICON | 0.62 | 0.82 | 0.28 | 1.14 | 0.43 | 0.55 | 0.33 | 0.64 | 0.80 | 0.23 | 3.41 | -0.77 |
| media AROME + ECMWF + AIFS + ICON-2I + GFS | 0.61 | 0.85 | 0.32 | 1.24 | 0.42 | 0.52 | 0.31 | 0.65 | 0.81 | 0.23 | 3.51 | -0.83 |
| media AROME + ECMWF + AIFS + ICON-2I | 0.61 | 0.85 | 0.32 | 1.26 | 0.43 | 0.55 | 0.33 | 0.65 | 0.83 | 0.25 | 3.55 | -0.57 |
| media AROME + ECMWF + ICON-2I | 0.59 | 0.79 | 0.31 | 1.14 | 0.42 | 0.54 | 0.36 | 0.63 | 0.79 | 0.25 | 3.65 | -0.63 |
| ICON (DWD) | 0.59 | 0.74 | 0.26 | 1.00 | 0.39 | 0.49 | 0.35 | 0.61 | 0.71 | 0.20 | 3.54 | -1.04 |
| Open-Meteo automatico (usato fino al 9/10/2026) | 0.59 | 0.74 | 0.26 | 0.99 | 0.39 | 0.49 | 0.35 | 0.61 | 0.71 | 0.19 | 3.54 | -1.06 |
| ECMWF AIFS (IA) | 0.57 | 0.90 | 0.39 | 1.46 | 0.40 | 0.52 | 0.36 | 0.64 | 0.85 | 0.29 | 3.78 | -0.44 |
| ECMWF IFS | 0.57 | 0.78 | 0.31 | 1.13 | 0.39 | 0.51 | 0.39 | 0.62 | 0.77 | 0.24 | 3.84 | -0.64 |
| GFS (USA) | 0.53 | 0.72 | 0.33 | 1.08 | 0.30 | 0.36 | 0.35 | 0.57 | 0.69 | 0.23 | 3.90 | -1.61 |
| ICON-2I ItaliaMeteo 2 km | 0.52 | 0.67 | 0.29 | 0.94 | 0.36 | 0.49 | 0.44 | 0.56 | 0.70 | 0.27 | 4.19 | -0.61 |

## Anticipo 3 giorni (8757 giorni-stazione)

| modello | ≥3 mm CSI | presi | falsi allarmi | prev./oss. | ≥20 mm CSI | presi | falsi | pioggia utile 3 gg CSI | presi | falsi | errore mm | scarto mm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| media dei modelli disponibili | 0.59 | 0.83 | 0.33 | 1.23 | 0.36 | 0.46 | 0.37 | 0.62 | 0.77 | 0.24 | 3.48 | -0.75 |
| media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS | 0.58 | 0.84 | 0.34 | 1.28 | 0.35 | 0.45 | 0.38 | 0.62 | 0.78 | 0.25 | 3.53 | -0.75 |
| media AROME + ECMWF + AIFS + ICON-2I + GFS | 0.57 | 0.85 | 0.36 | 1.32 | 0.34 | 0.43 | 0.40 | 0.60 | 0.77 | 0.27 | 3.70 | -0.76 |
| media AROME + ECMWF + ICON-2I + ICON | 0.57 | 0.78 | 0.32 | 1.14 | 0.38 | 0.52 | 0.40 | 0.60 | 0.76 | 0.26 | 3.54 | -0.64 |
| media AROME + ECMWF + AIFS + ICON-2I | 0.57 | 0.86 | 0.37 | 1.37 | 0.36 | 0.47 | 0.41 | 0.60 | 0.81 | 0.30 | 3.76 | -0.45 |
| Open-Meteo automatico (usato fino al 9/10/2026) | 0.55 | 0.72 | 0.30 | 1.02 | 0.38 | 0.51 | 0.39 | 0.59 | 0.71 | 0.23 | 3.68 | -0.74 |
| ICON (DWD) | 0.55 | 0.72 | 0.30 | 1.02 | 0.38 | 0.51 | 0.39 | 0.59 | 0.72 | 0.23 | 3.68 | -0.73 |
| ECMWF AIFS (IA) | 0.55 | 0.89 | 0.42 | 1.53 | 0.35 | 0.47 | 0.42 | 0.61 | 0.84 | 0.31 | 3.89 | -0.35 |
| ECMWF IFS | 0.54 | 0.78 | 0.36 | 1.22 | 0.32 | 0.45 | 0.47 | 0.58 | 0.75 | 0.27 | 3.89 | -0.56 |
| GFS (USA) | 0.49 | 0.70 | 0.37 | 1.11 | 0.24 | 0.30 | 0.46 | 0.51 | 0.62 | 0.25 | 4.07 | -1.37 |

## Anticipo 4 giorni (8547 giorni-stazione)

| modello | ≥3 mm CSI | presi | falsi allarmi | prev./oss. | ≥20 mm CSI | presi | falsi | pioggia utile 3 gg CSI | presi | falsi | errore mm | scarto mm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS | 0.55 | 0.83 | 0.38 | 1.34 | 0.31 | 0.38 | 0.37 | 0.60 | 0.78 | 0.28 | 3.85 | -0.87 |
| media dei modelli disponibili | 0.55 | 0.82 | 0.37 | 1.30 | 0.32 | 0.39 | 0.38 | 0.60 | 0.77 | 0.27 | 3.83 | -0.94 |
| media AROME + ECMWF + AIFS + ICON-2I + GFS | 0.55 | 0.85 | 0.39 | 1.39 | 0.32 | 0.39 | 0.36 | 0.60 | 0.79 | 0.30 | 3.96 | -0.77 |
| media AROME + ECMWF + AIFS + ICON-2I | 0.55 | 0.86 | 0.40 | 1.43 | 0.36 | 0.48 | 0.40 | 0.60 | 0.80 | 0.30 | 3.99 | -0.48 |
| media AROME + ECMWF + ICON-2I + ICON | 0.53 | 0.76 | 0.36 | 1.20 | 0.35 | 0.46 | 0.41 | 0.58 | 0.74 | 0.28 | 3.89 | -0.87 |
| ECMWF AIFS (IA) | 0.53 | 0.88 | 0.43 | 1.55 | 0.33 | 0.43 | 0.43 | 0.61 | 0.84 | 0.31 | 4.08 | -0.40 |
| ECMWF IFS | 0.52 | 0.76 | 0.37 | 1.22 | 0.36 | 0.49 | 0.43 | 0.55 | 0.72 | 0.31 | 4.17 | -0.56 |
| Open-Meteo automatico (usato fino al 9/10/2026) | 0.49 | 0.68 | 0.36 | 1.05 | 0.30 | 0.40 | 0.45 | 0.55 | 0.69 | 0.27 | 4.02 | -1.21 |
| ICON (DWD) | 0.49 | 0.68 | 0.36 | 1.05 | 0.31 | 0.41 | 0.45 | 0.55 | 0.69 | 0.27 | 4.03 | -1.19 |
| GFS (USA) | 0.45 | 0.67 | 0.42 | 1.14 | 0.20 | 0.26 | 0.52 | 0.49 | 0.63 | 0.31 | 4.41 | -1.35 |

## Anticipo 5 giorni (8667 giorni-stazione)

| modello | ≥3 mm CSI | presi | falsi allarmi | prev./oss. | ≥20 mm CSI | presi | falsi | pioggia utile 3 gg CSI | presi | falsi | errore mm | scarto mm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| media AROME + ECMWF + AIFS + ICON-2I + GFS | 0.52 | 0.79 | 0.40 | 1.33 | 0.26 | 0.32 | 0.41 | 0.57 | 0.73 | 0.27 | 4.05 | -1.18 |
| media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS | 0.51 | 0.81 | 0.42 | 1.38 | 0.26 | 0.32 | 0.43 | 0.57 | 0.74 | 0.29 | 4.12 | -1.07 |
| media AROME + ECMWF + AIFS + ICON-2I | 0.50 | 0.83 | 0.44 | 1.48 | 0.32 | 0.43 | 0.45 | 0.59 | 0.81 | 0.31 | 4.21 | -0.41 |
| ECMWF AIFS (IA) | 0.50 | 0.87 | 0.46 | 1.61 | 0.29 | 0.42 | 0.50 | 0.59 | 0.84 | 0.33 | 4.32 | -0.13 |
| media dei modelli disponibili | 0.50 | 0.79 | 0.42 | 1.37 | 0.25 | 0.31 | 0.45 | 0.55 | 0.72 | 0.30 | 4.22 | -1.00 |
| ECMWF IFS | 0.47 | 0.71 | 0.42 | 1.23 | 0.31 | 0.42 | 0.47 | 0.54 | 0.72 | 0.31 | 4.44 | -0.69 |
| media AROME + ECMWF + ICON-2I + ICON | 0.46 | 0.73 | 0.44 | 1.32 | 0.28 | 0.38 | 0.47 | 0.55 | 0.73 | 0.31 | 4.43 | -0.71 |
| Open-Meteo automatico (usato fino al 9/10/2026) | 0.42 | 0.65 | 0.46 | 1.20 | 0.21 | 0.29 | 0.56 | 0.47 | 0.64 | 0.37 | 4.92 | -0.73 |
| ICON (DWD) | 0.42 | 0.65 | 0.46 | 1.20 | 0.22 | 0.30 | 0.56 | 0.47 | 0.64 | 0.37 | 4.92 | -0.72 |
| GFS (USA) | 0.37 | 0.49 | 0.39 | 0.80 | 0.11 | 0.13 | 0.48 | 0.35 | 0.39 | 0.22 | 4.34 | -2.72 |

## Anticipo 6 giorni (8712 giorni-stazione)

| modello | ≥3 mm CSI | presi | falsi allarmi | prev./oss. | ≥20 mm CSI | presi | falsi | pioggia utile 3 gg CSI | presi | falsi | errore mm | scarto mm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| media AROME + ECMWF + AIFS + ICON-2I + GFS | 0.48 | 0.78 | 0.44 | 1.39 | 0.19 | 0.21 | 0.35 | 0.52 | 0.68 | 0.30 | 4.31 | -1.52 |
| media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS | 0.47 | 0.78 | 0.46 | 1.43 | 0.19 | 0.22 | 0.43 | 0.53 | 0.69 | 0.29 | 4.39 | -1.33 |
| media dei modelli disponibili | 0.46 | 0.76 | 0.46 | 1.40 | 0.20 | 0.24 | 0.45 | 0.53 | 0.68 | 0.30 | 4.48 | -1.21 |
| media AROME + ECMWF + AIFS + ICON-2I | 0.45 | 0.80 | 0.50 | 1.60 | 0.21 | 0.27 | 0.50 | 0.54 | 0.78 | 0.36 | 4.60 | -0.61 |
| ECMWF AIFS (IA) | 0.44 | 0.83 | 0.52 | 1.71 | 0.24 | 0.33 | 0.53 | 0.53 | 0.81 | 0.39 | 4.63 | -0.25 |
| media AROME + ECMWF + ICON-2I + ICON | 0.43 | 0.71 | 0.48 | 1.36 | 0.21 | 0.27 | 0.54 | 0.50 | 0.67 | 0.33 | 4.79 | -0.86 |
| ECMWF IFS | 0.40 | 0.64 | 0.48 | 1.25 | 0.20 | 0.26 | 0.55 | 0.47 | 0.62 | 0.35 | 4.92 | -0.97 |
| Open-Meteo automatico (usato fino al 9/10/2026) | 0.38 | 0.61 | 0.50 | 1.23 | 0.20 | 0.29 | 0.61 | 0.45 | 0.62 | 0.37 | 5.16 | -0.75 |
| ICON (DWD) | 0.38 | 0.61 | 0.50 | 1.22 | 0.20 | 0.29 | 0.61 | 0.46 | 0.62 | 0.37 | 5.16 | -0.75 |
| GFS (USA) | 0.32 | 0.39 | 0.38 | 0.63 | 0.07 | 0.07 | 0.19 | 0.24 | 0.25 | 0.18 | 4.37 | -3.34 |

## Anticipo 7 giorni (8667 giorni-stazione)

| modello | ≥3 mm CSI | presi | falsi allarmi | prev./oss. | ≥20 mm CSI | presi | falsi | pioggia utile 3 gg CSI | presi | falsi | errore mm | scarto mm |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| media dei modelli disponibili | 0.41 | 0.69 | 0.50 | 1.39 | 0.12 | 0.13 | 0.49 | 0.47 | 0.62 | 0.33 | 4.69 | -1.64 |
| media AROME + ECMWF + AIFS + ICON-2I + GFS | 0.41 | 0.71 | 0.51 | 1.44 | 0.11 | 0.12 | 0.51 | 0.49 | 0.65 | 0.34 | 4.74 | -1.53 |
| media di AROME, ECMWF, AIFS, ICON-2I, ICON, GFS | 0.41 | 0.71 | 0.51 | 1.44 | 0.11 | 0.12 | 0.51 | 0.49 | 0.65 | 0.34 | 4.74 | -1.53 |
| media AROME + ECMWF + AIFS + ICON-2I | 0.41 | 0.76 | 0.53 | 1.61 | 0.18 | 0.24 | 0.56 | 0.49 | 0.72 | 0.40 | 5.06 | -0.63 |
| ECMWF AIFS (IA) | 0.40 | 0.78 | 0.55 | 1.72 | 0.23 | 0.33 | 0.57 | 0.49 | 0.75 | 0.42 | 5.24 | -0.03 |
| ECMWF IFS | 0.35 | 0.60 | 0.54 | 1.30 | 0.13 | 0.18 | 0.69 | 0.41 | 0.57 | 0.41 | 5.29 | -1.24 |
| Open-Meteo automatico (usato fino al 9/10/2026) | 0.33 | 0.49 | 0.50 | 0.99 | 0.15 | 0.19 | 0.58 | 0.34 | 0.44 | 0.39 | 4.87 | -1.97 |
| GFS (USA) | 0.24 | 0.32 | 0.50 | 0.64 | 0.05 | 0.06 | 0.42 | 0.20 | 0.21 | 0.28 | 4.68 | -3.31 |

