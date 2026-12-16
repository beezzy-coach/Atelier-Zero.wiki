# Automatisme

Aujourd'hui, les arrêts sont déclarés à la main par l'opérateur (ou par le simulateur). L'objectif est que les machines connectées remontent elles-mêmes leurs états et leurs compteurs.

| Sujet | Ticket |
|---|---|
| Table d'échange : signaux de chaque machine | ATZ-006 |
| Machine à états de chaque équipement (Grafcet ou Mermaid) | ATZ-007 |
| Modèle de données OPC UA / MQTT | ATZ-008 |
| Règles de détection des arrêts à partir des signaux | ATZ-015 |
| Automate virtuel qui pilote une machine simulée | ATZ-016 |

## Table d'échange

_À compléter (ATZ-006)._

## Machines à états

_À compléter (ATZ-007). Exemple de syntaxe :_

```mermaid
stateDiagram-v2
    [*] --> Arret
    Arret --> Marche : départ cycle
    Marche --> Defaut : alarme
    Defaut --> Arret : acquittement
```

## Modèle OPC UA / MQTT

_À compléter (ATZ-008)._
