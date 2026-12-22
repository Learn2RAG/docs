---
title: SharePoint
permalink: /en/basic/administrator/sharepoint.html
parent: Data Sources
grand_parent: Administrator Documentation
layout: default
nav_order: 1
---

# SharePoint

This guide describes how to connect a SharePoint document library as a data source, optionally with
access control. With access control, users only get content in the chat from documents they may also
open in SharePoint.

## Overview

```
Once (admin):      create an app registration in Entra → grant permissions → add the data source in Learn2RAG
Import:            Learn2RAG reads the library with an app token (no signed-in person)
Chat (with OAuth): the user logs in with their Microsoft account
                   → for every question, Learn2RAG checks via Microsoft Graph which results they may see
```

There is **one** app registration. It is used for the import, for the permission check and for the
users' login in the chat.

## 1. App registration in Entra

This requires a person with admin rights in the Microsoft tenant: at least *Application Administrator*
to create the app, *Privileged Role Administrator* or *Global Administrator* to grant admin consent.

### 1.1 Create the app

Microsoft Entra admin center → *Identity* → *Applications* → *App registrations* → *New registration*

- Name: your choice, e.g. `Learn2RAG`
- Supported account types: **Accounts in this organizational directory only** (single tenant)
- Redirect URI: can be entered now (see 1.4) or later

After creating it, note on the overview page:

| Value in Entra | Field in Learn2RAG |
|---|---|
| Application (client) ID | `client_id` |
| Directory (tenant) ID | `tenant_id` |

### 1.2 Create a client secret

*Certificates & secrets* → *Client secrets* → *New client secret*

- Copy the **Value** (not the "Secret ID") right away; it is shown only once. This is `client_secret`.
- The secret expires (after 24 months at most). **Put the expiry date in your calendar.** Afterwards,
  import, permission check and login fail.

### 1.3 API permissions

*API permissions* → *Add a permission* → *Microsoft Graph*

| Permission | Type | Used for | Required |
|---|---|---|---|
| `Sites.Read.All` | Application | Import: read sites and libraries | always |
| `Files.Read.All` | Application | Permission check: read the sharing of files | with OAuth |
| `Directory.Read.All` | Application | Permission check: read the groups of users | with OAuth |
| `User.Read` | Delegated | Users' login in the chat | with OAuth |

Then click **"Grant admin consent for \<tenant\>"**. The *Status* column must show "Granted for
\<tenant\>" for all application permissions. Without consent, the app gets no token with these
permissions.

### 1.4 Redirect URI (OAuth only)

*Authentication* → *Add a platform* → *Web* → Redirect URI:

```
<chat URL>/auth/oauth/callback
```

Example: `https://learn2rag.example.com:9050/auth/oauth/callback`

The URL must match exactly: scheme (`https`), host and port, no trailing slash. Several redirect URIs can
be added, e.g. additionally `http://localhost:9050/auth/oauth/callback` for testing.

## 2. Look up the IDs of the SharePoint library

Learn2RAG needs the IDs of the site and of the document library, not their names. The easiest way is the
[Graph Explorer](https://developer.microsoft.com/graph/graph-explorer), a Microsoft web tool for running
Graph requests in the browser. Sign in with a work account that can read the site, enter each request
below into the address bar (method `GET`) and click *Run query*.

**`site_id`:**

```
GET https://graph.microsoft.com/v1.0/sites/<tenant>.sharepoint.com:/sites/<site-name>
```

`<site-name>` is part of the site's address (`https://<tenant>.sharepoint.com/sites/<site-name>`). Take
the `id` field from the response. It has the form
`<tenant>.sharepoint.com,<GUID>,<GUID>`.

**`document_library_id`:**

```
GET https://graph.microsoft.com/v1.0/sites/<site_id>/drives
```

The response lists all libraries of the site. Take the `id` of the entry with the matching `name`
(default: "Documents"). It usually starts with `b!`.

**`folder_id`** (optional, only if a single folder is to be imported and `folder_path` does not fit):

```
GET https://graph.microsoft.com/v1.0/drives/<document_library_id>/root:/<folder>/<subfolder>
```

Take the `id` field.

## 3. Add the data source in Learn2RAG

Admin UI → *Data sources* → expand *Sharepoint*

### Required fields

| Field | Content |
|---|---|
| Label | Display name of the data source. Shown in the chat at login and in the notice "You are not logged in at "…"". Choose a name users understand, e.g. "SharePoint Sales". |
| `client_id` | Application (client) ID from 1.1 |
| `client_secret` | Value of the secret from 1.2 |
| `tenant_id` | Directory (tenant) ID from 1.1 or the domain, e.g. `<tenant>.onmicrosoft.com`. With OAuth **not** `common`, `organizations` or `consumers`; the form rejects these values. |
| `document_library_id` | ID of the library from 2. |
| `site_id` | ID of the site from 2., complete with commas. Required with OAuth. |

### Optional fields

| Field | Content |
|---|---|
| `folder_path` | Import only this folder, relative to the library and without its name, separated by `/`, e.g. `Policies/2026`. Empty means the whole library. If the folder does not exist, the import fails. |
| `folder_id` | Alternative to `folder_path` (see 2.). Takes precedence if both are set. |
| `recursive` | Also import subfolders. Checked by default. |

### User authentication

| Choice | Effect |
|---|---|
| **None** | All chat users get content from **all** imported documents of the library, regardless of the permissions in SharePoint. Only use this if all chat users may see the whole library. |
| **OAuth** | Users log in with their Microsoft account in the chat and only get content from documents they may open in SharePoint. Without login, this source provides no content. Requires all permissions from 1.3 and the redirect URI from 1.4. |

### Failure threshold

Number of consecutive failed imports (default 5). Once it is reached, **all** documents of this source are
deleted from the index so that no outdated content appears in the chat. An expired secret therefore
leaves the source empty after a few import runs.

## 4. Notes

The login expires after one hour. Afterwards no SharePoint content is returned, the notice appears again and a new login is required.

### Permissions are checked live, content is not

- **Permission changes** in SharePoint take effect with the next question, without a new import. If
  sharing is removed, the document disappears from the answers.
- **Content changes** (new, changed, deleted files) only reach the chat with the next import.

### Which permissions are recognized

Learn2RAG recognizes access through:
- direct sharing with the person,
- sharing with an Entra or M365 group the person is a member of (also nested),
- owners of the site's M365 group,
- sharing links for **"Specific people"**,
- the default group "\<Site\> Members" on team sites with an M365 group: members of the M365 group see
  documents that inherit the site's permissions.

**Not** recognized (the document stays hidden for the person even though they may see it in SharePoint):
- visitors of the site ("\<Site\> Visitors"),
- custom SharePoint groups,
- a renamed members group, and sites without an M365 group,
- sharing links "People in \<organization\>" and "Anyone with the link". This is intentional: these
  links mean "whoever has the link", not "everyone".

When in doubt, the check is stricter than SharePoint: a document is rather missing than shown to too many
people. To give a group of people access, grant it to an **M365 or Entra group** in SharePoint, not to a
SharePoint group.

> **Exception:** For the members group, Learn2RAG only checks its ID and name, not whether the M365 group
> is still a member of it. If an admin removes the M365 group from "\<Site\> Members", its members lose
> access in SharePoint but still see the documents in the chat. Do not restructure the members group in
> this case; control access with your own groups instead.

### Errors during the permission check

If Microsoft Graph is unreachable or refuses (e.g. expired secret, missing permission, throttling), the
source returns **no** content for this request and the pipeline log contains a warning. Documents are
never shown without a check.

### Security

- `client_secret` is stored in plain text in the pipeline configuration (`importer_config.json` in the
  storage directory). Keep the storage directory readable for admins only and do not put it in backups
  that others can read.
- The app can read all sites and files in the tenant (see 1.3). Protect the secret accordingly; if it may
  have leaked, delete it in Entra immediately and create a new one.
- Protect `session-secret` and the file `session_secret` (see [Advanced configuration](/en/basic/administrator/#advanced-configuration)).
