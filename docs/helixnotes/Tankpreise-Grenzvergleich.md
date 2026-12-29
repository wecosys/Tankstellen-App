---
tags: [claude, projekt, tanken, artifact]
aliases: [Tankstellen-App, Tank ONO Preisvergleich]
updated: 2026-12-29
repo: wecosys/Tankstellen-App
lokal: /home/mriedel/work/Claude/Tankstellen-App
quelle: wecosys/Tankstellen-App docs/helixnotes (automatisch abgeglichen, nicht hier bearbeiten)
---

# Projekt: Tankpreise Grenzvergleich

> [!abstract] Kurzstand (2026-12-29)
> - Version 3.0.5, live unter <https://tanken.wecosys.com/>.
> - Aktualisierung um 07:00, 13:00, 19:00 Uhr über cron-job.org.
> - Token `cron-job-tankpreise` läuft am **25.10.2027** ab.
> - Das Claude-Artifact wird nur von Hand aktualisiert.

> [!info] Zugangsdaten und frühere Historie
> Schlüssel stehen bewusst nicht hier (öffentliches Repo), sondern in der handgeschriebenen Notiz [[Tankpreise-Grenzvergleich (alt)]]. Dort liegt auch die ausführliche Versionsgeschichte bis 26.10.2026.

## Zweck
Vergleicht echte Tankstellenpreise im deutsch-tschechischen Grenzgebiet (Natural 95/Super E10, Premium 98, Diesel) mit Kronen-Euro-Umrechnung, Preisverlauf und Tankrechner: Lohnt sich die Fahrt über die Grenze?

## Aufbau
| Teil | Aufgabe |
|---|---|
| `index.html` | Gesamte App (HTML, CSS, JS in einer Datei) |
| `data.json` | Aktuelle Preise und Verlauf, vom Workflow geschrieben |
| `scripts/update_prices.py` | Holt CZ (mbenzin.cz), DE (Tankerkönig), Kurs (frankfurter.dev) |
| `.github/workflows/update-prices.yml` | Führt das Skript aus und committet `data.json` |
| `BESCHREIBUNG.md` | Nutzerbeschreibung („Über diese App“) |

Fünf Regionen: Sachsen-Vogtland, Bayern-Oberfranken, Sachsen-Erzgebirge, Sachsen-Dresden/Osterzgebirge, Sachsen-Oberlausitz.

Zwei Ausgaben: die Webseite (GitHub Pages, liest `data.json`) und das [Claude-Artifact](https://claude.ai/code/artifact/4c8f92f3-19a7-4b8f-ae60-539e67f26820) (liest das Dokument `prices/latest` seiner Datenbank).

## Installation & Einrichtung
1. Repo klonen.
2. `pip install -r scripts/requirements.txt`
3. Actions-Secrets setzen: `TANKERKOENIG_API_KEY`, `MBENZIN_API_KEY`.
4. GitHub Pages: Branch `main`, Root; `CNAME` = `tanken.wecosys.com`, DNS-CNAME bei IONOS auf `wecosys.github.io`.
5. cron-job.org einrichten (siehe Konfiguration).

## Bedienung
- Region wählen, oder per PLZ bzw. „Standort verwenden“ automatisch bestimmen lassen.
- Kraftstoff wählen; Stationen sind nach Preis sortiert, jede hat einen Google-Maps-Link.
- Tankrechner: CZ- und DE-Station, Menge, Entfernung und Verbrauch. Die Ampel zeigt rot (kein Vorteil), gelb (unter 10 €) oder grün.
- „veraltet“-Hinweis: eine Seite wurde seit mehr als 36 Stunden nicht aktualisiert.

## Konfiguration
**cron-job.org** (`0 7,13,19 * * *`, Europe/Berlin):
- `POST https://api.github.com/repos/wecosys/Tankstellen-App/actions/workflows/update-prices.yml/dispatches`
- Header: `Authorization: Bearer <Token>`, `Accept: application/vnd.github+json`, `X-GitHub-Api-Version: 2022-11-28`, `Content-Type: application/json`
- Body: `{"ref":"main"}`, Erfolg = HTTP 204
- Token: Fine-grained, nur dieses Repo, *Actions: Read and write*. E-Mail bei Fehlschlag ist aktiviert.

**mbenzin.cz:** Zugangsschlüssel im Header `X-Mbenzin-Klic`, Limit 60 Seiten pro Stunde, Quelle muss sichtbar verlinkt sein.

## Deployment
Push auf `main` veröffentlicht die Seite über GitHub Pages. Release: Version in `index.html` (Badge und Footer) und `README.md`, Eintrag in `CHANGELOG.md`, Tag, GitHub-Release, danach das Artifact nachziehen.

## Bekannte Probleme und Entscheidungen
- **Keine erfundenen Daten.** Lücken bleiben Lücken (z. B. CZ am 24./25.10.2026).
- **Kein GitHub-Cron:** zu unpünktlich; einziger Auslöser ist cron-job.org.
- **mbenzin.cz kann sein Markup ändern.** Bei leeren CZ-Daten zuerst die `DEBUG mbenzin.cz`-Zeilen im Actions-Log lesen.
- Zeitweise `403` von mbenzin.cz: Es bleiben die letzten Stationen stehen.
- Das Artifact kann nicht von GitHub aus beschrieben werden.

## Verlauf
- **29.12.2026, v3.0.5:** GitHub-Cron entfernt, Actions auf v7, Push-Kollision behoben, diese Notiz ins Repo gelegt, Artifact aktualisiert.
- **26.10.2026:** Parser-Fix nach Markup-Änderung bei mbenzin.cz; cron-job.org eingerichtet.
- **09.10.2026, v3.0.4:** Robusterer Wechselkurs-Abruf, 403-Diagnose.
- **04.10.2026, v3.0.0–3.0.3:** Ampel im Tankrechner, mbenzin.cz-Zugangsschlüssel.
