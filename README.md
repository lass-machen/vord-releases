# vord-releases

Öffentlicher **Update-Feed** für die [vord](https://github.com/lass-machen/vord)
macOS-App (Sparkle). Enthält ausschließlich Auslieferungs-Artefakte — **keinen Code**:

- `appcast.xml` — der Sparkle-Feed (EdDSA-signiert), abgefragt von der App unter
  `https://lass-machen.github.io/vord-releases/appcast.xml`.
- `*.dmg` — die notarisierten Release-Disk-Images.

Der Quellcode der App liegt im privaten Repo `lass-machen/vord`. Dieses Repo ist
bewusst öffentlich, damit Sparkle die Update-Dateien token-frei laden kann.

## Kanäle

- **stable** — Einträge ohne `<sparkle:channel>`. Jeder Nutzer.
- **beta** — Einträge mit `<sparkle:channel>beta</sparkle:channel>`. Nur Nutzer
  mit aktiviertem „Beta-Updates erhalten" (Einstellungen → Updates).

## Release-Ablauf

Siehe `docs/RELEASE.md` im Haupt-Repo (`notarize.sh` → `generate_appcast` →
`gh release`/Upload hierher).
