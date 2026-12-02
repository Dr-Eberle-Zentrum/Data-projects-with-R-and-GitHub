# Analyse eines Zwei-Reaktor-Systems

In einem Biotechnologielabor wird ein Reaktorsystem getestet, welches es
ermöglicht, aus Strom und CO2 Proteine herzustellen. Dies ist
interessant, da es eine Möglichkeit bietet, CO2 in wertvolle Produkte
wie Proteine, also Nahrung, umzuwandeln. Dadurch können nicht nur auf
sehr kleinem Raum Lebensmittel hergestellt werden, sondern auch CO2 aus
der Luft entfernt werden. Es ist jedoch wichtig, dass diese Methode auch
mit anderen Wegen der Proteinherstellung konkurrieren kann, da sie sonst
nicht wirtschaftlich ist und auch von der Industrie nicht umgesetzt
wird.

In diesem Experiment ging es hauptsächlich darum, die
Essigsäureproduktion zu maximieren. Diese Analyse soll nun den
Wissenschaftlern im Labor helfen, die Daten des Reaktorsystems zu
analysieren und die Effizienz der Essigsäureproduktion zu bewerten.
Dabei werden verschiedene Messwerte aus unterschiedlichen Messgeräten
zusammengeführt und ausgewertet.

## Das Reaktorsystem

Das Reaktorsystem besteht aus zwei Bioreaktoren, die
hintereinandergeschaltet sind. Im ersten Reaktor wird CO2 und
Wasserstoff unter Druck und bei 60 °C von einem Bakterium in Essigsäure
umgewandelt. Im zweiten Reaktor wird die Essigsäure von Hefe gegessen.
Das Endprodukt ist die Biomasse der Hefe, welche Proteine enthält.

Es gibt eine wichtige Pumpe B1, welche die Essigsäure vom ersten Reaktor
in den zweiten Reaktor pumpt. Die Essigsäurekonzentration in den
Reaktoren hängt von unterschiedlichen Parametern ab, wie der Pumprate
von B1, der Produktionsrate und der Verdünnungsrate.

![](./dual-reactor-system.png)

Um zu verfolgen, was im Reaktor passiert, werden verschiedenste
Messgeräte eingesetzt:

- Messgeräte am Reaktor selbst
- 1x pro Tag HPLC (High Performance Liquid Chromatography) zur
  Bestimmung der Essigsäurekonzentration
- 1x pro Tag OD (Optical Density) Messung zur Bestimmung der
  Biomassekonzentration
- Automatische Messung der Gaszusammensetzung (CO2, H2, O2) im Reaktor
  durch GC (Gas Chromatography)

Ziel ist es, diese Messwerte zusammenzuführen und die Effizienz der
Essigsäureproduktion zu bestimmen. Das wird realisiert, indem vier Werte
berechnet werden:

- Der Gasverbrauch des bakteriellen Reaktors
- Die Essigsäureproduktion des bakteriellen Reaktors
- Wie viel vom zugeführten Kohlenstoff in Essigsäure umgewandelt wird
- Wie effizient die Hefe die Essigsäure in Biomasse umwandelt

Die Stöchiometrie der Acetogenese ist wichtig für die spätere
Berechnung:

``` math
4\,\mathrm{H_2} + 2\,\mathrm{CO_2} \rightarrow \mathrm{CH_3COOH} + 2\,\mathrm{H_2O}
```

## Die Daten

Es gibt vier verschiedene Quellen:

- Messgeräte am Reaktor selbst -\> als einzelne CSV-Datei pro Reaktor
- GC-Messungen -\> `15 Sartorius 3/analysis/*.csv`
- HPLC-Messungen -\> eine .txt-Datei mit Proben von beiden Reaktoren.
  Gemessen wird die Formiat- und Essigsäurekonzentration
- OD-Messungen -\> ein Excel-Sheet mit Proben von beiden Reaktoren,
  manuell erstellt vom Wissenschaftler. Gemessen wird die
  Biomassekonzentration

Für die GC-Messung befinden sich pro Tag eine oder mehrere CSV-Dateien
im Ordner. Die HPLC-Messung erfasst zwei Komponenten, hier sollte nur
die Essigsäurekonzentration (Acetate) betrachtet werden.

Die fünf Dateien bzw. Ordner aus der Tabelle unten müssen auf einer
gemeinsamen Zeitachse zusammengeführt werden. Alle Daten wurden von mir
während eines Praktikums erstellt und zum Zweck dieses Kurses
modifiziert. Alle Daten sind in einem
[Nextcloud-Ordner](https://uni-bonn.sciebo.de/s/AycWdxgCYws5mZY) unter
folgendem Link zu finden: <https://uni-bonn.sciebo.de/s/AycWdxgCYws5mZY>

| Datei / Ordner | Inhalt | Format |
|----|----|----|
| `15 Sartorius 3/analysis/*.csv` | Abgaszusammensetzung von R3 (*T. kivui*), eine oder mehrere Dateien pro Tag | CSV, `,` |
| `Run3_t0-t19.txt` | HPLC-Ergebnisse der Proben t0 bis t19 | Tabulatorgetrennter Textexport mit mehreren Substanzblöcken |
| `reactor_data2.xlsx`, Sheet 2 namens: “ODtime_run3” | Probenahmeprotokoll: Zeit, OD, Gaszufuhr, Pumpe B1 | Excel |
| `Reactor_data_export/TK_recirculation_6Aug25_final.csv` | Reaktor-Prozessdaten von R3 | CSV, `;` |
| `Reactor_data_export/Y_recirculation_6Aug25_final.csv` | Reaktor-Prozessdaten von R1 | CSV, `;` |

# Aufgaben Teil 1

In Teil 1 werden nur zwei Datenquellen gebraucht: die HPLC-Datei und das
Probenahmeprotokoll. Ziel ist das Diagramm in Aufgabe 3.

## 1. Datenimport

### 1.1 Probenahmeprotokoll

- Zuerst die manuell erstellte Excel-Tabelle des Wissenschaftlers
  einlesen
- Name: reactor_data2.xlsx
- Die relevanten Daten befinden sich im zweiten Sheet namens
  `ODtime_run3`
- Das Sheet enthält keine Acetatwerte: `Y_AcO` und `Tk_AcO` müssen aus
  der HPLC-Datei übernommen werden (Aufgabe 1.2).
- Folgende Spalten sind wichtig für die Downstream-Datenanalyse:
  `time_reactor`, `OD_R1Y`, `OD_R3B`, `Y_AcO`, `Tk_AcO`, `H2CO2_inflow`,
  `SampleID`, `B1_set` und `B1_flow`. Unvollständige Zeilen sollten
  entfernt werden.
- Aus den OD-Werten soll außerdem der log10 berechnet werden und in den
  folgenden zwei Spalten in der Tabelle vorkommen: `OD_R1Y_log10` und
  `OD_R3B_log10`.

Bedeutung wichtiger Daten:

| Spalte | Einheit | Bedeutung |
|----|----|----|
| `time_reactor` | h | Prozesszeit von R3 bei der Probenahme |
| `SampleID` | – | `t0`, `t1.5`, … |
| `OD_R1Y` | – | OD600 in R1 |
| `OD_R3B` | – | OD600 in R3 |
| `H2CO2_inflow` | mL/min | Gesamter H2/CO2-Zustrom in R3 |
| `B1_set` | mL/h | Sollwert von Pumpe B1 |
| `B1_flow` | mL/h | Gemessener Fluss von Pumpe B1 zwischen den Reaktoren |

### 1.2 HPLC-Acetatdaten

- Name: Run3_t0-t19.txt
- Wie oben schon beschrieben, sollen nur die Werte für Acetat aus der
  HPLC-Datei extrahiert werden.
- Die einzelnen Substanzen werden in Blöcken untereinander exportiert.
  Jeder Block beginnt mit einer Zeile `ID# <n>`. Acetat steht in Block
  `ID# 2`.
- Der Acetatblock soll automatisch gefunden werden.
- In der Datei bekommt jede Probe einen Namen, z. B. Y_t18 und Tk_t18.
  Dabei gehört Y_t18 zu Reaktor 1 und Tk_t18 zu Reaktor 3. Dies soll
  beim Zusammenführen berücksichtigt werden.

Bedeutung wichtiger Daten:

| Spalte | Einheit | Bedeutung |
|----|----|----|
| `Data Filename` | – | Probenname: Reaktorpräfix (`Tk_` oder `Y_`) plus Probenahme-ID (`t0`, `t1.5`, …) plus ein Suffix |
| `Conc.` | mM | Acetatkonzentration |

Ausschnitt aus der HPLC-Datei (Acetatblock):

``` text
ID# 2
Name Acetate
     Data Filename     Sample Type           Level#  Ret. Time  Area     Height  Conc.    …
1    H2O_16.lcd        Standard(Calc.Point)  1       -----      -----    -----   -----    …
2    A_10mM_17.lcd     Standard(Calc.Point)  2       16.034     85621    3970    10.639   …
…
17   Y_t19_119.lcd     Unknown               0       -----      -----    -----   -----    …
…
27   Y_t18_114.lcd     Unknown               0       16.160     39702    1823    5.263    …
28   Tk_t18_113.lcd    Unknown               0       16.112     3812689  165895  447.014  …
…
```

## Aufgabe 2 – Datenaufbereitung Teil 1

### 2.1 Daten zusammenführen und bereinigen

Für die spätere Visualisierung muss die Acetatkonzentration aus 1.2 mit
den OD-Werten aus 1.1 zusammengeführt werden. Dies geschieht über die
`SampleID`.

- Die `SampleID` ist im Probenahmeprotokoll als Spalte angegeben.
- In der HPLC-Acetatdatei ist die `SampleID` im Feld `Data Filename`
  enthalten.

Um beide zusammenzuführen, muss man die `SampleID` aus dem Feld
`Data Filename` extrahieren und in eine neue Spalte namens `SampleID`
schreiben. Gleichzeitig sollte die Spalte `Conc.` aus der HPLC-Datei in
die Spalten `Tk_AcO` und `Y_AcO` geschrieben werden, je nachdem, ob die
Probe zu Reaktor 1 (Yeast) oder 3 (Bacteria: TK) gehört.

## Aufgabe 3 – Datenvisualisierung Teil 1

### 3.1 Acetat und Wachstum in beiden Reaktoren

Ein kombiniertes Diagramm mit zwei y-Achsen:

- Acetatkonzentrationen `Tk_AcO` und `Y_AcO` in mM auf der linken Achse,
  als Linien mit Punkten.
- log10-OD beider Reaktoren (`OD_R3B_log10`, `OD_R1Y_log10`) auf einer
  sekundären Achse rechts (`sec_axis()`).
- Die OD-Werte sollten mit dem Faktor max(Acetat) / max(log10-OD)
  skaliert und so verschoben werden, dass der niedrigste OD-Wert bei y =
  0 liegt.
- Die sekundäre Achse verwendet die Umkehrung dieser Transformation.
- Die sekundäre Achse soll mit den echten OD-Werten beschriftet werden,
  also (0, 1, 2, 3, 4, 5, 10, 40).

![](./graph_example.png)

Fragen, die man dann mit diesem Diagramm beantworten kann:

- Sinkt die Acetatkonzentration in R1, wenn Y am schnellsten wächst?
- Wie hängt die OD von *T. kivui* mit seiner Acetatproduktion zusammen?

# Aufgaben Teil 2 – Reaktor- und Gasdaten

## Aufgabe 4 – Datenimport Teil 2

### 4.1 Abgasdaten

- In `15 Sartorius 3/analysis/*.csv`
- Alle CSV-Dateien des Analyseordners in eine Masterdatei zusammenführen
- Pro Tag kommen neue Daten hinzu, die in die Masterdatei eingefügt
  werden müssen.
- Die Masterdatei soll nicht jedes Mal neu erstellt werden, sondern es
  sollen nur die neuen Dateien angehängt werden.
- Dabei muss darauf geachtet werden, dass an manchen Tagen mehrere
  Dateien exportiert werden; es gilt nicht „eine Datei pro Tag“.

**Hinweise zur Umsetzung**

- Sobald eine Masterdatei erfolgreich erstellt wurde, kann jede einzelne
  CSV-Datei umbenannt oder in einen Unterordner verschoben werden. So
  werden die Dateien ‘markiert’ und beim nächsten Import nicht erneut
  eingelesen.
- Die Datei sollte chronologisch sortiert werden und doppelte Zeitpunkte
  sollten vermieden oder entfernt werden.

Bedeutung wichtiger Daten:

| Spalte | Einheit | Bedeutung |
|----|----|----|
| `Time Date` | – | Zeitstempel `YYYY-MM-DD HH:MM:SS` (wird mit `read.csv()` zu `Time.Date`) |
| `H2` | Vol.-% | Wasserstoff im Abgas |
| `CO2` | Vol.-% | Kohlendioxid im Abgas |
| `N2` | Vol.-% | Stickstoff, dient als Inerttracer |

### 4.2 Reaktor-Prozessdaten

- Beide Reaktorexporte sollen eingelesen werden.

Bedeutung wichtiger Daten von R1:

| Spalte        | Einheit | Bedeutung                                            |
|---------------|---------|------------------------------------------------------|
| `ProcessTime` | h       | Prozesszeit von R1                                   |
| `FWEIGHT_B`   | kg      | Gewicht auf Waage B (kumulativ gepumpte Flüssigkeit) |

Bedeutung wichtiger Daten von R3:

| Spalte        | Einheit | Bedeutung                           |
|---------------|---------|-------------------------------------|
| `ProcessTime` | h       | Prozesszeit seit Inokulation von R3 |
| `BASET`       | mL      | Base (kumulativ)                    |
| `FLOW_A...33` | mL/h    | Mediumzufuhrrate                    |
| `SUBST_D`     | mL      | Na2S (kumulativ)                    |
| `AFOAMT`      | mL      | Antifoam (kumulativ)                |

### 4.3 Daten zusammenführen

Die Reaktor-Prozessdaten werden alle paar Minuten automatisch vom System
erfasst, Proben aber nur einmal bis maximal zweimal pro Tag manuell
genommen. Die Aufgabe des Datenanalysten ist es hier, einen sinnvollen
Weg zu finden, alle Dateien zusammenzuführen. Es ist nicht erlaubt, alle
Dateien einfach über den genauen Zeitpunkt zusammenzuführen, da so alle
Daten verloren gehen, die zwischen zwei manuellen Probenahmen liegen.
Erlaubt ist es jedoch, zu mitteln oder Entnahmeintervalle zu bilden.
Ziel des Datenimports ist es, die verschiedenen Quellen in einer Tabelle
zusammenzuführen.

## Aufgabe 5 – Datenaufbereitung Teil 2

### 5.1 Daten zusammenführen

Die Reaktor-Prozessdaten werden alle paar Minuten automatisch vom System
erfasst, Proben aber nur einmal bis maximal zweimal pro Tag manuell
genommen. Die Aufgabe des Datenanalysten ist es hier, einen sinnvollen
Weg zu finden, alle Dateien zusammenzuführen. Es ist nicht erlaubt, alle
Dateien einfach über den genauen Zeitpunkt zusammenzuführen, da so alle
Daten verloren gehen, die zwischen zwei manuellen Probenahmen liegen.
Erlaubt ist es jedoch, zu mitteln oder Entnahmeintervalle zu bilden.
Ziel des Datenimports ist es, die verschiedenen Quellen in einer Tabelle
zusammenzuführen.

### 5.2 Verdünnungsraten berechnen

Alle Verdünnungsraten werden in h⁻¹ angegeben und beziehen sich auf das
Reaktorvolumen von V = 1,5 L (1500 mL).

Für **R1 (Y)** – relativ einfach aus der Gewichtszunahme auf Waage B (1
kg ≈ 1 L, also mit V = 1,5 L rechnen):

``` math
D_Y = \frac{m_B(h) - m_B(h-1)}{\Delta t \cdot V}
```

Für **R3 (*T. kivui*)** – aus den fünf Flüssigkeitsströmen, die in den
Reaktor fließen:

| Strom            | Quelle                          | Berechnung        |
|------------------|---------------------------------|-------------------|
| Base             | Totalisator `BASET`             | ΔBASET / Δt / V   |
| Na2S             | Totalisator `SUBST_D`           | ΔSUBST_D / Δt / V |
| Antischaum       | Totalisator `AFOAMT`            | ΔAFOAMT / Δt / V  |
| Medium           | Flussrate `FLOW_A`              | FLOW_A / V        |
| Rückfluss aus R1 | `B1_flow` (Probenahmeprotokoll) | B1_flow / V       |

``` math
D_{\mathrm{Tk}} = D_{\mathrm{B1}} + \bar{D}_{\mathrm{OH}} + \bar{D}_{\mathrm{Medium}} + \bar{D}_{\mathrm{Na_2S}} + \bar{D}_{\mathrm{AF}}
```

### 5.3 Ergebnistabelle

Alle Daten bis zu diesem Punkt (Teil 1 und Teil 2) sollen in einer
gemeinsamen Markdown-Tabelle dargestellt werden, gerundet auf drei
signifikante Stellen. Einige Verdünnungsraten (z. B. `D_OH`, `D_Na2S`,
`D_AF`) liegen nur bei etwa 0,001 h⁻¹ und würden bei zwei
Nachkommastellen verschwinden.

Beispiel, wie die Tabelle aussehen könnte (Werte frei erfunden, nur zur
Orientierung). Einheiten wie in den Tabellen oben; `H2`, `CO2` und `N2`
z. B. als Mittelwert über das Entnahmeintervall; alle Verdünnungsraten
in h⁻¹:

| SampleID | time_reactor | OD_R1Y | OD_R3B | OD_R1Y_log10 | OD_R3B_log10 | Y_AcO | Tk_AcO | H2CO2_inflow | B1_set | B1_flow | H2 | CO2 | N2 | D_Y | D_B1 | D_OH | D_Medium | D_Na2S | D_AF | D_Tk |
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
| t5 | 140 | 0.800 | 2.00 | -0.0969 | 0.301 | 270 | 300 | 100 | 17 | 225 | 55.0 | 15.0 | 30.0 | 0.0285 | 0.150 | 0.00241 | 0.0280 | 0.000510 | 0 | 0.181 |
| t8 | 211 | 15.0 | 5.00 | 1.18 | 0.699 | 80.0 | 190 | 250 | 17 | 225 | 60.5 | 16.2 | 23.3 | 0.0812 | 0.150 | 0.00650 | 0.0650 | 0.000900 | 0 | 0.222 |
| t11 | 283 | 7.50 | 6.00 | 0.875 | 0.778 | 150 | 355 | 100 | 5 | 75.0 | 48.0 | 13.5 | 38.5 | 0.0640 | 0.0500 | 0.00350 | 0.0500 | 0.000920 | 0.000900 | 0.105 |
| t15 | 379 | 20.0 | 5.00 | 1.30 | 0.699 | 35.0 | 270 | 250 | 9 | 120 | 58.2 | 15.6 | 26.2 | 0.0710 | 0.0800 | 0.00360 | 0.0500 | 0.00110 | 0 | 0.135 |
| t18 | 451 | 19.5 | 5.40 | 1.29 | 0.732 | 5.00 | 440 | 250 | 3 | 45.0 | 57.0 | 15.1 | 27.9 | 0.0690 | 0.0300 | 0.00340 | 0.0500 | 0.000950 | 0.000300 | 0.0847 |
| … | … | … | … | … | … | … | … | … | … | … | … | … | … | … | … | … | … | … | … | … |

## Aufgabe 6 (optional) – Datenanalyse

Nur wenn wirklich Zeit ist, kann man sich hiermit beschäftigen. Es geht
darum, die Effizienz der Essigsäureproduktion und weitere spannende
Werte zu bestimmen.

### 6.1 Gasaufnahme von Reaktor 3

Fragen, die sich hier stellen:

- Wie viel H2 und CO2 nimmt R3 im Verlauf des Experiments auf?
- Wie viel Acetat kann maximal aus diesem Gas gebildet werden?

Falls noch nicht geschehen, müssen jetzt die Abgasdaten mit den
restlichen Daten verknüpft werden, um folgende Größen zu berechnen:

- **Gaszustrom \[mL/min\]**: `H2_flow_in = 0.8 × H2CO2_inflow`,
  `CO2_flow_in = 0.2 × H2CO2_inflow`
- **Gasabstrom \[mL/min\]**: N2 wird nicht verbraucht und dient daher
  als interner Standard für den gesamten Abgasstrom. Für $`i`$ = H2,
  CO2, N2 gilt:

``` math
\dot{V}_{i,out} = x_i \cdot \frac{\dot{V}_{N_2}}{x_{N_2}}
```

### 6.2 Acetatproduktion in R3

Die Acetatbilanz soll zwischen zwei aufeinanderfolgenden Proben mit
$`c`$ = `Tk_AcO − Y_AcO` in mM aufgestellt werden:

``` math
r_{AcO} = \frac{c_i - c_{i-1}}{t_i - t_{i-1}} + \frac{c_i + c_{i-1}}{2} \cdot D_{Tk}
```

- `prod_rate_tk_mmol` = $`r_{AcO}`$ in mmol L⁻¹ h⁻¹
- `prod_rate_tk_g` = $`r_{AcO}`$ × 0,06, in g L⁻¹ h⁻¹
- `prod_rate_tk_mol` = $`r_{AcO}`$ × V × 2, in mmol C/h (Acetat enthält
  2 Kohlenstoffatome)

### 6.3 Berechnung der Carbon-Recovery

Die Carbon-Recovery pro Probe soll berechnet werden, also wie viel
Kohlenstoff pro CO2 verwendet werden kann. Vorher müssen alle drei Terme
auf dieselbe Einheit gebracht werden (mol C/h): Der Acetatkohlenstoff
aus 6.2 liegt in mmol C/h vor.

``` math
CR = \frac{\dot{n}_{C,AcO} + \dot{n}_{CO_2,out}}{\dot{n}_{CO_2,in}}
```

### 6.4 Biomasse und Acetataufnahme in R1

Fragen, die man hiermit beantworten kann:

- Wie schnell wächst R1?
- Wie viel Acetat wird pro Gramm Biomasse benötigt?
- Wird R1 mit mehr Acetat versorgt, als es im Wachstum umsetzen kann?

Dafür müssen folgende Werte für jede Probe berechnet werden:

- **Biomasseproduktivität \[OD h⁻¹\]** (`p_rate_y_OD`): dieselbe Bilanz
  wie in 6.2, mit `OD_R1Y`
- **Biomasseproduktivität / umgewandelt \[g BTM L⁻¹ h⁻¹\]**
  (`p_rate_y_gDW`): `p_rate_y_OD × 0.515`
- **Acetataufnahmerate \[mmol L⁻¹ h⁻¹\]** (`conrate_y`):
  `(Tk_AcO − Y_AcO) × D_Tk`
- **Acetatzufuhrrate \[mmol L⁻¹ h⁻¹\]** (`feedrate_y`): `Tk_AcO × D_Tk`
- **Spezifischer Acetatbedarf \[mmol g BTM⁻¹\]** (`specific_prod`):
  `conrate_y / p_rate_y_gDW`

### 6.5 Ergebnistabelle

Die berechneten Spalten und dazugehörige Kontextspalten wie `SampleID`
oder die Zeit sollen als Markdown-Tabelle dargestellt werden, gerundet
auf drei signifikante Stellen. Manche Werte sind sehr klein und würden
bei zwei Nachkommastellen verschwinden.
