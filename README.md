# Premium Shopify Theme

## Description

Ce depot contient un theme Shopify Online Store 2.0 en cours de developpement.

Le projet vise une base premium, maintenable et orientee qualite marketplace, avec une architecture modulaire autour des sections, snippets, templates JSON et settings globaux.

## Features

- Compatibilite Shopify Online Store 2.0
- Section hero premium configurable
- Support multilingue minimal via locales
- Architecture minimale valide pour Shopify CLI
- Validation Theme Check integree au flux de dev

## Structure

```text
.
|- assets/
|  |- base.css
|- config/
|  |- settings_schema.json
|  |- settings_data.json
|- layout/
|  |- theme.liquid
|- locales/
|  |- en.default.json
|  |- fr.default.json
|- sections/
|  |- hero-premium.liquid
|- templates/
|  |- 404.json
|  |- cart.json
|  |- collection.json
|  |- gift_card.liquid
|  |- index.json
|  |- page.json
|  |- product.json
|  |- search.json
|- docs/
|  |- copilot-rules.md
```

## Dev

### Prerequis

- Node.js LTS
- Shopify CLI
- Un store de developpement Shopify

### Commandes utiles

```bash
shopify theme check
shopify theme dev
```

### Standards de developpement

- Respect strict du schema JSON de chaque section
- Pas de variables Liquid non declarees
- Accessibilite de base obligatoire (focus visible, structure semantique)
- CSS scope par section
- Pas de dependances externes inutiles

## Objectif

Construire un theme Shopify premium, propre et evolutif, pret pour une montee en gamme progressive vers les exigences Theme Store:

1. Performance
2. Lisibilite
3. Maintenabilite
4. Experience utilisateur

## Liens internes

- Roadmap projet: [ROADMAP.md](ROADMAP.md)
- Regles de developpement Copilot: [docs/copilot-rules.md](docs/copilot-rules.md)
- Section hero principale: [sections/hero-premium.liquid](sections/hero-premium.liquid)
