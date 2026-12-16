# Architecture technique

```
config/usine/*.yaml  ──►  API Go  ──►  PostgreSQL
                            ▲  │
          simulateur ───────┘  └──►  Frontend SvelteKit (tablette)
```

## Arborescence

| Dossier | Contenu |
|---|---|
| `config/usine/` | Description de l'usine (YAML), lue au premier démarrage |
| `api/cmd/api/` | Démarrage de l'API |
| `api/internal/config/` | Variables d'environnement et lecture des fichiers YAML |
| `api/internal/db/` | Connexion et migrations |
| `api/internal/seed/` | Import de l'usine et historique fictif (base vide) |
| `api/internal/oee/` | Calcul du TRS, testable sans base |
| `api/internal/httpapi/` | Routes REST |
| `api/migrations/` | Scripts SQL |
| `frontend/src/routes/` | Écrans |
| `frontend/src/lib/` | Client API, types, données factices |
| `simulator/` | Simulateur SimPy |

## Modèle de données

| Table | Rôle |
|---|---|
| `machines` | Référentiel des machines |
| `stop_causes` | Causes d'arrêt et leur catégorie |
| `production_records` | Pièces bonnes et rebutées, par machine et par heure |
| `stops` | Arrêts (`ended_at` vide tant que l'arrêt est en cours) |
| `maintenance_requests` | Demandes d'intervention |
| `safety_checks` | Vérifications réglementaires et date de la dernière |

## API

| Méthode | Route | Rôle |
|---|---|---|
| GET | `/health` | Santé de l'API et de la base |
| GET | `/api/machines`, `/api/machines/{id}` | Machines et état actuel |
| GET | `/api/stop-causes` | Causes d'arrêt |
| GET / POST | `/api/stops` | Liste et déclaration d'arrêts |
| POST | `/api/stops/{id}/end` | Fin d'un arrêt |
| GET | `/api/production/daily` | Production par jour |
| GET | `/api/oee?date=AAAA-MM-JJ` | TRS du jour par machine |
| GET | `/api/maintenance/requests` | Demandes d'intervention |
| GET | `/api/safety/checks` | Vérifications et échéances |

Les erreurs ont toutes le format `{"error": "message"}`. Une route pas encore faite répond `501` avec le code de son ticket.

## Configuration

| Variable | Défaut | Rôle |
|---|---|---|
| `DATABASE_URL` | base locale `atelier` | Connexion PostgreSQL |
| `PORT` | `8000` | Port de l'API |
| `FACTORY_DIR` | `../config/usine` | Dossier des fichiers YAML |
| `SEED_DAYS` | `7` | Jours d'historique fictif |
