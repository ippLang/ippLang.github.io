# Hauptseite und Dev-Wiki für ippLang.github.io – Entwurf

Stand: 10.12.2026. Dieses Dokument ist der kurze Entwurf für den Ausbau der Website. Es ist nicht verbindlich für
die Sprache i++; das ist allein die Spec. Der Ordner `_docs/` wird von GitHub Pages nicht veröffentlicht.

## Zweck

Die Website bekommt neben dem Sprach-Guide ein **Dev-Wiki**. Es ist für Entwickler, die sich über das Wiki
weiterbilden und in den Compiler einarbeiten (Aussage des Besitzers). Langfristig soll es alles erklären und
eine Code-Landkarte bekommen. In diesem ersten Schritt enthält es nur einen **Architekturüberblick** und
Platzhalter für die übrigen Inhalte.

## Ziele

- Eine neue **Hauptseite** unter `/`, die zum Guide und zum Wiki führt.
- Guide und Wiki haben je einen Link zurück zur Hauptseite.
- Das Wiki hat eine fertige Seite *Architecture* und für jedes weitere Thema eine Platzhalterseite.

## Nicht-Ziele

- Inhalte des Guides ändern. Er wird nur verschoben und bekommt den Link zur Hauptseite.
- Die Platzhalter mit Inhalt füllen, insbesondere die Code-Landkarte.
- Weiterleitungen von alten Guide-Adressen (z.B. `/basics.html`); die Seite ist erst seit dem 10.12.2026 online
  (Entscheidung des Bauenden, Besitzer kann widersprechen).

## Anti-Ziele

- Das Wiki wird kein zweites verbindliches Dokument. Es erklärt und verweist für jede Regel auf Spec bzw.
  Entwurf des Referenz-Compilers. Widerspricht es ihnen, gelten Spec und Entwurf.
- Der Architekturüberblick darf nicht so wirken, als sei alles schon gebaut. Jede Stufe nennt ihren Stand.

## Rahmen

- Sprache der Website: **Englisch** (Entscheidung des Besitzers), wie der Guide.
- Statische Seiten auf GitHub Pages, ohne Build-Schritt. GitHub Pages lässt Jekyll laufen; Dateien ohne
  Front-Matter kopiert es unverändert.
- Git im Pages-Repo nur in der Shell, mit den Projekt-Hooks aus CompilerInfrastructure (lokales
  `core.hooksPath`). Arbeit auf dem Branch `dev-wiki`, Pull Request auf `main`.
- Nichts im Browser öffnen; geprüft wird mit Skripten (Links, JavaScript-Syntax) und nach dem Deployment mit
  `curl`. Kein `./gradlew test` (nur HTML).
- Vor dem Push liest ein frischer Unteragent die Wiki-Texte auf Mehrdeutigkeit und auf Abweichungen vom
  Entwurf (Abschnitt 6).

## Ansätze

| | A) HTML wie der Guide (gewählt) | B) Markdown, Jekyll baut die Seiten |
|---|---|---|
| Aussehen | Gleicher Rahmen wie der Guide: Kapitelspalte, *On this page*, Themen, Suche | Eigenes Jekyll-Gerüst mit `guide.css`, anfangs ohne Suche |
| Pflege | Handgeschriebenes HTML | Markdown, leicht zu schreiben und im PR zu lesen |
| Risiko | Mehr Tipparbeit pro Seite | Fehler beim Umwandeln erst nach dem Push sichtbar |

Das Repo-Wiki von GitHub wurde verworfen: Es liegt nicht unter ipplang.github.io und kann nicht wie der Guide
aussehen. Der Besitzer hat **A** gewählt. Für Wiki-Seiten dürfen Dateien direkt geschrieben werden;
zugeschnittene Skripte nur, wo sie Arbeit sparen (Aussage des Besitzers).

## Aufbau

```
/index.html            Hauptseite (neu)
/guide/…               der bisherige Guide, alle 21 Dateien unverändert verschoben (git mv)
/wiki/index.html       Startseite des Wikis: Zweck, wie man es liest, Seitenliste
/wiki/architecture.html  Architekturüberblick (fertig)
/wiki/<thema>.html     Platzhalter, je einer pro Thema
/wiki/layout.js        Rahmen des Wikis, angepasste Kopie von guide/layout.js
/wiki/wiki.css         nur Ergänzungen (z.B. Stand-Kennzeichen, Ablaufbild)
/_docs/…               dieser Entwurf, nicht veröffentlicht
```

- **Aussehen:** Hauptseite und Wiki binden `../guide/guide.css` bzw. `guide/guide.css` ein, damit alles gleich
  aussieht und das Thema (`localStorage`-Schlüssel `ipp-guide-theme`) überall gilt.
- **Links zur Hauptseite:** Im Guide ergänzt `guide/layout.js` in der oberen Leiste einen Link *Home* auf
  `../index.html`. Das Wiki hat denselben Link in seiner `layout.js`. Sonst ändert sich am Guide nichts.
- **Hauptseite:** kurzer Text, was i++ ist, und zwei große Verweise: *Language Guide* (für alle, die i++
  lernen) und *Developer Wiki* (für alle, die am Compiler arbeiten).

## Inhalt des Wikis

**Architecture** (fertig): Quelle ist der Entwurf des Referenz-Compilers, Abschnitt 6, Branch `ipp-reference`.
- Ablaufbild der Stufen: Quelldateien → Lexer → Präprozessor → Parser → AST → Analyzer → IR-Generator → IR (SSA)
  → Pass-Pipeline → Backend x86-64 → COFF-Schreiber → Linker → `.exe` (PE32+).
- Pro Stufe: was sie tut, warum sie so gebaut ist, ihr Java-Paket und ihr **Stand** (*built*, *partly built*,
  *skeleton*, *interfaces only*, *planned*), ermittelt aus dem Code auf `ipp-reference` mit Datum und Commit.
  *skeleton* heißt: Die Klasse existiert, ihre Methoden werfen noch `UnsupportedOperationException`. (Beim Bauen
  ergänzt, weil Präprozessor, Parser, Analyzer und IR-Generator genau so dastehen.)
- Querschnitt: `common` (Optionen, Diagnosen, Quellen), Treiber `ippc`, das Modul `generator`, Speicherlayout
  und Laufzeitmodell in Kurzform, Standardbibliothek.
- Links auf die Quellen in GitHub (Entwurf, Pakete).

**Platzhalter** (Titel, ein Satz, was die Seite später erklärt, Vermerk *Not written yet*):
Getting started (Build, Tests, Branches), Code map, Frontend (Lexer, Preprocessor, Parser, AST), Analyzer,
IR, Middle end (passes), Backend x86-64, Object files and linker, Runtime and standard library, Driver (`ippc`),
Code generator (`generator`), Testing, Contributing.

## Dem Bauenden überlassen

- Genaue Gestaltung der Hauptseite und des Ablaufbilds (Inline-SVG oder HTML-Kästen), im Stil des Guides.
- Was die Suche im Wiki durchsucht (mindestens die Überschriften der Wiki-Seiten).
- Ob die Platzhalter mit einem kleinen Skript aus einer Vorlage erzeugt werden.
- Ergänzung der `README.md` des Repos um den neuen Aufbau.
