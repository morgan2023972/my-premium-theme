# Roadmap

## Vision

Mettre en place un theme Shopify premium stable et maintenable, puis elever progressivement le niveau qualite jusqu'a un standard compatible Theme Store.

## Phase 1 - Foundation (fait en grande partie)

- Initialiser la structure minimale OS 2.0
- Ajouter un layout principal valide
- Ajouter les templates JSON de base
- Ajouter la section hero premium
- Ajouter les locales minimales
- Assurer un Theme Check sans offense

### Livrables phase 1

- Base technique fonctionnelle
- Projet executable avec Shopify CLI

### Definition of Done phase 1

- Performance: temps de chargement initial controle, pas de ressources inutiles ajoutees.
- Accessibilite: structure semantique de base validee, focus clavier visible sur les elements interactifs.
- Theme Check: 0 offense sur le scope de la phase.
- Responsive: affichage correct mobile et desktop sans debordement majeur.

## Phase 2 - UI System

- Definir un systeme de design coherent (tokens, typographie, espacements)
- Structurer les classes CSS par composant
- Ajouter des etats UI essentiels (hover, focus-visible, disabled)
- Uniformiser les boutons, badges et contenus riches

### Livrables phase 2

- Base UI reusable
- Cohesion visuelle multi-sections

### Definition of Done phase 2

- Performance: styles rationalises, pas de duplication CSS evidente entre composants.
- Accessibilite: contrastes lisibles et etats hover/focus coherents.
- Theme Check: 0 offense apres integration des composants UI.
- Responsive: composants UI stables sur mobile, tablette et desktop.

## Phase 3 - Sections metier

- Ajouter sections ecommerce essentielles:
  - Featured collection
  - Product grid
  - Rich text
  - Image with text
  - Announcement bar
- Ajouter schemas complets et presets pertinents
- Valider la flexibilite editor pour chaque section

### Livrables phase 3

- Bibliotheque de sections utile en production

### Definition of Done phase 3

- Performance: sections configurees pour limiter le poids (images adaptees, logique simple).
- Accessibilite: sections configurables avec libelles clairs et navigation clavier fonctionnelle.
- Theme Check: 0 offense sur toutes les sections ajoutees.
- Responsive: chaque section testee sur les points de rupture principaux.

## Phase 4 - Product template quality

- Construire des templates produit et collection robustes
- Gerer cas edge (absence media, textes longs, liens vides)
- Ameliorer SEO structurel (heading hierarchy, metadata)
- Renforcer accessibilite (contrastes, navigation clavier, labels)

### Livrables phase 4

- Templates prets a usage marchand

### Definition of Done phase 4

- Performance: templates sans rendu superflu ni assets bloques inutiles.
- Accessibilite: hierarchie des titres, labels et structure de contenu verifies.
- Theme Check: 0 offense sur templates produit et collection.
- Responsive: parcours produit et collection utilisables sur mobile et desktop.

## Phase 5 - Performance et qualite

- Optimiser images (tailles, priorites LCP, lazy hors LCP)
- Reduire CSS critique et poids global
- Auditer Theme Check + tests manuels multi-devices
- Stabiliser conventions de code et checklist PR

### Livrables phase 5

- Theme rapide, fiable, auditable

### Definition of Done phase 5

- Performance: optimisations mesurees appliquees (images, CSS, priorites de chargement).
- Accessibilite: verification complete des interactions critiques au clavier.
- Theme Check: 0 offense sur l ensemble du theme.
- Responsive: revue visuelle complete multi-devices sans regressions bloquantes.

## Phase 6 - Preparation release

- Nettoyer docs techniques et onboarding dev
- Finaliser settings globaux et presets
- Verifier compatibilite navigateurs cibles
- Preparer package de release interne

### Livrables phase 6

- Version candidate publication

### Definition of Done phase 6

- Performance: niveau stable conforme aux objectifs internes de release.
- Accessibilite: points critiques valides avant livraison.
- Theme Check: 0 offense sur la version candidate.
- Responsive: validation finale mobile, tablette, desktop avant package.

## Risks and Dependencies

### Risks

- Dette technique CSS/Liquid si les sections evoluent sans conventions communes.
- Regressions responsive lors de l ajout de nouvelles sections ou variantes de contenu.
- Baisse de performance si les images ne respectent pas les bonnes tailles et priorites de chargement.
- Non-conformite Theme Store si accessibilite et semantique ne sont pas verifiees en continu.

### Dependencies

- Shopify CLI a jour pour la validation locale et la previsualisation.
- Store de developpement Shopify actif pour les tests reels.
- Assets medias optimises (formats, dimensions, poids) fournis par l equipe produit/contenu.
- Process de revue technique (Theme Check + revue visuelle) applique a chaque lot.

## Cadence recommandee

- Travail par increments courts (1 section ou 1 lot de qualite par PR)
- Validation systematique:
  - Shopify Theme Check
  - Verification visuelle desktop/mobile
  - Relecture schema/settings
