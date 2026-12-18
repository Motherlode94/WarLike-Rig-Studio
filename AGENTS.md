# Règles du dépôt — WarLike Rig Studio

## Ce dépôt

Un prototype pour préparer un rig humanoïde à partir d'un modèle GLB, riggé ou non, dans le navigateur. Le cœur (`rig-core.mjs`, `rig-roundtrip.mjs`, `skin-smoothing.mjs`…) est testé sans navigateur.

## Avant de proposer un changement

```sh
node --test tests/*.test.mjs
```

## Interdit ici

- Modifier le nombre de sommets d'un modèle ou réduire la définition de son visage : c'est la promesse de l'outil, et les tests d'aller-retour la vérifient.
- Écraser le fichier d'origine de l'utilisateur : l'export est un nouveau fichier.
- Envoyer un modèle à un serveur : tout se fait sur la machine de l'utilisateur (WL-LOCAL-001).
- Présenter un rig comme « prêt pour la production » : c'est un prototype (v0.9), et le résultat se vérifie dans l'outil de destination (WL-HONEST-001).
- Mettre dans le dépôt un modèle dont les droits ne sont pas établis ; les tests fabriquent leurs maillages.
- Charger une bibliothèque depuis un autre site : three.js est servi depuis `vendor/` (WL-WEB-004). Modifier la table d'import de `index.html` sans mettre à jour son empreinte dans `_headers` (`npm test` le signale).

## Autorisations

- Travail sur branche dédiée ; cinq pull requests ouvertes au plus (WL-PR-005).
- Ouvrir une PR, fusionner, modifier `main`, déployer ou toucher à Cloudflare : autorisation explicite du propriétaire (WL-PR-006).

## Règles communes

Ce dépôt suit la bible de production WarLike (dépôt `WarLike-Bible-`). Quand les capacités changent, le README et la version changent dans la même PR (WL-WORK-004).
