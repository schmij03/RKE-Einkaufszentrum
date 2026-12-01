# Ethik-Memory: Schauplatz Einkaufszentrum

Online-Memory zum RKE-Lernset «Begriffe lernen für die Prüfung» (Ethik, Schauplatz Einkaufszentrum).

**Zum Spiel:** https://schmij03.github.io/RKE-Einkaufszentrum/

## Direktlinks für die Klasse

| Spielart | Link |
| --- | --- |
| Memory | https://schmij03.github.io/RKE-Einkaufszentrum/#memory |
| Zuordnen | https://schmij03.github.io/RKE-Einkaufszentrum/#zuordnen |
| Alle Begriffe | https://schmij03.github.io/RKE-Einkaufszentrum/#begriffe |

## Inhalt

- **Nr. 1 bis 12:** Prüfungsbegriffe aus dem gedruckten Lernset (Tierwohl, Verantwortung, Genuss, Vegetarismus, vegan, Bedürfnis, Wunsch, Wert, Wertkonflikt, Konsum, philosophische Frage, Gegenargument). Karten mit ★ kommen in Teil 1 der Prüfung vor.
- **Nr. 13 bis 24:** Erweiterung zum Schauplatz Einkaufszentrum (Nachhaltigkeit, fairer Handel, Label, Werbung, Gerechtigkeit, Freiheit, Massentierhaltung, Argument, regional, Gruppendruck, Statussymbol, Norm).
- Zu jedem Begriff gibt es eine Beispiel-Idee.

## Spielarten

Alle Spielarten sind für eine Person gedacht.

- **Memory:** Karten verdeckt aufdecken und Begriff und Erklärung finden. Nach jedem gefundenen Paar sagt man laut ein eigenes Beispiel. Am Schluss gibt es einen Kassenzettel mit allen Paaren (mit oder ohne Beispiel), Zügen, Zeit und Bestwert.
- **Zuordnen:** Begriffe und Erklärungen liegen offen. Begriff antippen, dann die passende Erklärung (oder umgekehrt). Fehler werden gezählt.
- **Alle Begriffe:** Übersicht mit Erklärung und Beispiel, mit Selbsttest-Modus (Erklärungen verdeckt, einzeln aufdecken).

Wählbar: Prüfung, Erweiterung oder alle 24 Begriffe sowie 6, 8, 12 oder alle Paare.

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

## Technik

Die Seite besteht aus `index.html` und der Schrift Nunito im Ordner `fonts` (SIL Open Font License, siehe `fonts/OFL.txt`). Es werden keine externen Dienste geladen, also auch keine Google Fonts. Einstellungen und Bestwerte werden nur im Browser (localStorage) gespeichert und bleiben auf dem jeweiligen Gerät.

Getestet für Computer, iPad und Handy, im hellen und dunklen Modus.
