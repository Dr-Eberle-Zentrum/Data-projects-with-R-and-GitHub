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
sich ihre Asse nicht mit vollständigen Matches vergleichen (bei einem
kampflosen Sieg wurde gar nicht gespielt).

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
