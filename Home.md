# Zukan documentation

Zukan (図鑑, “illustrated encyclopedia”) is a self-hosted trading card collection manager. The web interface and Android app connect to the same server and the same personal collection.

This wiki covers server **0.20.1** and Android source version **0.11.0**, reviewed on **29 October 2026**. Features, defaults and API shapes are tied to the [documented source revision](Documentation-scope-and-verification).

## Start here

| You want to… | Read |
| --- | --- |
| Use an existing server | [Getting started](Getting-started) |
| Find a card and choose its edition | [Catalog and card pages](Catalog-and-card-pages) |
| Add, remove or correct owned copies | [Managing your collection](Managing-your-collection) |
| Understand prices and charts | [Prices and valuation](Prices-and-valuation) |
| Move a collection into Zukan | [CSV import and export](CSV-import-and-export) |
| Scan cards from a phone | [Android guide](Android-guide) |
| Install your own server | [Docker installation](Docker-installation) |
| Put the server behind HTTPS | [Reverse proxy and HTTPS](Reverse-proxy-and-HTTPS) |
| Configure authentication | [Single sign-on](Single-sign-on) |
| Operate and protect the deployment | [Operations](Operations) · [Backup and restore](Backup-and-restore) |
| Integrate or extend Zukan | [API guide](API-guide) · [Development](Development) · [Plugin development](Plugin-development) |

## Available games

Six game families are installed, represented by nine catalogs: Magic: The Gathering, Pokémon TCG, Pokémon TCG Asia, Pokémon TCG China, Sorcery: Contested Realm, Riftbound, Yu-Gi-Oh! TCG, Yu-Gi-Oh! OCG and Disney Lorcana. [Supported games and sources](Supported-games-and-sources) explains regional coverage.

The web interface supports English, French, German and Spanish at this revision. Android bundles English and French interface resources. Card languages and OCR scripts are separate concepts; neither is limited to the interface languages.

## What is shared and what is personal?

Card catalogs, images, price snapshots and synchronization are shared by the server. Each account has its own collection, quantities, notes, manual prices and preferences. Signing in with a different account does not open the same collection.

## Documentation map

- **Collectors:** [Getting started](Getting-started), [Catalog](Catalog-and-card-pages), [Collection](Managing-your-collection), [Prices](Prices-and-valuation), [CSV](CSV-import-and-export), [Settings](Account-and-preferences), [Android](Android-guide), [FAQ](FAQ).
- **Administrators:** [Installation](Docker-installation), [Configuration](Configuration-reference), [HTTPS](Reverse-proxy-and-HTTPS), [SSO](Single-sign-on), [Users](User-administration), [Synchronization](Synchronization), [Data checks](Data-checks), [Images](Images-and-symbols), [Operations](Operations), [Backups](Backup-and-restore), [Updates](Updates-and-migrations), [Troubleshooting](Troubleshooting).
- **Contributors:** [Architecture](Architecture), [Data model](Data-model), [API](API-guide), [Endpoints](API-endpoints), [Request and response models](API-models), [Development](Development), [Plugins](Plugin-development), [Security](Security-and-privacy), [Glossary](Glossary).

[Source repository](https://github.com/FoxOps/zukan) · [Releases](https://github.com/FoxOps/zukan/releases)