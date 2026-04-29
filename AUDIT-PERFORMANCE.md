# Audit de performance — my-premium-theme

Date : 29 avril 2026

## Résumé par sévérité

| #   | Sévérité    | Fichier                  | Problème                                                  |
| --- | ----------- | ------------------------ | --------------------------------------------------------- |
| 1   | 🔴 Critique | `hero-premium.liquid`    | Double téléchargement d'image sur mobile                  |
| 2   | 🔴 Critique | `main-product.liquid`    | Image LCP chargée en `lazy` sans `fetchpriority`          |
| 3   | 🟠 Élevé    | `main-collection.liquid` | Pas de pagination — toute la collection rendue            |
| 4   | 🟡 Moyen    | `main-product.liquid`    | Pas d'attribut `sizes` sur l'image produit                |
| 5   | 🟡 Moyen    | `layout/theme.liquid`    | Pas de `<link rel="preconnect">` vers le CDN Shopify      |
| 6   | 🔵 Faible   | `hero-premium.liquid`    | Bloc `image_tag` dupliqué pour la logique `fetchpriority` |
| 7   | 🔵 Faible   | `hero-premium.liquid`    | `section.blocks` itéré 3 fois (2 passes évitables)        |
| 8   | 🔵 Faible   | `layout/theme.liquid`    | Pas de `<meta name="description">`                        |

---

## Détails

### 🔴 1 — Double téléchargement d'image (hero-premium)

Les images mobile et desktop sont toutes les deux dans le DOM. La bascule est faite
en CSS (`display: none`). Le navigateur télécharge les deux images même sur mobile,
ce qui double la bande passante consommée pour l'image LCP.

**Correctif :** remplacer les deux `<img>` séparés par un élément `<picture>` avec un
`<source media="(min-width: 750px)">`. Le navigateur ne télécharge alors que l'image
adaptée au viewport.

---

### 🔴 2 — Image produit chargée en `lazy` sans priorité (main-product)

```liquid
| image_tag: loading: 'lazy', widths: '375, 550, 750, 1100, 1200'
```

L'image `featured_image` est l'élément LCP de la page produit. La charger en `lazy`
retarde le LCP. Il faut `loading: 'eager'` + `fetchpriority: 'high'`. Sans attribut
`sizes`, le navigateur ne peut pas choisir la bonne source dans le `srcset`.

---

### 🟠 3 — Collection sans pagination (main-collection)

```liquid
{%- for product in collection.products -%}
```

Sans `paginate`, Shopify remonte jusqu'à 50 produits en une passe Liquid. Cela
alourdit le rendu serveur et le HTML envoyé au navigateur.

**Correctif :** entourer la boucle d'un bloc `{% paginate collection.products by 24 %}`.

---

### 🟡 4 — Attribut `sizes` absent sur l'image produit

`widths` génère un `srcset` multi-résolution, mais sans `sizes`, le navigateur suppose
`100vw` et télécharge l'image à pleine largeur sur tous les viewports. Sur mobile, cela
télécharge une image de 1200 px inutilement.

---

### 🟡 5 — Pas de preconnect CDN Shopify (theme.liquid)

Toutes les images et assets Shopify viennent de `cdn.shopify.com`. Sans
`<link rel="preconnect">`, la résolution DNS et le handshake TLS ont lieu au moment du
premier chargement de ressource, ce qui ajoute une latence visible sur le LCP.

**Correctif :** ajouter dans `<head>` :

```html
<link rel="preconnect" href="https://cdn.shopify.com" crossorigin />
```

---

### 🔵 6 — Bloc `image_tag` dupliqué dans hero-premium

La condition `if image_fetchpriority != blank` génère deux blocs `image_tag`
quasi-identiques (mobile + desktop × 2 = 4 blocs). `fetchpriority` accepte une
chaîne vide sans erreur — la condition peut être supprimée pour réduire la duplication.

---

### 🔵 7 — 3 boucles `section.blocks` dans hero-premium

La section boucle une fois sur les badges, une fois pour vérifier `has_buttons`, et une
fois pour rendre les boutons. La deuxième passe est évitable en combinant la détection
avec la boucle de rendu.

---

### 🔵 8 — Meta description absente (theme.liquid)

`theme.liquid` n'inclut pas :

```html
<meta name="description" content="{{ page_description | escape }}" />
```

Shopify fournit cette variable nativement. Son absence n'impacte pas les Core Web
Vitals mais pénalise le SEO.

---

## Points positifs du thème

- Pas de JavaScript tiers — zéro blocking JS
- Police système (`-apple-system, BlinkMacSystemFont…`) — pas de chargement de webfont
- `base.css` très léger (~13 lignes) — CSS critique quasi-nul
- `image_priority` avec `eager` + `fetchpriority: high` bien implémenté dans le hero
- `srcset` via `widths` correctement utilisé
- `content_for_header` en place
