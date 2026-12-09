# 05 — Sécurité et protection des données

## Principe

Ne collecter, conserver ou partager aucune information personnelle qui n'est pas nécessaire à la mission.

Ce document fixe des exigences de conception ; il ne constitue pas un avis juridique ni une déclaration de conformité.

## Références officielles de départ

- [Autorité de Protection des Données Personnelles du Bénin (APDP)](https://service.apdp.bj/) : informations, recommandations et formalités.
- [Politique de confidentialité du Gouvernement du Bénin](https://www.gouv.bj/pages/politique-confidentialite/) : référence au Code du numérique et à l'APDP.

Le Gouvernement du Bénin indique que son site a fait l'objet d'une déclaration auprès de l'APDP au titre de la loi n° 2017-20 du 20 avril 2018 portant Code du numérique. Les textes applicables, modifications et formalités correspondant au traitement envisagé doivent être revérifiés avant toute collecte réelle.

Ne pas supposer qu'un formulaire de contact est automatiquement exempt de formalités. Identifier le traitement et vérifier les obligations auprès des sources officielles ou d'un professionnel compétent.

## Rôles et responsabilités

Le rôle exact de LEADFLOW dépend de l'activité :
- le client peut déterminer les finalités et moyens d'un traitement lié à son activité ;
- LEADFLOW peut intervenir comme prestataire technique ;
- LEADFLOW peut être responsable d'un traitement distinct pour ses propres prospects et clients.

Ces rôles ne doivent pas être attribués automatiquement. Ils doivent être déterminés pour chaque flux et consignés dans les documents contractuels adaptés.

## Mesures minimales

- Demander uniquement les données nécessaires.
- Expliquer la finalité et les destinataires au moment de la collecte.
- Définir une durée de conservation et une procédure de suppression.
- Limiter les accès aux personnes qui en ont besoin.
- Protéger les échanges et les données stockées.
- Ne jamais publier de données personnelles dans Git.
- Ne pas réutiliser les contacts pour une autre finalité sans base appropriée.
- Vérifier les prestataires, leurs accès et les éventuels transferts.
- Inventorier formulaires, outils de mesure, scripts et services tiers.

## Avant d'activer un formulaire

1. Justifier chaque champ.
2. Identifier la destination des réponses.
3. Informer la personne de l'identité du responsable et de la finalité.
4. Limiter l'accès aux réponses.
5. Définir la conservation et la suppression.
6. Sécuriser transmission et stockage.
7. Définir le traitement des demandes relatives aux données.
8. Vérifier les formalités applicables.

Ne pas demander de données sensibles dans un formulaire commercial ordinaire.

## Sécurité du dépôt et du développement

- Aucun secret dans Git.
- Variables sensibles dans la configuration sécurisée.
- Permissions minimales et authentification renforcée pour les comptes administratifs.
- Dépendances suivies et mises à jour.
- Validation côté serveur des données reçues.
- Protection contre les abus de formulaires.
- Sauvegardes testées lorsque des données sont stockées.
- Journaux proportionnés, sans conservation inutile de données personnelles.
- Procédure de réaction aux incidents.

## Liste de contrôle avant production

- [ ] Cartographie des données.
- [ ] Rôles des parties identifiés.
- [ ] Finalités et champs justifiés.
- [ ] Information des personnes préparée.
- [ ] Durées de conservation définies.
- [ ] Accès et destinataires documentés.
- [ ] Prestataires et transferts examinés.
- [ ] Formalités APDP vérifiées.
- [ ] Suppression et réponse aux demandes organisées.
- [ ] Mesures de sécurité testées.

Aucun incident réel n'est déclaré dans le présent dépôt.
