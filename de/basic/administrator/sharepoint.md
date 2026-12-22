---
title: SharePoint
permalink: /de/basic/administrator/sharepoint.html
parent: Datenquellen
grand_parent: Administratorhandbuch
layout: default
nav_order: 1
---

# SharePoint

Diese Anleitung beschreibt, wie eine SharePoint-Dokumentbibliothek als Datenquelle angebunden wird,
optional mit Zugriffskontrolle. Mit Zugriffskontrolle bekommen Nutzer im Chat nur Inhalte aus
Dokumenten, die sie auch in SharePoint öffnen dürfen.

## Überblick

```
Einmalig (Admin):  App-Registrierung in Entra anlegen → Rechte vergeben → Datenquelle in Learn2RAG anlegen
Import:            Learn2RAG liest die Bibliothek mit einem App-Token (ohne angemeldete Person)
Chat (mit OAuth):  Nutzer meldet sich mit seinem Microsoft-Konto an
                   → bei jeder Frage prüft Learn2RAG per Microsoft Graph, welche Treffer er sehen darf
```

Es gibt **eine** App-Registrierung. Sie wird für den Import, für die Rechteprüfung und für die
Anmeldung der Nutzer im Chat verwendet.

## 1. App-Registrierung in Entra

Dafür ist eine Person mit Admin-Rechten im Microsoft-Tenant nötig: mindestens *Application
Administrator* zum Anlegen, *Privileged Role Administrator* oder *Global Administrator* für die
Administratorzustimmung.

### 1.1 App anlegen

Microsoft Entra Admin Center → *Identität* → *Anwendungen* → *App-Registrierungen* → *Neue Registrierung*

- Name: frei wählbar, z. B. `Learn2RAG`
- Unterstützte Kontotypen: **Nur Konten in diesem Organisationsverzeichnis** (Single-Tenant)
- Redirect-URI: kann hier schon eingetragen werden (siehe 1.4), sonst später

Nach dem Anlegen auf der Übersichtsseite notieren:

| Wert in Entra | Feld in Learn2RAG |
|---|---|
| Anwendungs-ID (Client) | `client_id` |
| Verzeichnis-ID (Mandant) | `tenant_id` |

### 1.2 Client-Secret anlegen

*Zertifikate & Geheimnisse* → *Clientgeheimnisse* → *Neues Clientgeheimnis*

- Den **Wert** (nicht die „Geheimnis-ID“) sofort kopieren, er wird nur einmal angezeigt. Das ist
  `client_secret`.
- Das Secret läuft ab (höchstens nach 24 Monaten). **Ablaufdatum im Kalender notieren.** Danach
  schlagen Import, Rechteprüfung und Anmeldung fehl.

### 1.3 API-Berechtigungen

*API-Berechtigungen* → *Berechtigung hinzufügen* → *Microsoft Graph*

| Berechtigung | Typ | Wofür | Nötig |
|---|---|---|---|
| `Sites.Read.All` | Anwendung | Import: Sites und Bibliotheken lesen | immer |
| `Files.Read.All` | Anwendung | Rechteprüfung: Freigaben der Dateien lesen | mit OAuth |
| `Directory.Read.All` | Anwendung | Rechteprüfung: Gruppen der Nutzer lesen | mit OAuth |
| `User.Read` | Delegiert | Anmeldung der Nutzer im Chat | mit OAuth |

Danach **„Administratorzustimmung für \<Tenant\> erteilen“** klicken. In der Spalte *Status* muss bei
allen Anwendungsberechtigungen „Gewährt für \<Tenant\>“ stehen. Ohne diese Zustimmung bekommt die App
kein Token mit diesen Rechten.

### 1.4 Redirect-URI (nur mit OAuth)

*Authentifizierung* → *Plattform hinzufügen* → *Web* → Redirect-URI:

```
<URL des Chats>/auth/oauth/callback
```

Beispiel: `https://learn2rag.example.com:9050/auth/oauth/callback`

Die URL muss exakt stimmen: Schema (`https`), Host und Port, kein Schrägstrich am Ende. Es können mehrere
Redirect-URIs eingetragen werden, z. B. zusätzlich `http://localhost:9050/auth/oauth/callback` für Tests.

## 2. IDs der SharePoint-Bibliothek ermitteln

Learn2RAG braucht die IDs der Site und der Dokumentbibliothek, nicht deren Namen. Am einfachsten geht
das mit dem [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer), einem Werkzeug von
Microsoft, das Graph-Anfragen im Browser ausführt. Mit einem Arbeitskonto anmelden, das die Site sehen
darf, die Anfragen unten in die Adresszeile eingeben (Methode `GET`) und *Abfrage ausführen* klicken.

**`site_id`:**

```
GET https://graph.microsoft.com/v1.0/sites/<tenant>.sharepoint.com:/sites/<site-name>
```

`<site-name>` steht in der Adresse der Site (`https://<tenant>.sharepoint.com/sites/<site-name>`). Aus
der Antwort das Feld `id` übernehmen. Es hat die Form
`<tenant>.sharepoint.com,<GUID>,<GUID>`.

**`document_library_id`:**

```
GET https://graph.microsoft.com/v1.0/sites/<site_id>/drives
```

Die Antwort listet alle Bibliotheken der Site. Beim Eintrag mit dem passenden `name` (Standard:
„Dokumente“ bzw. „Documents“) das Feld `id` übernehmen. Es beginnt meist mit `b!`.

**`folder_id`** (optional, nur wenn ein einzelner Ordner importiert werden soll und `folder_path` nicht
passt):

```
GET https://graph.microsoft.com/v1.0/drives/<document_library_id>/root:/<Ordner>/<Unterordner>
```

Das Feld `id` übernehmen.

## 3. Datenquelle in Learn2RAG anlegen

Admin-Oberfläche → *Datenquellen* → Bereich *Sharepoint* aufklappen

### Pflichtfelder

| Feld | Inhalt |
|---|---|
| Label | Anzeigename der Datenquelle. Erscheint im Chat bei der Anmeldung und im Hinweis „Sie sind bei „…“ nicht angemeldet“. Einen Namen wählen, den die Nutzer verstehen, z. B. „SharePoint Vertrieb“. |
| `client_id` | Anwendungs-ID (Client) aus 1.1 |
| `client_secret` | Wert des Secrets aus 1.2 |
| `tenant_id` | Verzeichnis-ID (Mandant) aus 1.1 oder die Domäne, z. B. `<tenant>.onmicrosoft.com`. Mit OAuth **nicht** `common`, `organizations` oder `consumers`, diese Werte lehnt das Formular ab. |
| `document_library_id` | ID der Bibliothek aus 2. |
| `site_id` | ID der Site aus 2., komplett mit Kommas. Mit OAuth Pflicht. |

### Optionale Felder

| Feld | Inhalt |
|---|---|
| `folder_path` | Nur diesen Ordner importieren, relativ zur Bibliothek und ohne deren Namen, getrennt mit `/`, z. B. `Richtlinien/2026`. Leer bedeutet: ganze Bibliothek. Existiert der Ordner nicht, schlägt der Import fehl. |
| `folder_id` | Alternative zu `folder_path` (siehe 2.). Hat Vorrang, wenn beide gesetzt sind. |
| `recursive` | Unterordner mit importieren. Standardmäßig angehakt. |

### Benutzerauthentifizierung

| Auswahl | Wirkung |
|---|---|
| **keine** | Alle Chat-Nutzer bekommen Inhalte aus **allen** importierten Dokumenten der Bibliothek, unabhängig von den Rechten in SharePoint. Nur verwenden, wenn alle Chat-Nutzer die ganze Bibliothek sehen dürfen. |
| **OAuth** | Nutzer melden sich im Chat mit ihrem Microsoft-Konto an und bekommen nur Inhalte aus Dokumenten, die sie in SharePoint öffnen dürfen. Ohne Anmeldung kommen aus dieser Quelle keine Inhalte. Benötigt alle Berechtigungen aus 1.3 und die Redirect-URI aus 1.4. |

### Fehlerschwelle

Anzahl aufeinanderfolgender fehlgeschlagener Importe (Standard 5). Ist sie erreicht, werden **alle**
Dokumente dieser Quelle aus dem Index gelöscht, damit keine veralteten Inhalte im Chat erscheinen. Ein
abgelaufenes Secret führt also nach einigen Importläufen dazu, dass die Quelle leer ist.

## 4. Hinweise

Die Anmeldung läuft nach einer Stunde ab. Danach kommen keine SharePoint-Inhalte mehr, der Hinweis erscheint wieder, und eine neue Anmeldung ist nötig.

### Rechte werden live geprüft, Inhalte nicht

- **Rechteänderungen** in SharePoint wirken bei der nächsten Frage, ohne neuen Import. Wird eine
  Freigabe entzogen, verschwindet das Dokument aus den Antworten.
- **Inhaltsänderungen** (neue, geänderte, gelöschte Dateien) kommen erst mit dem nächsten Import in den
  Chat.

### Welche Rechte erkannt werden

Learn2RAG erkennt Zugriff über:
- direkte Freigabe an die Person,
- Freigabe an eine Entra- oder M365-Gruppe, in der die Person (auch verschachtelt) Mitglied ist,
- Besitzer der M365-Gruppe der Site,
- Freigabe-Links für **„Bestimmte Personen“**,
- die Standardgruppe „Mitglieder von \<Site\>“ bzw. „\<Site\> Members“ bei Team-Sites mit M365-Gruppe:
  Mitglieder der M365-Gruppe sehen Dokumente, die die Rechte der Site erben.

**Nicht** erkannt werden (das Dokument bleibt für die Person gesperrt, obwohl sie es in SharePoint sehen
darf):
- Besucher der Site („Besucher von \<Site\>“),
- selbst angelegte SharePoint-Gruppen,
- eine umbenannte Mitgliedergruppe und Sites ohne M365-Gruppe,
- Freigabe-Links „Personen in \<Organisation\>“ und „Jeder mit dem Link“. Das ist Absicht: Diese Links
  bedeuten „wer den Link hat“, nicht „jeder“.

Im Zweifel ist die Prüfung also strenger als SharePoint: Es fehlt eher ein Dokument, als dass eines zu
viel angezeigt wird. Wer einer Gruppe von Personen Zugriff geben möchte, sollte in SharePoint eine
**M365- oder Entra-Gruppe** berechtigen, nicht eine SharePoint-Gruppe.

> **Ausnahme:** Bei der Mitgliedergruppe prüft Learn2RAG nur deren ID und Namen, nicht ob die M365-Gruppe
> noch Mitglied davon ist. Entfernt ein Admin die M365-Gruppe aus „Mitglieder von \<Site\>“, verlieren
> deren Mitglieder den Zugriff in SharePoint, sehen die Dokumente im Chat aber weiterhin. Die
> Mitgliedergruppe in diesem Fall nicht umbauen, sondern Rechte über eigene Gruppen steuern.

### Fehler bei der Rechteprüfung

Ist Microsoft Graph nicht erreichbar oder lehnt ab (z. B. Secret abgelaufen, Berechtigung fehlt,
Drosselung), liefert die Quelle für diese Anfrage **keine** Inhalte, und im Log der Pipeline steht eine
Warnung. Dokumente werden nie ohne Prüfung angezeigt.

### Sicherheit

- `client_secret` steht im Klartext in der Konfiguration der Pipeline (`importer_config.json` im
  Speicherordner). Den Speicherordner nur für Admins lesbar halten und nicht in Backups ablegen, die
  andere lesen können.
- Die App hat Leserechte auf alle Sites und Dateien im Tenant (siehe 1.3). Das Secret entsprechend
  schützen und bei Verdacht sofort in Entra löschen und ein neues anlegen.
- `session-secret` bzw. die Datei `session_secret` schützen (siehe [Erweiterte Konfiguration](/de/basic/Administratorhandbuch#erweiterte-konfiguration)).
