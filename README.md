# AI

Dépôt de référence de mes outils AI : skills, et à terme d'autres ressources (agents, commandes, prompts…).

## Structure

```text
.claude-plugin/
├── marketplace.json   # catalogue de la marketplace
└── plugin.json        # métadonnées du plugin « ai » (racine du dépôt)
skills/
└── <nom-de-la-skill>/
    └── SKILL.md
```

À chaque publication, incrémenter `version` dans `plugin.json` et `marketplace.json` pour que la mise à jour soit proposée. Vérifier avec `claude plugin validate .`.

Chaque skill suit le format [Agent Skills](https://agentskills.io) : un dossier contenant un `SKILL.md` avec un frontmatter YAML (`name`, `description`) et, si besoin, des fichiers annexes (scripts, références…).

## Skills

| Skill | Description |
|-------|-------------|
| [parallel-worktrees](skills/parallel-worktrees/SKILL.md) | Mener en parallèle plusieurs tâches indépendantes sur un même dépôt Git, un worktree et un sous-agent par tâche, jusqu'à l'ouverture des PR/MR. |

## Installation

### Comme plugin Claude Code

Ce dépôt est aussi une marketplace de plugins Claude Code (`arnaudligny`), qui expose le plugin `ai` regroupant toutes les skills du dépôt.

Dans Claude Code, en une étape (Claude Code 2.1.275 ou plus récent) :

```text
/plugin install ai --marketplace ArnaudLigny/AI
```

Ou en deux étapes :

```text
/plugin marketplace add ArnaudLigny/AI
/plugin install ai@arnaudligny
```

Les skills sont alors préfixées par le nom du plugin (ex. `ai:parallel-worktrees`). Mise à jour : `/plugin marketplace update arnaudligny`.

### Skills seules

Avec le CLI [skills](https://github.com/vercel-labs/skills) :

```bash
npx skills add ArnaudLigny/AI
```

Ou manuellement, en copiant (ou liant) le dossier de la skill dans `~/.claude/skills/` :

```bash
cp -r skills/parallel-worktrees ~/.claude/skills/
```

## Configuration VS Code

[.vscode/settings.json](.vscode/settings.json) personnalise le titre de la fenêtre (`window.title`) pour y faire apparaître le nom du dépôt et la branche courante (`${activeRepositoryName}`, `${activeRepositoryBranchName}`) : la fenêtre de ce dépôt se repère ainsi facilement parmi les autres projets ouverts, et l'on voit d'un coup d'œil sur quelle branche on travaille.

## Licence

[EUPL-1.2](LICENSE)
