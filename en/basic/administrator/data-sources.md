---
title: Data Sources
permalink: /en/basic/administrator/data-sources.html
parent: Administrator Documentation
layout: default
nav_order: 2
has_children: true
---

## File System
Add local (on the same PC or server where Learn2RAG is running) directories.
For example: `/home/user/Documents`, `C:\Users\User\Documents`.

### Supported File Types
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

> Pandoc is required for some file types - if not present user is informed and system will try to install interactivly. If you want to chooe the installation parameters such as installation location, please install beforehand.

## Web Pages
Add URLs of web pages.
For example: `https://en.wikipedia.org/wiki/Berlin`. Client-side Javascript generated content is not executed or parsed.

## Microsoft
You can add a SharePoint document library as document source, optionally with access control.
The setup is described under [SharePoint](/en/basic/administrator/sharepoint.html).

### Supported File Types
* **`.pptx`**
* **`.xlsx / .xls`**
* **`.pdf`**
* **`.txt`**
* **`.csv`**
* **`.html`**
* **`.md`**

## Drupal
You can add your Drupal site as data source.

### Supported Content
* configure any content type such as ["article", "page", "blog", ...]
* configure any text field such as ["title", "field_body", "body"], 

### Content types
The **Content types** field tells Learn2RAG which kinds of Drupal content to import. Enter a comma-separated list of content type machine names, for example:

```
article, page, recipe
```

These names are only an example. The right values depend on your Drupal site. A standard Drupal installation has `article` and `page`. Many sites add their own content types, such as `news`, `event` or `blog_post`.

#### Finding the content types of your site
**In the Drupal administration:**
Go to **Structure → Content types** (`/admin/structure/types`). Use the value in the **Machine name** column, not the displayed name. Machine names are lowercase and use underscores instead of spaces. For example, the content type "Blog post" has the machine name `blog_post`.

**Through the JSON:API:**
Open `<your Drupal URL>/jsonapi` in a browser. Each entry starting with `node--` is a content type, and the part after `node--` is the name to enter. For example, `node--article` means you enter `article`.

#### Notes
- Only content (nodes) can be imported. Taxonomy terms, media, blocks and users are not supported.
- The JSON:API module must be enabled in Drupal.
- If a name is misspelled or does not exist, the import fails with an access error. Check the machine names if this happens.
- Learn2RAG only imports content that the configured import account can see. If a content type is restricted to certain roles, use an account or access token that has permission to view it.

### Example: local Drupal test instance
If you want to try Drupal as a data source without your own Drupal site, you can run a simple demo instance. It is available as a Docker Compose setup in the configurator repository: <https://github.com/Learn2RAG/configurator/tree/develop/drupal>. Start it with `docker compose up -d` in that directory.

Then add a Drupal data source in Learn2RAG with these settings:

| Setting | Value |
|---------|-------|
| Base URL | `http://localhost:3470` |
| Content types | `article`, `page`, `recipe` |
| Username / Password / Access token | leave empty |
| Import authentication | `OAuth client credentials` |
| OAuth import scope | `administrator` |
| User authentication | `OAuth` |
| Client ID | `test_client` |
| Client secret | `test_secret` |

The test instance comes with two Drupal accounts:

| Account | Username | Password |
|---------|----------|----------|
| Administrator | `admin` | `test` |
| Normal user | `normal_user` | `user` |

Log in to the chat with each of them to check that [user authorization](userauth.html) works: the normal user should only get answers from documents they are allowed to see.

> These credentials are for local testing only. Never use them on a Drupal site that can be reached from other machines.
