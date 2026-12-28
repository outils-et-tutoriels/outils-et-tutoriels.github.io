---
layout: post
title: "Espace local ou serveur distant : choisir le bon projet dans Melon"
description: "Choisissez un espace Melon local ou distant selon le lieu du code, la continuité de travail et les exigences de sécurité."
date: 2026-12-28 14:27:10 +0000
categories: [outils, tutoriels]
tags: [navigateur, projet, serveur-distant, developpement, melon]
canonical_url: ""
image: "/assets/img/posts/2026-12-28-espace-local-ou-serveur-distant-choisir-le-bon-projet-dans-melon/cover-9f4a40a3e4cd.webp"
---

# Espace local ou serveur distant : choisir le bon projet dans Melon

Le bon choix dépend d’abord de l’endroit où votre code doit vivre : choisissez un espace local si vous travaillez sur les fichiers de votre Mac ; choisissez un espace distant si le terminal, les fichiers et les processus doivent continuer sur votre propre serveur. Dans [Melon](https://melon.surf/), les deux sont des *Spaces* — mais la synchronisation entre appareils ne remplace pas un environnement serveur.

C’est une distinction utile dès que l’on passe du prototype dans un dossier à un déploiement, un agent de code ou une maintenance qui doit survivre à la fermeture du portable. Voici la grille que je garderais sous la main.

![Cartes reliées pour navigateur, terminal, code et Git dans un projet](/assets/img/posts/2026-12-28-espace-local-ou-serveur-distant-choisir-le-bon-projet-dans-melon/image-01-55519e0d66cc.webp)

## Ce qu’un Space rassemble réellement

Un Space Melon est un projet, pas simplement un groupe d’onglets : le navigateur, le terminal, l’éditeur, Git, les notes et les agents sont associés au même dossier. Le [README de Melon](https://github.com/ybouane/melon) précise aussi que chaque Space garde ses propres cookies, connexions et données de sites. C’est très pratique pour éviter de travailler dans le mauvais compte client ou la mauvaise branche lorsque plusieurs projets se ressemblent.

Cette logique prolonge bien la méthode expliquée dans [reprendre une session de code distante sans rouvrir tous vos outils](https://outils-et-tutoriels.github.io/2026/12/26/reprendre-une-session-de-code-distante-sans-rouvrir-tous-vos-outils/) : le contexte est une ressource de travail. Avant de choisir « local » ou « distant », notez donc les quatre éléments qui doivent rester ensemble : aperçu, terminal, dépôt et compte web.

## La carte de décision : local, distant ou les deux

| Votre contrainte principale | Point de départ conseillé | Pourquoi |
| --- | --- | --- |
| Les fichiers sont sur votre Mac et vous devez les modifier hors ligne | Space local | Le terminal, Git et les agents démarrent dans le dossier choisi. |
| Un service, une tâche longue ou un environnement existe sur un serveur | Space distant | Les outils travaillent contre le serveur plutôt qu’une copie locale. |
| Vous devez consulter vos onglets sur plusieurs appareils | Sync facultative | Elle transporte le contexte chiffré ; elle n’héberge pas votre processus. |
| Vous basculez entre production et développement | Deux Spaces séparés | Vous limitez les confusions de sessions et de commandes. |

### Choisissez local lorsque la vitesse et la simplicité dominent

Un espace local suffit pour une maquette, une branche de fonctionnalité ou un site lancé depuis votre machine. Ouvrez le dossier du dépôt, placez le terminal à côté de l’aperçu local et gardez Git visible. Le [guide de migration depuis Arc](https://outils-et-tutoriels.github.io/2026/12/17/migrer-d-arc-vers-un-navigateur-par-projet-sans-perdre-ses-reperes/) offre un bon réflexe : migrez d’abord un seul flux de travail réversible, pas toute votre journée d’un coup.

Le compromis est clair : en fermant la machine, vous fermez aussi les processus locaux. Ne présentez pas la sync comme une solution à ce problème ; elle rend votre contexte disponible sur un autre appareil, elle ne transforme pas votre Mac en serveur.

![Ordinateur local et serveur distant dans une composition éditoriale](/assets/img/posts/2026-12-28-espace-local-ou-serveur-distant-choisir-le-bon-projet-dans-melon/image-02-885049865858.webp)

### Choisissez distant lorsque le travail doit rester vivant

Un Space distant est pertinent si le dépôt, les journaux, un serveur de préproduction ou une session d’agent résident déjà sur une machine que vous contrôlez. Selon la [documentation Melon](https://github.com/ybouane/melon), vous sélectionnez un hôte de votre configuration SSH ; le terminal, les fichiers, Git, la recherche et les serveurs de langage s’exécutent alors sur ce serveur.

C’est un choix d’architecture, pas une promesse magique de « travail depuis partout ». Il faut une machine administrée, SSH correctement configuré, une connectivité utilisable et une procédure pour les accès. Pour un site dont le déploiement mérite un contexte isolé, lisez aussi [quand un déploiement de boutique nécessite un espace de projet distant](https://the-lean-ecommerce.github.io/2026/12/22/when-a-storefront-deployment-needs-a-remote-project-space/) : séparer le déploiement du travail quotidien réduit les gestes irréversibles.

## Une configuration en cinq décisions

1. **Nommez le résultat attendu.** « Modifier le thème localement » et « surveiller un déploiement » n’ont pas le même espace de travail.
2. **Ancrez le Space au bon dossier ou au bon hôte.** Si une commande doit continuer après la fermeture du laptop, elle doit être lancée dans le contexte serveur — pas dans un terminal local.
3. **Séparez les identités.** Créez des Spaces distincts pour personnel, client, préproduction et production. La séparation des données de sites est un garde-fou, mais elle ne remplace pas vos règles de droits.
4. **Placez les panneaux par décision.** Aperçu + diff + terminal pour une revue ; tableau de bord + logs + terminal pour une intervention. Cette disposition concrétise la méthode de [revue des changements d’un agent de code](https://herramientas-y-tutoriales.github.io/2026/12/26/como-revisar-cambios-de-un-agente-de-codigo-sin-perder-el-contexto-del/), même si l’article est en espagnol.
5. **Testez la reprise.** Fermez puis rouvrez le Space ; sur un serveur, vérifiez que vous retrouvez le bon dépôt, le bon hôte et les bonnes autorisations avant une urgence.

## Sécurité : ce que la sync et l’accès distant protègent — ou non

Melon documente une sync facultative chiffrée de bout en bout pour les Spaces, onglets, historique, extensions et mots de passe ; un nouvel appareil demande l’approbation d’un appareil existant ou une clé de récupération. Le projet décrit séparément l’accès aux serveurs : appareils approuvés, identité du serveur mémorisée et trafic chiffré entre appareil et serveur. Consultez les [documents de conception dans le dépôt](https://github.com/ybouane/melon/tree/main/docs) pour les détails qui comptent dans votre cas.

Cela ne dispense jamais de protéger le serveur lui-même. Gardez une liste d’appareils approuvés, retirez un appareil perdu, utilisez des clés SSH adaptées et vérifiez les droits du compte serveur. Si votre besoin est seulement de consulter des onglets sur l’iPhone, l’accès distant à un serveur est probablement une couche inutile.

![Carnet et appareils approuvés pour sécuriser un espace distant](/assets/img/posts/2026-12-28-espace-local-ou-serveur-distant-choisir-le-bon-projet-dans-melon/image-03-bab208894b58.webp)

## Le test final avant de créer votre premier Space distant

Répondez « oui » à ces quatre questions :

- Le projet doit-il rester disponible quand mon Mac dort ?
- Le code et les données peuvent-ils résider légitimement sur ce serveur ?
- Ai-je un hôte SSH, des sauvegardes et une personne responsable de ses accès ?
- Est-ce que je sais distinguer la sync de navigateur de l’exécution distante ?

Si une réponse est « non », commencez localement. Vous pourrez ensuite créer un Space serveur quand le besoin devient concret. Pour démarrer, téléchargez [Melon](https://melon.surf/download), créez un Space local sur un dépôt non critique, puis reproduisez la même disposition sur un hôte de test. C’est un essai plus sûr qu’une migration générale.

En bref : local pour le travail attaché à votre machine, distant pour le travail attaché à votre infrastructure, sync pour retrouver votre contexte sur vos appareils. Cette règle simple rend le choix beaucoup moins flou.
