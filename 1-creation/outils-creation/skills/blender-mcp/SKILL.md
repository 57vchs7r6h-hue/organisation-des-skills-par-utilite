---
name: blender-mcp
description: "Installer et utiliser MCP for Blender, pour piloter le Blender ouvert sur l'ordinateur de l'utilisateur : modéliser, éclairer, animer, vérifier et rendre une scène 3D. À utiliser pour « connecte Blender », « blender mcp » ou une création 3D à faire dans son Blender."
---

# MCP for Blender

Dépôt officiel : https://github.com/ahujasid/mcp-for-blender (licence GPL v3). Outil tiers, non affilié à Blender. L'outil évolue vite : relire le README avant une installation.

## Quand l'utiliser

- Blender est ouvert sur l'ordinateur de l'utilisateur et les outils du connecteur `blender` sont présents : les utiliser.
- Ordinateur non connecté : mettre cette partie en pause, le dire, et la reprendre quand il l'est. Un rendu sans interface reste possible avec le paquet Python `bpy`.

## Installation sous Windows

1. Blender 3.0 ou plus, depuis https://www.blender.org.
2. PowerShell : `winget install --id=astral-sh.uv -e`
3. Nouvelle fenêtre PowerShell : `uvx mcp-for-blender install-addon`
4. Application Claude, Settings, Developer, Edit Config : ajouter l'entrée `blender` sans effacer les autres.

```json
{
  "mcpServers": {
    "blender": {
      "command": "uvx",
      "args": ["mcp-for-blender"],
      "env": { "DISABLE_TELEMETRY": "true", "BLENDER_MCP_SAFE_MODE": "1" }
    }
  }
}
```

5. Blender, Edit, Preferences, Add-ons : activer « MCP for Blender ». Laisser « Allow Telemetry » décoché.
6. Quitter complètement Claude, puis le rouvrir.

Erreur `spawn uvx ENOENT` : mettre le chemin complet donné par `where uvx` dans `command`.

## Travailler dans une scène

1. `get_addon_status`, puis `get_scene_info` avant toute modification.
2. Si la scène contient déjà un travail, demander d'enregistrer une copie d'abord.
3. Avancer par petites étapes avec `execute_blender_code`, et contrôler chaque étape avec `look`.
4. Montrer une image test et attendre l'accord avant un rendu long.
5. Donner des noms clairs aux objets et ranger la scène en collections.

## Règles

- Garder le mode protégé actif. Si un script est bloqué, le corriger au lieu de désactiver la protection.
- `generate_3d`, `generate_image`, `generate_video`, `generate_gaussian_world` et `render_cloud` peuvent être payants ou envoyer la scène à un service externe : demander l'accord avant chaque premier usage.
- Vérifier la licence des modèles importés (Sketchfab, Poly Pizza) avant un usage commercial.
- Un gros rendu occupe la carte graphique : prévenir l'utilisateur avant de le lancer.
