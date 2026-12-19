# naa_selbstverleih_webseite

## Zweck

Die Webseite selbstverleih.ch unterstützt Menschen in der Schweiz, die sich über ihre eigene Firma selbst verleihen, mit Wissen, Werkzeugen und Austausch.

## Benutzung

Die Seite läuft auf <https://selbstverleih.ch>, ausgeliefert von GitHub Pages aus dem Branch `main`. Lokal reicht es,
`index.html` im Browser zu öffnen, ohne Server.

Ziele, Zielgruppe, Mission Statement und offene Entscheide: [docs/ziele.md](docs/ziele.md).

## Entwicklung

- Prüfbefehl: `pre-commit run --all-files`
- Tests: `pre-commit run --all-files --hook-stage pre-push`
- Remotes: `origin` ist das eigene Bare-Repo, `github` das öffentliche Repo
  `steinerschueler/naa_selbstverleih_webseite`. Ein Push auf `main` bei `github` veröffentlicht sofort.
- `CNAME` bindet die Domain an GitHub Pages, `_config.yml` hält die Projektdokumente aus der ausgelieferten Seite.
- DNS bei Infomaniak: vier A- und vier AAAA-Einträge auf GitHub Pages, `www` als CNAME auf `steinerschueler.github.io`,
  dazu der TXT-Eintrag `_github-pages-challenge-steinerschueler`, mit dem GitHub die Domain bestätigt. Er bleibt
  stehen, sonst verfällt die Bestätigung. Die übrigen Einträge gehören zum Postfach `kontakt@selbstverleih.ch`.
