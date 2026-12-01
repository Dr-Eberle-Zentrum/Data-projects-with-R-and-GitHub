---
title: "Analyse eines Zwei-Reaktor-Systems"
output:
  md_document:
    variant: gfm
    preserve_yaml: false
---

# Analyse eines Zwei-Reaktor-Systems

Ich werte die
[Reaktordaten](https://uni-bonn.sciebo.de/s/AycWdxgCYws5mZY) nach der
[Aufgabenstellung](https://github.com/Dr-Eberle-Zentrum/Data-projects-with-R-and-GitHub/blob/main/Projects/t1ge5/project_description.Rmd)
aus. Die entpackten Rohdaten müssen im Ordner `daten` neben dieser Datei
liegen.

## 1. Datenimport

### 1.1 Abgasdaten

Das GC-Gerät speichert jeden Export als `MMTThhmm.csv` (Monat, Tag und
Uhrzeit der ersten Messung, ohne Jahr). Nach dem Einlesen wird jede neue
Datei in `JJJJ-MM-TT_hh-mm.csv` umbenannt. Eine umbenannte Datei gilt
damit als eingelesen. Somit wird beim nächsten Knit nur neue Exporte
gelesen und an den Master `cache/gc_master.csv` angehängt. Weil der neue
Name das Jahr enthält, stimmt die Reihenfolge auch über einen
Jahreswechsel. Kommt eine ältere Datei nach, wird der Master neu
sortiert. `combined_data3.csv` lasse ich weg, da sonst die Messungen
doppelt drin wären.

### 1.2 HPLC-Acetatdaten

Einträge mit `-----` zählen vorerst als fehlende Werte.

| Dateiname    | Acetat |
|:-------------|:-------|
| Y_t11_02.lcd | 293    |
| Y_t11_97.lcd | 0,76   |

Für `Y_t11` gibt es zwei sehr unterschiedliche Werte, weshalb ich keinen
davon nehme.

### 1.3 Probenahmeprotokoll

Das Blatt heißt `ODtime_run3` (nicht `Run3_timeOD` wie in der Aufgabe).

In der Tabelle unten stehen die 9 von 29 Proben, bei denen mindestens
ein Wert fehlt, meistens das Acetat in R1 (`Y_AcO`). Ohne diesen Wert
kann ich keine Raten berechnen, deshalb lasse ich diese Proben ab
Abschnitt 2 weg. Im Diagramm in 1.5 sind sie trotzdem enthalten. Ein
Strich heißt: Wert fehlt.

| SampleID | time_reactor | OD_R1Y | OD_R3B | Tk_AcO | Y_AcO |
|:---------|:-------------|:-------|:-------|:-------|:------|
| t0       | 23,4         | 0,01   | 0,04   | 96     | —     |
| t1       | 43,2         | 0,01   | 0,083  | 2,46   | —     |
| t2       | 70,6         | 0,01   | 0,095  | 5,07   | —     |
| t3       | 98,4         | 0,21   | 1,85   | 321    | —     |
| t7.1     | 193          | 22,7   | 2,96   | 119    | —     |
| t11      | 283          | 7,65   | 6,15   | 360    | —     |
| t19      | 476          | 19,8   | 4,35   | 451    | —     |
| t19.1    | 481          | 16,7   | 4,1    | 451    | —     |
| t20      | 501          | 16,2   | 3,6    | —      | —     |

### 1.4 Reaktor-Prozessdaten

### 1.5 Erster Überblick: Acetat und Wachstum

Das Diagramm aus Aufgabe 4.1 braucht nur HPLC und Protokoll, deshalb
steht es schon hier. Die OD ist logarithmiert und mit max(Acetat) /
max(log10-OD) skaliert, oben steht die Zeit in Tagen.

![](loesung_files/figure-gfm/kombinationsdiagramm-1.png)<!-- -->

## 2. Datenaufbereitung

### 2.1 Daten zusammenführen

Die automatischen Messungen passen zeitlich nicht genau zu den Proben.
Deshalb fasse ich alle Messungen zwischen zwei vollständigen Proben zu
einem Intervall zusammen und gewichte jeden Wert mit der Zeit, bis der
nächste kommt. GC-Zeilen mit N₂ = 0 (z. B. am 20.08. nach einer Lücke im
GC) lasse ich weg.

### 2.2 Verdünnungsraten berechnen

Wenn die Waage in einem Intervall geleert wurde (\> 1kg weniger), fehlt
dort `D_Y`.

## 3. Datenanalyse

### 3.1 Gasaufnahme von Reaktor 3

Den Abstrom berechne ich über N₂ als Tracer. **Noch mit Tim zu klären:**
Den N₂-Zustrom nehme ich aus dem Kanal `GASFLSP` (etwa 100 mL/min), das
Molvolumen ist 22,414 L/mol.

### 3.2 Acetatproduktion in R3

`prod_rate_tk_mol` ist in **mmol C/h**.

### 3.3 Carbon-Recovery

Werte über 1 sind physikalisch unmöglich.

### 3.4 Biomasse und Acetataufnahme in R1

Für die Biomasse nehme ich `D_Y`, für Aufnahme und Zufuhr wie in der
Aufgabe `D_Tk`.

### 3.5 Ergebnistabellen

Gerundet auf 3 signifikante Stellen (ungerundet in
`ergebnisse/ergebnistabelle.csv`). Ein Strich heißt: nicht berechenbar.

**Proben:** Zeit in h, Acetat in mM, OD ohne Einheit.

| SampleID | time_reactor | dt_h | Tk_AcO | Y_AcO | OD_R3B | OD_R1Y | OD_R3B_log10 | OD_R1Y_log10 |
|:---------|:-------------|:-----|:-------|:------|:-------|:-------|:-------------|:-------------|
| t4       | 115          | —    | 248    | 212   | 2,39   | 0,42   | 0,378        | -0,377       |
| t5       | 140          | 25,1 | 303    | 272   | 1,96   | 0,77   | 0,292        | -0,114       |
| t6       | 164          | 23,1 | 310    | 255   | 2,11   | 4,11   | 0,324        | 0,614        |
| t6.1     | 172          | 8,07 | 284    | 200   | 2,14   | 7,26   | 0,33         | 0,861        |
| t7       | 187          | 15,8 | 158    | 13,6  | 3,8    | 18,6   | 0,58         | 1,27         |
| t8       | 211          | 23,8 | 186    | 76,1  | 5,2    | 15,4   | 0,716        | 1,19         |
| t8.1     | 218          | 6,72 | 214    | 94,3  | 6,5    | 12,6   | 0,813        | 1,1          |
| t9       | 237          | 19,2 | 244    | 103   | 6,2    | 10,7   | 0,792        | 1,03         |
| t10      | 266          | 28,7 | 266    | 163   | 5,65   | 13,3   | 0,752        | 1,12         |
| t12      | 307          | 41,6 | 336    | 211   | 4,3    | 7,15   | 0,633        | 0,854        |
| t12.1    | 312          | 5,05 | 283    | 178   | 4,3    | 8,2    | 0,633        | 0,914        |
| t13      | 331          | 18,8 | 284    | 84,1  | 5,65   | 16     | 0,752        | 1,21         |
| t14      | 356          | 24,5 | 268    | 43,5  | 5,65   | 17,4   | 0,752        | 1,24         |
| t14.1    | 361          | 4,97 | 266    | 39,1  | 4,9    | 17     | 0,69         | 1,23         |
| t15      | 379          | 18,7 | 266    | 37,2  | 4,94   | 20     | 0,694        | 1,3          |
| t15.1    | 386          | 6,56 | 283    | 14    | 4,6    | 18,4   | 0,663        | 1,27         |
| t16      | 404          | 18   | 296    | 27,9  | 4,6    | 17,6   | 0,663        | 1,24         |
| t17      | 426          | 22,3 | 356    | 27,9  | 4,45   | 14,5   | 0,648        | 1,16         |
| t18      | 451          | 24,7 | 447    | 5,26  | 5,4    | 20     | 0,732        | 1,3          |
| t18.1    | 458          | 6,93 | 453    | 2,64  | 4,4    | 18,5   | 0,643        | 1,27         |

**Verdünnungsraten** in h⁻¹:

| SampleID | D_Y    | D_B1   | D_OH    | D_Medium | D_Na2S   | D_AF     | D_Tk   |
|:---------|:-------|:-------|:--------|:---------|:---------|:---------|:-------|
| t4       | —      | —      | —       | —        | —        | —        | —      |
| t5       | 0,0186 | 0,152  | 0,00242 | 0,0261   | 0,000488 | 0        | 0,182  |
| t6       | 0,0364 | 0,152  | 0,00243 | 0,0294   | 0,00075  | 0        | 0,185  |
| t6.1     | 0,0463 | 0,152  | 0,0023  | 0,0334   | 0,000992 | 0        | 0,189  |
| t7       | 0,0622 | 0,152  | 0,0025  | 0,05     | 0,00102  | 0        | 0,206  |
| t8       | 0,0785 | 0,152  | 0,00578 | 0,0613   | 0,000944 | 0        | 0,22   |
| t8.1     | 0,0833 | 0,152  | 0,00653 | 0,0664   | 0,000813 | 0        | 0,226  |
| t9       | —      | 0,152  | 0,0078  | 0,0667   | 0,000955 | 0        | 0,228  |
| t10      | 0,0829 | 0,152  | 0,00362 | 0,0663   | 0,000894 | 0,000887 | 0,224  |
| t12      | 0,0594 | 0,0911 | 0,00241 | 0,05     | 0,00102  | 0,000383 | 0,145  |
| t12.1    | 0,0555 | 0,135  | 0,0012  | 0,05     | 0,00115  | 0        | 0,187  |
| t13      | —      | 0,109  | 0,00275 | 0,0496   | 0,0011   | 0        | 0,162  |
| t14      | 0,0744 | 0,109  | 0,00347 | 0,05     | 0,00108  | 0        | 0,163  |
| t14.1    | 0,0751 | 0,109  | 0,00377 | 0,05     | 0,00111  | 0        | 0,164  |
| t15      | 0,0725 | 0,109  | 0,00366 | 0,0499   | 0,00112  | 0        | 0,163  |
| t15.1    | 0,0641 | 0,0824 | 0,00319 | 0,0493   | 0,00101  | 0        | 0,136  |
| t16      | 0,0727 | 0,0824 | 0,00347 | 0,05     | 0,0011   | 0        | 0,137  |
| t17      | —      | 0,0561 | 0,00359 | 0,0463   | 0,00113  | 0,000296 | 0,107  |
| t18      | 0,0699 | 0,0298 | 0,00331 | 0,05     | 0,000934 | 0        | 0,0841 |
| t18.1    | 0,0674 | 0,0298 | 0,00316 | 0,049    | 0,000741 | 0        | 0,0827 |

**Gase:** Anteile im Abgas in Vol.-%, Flüsse in mL/min.

| SampleID | n_GC | H2_Prozent | CO2_Prozent | N2_Prozent | N2_zustrom | H2_flow_in | CO2_flow_in | H2_flow_out | CO2_flow_out | H2_uptake | CO2_uptake |
|:---|---:|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| t4 | — | — | — | — | — | — | — | — | — | — | — |
| t5 | 767 | 24 | 0,515 | 75,4 | 100 | 80 | 20 | 31,8 | 0,684 | 48,2 | 19,3 |
| t6 | 703 | 24 | 0,424 | 75,5 | 100 | 80 | 20 | 31,8 | 0,563 | 48,2 | 19,4 |
| t6.1 | 254 | 22,2 | 0,332 | 77,2 | 99,9 | 80 | 20 | 29,1 | 0,434 | 50,9 | 19,6 |
| t7 | 491 | 23 | 0,206 | 76,7 | 100 | 80 | 20 | 30 | 0,269 | 50 | 19,7 |
| t8 | 732 | 36,8 | 0,295 | 62,8 | 100 | 171 | 42,6 | 61,9 | 0,502 | 109 | 42,1 |
| t8.1 | 203 | 41,3 | 0,158 | 58,3 | 100 | 200 | 50 | 72,6 | 0,277 | 127 | 49,7 |
| t9 | 584 | 42,5 | 0,147 | 57,2 | 100 | 200 | 50 | 74,4 | 0,257 | 126 | 49,7 |
| t10 | 873 | 42,5 | 0,279 | 57,1 | 100 | 200 | 50 | 74,9 | 0,491 | 125 | 49,5 |
| t12 | 1448 | 32,9 | 0,233 | 66,8 | 100 | 130 | 32,5 | 52,8 | 0,371 | 77,2 | 32,1 |
| t12.1 | 202 | 22,7 | 0,151 | 77,1 | 100 | 80 | 20 | 29,4 | 0,196 | 50,6 | 19,8 |
| t13 | 771 | 36,6 | 0,327 | 62,9 | 100 | 160 | 40 | 58,5 | 0,524 | 101 | 39,5 |
| t14 | 911 | 41,1 | 0,227 | 58,6 | 100 | 160 | 40 | 70,6 | 0,488 | 89,4 | 39,5 |
| t14.1 | 199 | 42,3 | 0,141 | 57,4 | 100 | 200 | 50 | 73,9 | 0,246 | 126 | 49,8 |
| t15 | 587 | 42,5 | 0,159 | 57,2 | 100 | 200 | 50 | 74,4 | 0,279 | 126 | 49,7 |
| t15.1 | 199 | 42,9 | 0,159 | 56,8 | 100 | 200 | 50 | 75,6 | 0,28 | 124 | 49,7 |
| t16 | 530 | 43 | 0,212 | 56,7 | 100 | 200 | 50 | 75,9 | 0,374 | 124 | 49,6 |
| t17 | 658 | 42,8 | 0,247 | 56,8 | 100 | 200 | 50 | 75,5 | 0,437 | 124 | 49,6 |
| t18 | 734 | 43,3 | 0,426 | 56,2 | 100 | 200 | 50 | 77,1 | 0,759 | 123 | 49,2 |
| t18.1 | 208 | 43,7 | 0,78 | 55,4 | 100 | 200 | 50 | 78,9 | 1,41 | 121 | 48,6 |

**Gasbilanz:** Stoffmengen in mol/h, mögliches Acetat in mmol/h, CR ohne
Einheit.

| SampleID | H2_flow_in_mol_h | CO2_flow_in_mol_h | H2_flow_out_mol_h | CO2_flow_out_mol_h | H2_uptake_mol_h | CO2_uptake_mol_h | Acetat_max_Zufuhr_mmol_h | Acetat_max_Aufnahme_mmol_h | CR |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| t4 | — | — | — | — | — | — | — | — | — |
| t5 | 0,214 | 0,0535 | 0,0852 | 0,00183 | 0,129 | 0,0517 | 26,8 | 25,9 | 0,366 |
| t6 | 0,214 | 0,0535 | 0,0852 | 0,00151 | 0,129 | 0,052 | 26,8 | 26 | 0,534 |
| t6.1 | 0,214 | 0,0535 | 0,0778 | 0,00116 | 0,136 | 0,0524 | 26,8 | 26,2 | 0,963 |
| t7 | 0,214 | 0,0535 | 0,0802 | 0,000721 | 0,134 | 0,0528 | 26,8 | 26,4 | 1,55 |
| t8 | 0,456 | 0,114 | 0,166 | 0,00134 | 0,291 | 0,113 | 57,1 | 56,4 | 0,712 |
| t8.1 | 0,535 | 0,134 | 0,194 | 0,000741 | 0,341 | 0,133 | 66,9 | 66,6 | 0,622 |
| t9 | 0,535 | 0,134 | 0,199 | 0,000689 | 0,336 | 0,133 | 66,9 | 66,6 | 0,695 |
| t10 | 0,535 | 0,134 | 0,201 | 0,00132 | 0,335 | 0,133 | 66,9 | 66,3 | 0,594 |
| t12 | 0,348 | 0,087 | 0,141 | 0,000993 | 0,207 | 0,086 | 43,5 | 43 | 0,601 |
| t12.1 | 0,214 | 0,0535 | 0,0787 | 0,000526 | 0,135 | 0,053 | 26,8 | 26,5 | 0,993 |
| t13 | 0,428 | 0,107 | 0,157 | 0,0014 | 0,272 | 0,106 | 53,5 | 52,8 | 0,848 |
| t14 | 0,428 | 0,107 | 0,189 | 0,00131 | 0,239 | 0,106 | 53,5 | 52,9 | 1,01 |
| t14.1 | 0,535 | 0,134 | 0,198 | 0,000659 | 0,338 | 0,133 | 66,9 | 66,6 | 0,846 |
| t15 | 0,535 | 0,134 | 0,199 | 0,000746 | 0,336 | 0,133 | 66,9 | 66,5 | 0,842 |
| t15.1 | 0,535 | 0,134 | 0,202 | 0,000749 | 0,333 | 0,133 | 66,9 | 66,5 | 0,901 |
| t16 | 0,535 | 0,134 | 0,203 | 0,001 | 0,332 | 0,133 | 66,9 | 66,4 | 0,83 |
| t17 | 0,535 | 0,134 | 0,202 | 0,00117 | 0,333 | 0,133 | 66,9 | 66,3 | 0,786 |
| t18 | 0,535 | 0,134 | 0,206 | 0,00203 | 0,329 | 0,132 | 66,9 | 65,9 | 0,843 |
| t18.1 | 0,535 | 0,134 | 0,211 | 0,00377 | 0,324 | 0,13 | 66,9 | 65 | 0,882 |

**Produktion:** Acetat in mmol L⁻¹ h⁻¹ bzw. g L⁻¹ h⁻¹,
`prod_rate_tk_mol` in mmol C/h. Biomasse in OD/h bzw. g BTM L⁻¹ h⁻¹,
Aufnahme und Zufuhr in mmol L⁻¹ h⁻¹, spezifischer Bedarf in mmol/g BTM.

| SampleID | prod_rate_tk_mmol | prod_rate_tk_g | prod_rate_tk_mol | p_rate_y_OD | p_rate_y_gDW | conrate_y | feedrate_y | specific_prod |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| t4 | — | — | — | — | — | — | — | — |
| t5 | 5,93 | 0,356 | 17,8 | 0,025 | 0,0129 | 5,71 | 55 | 444 |
| t6 | 9,02 | 0,541 | 27,1 | 0,233 | 0,12 | 10,2 | 57,3 | 84,7 |
| t6.1 | 16,8 | 1,01 | 50,4 | 0,653 | 0,337 | 15,9 | 53,7 | 47,3 |
| t7 | 27,4 | 1,64 | 82,2 | 1,52 | 0,784 | 29,8 | 32,6 | 38 |
| t8 | 26,6 | 1,6 | 79,9 | 1,2 | 0,618 | 24,3 | 41,1 | 39,3 |
| t8.1 | 27,5 | 1,65 | 82,5 | 0,75 | 0,386 | 27,1 | 48,5 | 70,3 |
| t9 | 30,8 | 1,85 | 92,3 | — | — | 32 | 55,5 | — |
| t10 | 26,1 | 1,56 | 78,2 | 1,09 | 0,559 | 23,2 | 59,7 | 41,5 |
| t12 | 17,1 | 1,03 | 51,3 | 0,46 | 0,237 | 18,1 | 48,7 | 76,7 |
| t12.1 | 17,5 | 1,05 | 52,6 | 0,634 | 0,326 | 19,7 | 53 | 60,2 |
| t13 | 29,8 | 1,79 | 89,4 | — | — | 32,4 | 46,1 | — |
| t14 | 35,6 | 2,14 | 107 | 1,3 | 0,669 | 36,6 | 43,7 | 54,7 |
| t14.1 | 37,5 | 2,25 | 113 | 1,2 | 0,617 | 37,2 | 43,6 | 60,2 |
| t15 | 37,3 | 2,24 | 112 | 1,5 | 0,774 | 37,4 | 43,4 | 48,3 |
| t15.1 | 40 | 2,4 | 120 | 0,995 | 0,513 | 36,6 | 38,4 | 71,3 |
| t16 | 36,7 | 2,2 | 110 | 1,26 | 0,649 | 36,7 | 40,5 | 56,6 |
| t17 | 34,7 | 2,08 | 104 | — | — | 35,2 | 38,2 | — |
| t18 | 37 | 2,22 | 111 | 1,43 | 0,738 | 37,1 | 37,6 | 50,3 |
| t18.1 | 38,1 | 2,28 | 114 | 1,08 | 0,554 | 37,2 | 37,4 | 67,2 |

## 4. Datenvisualisierung

Das Diagramm zu Aufgabe 4.1 steht in Abschnitt 1.5.

## 5. Antworten auf Tims Fragen

**Wie viel H₂ und CO₂ nimmt R3 auf? (3.1)** Zwischen t4 und t18.1 nimmt
R3 rechnerisch 88,9 mol H₂ und 35,6 mol CO₂ auf. Im Median entstehen
82,8 % des Acetats, das aus dem zugeführten CO₂ höchstens möglich wäre.

**Carbon-Recovery (3.3):** Im Median liegt sie bei 0,842. Über 1 liegt
sie bei t7 und t14; diese Intervalle muss ich mit Tim klären.

**Wie schnell wächst R1, und wie viel Acetat braucht die Hefe? (3.4)**
Am schnellsten wächst Y im Intervall bis t7 mit 0,784 g BTM L⁻¹ h⁻¹. Für
1 g neue Biomasse nimmt die Hefe im Median 58,4 mmol Acetat auf, das
sind etwa 3,51 g.

**Wird R1 mit mehr Acetat versorgt, als es umsetzen kann? (3.4)** Der
Vergleich von Zufuhr und Aufnahme hilft hier nicht: Mit den Formeln aus
der Aufgabe ist die Differenz immer `Y_AcO × D_Tk`, also nie negativ.
Besser ist ein Blick auf das Acetat, das in R1 übrig bleibt: In der
ersten Hälfte des Versuchs sind es im Median 181 mM, in der zweiten nur
32,6 mM. Am Anfang bekommt die Hefe also deutlich mehr Acetat, als sie
verbraucht.

**Sinkt die Acetatkonzentration in R1, wenn Y am schnellsten wächst?
(4.1)** Ja: Im Intervall bis t7 sinkt das Acetat in R1 um 186 mM.

**Wie hängt die OD von *T. kivui* mit der Acetatproduktion zusammen?
(4.1)** Die Korrelation zwischen der OD in R3 und der Acetatproduktion
ist 0,665. Das zeigt nur, dass beide ähnlich verlaufen, und ist kein
Beweis für eine Ursache.
