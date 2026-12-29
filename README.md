# organisation-des-skills-par-utilite

29 skills rangés par utilité. Chaque dossier contient un plugin, à activer ou désactiver séparément.

## 1-creation (`outils-creation`)

Vidéos, animations, sites, schémas et Blender.

| Skill | À quoi il sert |
| --- | --- |
| huashu-motion | Créer une vidéo animée, un lancement, un explicatif ou un habillage en motion design avec musique et effets, puis la corriger image par image. À utiliser pour « fais-moi une vidéo animée », « motion design », « clip promo animé ». |
| video | Choisir la bonne méthode vidéo (code, IA, avatar, capture d'écran), écrire le script ou le prompt, analyser le montage d'une vidéo et découper un long format en clips TikTok, Reels ou Shorts. |
| frontend-design | Donner une direction visuelle originale à un site, une page ou une interface : palette, typographie, mise en page. À utiliser quand un design doit éviter le style générique. |
| diagram-maker | Faire un schéma : organigramme, flux, architecture, concept, tableau blanc à main levée. Sortie SVG/HTML ou Excalidraw modifiable. |
| blender-mcp | Installer et utiliser MCP for Blender, pour piloter le Blender ouvert sur l'ordinateur de l'utilisateur. |

## 2-boutique (`outils-boutique`)

Fiches produits, SEO, marketing, prospection et réponses clients.

| Skill | À quoi il sert |
| --- | --- |
| product-description-generator | Écrire ou améliorer une fiche produit (titre, description, mots-clés, texte Google) pour Shopify, eBay, Etsy, TikTok Shop ou Amazon. |
| seo-audit | Trouver pourquoi un site ou une page ressort mal sur Google : indexation, titres, contenu, vitesse, référencement local. À utiliser pour « audit SEO », « mon site n'apparaît pas », « mon trafic a chuté ». |
| marketing-plan | Construire un plan marketing complet sur 12 mois : canaux, budget, priorités, objectifs. À utiliser pour un vrai plan, pas pour une simple idée. |
| cold-email | Écrire un premier e-mail professionnel et ses relances vers une entreprise (fournisseur, grossiste, partenaire), ou comprendre pourquoi personne ne répond. |
| draft-response | Rédiger la réponse à un client dans une situation délicate : retard, remboursement, refus, réclamation, mauvaise nouvelle. |
| linkedin-content | Écrire, corriger ou décliner une publication LinkedIn : récit, tutoriel, carrousel, sondage. |
| newsworthiness-check | Noter si une annonce ou une idée intéressera vraiment des journalistes, ou si une actualité mérite qu'on rebondisse dessus. |

## 3-gestion (`outils-gestion`)

Budget, tableurs, contrats, conformité, procédures, réunions et recrutement.

| Skill | À quoi il sert |
| --- | --- |
| budget-planner | Construire un budget annuel ou de projet dans Excel, avec hypothèses, détail par mois et synthèse. |
| audit-xls | Vérifier un tableur : formules fausses, erreurs, valeurs écrites en dur, totaux incohérents. |
| csv-data-visualizer | Transformer un fichier CSV (ventes, stock, statistiques) en graphiques, rapport ou tableau de bord interactif. |
| contract-review | Relire un contrat, un NDA ou des conditions de fournisseur : clauses risquées expliquées simplement et corrections proposées. |
| compliance-audit | Repérer les manques possibles d'un site ou d'une application : RGPD, accessibilité, paiement, e-mails. |
| sop-writer | Écrire une procédure claire étape par étape (préparer une commande, contrôler un produit, traiter un retour) dans un document Word. |
| meeting-minutes | Transformer une transcription, un chat ou des notes en compte rendu avec décisions et tâches, dans un document Word. |
| executive-deck | Construire une présentation qui défend une décision ou un bilan, avec la réponse dès le début et un message par diapositive. |
| hiring-scorecard | Préparer un recrutement : critères, grille de notation et questions d'entretien identiques pour tous. |
| cv-tailor | Adapter un CV à une offre d'emploi : mots-clés, expériences réécrites, lisibilité par les logiciels de tri. |

## 4-recherche-et-ecriture (`outils-recherche-ecriture`)

Recherche, textes plus naturels et mise à l'épreuve des idées.

| Skill | À quoi il sert |
| --- | --- |
| humanizer | Rendre un texte plus naturel et retirer le style « écrit par une IA » sans changer le sens, en français ou en anglais. |
| recherche-web | Mener une recherche web approfondie avec plusieurs sources vérifiées et comparées. Variante légère, sans sous-agents, à utiliser si aucun autre skill de recherche n'est actif ou si l'utilisateur la nomme. |
| literature-review | Faire une revue de littérature scientifique : PubMed, arXiv, tri des études, vérification des citations. |
| grilling | Mettre une idée, un plan ou une décision à l'épreuve par des séries de questions exigeantes. Seulement si l'utilisateur le demande : « cuisine-moi », « challenge mon idée », « teste mon plan ». |

## 5-code (`outils-code`)

Audit de code, cahier des charges et automatisations n8n.

| Skill | À quoi il sert |
| --- | --- |
| ponytail-audit | Auditer tout un projet de code : bugs, sécurité, montée en charge, tests manquants, code inutile. Seulement si l'utilisateur demande un audit. |
| create-prd | Écrire le cahier des charges court d'une application, d'un jeu ou d'une fonctionnalité. |
| n8n-error-handling | Rendre fiable une automatisation n8n : erreurs, relances automatiques, alertes, codes de réponse. |

Les licences et la source de chaque skill sont dans son dossier (`LICENSE`, `SOURCE.txt`).

## Créer un fichier `.plugin`

Depuis le dossier d'un plugin, par exemple `2-boutique/outils-boutique` :

```
zip -r ../../outils-boutique.plugin .
```
