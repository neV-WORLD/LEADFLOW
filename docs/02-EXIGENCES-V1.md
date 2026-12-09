# 02 — Exigences de la première offre

**Statut : périmètre proposé, à valider avec le premier client pilote.**

## Problème ciblé

Un prospect ne comprend pas assez rapidement ce que propose une entreprise, à qui son offre s'adresse et comment la contacter.

La prestation réduit cette friction ; elle ne garantit pas qu'un visiteur achètera.

## Livrable V1 proposé

Un mini-site ou une page web responsive comprenant, selon le besoin :
- présentation exacte de l'entreprise ;
- offre principale formulée clairement ;
- produits ou services réellement disponibles ;
- éléments de confiance fournis ou approuvés ;
- appels à l'action ;
- coordonnées et canaux de contact validés ;
- informations pratiques utiles ;
- informations de confidentialité requises si des données sont collectées.

Le périmètre final doit être défini par écrit avant le démarrage.

## Parcours visiteur

1. Arrivée sur la page.
2. Compréhension de l'activité et de l'offre.
3. Consultation des informations utiles.
4. Choix d'un moyen de contact.
5. Ouverture correcte du canal ou transmission du formulaire.
6. Réception de la demande par le client selon le dispositif convenu.

Ne pas ajouter un formulaire si un contact direct suffit.

## Exigences fonctionnelles

| ID | Exigence | Priorité |
|---|---|---|
| F-01 | Présenter précisément l'activité et l'offre | Indispensable |
| F-02 | Adapter l'affichage aux téléphones et ordinateurs | Indispensable |
| F-03 | Fournir un moyen de contact vérifié | Indispensable |
| F-04 | Afficher les informations pratiques pertinentes si elles sont fournies | Selon besoin |
| F-05 | Faire valider les contenus avant publication | Indispensable |
| F-06 | Informer les personnes si des données sont collectées | Indispensable si collecte |
| F-07 | Mesurer l'audience seulement si nécessaire et conforme | Optionnel |
| F-08 | Remettre les accès et fichiers convenus | Indispensable |

## Exigences de qualité

- Mobile-first et navigation compréhensible.
- Scripts, polices et médias limités.
- Titres et structure sémantique cohérents.
- Contrastes lisibles et textes alternatifs pertinents.
- Liens et formulaires testés.
- Aucun faux avis, chiffre, prix, stock, certification ou garantie.
- Contenus séparés des composants réutilisables.
- Aucun secret ou identifiant sensible dans Git.

## Critères d'acceptation

- [ ] Le client a approuvé textes, images, coordonnées et offre.
- [ ] Tous les moyens de contact prévus ont été testés.
- [ ] Affichage vérifié sur téléphone et ordinateur.
- [ ] Aucun contenu de démonstration présenté comme réel.
- [ ] Droits d'utilisation des visuels vérifiés.
- [ ] Informations de confidentialité examinées selon les traitements.
- [ ] Outils de mesure documentés et activés seulement après vérification.
- [ ] Accès, coûts récurrents et support expliqués.
- [ ] Accord du client obtenu avant publication.

## Indicateurs à observer

Visites si mesurées, clics de contact, demandes réellement reçues, pertinence évaluée par le client, délai de livraison, temps de production, corrections et incidents.

Les objectifs chiffrés seront définis après les premiers tests. Un clic n'est pas automatiquement un prospect qualifié ; une demande n'est pas une vente.

## Exclusions V1

Pas de comptes utilisateurs, espace client, paiement intégré, CRM central, campagnes automatiques ou tableau de bord SaaS à ce stade.
