# YTECH Documentation

![Docusaurus](https://img.shields.io/badge/Docusaurus-3.10.0-2e8555?style=for-the-badge)
![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Docs](https://img.shields.io/badge/Documentation-Technique_%26_Cybers%C3%A9curit%C3%A9-0f172a?style=for-the-badge)

Documentation technique du projet **YTECH Solutions**, construite avec **Docusaurus**, pour présenter une infrastructure applicative sécurisée autour de deux volets:

- un **site vitrine** exposé publiquement ;
- une **application RH interne** avec des enjeux plus forts de contrôle d'accès, d'administration et de sécurité.

Le dépôt ne sert pas seulement à afficher des pages de documentation. Il documente une démarche complète de **déploiement**, **segmentation**, **durcissement**, **supervision**, **journalisation**, **gestion des secrets** et **évaluation de la posture de sécurité**.

## Aperçu

La documentation couvre l'ensemble du cycle du projet:

- compréhension du contexte et des objectifs ;
- présentation fonctionnelle du site vitrine et de l'application RH ;
- comparaison entre l'architecture initiale et l'architecture finale ;
- déploiement applicatif et sécurisation de l'exposition web ;
- mise en place d'outils d'exploitation et d'observation ;
- analyse des résultats, des limites et des difficultés rencontrées.

## Ce Que Contient La Documentation

### 1. Cadrage du projet

Les premières pages posent le contexte global:

- `docs/intro.md` : explique la logique du projet et le périmètre documentaire ;
- `docs/presentation-projet.md` : présente le site vitrine, l'application RH et les captures de démonstration ;
- `docs/objectifs.md` : formalise les objectifs techniques, sécuritaires et pédagogiques ;
- `docs/equipe-et-repartition.md` : décrit les responsabilités de chaque membre de l'équipe.

### 2. Architecture

Cette partie montre l'évolution de l'infrastructure:

- `docs/architecture/architecture-initiale.md` : état de départ, faiblesses et limites observées ;
- `docs/architecture/architecture-finale.md` : architecture cible, logique de DMZ et rôle des composants ;
- `docs/architecture/environnement-technique.md` : vue d'ensemble des technologies, services et outils utilisés.

### 3. Déploiement et sécurisation

Cette section documente la mise en production technique:

- `docs/securisation/deploiement-application.md` : chaîne de déploiement du site vitrine et de l'application RH ;
- `docs/securisation/pare-feu-opnsense.md` : filtrage réseau et règles OPNsense ;
- `docs/securisation/reverse-proxy-nginx.md` : reverse proxy Nginx et exposition des services ;
- `docs/securisation/securisation-serveur-linux.md` : hardening Linux, SSH, Fail2Ban, Lynis et Suricata ;
- `docs/securisation/waf.md` : intégration d'un WAF SafeLine pour compléter la protection web.

### 4. Services et outils d'exploitation

Cette partie détaille les briques de supervision, d'administration et d'audit:

- `docs/services/acces-distant-vpn.md` : accès distant avec Tailscale et Ngrok ;
- `docs/services/centralisation-logs-graylog.md` : centralisation des journaux avec Graylog ;
- `docs/services/gestion-secrets-bitwarden.md` : gestion des secrets avec Vaultwarden / Bitwarden ;
- `docs/services/assistant-ia-local.md` : assistant IA local avec Open WebUI et Ollama ;
- `docs/services/scans-vulnerabilites-nessus.md` : scans de vulnérabilités avec Nessus ;
- `docs/services/pentest.mdx` : accès au rapport de pentest PDF ;
- `docs/services/supervision-zabbix.md` : supervision et suivi de disponibilité avec Zabbix.

### 5. Analyse et restitution

Les dernières pages servent à prendre du recul sur le projet:

- `docs/analyse/problemes-rencontres.md` : difficultés techniques et organisationnelles ;
- `docs/analyse/resultats-obtenus.md` : résultats techniques, sécuritaires et opérationnels ;
- `docs/analyse/analyse-financiere.mdx` : accès au livrable Excel d'analyse financière ;
- `docs/analyse/conclusion.md` : synthèse globale et perspective finale.

## Livrables Annexes

Le site publie aussi des annexes directement téléchargeables:

- `static/pentest/rapport-pentest-ytech-2026-v2.pdf`
- `static/finance/Ytech_Analyse_Financiere.xlsx`
- `static/img/...` : captures d'écran et schémas utilisés comme preuves visuelles

## Stack Technique

- `Docusaurus 3.10`
- `React 19`
- `Node.js >= 20`
- `Markdown / MDX`

## Lancer Le Projet En Local

```bash
npm install
npm run start
```

Le site local démarre ensuite en mode développement avec rechargement automatique.

## Générer Le Build

```bash
npm run build
```

Le build statique est généré dans le dossier `build/`.

## Déploiement GitHub Pages

Le workflow [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) construit et publie automatiquement le site sur **GitHub Pages** à chaque push sur la branche `main`.

Configuration actuelle du projet:

- `organizationName`: `ytech-solutions-projet`
- `projectName`: `YTECH-Documentation`
- `baseUrl`: `/YTECH-Documentation/`

Si tu pushes ce projet sur un dépôt GitHub personnel lié à **`othmanebenamar10`**, il faudra aussi mettre à jour [`docusaurus.config.js`](./docusaurus.config.js) pour aligner:

- `url`
- `organizationName`
- `projectName`
- `baseUrl`
- les liens GitHub visibles dans la navbar, le footer et `editUrl`

## Structure Du Projet

```text
.
├── .github/workflows/       # Déploiement GitHub Pages
├── docs/                    # Documentation principale
├── static/                  # Images, PDF, fichiers annexes
├── src/                     # Personnalisation Docusaurus
├── docusaurus.config.js     # Configuration globale du site
├── sidebars.js              # Organisation du menu documentaire
├── package.json             # Scripts et dépendances
└── README.md                # Présentation du dépôt
```

## Positionnement Du Projet

Cette documentation a une valeur à la fois:

- **technique**, parce qu'elle montre une architecture réellement exploitée ;
- **sécurité**, parce qu'elle documente les mécanismes de réduction de surface d'attaque ;
- **opérationnelle**, parce qu'elle intègre supervision, logs, accès distant et gestion des secrets ;
- **pédagogique**, parce qu'elle explique les choix, les limites et les résultats de manière structurée.

## Licence

Ce dépôt ne contient pas encore de fichier `LICENSE` dédié.

En l'état, la documentation et les livrables sont donc publiés **sans licence explicite définie dans le dépôt**.
Si tu veux une diffusion claire sur GitHub, il faudra ajouter ensuite une licence formelle comme `MIT`, `Apache-2.0` ou une licence plus restrictive selon l'usage attendu.

## Statut Git Dans Ce Dossier

Le dossier fourni actuellement ne contient pas de dépôt Git initialisé localement: aucun dossier `.git` n'est présent.  
Je peux donc préparer les fichiers, mais pas pousser directement sur GitHub tant que le projet n'est pas relié à un dépôt.
