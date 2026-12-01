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

4 H<sub>2</sub> + 2 CO<sub>2</sub> → CH<sub>3</sub>COOH + 2 H<sub>2</sub>O

## Die Daten

Es gibt vier verschiedene Quellen:

- Messgeräte am Reaktor selbst -&gt; als einzelne CSV-Datei pro Reaktor
- GC-Messungen -&gt; `15 Sartorius 3/analysis/*.csv`
- HPLC-Messungen -&gt; eine .txt-Datei mit Proben von beiden Reaktoren.
  Gemessen wird die Formiat- und Essigsäurekonzentration
- OD-Messungen -&gt; ein Excel-Sheet mit Proben von beiden Reaktoren,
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

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr>
<th>Datei / Ordner</th>
<th>Inhalt</th>
<th>Format</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>15 Sartorius 3/analysis/*.csv</code></td>
<td>Abgaszusammensetzung von R3 (<em>T. kivui</em>), eine oder mehrere
Dateien pro Tag</td>
<td>CSV, <code>,</code></td>
</tr>
<tr>
<td><code>Run3_t0-t19.txt</code></td>
<td>HPLC-Ergebnisse der Proben t0 bis t19</td>
<td>Tabulatorgetrennter Textexport mit mehreren Substanzblöcken</td>
</tr>
<tr>
<td><code>reactor_data2.xlsx</code>, Sheet 2 namens: “ODtime_run3”</td>
<td>Probenahmeprotokoll: Zeit, OD, Gaszufuhr, Pumpe B1</td>
<td>Excel</td>
</tr>
<tr>
<td><code>Reactor_data_export/TK_recirculation_6Aug25_final.csv</code></td>
<td>Reaktor-Prozessdaten von R3</td>
<td>CSV, <code>;</code></td>
</tr>
<tr>
<td><code>Reactor_data_export/Y_recirculation_6Aug25_final.csv</code></td>
<td>Reaktor-Prozessdaten von R1</td>
<td>CSV, <code>;</code></td>
</tr>
</tbody>
</table>

# Aufgaben Teil 1

In Teil 1 werden nur zwei Datenquellen gebraucht: die HPLC-Datei und das
Probenahmeprotokoll. Ziel ist das Diagramm in Aufgabe 3.

## 1. Datenimport

### 1.1 Probenahmeprotokoll

- Zuerst die manuell erstellte Excel-Tabelle des Wissenschaftlers
  einlesen
- Name: reactor\_data2.xlsx
- Die relevanten Daten befinden sich im zweiten Sheet namens
  `ODtime_run3`
- Das Sheet enthält keine Acetatwerte: `Y_AcO` und `Tk_AcO` müssen aus
  der HPLC-Datei übernommen werden (Aufgabe 1.2).
- Entweder jetzt oder später die Werte über die `SampleID`
  zusammenführen
- Folgende Spalten sind wichtig für die Downstream-Datenanalyse:
  `time_reactor`, `OD_R1Y`, `OD_R3B`, `Y_AcO`, `Tk_AcO`, `H2CO2_inflow`,
  `SampleID`, `B1_set` und `B1_flow`. Unvollständige Zeilen sollten
  entfernt werden.
- Aus den OD-Werten soll außerdem der log10 berechnet werden und in den
  folgenden zwei Spalten in der Tabelle vorkommen: `OD_R1Y_log10` und
  `OD_R3B_log10`.

Bedeutung wichtiger Daten:

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr>
<th>Spalte</th>
<th>Einheit</th>
<th>Bedeutung</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>time_reactor</code></td>
<td>h</td>
<td>Prozesszeit von R3 bei der Probenahme</td>
</tr>
<tr>
<td><code>SampleID</code></td>
<td>–</td>
<td><code>t0</code>, <code>t1.5</code>, …</td>
</tr>
<tr>
<td><code>OD_R1Y</code></td>
<td>–</td>
<td>OD600 in R1</td>
</tr>
<tr>
<td><code>OD_R3B</code></td>
<td>–</td>
<td>OD600 in R3</td>
</tr>
<tr>
<td><code>H2CO2_inflow</code></td>
<td>mL/min</td>
<td>Gesamter H2/CO2-Zustrom in R3</td>
</tr>
<tr>
<td><code>B1_set</code></td>
<td>mL/h</td>
<td>Sollwert von Pumpe B1</td>
</tr>
<tr>
<td><code>B1_flow</code></td>
<td>mL/h</td>
<td>Gemessener Fluss von Pumpe B1 zwischen den Reaktoren</td>
</tr>
</tbody>
</table>

### 1.2 HPLC-Acetatdaten

- Name: Run3\_t0-t19.txt
- Wie oben schon beschrieben, sollen nur die Werte für Acetat aus der
  HPLC-Datei extrahiert werden.
- Die einzelnen Substanzen werden in Blöcken untereinander exportiert.
  Jeder Block beginnt mit einer Zeile `ID# <n>`. Acetat steht in Block
  `ID# 2`.
- Der Acetatblock soll automatisch gefunden werden.
- In der Datei bekommt jede Probe einen Namen, z. B. Y\_t18 und Tk\_t18.
  Dabei gehört Y\_t18 zu Reaktor 1 und Tk\_t18 zu Reaktor 3. Dies soll
  beim Zusammenführen berücksichtigt werden.

Bedeutung wichtiger Daten:

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr>
<th>Spalte</th>
<th>Einheit</th>
<th>Bedeutung</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>Data Filename</code></td>
<td>–</td>
<td>Probenname: Reaktorpräfix (<code>Tk_</code> oder <code>Y_</code>)
plus Probenahme-ID (<code>t0</code>, <code>t1.5</code>, …) plus ein
Suffix</td>
</tr>
<tr>
<td><code>Conc.</code></td>
<td>mM</td>
<td>Acetatkonzentration</td>
</tr>
</tbody>
</table>

Ausschnitt aus der HPLC-Datei (Acetatblock):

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

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr>
<th>Spalte</th>
<th>Einheit</th>
<th>Bedeutung</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>Time Date</code></td>
<td>–</td>
<td>Zeitstempel <code>YYYY-MM-DD HH:MM:SS</code> (wird mit
<code>read.csv()</code> zu <code>Time.Date</code>)</td>
</tr>
<tr>
<td><code>H2</code></td>
<td>Vol.-%</td>
<td>Wasserstoff im Abgas</td>
</tr>
<tr>
<td><code>CO2</code></td>
<td>Vol.-%</td>
<td>Kohlendioxid im Abgas</td>
</tr>
<tr>
<td><code>N2</code></td>
<td>Vol.-%</td>
<td>Stickstoff, dient als Inerttracer</td>
</tr>
</tbody>
</table>

### 4.2 Reaktor-Prozessdaten

- Beide Reaktorexporte sollen eingelesen werden.

Bedeutung wichtiger Daten von R1:

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr>
<th>Spalte</th>
<th>Einheit</th>
<th>Bedeutung</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>ProcessTime</code></td>
<td>h</td>
<td>Prozesszeit von R1</td>
</tr>
<tr>
<td><code>FWEIGHT_B</code></td>
<td>kg</td>
<td>Gewicht auf Waage B (kumulativ gepumpte Flüssigkeit)</td>
</tr>
</tbody>
</table>

Bedeutung wichtiger Daten von R3:

<table>
<thead>
<tr>
<th>Spalte</th>
<th>Einheit</th>
<th>Bedeutung</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>ProcessTime</code></td>
<td>h</td>
<td>Prozesszeit seit Inokulation von R3</td>
</tr>
<tr>
<td><code>BASET</code></td>
<td>mL</td>
<td>Base (kumulativ)</td>
</tr>
<tr>
<td><code>FLOW_A...33</code></td>
<td>mL/h</td>
<td>Mediumzufuhrrate</td>
</tr>
<tr>
<td><code>SUBST_D</code></td>
<td>mL</td>
<td>Na2S (kumulativ)</td>
</tr>
<tr>
<td><code>AFOAMT</code></td>
<td>mL</td>
<td>Antifoam (kumulativ)</td>
</tr>
</tbody>
</table>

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

$$
D\_Y = \frac{m\_B(h) - m\_B(h-1)}{\Delta t \cdot V}
$$

Für **R3 (*T. kivui*)** – aus den fünf Flüssigkeitsströmen, die in den
Reaktor fließen:

<table>
<thead>
<tr>
<th>Strom</th>
<th>Quelle</th>
<th>Berechnung</th>
</tr>
</thead>
<tbody>
<tr>
<td>Base</td>
<td>Totalisator <code>BASET</code></td>
<td>ΔBASET / Δt / V</td>
</tr>
<tr>
<td>Na2S</td>
<td>Totalisator <code>SUBST_D</code></td>
<td>ΔSUBST_D / Δt / V</td>
</tr>
<tr>
<td>Antischaum</td>
<td>Totalisator <code>AFOAMT</code></td>
<td>ΔAFOAMT / Δt / V</td>
</tr>
<tr>
<td>Medium</td>
<td>Flussrate <code>FLOW_A</code></td>
<td>FLOW_A / V</td>
</tr>
<tr>
<td>Rückfluss aus R1</td>
<td><code>B1_flow</code> (Probenahmeprotokoll)</td>
<td>B1_flow / V</td>
</tr>
</tbody>
</table>

$$
D\_\mathrm{Tk} = D\_\mathrm{B1} + \bar\mathrm{D}\_\mathrm{OH} + \bar\mathrm{D}\_\mathrm{Medium} + \bar\mathrm{D}\_\mathrm{Na\_2S} + \bar\mathrm{D}\_\mathrm{AF}
$$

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

<table style="width:100%;">
<colgroup>
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
<col style="width: 4%" />
</colgroup>
<thead>
<tr>
<th>SampleID</th>
<th>time_reactor</th>
<th>OD_R1Y</th>
<th>OD_R3B</th>
<th>OD_R1Y_log10</th>
<th>OD_R3B_log10</th>
<th>Y_AcO</th>
<th>Tk_AcO</th>
<th>H2CO2_inflow</th>
<th>B1_set</th>
<th>B1_flow</th>
<th>H2</th>
<th>CO2</th>
<th>N2</th>
<th>D_Y</th>
<th>D_B1</th>
<th>D_OH</th>
<th>D_Medium</th>
<th>D_Na2S</th>
<th>D_AF</th>
<th>D_Tk</th>
</tr>
</thead>
<tbody>
<tr>
<td>t5</td>
<td>140</td>
<td>0.800</td>
<td>2.00</td>
<td>-0.0969</td>
<td>0.301</td>
<td>270</td>
<td>300</td>
<td>100</td>
<td>17</td>
<td>225</td>
<td>55.0</td>
<td>15.0</td>
<td>30.0</td>
<td>0.0285</td>
<td>0.150</td>
<td>0.00241</td>
<td>0.0280</td>
<td>0.000510</td>
<td>0</td>
<td>0.181</td>
</tr>
<tr>
<td>t8</td>
<td>211</td>
<td>15.0</td>
<td>5.00</td>
<td>1.18</td>
<td>0.699</td>
<td>80.0</td>
<td>190</td>
<td>250</td>
<td>17</td>
<td>225</td>
<td>60.5</td>
<td>16.2</td>
<td>23.3</td>
<td>0.0812</td>
<td>0.150</td>
<td>0.00650</td>
<td>0.0650</td>
<td>0.000900</td>
<td>0</td>
<td>0.222</td>
</tr>
<tr>
<td>t11</td>
<td>283</td>
<td>7.50</td>
<td>6.00</td>
<td>0.875</td>
<td>0.778</td>
<td>150</td>
<td>355</td>
<td>100</td>
<td>5</td>
<td>75.0</td>
<td>48.0</td>
<td>13.5</td>
<td>38.5</td>
<td>0.0640</td>
<td>0.0500</td>
<td>0.00350</td>
<td>0.0500</td>
<td>0.000920</td>
<td>0.000900</td>
<td>0.105</td>
</tr>
<tr>
<td>t15</td>
<td>379</td>
<td>20.0</td>
<td>5.00</td>
<td>1.30</td>
<td>0.699</td>
<td>35.0</td>
<td>270</td>
<td>250</td>
<td>9</td>
<td>120</td>
<td>58.2</td>
<td>15.6</td>
<td>26.2</td>
<td>0.0710</td>
<td>0.0800</td>
<td>0.00360</td>
<td>0.0500</td>
<td>0.00110</td>
<td>0</td>
<td>0.135</td>
</tr>
<tr>
<td>t18</td>
<td>451</td>
<td>19.5</td>
<td>5.40</td>
<td>1.29</td>
<td>0.732</td>
<td>5.00</td>
<td>440</td>
<td>250</td>
<td>3</td>
<td>45.0</td>
<td>57.0</td>
<td>15.1</td>
<td>27.9</td>
<td>0.0690</td>
<td>0.0300</td>
<td>0.00340</td>
<td>0.0500</td>
<td>0.000950</td>
<td>0.000300</td>
<td>0.0847</td>
</tr>
<tr>
<td>…</td>
<td>…</td>
<td>…</td>
<td>…</td>
<td>…</td>
<td>…</td>
<td>…</td>
<td>…</td>
<td>…</td>
<td>…</td>
<td>…</td>
<td>…</td>
<td>…</td>
<td>…</td>
<td>…</td>
<td>…</td>
<td>…</td>
<td>…</td>
<td>…</td>
<td>…</td>
<td>…</td>
</tr>
</tbody>
</table>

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
  als interner Standard für den gesamten Abgasstrom. Für *i* = H2, CO2,
  N2 gilt:

$$
\dot{V}\_{i,out} = x\_i \cdot \frac{\dot{V}\_{N\_2}}{x\_{N\_2}}
$$

### 6.2 Acetatproduktion in R3

Die Acetatbilanz soll zwischen zwei aufeinanderfolgenden Proben mit *c*
= `Tk_AcO − Y_AcO` in mM aufgestellt werden:

$$
r\_{AcO} = \frac{c\_i - c\_{i-1}}{t\_i - t\_{i-1}} + \frac{c\_i + c\_{i-1}}{2} \cdot D\_{Tk}
$$

- `prod_rate_tk_mmol` = *r*<sub>*A**c**O*</sub> in mmol L⁻¹ h⁻¹
- `prod_rate_tk_g` = *r*<sub>*A**c**O*</sub> × 0,06, in g L⁻¹ h⁻¹
- `prod_rate_tk_mol` = *r*<sub>*A**c**O*</sub> × V × 2, in mmol C/h
  (Acetat enthält 2 Kohlenstoffatome)

### 6.3 Berechnung der Carbon-Recovery

Die Carbon-Recovery pro Probe soll berechnet werden, also wie viel
Kohlenstoff pro CO2 verwendet werden kann. Vorher müssen alle drei Terme
auf dieselbe Einheit gebracht werden (mol C/h): Der Acetatkohlenstoff
aus 6.2 liegt in mmol C/h vor.

$$
CR = \frac{\dot{n}\_{C,AcO} + \dot{n}\_{CO\_2,out}}{\dot{n}\_{CO\_2,in}}
$$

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
