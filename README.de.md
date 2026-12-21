# Open PAM Vault Adapter

**Sprache:** [English](README.md)

## Was ist Open PAM Vault Adapter?

Der Open PAM Vault Adapter soll eine unabhängig veröffentlichbare Bibliothek
zur Ausstellung, Rotation und zum Widerruf privilegierter Geheimnisse über
HashiCorp Vault werden. Open PAM genehmigt privilegierten Zugang (`AccessGrant`)
und bestimmt Sollzustand, Freigaben, Übernahme und Verifikation; der Adapter
soll den produktunabhängigen Zielvertrag für Credential-Ziele implementieren,
ohne eigene Runtime, Datenbank oder Secret-Lager und ohne Änderungen am Kern.
Er adressiert Vault als Credential-Dienst für lease-basierte dynamische
Geheimnisse über freigegebene Mounts und Rollen; die Verwaltung von Engines,
Rollen, Policies und Namespaces ist nicht Gegenstand.

## Was kann ich heute tun?

Regeln dieser Sektion: ehrlicher Ist-Stand — was **jetzt** läuft, nicht was
geplant ist. Keine Erfolgsmeldung ohne lauffähigen Beleg.

Aktueller Stand: Das Lastenheft ist als Draft vorhanden; Adapter-Code,
ausgefüllte Technik- und Architektursichten sowie ADRs fehlen noch. Vorhanden
sind die Harness-Kommandos:

- `make help` listet die vorhandenen Make-Targets.
- `make baseline-verify` prüft die vendored Baseline `v7.2.0` netzlos auf
  Integrität und Vollständigkeit.
- `make environment-check` prüft die deklarierten Host-Werkzeuge gegen
  `tools/harness/environment-inventory.txt`.
- `make docs-check-host` prüft Doku-Referenzen, sobald `d-check` durch
  `make dcheck-fetch` bereitgestellt wurde.

## Warum Open PAM Vault Adapter?

Vault vergibt dynamische Geheimnisse mit Lease, Ablauf und Widerruf; bereits
kopierte Geheimniswerte können dadurch nicht zurückgerufen werden. Dieser
Adapter soll genau die genehmigten Mounts, Rollen, Laufzeiten und
Nutzungshäufigkeiten durchsetzen, ohne Geheimniswerte zu speichern oder zu
protokollieren. Fehlender Durchsetzungsnachweis führt zur Verweigerung der
Ausstellung, und nicht verifizierbarer Widerruf wird als verbleibende Exposition
statt als vollständiger Widerruf gemeldet.

## Kerngedanke

Open PAM bleibt führend für Genehmigung, Sollzustand und Verifikation; der
Adapter setzt ausschließlich die freigegebene Zielvorgabe um. Geheimnisse werden
über ihre Lease und eine feste Referenz zum `AccessGrant` zugeordnet; Open PAM
erhält nur Referenz und nicht-geheime Metadaten, niemals den Geheimniswert.

## Was macht es vertrauenswürdig?

- **Prozess:** [`AGENTS.md`](AGENTS.md) (Hard Rules), [`harness/README.md`](harness/README.md) (Source Precedence, Gates).
- **Verträge:** [`spec/lastenheft.md`](spec/lastenheft.md) (`LH-*`-IDs mit Akzeptanzkriterien); die technischen und architektonischen Sichten liegen in [`spec/specification.md`](spec/specification.md) und [`spec/architecture.md`](spec/architecture.md).
- **Gates:** `make baseline-verify` (Baseline-Integrität), `make environment-check` (Host-Werkzeuge), `make docs-check-host` (Doku-Referenzen) und `make gates` (Gesamtlauf); die Targets und ihre Voraussetzungen zeigt `make help`.
- **Auditierbarkeit:** Entscheidungen in `docs/plan/adr/`, Planung in `docs/plan/planning/`.
