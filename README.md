# Ethik-Memory: Schauplatz Einkaufszentrum

Online-Lernhilfe für Schülerinnen und Schüler der 1. Sekundarschule im Fach RKE (Religionen, Kulturen, Ethik). Sie gehört zum Lernset «Begriffe lernen für die Prüfung», Ethik, Schauplatz Einkaufszentrum, und ergänzt die gedruckten Memory-Karten.

Die SuS lernen allein am Computer, iPad oder Handy. Es braucht kein Login und keine Installation.

**Zum Spiel:** https://schmij03.github.io/RKE-Einkaufszentrum/

## Direktlinks für die Klasse

| Spielart | Link |
| --- | --- |
| Memory | https://schmij03.github.io/RKE-Einkaufszentrum/#memory |
| Zuordnen | https://schmij03.github.io/RKE-Einkaufszentrum/#zuordnen |
| Alle Begriffe | https://schmij03.github.io/RKE-Einkaufszentrum/#begriffe |

## Im Unterricht einsetzen

Vorschlag für die Vorbereitung auf die Prüfung:

1. **Alle Begriffe:** Begriffe, Erklärungen und Beispiele durchlesen.
2. **Zuordnen:** Begriffe und Erklärungen offen zuordnen. Bei jedem Paar laut ein eigenes Beispiel sagen.
3. **Memory:** Karten verdeckt aufdecken und Paare finden. Erst nach einem eigenen Beispiel auf «Beispiel gesagt» tippen.
4. **Selbsttest:** In «Alle Begriffe» die Erklärungen verdecken und einzeln prüfen, ob man sie auswendig weiss.

Differenzieren:

- Vor der Prüfung das Set **Prüfung (Nr. 1 bis 12)** wählen. Die Karten mit ★ kommen in Teil 1 vor.
- Wer mehr Unterstützung braucht, startet mit **6 Paaren**. Wer schnell ist, nimmt **Alle 24** und die Erweiterung.
- Den Kassenzettel am Schluss eines Memorys kann man der Lehrperson zeigen. Er listet die Paare mit und ohne Beispiel, die Züge und die Zeit.

## Inhalt

- **Nr. 1 bis 12:** Prüfungsbegriffe aus dem gedruckten Lernset (Tierwohl, Verantwortung, Genuss, Vegetarismus, vegan, Bedürfnis, Wunsch, Wert, Wertkonflikt, Konsum, philosophische Frage, Gegenargument). Karten mit ★ kommen in Teil 1 der Prüfung vor.
- **Nr. 13 bis 24:** Erweiterung zum Schauplatz Einkaufszentrum (Nachhaltigkeit, fairer Handel, Label, Werbung, Gerechtigkeit, Freiheit, Massentierhaltung, Argument, regional, Gruppendruck, Statussymbol, Norm).
- Zu jedem Begriff gibt es eine Beispiel-Idee.

## Spielarten

Alle Spielarten sind für eine Person gedacht.

- **Memory:** Karten verdeckt aufdecken und Begriff und Erklärung finden. Nach jedem gefundenen Paar sagt man laut ein eigenes Beispiel und tippt dann auf «Beispiel gesagt» oder «Weiter ohne Beispiel». Eine Beispiel-Idee lässt sich bei Bedarf aufklappen. Nach einem Fehlversuch öffnet der nächste Tipp direkt eine neue Karte. Am Schluss gibt es einen Kassenzettel mit allen Paaren (mit oder ohne Beispiel), Zügen, Zeit und Bestwert. Der Bestwert gilt je Set und Anzahl Paare.
- **Zuordnen:** Begriffe und Erklärungen liegen offen. Begriff antippen, dann die passende Erklärung (oder umgekehrt). Fehler werden gezählt.
- **Alle Begriffe:** Übersicht mit Erklärung und Beispiel, mit Selbsttest-Modus (Erklärungen verdeckt, einzeln aufdecken).

Wählbar: Prüfung, Erweiterung oder alle 24 Begriffe sowie 6, 8, 12 oder alle Paare.

## Datenschutz

- Kein Login, keine Namen, keine Eingabe von persönlichen Daten.
- Kein Tracking und keine externen Dienste, auch keine Google Fonts.
- Einstellungen und Bestwerte bleiben nur im Browser des jeweiligen Geräts (localStorage). Sie lassen sich über die Browserdaten löschen.
- Die Seite liegt auf GitHub Pages. Beim Aufruf sieht nur GitHub als Hoster die üblichen technischen Verbindungsdaten.

## Geräte und Browser

Läuft in aktuellen Browsern (Safari, Chrome, Edge, Firefox) auf Computer, iPad und Handy, im hellen und dunklen Modus. Auf dem iPad wird iPadOS 16 oder neuer empfohlen.

## Änderungen und Veröffentlichung

1. Änderungen auf einem eigenen Branch machen und einen Pull Request auf `main` öffnen.
2. Nach dem Merge veröffentlicht der Workflow `.github/workflows/pages.yml` die Seite automatisch auf GitHub Pages.
3. Von Hand neu veröffentlichen: unter **Actions → GitHub Pages → Run workflow**.

GitHub Pages ist im Repo unter **Settings → Pages** mit der Quelle **GitHub Actions** eingerichtet. Für ein privates Repo braucht das GitHub Pro (oder Team/Enterprise).

## Begriffe anpassen

Alle Begriffe stehen in `index.html` im Array `PAARE`. Jeder Eintrag hat diese Felder:

| Feld | Bedeutung |
| --- | --- |
| `n` | Nummer des Paars (unten rechts auf der Karte) |
| `set` | `pruefung` oder `erweiterung` |
| `stern` | `true`, wenn der Begriff in Teil 1 der Prüfung vorkommt |
| `b` | Begriff (grüne Karte) |
| `e` | Erklärung (gelbe Karte) |
| `bsp` | Beispiel-Idee |

Jede Nummer `n` darf nur einmal vorkommen. Die Begriffe Nr. 1 bis 12 entsprechen dem gedruckten Lernset und sollten mit ihm übereinstimmen.

## Technik

Die Seite besteht aus `index.html` und der Schrift Nunito im Ordner `fonts` (SIL Open Font License, siehe `fonts/OFL.txt`). Es werden keine externen Dienste geladen, also auch keine Google Fonts. Einstellungen und Bestwerte werden nur im Browser (localStorage) gespeichert und bleiben auf dem jeweiligen Gerät.

Getestet in Chromium mit Geräteemulation für Computer, iPad und iPhone SE, im hellen und dunklen Modus. Ein Test auf einem echten iPad steht noch aus.
