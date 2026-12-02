## 1. Import

Die beiden CSV-Dateien aus dem
[GitHub-Archiv](https://github.com/farhadGithub/tennis-atp-data) wurden
eingelesen und zu einer Tabelle (`atp_matches`) zusammengefügt: **6062
Matches** mit 49 Spalten. Die Turniere beginnen zwischen dem 02.01.2023
und dem 18.12.2024. Das Datum (`tourney_date`) ist immer der Beginn des
Turniers und gilt für alle Matches dieses Turniers. Das Datum der
einzelnen Matches ist nicht im Datensatz enthalten.

Matches pro Jahr:

<table style="width:100%;">
<colgroup>
<col style="width: 7%" />
<col style="width: 11%" />
<col style="width: 39%" />
<col style="width: 41%" />
</colgroup>
<thead>
<tr>
<th style="text-align: right;">Jahr</th>
<th style="text-align: right;">Matches</th>
<th style="text-align: left;">Beginn des ersten Turniers</th>
<th style="text-align: left;">Beginn des letzten Turniers</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: right;">2023</td>
<td style="text-align: right;">2986</td>
<td style="text-align: left;">02.01.2023</td>
<td style="text-align: left;">27.11.2023</td>
</tr>
<tr>
<td style="text-align: right;">2024</td>
<td style="text-align: right;">3076</td>
<td style="text-align: left;">01.01.2024</td>
<td style="text-align: left;">18.12.2024</td>
</tr>
</tbody>
</table>

## 2. Datenintegrität

Für die Auswertung werden die Spalten `tourney_id` und `match_num` (für
die `match_id` in Schritt 3), `surface`, `winner_name`, `loser_name`,
`score`, `w_ace`, `l_ace`, `w_svpt` und `l_svpt` gebraucht.

### 2.1 Fehlen benötigte Werte?

Bei **231 von 6062 Matches** fehlt mindestens ein benötigter Wert, 190
davon sind Davis-Cup-Matches. Die Tabelle zeigt, dass bei diesen Matches
immer die Asse und Aufschlagpunkte beider Spieler gemeinsam fehlen, es
gibt also gar keine Aufschlagstatistik. In den übrigen benötigten
Spalten fehlen keine Werte.

<table>
<thead>
<tr>
<th style="text-align: left;">Spalte</th>
<th style="text-align: right;">Fehlende Werte</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">surface</td>
<td style="text-align: right;">53</td>
</tr>
<tr>
<td style="text-align: left;">w_ace</td>
<td style="text-align: right;">231</td>
</tr>
<tr>
<td style="text-align: left;">l_ace</td>
<td style="text-align: right;">231</td>
</tr>
<tr>
<td style="text-align: left;">w_svpt</td>
<td style="text-align: right;">231</td>
</tr>
<tr>
<td style="text-align: left;">l_svpt</td>
<td style="text-align: right;">231</td>
</tr>
</tbody>
</table>

Fehlende Werte werden nicht ergänzt, da sich die Asse eines Matches
nicht zuverlässig schätzen lassen und erfundene Werte die Ergebnisse
verfälschen würden. Diese Matches werden entfernt.

### 2.2 Wurde jedes Match regulär beendet?

Wenn ein Match nicht regulär endet, steht ein Kürzel im Ergebnis
(`score`). Diese Matches wurden nicht zu Ende gespielt, daher lassen
sich ihre Asse nicht mit vollständigen Matches vergleichen.

<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 55%" />
<col style="width: 10%" />
<col style="width: 24%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;">Kürzel</th>
<th style="text-align: left;">Bedeutung</th>
<th style="text-align: right;">Matches</th>
<th style="text-align: left;">Beispiel für score</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">RET</td>
<td style="text-align: left;">Aufgabe eines Spielers während des
Matches</td>
<td style="text-align: right;">157</td>
<td style="text-align: left;">6-2 0-0 RET</td>
</tr>
<tr>
<td style="text-align: left;">W/O</td>
<td style="text-align: left;">Kampflos, das Match wurde nicht
gespielt</td>
<td style="text-align: right;">40</td>
<td style="text-align: left;">W/O</td>
</tr>
<tr>
<td style="text-align: left;">DEF</td>
<td style="text-align: left;">Disqualifikation eines Spielers</td>
<td style="text-align: right;">4</td>
<td style="text-align: left;">6-5 Def.</td>
</tr>
</tbody>
</table>

Insgesamt endeten **201 Matches** nicht regulär. 45 davon werden schon
wegen fehlender Werte entfernt (siehe 2.1), daher werden hier **156
weitere Matches entfernt**.

### 2.3 Ergebnis

Von **6062 importierten Matches** wurden 387 entfernt. Die bereinigten
Daten (`atp_clean`) enthalten **5675 Matches**: 3263 auf Hartplatz, 1775
auf Sand und 637 auf Rasen.

## 3. Datenaufbereitung

### 3.1 Spieler-Tabelle

Die getrennten Gewinner- und Verliererstatistiken aus `atp_clean` wurden
in eine gemeinsame Spieler-Tabelle (`atp_players`) umgeformt. Aus jedem
Match entstehen zwei Zeilen mit denselben Spalten, eine für den Gewinner
(`Sieg`) und eine für den Verlierer (`Niederlage`): **5675 Matches**
ergeben **11350 Zeilen**.

Die `match_id` setzt sich aus `tourney_id` (Jahr und Turnierkennung) und
`match_num` zusammen, z. B. `2024-0339-300`. Damit bleiben die beiden
Spieler weiterhin demselben Match zugeordnet.

**Kommt jede `match_id` genau zweimal vor?** Ja.

Beispiel aus der Projektbeschreibung (Finale in Brisbane 2024, Dimitrov
gegen Rune):

<table>
<colgroup>
<col style="width: 17%" />
<col style="width: 12%" />
<col style="width: 13%" />
<col style="width: 19%" />
<col style="width: 6%" />
<col style="width: 19%" />
<col style="width: 11%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;">match_id</th>
<th style="text-align: left;">surface</th>
<th style="text-align: left;">ergebnis</th>
<th style="text-align: left;">spieler</th>
<th style="text-align: right;">asse</th>
<th style="text-align: right;">aufschlagpunkte</th>
<th style="text-align: right;">assquote</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">2024-0339-300</td>
<td style="text-align: left;">Hartplatz</td>
<td style="text-align: left;">Sieg</td>
<td style="text-align: left;">Grigor Dimitrov</td>
<td style="text-align: right;">8</td>
<td style="text-align: right;">74</td>
<td style="text-align: right;">10.81</td>
</tr>
<tr>
<td style="text-align: left;">2024-0339-300</td>
<td style="text-align: left;">Hartplatz</td>
<td style="text-align: left;">Niederlage</td>
<td style="text-align: left;">Holger Rune</td>
<td style="text-align: right;">9</td>
<td style="text-align: right;">95</td>
<td style="text-align: right;">9.47</td>
</tr>
</tbody>
</table>

### 3.2 Assquote

Für jede Spielerleistung wurde die Assquote berechnet und als Spalte
`assquote` an `atp_players` angehängt. Sie gibt an, wie viel Prozent der
eigenen Aufschlagpunkte ein Ass waren:

`Assquote = Asse / Aufschlagpunkte * 100`

Im Beispiel aus 3.1 hatte Dimitrov 8 Asse bei 74 Aufschlagpunkten, also
eine Assquote von 8 / 74 \* 100 = 10.81 %.

**Wird irgendwo durch 0 geteilt?** Nein, jeder Spieler hat mindestens 29
Aufschlagpunkte in einem Match.

Überblick über alle 11350 Assquoten (in %):

<table>
<thead>
<tr>
<th style="text-align: right;">Minimum</th>
<th style="text-align: right;">Median</th>
<th style="text-align: right;">Mittelwert</th>
<th style="text-align: right;">Maximum</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: right;">0</td>
<td style="text-align: right;">6.85</td>
<td style="text-align: right;">7.87</td>
<td style="text-align: right;">45.24</td>
</tr>
</tbody>
</table>

559 Spielerleistungen (4.9 %) hatten kein einziges Ass. Die höchsten
Assquoten:

<table>
<colgroup>
<col style="width: 40%" />
<col style="width: 14%" />
<col style="width: 7%" />
<col style="width: 23%" />
<col style="width: 13%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;">spieler</th>
<th style="text-align: left;">surface</th>
<th style="text-align: right;">asse</th>
<th style="text-align: right;">aufschlagpunkte</th>
<th style="text-align: right;">assquote</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">Lloyd Harris</td>
<td style="text-align: left;">Hartplatz</td>
<td style="text-align: right;">19</td>
<td style="text-align: right;">42</td>
<td style="text-align: right;">45.24</td>
</tr>
<tr>
<td style="text-align: left;">Milos Raonic</td>
<td style="text-align: left;">Rasen</td>
<td style="text-align: right;">47</td>
<td style="text-align: right;">110</td>
<td style="text-align: right;">42.73</td>
</tr>
<tr>
<td style="text-align: left;">Giovanni Mpetshi Perricard</td>
<td style="text-align: left;">Rasen</td>
<td style="text-align: right;">27</td>
<td style="text-align: right;">65</td>
<td style="text-align: right;">41.54</td>
</tr>
</tbody>
</table>

### 3.3 Zusammenfassung nach Belag und Ergebnis

Die Spieler-Tabelle wurde nach Belag und Ergebnis gruppiert, das ergibt
**6 Gruppen** (3 Beläge × Sieg/Niederlage). Die Kennzahlen jeder Gruppe
wurden als zusätzliche Spalten an `atp_players` angehängt, d. h. jede
Zeile enthält die Werte ihrer Gruppe. Dafür wurden die Beläge ins
Deutsche übersetzt (Hard = Hartplatz, Clay = Sand, Grass = Rasen) und in
eine feste Reihenfolge gebracht, die auch in den Diagrammen gilt.

<table style="width:100%;">
<colgroup>
<col style="width: 9%" />
<col style="width: 10%" />
<col style="width: 16%" />
<col style="width: 16%" />
<col style="width: 25%" />
<col style="width: 21%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;">Belag</th>
<th style="text-align: left;">Ergebnis</th>
<th style="text-align: right;">Spielerleistungen</th>
<th style="text-align: right;">Asse (Mittelwert)</th>
<th style="text-align: right;">Assquote in % (Mittelwert)</th>
<th style="text-align: right;">Assquote in % (Median)</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">Hartplatz</td>
<td style="text-align: left;">Sieg</td>
<td style="text-align: right;">3263</td>
<td style="text-align: right;">7.94</td>
<td style="text-align: right;">10.46</td>
<td style="text-align: right;">9.62</td>
</tr>
<tr>
<td style="text-align: left;">Hartplatz</td>
<td style="text-align: left;">Niederlage</td>
<td style="text-align: right;">3263</td>
<td style="text-align: right;">6.10</td>
<td style="text-align: right;">7.29</td>
<td style="text-align: right;">6.48</td>
</tr>
<tr>
<td style="text-align: left;">Sand</td>
<td style="text-align: left;">Sieg</td>
<td style="text-align: right;">1775</td>
<td style="text-align: right;">4.75</td>
<td style="text-align: right;">6.31</td>
<td style="text-align: right;">5.36</td>
</tr>
<tr>
<td style="text-align: left;">Sand</td>
<td style="text-align: left;">Niederlage</td>
<td style="text-align: right;">1775</td>
<td style="text-align: right;">3.63</td>
<td style="text-align: right;">4.34</td>
<td style="text-align: right;">3.57</td>
</tr>
<tr>
<td style="text-align: left;">Rasen</td>
<td style="text-align: left;">Sieg</td>
<td style="text-align: right;">637</td>
<td style="text-align: right;">10.12</td>
<td style="text-align: right;">11.59</td>
<td style="text-align: right;">10.39</td>
</tr>
<tr>
<td style="text-align: left;">Rasen</td>
<td style="text-align: left;">Niederlage</td>
<td style="text-align: right;">637</td>
<td style="text-align: right;">7.54</td>
<td style="text-align: right;">8.01</td>
<td style="text-align: right;">7.00</td>
</tr>
</tbody>
</table>

Da jedes Match genau einen Gewinner und einen Verlierer hat, entspricht
die Zahl der Spielerleistungen in jeder Gruppe der Zahl der Matches auf
diesem Belag. Über alle Beläge schlägt ein Spieler im Durchschnitt
**6.34 Asse pro Match**. Dieser Wert wird im Balkendiagramm als
horizontale Linie gezeigt.

Damit enthält `atp_players` sowohl die einzelnen Assquoten (für die
Boxplots) als auch die Kennzahlen der Gruppen (für das Balkendiagramm).

### 3.4 Matchvergleich: Gewinner gegen Verlierer

Damit die Asse beider Spieler eines Matches direkt verglichen werden
können, wurden die beiden Zeilen eines Matches über ihre `match_id`
zusammengehalten: jede Zeile in `atp_players` enthält zusätzlich die
Asse des Gegners (`gegner_asse`). Im Beispielmatch hatte der Gewinner
Dimitrov also weniger Asse als sein Gegner:

<table>
<thead>
<tr>
<th style="text-align: left;">match_id</th>
<th style="text-align: left;">ergebnis</th>
<th style="text-align: left;">spieler</th>
<th style="text-align: right;">asse</th>
<th style="text-align: right;">gegner_asse</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">2024-0339-300</td>
<td style="text-align: left;">Sieg</td>
<td style="text-align: left;">Grigor Dimitrov</td>
<td style="text-align: right;">8</td>
<td style="text-align: right;">9</td>
</tr>
<tr>
<td style="text-align: left;">2024-0339-300</td>
<td style="text-align: left;">Niederlage</td>
<td style="text-align: left;">Holger Rune</td>
<td style="text-align: right;">9</td>
<td style="text-align: right;">8</td>
</tr>
</tbody>
</table>

In den Gewinner-Zeilen steht damit pro Match eine Zeile mit den Assen
des Gewinners (`asse`) und des Verlierers (`gegner_asse`). Diese Zeilen
werden für das Streudiagramm verwendet.

Anteil der Matches, in denen ein Spieler mehr Asse hatte als sein
Gegner:

<table>
<thead>
<tr>
<th style="text-align: left;">Belag</th>
<th style="text-align: left;">Ergebnis</th>
<th style="text-align: right;">Matches</th>
<th style="text-align: right;">Mehr Asse als der Gegner (%)</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">Hartplatz</td>
<td style="text-align: left;">Sieg</td>
<td style="text-align: right;">3263</td>
<td style="text-align: right;">61.8</td>
</tr>
<tr>
<td style="text-align: left;">Hartplatz</td>
<td style="text-align: left;">Niederlage</td>
<td style="text-align: right;">3263</td>
<td style="text-align: right;">31.8</td>
</tr>
<tr>
<td style="text-align: left;">Sand</td>
<td style="text-align: left;">Sieg</td>
<td style="text-align: right;">1775</td>
<td style="text-align: right;">56.3</td>
</tr>
<tr>
<td style="text-align: left;">Sand</td>
<td style="text-align: left;">Niederlage</td>
<td style="text-align: right;">1775</td>
<td style="text-align: right;">32.0</td>
</tr>
<tr>
<td style="text-align: left;">Rasen</td>
<td style="text-align: left;">Sieg</td>
<td style="text-align: right;">637</td>
<td style="text-align: right;">62.3</td>
</tr>
<tr>
<td style="text-align: left;">Rasen</td>
<td style="text-align: left;">Niederlage</td>
<td style="text-align: right;">637</td>
<td style="text-align: right;">32.7</td>
</tr>
</tbody>
</table>

Der Rest bis 100 % sind Matches, in denen beide Spieler gleich viele
Asse hatten. Über alle Beläge hatte der Gewinner in **60.1 % der
Matches** mehr Asse als der Verlierer.

## 4. Visualisierung

### 4.1 Durchschnittliche Asse nach Belag und Ergebnis

<img src="t1ge5_tennis_files/figure-markdown_strict/plot_bars-1.png" alt="Balkendiagramm mit drei Teilbildern (Hartplatz, Sand, Rasen) mit je einem Balken für die durchschnittlichen Asse der Gewinner und der Verlierer, dazu eine gestrichelte Linie für den Durchschnitt über alle Beläge."  />

Auf allen drei Belägen schlagen die Gewinner im Durchschnitt mehr Asse
als die Verlierer. Auf Rasen werden die meisten Asse geschlagen, hier
liegen Gewinner und Verlierer über dem Durchschnitt aller Beläge. Auf
Sand werden die wenigsten Asse geschlagen, hier liegen beide darunter.

### 4.2 Verteilung der Assquoten

<img src="t1ge5_tennis_files/figure-markdown_strict/plot_boxplots-1.png" alt="Boxplots mit drei Teilbildern (Hartplatz, Sand, Rasen), die die Assquoten der Gewinner und der Verlierer vergleichen, mit Median, mittleren 50 %, Ausreißern, Mittelwert als Raute und den einzelnen Spielerleistungen als transparente Punkte."  />

Auf allen Belägen liegt der Median der Gewinner über dem der Verlierer.
Die Boxen überlappen aber stark, viele Verlierer haben also eine höhere
Assquote als viele Gewinner. Auf Sand sind die Assquoten am niedrigsten
und am wenigsten gestreut, auf Rasen am höchsten. Der Mittelwert (Raute)
liegt überall etwas über dem Median, weil einzelne Spielerleistungen mit
sehr vielen Assen (Ausreißer bis 45 %) den Durchschnitt nach oben
ziehen.

### 4.3 Asse im direkten Matchvergleich

<img src="t1ge5_tennis_files/figure-markdown_strict/plot_scatter-1.png" alt="Streudiagramm mit drei Teilbildern (Hartplatz, Sand, Rasen): Asse des Verlierers auf der x-Achse, Asse des Gewinners auf der y-Achse, eine gestrichelte Diagonale für gleich viele Asse. Die Punktgröße zeigt, wie viele Matches dieselbe Kombination hatten, die Farbe, wer mehr Asse hatte."  />

Auf allen drei Belägen liegen deutlich mehr Matches oberhalb der
Diagonale als darunter, der Gewinner hatte also meistens mehr Asse
(Anteile in den Überschriften). Trotzdem hatte in etwa jedem dritten
Match der Verlierer mehr Asse. Auf Sand liegen die Punkte am dichtesten
bei wenigen Assen, und Matches mit gleich vielen Assen (graue Punkte auf
der Diagonale) kommen dort am häufigsten vor.

### 4.4 Matchvergleich vergrößert: bis 30 Asse

<img src="t1ge5_tennis_files/figure-markdown_strict/plot_scatter_zoom-1.png" alt="Dasselbe Streudiagramm wie in 4.3, vergrößert auf den Bereich von 0 bis 30 Assen pro Spieler, in dem fast alle Matches liegen."  />

Der Ausschnitt zeigt den Bereich, in dem fast alle Matches liegen. Nur
24 von 5675 Matches haben auf einer Seite mehr als 30 Asse und liegen
außerhalb. Die Anteile in den Überschriften beziehen sich weiterhin auf
alle Matches.
