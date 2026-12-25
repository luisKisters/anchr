<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="Anchr icon"></p>

# Anchr

Eine macOS-Menüleisten-App mit einer To-do-Liste. Sie liest über die Bedienungshilfen
(Accessibility), welche App und welches Fenster vorne sind, prüft das gegen die
aktuelle Aufgabe und fragt bei Abweichung nach, statt einfach zu blocken. Wenn man
abdriftet, wird die Aufgabe nicht verteidigt, sondern kleiner und konkreter gemacht.

Früher V1-Stand: Die App läuft als lokaler Debug-Build. Es gibt noch kein Release.

## Starten

Voraussetzungen: macOS 14 oder neuer, Xcode, ein OpenRouter-API-Key in
`OPENROUTER_API_KEY` oder in `~/Library/Application Support/Anchr/openrouter-key`.
Anchr braucht die Freigabe für Bedienungshilfen.

```sh
scripts/run-app.sh     # baut Anchr.app, legt sie nach /Applications und startet sie
scripts/test.sh unit   # Tests ohne Bildschirm
```

## Dokumente

| Dokument | Inhalt |
|---|---|
| [BRAINSTORM.md](BRAINSTORM.md) | Was die Idee ist, warum, und was **nicht** V1 ist |
| [docs/plans/mvp_v1.md](docs/plans/mvp_v1.md) | Der V1-Plan: Scope, Architektur, Verification, Build-Reihenfolge |
| [design/mockups/v2/interactive.html](design/mockups/v2/interactive.html) | Die Spezifikation. Ein echter Prototyp — benutzen, nicht lesen |
| [design/mockups/v2/index.html](design/mockups/v2/index.html) | Dieselben States statisch, zum Vergleichen |

Der Prototyp ist die Spezifikation. Wenn eine geschriebene Regel und der
Prototyp sich widersprechen, gewinnt der Prototyp.
