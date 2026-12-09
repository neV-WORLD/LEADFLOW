# 03 — Architecture cible

## État actuel

Le dépôt contient de la documentation. Aucun framework, service backend, base de données, hébergeur ou pipeline de déploiement n'est adopté à ce jour.

Le choix technique doit suivre le périmètre validé, les contraintes de coût et les besoins du pilote.

## Architecture logique proposée

1. **Site client :** pages publiques, contenus et appels à l'action.
2. **Canal de contact :** téléphone, messagerie, e-mail ou formulaire selon les usages du client.
3. **Suivi LEADFLOW :** documentation interne des livrables, validations, incidents et résultats communiqués.

Le suivi peut rester manuel au départ. Il n'est pas nécessaire de stocker toutes les demandes dans un système LEADFLOW.

## Flux simplifié

```text
Visiteur
  |
  v
Site public du client
  |
  +----> Appel / messagerie / e-mail du client
  |
  +----> Formulaire (uniquement si nécessaire)
                 |
                 v
        Destination convenue
                 |
                 v
          Client reçoit la demande

LEADFLOW : conception, contrôle qualité, publication,
documentation et suivi convenu.
```

## Principes techniques

- Statique en priorité lorsque le besoin ne nécessite pas de backend.
- Dépendances limitées et justifiées.
- Séparation des contenus, accès et données de chaque client.
- Secrets hors du dépôt, dans la configuration sécurisée de l'environnement.
- Collecte minimale ; contact direct privilégié si suffisant.
- Déploiements et changements documentés.
- Récupération des contenus et remise des accès prévues.

## Options à évaluer

| Couche | Besoin | Piste |
|---|---|---|
| Frontend | Pages rapides, SEO et responsive | Génération statique avec TypeScript |
| Composants | Réutilisation des sections | Bibliothèque de composants sobre |
| Formulaires | Validation et transmission contrôlée | Endpoint serveur si nécessaire |
| Stockage | Conservation des demandes | Éviter le stockage central sans besoin |
| SaaS futur | Organisations et utilisateurs séparés | Base relationnelle et contrôle d'accès strict |
| Hébergement | Disponibilité et coût maîtrisé | Comparaison avant tout choix |
| Déploiement | Publication contrôlée | Intégration continue après création des tests |

Astro avec TypeScript est une piste pertinente pour des sites éditoriaux statiques, mais reste à confirmer. Aucun backend ni base de données ne doit être ajouté avant que le parcours des données soit défini.

## SaaS éventuel

Si un besoin récurrent est démontré, étudier organisations et utilisateurs, rôles, isolation stricte des données, journalisation, cycle de vie des demandes, conservation, suppression, export, sauvegardes, restauration, supervision et support.

Ces modules sont une cible éventuelle, non des fonctions existantes.

## Avant le premier code

- confirmer le parcours visiteur ;
- déterminer si les formulaires stockent des données ;
- identifier qui reçoit les demandes et qui y accède ;
- définir le budget et les coûts récurrents acceptables ;
- comparer les hébergeurs ;
- définir tests, sauvegardes et reprise.

**Orientation provisoire :** ne pas construire une application monolithique ou multi-entreprises pour le premier test. Privilégier un site client léger et un processus maîtrisé.
