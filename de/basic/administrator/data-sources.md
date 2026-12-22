---
layout: default
title: Datenquellen
permalink: /de/basic/administrator/data-sources.html
parent: Administratorhandbuch
nav_order: 4
has_children: true
---


## Dateisystem
Fügen Sie lokale Verzeichnisse (auf demselben PC oder Server, auf dem Learn2RAG läuft) hinzu.
Zum Beispiel: `/home/user/Documents`, `C:\Users\User\Documents`.

![configurator file source](/static/images/config-add-file-source.png)

### Unterstützte Dateitypen
* **`.docx`**
* **`.pptx`**
* **`.xlsx`**
* **`.pdf`**
* **`.txt`**
* **`.csv`**
* **`.html`**
* **`.md`**
* **`.rtf`**
* **`.odt`**
* **`.epub`**

> Pandoc wird für einige Dateitypen benötigt. Falls es nicht vorhanden ist, wird der Benutzer informiert und das System versucht, es interaktiv zu installieren. Wenn Sie die Installationsparameter, wie den Installationsort, auswählen möchten, installieren Sie Pandoc bitte vorab.

## Webseiten
Fügen Sie URLs von Webseiten hinzu.
Zum Beispiel: `https://en.wikipedia.org/wiki/Berlin`. Client-seitig durch JavaScript erzeugte Inhalte werden nicht ausgeführt oder ausgewertet.

![configurator file source](/static/images/config-add-web-source.png)

## Microsoft
Sie können eine SharePoint-Dokumentbibliothek als Dokumentenquelle hinzufügen, optional mit Zugriffskontrolle.
Die Einrichtung ist unter [SharePoint](/de/basic/administrator/sharepoint.html) beschrieben.

### Unterstützte Dateitypen
* **`.pptx`**
* **`.xlsx / .xls`**
* **`.pdf`**
* **`.txt`**
* **`.csv`**
* **`.html`**
* **`.md`**

## Drupal
Sie können Ihre Drupal-Website als Datenquelle hinzufügen.

### Unterstützter Inhalt
* Konfigurieren Sie beliebige Inhaltstypen wie ["article", "page", "blog", ...]
* Konfigurieren Sie beliebige Textfelder wie ["title", "field_body", "body"],

### Inhaltstypen
Das Feld **Inhaltstypen** legt fest, welche Arten von Drupal-Inhalten Learn2RAG importiert. Geben Sie eine kommagetrennte Liste der maschinenlesbaren Namen der Inhaltstypen ein, zum Beispiel:

```
article, page, recipe
```

Diese Namen sind nur ein Beispiel. Die richtigen Werte hängen von Ihrer Drupal-Website ab. Eine Standard-Drupal-Installation enthält `article` und `page`. Viele Websites fügen eigene Inhaltstypen hinzu, etwa `news`, `event` oder `blog_post`.

#### Inhaltstypen Ihrer Website ermitteln
**In der Drupal-Administration:**
Öffnen Sie **Struktur → Inhaltstypen** (`/admin/structure/types`). Verwenden Sie den Wert aus der Spalte **Maschinenlesbarer Name**, nicht den angezeigten Namen. Maschinenlesbare Namen sind kleingeschrieben und verwenden Unterstriche statt Leerzeichen. Der Inhaltstyp „Blog post“ hat zum Beispiel den maschinenlesbaren Namen `blog_post`.

**Über die JSON:API:**
Öffnen Sie `<Ihre Drupal-URL>/jsonapi` im Browser. Jeder Eintrag, der mit `node--` beginnt, ist ein Inhaltstyp. Der Teil nach `node--` ist der einzutragende Name. Bei `node--article` tragen Sie zum Beispiel `article` ein.

#### Hinweise
- Nur Inhalte (Nodes) können importiert werden. Taxonomie-Begriffe, Medien, Blöcke und Benutzer werden nicht unterstützt.
- Das JSON:API-Modul muss in Drupal aktiviert sein.
- Ist ein Name falsch geschrieben oder existiert nicht, schlägt der Import mit einem Zugriffsfehler fehl. Prüfen Sie in diesem Fall die maschinenlesbaren Namen.
- Learn2RAG importiert nur Inhalte, die das konfigurierte Import-Konto sehen kann. Ist ein Inhaltstyp auf bestimmte Rollen beschränkt, verwenden Sie ein Konto oder Access-Token mit der Berechtigung, ihn anzuzeigen.

### Beispiel: lokale Drupal-Testinstanz
Wenn Sie Drupal als Datenquelle ohne eigene Drupal-Website ausprobieren möchten, können Sie eine einfache Demo-Instanz betreiben. Sie steht als Docker-Compose-Setup im Configurator-Repository bereit: <https://github.com/Learn2RAG/configurator/tree/develop/drupal>. Starten Sie sie in diesem Verzeichnis mit `docker compose up -d`.

Fügen Sie anschließend in Learn2RAG eine Drupal-Datenquelle mit diesen Einstellungen hinzu:

| Einstellung | Wert |
|-------------|------|
| Basis-URL | `http://localhost:3470` |
| Inhaltstypen | `article`, `page`, `recipe` |
| Benutzername / Passwort / Access-Token | leer lassen |
| Import-Authentifizierung | `OAuth client credentials` |
| OAuth-Import-Scope | `administrator` |
| Benutzerauthentifizierung | `OAuth` |
| Client-ID | `test_client` |
| Client-Secret | `test_secret` |

Die Testinstanz enthält zwei Drupal-Konten:

| Konto | Benutzername | Passwort |
|-------|--------------|----------|
| Administrator | `admin` | `test` |
| Normaler Benutzer | `normal_user` | `user` |

Melden Sie sich mit beiden Konten im Chat an, um zu prüfen, ob die [Benutzerautorisierung](userauth.html) funktioniert: Der normale Benutzer sollte nur Antworten aus Dokumenten erhalten, die er sehen darf.

> Diese Zugangsdaten sind nur für lokale Tests gedacht. Verwenden Sie sie niemals für eine Drupal-Website, die von anderen Rechnern aus erreichbar ist.
