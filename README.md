# RoomBook — API de réservation de salles (conteneurisée)

Architecture : `proxy` (nginx) → `api` (Flask/gunicorn) → `db` (PostgreSQL 16) + `cache` (Redis 7).
Deux réseaux isolés : `frontend` (proxy, api) et `backend` (api, db, cache).
Seul le proxy publie un port (8000).

## Lancer le projet en trois commandes

```bash
git clone <url-du-depot> roombook && cd roombook
cp .env.example .env            # puis renseigner les valeurs
docker compose up -d --build
```

Tester : `curl http://localhost:8000/salles`

## Commandes utiles

| Action | Commande |
|---|---|
| État des services | `docker compose ps` |
| Mise à l'échelle de l'API | `docker compose up -d --scale api=3` puis `docker compose restart proxy` |
| Adminer (port 8080) | `docker compose --profile outils up -d` |
| Publier l'image sur Docker Hub | `docker compose build` puis `docker compose push api` |
| Arrêter (données conservées) | `docker compose down` |
| Tout supprimer, données comprises | `docker compose down -v` |
