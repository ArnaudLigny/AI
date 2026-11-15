---
name: parallel-worktrees
description: Organiser et mener en parallèle plusieurs tâches indépendantes sur un même dépôt Git (issues, corrections, évolutions, refactorings…), un worktree et un sous-agent par tâche, jusqu'à l'ouverture des PR/MR. Utiliser quand l'utilisateur demande de traiter plusieurs tâches ou issues ouvertes, de paralléliser du travail, de « travailler via worktrees », ou d'organiser un lot de tâches sur un dépôt.
license: EUPL-1.2
metadata:
  author: Arnaud Ligny
---

# Tâches en parallèle via worktrees

Processus en 5 phases : **inventaire → plan → validation → exécution → intégration**.
L'agent principal (orchestrateur) planifie, lance et relit ; il ne réalise pas lui-même les tâches.

Une **tâche** peut être une issue (GitHub, GitLab), un ticket externe (Jira…), ou un élément d'une liste fournie par l'utilisateur.

## Phase 0 — Prérequis projet

Avant tout, lire les instructions du projet (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`) et en extraire :

- la commande d'installation des dépendances (à relancer dans **chaque** worktree : `vendor/`, `node_modules/`… ne sont pas partagés) ;
- les commandes de qualité et de tests, et la règle en cas d'échec ;
- les règles de documentation (traductions, dates `updated`, doc API…) ;
- les conventions de commit et de branche ;
- une éventuelle section « Worktrees » propre au projet, qui **prime** sur les valeurs par défaut ci-dessous.

Si une information manque, la demander (AskUserQuestion) plutôt que la deviner.

## Phase 1 — Inventaire

Selon la source des tâches :

```bash
gh issue list --state open --limit 100 --json number,title,labels,assignees  # issues GitHub
glab issue list --opened                                                     # issues GitLab
git worktree list                                                            # worktrees existants
```

Pour une liste fournie par l'utilisateur ou un ticket externe, reformuler chaque tâche en une phrase avec son critère de fin.

- Exclure les tâches assignées à quelqu'un d'autre ou déjà liées à une PR ouverte.
- Pour chaque tâche retenue : lire son énoncé (`gh issue view <n>` le cas échéant), puis repérer rapidement (Grep/Glob) les fichiers probablement touchés.

## Phase 2 — Plan

Produire un tableau : tâche, type, branche, dossier, fichiers pressentis, vague.

### Nommage

| Élément            | Convention                                                         | Exemple                                      |
|--------------------|--------------------------------------------------------------------|----------------------------------------------|
| Identifiant `<id>` | n° d'issue, clé de ticket, ou rien                                 | `2595`, `WT-1523`                            |
| Type               | Conventional Commits (`fix`, `feat`, `docs`, `refactor`…)          | `fix`                                        |
| Slug               | 2 à 4 mots en anglais, kebab-case                                  | `feed-absolute-urls`                         |
| Branche            | `<type>/<id>-<slug>` (ou `<type>/<slug>` sans identifiant)         | `fix/2595-feed-absolute-urls`                |
| Dossier            | `<parent-du-dépôt>/<NomDépôt>.worktrees/<id>-<slug>` (ou `<slug>`) | `../Cecil.worktrees/2595-feed-absolute-urls` |

Le dossier est **hors du dépôt** (frère) : il n'est ni scanné par les outils d'analyse ni visible dans `git status`. L'identifiant en tête relie dossier, branche, tâche et PR.

### Vagues et conflits

- Deux tâches dont les fichiers pressentis se recouvrent ne vont **pas** dans la même vague : les traiter séquentiellement, ou les confier à un seul agent.
- Respecter les dépendances (une tâche qui en prolonge une autre attend son merge).
- Viser au plus 3 à 4 agents simultanés.

## Phase 3 — Validation

Présenter le plan (tableau + vagues + risques de conflit) et le faire valider par l'utilisateur avant de créer quoi que ce soit.

## Phase 4 — Exécution

Pour chaque tâche de la vague, créer le worktree depuis la branche par défaut à jour :

```bash
git fetch origin
git worktree add ../<Repo>.worktrees/<id>-<slug> -b <type>/<id>-<slug> origin/main
```

Afficher les commandes exécutées à l'utilisateur.

Créer les worktrees soi-même plutôt qu'avec `isolation: "worktree"` (qui impose son emplacement et son nom), puis lancer **un sous-agent par worktree, tous dans le même message** pour qu'ils tournent en parallèle.

### Brief de chaque sous-agent

Le brief est la seule information de l'agent : il doit se suffire à lui-même. Modèle :

```
Tu réalises la tâche « <titre> » (<référence : issue #n, ticket, ou « aucune »>) du dépôt <owner>/<repo>.
Énoncé et critère de fin : <résumé>.

Worktree : <chemin absolu> — branche <branche>.
Travaille exclusivement dans ce dossier, avec des chemins absolus.
Ne touche jamais au dépôt principal ni aux autres worktrees.
Fichiers pressentis : <liste> (indicatif).

Étapes :
1. Lis les instructions du projet (<chemin>/AGENTS.md) et respecte-les.
2. Vérifie la branche courante (`git -C <chemin> branch --show-current`) : jamais la branche par défaut.
3. Installe les dépendances : <commande>.
4. Lis l'énoncé complet (`gh issue view <n>` s'il s'agit d'une issue).
5. Pour un bug : écris d'abord un test qui reproduit le problème et échoue.
   Pour une évolution : écris les tests qui décrivent le comportement attendu.
6. Implémente de façon minimale, sans reformater de code hors périmètre.
7. Lance <commandes qualité> puis <commandes tests>. En cas d'échec non résolu :
   arrête-toi et rapporte la sortie, sans committer.
8. Mets à jour la documentation selon les règles du projet.
9. Commits atomiques au format Conventional Commits, avec les lignes d'attribution demandées.
10. Pousse et ouvre la PR : `gh pr create --base main`, avec « Fixes #<n> » dans le corps
    s'il s'agit d'une issue.

Rapport final (concis) : fichiers modifiés, tests ajoutés, résultat des vérifications,
URL de la PR, points à arbitrer ou doutes.
```

Si l'utilisateur veut relire avant publication, remplacer l'étape 10 par « committe sans pousser ».

### Suivi

- Ne pas refaire le travail d'un agent en cours ; attendre sa notification.
- Donner l'avancement au fil des notifications (« 2/3 terminées, reste la tâche X »).
- Agent bloqué : reprendre son contexte avec SendMessage plutôt que relancer de zéro.

## Phase 5 — Intégration

1. Relire chaque PR (par exemple `/code-review <n° PR>`), et vérifier qu'elle ne déborde pas du périmètre de la tâche.
   Comparer les checks de la CI aux commandes qualité du projet : pour une vérification absente de la CI,
   seul le résultat local de l'agent fait foi, et il doit figurer explicitement dans son rapport.
2. Présenter un récapitulatif : tâche → PR → statut des vérifications → points à arbitrer.
3. Le merge reste la décision de l'utilisateur.
4. Après chaque merge, rebaser les branches encore ouvertes de la vague suivante :
   `git -C <worktree> fetch origin && git -C <worktree> rebase origin/main`.
   Après un merge squash, une branche créée *à partir* de la branche mergée rejoue ses anciens commits :
   utiliser `git rebase --onto origin/main <ancienne-branche> <branche>` pour ne garder que ses propres commits.
5. Vérifier la branche par défaut une fois les PR d'une vague mergées, avant de lancer la suivante.
   Une PR verte ne garantit pas une branche par défaut saine :
   - la CI ne lance pas forcément toutes les vérifications du projet (par exemple un outil de qualité lancé seulement en local) ;
   - des PR vertes une à une peuvent se combiner mal (conflit résolu de travers, seuil de complexité franchi par l'addition de deux changements…).

   Lancer soi-même les commandes qualité et tests **complètes** du projet (Phase 0) sur la branche par défaut à jour,
   dans un worktree temporaire pour ne pas toucher au dépôt principal :
   ```bash
   git fetch origin
   git worktree add --detach ../<Repo>.worktrees/check-main origin/main
   # installer les dépendances, puis lancer les commandes qualité et tests du projet
   git worktree remove ../<Repo>.worktrees/check-main
   ```
   En cas d'échec : identifier la PR en cause (`git log`, `git blame`), corriger sur une branche dédiée
   (`fix/<slug>`) avec sa propre PR, et le signaler à l'utilisateur avant de lancer la vague suivante.
6. Lancer la vague suivante.
7. Nettoyage après merge :
   1. Confirmer que la PR est bien mergée : `gh pr view <n° PR> --json state` doit renvoyer `MERGED` (`glab mr view <n°>` sur GitLab).
   2. Vérifier que le worktree ne contient ni changement non committé ni commit non poussé :
      `git -C <worktree> status --porcelain` et `git -C <worktree> log --oneline @{u}..HEAD` doivent être vides.
   3. Supprimer :
      ```bash
      git worktree remove ../<Repo>.worktrees/<id>-<slug>
      git branch -d <type>/<id>-<slug>   # -D après un merge squash ou rebase (voir ci-dessous)
      git worktree prune
      ```

   **Merge squash ou rebase** : la PR est intégrée sous forme de nouveaux commits, absents de l'historique de la branche.
   Git ne la considère donc pas comme fusionnée et `git branch -d` refuse la suppression (« not fully merged »).
   Dans ce cas seulement, et une fois les points 1 et 2 vérifiés, utiliser `git branch -D`.
   Le contenu est alors sur la branche par défaut : pour comparer, utiliser `git log origin/main --grep "#<n° PR>"`, pas `git branch --merged`.

## Garde-fous

- Ne jamais committer sur la branche par défaut ; vérifier la branche avant chaque commit et push.
- Une branche ne peut être extraite que dans un seul worktree à la fois.
- Ne pas supprimer un worktree contenant des changements non committés sans l'accord de l'utilisateur.
- Ne pas fermer d'issue ou de ticket ni merger de PR sans demande explicite.
