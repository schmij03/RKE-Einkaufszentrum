# Ethik-Memory: Schauplatz Einkaufszentrum

Online-Memory zum RKE-Lernset «Begriffe lernen für die Prüfung» (Ethik, Schauplatz Einkaufszentrum).

## Inhalt

- **Nr. 1 bis 12:** Prüfungsbegriffe aus dem gedruckten Lernset (Tierwohl, Verantwortung, Genuss, Vegetarismus, vegan, Bedürfnis, Wunsch, Wert, Wertkonflikt, Konsum, philosophische Frage, Gegenargument). Karten mit ★ kommen in Teil 1 der Prüfung vor.
- **Nr. 13 bis 24:** Erweiterung zum Schauplatz Einkaufszentrum (Nachhaltigkeit, fairer Handel, Label, Werbung, Gerechtigkeit, Freiheit, Massentierhaltung, Argument, regional, Gruppendruck, Statussymbol, Norm).
- Zu jedem Begriff gibt es eine Beispiel-Idee.

## Spielarten

- **Memory:** für eine Person. Nach jedem gefundenen Paar sagt man laut ein eigenes Beispiel. Am Schluss gibt es einen Kassenzettel mit allen Paaren (mit oder ohne Beispiel), Zügen, Zeit und Bestwert.
- **Zuordnen:** Begriffe und Erklärungen liegen offen. Begriff antippen, dann die passende Erklärung (oder umgekehrt).
- **Alle Begriffe:** Übersicht mit Erklärung und Beispiel, mit Selbsttest-Modus (Erklärungen verdeckt).

Wählbar: Prüfung, Erweiterung oder alle 24 Begriffe sowie 6, 8, 12 oder alle Paare.

Direktlinks: `index.html#memory`, `index.html#zuordnen`, `index.html#begriffe`.

## Online stellen (GitHub Pages)

Der Workflow `.github/workflows/pages.yml` veröffentlicht die Seite bei jedem Push auf `main` automatisch.

Einmalig nötig: Im Repo unter **Settings → Pages → Build and deployment → Source** den Eintrag **GitHub Actions** wählen. Danach unter **Actions** den Workflow «GitHub Pages» einmal mit **Run workflow** starten.

Adresse danach: https://schmij03.github.io/RKE-Einkaufszentrum/

Hinweis: GitHub Pages für private Repos braucht GitHub Pro (oder Team/Enterprise). Ohne Pro muss das Repo öffentlich sein.

## Technik

Eine einzige Datei `index.html` ohne Abhängigkeiten (nur Google Fonts). Einstellungen und Bestwerte werden im Browser (localStorage) gespeichert. Die Begriffe stehen im Array `PAARE` im Skript und lassen sich dort anpassen oder erweitern.
