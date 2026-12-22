# INTNET-TS3-MUSICBOT

## Arbeitsregeln (Stand 23.12.2026)

Gilt für jede Änderung in diesem Repo. Der Block steht wortgleich in allen Repos
und wird nur zentral geändert.

- Autor und Committer: Desolic Digital Media
  <29438240+desolic-it@users.noreply.github.com>, im Klon gesetzt mit
  `git config user.name` und `git config user.email`. Commits unsigniert
  (`git config commit.gpgsign false`), Zeitzone Europe/Berlin.
- Commit-Nachricht: Betreff und Text auf Deutsch, keine weiteren Zeilen.
- Branches: `intnet/<thema>` mit sprechendem Thema, ohne Zufallsteil. Ein vom
  Inhaber oder im Auftrag genannter Branch geht vor. Nie selbst mergen. Kein
  erzwungener Push, außer der Inhaber gibt ihn frei oder ein Auftrag schreibt
  ihn vor. Auf main/master nur pushen, wenn der Inhaber es für das Repo freigibt.
- PR-Texte: Änderung, Belege, Prüfergebnis, sonst nichts. Gibt ein Auftrag den
  PR-Text vor, gilt der Auftrag.
- Pull Requests werden als Entwurf angelegt. PR-Text-Änderungen, Kommentare,
  Reviews, Releases und Tags nur auf Ansage des Inhabers.
- Commits, PR-Texte, Code und Doku enthalten nur Projektbezogenes, keine
  absoluten Pfade außerhalb des Repos.
- Projektdoku ist die Datei mit diesem Block (Websites: `.quelle/CLAUDE.md`).
  Dorthin kommt, was neben dem Code anfällt: Beschreibung, Fakten,
  Entscheidungen, Offenes, Changelog. Jede Änderung am Repo bringt ihren
  Eintrag im selben Commit mit. Fakten nur belegt, mit Quelle und Prüfdatum;
  Unbelegtes als unbelegt kennzeichnen.
- Nicht in die Doku: Zugangsdaten, personenbezogene Daten, interne Adressen,
  offene Sicherheitslücken. In öffentlichen Repos auch nichts aus privaten Repos.
- Vor jedem Push: `git fetch origin '+refs/heads/*:refs/remotes/origin/*'`,
  dann zeigt `git log --format='%an <%ae> %ad | %cn <%ce> %cd' HEAD --not --remotes`
  nur Name und Adresse oben und +0100/+0200, und keine dieser Commits trägt eine
  Signatur (`git cat-file commit <sha>` ohne Zeile `gpgsig`).

## Projekt

Container-Image und Kubernetes-Manifest für einen TeamSpeak-3-Musikbot.
Grundlage ist seit Juni 2026 [TS3AudioBot](https://github.com/Splamy/TS3AudioBot),
von 2017 bis dahin war es SinusBot. Projekt 25G524 der DESOLIC IT.
Einrichtung, Pinning und Verweis auf den Leitfaden stehen in der `README.md`.

Status: Vorlage. Digests und Prüfsummen sind Platzhalter, die vor dem ersten
Build gefüllt werden. Releases und Tags gibt es nicht. Ob eine Instanz läuft,
ist im Repo nicht belegt.

## Aufbau

| Datei | Aufgabe |
| --- | --- |
| `Dockerfile` | Stufe 1 lädt und prüft TS3AudioBot, yt-dlp und ffmpeg; Stufe 2 ist das Laufzeit-Image |
| `.env.example` | Vorlage der Build-Argumente (Versionen, Prüfsummen, Digests) |
| `config/ts3audiobot.toml.example` | Kernkonfiguration: Web, Werkzeugpfade, Datenbank |
| `config/bot.toml.example` | Verbindung des Bots: Server, Name, Passwort, Identität |
| `config/rights.toml.example` | Rechte: Admins und Standardnutzer |
| `kubernetes/ts3audiobot.yaml` | Namespace, PVC, Secret, Deployment, Service, Ingress, NetworkPolicy |
| `.gitignore`, `.dockerignore` | halten echte Konfiguration, Schlüssel und Daten aus Git und Build-Kontext |

Ablauf:

1. Build: Stufe 1 lädt die drei Pakete per HTTPS, jedes wird mit
   `sha256sum -c` geprüft. Nach Stufe 2 gehen nur `/opt/tsab` und `/opt/bin`.
2. Start: `dotnet /opt/tsab/TS3AudioBot.dll --non-interactive` als UID 1654,
   Arbeitsverzeichnis `/data`.
3. Konfiguration: Kubernetes hängt die drei TOML-Dateien einzeln und
   schreibgeschützt aus dem Secret `ts3audiobot-config` unter `/data` ein.
4. Betrieb: Datenbank im Volume `/data`, `/tmp` als `emptyDir`, übriges
   Dateisystem schreibgeschützt. Readiness und Liveness prüfen den TCP-Port.

Schnittstellen: Web-API und Oberfläche auf TCP 58913 (Service, davor Ingress mit
TLS). Ausgehend gibt die NetworkPolicy DNS (53), TeamSpeak (9987/UDP) und HTTPS
(443/TCP) frei.

## Fakten

Alle Angaben geprüft am 23.12.2026. Versionen laut Code:

| Komponente | Version | Datei |
| --- | --- | --- |
| Build-Basis | `ubuntu:24.04` | `Dockerfile` |
| Laufzeit | `mcr.microsoft.com/dotnet/runtime:8.0-noble-chiseled` | `Dockerfile` |
| TS3AudioBot | 0.13.0 | `Dockerfile`, `.env.example` |
| yt-dlp | 2025.05.22 | `Dockerfile`, `.env.example` |
| ffmpeg (BtbN) | `autobuild-2025-05-01-12-30`, `linux64-gpl` | `Dockerfile`, `.env.example` |

TS3AudioBot (Schlüssel und Verhalten nach dem Quellcode von 0.12.0):

- Lizenz ist die [OSL-3.0](https://github.com/Splamy/TS3AudioBot/blob/master/LICENSE).
- Neueste Version der [Release-Seite](https://github.com/Splamy/TS3AudioBot/releases)
  ist 0.12.0 (02.04.2021), neuester [Tag](https://github.com/Splamy/TS3AudioBot/tags)
  0.12.2 (09.04.2021). Das Paket ohne eigene Laufzeit heißt dort
  `TS3AudioBot_dotnetcore3.1.zip`.
- 0.12.0 zielt auf .NET Core 3.1 und erlaubt mit `RollForward=Major` eine
  höhere Hauptversion ([Projektdatei](https://github.com/Splamy/TS3AudioBot/blob/0.12.0/TS3AudioBot/TS3AudioBot.csproj),
  [Regeln](https://learn.microsoft.com/en-us/dotnet/core/versions/selection)).
- Unter Linux braucht der Bot ffmpeg und die Systembibliothek libopus
  ([README](https://github.com/Splamy/TS3AudioBot#linux)). Fehlt libopus, endet
  der Start mit Code 2 ([Setup.cs](https://github.com/Splamy/TS3AudioBot/blob/0.12.0/TS3AudioBot/Setup.cs)).
  Weder das Basis-Image der Laufzeit noch das `Dockerfile` bringt libopus mit.
- Schlüssel in der Kernkonfiguration: `path` unter `[tools.ffmpeg]` und
  `[tools.youtube-dl]`, `send_stats` unter `[configs]` (Vorgabe `true`). In der
  `bot.toml` startet `run = true` die Instanz mit, Vorgabe ist `false`
  ([ConfigStructs.cs](https://github.com/Splamy/TS3AudioBot/blob/0.12.0/TS3AudioBot/Config/ConfigStructs.cs)).
- Ohne Pfadangabe sucht der Bot nur an festen Orten nach `youtube-dl`, nicht im
  `PATH`. Für yt-dlp muss der Pfad daher gesetzt sein
  ([YoutubeDlHelper.cs](https://github.com/Splamy/TS3AudioBot/blob/0.12.0/TS3AudioBot/ResourceFactories/YoutubeDlHelper.cs)).
- Ein API-Token holt sich der Nutzer mit `!api token` beim Bot, die Übergabe
  läuft per Basic Auth ([Wiki](https://github.com/Splamy/TS3AudioBot/wiki/WebAPI)).

Übrige Komponenten:

- yt-dlp braucht ab 2025.11.12 für vollen YouTube-Umfang eine externe
  JavaScript-Laufzeit ([Release](https://github.com/yt-dlp/yt-dlp/releases/tag/2025.11.12));
  von Haus aus aktiv ist nur Deno ([Wiki](https://github.com/yt-dlp/yt-dlp/wiki/EJS)).
  Das Image enthält keine. Prüfsummen stehen im Release in `SHA2-256SUMS`.
- BtbN hebt die letzten 14 Tagesstände auf und den letzten Stand jedes Monats
  zwei Jahre ([README](https://github.com/BtbN/FFmpeg-Builds#release-retention-policy)).
  Der Dateiname mit `master-latest` gehört zum Release `latest`, datierte
  Releases tragen den Revisionsstand im Namen ([Releases](https://github.com/BtbN/FFmpeg-Builds/releases)).
- Chiseled-Images haben weder Shell noch Paketverwaltung
  ([Doku](https://github.com/dotnet/dotnet-docker/blob/main/documentation/ubuntu-chiseled.md))
  und ohne Zusatz `-extra` kein ICU ([Doku](https://learn.microsoft.com/en-us/dotnet/core/docker/container-images)).
  Der Nutzer `app` hat UID und GID 1654 ([Blog](https://devblogs.microsoft.com/dotnet/securing-containers-with-rootless/)).
- Per `subPath` eingehängte Secrets werden im laufenden Container nicht
  aktualisiert ([Doku](https://kubernetes.io/docs/concepts/configuration/secret/)).
  Nach einer Änderung am Secret den Pod neu starten.

## Entscheidungen

Aus dem Umbau vom 11.06.2026 (`39dc1b6`: Commit-Text, Kommentare, `SECURITY.md`):

- TS3AudioBot statt SinusBot: quelloffen, prüfbar, ohne Lizenzabfrage beim
  Hersteller, ohne grafischen Client samt Xvfb und x11vnc.
- Zwei Build-Stufen und Chiseled-Laufzeit: Build-Werkzeuge, Shell und
  Paketverwaltung fehlen im fertigen Image.
- Feste Versionen, Prüfsummen und Digests: nachvollziehbare Builds. Mit
  Platzhaltern scheitert der Build absichtlich.
- Keine Aktualisierung zur Laufzeit: Der Start lädt keinen Code nach. Neue
  Versionen kommen nur über einen neuen Image-Build.
- Konfiguration und Geheimnisse nie im Image, nur aus dem Secret.
- Kein `HEALTHCHECK`: Im Image fehlt die Shell, deshalb prüft Kubernetes.
- `Recreate` statt rollierendem Wechsel: Nur ein Pod schreibt auf das Volume.
- `fsGroup` statt Start als root mit `chown`.
- PVC statt `hostPath` (Trennung vom Node, Verschlüsselung möglich), Ingress mit
  TLS statt `hostPort` (keine Anmeldung im Klartext).

Für das spätere Entfernen von `SECURITY.md` (`52e87f3`) und `DATENSCHUTZ.md`
(`10c1923`) ist der Grund nicht belegt.

## Gleichlauf

- Versionen und Prüfsummen: `ARG`-Zeilen im `Dockerfile` und `.env.example`.
- Digests: `FROM`-Zeilen im `Dockerfile` und `.env.example` (dort ohne Wirkung,
  es gibt kein `ARG`); die Tags dazu auch in den Pinning-Befehlen der README.
- TS3AudioBot-Version und .NET-Tag im `Dockerfile` (README, Versionskopplung).
- Port 58913: `Dockerfile`, `config/ts3audiobot.toml.example`, Manifest
  (Container, Service, Ingress, NetworkPolicy).
- UID 1654: `Dockerfile` und `securityContext` im Manifest.
- `/opt/bin` und `/data`: `Dockerfile`, Konfigurationsvorlagen, `volumeMounts`.
- TeamSpeak-Port: `address` in der `bot.toml` und Freigabe in der NetworkPolicy.

## Prüfen

- Tests und CI gibt es im Repo nicht.
- Offene Platzhalter: `grep -rn REPLACE_WITH_ Dockerfile .env.example config kubernetes`
- TOML-Syntax (ab Python 3.11):
  `python3 -c "import glob,tomllib; [tomllib.load(open(f,'rb')) for f in glob.glob('config/*.example')]"`
- Image: Build nach README; die Prüfsummen kontrolliert der Build selbst.
  Leerzeilen vorher aus der `.env` entfernen, sonst bricht der Befehl ab.
- Manifest, mit erreichbarem Cluster:
  `kubectl apply --dry-run=client -f kubernetes/ts3audiobot.yaml`

## Offen

- Platzhalter füllen: Digests, Prüfsummen, Image-Digest im Manifest, Admin-UID.
- Versionen anpassen: Unter den URLs im `Dockerfile` sind TS3AudioBot 0.13.0 und
  der ffmpeg-Stand nicht abrufbar (404, 23.12.2026).
- Vorlagen mit den Dateien abgleichen, die die gewählte Version erzeugt; so
  verlangen es die Kommentare der Vorlagen, auch für den Statistikschlüssel.
- Im Manifest: Secret nur mit Kommentaren, `storageClassName` auskommentiert.
- README und `Dockerfile` nennen für TS3AudioBot die Lizenz MIT, es ist OSL-3.0.
- `SECURITY.md` ist noch unausgefüllter Vorlagentext.
- Offene Pull Requests: keine (23.12.2026).

## Changelog

- 23.12.2026: Projektdoku und Arbeitsregeln angelegt.
- 17.11.2026: `DATENSCHUTZ.md` samt Verweisen entfernt (`10c1923` vom
  14.11.2026, Merge `2216e51`).
- 28.10.2026: Projekt heißt INTNET-TS3-MUSICBOT statt TS3-MUSIKBOT (`d29d2a7`).
  `SECURITY.md` als Vorlagentext neu angelegt (`09dc79e`).
- 11.06.2026: Umbau von SinusBot auf TS3AudioBot 0.13.0: neues Image,
  Deployment statt ReplicationController, Konfigurationsvorlagen, `SECURITY.md`
  und `DATENSCHUTZ.md` neu, `entrypoint.sh` entfallen (`39dc1b6`). `SECURITY.md`
  wieder entfernt, Pinning-Anleitung in der README (`52e87f3`). README verweist
  auf den neuen Leitfaden (`c85a5b2`, `1474ef0`).
- 09.07.2017, V19.4: erste Fassung mit SinusBot (Beta), TeamSpeak-Client
  3.0.19.4 und youtube-dl auf `ubuntu:yakkety`, Port 8087, ReplicationController
  mit `hostPort` und `hostPath` (`c5c728f`). `LICENSE` (MIT) wieder entfernt
  (`862aa1d`), Versionen in der README (`e3ad3a8`).
