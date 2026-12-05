# Ethik-Memory: Schauplatz Einkaufszentrum

Online-Lernhilfe für Schülerinnen und Schüler der 1. Sekundarschule im Fach RKE (Religionen, Kulturen, Ethik). Sie gehört zum Thema Ethik, Schauplatz Einkaufszentrum, und ergänzt die gedruckten Memory-Karten.

Die SuS lernen allein am Computer, iPad oder Handy. Es braucht kein Login und keine Installation.

**Zum Spiel:** https://schmij03.github.io/RKE-Einkaufszentrum/

## Direktlinks für die Klasse

| Spielart | Link |
| --- | --- |
| Memory | https://schmij03.github.io/RKE-Einkaufszentrum/#memory |
| Zuordnen | https://schmij03.github.io/RKE-Einkaufszentrum/#zuordnen |
| Alle Begriffe | https://schmij03.github.io/RKE-Einkaufszentrum/#begriffe |

## Im Unterricht einsetzen

Vorschlag für das Lernen der Begriffe:

1. **Alle Begriffe:** Begriffe, Erklärungen und Beispiele durchlesen.
2. **Zuordnen:** Begriffe und Erklärungen offen zuordnen. Bei jedem Paar laut ein eigenes Beispiel sagen.
3. **Memory:** Karten verdeckt aufdecken und Paare finden. Erst nach einem eigenen Beispiel auf «Beispiel gesagt» tippen.
4. **Selbsttest:** In «Alle Begriffe» die Erklärungen verdecken und einzeln prüfen, ob man sie auswendig weiss.

Wichtig für schwächere SuS: Die App zeigt mehr Begriffe, als an der Prüfung vorkommen. Damit niemand alles Wort für Wort auswendig lernt, steht oben in der App ein Hinweis: Die Erklärungen müssen nicht auswendig gelernt werden, nicht jeder Begriff kommt an der Prüfung dran, wichtig sind Verständnis und ein eigenes Beispiel. Es hilft, das in der Klasse auch mündlich zu sagen. Als Minimum eignen sich die zwölf Begriffe des gedruckten Lernsets.

Differenzieren:

- Wer mehr Unterstützung braucht, startet mit **6 Paaren**. Wer schnell ist, nimmt **20** oder **alle 35**.
- Die Paare werden bei jedem Spiel neu zufällig gezogen. So kommen mit der Zeit alle Begriffe dran.
- Den Kassenzettel am Schluss eines Memorys kann man der Lehrperson zeigen. Er listet die Paare mit und ohne Beispiel, die Züge und die Zeit.

## Inhalt

35 Begriffe, alphabetisch geordnet und durchnummeriert. Die App unterscheidet nicht zwischen Prüfungsbegriffen und weiteren Begriffen, damit die SuS alles lernen und nicht nur, was an der Prüfung vorkommt. Alle Begriffe passen zum Schauplatz Einkaufszentrum und zum Thema Tierwohl, also zu Essen, Einkaufen und Konsum. Allgemeine Begriffe ohne Bezug zum Thema (zum Beispiel Ethik, Moral oder Norm) sind bewusst nicht dabei.

Argument, Bedürfnis, Eigenverantwortung, fairer Handel, Fairness, Freiheit, Gegenargument, Gemeinschaft, Genuss, Gerechtigkeit, Gesundheit, Kompromiss, Konsum, Label, Lebensmittelverschwendung, Massentierhaltung, Mitgefühl, Nachhaltigkeit, philosophische Frage, Regionalität, Religion, Respekt, Rücksicht, Sichtweise, Sparsamkeit, Tierwohl, Tradition, Unterstützung, vegan, Vegetarismus, Verantwortung, Werbung, Wert, Wertkonflikt, Wunsch.

Für Lehrpersonen: Enthalten sind alle Begriffe des gedruckten Lernsets und alle Begriffe der Prüfungen «Menü fürs Klassenlager» (A1e, A1f, B1f), auch alle Werte aus deren Wortlisten. Die Erklärungen der zwölf Lernset-Begriffe stimmen wörtlich mit den gedruckten Karten überein. Zu jedem Begriff gibt es eine Beispiel-Idee aus dem Alltag.

## Spielarten

Alle Spielarten sind für eine Person gedacht.

- **Memory:** Karten verdeckt aufdecken und Begriff und Erklärung finden. Nach jedem gefundenen Paar sagt man laut ein eigenes Beispiel und tippt dann auf «Beispiel gesagt» oder «Weiter ohne Beispiel». Eine Beispiel-Idee lässt sich bei Bedarf aufklappen. Nach einem Fehlversuch öffnet der nächste Tipp direkt eine neue Karte. Am Schluss gibt es einen Kassenzettel mit allen Paaren (mit oder ohne Beispiel), Zügen, Zeit und Bestwert. Der Bestwert gilt je Anzahl Paare.
- **Zuordnen:** Begriffe und Erklärungen liegen offen. Begriff antippen, dann die passende Erklärung (oder umgekehrt). Fehler werden gezählt.
- **Alle Begriffe:** Übersicht mit Erklärung und Beispiel, mit Selbsttest-Modus (Erklärungen verdeckt, einzeln aufdecken).

Wählbar in Memory und Zuordnen: 6, 8, 12, 20 oder alle 35 Paare.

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
| `b` | Begriff (grüne Karte) |
| `e` | Erklärung (gelbe Karte) |
| `bsp` | Beispiel-Idee |

Die Reihenfolge im Array spielt keine Rolle. Die App sortiert die Begriffe alphabetisch und nummeriert sie selbst. Ein neuer Begriff braucht also nur einen neuen Eintrag. Jeder Begriff darf nur einmal vorkommen. Die zwölf Begriffe aus dem gedruckten Lernset sollten mit den Karten übereinstimmen.

## Technik

Die Seite besteht aus `index.html` und der Schrift Nunito im Ordner `fonts` (SIL Open Font License, siehe `fonts/OFL.txt`). Es werden keine externen Dienste geladen, also auch keine Google Fonts. Einstellungen und Bestwerte werden nur im Browser (localStorage) gespeichert und bleiben auf dem jeweiligen Gerät.

Getestet in Chromium mit Geräteemulation für Computer, iPad und iPhone SE, im hellen und dunklen Modus. Ein Test auf einem echten iPad steht noch aus.
