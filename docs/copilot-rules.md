# Règles de développement — Thème Shopify Premium

## Objectif

Construire un thème Shopify Online Store 2.0 premium, performant, maintenable et modulaire.

---

## Règles générales

- Respect strict de Shopify OS 2.0
- Liquid valide
- Schema JSON valide
- Ne jamais inventer de variables non définies dans le schema
- Toujours privilégier la simplicité

---

## Sections

- Une section = un composant clair et isolé
- Toujours inclure `{% schema %}` valide
- Toujours inclure `presets`
- Utiliser `section.settings` pour le contenu configurable
- Ne pas surcharger les sections

---

## Blocks

- Utiliser des blocks pour les contenus répétables
- Toujours inclure `{{ block.shopify_attributes }}`
- Ne pas utiliser de structures fixes répétées (éviter `question_1`, `question_2`, etc.)

---

## Snippets

- Utiliser les snippets pour les éléments réutilisables
- Ne pas dupliquer du code
- Exemples : `button`, `icon`, `price`, `responsive-image`

---

## CSS

- CSS scoped à la section
- Classes préfixées (ex: `premium-hero`)
- Mobile-first
- Pas de styles globaux inutiles

---

## JavaScript

- JavaScript minimal
- Pas de JS global inutile
- Priorité à la performance

---

## Règles critiques

- Ne jamais utiliser `id="shopify-section-{{ section.id }}"` — Shopify gère déjà le wrapper de section
- Utiliser des classes avec `section.id` si nécessaire
- Ne jamais utiliser `section.settings.custom_class` sauf si explicitement défini dans le schema
- Toujours inclure `{{ block.shopify_attributes }}` sur chaque block

---

## Architecture

- Code lisible et maintenable
- Découpage logique (sections / snippets)
- Pas de complexité inutile

---

## Source de vérité

- Utiliser le serveur MCP `shopifyDocs` comme référence principale
- Ne jamais inventer des structures Shopify
- Si doute : suivre la documentation Shopify

---

## Méthode de travail

- Travailler par petites étapes
- 1 section = 1 tâche
- Tester après chaque ajout
- Valider avec Theme Check

---

## Priorités

1. Performance
2. Lisibilité
3. Maintenabilité
4. Expérience utilisateur
