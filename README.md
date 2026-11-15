# AI

Dépôt de référence de mes outils AI : skills, et à terme d'autres ressources (agents, commandes, prompts…).

## Structure

```text
skills/
└── <nom-de-la-skill>/
    └── SKILL.md
```

Chaque skill suit le format [Agent Skills](https://agentskills.io) : un dossier contenant un `SKILL.md` avec un frontmatter YAML (`name`, `description`) et, si besoin, des fichiers annexes (scripts, références…).

## Skills

| Skill | Description |
|-------|-------------|
| [parallel-worktrees](skills/parallel-worktrees/SKILL.md) | Mener en parallèle plusieurs tâches indépendantes sur un même dépôt Git, un worktree et un sous-agent par tâche, jusqu'à l'ouverture des PR/MR. |

## Installation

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
