---
layout: post
title: "Migrer d’Arc vers un navigateur par projet sans perdre ses repères"
description: "Une méthode prudente pour passer d’Arc à un navigateur par projet : inventaire, import, espaces et contrôle des accès."
date: 2026-12-17 11:32:02 +0000
categories: [outils, tutoriels]
tags: [navigateur, productivite, macos, organisation, arc]
canonical_url: ""
image: "/assets/img/posts/2026-12-17-migrer-d-arc-vers-un-navigateur-par-projet-sans-perdre-ses-reperes/cover-1a9054c9d703.webp"
---

# Migrer d’Arc vers un navigateur par projet sans perdre ses repères

Quitter Arc ne devrait pas vouloir dire repartir de zéro. Le chemin le plus sûr consiste à inventorier ce qui compte vraiment — onglets actifs, comptes, favoris et contexte de travail — puis à recréer un espace par projet avant d’importer le reste. Pour un Mac Apple Silicon, [Melon](https://melon.surf/) propose cette logique : chaque Space rassemble onglets, outils et données de site autour d’un dossier ou d’un serveur.

Cette méthode convient surtout si vos fenêtres mélangent aujourd’hui client, dépôt, documentation et navigation personnelle. Elle ne transforme pas un navigateur en outil magique : vérifiez d’abord que macOS 13 ou plus récent et Apple Silicon correspondent bien à votre machine.

![Cartes de projet, code et accès rangées avant migration](/assets/img/posts/2026-12-17-migrer-d-arc-vers-un-navigateur-par-projet-sans-perdre-ses-reperes/image-01-625cb68fa713.webp)

## Avant l’import : faites un inventaire qui sert vraiment

N’exportez pas tout par réflexe. Créez trois listes, même brèves :

1. **Travail en cours** : les onglets qui doivent rouvrir lundi matin, les previews locales et les tableaux de bord.
2. **Accès** : les comptes client, les profils de test, les extensions indispensables et les clés de sécurité.
3. **Archives** : les lectures, favoris et groupes d’onglets que vous consultez rarement.

Cette séparation évite de copier un désordre d’un navigateur à l’autre. C’est la même idée que dans notre méthode pour [organiser navigateur, terminal et code par projet](https://outils-et-tutoriels.gitlab.io/guides/2026/12/09/organiser-navigateur-terminal-et-code-par-projet-une-methode-en-5-fich/) : le contexte utile vaut plus qu’une longue barre d’onglets.

Voici la carte de décision que je recommande :

| Élément | À importer maintenant ? | Où le ranger ? |
| --- | --- | --- |
| Onglets d’un lancement actif | Oui | Space du projet |
| Compte personnel | Oui, mais séparé | Space personnel |
| Favoris de lecture | Plus tard | Dossier de favoris |
| Extension rarement utilisée | Non, au départ | Liste de contrôle |
| Jeton, mot de passe ou clé | Ne pas exporter aveuglément | Gestionnaire approuvé |

## Créez d’abord les espaces, puis seulement les onglets

Melon décrit un Space comme un projet : les onglets, le terminal, l’éditeur, Git et les agents y suivent le dossier choisi. Son [dépôt open source](https://github.com/ybouane/melon) documente aussi l’import depuis Arc, Chrome, Brave, Edge et Safari. Commencez avec deux ou trois Spaces, pas dix : par exemple « client A », « produit interne » et « personnel ».

Pour chaque Space, rattachez le dossier local correspondant. Ajoutez ensuite un petit noyau d’onglets : la documentation, le preview local, l’outil de suivi et la revue de code. Si vous utilisez un serveur, traitez l’accès distant comme un projet distinct : SSH, identité de serveur et appareils autorisés méritent leur propre vérification.

![Kit de travail organisé autour d’un dossier de projet](/assets/img/posts/2026-12-17-migrer-d-arc-vers-un-navigateur-par-projet-sans-perdre-ses-reperes/image-02-0c057bc35e35.webp)

Cette étape est aussi le bon moment pour éviter le mélange de cookies. Un Space sépare les données de site et les connexions ; cela aide à maintenir deux comptes du même service sans les confondre. Pour le cas des clients et des dépôts, notre guide sur [deux dépôts sans mélanger comptes ni terminaux](https://outils-et-tutoriels.gitlab.io/guides/2026/12/10/travailler-sur-deux-depots-sans-melanger-les-comptes-ni-les-terminaux/) donne une règle simple : un espace, un contexte de confiance.

## Faites un import minimal et testez le quotidien

L’import peut restaurer beaucoup de choses ; votre objectif n’est pourtant pas de valider un compteur. Pendant deux jours, travaillez avec un seul Space pilote et contrôlez :

- l’ouverture des sites qui demandent une authentification ;
- les extensions dont vous dépendez réellement ;
- le bon dossier dans le terminal et l’éditeur ;
- le comportement d’un aperçu local et des DevTools ;
- la séparation entre compte de test et compte client.

Melon s’appuie sur Chromium et indique prendre en charge les extensions Manifest V3. Cela ne garantit pas qu’une extension particulière se comportera parfaitement : vérifiez celles qui touchent aux mots de passe, à la sécurité ou au développement avant de désinstaller votre ancien navigateur. Gardez Arc disponible jusqu’à la fin de ce test.

## Ne confondez pas synchronisation et accès à distance

C’est le point qui mérite le plus de précision. La synchronisation facultative de Melon concerne les Spaces et certaines données entre appareils pris en charge ; elle demande l’approbation d’un appareil ou une clé de récupération. L’accès à un Space distant est autre chose : il suppose votre serveur et une configuration SSH.

Autrement dit, un onglet retrouvé sur l’iPhone ne prouve pas qu’un terminal distant est prêt, et un terminal distant persistant ne dispense pas de gérer les appareils approuvés. Si vous changez aussi de Mac, appliquez ce [protocole de reprise d’espace de projet](https://outils-et-tutoriels.gitlab.io/guides/2026/12/13/changer-de-mac-sans-perdre-son-espace-de-projet-le-protocole-de-repris/) avant d’effacer l’ancienne machine.

![Checklist de vérification finale pour un changement de navigateur](/assets/img/posts/2026-12-17-migrer-d-arc-vers-un-navigateur-par-projet-sans-perdre-ses-reperes/image-03-47a6b2e54098.webp)

## La checklist avant de fermer Arc

Ne désinstallez rien tant que ces cinq points ne sont pas cochés :

- vos trois workflows les plus fréquents démarrent depuis le bon Space ;
- vos comptes importants se connectent au bon profil ;
- vos favoris irremplaçables sont exportés ou retrouvés ;
- une sauvegarde de vos données sensibles existe ailleurs que dans le navigateur ;
- vous avez testé au moins une reprise après redémarrage.

Si l’un de ces points bloque, gardez Arc comme filet de sécurité et corrigez seulement ce qui manque. Si tout passe, vous aurez gagné une structure plus lisible : le navigateur cesse d’être une pile d’onglets et devient le point d’entrée d’un projet. Téléchargez [Melon pour Mac](https://melon.surf/download) lorsque votre machine est compatible, puis commencez par un seul Space pilote.
