# Dettes techniques — MiroFish Enhanced

- **Référence** : commit `7657031`, branche `develop`, clone `E:\Projets\MiroFish-enhanced`.
- **Lien** : détails dans `docs/AUDIT.md`, architecture dans `docs/ARCHITECTURE.md`.
- **Règle** : chaque remède est petit, testé, réversible ; pas de refactor massif mélangé à un correctif fonctionnel ; aucun test supprimé pour rendre la CI verte.

---

## 1. Inventaire priorisé

| ID | Dettes / area | Constat court | Gravité | Incrément cible | Risque si ignoré |
|---|---|---|---|---|---|
| S-01 | Sécurité / auth | Aucune auth/authz, CORS `*`, bind `0.0.0.0`, 59 ouvertes | P0 | Middleware auth + ownership + CORS allowlist + bind local/proxy | Contrôle total, coûts LLM/Zep, suppression de données |
| B-01 | Parser / chunking | Boucle arrière/infinie si overlap proche du chunk size ; API accepte 499/500 | P1 | Validation ratio + garde `start > previous_start` + tests | Build bloqué, thread occupé, DoS |
| B-02 | Simulation / persistance | `_check_simulation_prepared` exige les deux profils ; mono-plateforme jamais ready | P1 | Fichiers requis selon plateformes + validation de contenu | Fonctionnalité mono-plateforme bloquée |
| B-03 | Simulation / concurrence | `/prepare` sans verrou : double démarrage possible | P1 | Claim atomique PREPARING / 409 ou 202 sur tâche existante | Coûts doublés, écritures concurrentes |
| B-04 | Simulation / logs | Ligne JSONL partielle consommée puis jamais relue | P1 | Offset sur ligne complète, rollback sur EOF | Actions/fin perdus, comptes faux |
| B-05 | Simulation / cycle de vie | Pas de reprise/reaper ; cleanup sur SIGTERM/atexit ; orphelins possible | P1 | Politique explicite + reaper/checkpoints ou arrêt normal documenté | Simulations fantômes, états RUNNING périmés |
| S-02 | API / erreurs | 52 tracebacks dans les réponses | P1 | Envelope d'erreur + corr ID + logs serveur | Fuite d'infrastructure |
| Q-01 | API / validation | `parallel_profile_count`, booléens, `limit` non validés | P2 | Schémas de validation, bornes, booléens stricts | Coûts/CPU/Mémoire, comportement imprévisible |
| Q-02 | Persistence | Écritures JSON non atomiques, lectures non tolérante | P2 | Helper atomic write + `.bak` + verrous | Perte de projet/état après crash |
| Q-03 | Tasks | `get_task` non verrouillé, `cleanup_old_tasks` jamais appelé, état en mémoire | P2 | Snapshot sous verrou + TTL/cleanup + persistance si besoin | Fuite de mémoire, lectures incohérentes |
| Q-04 | Performance | Historique N+1 reports, actions non paginées, lectures multiples | P2 | Index reports, pagination/agrégats, une seule passe | UI lente, payloads énormes |
| O-01 | Ops / Docker | `npm run dev`, root, pas de healthcheck, pas de limites | P2 | Build multi-stade, WSGI/nginx, non-root, healthcheck, limites | Prod instable/non sécurisée |
| O-02 | CI | Seulement Docker + star history, pas de test/lint/scan | P2 | Workflow PR complet + checks requis | Régressions et vulnérabilités entrent |
| Q-05 | Frontend / tests | Aucun test/lint frontend | P2 | Vitest + Playwright + ESLint/Prettier | Régressions UI non détectées |
| Q-06 | i18n / RTL | En/zh uniquement ; pas FR/AR ni RTL | P2 | Ajout fr/ar, props CSS logiques, tests | Exigence produit non satisfaite |
| A-01 | Architecture / Zep | Couplage direct Zep, pas de port mémoire | P2 | `MemoryStore`/`GraphStore` + adapter Zep + injection | Remplacement/migration coûteux |
| A-02 | Architecture / SRP | Fichiers de 2 033–2 878 lignes, responsabilités mélangées | P2 | Découpage par domaine + tests de caractérisation | Développement/review difficiles |
| S-03 | Dépendances | Alertes npm critiques/hautes, pas de scan CI | P2 | Fix/overrides, lockfiles, OSV/audit CI | Vulnérabilités connues |
| D-01 | i18n / prompts | Labels chinois codés en dur, chemins dans le texte LLM | P3 | Libellés localisés, pas de chemins absolus | Prompts/UX hétérogènes, fuite légère |
| D-02 | Sécurité / chemins | `project_id` non validé avant `os.path.join`/`rmtree` | P3 | Regex + résolution + contrôle de préfixe | Path traversal si contournement/évolution |
| D-03 | Robustesse / IPC | Commandes IPC invalides ignorées silencieusement | P3 | Quarantaine + logs/compteurs + alertes | Commandes perdues, diagnostic dur |
| D-04 | Observabilité / logs | Corps de requêtes complets en debug | P3 | Pas de corps/sensibles, masquage, taille limitée | Données personnelles dans les logs |
| D-05 | Observabilité | `/health` statique, pas de métriques/corrélation | P3 | `/ready` dépendances, corr ID, métriques | Diagnostic/alertes faibles |

**Total : 23 constats** — 1 P0, 6 P1, 11 P2, 5 P3.

---

## 2. Épics de remise

### Epic 1 — Sécurité et erreurs (avant exposition)

- S-01 : auth/authz, CORS, bind, rate limiting, quotas.
- S-02 : envelope d'erreur standard, suppression des tracebacks, corr ID.
- S-03 : dépendances, scan CI.
- D-02 : validation d'ID et confinement des chemins.
- D-04 : logs non sensibles.

**Définition de done** : 401/403 automatisés, CORS refus, aucune fuite de chemin/traceback, `npm audit`/OSV vert ou exceptions documentées.

### Epic 2 — Robustesse du moteur de simulation

- B-01 : chunking borné.
- B-02 : préparation mono-plateforme.
- B-03 : préparation unique.
- B-04 : lecture JSONL exacte.
- B-05 : politique de reprise/arrêt/orphelins.
- Q-01 : validation des paramètres.

**Définition de done** : tests par configuration (Twitter seul, Reddit seul, les deux), concurrence, arrêt, redémarrage, ligne partielle, paramètres invalides ; simulation avec mocks + un run réel si clés disponibles.

### Epic 3 — Persistence et performances

- Q-02 : écritures atomiques.
- Q-03 : tâches verrouillées/purgées.
- Q-04 : index/pagination/agrégats.
- D-03 : quarantaine IPC.
- D-05 : health/ready/métriques.

**Définition de done** : crash/interruption sans perte (ou avec `.bak`), test de concurrence, bench historique/actions, métriques exposées.

### Epic 4 — Architecture et tests

- A-01 : ports mémoire/graphe.
- A-02 : découpage des gros fichiers (par domaine, avec tests de caractérisation).
- Q-05 : tests frontend/lint.
- Q-06 : i18n FR/AR/RTL.
- O-01 : Docker production.
- O-02 : CI complète.

**Définition de done** : comportement API inchangé (ou versionné), CI verte, build Docker, tests frontend/E2E, i18n complet.

---

## 3. Ordre d'exécution conseillé

1. **S-01 + S-02 + D-02 + D-04** : rendre l'application acceptable pour une exposition contrôlée. Sans ça, les autres correctifs n'ont pas de sens en production.
2. **B-01 + B-02 + Q-01** : bugs fonctionnels bloquants, tests ciblés, faible risque.
3. **B-03 + B-04 + B-05** : concurrence/intégrité/cycle de vie ; nécessite de décider la politique de reprise (arrêt explicite vs reprise).
4. **Q-02 + Q-03 + Q-04 + D-03 + D-05** : persistance/perf/observabilité.
5. **S-03 + O-02 + O-01** : CI, dépendances, Docker production.
6. **Q-05 + Q-06 + A-01 + A-02** : qualité frontend/i18n et découpage architectural, par étapes.
7. **D-01 + D-03** : retouches finales.

Ne pas mélanger un découpage architectural (A-02) avec un correctif de sécurité ou un bug de simulation : la revue et les tests seraient confus.

---

## 4. Standards de code / refonte

- **Petits diffs** : un lot = un objectif + un ou plusieurs fichiers + tests. Pas de “reformate tout”.
- **Tests de caractérisation avant refactor** : figer le comportement observable (codes, réponses, fichiers) puis extraire.
- **Nommage/structure** : `api/` = HTTP ; `services/` = use cases ; `domain/` (si introduit) = règles ; `adapters/` = Zep/fichiers/processus. Pas de logique métier dans les routes.
- **Erreurs** : types/erreurs métier explicites, mapping HTTP centralisé, jamais de détail interne au client.
- **Configuration** : valeurs par défaut sûres, fail ferme si secret manquant, pas de `SECRET_KEY` par défaut.
- **Concurrence** : un verrou par ressource (projet/simulation/graph), pas de verrou global ; snapshots/copy pour les objets partagés ; pas d'objets mutables retournés sans verrou.
- **Fichiers** : écriture atomique, `fsync` avant renommage, nettoyage des temporaires, validation de chemins, pas de surestimation de confiance dans les extensions seules.
- **Async/threads** : documenter les threads daemon et leur non-survie au redémarrage ; éviter les états partagés non verrouillés ; les tâches longues doivent être identifiables/purges.
- **Frontend** : états explicites (loading/empty/error/success), pas de logique métier dans les vues, tests de composants et E2E, i18n complet, RTL via propriétés logiques.

---

## 5. Métriques de suivi

- Nombre de tests backend/frontend et temps d'exécution.
- Taux de rouge CI par catégorie (lint, type, tests, build, scan).
- Latence/p95 des endpoints critiques (`/prepare`, `/start`, `/run-status`, `/history`) et taille des réponses.
- Nombre de simulations en état anormal (RUNNING sans processus, STOPPING > seuil, orphelins).
- Coulées LLM/Zep (appels, latence, erreurs, coût) et taux de troncature/JSON invalide.
- Taux de 5xx et fuite d'erreurs internes (réponses contenant `Traceback`/chemins).
- Couverture ciblée sur les modules critiques (pas un pourcentage global).

---

## 6. Ce qui ne doit pas être fait

- Remplacer OASIS/Zep sans nécessité ni tests de migration.
- Introduire Redis/Celery par défaut avant d'avoir un besoin démontré (multi-worker, réessais, files) ; commencer par des tâches persistantes légères.
- Réécrire le frontend ou le moteur d'un bloc.
- Supprimer/ajouter des tests pour rendre la CI verte.
- Exposer l'application sans auth pour “aller plus vite”.
- Fusionner des correctifs et des refactors dans le même commit/branche.
