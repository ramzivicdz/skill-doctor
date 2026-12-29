![Skill Doctor](assets/banner.png)

# Skill Doctor 🩺

[![Licence : MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[English](README.md) · [العربية](README.ar.md)

**Avant d'installer ce pack de skills, ce plugin ou ce serveur MCP :
qu'est-ce qu'il y a vraiment dedans, combien ça va coûter à ton quota
à chaque conversation, et est-ce que c'est dangereux ? Skill Doctor le
lit d'abord et te le dit en mots simples — puis installe seulement les
parties que tes projets utilisent vraiment.**

Compatible avec tous les outils d'agents (Claude Code, Antigravity,
Cursor, Codex, Windsurf, Copilot…) et tous les packs : skills GitHub,
bundles de plugins, serveurs MCP, connecteurs.

## Le problème

Un pack de skills n'est pas gratuit juste parce qu'il est open source :

- Ses descriptions se chargent dans **chaque conversation** et mangent
  ton quota avant même que tu écrives un mot
- Les packs entiers livrent des centaines de skills pour des stacks
  que tu n'utilises pas
- Les scripts dedans peuvent appeler le réseau, supprimer des
  fichiers ou demander des clés
- Les doublons poussent en silence hors budget les skills qu'il te faut
- Les étoiles et un beau README ne prouvent rien de tout ça

## Ce que fait Skill Doctor

1. **Audit d'abord, en lecture seule** — source, licence, dernier
   commit, Issues, contenu réel contre promesses. Rien installé, rien lancé.
2. **Coût quota en chiffres** — combien de skills/outils, poids des
   descriptions par conversation (estimation honnête), doublons, risque budget.
3. **Risques en mots simples** — chaque script lu et expliqué, appels
   réseau, suppressions, permissions, clés et payants cachés nommés.
4. **Carte verdict** — INSTALLER À LA CARTE / TOUT INSTALLER /
   ATTENDRE / NE PAS INSTALLER, notée /10, skills utiles et inutiles par nom.
5. **Installation à la carte** — seulement ce qui sert à tes projets
   actuels. Le reste reste dehors, listé, réversible. **Rien n'est supprimé.**
6. **Vérification** — comptes avant/après, un vrai test par skill installé.


![How it works](assets/how-it-works.png)

## C'est sûr ? Ce qu'il ne fait PAS

Skill Doctor, c'est du Markdown : des règles et des prompts. Aucun
exécutable, aucun installateur, aucun compte, aucune clé API, rien
n'est envoyé nulle part. Il ne lance jamais un script d'installation
qu'il n'a pas lu, et il ne te demande jamais tes clés en chat. Si un
pack a besoin d'une clé, il te dit laquelle et où tu la colles dans
l'outil lui-même.

## Installation

### Le plus simple : télécharger le zip (sans code)

1. Va dans **Releases → Latest**
2. Dans **Assets**, télécharge `skill-doctor.zip` (pas le zip du code source)
3. Dézippe, puis copie le dossier `skill-doctor/` comme ci-dessous selon ton outil

### Ou laisse ton IA l'installer

Donne le lien de ce dépôt à ton agent et dis-lui : « Installe-moi ce
skill : lis d'abord le README, explique-moi ce que tu vas copier et
où, puis installe. Audit en lecture seule d'abord, ne supprime rien. »

### Claude Code
Copie `skill-doctor/` dans `~/.claude/skills/`, puis demande :
« Utilise skill-doctor : audite ce pack avant que je l'installe : <lien> »

### Antigravity
Copie le folder dans tes skills globaux (`~/.gemini/skills/`), ou colle
le prompt d'audit de `references/audit-prompts.md`.

### Cursor / Codex / autres agents
Colle le prompt d'audit générique de `references/audit-prompts.md`, puis
installe les règles de `templates/` dans tes instructions globales.

## Compagnon

[Quota Saver](https://github.com/ramzivicdz/quota-saver) — audite et
réduit la consommation de tokens/quota de ton agent. Skill Doctor
vérifie les packs avant qu'ils entrent ; Quota Saver nettoie ce qui
est déjà dedans.

## Licence

MIT — utilise-le, forke-le, partage-le, même dans tes projets
commerciaux (garde la mention de licence ; aucune garantie). S'il
t'évite un mauvais pack, mets une étoile ⭐ et partage ta carte
verdict dans une Issue.
