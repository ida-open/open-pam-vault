# Lastenheft — Open PAM Vault Adapter

**Version:** 0.1.0

**Status:** Draft

**Datum:** 2026-12-19

<!--
**Version:** 0.1.0 (`Major.Minor.Patch`). Ab `Accepted` ist der Bump der
Fußabdruck des Change Requests; **welche Stelle** steigt, deklariert dein Repo
in `harness/conventions.md`.
-->

<!--
**Status:** Draft | In Review | Accepted — gilt dem **Dokument**, nicht der
einzelnen Anforderung. Vor `Accepted` frei änderbar, ohne Change Request, ohne
Historie-Zeile; ab `Accepted` ist jede Änderung eine Vertragsänderung.
-->

## 1. Zweck und Geltungsbereich

Open PAM Vault Adapter ist eine unabhängig veröffentlichbare Bibliothek zur Ausstellung, Rotation
und zum Widerruf privilegierter Geheimnisse über HashiCorp Vault. Open PAM genehmigt
privilegierten Zugang (AccessGrant) und bestimmt Sollzustand, Freigaben, Übernahme und
Verifikation; der Adapter setzt ausschließlich die freigegebene Zielvorgabe um und implementiert
den produktunabhängigen Zielvertrag des Open-PAM-Frameworks für Credential-Ziele. Keine eigene
Runtime, keine eigene Datenbank, keine Änderungen am Kern.

Der Adapter adressiert Vault **als Credential-Dienst**: Er fordert Geheimnisse über freigegebene
Mounts und Rollen an, übergibt sie außerhalb des Frameworks (Open PAM speichert nur Referenzen
und nicht-geheime Metadaten), erneuert und widerruft sie. Die Verwaltung von Vault selbst
(Engines, Rollen, Policies, Namespaces) ist nicht Gegenstand.

Bezugsgrundlage: <https://github.com/ida-open/open-pam> (Requirements Specification des
Open-PAM-Frameworks: Approve/Derive/Apply/Verify, Widerruf mit getrennter Behandlung von
Rechten, Credentials und Sessions, verbleibende Exposition, Bestandsaufnahme und Drift). Die
Port-Verträge des Frameworks stehen noch aus; dieses Lastenheft formuliert die Zielvorgaben
deshalb produktneutral, die Port-Signaturen pinnt die Specification.

**Geltungsbereich im Ziel:**

- Ein Vault (Instanz, einschließlich eines Namespace bei Enterprise-Installationen) je
  Zielbindung; die Positivliste der Mounts und Rollen ist Bestandteil der Bindung.
- Ein Vault ist kein Open-PAM-Mandant; die Mandanten der Open-PAM-Installation gehören zu deren
  Datenhaltung, welchen ein Auftrag meint, trägt der Aufruf.
- Statische Secrets außerhalb der freigegebenen Mounts sind Fremdbestand und unberührt.

## 2. Stakeholder

| Stakeholder            | Erwartung                                           |
| ---------------------- | --------------------------------------------------- |
| Maintainer             | Unabhängige Releases                                |
| PAM-Betreiber          | Sichere, überprüfbare Ausstellung und Widerruf      |
| Vault-Administrator    | Delegierte Rechte und geschützte Mounts             |
| Informationssicherheit | Least Privilege, harter Ablauf, kein Secret in Logs |
| Auditoren              | Nachvollziehbare Entscheidungen ohne Geheimnisse    |

## 3. Funktionale Anforderungen

<!--
Regeln dieser Sektion: ID-Schema `LH-FA-<NN>`. Jede Anforderung trägt drei
Pfade — Happy · Boundary · Negative — plus Out-of-Scope. Eine Anforderung,
deren Bedarf ersatzlos entfällt, wird nicht gelöscht, sondern trägt den
Vermerk *zurückgezogen* im Titel; die Nummer bleibt vergeben.
-->

### LH-FA-01 — Einbindung als Credential-Ziel

**Beschreibung:** Der Adapter implementiert den Credential-Zielvertrag des Open-PAM-Frameworks ohne
Änderungen am Kern; das Framework stellt das Testkit und simulierte Ziele als
Nachweisgegenstand, der Adapter das produktkonforme Gegenstück.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine kompatible Komposition. Wenn: ein Ziel registriert wird. Dann: ist
  der Zieltyp `vault` verfügbar.
- **Boundary:** Gegeben: Mehrere Zielbindungen auf verschiedene Vaults oder Namespaces. Wenn:
  Aufträge ausgeführt werden. Dann: bleiben Sitzungen und Bestände getrennt.
- **Negative:** Gegeben: Eine nicht erreichbare oder inkompatible Vault-API. Wenn: die Bindung
  geprüft wird. Dann: wird der Adapter nicht freigegeben.

**Out-of-Scope:** Kernänderungen; instanzübergreifende Aufträge.

### LH-FA-02 — Betreiberbindung, Vault und Zugang

**Beschreibung:** Zugriffe erfolgen ausschließlich über freigegebene Gegenstellen und delegierte
technische Rechte. Die Zielbindung nennt die Vault-Adresse, den Namespace und die technische
Identität (Authentisierung über eine eigene Rolle mit minimaler Policy); Zugangsdaten kommen
ausschließlich über den Secret-Port des Frameworks, nie aus Quelltext oder Repository.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine gültige Bindung. Wenn: ein Auftrag ausgeführt wird. Dann: wird nur
  der gebundene Vault im gebundenen Namespace angesprochen.
- **Boundary:** Gegeben: Ein ablaufendes Token der technischen Identität. Wenn: es erneuert wird.
  Dann: erfolgt die Erneuerung allein bei der gebundenen Gegenstelle.
- **Negative:** Gegeben: Ungültige oder abgelaufene Zugangsdaten. Wenn: ein Schreiben verlangt wird
  (Ausstellung, Erneuerung, Widerruf). Dann: findet keine dieser Wirkungen statt.

**Out-of-Scope:** Verwaltung der Vault-Administratoren; Anlage von Rollen, Policies und
Authentisierungsmethoden in Vault.

### LH-FA-03 — Abbildungsprüfung

**Beschreibung:** Nicht unterstützte Mounts, Rollen und Begrenzungen werden vor Ausführung
abgelehnt; eine Vorgabe wird nie abgeschwächt, um ausführbar zu werden. Insbesondere gilt: Kann das
Ziel eine geforderte Begrenzung (etwa eine harte Laufzeitbegrenzung) nicht nachweislich
durchsetzen, wird die Ausstellung verweigert.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine unterstützte Ausstellungsvorgabe. Wenn: die Abbildungsprüfung des
  Zielvertrags aufgerufen wird. Dann: wird sie ohne Netzwerk geprüft.
- **Boundary:** Gegeben: Eine Vorgabe mit engerer Begrenzung als die Rollenvorgabe. Wenn: sie geprüft
  wird. Dann: wird die engere Begrenzung übernommen, nie die weitere.
- **Negative:** Gegeben: Ein Mount oder eine Rolle außerhalb der Positivliste. Wenn: die Vorgabe
  geprüft wird. Dann: wird sie mit Feldpfad abgewiesen.

**Out-of-Scope:** beliebige Vault-Pfade; Anpassung der Rollenkonfiguration im Ziel.

### LH-FA-04 — Istzustand und Lease-Identifikation

**Beschreibung:** Verwaltete Geheimnisse werden eindeutig identifiziert; Wiederverwendung von Namen
darf keine fremden Geheimnisse übernehmen. Stabile Kennung ist die Lease des Geheimnisses;
Mount und Rolle sind Abgleichsmerkmale, nicht Identität. Open PAM speichert von einem Geheimnis nur
Referenz und nicht-geheime Metadaten, nie den Geheimniswert.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein verwaltetes Geheimnis. Wenn: der Istzustand gelesen wird. Dann: werden
  Kennung, Zustand (gültig, erneuert, abgelaufen, widerrufen) und Differenzen geliefert.
- **Boundary:** Gegeben: Ein abgelaufenes Geheimnis. Wenn: der Istzustand gelesen wird. Dann: wird es
  als abgelaufen, nicht als widerrufen oder fehlgeschlagen gemeldet.
- **Negative:** Gegeben: Mehrdeutige Treffer im Vorab-Abgleich. Wenn: geschrieben werden soll. Dann:
  findet kein Schreiben statt.

**Out-of-Scope:** automatische Übernahmeentscheidung; Speicherung von Geheimniswerten im
Framework.

### LH-FA-05 — Ausstellung

**Beschreibung:** Der Adapter fordert Geheimnisse über freigegebene Mounts und Rollen gemäß
genehmigter Vorgabe an und übernimmt die Begrenzungen (Laufzeit, Nutzungshäufigkeit) aus dem
Genehmigungsfenster, nie darüber hinaus. Der Geheimniswert verlässt den Adapter ausschließlich
auf dem vorgesehenen Weg an den Berechtigten.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein genehmigter Ausstellungsauftrag. Wenn: er ausgeführt wird. Dann: wird
  das Geheimnis mit den begrenzten Werten ausgestellt und der Zielzustand lesbar.
- **Boundary:** Gegeben: Eine Wiederholung desselben Auftrags (etwa nach unbekanntem Ausgang).
  Wenn: er erneut ausgeführt wird. Dann: wird vor der erneuten Ausstellung abgeglichen und kein
  zweites Geheimnis ohne Abgleich ausgestellt.
- **Negative:** Gegeben: Eine abgelehnte oder widerrufene Genehmigung. Wenn: die Ausstellung
  ansteht. Dann: wird kein Geheimnis ausgestellt.

**Out-of-Scope:** Aushändigung des Geheimnisses an andere als den Berechtigten; Protokollierung des
Geheimniswerts.

### LH-FA-06 — Rotation und Erneuerung

**Beschreibung:** Der Adapter erneuert verwaltete Geheimnisse innerhalb des genehmigten Fensters
und stellt bei Rotation neue Geheimnisse aus, soweit die Genehmigung das vorsieht; die Rotation
erfolgt über die Schnittstelle des Zieles, nicht durch lokale Speicherung.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein verwaltetes, gültiges Geheimnis im genehmigten Fenster. Wenn: die
  Erneuerung verlangt wird. Dann: wird die Laufzeit verlängert und der Zielzustand gelesen.
- **Boundary:** Gegeben: Eine Erneuerung über das Genehmigungsfenster hinaus. Wenn: sie verlangt
  wird. Dann: wird sie abgewiesen.
- **Negative:** Gegeben: Ein Widerruf liegt vor. Wenn: eine Erneuerung verlangt wird. Dann: wird kein
  neues Geheimnis auf derselben Genehmigung ausgestellt.

**Out-of-Scope:** Rotation von Root-Geheimnissen des Ziels; statische Secrets ohne
Rotationsfähigkeit des Zieles.

### LH-FA-07 — Widerruf und verbleibende Exposition

**Beschreibung:** Der Adapter widerruft verwaltete Geheimnisse gemäß Auftrag und meldet, was nicht
verifiziert rücknehmbar ist, als verbleibende Exposition. Bereits kopierte oder übergebene
Geheimniswerte kann weder das Framework noch der Adapter zurückrufen; das wird nicht als
vollständiger Widerruf gemeldet.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein verwaltetes Geheimnis. Wenn: der Widerruf verlangt wird. Dann: wird
  die Lease widerrufen und der Zielzustand gelesen.
- **Boundary:** Gegeben: Ein bereits abgelaufenes Geheimnis. Wenn: der Widerruf verlangt wird. Dann:
  wird der Endzustand bestätigt und kein unnötiger Schreibzugriff ausgeführt.
- **Negative:** Gegeben: Ein Widerruf bleibt ohne verifizierbaren Endzustand. Wenn: er gemeldet wird.
  Dann: wird verbleibende Exposition statt vollständigen Widerrufs gemeldet.

**Out-of-Scope:** Rückruf bereits kopierter Geheimniswerte; Widerruf von Rechten und Sitzungen
(anderen Zielverträgen des Frameworks zugeordnet).

### LH-FA-08 — Zeitliche Begrenzung und Durchsetzungsnachweis

**Beschreibung:** Der Adapter weist je Ziel und Mount nach, dass die geforderten Begrenzungen
(Laufzeit, Nutzungshäufigkeit) im Ziel durchgesetzt werden; ohne diesen Nachweis wird keine
Ausstellung begonnen. Ein Ablauf im Ziel ist ein wirksames Ende des Zugriffs, soweit der
Berechtigte den Geheimniswert nicht bereits kopiert hat; auch das wird als getrennte Aussage
ausgewiesen.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein Mount mit nachgewiesener Durchsetzung. Wenn: die Eignung geprüft
  wird. Dann: ist die Ausstellung für den genehmigten Umfang freigegeben.
- **Boundary:** Gegeben: Die Durchsetzungsvoraussetzung entfällt zwischenzeitlich. Wenn: der
  Zustand verarbeitet wird. Dann: wird die Eignung neu bewertet und die Ausstellung gesperrt.
- **Negative:** Gegeben: Ein Ziel ohne nachweisliche Durchsetzung der geforderten Begrenzung. Wenn:
  eine Ausstellung angefragt wird. Dann: wird die Anfrage verweigert, nicht abgeschwächt.

**Out-of-Scope:** aktive Erreichbarkeitstests; Nachweis über die Wirkung kopierter
Geheimniswerte im Ziel.

### LH-FA-09 — Bestandsaufnahme und Drift

**Beschreibung:** Der lesbare Bestand verwalteter Geheimnisse im zugesagten Umfang wird vollständig
und ohne Schreibzugriff erfasst; verwaiste und abgelaufene Geheimnisse werden erkannt, fremde
Leasen gemeldet, fremde Mounts und Rollen nicht verändert.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Mehrere verwaltete Geheimnisse. Wenn: der Bestand aufgezogen wird. Dann:
  werden alle Geheimnisse im Umfang mit Zustand geliefert.
- **Boundary:** Gegeben: Ein unvollständiger Inventarlauf. Wenn: er ausgewertet wird. Dann: werden
  fehlende Geheimnisse nicht als widerrufen gewertet.
- **Negative:** Gegeben: Eine abgeschnittene Antwort. Wenn: sie erkannt wird. Dann: wird sie nicht als
  vollständig ausgegeben.

**Out-of-Scope:** Inventarisierung nicht lesbarer Zielbereiche; Lesen von Geheimniswerten im
Bestandslauf.

### LH-FA-10 — Sichere Auftragsausführung

**Beschreibung:** Jeder Schreibschritt (Ausstellung, Erneuerung, Widerruf) respektiert die Freigabe
und Sperren der Auftragsführung; Teilwirkung, unbekannter Ausgang und Wiederholung werden
kontrolliert behandelt.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein freigegebener Auftrag. Wenn: ein Schreibschritt ansteht. Dann: wird
  die Freigabe und Zielbindung vor dem Schreiben geprüft.
- **Boundary:** Gegeben: STOP nach Teilerfolg. Wenn: die Verarbeitung unterbrochen wird. Dann: werden
  keine weiteren Schreibzugriffe ausgeführt.
- **Negative:** Gegeben: Ein unbekannter Ausgang (Timeout nach dem Schreiben). Wenn: er eintritt.
  Dann: führt er nicht zu blindem Wiederholen.

**Out-of-Scope:** eigene Auftragswarteschlange; instanzübergreifende Atomarität.

### LH-FA-11 — Fehler, Ratenlimits und Schutzgrenzen

**Beschreibung:** Fehler werden vertragsgemäß klassifiziert; geschützte und fremde Objekte bleiben
unberührt. Vault-Fehler und Ratenbegrenzungen (etwa Status 429 mit Reset-Angabe) werden auf die
Fehlercodes des Vertrags abgebildet, ohne Secrets oder interne Angaben weiterzugeben; eine
Ratenbegrenzung wirkt als vorübergehender Fehler, nie als stiller Verlust.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein Vault-Fehler. Wenn: eine Antwort ausgewertet wird. Dann: wird ein
  bereinigter Vertragsfehler geliefert.
- **Boundary:** Gegeben: Eine Ratenbegrenzung mitten im Auftrag. Wenn: sie eintritt. Dann: wird der
  Auftrag als vorübergehend fehlerhaft geführt und nicht still abgeschlossen.
- **Negative:** Gegeben: Ein Timeout nach dem Schreiben. Wenn: es eintritt. Dann: wird es als
  unbekannter Ausgang behandelt.

**Out-of-Scope:** eigene Freigabe- oder Lebenszykluslogik; eigene Ratenlimit-Strategie.

### LH-FA-12 — Eigentumsnachweis und Referenzen

**Beschreibung:** Der Adapter kennzeichnet verwaltete Geheimnisse über die bei der Ausstellung
 lesbaren Metadaten des Geheimnisses (Kandidat: das Metadatenfeld der Ausstellungsantwort und die
 aus Mount und Rolle gebildete Referenz; Leasen selbst tragen keine frei belegbaren Metadaten; die
 Festlegung ist in der Specification zu pinnen) und liefert dem Framework ausschließlich Referenz
 und nicht-geheime
Metadaten, damit Eigentumsnachweis und freigegebener Änderungsumfang getrennt geprüft werden
können.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein verwaltetes Geheimnis. Wenn: es ausgestellt wird. Dann: trägt es die
  Eigentums-Merkmale.
- **Boundary:** Gegeben: Ein Geheimnis ohne Merkmale auf gleichem Pfad. Wenn: der Vorab-Abgleich
  läuft. Dann: wird es als fremd behandelt.
- **Negative:** Gegeben: Widersprüchliche oder fremde Merkmale. Wenn: sie gelesen werden. Dann: führt
  das Schreiben nicht zur Übernahme.

**Out-of-Scope:** beliebige, vom Kunden frei konfigurierbare Metadatenfelder im Ziel; Speicherung
von Geheimniswerten im Framework.

## 4. Nichtfunktionale Anforderungen und Randbedingungen

### LH-QA-01 — Sicherheit

**Anforderung:** TLS mit Hostprüfung; eigene technische Identität mit minimaler Policy; keine
globalen Root-Zugangsdaten.

**Nachweis:** Negativtests für Zertifikat, fremde Gegenstelle und geschützte Objekte.

### LH-QA-02 — Mandantentrennung

**Anforderung:** Keine gemeinsam genutzten Sitzungen oder personenbezogenen Logs.

**Nachweis:** Zwei Bindungen und Logprüfung.

### LH-QA-03 — Ressourcenlimits

**Anforderung:** Begrenzte Antwortgrößen, Laufzeiten und Bestände; Ratenlimits des Zieles werden
respektiert und gemeldet.

**Nachweis:** Grenztests mit Ratenlimit-Antworten; konkrete Abnahmewerte vor Freigabe festlegen.

### LH-QA-04 — Vertragskompatibilität

**Anforderung:** Öffentliche API und Credential-Ziel-Contract-Testkit von Open PAM verwenden.

**Nachweis:** Alle anwendbaren Vertrags- und Isolationsfälle bestehen.

### LH-QA-05 — Reale Integrationstests

**Anforderung:** Reproduzierbare Vault-Testinstanz mit synthetischen Rollen und Mounts; Ausstellung,
Erneuerung, Ablauf, Widerruf, Drift und Wiederholung gegen die echte Instanz prüfen.

**Nachweis:** E2E-Lauf gegen gepinntes Vault-Container-Image.

### LH-QA-06 — Dokumentation

**Anforderung:** Bindung, Rechte, unterstützte Vault-Versionen, Grenzen, Durchsetzungsnachweis und
Wiederanlauf dokumentieren.

**Nachweis:** Integration anhand Anleitung nachvollziehen.

### LH-QA-07 — Redaction und Bedrohungsregister

**Anforderung:** Kein Geheimniswert, Secret, Token oder interne Fehlermeldung des Ziels in Logs,
Audit oder Berichten (strenger als bei Rechte-Adaptern: auch der ausgegebene Geheimniswert selbst
unterliegt der Redaction); Eintrag im Bedrohungsregister der Credential-Ziele mit den Risiken von
Token-Diebstahl, kopierten Geheimnissen, Ratenlimit-Erschöpfung und fremden Leasen.

**Nachweis:** Log- und Auditprüfung; Register-Sicht.

### LH-RB-01 — Library-First

**Anforderung:** Keine eigene Runtime, Datenbank oder Kernänderung; insbesondere kein eigenes
Secret-Lager (Open PAM speichert nur Referenzen und nicht-geheime Metadaten).

**Nachweis:** Abhängigkeitsprüfung; Prüfung, dass keine Geheimniswerte persistiert werden.

### LH-RB-02 — Lizenz

**Anforderung:** MIT für eigenständigen Adapter vorgesehen; Vault-Testimage separat betreiben.

**Nachweis:** Lizenzprüfung aller Abhängigkeiten und Testimages.

### LH-RB-03 — Schnittstelle

**Anforderung:** Vault-HTTP-API (Lease-basierte dynamische Geheimnisse) als Kandidat; Authentisierung
der technischen Identität über eine eigene Rolle; Zugangsdaten ausschließlich über den Secret-Port,
nie aus Quelltext oder Repository.

**Nachweis:** API-Vertrag und unterstützte Vault-Version vor Freigabe bestätigen.

### LH-RB-04 — Rechte im Ziel

**Anforderung:** Die technische Identität erhält nur die minimalen Rechte auf den freigegebenen
Mounts (Anfordern, Erneuern, Widerrufen), keine Verwaltungsrechte an Engines, Rollen oder Policies;
die Positivliste für Mounts, Rollen und Begrenzungen ist Bestandteil der Zielbindung; überlappende
unkoordinierte Schreibbereiche werden nicht freigegeben.

**Nachweis:** Prüfung der erteilten Policy gegen die Positivliste; Negativtest mit überhöhten
Rechten und überlappenden Bindungen.

### LH-RB-05 — Abgrenzung zu anderen Zielverträgen

**Anforderung:** Credential-Widerruf ist ein eigener Wirkungsbereich; Rechte- und Session-Ziele
gleicher Produkte unterliegen anderen Zielverträgen und Bindungen. Derselbe Vault darf gleichzeitig
Credential-Ziel und Provisionierungsziel einer Open-IAM-Komposition sein, solange beide Bindungen
nicht denselben Schreibbereich führen; die Trennung erklärt die Specification.

**Nachweis:** Doppelbindung mit getrennten Schreibbereichen im Test bestätigt, überlappende
abgewiesen.

## 5. Globale Out-of-Scope-Punkte

Verwaltung von Vault (Engines, Rollen, Policies, Namespaces, Authentisierungsmethoden), statische
Secrets ohne dynamische Lease, Root-Geheimnisse des Ziels, Speicherung und Rückruf kopierter
Geheimniswerte, Rechte- und Session-Ziele (andere Zielverträge), eigenes Secret-Lager oder
Authentisierungsdienst, aktive Erreichbarkeitstests, Benutzeroberflächen, Quelladapter.

## 6. Glossar

- **Vault:** Geheimnisdienst mit Lease-basierten dynamischen Geheimnissen.
- **Lease:** zeitlich begrenzte Ausstellungshülle eines Geheimnisses; Grundlage von Erneuerung und
  Widerruf.
- **Dynamisches Geheimnis:** bei Anforderung erzeugter, laufzeitbegrenzter Wert.
- **Mount/Rolle:** Ausstellungsort und -muster; Bestandteil der Positivliste.
- **Namespace:** Mandanten-Einheit von Enterprise-Vault-Installationen.
- **Verbleibende Exposition:** Wirkung, die nicht verifiziert rücknehmbar ist (etwa kopierte
  Geheimniswerte).
- **Positivliste:** Ausschließlich durch die Abbildung verwaltete Mounts, Rollen und Geheimnisse.

## 7. Historie

<!--
Ab Status `Accepted` ist jede Änderung an diesem Dokument eine Vertragsänderung;
sie entsteht nur aus einem Change Request. Fußabdruck pro angenommenem CR:
Version-Bump oben plus eine Zeile hier, mit dem CR unter „Verweis".
-->
