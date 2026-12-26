---
layout: post
title: "Reprendre une session de code distante sans rouvrir tous vos outils"
description: "Une méthode pour reprendre un terminal ou un agent sur serveur sans confondre synchronisation, accès distant et contexte de projet."
date: 2026-12-26 12:32:03 +0000
categories: [outils, tutoriels]
tags: [developpement, travail-distant, navigateur, ssh, productivite]
canonical_url: ""
image: "/assets/img/posts/2026-12-26-reprendre-une-session-de-code-distante-sans-rouvrir-tous-vos-outils/cover-bb039563eeb8.webp"
---

Quand on reprend un projet depuis un autre appareil, le vrai problème n’est pas de retrouver des onglets : c’est de retrouver le bon dossier, le bon terminal et la bonne session sans exposer ses accès. La méthode la plus sûre consiste à laisser l’exécution sur le serveur, puis à rouvrir un espace de projet qui pointe vers lui. La synchronisation peut restituer vos repères, mais elle ne remplace ni SSH ni une session distante persistante.

[Melon](https://melon.surf/download) est un navigateur macOS organisé autour d’espaces de projet : chaque espace rassemble les onglets, outils et comptes d’un même travail. Son dépôt explique aussi comment un espace peut viser un serveur personnel après configuration SSH. C’est une option intéressante si vous alternez entre un Mac principal et un autre appareil, à condition de bien séparer les couches.

![Deux chemins distincts pour la synchronisation et l’accès au serveur](/assets/img/posts/2026-12-26-reprendre-une-session-de-code-distante-sans-rouvrir-tous-vos-outils/image-01-a917e0179fea.webp)

## Distinguer les trois choses que l’on appelle souvent « reprendre »

La confusion commence lorsque l’on donne le même mot à trois fonctions différentes. Voici ma carte de décision :

| Ce que vous voulez retrouver | Où cela doit vivre | Ce qu’il faut utiliser |
| --- | --- | --- |
| Vos onglets, réglages et repères | Dans le navigateur | Synchronisation, si vous choisissez de l’activer |
| Les fichiers et commandes du projet | Sur votre machine ou votre serveur | Le dossier local ou la connexion SSH correspondante |
| Une tâche longue, un terminal ou un agent en cours | Sur le serveur | Une session persistante et un accès distant contrôlé |
| Un compte client distinct | Dans un espace/profil séparé | Un espace dédié, pas une fenêtre de plus |

Melon documente une synchronisation facultative chiffrée de bout en bout pour les espaces, les onglets et d’autres données navigateur ; ses [détails de conception](https://github.com/ybouane/melon/blob/main/docs/SYNC-E2E.md) précisent que les appareils détiennent les clés. Cela ne veut pas dire qu’un processus tourne sur votre téléphone ou qu’un serveur est déjà configuré. À l’inverse, l’accès à un serveur suppose vos propres prérequis réseau et SSH. La documentation [Remote](https://github.com/ybouane/melon/blob/main/docs/MELON-REMOTE.md) est le bon point de départ avant de lui confier un environnement de production.

Cette distinction évite aussi un mauvais réflexe : partager un mot de passe ou ouvrir une session personnelle pour « dépanner vite ». Si vos contextes sont déjà mélangés, commencez par [créer un espace client séparé sans mélanger vos comptes personnels](https://outils-et-tutoriels.github.io/2026/12/19/creer-un-espace-client-separe-sans-melanger-vos-comptes-personnels/).

## La fiche de reprise en cinq champs

Avant de quitter votre poste, laissez une fiche courte dans les notes du projet. Elle rend la reprise plus fiable qu’un fil de messages ou une capture d’écran.

1. **Le lieu d’exécution.** Écrivez le nom du dépôt et précisez « local » ou le nom du serveur.
2. **Le point d’entrée.** Notez la branche, la commande de démarrage ou l’URL de prévisualisation, sans coller de secret.
3. **L’état de la tâche.** Une phrase suffit : « migration en cours, tests X à relancer ».
4. **La frontière de sécurité.** Indiquez ce qui nécessite une approbation : production, base de données, clés, achats ou publication.
5. **Le prochain contrôle.** Définissez une vérification observable, par exemple relancer les tests ou examiner le diff avant toute fusion.

![Fiche de reprise de projet composée de cinq repères](/assets/img/posts/2026-12-26-reprendre-une-session-de-code-distante-sans-rouvrir-tous-vos-outils/image-02-0153890218a7.webp)

Cette fiche est particulièrement utile avec un agent. Melon présente Claude et Codex comme des outils ouverts dans le dossier de l’espace ; cela peut réduire les erreurs de contexte, mais ne transforme pas l’agent en système d’orchestration autonome. Gardez les mêmes règles d’approbation et de revue que dans votre terminal habituel.

## Préparer un espace distant sans créer une porte ouverte

Pour un projet qui doit survivre à la fermeture du Mac, procédez dans cet ordre :

1. **Stabilisez le projet sur le serveur.** Vérifiez le dépôt, les droits d’accès et la manière de retrouver les journaux. N’installez pas d’abord une nouvelle interface : assurez-vous d’abord que SSH et votre compte serveur fonctionnent selon vos règles.
2. **Créez un espace dédié.** Dans Melon, rattachez l’espace au bon dossier ou au bon hôte, plutôt que de recycler votre espace personnel. Les cookies et données de site peuvent ainsi rester distincts par espace.
3. **Ouvrez seulement les outils utiles.** Terminal, aperçu local ou distant, documentation et Git suffisent souvent. Plus vous reproduisez de fenêtres, moins la reprise est claire.
4. **Testez la reprise à froid.** Fermez le navigateur, reprenez depuis l’autre appareil et vérifiez que vous pouvez identifier le dépôt, lire l’état Git et retrouver le prochain contrôle sans deviner.
5. **Ajoutez la synchronisation séparément.** Elle est utile pour retrouver les repères sur vos appareils autorisés ; elle ne dispense jamais de vérifier la cible distante.

![Session de code persistante reliée à un serveur](/assets/img/posts/2026-12-26-reprendre-une-session-de-code-distante-sans-rouvrir-tous-vos-outils/image-03-2e188e559a96.webp)

Le dépôt de Melon indique qu’une connexion distante est chiffrée de bout en bout entre l’appareil et le serveur et que les terminaux ou agents peuvent continuer côté serveur. C’est une propriété du flux décrit par le projet, pas une garantie que votre configuration est sûre par défaut : inspectez les appareils approuvés, les clés et les permissions du serveur.

## Deux scénarios où il vaut mieux choisir une autre approche

Un serveur distant est excessif si le travail tient dans un petit dépôt local et que vous n’avez aucun besoin de reprise multi-appareil. Un gestionnaire de terminaux classique ou une session SSH déjà administrée peut être plus simple. De même, si vous avez surtout besoin de déplacer vos onglets, la synchronisation seule est le bon outil : ne créez pas un serveur pour résoudre un problème d’organisation personnelle.

À l’inverse, si votre difficulté est la migration depuis Arc, commencez par [migrer d’Arc vers un navigateur par projet sans perdre ses repères](https://outils-et-tutoriels.github.io/2026/12/17/migrer-d-arc-vers-un-navigateur-par-projet-sans-perdre-ses-reperes/). Et si votre projet inclut du contenu, la même discipline de contexte vaut aussi pour la publication : [choisir les images d’un article Shopify](https://outils-et-tutoriels.github.io/2026/12/25/photos-produit-stock-ou-ia-choisir-les-images-d-un-article-shopify/) ou [choisir une réécriture sans diluer son idée](https://outils-et-tutoriels.github.io/2026/12/19/post-x-choisir-une-reecriture-sans-diluer-votre-idee/) sont deux exemples où une fiche claire évite de reprendre au mauvais endroit.

## Votre prochaine action

Installez ou ouvrez Melon uniquement après avoir choisi votre premier projet de reprise. Créez un espace distinct, écrivez les cinq champs ci-dessus, puis faites un test depuis un autre appareil. Si vous retrouvez le dépôt, le contexte et le contrôle suivant sans chercher dans vos messages, votre espace est prêt. Sinon, corrigez la fiche ou les droits SSH avant d’ajouter de nouveaux outils.

La bonne reprise n’est pas celle qui rouvre le plus d’onglets : c’est celle qui permet de savoir, en deux minutes, où le code tourne, ce qui est en cours et quelle vérification faire ensuite.
