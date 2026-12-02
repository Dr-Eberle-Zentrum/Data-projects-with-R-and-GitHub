# Hintergrund und Ziel

Ich spiele in meiner Freizeit Tennis (gebe Training und habe früher auch
Turniere gespielt). Dabei kam bei mir die Frage auf, ob der Gewinner
eines Matches normalerweise mehr Asse schlägt als der Verlierer
(vielleicht motiviert mich ja das Ergebnis auch mehr an meinen
Aufschlägen zu üben 😉 ). Ich würde auch gerne wissen, ob der Belag
einen Unterschied macht wie viele Asse geschlagen werden können (ich
habe da so meine eigenen Ideen und möchte wissen ob die bestätigt
werden).

Dafür sollen ATP-Einzelmatches aus den Jahren 2023 und 2024 verwendet
werden. In den Daten stehen die Statistiken der Gewinner und Verlierer
in unterschiedlichen Spalten,es fehlen aber teilweise Werte, weshalb die
Daten zunächst bereinigt und umstrukturiert werden müssen.

# Fragestellungen

1.  Schlagen die Gewinner im Durchschnitt mehr Asse als die Verlierer?
2.  Gibt es auf Hartplatz, Sand und Rasen unterschiedlich viele Asse?
3.  Wie unterscheiden sich die Assquoten von Gewinnern und Verlierern
    auf den verschiedenen Belägen?
4.  Wie häufig haben Gewinner mehr Asse als ihre Gegner, und
    unterscheidet sich dieser Anteil zwischen den Belägen?“

# Datensatz

Die Daten stammen ursprünglich von **Jeff Sackmann / Tennis Abstract**
und sind über ein
[GitHub-Archiv](https://github.com/farhadGithub/tennis-atp-data)
verfügbar.

- **Download 2023:**
  [atp\_matches\_2023.csv](https://raw.githubusercontent.com/farhadGithub/tennis-atp-data/main/data/raw/atp_matches_2023.csv)
- **Download 2024:**
  [atp\_matches\_2024.csv](https://raw.githubusercontent.com/farhadGithub/tennis-atp-data/main/data/raw/atp_matches_2024.csv)
- **Format:** Zwei CSV-Dateien mit jeweils 49 Spalten
- **Umfang:** 2.986 Matches aus 2023 und 3.076 aus 2024, insgesamt 6.062
  Matches
- **Lizenz:** CC BY-NC-SA 4.0

Jede Zeile enthält die Daten eines Matches.

Die relevanten Spalten sind:

- `surface`: Belag (`Hard`, `Clay`, `Grass`)
- `winner_name`, `loser_name`: Namen der Spieler
- `w_ace`, `l_ace`: Anzahl der Asse von Gewinner und Verlierer
- `w_svpt`, `l_svpt`: Anzahl der Aufschlagpunkte von Gewinner und
  Verlierer
- `score`: Ergebnis des Matches

## Beispiel aus den Rohdaten

Die erste Datenzeile aus dem Jahr 2024 mit den relevanten Spalten:

<table>
<colgroup>
<col style="width: 17%" />
<col style="width: 17%" />
<col style="width: 10%" />
<col style="width: 21%" />
<col style="width: 16%" />
<col style="width: 8%" />
<col style="width: 8%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;">tourney_name</th>
<th style="text-align: right;">tourney_date</th>
<th style="text-align: left;">surface</th>
<th style="text-align: left;">winner_name</th>
<th style="text-align: left;">loser_name</th>
<th style="text-align: right;">w_ace</th>
<th style="text-align: right;">l_ace</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">Brisbane</td>
<td style="text-align: right;">20240101</td>
<td style="text-align: left;">Hard</td>
<td style="text-align: left;">Grigor Dimitrov</td>
<td style="text-align: left;">Holger Rune</td>
<td style="text-align: right;">8</td>
<td style="text-align: right;">9</td>
</tr>
</tbody>
</table>

# Ziele der Datenaufbereitung

1.  Die beiden CSV-Dateien einlesen und zu einer Tabelle zusammenführen.

2.  Die Daten auf fehlende Werte überprüfen. Matches ohne benötigte
    Angaben oder mit nicht regulärem Ende sollen von der Auswertung
    ausgeschlossen werden.

3.  Die getrennten Gewinner- und Verliererstatistiken in **eine
    gemeinsame Spieler-Tabelle** umformen:

- Für jeden Spieler eines Matches soll eine eigene Zeile entstehen, also
  zwei Zeilen pro Match.
- Beide Zeilen sollen dieselben Spalten besitzen, beispielsweise
  `match_id`, `surface`, `spieler`, `ergebnis`, `asse` und
  `aufschlagpunkte`.
- `ergebnis` soll entweder `Sieg` oder `Niederlage` sein. Eine
  eindeutige `match_id` (z. B. aus Jahr, Turnierkennung und Matchnummer)
  muss erhalten bleiben, damit die beiden Spieler weiterhin demselben
  Match zugeordnet werden können.

Zum Beispiel würde aus einem Match, in dem Dimitrov 8 Asse und Rune 9
Asse geschlagen hat, Folgendes werden:

<table>
<thead>
<tr>
<th style="text-align: left;">match_id</th>
<th style="text-align: left;">spieler</th>
<th style="text-align: left;">ergebnis</th>
<th style="text-align: right;">asse</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">Beispielmatch</td>
<td style="text-align: left;">Dimitrov</td>
<td style="text-align: left;">Sieg</td>
<td style="text-align: right;">8</td>
</tr>
<tr>
<td style="text-align: left;">Beispielmatch</td>
<td style="text-align: left;">Rune</td>
<td style="text-align: left;">Niederlage</td>
<td style="text-align: right;">9</td>
</tr>
</tbody>
</table>

Auch der Belag und die Aufschlagpunkte sollen in beiden Zeilen stehen.

1.  Für jeden Spieler die Assquote berechnen:

    `Assquote = Asse / Aufschlagpunkte * 100`

2.  Die Spieler-Tabelle nach **Belag und Sieg/Niederlage** gruppieren.
    Es soll eine neue Zusammenfassung mit **sechs Gruppen** entstehen (3
    Beläge × 2 Ergebnisse). Pro Gruppe sollen mindestens die Zahl der
    Spielerleistungen, die durchschnittliche Anzahl der Asse und die
    durchschnittliche Assquote berechnet werden. Die einzelnen Assquoten
    werden zusätzlich für die Boxplots benötigt.

3.  Für den Matchvergleich im dritten Diagramm die beiden
    Spielerleistungenüber ihre `match_id` zusammenhalten bzw. die
    ursprüngliche Match-Tabelle verwenden.

So können die Asse des Gewinners und des Verlierers direkt
gegenübergestellt und der Anteil der Matches berechnet werden, in denen
der Gewinner mehr Asse hatte.

# Geplante Visualisierungen

Die folgenden Bilder zeigen **nur Skizzen mit Beispielwerten**, keine
Ergebnisse aus den ATP-Daten. Die genauen Werte sollen erst bei der
Bearbeitung berechnet werden.

1.  **Balkendiagramm zur durchschnittlichen Anzahl der Asse:** Für
    Hartplatz, Sand und Rasen soll es jeweils ein Teilbild mit zwei
    Balken (Gewinner und Verlierer) geben. Die Mittelwerte sollen an den
    Balken stehen. Eine horizontale Linie zeigt die durchschnittliche
    Anzahl der Asse pro Spieler und Match über alle 3 Beläge. Die Zahl
    der ausgewerteten Matches soll je Belag angegeben werden.
    Unterschiedliche, Hintergrundfarben solln die Bverschiedenen Beläge
    hervorheben.

<figure>
<img src="skizzen/skizze_1_balkendiagramm.png"
alt="Skizze für das Balkendiagramm" />
<figcaption aria-hidden="true">Skizze für das
Balkendiagramm</figcaption>
</figure>

1.  **Boxplots zur Verteilung der Assquoten:** Für jeden Belag sollen
    zwei Boxplots die Assquoten von Gewinnern und Verlierern
    vergleichen. Erkennbar sollen Median, mittlere 50 % und mögliche
    Ausreißer sein (die Mittelwerte können zusätzlich markiert werden).
    Wenn es übersichtlich bleibt, können einzelne Spielerwerte als
    transparente Punkte ergänzt werden. Alle drei Teilbilder sollen
    dieselbe Prozentachse benutzen.

<figure>
<img src="skizzen/skizze_2_boxplots.png"
alt="Skizze für die Boxplots" />
<figcaption aria-hidden="true">Skizze für die Boxplots</figcaption>
</figure>

1.  **Streudiagramm zum Vergleich der Asse innerhalb eines Matches:**
    Auf der x-Achse sollen die Asse des Verlierers und auf der y-Achse
    die Asse des Gewinners stehen. Eine diagonale Linie (`y = x`) zeigt
    an, wann beide gleich viele Asse haben. Oberhalb der Linie hat der
    Gewinner mehr Asse, darunter der Verlierer. Jeder Belag hat ein
    eigenes Teilbild. Haben mehrere Matches dieselbe Kombination, soll
    die Punktgröße ihre Anzahl darstellen. Pro Belag soll außerdem der
    Anteil der Matches angegeben werden, in denen der Gewinner mehr Asse
    erzielt hat.

<figure>
<img src="skizzen/skizze_3_streudiagramm.png"
alt="Skizze für das Streudiagramm" />
<figcaption aria-hidden="true">Skizze für das Streudiagramm</figcaption>
</figure>

**Quellenangabe:** Jeff Sackmann / Tennis Abstract: *ATP Tennis
Rankings, Results, and Stats*.
<https://github.com/farhadGithub/tennis-atp-data> (Zugriff am
10.11.2026), CC BY-NC-SA 4.0.
