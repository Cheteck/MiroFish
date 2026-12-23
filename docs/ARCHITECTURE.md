# MiroFish — Architecture actuelle et cible

- **Commit audité** : `7657031` (branch `develop` du fork `Cheteck/MiroFish`, clone `E:\Projets\MiroFish-enhanced`)
- **Portée** : description du code tel qu'il est, sans modification.
- **Convention** : chemins et noms d'identifiants tels quels ; séparations `frontend/` (Vue 3), `backend/` (Flask + OASIS), `backend/scripts/` (processus de simulation).

---

## 1. Vue d'ensemble

MiroFish transforme des documents d'entrée en un monde simulé à grands échelons :

1. **Upload + ontologie** : les fichiers (PDF/Markdown/TXT) sont extraits, le texte est nettoyé, un LLM génère une ontologie (types d'entités, relations, attributs).
2. **Construction du graphe** : le texte est découpé en chunks, envoyé par lots à Zep Cloud, qui indexe les épisodes ; le graphe Zep devient la mémoire/le graphe de connaissances.
3. **Préparation de simulation** : lecture/filtre des entités Zep, génération de profils d'agents OASIS (par LLM ou par profils par défaut), génération LLM de la configuration temporelle/événementielle, écriture des fichiers de profils/config.
4. **Simulation** : un processus Python parallèle (Twitter, Reddit ou les deux) exécute OASIS ; le processus backend surveille les logs JSONL, met à jour un état de run, et éventuellement pousse les activités vers Zep.
5. **Rapport** : un `ReportAgent` consomme l'état final/les actions et produit un rapport structuré, avec interaction possible par chat.

```text
                         ┌──────────────────────────────┐
                         │  frontend Vue 3 + Vite :3000 │
                         │  views/components/store/api  │
                         └──────────────┬───────────────┘
                                        │ HTTP/JSON (axios)
                         ┌──────────────▼───────────────┐
                         │  Flask :5001                  │
                         │  api/graph, simulation, report│
                         │  (59 routes, sans auth)       │
                         └───────┬──────────────┬───────┘
                                 │              │
              ┌──────────────────▼──┐   ┌───────▼────────────────┐
              │ Services métier     │   │ État fichier            │
              │ GraphBuilder        │   │ backend/uploads/        │
              │ OasisProfileGen.    │   │  projects/<id>/         │
              │ SimulationConfigGen.│   │  simulations/<sim>/     │
              │ SimulationManager   │   │   state.json            │
              │ ReportAgent/Manager │   │   run_state.json        │
              └───────┬─────────────┘   │   actions/*.jsonl       │
                      │                 │   profiles/config       │
                      │                 └───────▲────────────────┘
                      │                         │ IPC fichier (polling)
              ┌───────▼─────────────┐   ┌────────┴───────────────┐
              │ Zep Cloud (graphe/  │   │ Processus OASIS         │
              │ mémoire)            │   │ run_twitter/reddit/     │
              └─────────────────────┘   │ parallel (subprocess)   │
                                        └────────────────────────┘
```

Le backend est un serveur Flask monolithique ; il ne y a pas de file de jobs, pas de queue Redis/Celery, pas de base de données relationnelle dans le code. L'état est persisté en JSON/JSONL sous `backend/uploads`, et les simulations longues tournent dans des processus séparés.

---

## 2. Frontend

- **Techno** : Vue 3.5, Vite 7, Vue Router 4, Vue I18n 11, Axios, D3 pour le graphe.
- **Structure** : `views/` (Home, MainView, SimulationRunView, ReportView, InteractionView, Process), `components/` (étapes 1-5, GraphPanel, HistoryDatabase), `api/` (clients graph/simulation/report), `store/pendingUpload.js`, `router/`, `i18n/`.
- **Communication** : `frontend/src/api/index.js` utilise `http://localhost:5001` par défaut (`VITE_API_BASE_URL`), timeout 300 s. Le dev proxy Vite mappe `/api` → `localhost:5001` (`vite.config.js`).
- **Build** : `npm run build` produit `frontend/dist` ; le Dockerfile ne sert pas ce build mais lance `npm run dev`.
- **i18n** : `locales/en.json`, `locales/zh.json`, `languages.json`. Pas de `fr`/`ar`, pas de RTL.
- **Tests** : aucun script de test/lint, aucun framework de test frontend.

### Observations d'architecture frontend

- Les appels API supposent un format `{success, data|error}` ; un 204/erreur non JSON peut casser le parseur. La couche axios transforme le message d'erreur, mais ne normalise pas tous les contrats.
- La progression est largement pilotée par polling des endpoints de statut (pas de websockets/SSE). C'est simple et compatible, mais coûteux si les endpoints retournent beaucoup de données (Q-04).
- Le store `pendingUpload` est à la fois importé statiquement et dynamiquement (`Home.vue`/`MainView.vue`) ; le build émet un avertissement de chunk. Ce n'est pas bloquant, mais un signal de couplage/structure.
- Aucune auth : le frontend envoie les requêtes sans token. Cela confirme S-01 au niveau utilisateur.

---

## 3. Backend

### 3.1 Application et configuration

- `backend/app/__init__.py` : factory Flask, CORS `*`, enregistrement des blueprints `/api/graph`, `/api/simulation`, `/api/report`, route `/health`, middleware de log.
- `backend/app/config.py` : charge `.env` à la racine, constantes LLM/Zep, uploads, chunk size/overlap, limites report agent. `Config.validate()` exige `LLM_API_KEY` et `ZEP_API_KEY`, refuse `ZEP_API_URL`.
- `backend/app/utils/logger.py` : logs par module (format à inspecter selon la configuration).
- Pas d'extension d'authentification, de plugins ou de queue.

### 3.2 API

Trois blueprints :

- **graph** (10 routes) : projet (get/list/reset/delete), upload/ontologie, build de graphe, statut de tâche, données/graphe, suppression de graphe.
- **simulation** (31 routes) : entités Zep, création/préparation/état, profils (statique/realtime), config (statique/realtime/download), scripts download, start/stop, run-status/detail, historique, interviews (dans d'autres fichiers/routes), etc.
- **report** (18 routes) : génération, statut, rapports, logs agent/console, chat, etc.

Contrats : `{"success": bool, "data": ..., "error": ...}` dans la majorité des cas ; certains endpoints renvoient directement des données. Cette hétérogénéité est une dette de contrats (le frontend s'adapte cas par cas).

### 3.3 Services métier

- **`graph_builder.py` (879 lignes)** : construction d'ontologie/graphe, batches Zep, réconciliation d'envoi ambigu, pagination par curseur, attente de batch, validation des limites. Point fort : détection de curseur non progressant, tentatives bornées, validation avant mutation cloud.
- **`oasis_profile_generator.py`** : génération de profils d'agents à partir des entités, avec options LLM, parallélisme, sauvegarde temps réel et formats Reddit/Twitter.
- **`simulation_config_generator.py`** : génération LLM de la configuration de simulation (temps, rounds, activité, événements) avec retry/backup.
- **`simulation_manager.py`** : cycle de vie de la préparation (état fichier, entités, profils, config), list/get, profils/config, instructions d'exécution. État en mémoire + `state.json`.
- **`simulation_runner.py`** : superviseur de processus OASIS, `run_state.json`, lecture incrémentale des JSONL, finalisation, arrêt, interview via IPC. C'est le composant le plus gros (2 033 lignes) et le plus sensible.
- **`simulation_ipc.py`** : protocole fichier/commandes (interview, batch interview, close env) avec polling côté client/serveur, timeouts, nettoyage des fichiers.
- **`report_agent.py`** (2 619 lignes) : modèles de rapport, logger, planification d'outline, génération section par section (RÉACT/outil), chat, `ReportManager` (fichiers, logs, progression).
- **`zep_graph_memory_updater.py`** : mise à jour batch de Zep pendant la simulation, file/tampon, worker, acceptation des épisodes, arrêt/barrière.
- **`zep_entity_reader.py`**, **`zep_lifecycle.py`**, **`zep_paging.py`**, **`zep_tools.py`** : accès Zep, cycle de vie graph, pagination, outils.
- **`text_processor.py`**, **`ontology_generator.py`** : nettoyage, découpage, génération d'ontologie.
- **`llm_client.py`**, **`openai_chat_compat.py`**, **`retry.py`** : client OpenAI-compatible, JSON strict, retry/backoff, compatibilité fournisseurs.

### 3.4 Modèles et persistence

- **`models/project.py`** : `Project` (fichiers, ontologie, graph_id, exigence, chunk size/overlap) et `ProjectManager` (JSON `project.json`, fichiers, texte extrait). Pas de base de données.
- **`models/task.py`** : `Task`/`TaskManager` en mémoire, statuts pending/processing/completed/failed, progression/détails. Pas persistant.
- **`services/simulation_manager.py`** : `SimulationState` (statuts created/preparing/ready/running/stopping/paused/stopped/completed/failed), `state.json`.
- **`services/simulation_runner.py`** : `SimulationRunState` (statuts runner, compteurs par plateforme, actions récentes, PID), `run_state.json`, logs JSONL par plateforme.
- **Stockage** : `backend/uploads/projects/...`, `backend/uploads/simulations/<sim_id>/...`, `backend/uploads/reports/...`. Aucune transaction distribuée, aucune barrière entre fichiers et base (il n'y a pas de base).

### 3.5 Orchestration et processus

- Préparation : thread daemon dans le processus Flask (`api/simulation.py:646`), avec callback de progression ; pas de file de travail ni de persistance de la tâche.
- Build de graphe : thread daemon (`api/graph.py:819`), tâche en mémoire.
- Simulation : `subprocess.Popen` de `run_twitter_simulation.py`, `run_reddit_simulation.py` ou `run_parallel_simulation.py`, avec `start_new_session=True`, logs redirigés vers `simulation.log`, monitor thread qui lit les JSONL toutes les 2 s et finalise.
- IPC : le processus de simulation écoute un répertoire de commandes et écrit des réponses ; le backend poll avec timeout. Pas de socket/reseau, pas de heartbeat vérifié (le statut `alive` peut être périmé).
- Rapport : thread daemon dans `api/report.py` (à vérifier dans le détail), avec `ReportManager` et fichiers de section/logs.

### 3.6 Configuration et déploiement

- `.env.example` : `LLM_API_KEY`, `LLM_BASE_URL`, `LLM_MODEL_NAME`, `ZEP_API_KEY`, options optionnelles `LLM_BOOST_*`.
- Backend : Flask dev server (`app.run`) dans `run.py` ; pas de gunicorn/waitress.
- Frontend : Vite dev server (HMR) ; build statique possible.
- Docker : image `python:3.11`, install Node/uv, `npm ci`, `uv sync --frozen`, `COPY . .`, `EXPOSE 3000 5001`, `CMD npm run dev`. Compose : image publiée, `env_file: .env`, ports 3000/5001, volume `backend/uploads`, `restart: unless-stopped`.
- Pas de healthcheck, non-root, limites, TLS, reverse proxy fournis par le projet.

---

## 4. Flux critiques et points d'attention

### 4.1 Préparation de simulation

`POST /api/simulation/prepare` → vérifie `state.json`/fichiers (`_check_simulation_prepared`) → lit le projet/texte → lit les entités Zep → génère les profils (parallèle) → écrit les profils → LLM config → écrit `simulation_config.json` → statut `READY`. Tout cela dans un thread daemon, avec tâche mémoire.

Problèmes : fichiers requis figés (B-02), absence de verrous par simulation (B-03), écritures non atomiques (Q-02), tâches non persistantes (Q-03).

### 4.2 Démarrage et suivi

`POST /api/simulation/start` → vérifie préparation (sauf force) → `SimulationRunner.start_simulation` → réserve `STARTING` atomiquement → crée l'updater Zep si demandé → lance le subprocess → publie `RUNNING` → monitor thread lit les JSONL.

Problèmes : start ne vérifie pas directement l'état de préparation (il s'appuie sur l'API), pas de reprise/reaper (B-05), offset JSONL fragile (B-04), comptes dérivés de fichiers et non d'une base.

### 4.3 Finalisation

Le monitor, le stop ou un chemin sans monitor finalise sous `_finalization_lock` : arrêt du process, drain Zep, statut `STOPPED`/`COMPLETED`/`FAILED`, sync de `state.json`. C'est un bon mécanisme, mais il ne couvre pas la perte du processus backend (B-05).

### 4.4 Rapport

`ReportAgent` planifie un outline, génère des sections avec outils (lecture de l'environnement simulé, actions, graph), écrit les sections et le rapport final. `ReportManager` persiste dossiers/logs. Le coupling logging/modèles/génération dans un fichier de 2 619 lignes complique l'évolution (A-02).

---

## 5. Dette d'architecture et carte SOLID

| Principe | Constat | Preuve |
|---|---|---|
| **SRP** | `api/simulation.py` mélange routes, validation, orchestration, fichiers et accès runner ; `report_agent.py` mélange logging, modèles, plan, génération, chat ; `simulation_runner.py` mélange processus, lecture de logs, IPC et finalisation. | 2 878 / 2 619 / 2 033 lignes |
| **OCP** | Branches statiques sur plateforme/état/sourcetypes; ajout d'une plateforme ou d'un fournisseur mémoire nécessite des modifications multiples. | `simulation_runner.py` (twitter/reddit/parallel), imports Zep partout |
| **LSP** | Les adapters/fournisseurs ne sont pas abstraits ; les contrats de comportement Zep sont codés dans les services. | `zep_*` directement utilisés |
| **ISP** | `SimulationManager` expose des méthodes internes/`_get_simulation_dir` et des objets d'état larges ; les clients appellent parfois des privés (`api/simulation.py` utilise `_load_simulation_state`, `_check_simulation_prepared`). | `simulation_manager.py:152-206`, usage API |
| **DIP** | Dépendances concrètes à Zep/Flask/OASIS, pas d'interfaces injectées. | imports directs, factories non injectables |

Ces constats ne signifient pas que le code est mauvais à chaque ligne : c'est un projet mono-module pragmatique. La cible est un découpage progressif, avec tests de caractérisation, pas une réécriture.

---

## 6. Architecture cible (progressive, sans infrastructure inutile)

Principe : conserver une installation locale simple, ajouter des frontières au fur et à mesure.

1. **API en couche mince** : routes = validation + appel à un service/use case ; pas de logique de process/fichiers dans les routes. Découpage de `api/simulation.py` en `lifecycle`, `profiles`, `config`, `history`, `reports`.
2. **Use cases/services** : `PrepareSimulation`, `StartSimulation`, `StopSimulation`, `BuildGraph`, `GenerateReport`, avec dépendances injectées (config, clock, id generator, files, LLM, memory).
3. **Ports/adapters** :
   - `LLMProvider` (OpenAI-compatible actuel, futur adaptateur).
   - `MemoryStore`/`GraphStore` (Zep actuel, faux/local futur).
   - `SimulationProcess` (subprocess actuel, superviseur/queue futur).
   - `ReportRepository` (fichiers actuels, base futur).
4. **Jobs** : commencer par des tâches persistées dans SQLite (ou fichiers avec locks) sans Celery ; introduire Redis/Celery seulement si le déploiement multi-processus/muti-worker justifie un broker. Le brief demande d'étudier, pas d'introduire par défaut.
5. **Checkpoints** : à chaque fin de round, écrire un checkpoint atomique (counters, dernières actions, event log offset, statut updater Zep). Reprise idempotent : ignorer les événements déjà appliqués via clés uniques (simulation_id, round, agent, action_id).
6. **Observabilité** : logs structurés avec `request_id`/`simulation_id`/`round`, métriques, health/ready séparés.
7. **Sécurité** : auth/authz en frontière API, CORS liste blanche, rate limiting, validation stricte des entrées, secrets hors code, uploads limités/téléchargés via ID, pas de chemin utilisateur direct.
8. **Frontend** : couche API typée/normalisée, store avec états de chargement/erreur/retry, E2E, i18n FR/AR/RTL, découpage des composants, pas de logique métier dans les vues.

### Strangler fig / ordre

- Étape 1 : robustesse (B-01 à B-05, S-02) sans refactor lourd.
- Étape 2 : extraction des use cases de préparation/démarrage/arrêt, avec tests de caractérisation.
- Étape 3 : ports LLM/mémoire et injection, avec adapter Zep par défaut.
- Étape 4 : persistance des tâches/checkpoints et reprise.
- Étape 5 : file de jobs si nécessaire, puis haute disponibilité/échelle.
- À chaque étape : CI verte, déploiement local vérifié, pas de rupture de contrat frontend sans versionning.

---

## 7. Testing et qualité

- **Actuel** : 18 fichiers de tests backend, 130 tests passent ; pas de tests frontend, pas de E2E, pas de CI de test.
- **Cible** : unitaires (chunking, parser, états, IPC, validation), intégration API (avec fakes LLM/Zep), tests de processus (start/stop/restart/orphan), E2E frontend (parcours critique, erreurs, i18n/RTL), Docker build/health, dépendances.
- **Principe** : chaque bug corrigé a un test qui échoue avant le fix (RED) et passe après (GREEN), sans suppression de test existante. Les tests doivent être déterministes (pas d'appels LLM réels, pas de dépendance Zep réelle sauf tests de contrat marqués).
- **Couverture** : ne pas viser un pourcentage global ; viser les chemins critiques (chunking, cycle de vie, persistance, auth once added, planning/erreurs de rapport).

---

## 8. Conclusion architecturale

Le dépôt est un prototype/app monoprojet fonctionnel avec une base de tests raisonnable et quelques mécanismes de résilience sobres. Le principal risque n'est pas l'absence de design théorique, mais l'absence de frontière entre l'API, l'orchestration et les effets de bord (processus, fichiers, Zep), combinée à un déploiement non sécurisé et non observé. La cible est un monolithe modulaire avec ports/adapters, tâches persistantes et checkpoints, en gardant l'installation locale simple. Les correctifs doivent être incrémentaux, testés et réversibles, avec `develop` comme branche d'intégration et des branches dédiées par lot.
