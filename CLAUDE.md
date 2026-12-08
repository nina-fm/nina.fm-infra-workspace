# CLAUDE.md — nina.fm-infra-workspace

Guidelines globales pour tous les repos du workspace infra Nina.fm.
Ces règles s'appliquent à tous les repos sauf mention contraire.

> Ce fichier est lu en **cascade** par Claude depuis n'importe quel repo du workspace.
> Voir `WORKSPACE.md` pour l'infrastructure, l'écosystème et le workflow git.

---

## Workflow Git & GitHub

- **GitHub** : tout passe par le CLI `gh` (PRs, merges, issues, réglages) — ce workspace n'a pas de serveur MCP
- **Merger une PR** : `gh pr merge --squash --delete-branch <numéro>` — jamais `git merge` + `git push`
- **Squash merge** sur `main` — un commit par PR, historique propre
- **Pas de changeset** : les repos infra n'ont ni `package.json` ni versionnement — l'historique, c'est le message du squash (Conventional Commits) et la description de la PR
- **Sync avant de tirer une branche** : `git pull origin main` avant `git checkout -b`
- **Suppression automatique des branches** au merge (`delete_branch_on_merge` activé sur tous les repos)
- **Mémoire projet** : consigner les conventions dans `CLAUDE.md` (workspace ou repo) — jamais dans la mémoire user (`~/.claude/`) sauf préférences vraiment personnelles
- **Workflows d'un même push** : ils tournent en parallèle, `needs:` ne lie que les jobs d'un même workflow. Un déploiement qui doit attendre la validation l'appelle (`uses: ./.github/workflows/validate.yml`, `workflow_call`) puis `needs: validate` (nina.fm-backup#15). Le statut d'un run peut rester `in_progress` plusieurs minutes après la fin de ses jobs : lire les jobs (`gh run view <id> --json jobs`)

## Serveur

- **Lecture seule** par `ninsh "<cmd>"` ; `sudo` y demande un mot de passe, il se lance par Vincent. Aucun secret en sortie (`.env`, `docker inspect` Env, config Alloy, `account.conf` d'acme) : comparer par hash, ne sortir que les noms de clés
- **Aucune écriture en prod, même jetable** (base de test, restauration d'essai, fichier temporaire) : CPU, disque et I/O sont partagés avec l'antenne. Les tests se font hors du serveur, sur une copie (nina.fm-backup#18)
- **Pas de `docker run` d'une image absente** pour un test : l'image reste sur le serveur. Tester depuis un conteneur existant (`docker exec … getent hosts`, `wget`)
- **`userland-proxy: false`** (nina.fm-backup#14) : un port publié sur `127.0.0.1` passe par le NAT, plus aucun `docker-proxy`, et rien n'écoute sur `::1`. nginx joint les services par `127.0.0.1`, jamais `localhost`, qu'il essaie d'abord en `::1` (nina.fm-webserver#1)
- **nginx ne résout ses upstreams qu'au démarrage** : un service recréé change d'IP, nginx lui répond 502 jusqu'à son propre redémarrage. Sans `down` au déploiement, le lier par `depends_on: { <svc>: { condition: service_started, restart: true } }` ; `depends_on` n'entre pas dans le hash compose, donc ce changement seul ne recrée rien. Coupure d'antenne de 2 min 19 s le 02/12/2026 : api et legacy recréés, `libretime-nginx` non (nina.fm-broadcast#9)
- **Redémarrer Docker** coupe le flux environ 1 min, et relance tous les conteneurs en même temps, sans tenir compte des `depends_on`. Il passe par « Deploy system config » (`restart_docker`), après accord : demander à Raph (LibreTime) avant tout ce qui touche la diffusion
- **Liquidsoap redémarré, antenne désynchronisée** : playout lui repousse la piste en cours (bug LibreTime 4.5.0, toujours sur `main`), l'antenne garde une piste de retard, et la lampe « On Air » s'éteint. `docker restart libretime-playout` ne corrige pas : il fait démarrer la piste en attente, puis la repousse. Corriger par `/var/nina/libretime/libretime-resync-playout.sh` (20 à 30 s de hors-ligne), que le déploiement lance s'il a recréé liquidsoap ou playout ; `nina-onair-check.sh` alerte par mail au-delà de 5 min (nina.fm-broadcast#10, nina.fm-backup#17). Le telnet de liquidsoap (`request.alive`, `request.metadata <rid>`) se lit depuis son conteneur
- **Mesurer un gain** : comparer des fenêtres de même durée, aux mêmes heures, sur Grafana Cloud (`ninafm.grafana.net`, depuis Chrome : `/api/datasources/proxy/uid/grafanacloud-prom/api/v1/query`, `avg_over_time(…[21h:1m] @ <ts>)`). Avant d'attribuer une variation, lister les commits de **tous** les repos sur la fenêtre : la baisse de CPU de 45 % à 22 % du 22/10 venait d'un index LibreTime, pas de nos réglages. Les métriques par cgroup (`nina_cgroup_*`) n'existent que depuis le 22/10/2026 10 h UTC
- **`nina-network` est partagé par toutes les stacks** (apps et LibreTime) : chaque nom de service y devient un alias DNS, et `postgres`, `redis`, `api` y désignent plusieurs conteneurs. Joindre par `container_name`, et laisser une base hors de ce réseau (nina.fm-auth#17)
- **Requête sur `libretime-postgres`** : pas de sous-requête corrélée sur `cc_schedule` (750 000 lignes, seul `starts` est indexé) ; filtrer par `starts`, puis `group by` en une passe (1 s au lieu de plusieurs minutes). Couper `ninsh` laisse la requête tourner : `pg_stat_activity`, puis `pg_cancel_backend(<pid>)` (nina.fm-faceb#77)
