# Production et TRS

Le **TRS** (taux de rendement synthétique, *OEE* en anglais) mesure la part du temps où une machine produit des pièces bonnes à sa cadence nominale.

```
TRS = Disponibilité × Performance × Qualité
```

## Ce que fait le code aujourd'hui

- **Disponibilité** = (temps requis − arrêts non planifiés) / temps requis, calculée par `api/internal/oee`
- **Temps requis** = horaires d'ouverture (6 h – 22 h) moins les arrêts de catégorie « planifié » (pauses, préventif)
- **Performance** et **Qualité** : pas encore calculées (ATZ-023)

## Définition de référence

_À compléter par l'ingénieur procédés (ATZ-005) : définitions exactes, cas limites, au moins 5 exemples chiffrés et seuils de couleur. Ces exemples deviendront les tests automatiques._

## Causes d'arrêt

Les causes proposées à l'opérateur sont dans [`config/usine/causes_arret.yaml`](https://github.com/beezzy-coach/Atelier-Zero/blob/main/config/usine/causes_arret.yaml). Quatre catégories :

| Catégorie | Exemples | Effet sur le TRS |
|---|---|---|
| `planifie` | Pause, maintenance préventive | Exclu du temps requis |
| `panne` | Panne mécanique, électrique | Pénalise la disponibilité |
| `organisation` | Manque de matière, d'opérateur | Pénalise la disponibilité |
| `reglage` | Changement de série | Pénalise la disponibilité |

_La liste normalisée est à écrire (ATZ-009)._
