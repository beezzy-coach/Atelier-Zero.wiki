# Cahier des charges

## Le problème

Une TPE ou une PME industrielle de 10 à 100 salariés suit souvent sa production sur des feuilles papier et des fichiers Excel. Les arrêts machine ne sont pas mesurés, la maintenance est surtout curative, les rebuts sont jetés sans être analysés et les vérifications réglementaires sont suivies de mémoire. Les logiciels du marché (MES, GMAO) sont trop chers et trop lourds pour elles.

## La réponse

Atelier Zéro est une application web libre, simple, utilisable sur une tablette au pied de la machine, qui couvre quatre besoins :

| Module | Ce qu'il apporte |
|---|---|
| Production | Savoir ce qui a été produit, pourquoi les machines se sont arrêtées et quel est le TRS |
| Maintenance | Planifier le préventif, traiter les demandes d'intervention, garder l'historique des pannes |
| Qualité | Tracer les rebuts et les non-conformités, voir les défauts les plus fréquents |
| Sécurité | Ne jamais rater une vérification réglementaire, tenir le registre des incidents |

## Personas

| Persona | Besoin principal | Contexte |
|---|---|---|
| **Opérateur** | Déclarer un arrêt ou un rebut en quelques secondes | Debout, parfois avec des gants, tablette fixée près de la machine |
| **Chef d'atelier** | Voir le TRS du jour et savoir où agir | Bureau d'atelier, réunion de 5 minutes le matin |
| **Technicien de maintenance** | Connaître ses interventions de la semaine | Mobile dans l'atelier |
| **Responsable qualité / HSE** | Analyser les défauts, suivre les échéances réglementaires | Souvent la même personne dans une PME |
| **Dirigeant** | Rester en règle, comprendre la performance | Peu de temps, veut des alertes |

## Règles métier

| Code | Règle |
|---|---|
| R-01 | Tout ce qui décrit l'usine (machines, causes, gammes, périodicités) vit dans `config/usine/`, jamais en dur dans le code |
| R-02 | Une machine ne peut avoir qu'un seul arrêt en cours à la fois |
| R-03 | Les arrêts de catégorie « planifié » ne pénalisent pas le TRS (voir [[Production et TRS]]) |
| R-04 | Toute saisie opérateur doit être possible en moins de 3 touches |
| R-05 | L'application reste utilisable sans connexion réseau pendant une coupure (ATZ-031) |

## Hors périmètre (pour l'instant)

- Planification de la production (ordonnancement)
- Gestion des stocks de matières
- Paie, pointage, ressources humaines
