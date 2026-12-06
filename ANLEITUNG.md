# Wichtelwerkstatt – Das große Zahlenabenteuer

## Wichtig: Warum ein Link statt einer Datei?

Wenn du die HTML-Datei per iMessage schickst, zeigt das iPad sie nur in der Vorschau. Dort läuft kein JavaScript, also funktioniert das Spiel nicht. Safari kann seit iOS 13 auch keine lokalen HTML-Dateien aus der Dateien-App öffnen.

Deshalb gehst du so vor: Du legst den Ordner einmalig bei einem kostenlosen Webspeicher für statische Dateien ab und schickst deiner Tochter **den Link** per iMessage. Danach läuft das Spiel offline. **Alle Spielstände bleiben nur auf dem iPad.** Der Webspeicher liefert nur die Programmdateien aus und bekommt keine Spieldaten.

## Einrichten (einmalig, etwa 10 Minuten)

1. Entpacke `wichtelwerkstatt-paket.zip` am Computer.
2. Lade den Ordner `wichtelwerkstatt` (mit `index.html`, `sw.js`, `manifest.webmanifest` und den Icons) bei einem statischen Hoster hoch. Dafür gibt es zwei Möglichkeiten:
   - **Netlify Drop** (app.netlify.com/drop): Ordner ins Browserfenster ziehen. Das kostenlose Konto behält die Seite dauerhaft.
   - **GitHub Pages**: Neues Repository anlegen, Dateien hochladen, unter Settings → Pages aktivieren.
3. Schicke den Link (z. B. `https://…netlify.app/`) per iMessage an das iPad.

## Auf dem iPad

1. Tippe in iMessage auf den Link. Er öffnet sich in Safari.
2. Tippe auf **Teilen** (Quadrat mit Pfeil) und dann auf **„Zum Home-Bildschirm“** und **„Hinzufügen“**.
3. Starte das Spiel **ab jetzt immer über das Icon**. Dann:
   - läuft das Spiel im Vollbild und ohne Internet,
   - löscht Safari den Spielstand nicht automatisch. Bei normalen Webseiten löscht Safari gespeicherte Daten, wenn die Seite 7 Tage lang nicht benutzt wurde.
4. Hinweis: Der Safari-Tab und das Home-Bildschirm-Icon haben **getrennte Speicher**. Spiele deshalb nur über das Icon.
5. Wenn du **„Verlauf und Websitedaten löschen“** in den Safari-Einstellungen antippst, kann das den Spielstand löschen. Exportiere ihn vorher im Elternbereich.

## Elternbereich

Tippe auf das 🔒-Symbol oben rechts und löse die Rechenaufgabe (zweistellig × zweistellig).

Dort findest du:
- die Statistiken
- **Lernstand exportieren (JSON):** öffnet das Teilen-Menü → „In Dateien sichern“
- **Lernstand importieren:** Die Datei wird geprüft, bevor sie geladen wird. Ist sie ungültig, bleibt der bisherige Stand unverändert. Bevor ein Spielstand überschrieben wird, fragt das Spiel nach.
- **Name ändern** und **Zurücksetzen**

## Enthaltene Funktionen

- **4 Welten:** Wichtelwerkstatt (bis 1.000), Schneeland (bis 10.000), Rentierland (bis 100.000), Weihnachtsstern (bis 1.000.000). Die nächste Welt öffnet sich nach dem „großen Auftrag“. Welten, die schon offen sind, bleiben offen.
- **7 Missionen pro Welt (28 insgesamt),** die nacheinander freigeschaltet werden:
  1. Zahlen lesen und schreiben, falsche Schilder korrigieren
  2. Zahlenstrahl: einordnen (Schlitten ziehen oder tippen), ablesen, Abstände, „zwischen“
  3. Vorgänger und Nachfolger mit Schrittweiten (E bis HT, passend zur Welt), Zahlenfolgen mit Lücken
  4. Stellenwerttafel, Zahlen zerlegen und zusammensetzen, Wert einer Ziffer
  5. Sortieren (Geschenke in den Schlitten laden), Vergleichszeichen, größte/kleinste Zahl
  6. Runden auf Z / H / T / ZT / HT, passend zur Welt
  7. Großer Auftrag: alles gemischt, plus die eigenen Schwachstellen
- **16 Aufgabenformate.** Multiple Choice ist nur eines davon. Dazu kommen Ziffernblock, Stellenwerttafel, Ziehen am Zahlenstrahl, Sortieren und Vergleichszeichen.
- **Bei Fehlern:** Wichtel Fridolin erklärt, *warum* die Antwort falsch war, zum Beispiel „Du hast die Tausenderstelle verändert …“. Dann gibt es einen zweiten Versuch. Erst danach zeigt er die Lösung. Eine Aufgabe dieser Art kommt später in derselben Mission noch einmal.
- **Anpassung:** Für jedes Thema und jeden Zahlenraum werden die letzten 8 Versuche gespeichert. Schwache Themen kommen häufiger dran, außerdem gibt es den Bereich „Wichtels Wiederholung“.
- **Belohnungen:**
  - ein Stern pro richtiger Antwort
  - 1–3 Sterne als Missionswertung
  - ein Sticker-Geschenk nach jeder Mission (24 Sticker)
  - ein Weihnachtsdorf, das mit den Sternen wächst (10 Stufen)
  - ein Finale nach der letzten Welt
- **Ohne Druck:** keine Leben, keine Strafpunkte, kein Zeitdruck.
- **Freies Training:** Jeder freigeschaltete Zahlenraum und jedes Thema lassen sich einzeln üben.
- **Speichern:** Das Spiel speichert nach jeder Antwort und hält zusätzlich eine Sicherheitskopie. Eine angefangene Mission lässt sich nach dem Neuladen oder Schließen fortsetzen.
- **Bedienung:** Hoch- und Querformat, große Touch-Flächen, Ton an/aus. Alle Grafiken sind eingebettet, das Spiel braucht keine externen Dateien.

## Was getestet wurde – und was nicht

- **Getestet:** Über 1,4 Millionen automatische Prüfungen der Aufgabenlogik in allen vier Zahlenräumen. Geprüft wurden:
  - Zahlenraum und Rundungen
  - Schrittweiten und Folgen
  - eindeutige und doppelte Antwortmöglichkeiten
  - Zahlwörter
- **Getestet:** Ein kompletter Durchlauf aller 28 Missionen in einem Chrome-Browser mit iPad-Bildschirmgröße. Geprüft wurden:
  - Freischaltungen
  - Sterne und Statistik
  - Neuladen und Fortsetzen
  - Export, Import (gültig und ungültig)
  - Offline-Start
- **Nicht getestet:** auf einem echten iPad oder in Safari. Bitte einmal selbst ausprobieren.
