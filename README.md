# vord-releases

Öffentliches Artefakt-Repository für vord. Der Quellcode liegt im privaten
Repository `lass-machen/vord`; hier liegen ausschließlich veröffentlichte Builds
und die tokenfrei erreichbaren Update-Feeds.

## macOS-Kanäle

| Kanal | Versions-Tag | Stabiler Sparkle-Feed |
|---|---|---|
| Beta | `vord-Beta-<version>` | [`appcast-beta.xml`](https://github.com/lass-machen/vord-releases/releases/download/appcast-beta/appcast-beta.xml) |
| Live | `vord-<version>` | [`appcast-live.xml`](https://github.com/lass-machen/vord-releases/releases/download/appcast-live/appcast-live.xml) |

Jeder Versions-Tag enthält genau das notarisierte und EdDSA-signierte DMG
dieses Builds. Versions-Tags und ihre Artefakte sind unveränderlich; Korrekturen
werden immer als höhere Version veröffentlicht.

Die beiden `appcast-*`-Releases sind dagegen stabile Anker. Nur ihr jeweiliges
XML-Asset wird von der Release-Pipeline kontrolliert mit dem neuesten Feed
ersetzt. Deshalb bleibt GitHubs Release-Immutability für dieses Repository
deaktiviert. Das erlaubt keine Wiederverwendung versionierter Tags.

## Apple-Signing

Historische Builds bleiben unverändert mit Tiamat UG (`4ZAF6LFKP9`) signiert.
Neue Builds ab dem M&R-Cutover verwenden M&R Technologies UG
(`JWMAN3JQW9`). Der bestehende Sparkle-EdDSA-Schlüssel bleibt erhalten, damit
installierte Versionen den Zertifikatswechsel als vertrauenswürdiges Update
akzeptieren.

Appcasts werden erst nach Signatur-, Notarisierungs-, Gatekeeper- und
End-to-End-Prüfung des unveröffentlichten Builds aktualisiert. Manuelle Uploads
oder Änderungen an vorhandenen Versions-Releases sind nicht Teil des Ablaufs.

## Weitere Artefakte

Signierte Android-Artefakte verwenden eigene versionierte Tags in diesem
Repository. Auch diese Tags werden nicht überschrieben. Der verbindliche
Release-Ablauf steht in `docs/RELEASE.md` und `docs/ANDROID-DEPLOY.md` im
privaten Haupt-Repository.
