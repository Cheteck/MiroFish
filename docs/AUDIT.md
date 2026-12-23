# Audit MiroFish — Phase 2 (audit du code source)

- **Repository source** : `https://github.com/666ghj/MiroFish`
- **Fork de travail** : `https://github.com/Cheteck/MiroFish`
- **Clone local** : `E:\Projets\MiroFish-enhanced`
- **Branche** : `develop` (créée depuis `upstream/main`)
- **Commit audité** : `7657031` — `chore: update Star History (#832)` (2026-10-02)
- **Périmètre** : Phase 1 (fork/initialisation) + Phase 2 (audit code). Aucun fichier de code modifié dans cette phase ; seuls les documents d'audit sont ajoutés.
- **Langue du rapport** : français. Identifiants de fichiers/fonctions conservés tels quels.

---

## 1. Verdict

MiroFish est un projet monoprojet volumineux mais cohérent : backend Flask + frontend Vue 3/Vite, moteur OASIS, stockage fichier, Zep Cloud, génération de rapports par agent. Le code compile, le frontend build, et **130 tests backend passent**. Plusieurs mécanismes de résilience sont déjà présents et corrects (revue de curseurs de pagination, garde contre les boucles de pagination Zep, revendication atomique d'un état de simulation, terminaison d'arbre de processus).

En revanche, l'audit fait apparaître **1 critique (P0)**, **6 majeurs (P1)**, **11 importants (P2)** et **5 mineurs (P3)**. Les P0/P1 bloquent un usage production sans montée en charge sécuritaire, et deux sont des bugs fonctionnels reproductibles : boucle infinie de chunking et simulations mono-plateforme jamais prêtes.

Le dépôt ne contient **aucun dossier `docs/`**, pas de CI de test/lint/build, pas de tests frontend, et pas d'authentification. Le déploiement Docker utilise `npm run dev` en production.

### Synthèse par gravité

| Gravité | Nombre | Identifiants |
|---|---:|---|
| P0 — Critique (si exposé hors localhost) | 1 | S-01 |
| P1 — Majeur | 6 | B-01 à B-05, S-02 |
| P2 — Important | 11 | Q-01 à Q-06, O-01 à O-02, A-01 à A-02, S-03 |
| P3 — Mineur | 5 | D-01 à D-05 |
| **Total** | **23** | |

### Top 6 risques

1. **S-01** — Aucune authentification/autorisation, CORS `*`, serveur bind `0.0.0.0` : contrôle total de l'application par qui que ce soit atteignable réseau.
2. **B-01** — Boucle infinie dans `split_text_into_chunks` lorsque l'overlap est proche du chunk size ; atteignable via `POST /api/graph/build` (`chunk_overlap=499` avec `chunk_size=500`).
3. **B-02** — Une simulation mono-plateforme (Twitter seul ou Reddit seul) est toujours considérée comme non préparée : le profil manquant de la plateforme désactivée est exigé.
4. **B-03** — Deux requêtes `/prepare` concurrentes peuvent démarrer deux tâches de préparation : appels LLM dupliqués et écritures concurrentes.
5. **B-04** — Le lecteur d'actions JSONL perd définitivement la ligne partielle en fin de fichier, y compris `simulation_end` : actions et comptes faux.
6. **B-05** — Aucune reprise après redémarrage ni récupération des processus orphelins ; le nettoyage terminé arrête toutes les simulations, et un `SIGKILL` laisse des processus orphelins avec un état `RUNNING` périmé.

---

## 2. Périmètre, méthode et limites

### 2.1 Ce qui a été inspecté

- Inventaire complet : 128 fichiers hors `.git`, dont 24 modules backend, 59 routes API (`graph.py` 10, `report.py` 18, `simulation.py` 31), 26 fichiers frontend (`src/`), scripts OASIS, Docker, CI, i18n, tests.
- Lecture des chemins critiques : `file_parser.py`, `text_processor.py`, `graph_builder.py`, `ontology_generator.py`, `simulation_manager.py`, `simulation_runner.py`, `simulation_ipc.py`, `models/project.py`, `models/task.py`, `api/simulation.py`, `api/graph.py`, `api/report.py`, `config.py`, `app/__init__.py`, `llm_client.py`, `zep_graph_memory_updater.py`, `zep_lifecycle.py`, `Dockerfile`, `docker-compose.yml`, workflows.
- Exécutions : installation (`npm ci`, `uv sync --python 3.12`), build frontend, lancement backend, `pytest`, probes de reproductibilité.
- Revue non faite ligne à ligne : `report_agent.py` (2 619 lignes) et les 2 878 lignes de `api/simulation.py` ont été parcourues par structure/points d'entrée, pas chaque branche métier. Les constats sur ces fichiers portent sur des motifs observables (taille, gestion d'erreurs, perf), pas sur une preuve de chaque chemin.

### 2.2 Limites explicites

- **Aucune clé LLM/Zep réelle** : les fonctions dépendant d'un appel fournisseur ne sont pas validées en bout à bout. Le backend démarre avec des placeholders, mais un appel réel (ontology, graph, simulation, report) reste non testé.
- **Aucune simulation réelle exécutée** : les probes utilisent des fichiers et des fonctions isolés. Le comportement OASIS/Zep réel (ingestion, batches, agents) n'est pas certifié.
- **Docker non buildé** dans cette phase : le Dockerfile a été lu, pas exécuté.
- **Pas de modification de code** : la phase 2 produit des constats et un plan ; les correctifs appartiennent aux phases suivantes, avec tests.

### 2.3 Environnement et vérifications

| Élément | Valeur / résultat |
|---|---|
| Node / npm | v26.12.1 / 11.20.0 (manifeste : `>=18`) |
| Python système | 3.14.9 — **hors fourchette** du projet (`>=3.11,<3.13`) |
| Python utilisé | 3.12.16 téléchargé par uv |
| uv | 0.13.9 |
| Backend | `uv sync --python 3.12` OK, `.venv` créé |
| Frontend | `npm ci` + `npm run build` OK (691 modules, avertissement de chunk > 500 kB uniquement) |
| Tests backend | `uv run pytest -q` → **130 passed**, 6 warnings (SyntaxWarning de `zep_cloud`), 8.04 s |
| Backend réel | démarrage Flask, `GET /health` → `200 {"status":"ok"}` ; arrêté après test |
| Docker | non construit (phase ultérieure) |
| Secrets | `.env` créé depuis `.env.example` avec des placeholders ; aucune clé réelle |

Les warnings `SyntaxWarning` de `zep_cloud` viennent de séquences d'échappement dans les types du fournisseur, pas du code MiroFish. Ils sont bruyants mais non bloquants.

---

## 3. Constats

Chaque constat contient la description, le fichier/ligne, la gravité, l'impact, la solution et le test de vérification.

### P0 — Critique

#### S-01 — Aucune authentification/autorisation, CORS ouvert, bind réseau large

- **Description** : l'application n'implémente ni login, ni session/JWT, ni vérification de propriété des projets/simulations/reports. `CORS(app, origins="*")` autorise tout site web. Le backend écoute sur `0.0.0.0:5001` (`backend/run.py:40-45`) et le frontend Vite tourne avec `--host` (`package.json`, `vite.config.js`). Le Docker mappe les ports sur toutes les interfaces (`docker-compose.yml:9-11`).
- **Fichier/ligne** : `backend/app/__init__.py:43` ; `backend/run.py:40-45` ; `backend/app/api/*.py` (59 routes, aucune dépendance d'auth) ; `docker-compose.yml:9-11`.
- **Gravité** : **P0** en déploiement non local ; en usage strictement local, risque plus faible mais la conception ne l'assume pas.
- **Impact** : n'importe qui sur le réseau peut créer/démarrer des simulations, lire des rapports, interroger des agents, supprimer des projets et des graphiques Zep, et générer des coûts LLM/Zep. C'est un contrôle total, pas un simple fuite d'information.
- **Solution** : authentification obligatoire (session sécurisée ou JWT), autorisation par projet/simulation/report, CORS en liste blanche, bind par défaut `127.0.0.1` ou reverse proxy avec TLS/firewall, rate limiting, quotas LLM/Zep. Si l'application reste mono-utilisateur locale, le documenter explicitement et empêcher l'écoute réseau.
- **Test** : requête sans token → 401 ; token utilisateur A sur la ressource de B → 403 ; origin non autorisée → refus CORS ; `/api/project/list` sans auth → 401.

### P1 — Majeur

#### B-01 — Boucle infinie / régression dans `split_text_into_chunks`

- **Description** : la boucle avance de `end - overlap`. Si un séparateur est trouvé après 30 % du chunk mais que `overlap` est supérieur à l'avancement réel, `start` recule. Avec `chunk_size=500` et `overlap=499`, un texte contenant des `。` déclenche un mouvement en arrière et ne termine pas. L'API ne refuse que `overlap < chunk_size`, donc `overlap=499` est accepté.
- **Fichier/ligne** : `backend/app/utils/file_parser.py:183-200` (bloc 199-200) ; validation `backend/app/api/graph.py:589-599` ; appel `backend/app/api/graph.py:671-675`.
- **Gravité** : **P1** — blocage indéfini d'un thread, ralentissement/DoS, build perdu.
- **Preuve exécutée** : `timeout 3 uv run python` avec `chunk_size=500, overlap=499` et un texte répété de `。` → code de sortie **124** (boucle bloquée), aucun retour.
- **Impact** : un simple appel `POST /api/graph/build` avec `chunk_overlap=499` bloque un worker Flask ; plusieurs requêtes épuisent les threads. L'utilisateur voit un build infini, pas une erreur.
- **Solution** : valider `0 <= overlap <= chunk_size * 0.3` (ou plafonner), et surtout ajouter une garde dans la boucle : mémoriser `previous_start`, lever `ValueError` si `start <= previous_start`, borner les itérations. Ne pas se contenter de la validation API : la fonction est utilisable directement.
- **Test** : unitaire `split_text_into_chunks(text, 500, 499)` doit lever/terminer en temps borné ; test API `400` pour overlap > 30 % ; test avec texte vide, 1 caractère, sauts de ligne, Unicode/emoji.

#### B-02 — Simulation mono-plateforme impossible à préparer/démarrer

- **Description** : `_check_simulation_prepared` exige **quatre** fichiers, dont `twitter_profiles.csv` et `reddit_profiles.json`, même si une plateforme est désactivée. `prepare_simulation` n'écrit que les plateformes activées (`enable_reddit` → JSON, `enable_twitter` → CSV). Conséquence : avec `enable_twitter=false`, `twitter_profiles.csv` manque toujours et le statut reste « non préparé » ; idem pour Reddit seul.
- **Fichier/ligne** : `backend/app/api/simulation.py:296-301` (liste `required_files`) ; `backend/app/services/simulation_manager.py:381-394` (écritures conditionnelles) ; consommation dans `backend/app/api/simulation.py:1588-1678` (`/start`).
- **Gravité** : **P1** — fonctionnalité cassée pour une configuration légitime et documentée.
- **Preuve exécutée** : dossier simulé Reddit-only avec `state.json`, `simulation_config.json`, `reddit_profiles.json`, sans `twitter_profiles.csv` → `_check_simulation_prepared` renvoie `False`, `missing_files=['twitter_profiles.csv']`.
- **Impact** : l'utilisateur ne peut pas utiliser une simulation mono-plateforme ; il est forcé d'activer les deux plateformes, ce qui double le coût et la charge. Le frontend doit donc masquer ou corriger ce cas.
- **Solution** : calculer la liste des fichiers requis à partir de `state.enable_twitter`/`enable_reddit`, et vérifier le contenu/comptage des profils, pas seulement l'existence. Ajouter un test pour chaque combinaison (Twitter seul, Reddit seul, les deux).
- **Test** : tableau de 3 configurations × (`prepare` puis `start`) ; réponse attendue `ready` et démarrage réussi avec mocks Zep/OASIS.

#### B-03 — Préparation simultanée dupliquée (TOCTOU)

- **Description** : `/prepare` vérifie si le simulation est déjà prête, puis crée une tâche et lance un thread, sans verrou par simulation. Deux requêtes concurrentes peuvent passer toutes les deux le contrôle et démarrer deux préparations, avec écritures sur les mêmes fichiers de profils/config et appels LLM en double.
- **Fichier/ligne** : `backend/app/api/simulation.py:458-476` (contrôle), `520-532` (tâche/état), `645-647` (thread) ; pas de verrou `simulation_id` dans le handler.
- **Gravité** : **P1** — coût LLM doublé, écritures concurrentes, état incohérent.
- **Impact** : profils en double, `state.json` écrasé, configuration générée deux fois, possible échec partiel ; le frontend peut afficher deux tâches.
- **Solution** : verrou par simulation (ou table d'claims atomiques) ; transition `CREATED/FAILED → PREPARING` atomique ; si déjà `PREPARING`, renvoyer la tâche existante en `202` ou `409` explicite. Réutiliser le patron de verrou projet existant (`backend/app/api/graph.py:105-107`) adapté aux simulations.
- **Test** : deux `POST /prepare` parallèles sur le même sim → une seule exécution, une seule écriture de profils, pas de doublon ; test avec compteur d'appels LLM.

#### B-04 — Ligne JSONL partielle perdue définitivement

- **Description** : `_read_action_log` lit le fichier, et sur `json.JSONDecodeError` fait `pass`, puis renvoie `f.tell()`. Si la ligne courante est partielle (pas encore de `\n`), la position est avancée jusqu'au EOF. Quand le écrivain termine la ligne, le lecteur ne la relit pas : l'action (ou l'événement `simulation_end`) est perdue.
- **Fichier/ligne** : `backend/app/services/simulation_runner.py:792-876`, notamment `874-875` (`except json.JSONDecodeError: pass`) et `876` (`return f.tell()`).
- **Gravité** : **P1** — perte de données de simulation, comptes/rounds faux, risque de non-détection de fin.
- **Preuve exécutée** : fichier avec une action valide + une ligne tronquée ; première lecture → 1 action, position 297 ; ajout de la fin de ligne → seconde lecture → toujours 1 action, position 384. Résultat : `LOST_LINE`.
- **Impact** : le dernier agent d'une ligne peut manquer ; si `simulation_end` est tronqué au moment de la lecture, le monitor ne voit pas la fin de plateforme. Les compteurs et le rapport peuvent être incomplets.
- **Solution** : ne valider l'offset que sur des lignes complètes terminées par `\n` ; sur erreur JSON à l'EOF, revenir au dernier `\n` et conserver l'offset précédent, ou lire par blocs avec `readline()` et renvoyer l'offset de début de ligne incomplète. Mettre aussi le même correctif pour `_read_actions_from_file` (lecture stateless, mais cohérence).
- **Test** : écrire action 1 + ligne partielle, lire, compléter la ligne, relire → 2 actions et événement `simulation_end` détecté ; test avec écriture concurrente simulée.

#### B-05 — Pas de reprise après redémarrage, pas de récupération des orphelins

- **Description** : l'état métier (`state.json`) et l'état d'exécution (`run_state.json`) sont persistés, mais il n'y a ni checkpoint périodique, ni reprise, ni réaper. `register_cleanup` branche `SIGTERM`/`SIGINT`/`SIGHUP`/`atexit` sur `cleanup_all_simulations`, qui arrête toutes les simulations. Un `SIGKILL`/coupure côté backend laisse le processus enfant (détaché via `start_new_session`) et un `run_state.json` à `RUNNING` sans monitor. Le redémarrage ne rattache pas au processus existant.
- **Fichier/ligne** : `backend/app/services/simulation_runner.py:1585-1609` (nettoyage/signaux), `301-354` (chargement d'un état `RUNNING` sans vérifier un processus), `964-1084` (arrêt/finalisation), `537-549` (`start_new_session=True`).
- **Gravité** : **P1** — non-respect d'une exigence explicite de persistance/reprise, risque d'orphelins et d'états fantômes.
- **Impact** : redémarrage normal = simulations arrêtées (pas de reprise) ; `SIGKILL` = processus simulant encore en tâche de fond avec état `RUNNING`, `/start` peut refuser (état actif) et `/stop` peut marquer `STOPPED` sans tuer l'orphelin. Les résultats déjà produits peuvent rester sur disque, mais la coordination est perdue.
- **Solution** : choisir et documenter une politique : (a) superviseur durable avec PID/heartbeat, réaper au démarrage, reprise depuis un checkpoint ; ou (b) arrêt explicite et marquage `FAILED`/`STOPPED` au redémarrage, sans orphelins. Dans les deux cas : checkpoint par round, écriteurs atomiques, idempotence des commandes IPC, reaper qui compare PID/process group et `run_state`.
- **Test** : `SIGTERM` + redémarrage → comportement documenté ; `SIGKILL` + redémarrage → reaper tue/ignore l'orphelin et corrige l'état ; reprise depuis checkpoint si (a).

#### S-02 — Tracebacks complets renvoyés au client

- **Description** : 52 occurrences de `traceback.format_exc()` dans les réponses API (dont `api/simulation.py:119`, `152`, `266`). Le serveur renvoie chemins absolus, noms de fonctions, messages internes et parfois des détails fournisseur au navigateur.
- **Fichier/ligne** : `backend/app/api/simulation.py:114-120`, `147-153`, `261-267` et 49 autres endroits ; `grep -RIn "traceback.format_exc" backend/app/api | wc -l` → **52**.
- **Gravité** : **P1** — divulgation d'information interne, aidant l'attaquant ; combinée à S-01, cela facilite l'exploration.
- **Impact** : fuite de structure interne, chemins, versions de dépendances, messages d'erreur LLM/Zep ; exposition inutile même derrière un reverse proxy.
- **Solution** : envelope d'erreur standard (`error_id`, `message` générique, détails côté serveur), corrélation ID, logs serveur ; mapper les exceptions connues (400/404/409/422/502) ; supprimer les `traceback` des réponses. Garder les endpoints qui already le font bien (`api/graph.py:394-443` retourne un message générique pour l'ontology) comme référence.
- **Test** : forcer une 500 (chemin inexistant, fichier corrompu) et vérifier qu'aucune réponse ne contient `Traceback`, `C:\`, `/app/` ou un chemin absolu ; test intégration sur 3 endpoints représentatifs.

### P2 — Important

#### Q-01 — Paramètres non validés (parallelism, booléens, limites)

- **Description** : `parallel_profile_count` est lu sans type/plage ; `use_llm_for_profiles` accepte n'importe quelle valeur truthy ; `limit` de l'historique n'a pas de borne. Un `0`/négatif ou un nombre énorme peut dégrader le générateur ; une chaîne `"false"` est truthy ; un `limit` énorme charge tout.
- **Fichier/ligne** : `backend/app/api/simulation.py:497-499`, `947-950`.
- **Gravité** : **P2** — épuisement de ressources/coûts, comportement imprévisible.
- **Impact** : génération parallèle agressive, mémoire/CPU, requêtes LLM en rafale ; réponse historique sur un gros jeu de données.
- **Solution** : modèle de validation (Pydantic ou helpers explicites) : entier 1..N (par ex. 1..20), booléen strict, `limit` 1..200, rejet `422`. Appliquer aussi à `max_rounds` (déjà partiellement validé) et aux autres paramètres de simulation.
- **Test** : table de cas invalides → 400/422 ; cas limites valides acceptés ; test d'intégration avec compteur de workers.

#### Q-02 — Écritures JSON non atomiques et lecture non tolérante

- **Description** : `save_project`, `_save_simulation_state` et `_save_run_state` écrivent directement avec `open(..., 'w')`. Un crash pendant l'écriture laisse un JSON tronqué ; pas de `tempfile` + `fsync` + `os.replace`. Les lectures lèvent l'erreur JSON sans sauvegarde.
- **Fichier/ligne** : `backend/app/models/project.py:174-180`, `198-201` ; `backend/app/services/simulation_manager.py:158-168` ; `backend/app/services/simulation_runner.py:356-368`.
- **Gravité** : **P2** — perte de projet/état au démarrage ou après crash.
- **Impact** : fichier `project.json` ou `state.json` invalide → projet inaccessible/500, simulation perte de contexte ; pas de moyen de récupérer la version précédente.
- **Solution** : helper `atomic_write_json` (temporaire dans le même répertoire, `flush`+`fsync`, `os.replace`), verrou par ressource, sauvegarde `.bak`, lecture avec fallback et erreur claire. Appliquer aussi aux fichiers de profils/config écrits par le runner.
- **Test** : simulation d'écriture interrompue (écrire 50 % puis kill) → ancien fichier intact ou `.bak` valide ; test unitaire du helper.

#### Q-03 — `TaskManager` : lecture non verrouillée et tâches non purgées

- **Description** : `get_task` retourne l'objet `Task` mutables sans copie sous verrou ; `update_task` le modifie sous verrou. `cleanup_old_tasks` existe mais **n'est appelé nulle part** (grep : définition seule). Les tâches restent donc en mémoire indéfiniment ; toutes sont perdues au redémarrage.
- **Fichier/ligne** : `backend/app/models/task.py:103-106`, `128-145`, `174-186`.
- **Gravité** : **P2** — fuite de mémoire lente, lectures incohérentes, état de tâche non persistant.
- **Impact** : à terme, croissance de la mémoire du process ; un lecteur peut observer un état partiel ; après redémarrage, les tâches de préparation/build disparaissent alors que le travail continue en thread.
- **Solution** : retourner un snapshot/dict sous verrou (ou verrouiller l'accès), TTL/cleanup planifié (thread ou tâche périodique), et persistance des tâches si le travail doit survivre au redémarrage ; sinon documents que les tâches sont monotemps.
- **Test** : lecture concurrente pendant mise à jour → snapshot cohérent ; test TTL/cleanup → pas de fuite ; test redémarrage documenté.

#### Q-04 — Performances : N+1 historique, actions non paginées, lectures multiples

- **Description** : `get_simulation_history` boucle sur toutes les simulations et, pour chacune, lit la config, le run_state et appelle `_get_report_id_for_simulation`, qui parcourt tout le répertoire `reports`. `/run-status/detail` rappelle `get_all_actions` plusieurs fois (global, twitter, reddit, round courant) sans pagination. Les actions sont lues en entier, y compris des millions de lignes potentiellement.
- **Fichier/ligne** : `backend/app/api/simulation.py:852-908`, `949-1008`, `1923-2000` ; `backend/app/services/simulation_runner.py:1155-1260`.
- **Gravité** : **P2** — latence, charge disque/CPU, réponses gigantesques, polling frontend amplifié.
- **Impact** : l'interface devient lente avec l'historique ; un simulateur long produit un payload énorme sur chaque rafraîchissement ; risque de timeout/timeout côté frontend.
- **Solution** : indexer les reports par `simulation_id` (SQLite/JSON), limiter/localement agréger la liste, paginer les actions (`limit`/cursor, agrégats depuis `run_state.json`), éviter les lectures multiples (une passe), mettre en cache les compteurs, et surveiller la taille des réponses.
- **Test** : bench 100 simulations + 100 reports ; 10 000 actions → latence/taille bornées ; test d'API paginée.

#### O-01 — Docker « production » qui exécute le mode dev

- **Description** : le `Dockerfile` finit par `CMD ["npm", "run", "dev"]` (Vite dev + Flask dev, sans WSGI/serveur HTTP production), tourne en root, sans `HEALTHCHECK`, sans utilisateur non-root, sans limite de ressources, et le compose n'ajoute pas de healthcheck. Les volumes et secrets passent par `.env`.
- **Fichier/ligne** : `Dockerfile:26-29` ; `docker-compose.yml:1-14`.
- **Gravité** : **P2** — écart entre usage local et production, surface de risque et observabilité.
- **Impact** : HMR/dev server en prod, pas de healthcheck fiable, root dans le conteneur, pas de limite CPU/RAM, redémarrage générique.
- **Solution** : build multi-stade, `npm run build`, servir les statiques par le backend ou un serveur nginx, gunicorn/waitress pour Flask, utilisateur non-root, healthcheck `/health` + dépendances, `read_only` si possible, limites mémoire/CPU, secrets via secret manager, graceful shutdown.
- **Test** : `docker build` + run, `/health` 200, processus non-root, lecture seule vérifiée, arrêt SIGTERM propre.

#### O-02 — CI incomplète

- **Description** : `.github/workflows` ne contient que `docker-image.yml` et `update-star-history.yml`. Aucun workflow ne lance lint, type checking, pytest, tests frontend, build frontend, scan de dépendances ou build Docker sur les PR.
- **Fichier/ligne** : `.github/workflows/` (2 fichiers).
- **Gravité** : **P2** — régressions et failles dépendances entrent dans `main` sans contrôle.
- **Impact** : les 130 tests passent localement mais rien ne l'oblige ; la qualité dépend de la discipline du mainteneur.
- **Solution** : workflow PR : ruff/ruff format, mypy (ou pyright), pytest matriciel 3.11/3.12, npm lint/typecheck/test frontend, build Vite, `npm audit`/OSV, build Docker, caches; checks requis avant merge. Garder les checks non bloquants explicitement justifiés.
- **Test** : PR avec test rouge → CI échoue et merge bloqué ; PR propre → tous les checks verts.

#### Q-05 — Aucun test frontend ni lint

- **Description** : `frontend/package.json` n'expose que `dev`, `build`, `preview`. Pas de Vitest/Jest/Testing Library, pas de Playwright, pas de ESLint/Prettier. Les tests backend sont 18 fichiers, mais aucun test composant/E2E.
- **Fichier/ligne** : `frontend/package.json` (scripts et dépendances) ; `backend/tests/` (18 fichiers).
- **Gravité** : **P2** — régressions UI/i18n/état non détectées ; refactor frontend risqué.
- **Impact** : les changements de store/router/composants peuvent casser l'UI sans détection ; pas de test du parcours création→préparation→simulation→rapport.
- **Solution** : ajouter Vitest + Vue Test Utils pour les composants/store, Playwright pour un E2E avec backend mocké ou docker compose, ESLint/Prettier, et intégrer en CI. Prioriser le parcours critique et les états d'erreur.
- **Test** : composants de progression/erreurs ; E2E mocké de création de projet, préparation et statut ; CI bloquante.

#### Q-06 — i18n limitée à anglais/chinois, pas de français/arabe/RTL

- **Description** : `locales/` ne contient que `en.json`, `zh.json` et `languages.json`. Le français et l'arabe ne sont pas fournis ; le support RTL n'est pas implémenté/verifié. Le prompt cible explicitement FR/AR/RTL.
- **Fichier/ligne** : `locales/en.json`, `locales/zh.json`, `locales/languages.json` ; `frontend/src/i18n/index.js`.
- **Gravité** : **P2** — écart avec les exigences produit, UX pour une partie des utilisateurs.
- **Impact** : pas de interface FR/AR ; RTL non testé (alignements, graphiques, tableaux, dates).
- **Solution** : ajouter `fr`/`ar`, vérifier que les clés sont complètes, utiliser les propriétés CSS logiques (`margin-inline`, `padding-inline`, `direction: rtl`), tester les composants clés et les graphiques, ajouter un test de complétude des clés.
- **Test** : bascule de langue, absence de clés manquantes, rendu RTL (screenshot/assertions layout), pseudo-localisation.

#### A-01 — Couplage direct à Zep, pas d'abstraction mémoire/graph

- **Description** : le backend appelle directement Zep via `ZepEntityReader`, `ZepGraphMemoryManager`, `ZepGraphMemoryUpdater`, `utils/zep.py`, `zep_lifecycle.py`, `zep_paging.py`. Il n'existe pas d'interface `MemoryProvider`/`GraphRepository` injectée ; les tests mockent le client, mais l'architecture reste couplée.
- **Fichier/ligne** : `backend/app/services/simulation_manager.py:17-18` et usages ; `backend/app/services/zep_graph_memory_updater.py` ; `backend/app/utils/zep.py` ; `backend/app/utils/zep_lifecycle.py`.
- **Gravité** : **P2** — dette d'architecture et rigidité (exigence Phase 5.6/7).
- **Impact** : remplacer Zep ou ajouter un stockage local/alternatif nécessite de modifier de nombreux services ; les tests d'intégration sont dépendants au contrat SDK.
- **Solution** : définir des interfaces (`MemoryReader`, `MemoryWriter`, `GraphStore`) et adapter Zep ; injecter via l'application factory/factory de services ; garder Zep comme implémentation par défaut ; tests de contrat avec faux fournisseur ; documenter les garanties (ordering, retry, idempotence).
- **Test** : tests API avec faux provider ; test de migration/conformance entre deux adaptateurs.

#### A-02 — Objets trop gros / violations SRP dans le code métier

- **Description** : `api/simulation.py` fait 2 878 lignes et 31 routes (orchestration, profils, config, statuts, historique, téléchargement) ; `report_agent.py` 2 619 lignes (logging, modèles, planification, RÉACT, génération, chat, manager) ; `simulation_runner.py` 2 033 lignes (processus, monitoring, IPC, finalisation, interview). Les responsabilités sont mélangées.
- **Fichier/ligne** : `backend/app/api/simulation.py:1-2878` ; `backend/app/services/report_agent.py:1-2619` ; `backend/app/services/simulation_runner.py:1-2033`.
- **Gravité** : **P2** — dette structurelle, difficulté de test/review, risque de régression.
- **Impact** : un changement de statut ou de rapport touche de gros fichiers ; les tests ciblés sont moins simples ; les corrections nécessitent des refactors progressifs.
- **Solution** : découper par responsabilité (lifecycle, profils, config, historique/lectures; rapport: loggers, modèles, planner, section generator, manager; runner: process supervisor, log tailer, IPC, finalization). Introduire des tests de caractérisation avant refactor ; ne pas changer le comportement observable au passage. Mapping SOLID : SRP (fichiers trop multi-rapports), OCP (branches de statut/plattforme), DIP (dépendances concrètes Zep/Flask).
- **Test** : tests de caractérisation avant/après ; couverture sur les modules extraits ; vérification des contrats API.

#### S-03 — Dépendances : vulnérabilités npm connues, pas de scan CI

- **Description** : à l'installation, `npm audit` signale 2 vulnérabilités critiques à la racine et 13 dans le frontend (1 modérée, 11 haute, 1 critique) — le détail exact dépend de l'arbre résolu. Aucun scan de dépendances n'est intégré à la CI.
- **Fichier/ligne** : `package.json`, `frontend/package.json`, `package-lock.json`, `frontend/package-lock.json` ; `.github/workflows/`.
- **Gravité** : **P2** — dépendances vulnérables, exploitabilité dépend de l'usage ; à traiter avant exposition.
- **Impact** : risque d'exécution de code/commandes via des dépendances transitives ; pas de détection automatique.
- **Solution** : `npm audit fix`/overrides ciblés, régénération des lockfiles, revue des mise à jour majeures, ajouter `npm audit --audit-level=high`/OSV/ Dependabot dans la CI ; politique d'exceptions documentée. Ne pas supprimer les tests ni ignorer les alertes sans justification.
- **Test** : `npm audit --audit-level=high` sans vulnérabilités critiques/hautes (ou exceptions justifiées) ; scan OSV vert en CI.

### P3 — Mineur

#### D-01 — Chaînes chinoises codées en dur et chemins de fichiers dans le texte injecté

- **Description** : `extract_from_multiple` préfixe les documents par `=== 文档 i: ...` et inclut le chemin complet en cas d'échec dans le texte envoyé à l'LLM. Le label est hard-codé, indépendant de la langue.
- **Fichier/ligne** : `backend/app/utils/file_parser.py:150-158`.
- **Gravité** : **P3** — qualité/i18n et fuite légère de chemins vers le fournisseur LLM.
- **Impact** : prompts mélangés, chemins serveur exposés au modèle, messages d'erreur peu propres.
- **Solution** : libellés localisés (`t()`) ou identifiants de document, pas de chemin absolu ; filtrer/normaliser les chemins ; test i18n.
- **Test** : extraction multi-fichiers en FR/EN → préfixe localisé, aucun chemin absolu dans le texte renvoyé.

#### D-02 — `project_id` non validé avant usage comme chemin

- **Description** : `_get_project_dir` concatène `project_id` sans format attendu ; `delete_project` supprime le répertoire. Les routes actuelles utilisent des IDs générés par le serveur (`proj_<12 hex>`), mais aucune validation/defense en profondeur n'existe ; un id malformé ou encodé pourrait sortir du répertoire de projets.
- **Fichier/ligne** : `backend/app/models/project.py:119-121`, `238-254` ; `backend/app/api/graph.py:166-210`.
- **Gravité** : **P3** — exposition limitée par le routeur, mais robustesse/security par défaut insuffisante.
- **Impact** : risque de path traversal/suppression hors périmètre si le contrat d'ID évolue ou si un proxy/routeur autorise des séparateurs ; pas de vérification que le chemin reste sous `PROJECTS_DIR`.
- **Solution** : valider le format (`^proj_[a-f0-9]{12}$` ou UUID), résoudre le chemin et vérifier le préfixe absolu, rejeter 400/404 ; appliquer à tous les endpoints (get/reset/delete/save). Tests avec `../`, chemin absolu, encodages.
- **Test** : requêtes malformées → 400, aucune suppression hors `PROJECTS_DIR`.

#### D-03 — Erreurs silencieuses / fichiers IPC mortels

- **Description** : `poll_commands` ignore les fichiers de commande illisibles et continue (`simulation_ipc.py:351-358`) sans les quarantainer ni les alerter ; les commandes mortes peuvent s'accumuler. `_read_action_log` silencieusement ignore les lignes invalides (déjà B-04).
- **Fichier/ligne** : `backend/app/services/simulation_ipc.py:351-358` ; `backend/app/services/simulation_runner.py:874-875`.
- **Gravité** : **P3** — perte d'opérations, diagnostic difficile.
- **Impact** : une commande d'interview/close peut être ignorée ; fichiers corrompus persistants ; comportements silencieux.
- **Solution** : quarantaine + log structuré + compteur d'erreurs ; alerter au-delà d'un seuil ; ne jamais consommer une commande avant validation ; tests.
- **Test** : fichier commande invalide → quarantaine, commande valide suivante traitée, alerte émise.

#### D-04 — Corps de requêtes complet loggés en debug

- **Description** : le middleware logge `request.get_json(silent=True)` au niveau debug. En debug, cela peut capturer des données personnelles/identifiants ; les API ne doivent pas journaliser des secrets.
- **Fichier/ligne** : `backend/app/__init__.py:52-63`.
- **Gravité** : **P3** — exposition de données dans les logs si DEBUG activé.
- **Impact** : fuites indirectes, volumétrie, conformité.
- **Solution** : ne logger ni corps ni en-têtes sensibles ; masquer `Authorization`, clés, mots de passe ; limiter la taille ; structured logs avec corrélation. DEBUG off en prod (déjà validé par Config, mais à garantir en déploiement).
- **Test** : intégration avec un corps contenant un secret → absent des logs.

#### D-05 — Observabilité minimale / health statique

- **Description** : `/health` retourne `ok` sans vérifier les dépendances (Zep, LLM, disque, processus). Pas d'ID de corrélation, pas de métriques, pas de dashboard. Les logs sont structurés par module mais sans corrélative de requête.
- **Fichier/ligne** : `backend/app/__init__.py:71-74` ; absence de metrics dans l'inventaire.
- **Gravité** : **P3** — exploitation/diagnostic difficiles en prod.
- **Impact** : un backend « healthy » peut être incapables de faire un appel LLM/Zep ; pas de mesure des latences/erreurs de simulation.
- **Solution** : `/health` vivante (processus) et `/ready` (dépendances critiques), IDs de corrélation, métriques (requêtes, LLM latence/erreur, simulations RUNNING/FAILED, file d'attente), export Prometheus/statsiqs, alertes simples.
- **Test** : `/ready` doit être 503 si Zep/LLM inaccessible (avec mocks) ; test métiers sur un cycle simulation.

---

## 4. Points solides (à préserver)

- **LLM** : `backend/app/utils/llm_client.py:185-232` borne les tentatives, distingue la capacité JSON, rejette une sortie tronquée (`finish_reason == "length"`) et ne répare pas un JSON invalide. Pas de boucle infinie.
- **Graph builder** : `backend/app/services/graph_builder.py:270-311` et `582-603` détectent les curseurs qui ne progressent ; `631-718` borne l'attente de batch et valide le nombre d'items ; `566-580` valide les limites avant mutation cloud. Bonne gestion de l'ambiguïté d'envoi.
- **Simulation runner** : `423-438` réserve atomiquement l'état `STARTING` pour éviter les double lancements ; `909-962` termine l'arbre de processus (taskkill /T ou killpg) ; `964-1084` sérialise la finalisation et le drain Zep ; `560-575` publie les ressources avant de démarrer le monitor.
- **Tests** : 130 tests passent, dont des tests Zep/ontology/JSON qui couvrent des cas limites réels.
- **API ontology** : `api/graph.py:394-443` convertit les erreurs LLM en réponses génériques avec statut 502/500 et ne renvoie pas de traceback — un bon modèle à étendre.

---

## 5. Sécurité — synthèse

- **Authentification/autorisation** : absente (S-01). C'est le risque principal.
- **CORS** : `origins: "*"` (S-01).
- **Réponses d'erreur** : tracebacks internes (S-02), à standardiser.
- **Uploads** : extension allowlist (`config.py:38`, `api/graph.py:122-127`), nom de stockage UUID (`project.py:272-275`), limite requête 50 Mo (`config.py:36`). Reste : validation MIME/structure PDF, limite de nombre de fichiers, analyse antivirus/parsing à jour, et pas d'exécution des fichiers (le code ne les exécute pas).
- **Injection** : pas de shell construit depuis des données utilisateur dans le backend ; les commandes de simulation sont construites à partir de chemins internes (`simulation_runner.py:517-521`). Les commandes affichées par `get_run_instructions` (`simulation_manager.py:542-563`) sont des exemples, pas exécutées par le serveur. À garder sous contrôle si un jour une exécution côté client est ajoutée.
- **Secrets** : `SECRET_KEY` a une valeur par défaut codée en dur (`config.py:21`) ; à supprimer/faille ferme. Les clés LLM/Zep sont lues depuis l'environnement et ne doivent pas apparaître dans les réponses (S-02 réduit ce risque).
- **Dépendances** : alertes npm (S-03), pas de scan CI (O-02).
- **CSRF/session** : pas de mécanisme de session aujourd'hui ; si authentification par cookie est ajoutée, CSRF/Secure/Http/SameSite deviennent obligatoires.

---

## 6. Plan d'action recommandé (après validation de la phase 2)

Ordre imposé par le brief, adapté aux constats :

1. **Bloquant / bugs** : B-01 (chunking), B-02 (mono-plateforme), B-03 (prepare concurrent), S-02 (erreurs) — avec tests de non-régression et API 400/409.
2. **Simulation** : B-04 (JSONL), B-05 (cycle de vie/reprise/orphelins), puis définir la politique de persistance et les checkpoints.
3. **Dépendances** : S-03 + O-02 (CI) pour verrouiller la qualité.
4. **LLM / report** : revue ciblée de `report_agent.py` et des appels LLM, validation de sortie, gestion des contextes longs, sans remplacement technologique.
5. **Zep/mémoire** : A-01 (abstraction) et tests de migration, sans casser la compatibilité Zep.
6. **Sécurité** : S-01 (auth/authz/CORS) avant toute exposition, puis durcissement uploads/secrets/headers.
7. **Architecture** : A-02 (découpage) et Q-02/Q-03/Q-04 (persistance/perf) par petits pas, avec tests de caractérisation.
8. **Frontend/i18n** : Q-05/Q-06, puis parcours E2E et RTL.
9. **Docs/release** : README/INSTALLATION/DEPLOYMENT, release notes, rapport final, `release/v1.0.0` seulement après tests et checks CI.

Chaque correctif : branche `fix/*` ou `feat/*`, commit atomique, test ajouté/mis à jour, pas de suppression de test, revue locale (`git diff`, tests), puis fusion dans `develop` uniquement si verte.

---

## 7. Prochaines étapes (phases 3+)

- **Phase 3 — Issues** : collecte paginée des issues ouvertes/fermées via `gh api`/GitHub CLI, reproductions, classification P0-P4, documents `docs/ISSUES_AUDIT.md` et `docs/ISSUES_ROADMAP.md`. Ne pas fermer d'issue upstream.
- **Phase 4 — PR** : collecte des PR ouvertes/fermées, analyse de diff, classification A-E, intégration uniquement après tests/fixes, documents `docs/PR_AUDIT.md` et `docs/PR_INTEGRATION.md`.
- **Phase 5+** : correctifs prioritaires listés ci-dessus, un lot par branche, avec preuve (commande + sortie + commit).
- **Phase 13** : `release/v1.0.0`, `docs/RELEASE_REPORT.md`, déploiement Docker vérifié, release seulement après tests et validation utilisateur.

---

## 8. Références de reproduction

```bash
cd E:\Projets\MiroFish-enhanced
git status --short --branch
git log -1 --oneline
uv run pytest -q          # backend, attendu : 130 passed
cd frontend && npm run build

# Preuve B-01 (doit rester bloqué / lever une erreur après correction)
cd ../backend
timeout 3 uv run python - <<'PY'
from app.utils.file_parser import split_text_into_chunks
text = ("测试分块无限循环的长文本。" * 40)
print(len(split_text_into_chunks(text, chunk_size=500, overlap=499)))
PY
# avant correction : exit 124 (timeout)
