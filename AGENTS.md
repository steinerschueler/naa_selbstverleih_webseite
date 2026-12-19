# naa_selbstverleih_webseite

Die Webseite selbstverleih.ch unterstützt Menschen in der Schweiz, die sich über ihre eigene Firma selbst verleihen, mit Wissen, Werkzeugen und Austausch.

Ziele, Zielgruppe, Mission Statement und offene Entscheide stehen in `docs/ziele.md`.

## Prüfen

- Vor «erledigt»: `pre-commit run --all-files` und `pre-commit run --all-files --hook-stage pre-push`.

## Fallstricke

- Öffentliches Repo: vor jedem Push Eric fragen (DS-68). Die erste Veröffentlichung, Domain und Hosting entscheidet
  Eric.
- Keine Rechtsberatung: Jede rechtliche Aussage auf der Seite nennt Quelle (Gesetz und Artikel, Weisung) und Stand,
  Unsicheres ist markiert. Grund: Leser handeln danach.
- Keine echten Daten der GmbH und keine Angaben über Dritte. Profile erst nach Erics Entscheid (`docs/ziele.md`).
- Statisch und ohne fremde Quellen: Schriften, Bilder und Skripte liegen im Repo, keine Tracker, keine Cookies. Jede
  Seite trägt die CSP aus `index.html`, Stile stehen nur in `basis.css`, damit die CSP ohne `unsafe-inline` auskommt.
- Absender ist Eric in der Ich-Form, die Leser werden geduzt wie auf naville-handwerk.ch.
