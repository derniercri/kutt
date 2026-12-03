# Déploiement

Hébergée sur la Forge Dernier Cri (Dokploy) : https://deploy.dcri.dev (VPN). Procédure et
exploitation : runbook dc-forge `docs/runbooks/dokploy-app.md` ; variables par `app-env.py`
(jamais `application-saveEnvironment`, `compose-saveEnvironment` ni `env` de `compose-update` du MCP,
qui masquent les valeurs et remplacent toutes les variables).

| | |
|---|---|
| Branche déployée | `develop` (déploiement automatique à chaque merge) |
| Projet / environnement | `kutt` (`dNISo9vGNHLaaMrfscxbb`) / `production` (`5AXYdC6ZWoWEQ6sj2EDbe`) |
| App | `kutt-5749id` (`X0p35R9yJ2tmV1nX2kv3Q`), `Dockerfile` (`node:12-alpine`), mémoire 512 Mio |
| Redis | `kutt-redis-phipu3` (`20RCMKnyYXIvhtf6iFVBM`), `redis:8`, 128 Mio, `maxmemory-policy noeviction` ; **pas sauvegardé** (usage : cache et file de visites Bull) |
| Démarrage | `npm start` (migrations Knex puis serveur) ; route de santé `/api/v2/health` |
| Base | `kutt-db-xe8cuw` (`94mE5a6AIEAOdg28tzHbK`), `postgres:17` ; sauvegarde `KzvbGhgVfB4iOnrKNEuZV` quotidienne (2h30) vers `scaleway-nl-ams`, 30 conservées |
| Domaines | `kutt.dcri.io` (`ZaiKJ4EPUB0g58qDEtqWc`, port 3000), réservé par Backstage pour `component:github/kutt` ; `kutt.apps.dcri.dev` (`xD-s4nVGlzgFpYHANYrq_`), domaine d'essai |
| Surveillance | monitor Oh Dear « Kutt - URL Shortener » (`64354`) sur `https://kutt.dcri.io` |

Node 12 est conservé volontairement pour la migration : Nixpacks ne sait pas le fournir (il construit
en Node 18), d'où le `Dockerfile`. La montée de version de Node est une tâche à part.

## Variables

Noms seulement ; valeurs dans Dokploy.

| Variable | Source |
|---|---|
| `DATABASE_URL` | construite par `app-env.py --database 94mE5a6AIEAOdg28tzHbK` |
| `REDIS_URL` | construite par `app-env.py --redis 20RCMKnyYXIvhtf6iFVBM` |
| `JWT_SECRET`, `MAIL_*` | reprises de Scalingo |
| `DEFAULT_DOMAIN` | `kutt.dcri.io` |
| `ADMIN_EMAILS`, `CONTACT_EMAIL`, `REPORT_EMAIL`, `SITE_NAME`, `LINK_LENGTH`, `USER_LIMIT_PER_DAY`, `DEFAULT_MAX_STATS_PER_LINK`, `DISALLOW_*`, `CUSTOM_DOMAIN_USE_HTTPS` | reprises de Scalingo |
| `PORT`, `NODE_ENV` | `3000`, `production` |

## Historique

- 2026-12-02 : migration depuis Scalingo (`dc-url-shortener`). Gel du web Scalingo, import des données
  (12 liens, 11 utilisateurs, 10 visites) par une Schedule temporaire, supprimée. App en ligne sur
  `kutt.dcri.io`.
- 2026-12-03 : enregistrement apex `dcri.io` (ALIAS DNSimple vers Scalingo) retiré. Les anciens liens
  `dcri.io/xxxxxx` sont abandonnés (décision assumée) ; seuls les liens `kutt.dcri.io/xxxxxx` fonctionnent.
  Aucun export des données de Scalingo n'est conservé (décision de l'utilisateur).
- 2026-12-03 : app Scalingo `dc-url-shortener` et ses addons supprimés. Monitor Oh Dear existant repointé
  sur `kutt.dcri.io` (vérifié : uptime, certificat et DNS au vert). Économie ajoutée au suivi des coûts :
  28,80 € HT par mois (facture Scalingo de novembre 2026). Migration terminée.
