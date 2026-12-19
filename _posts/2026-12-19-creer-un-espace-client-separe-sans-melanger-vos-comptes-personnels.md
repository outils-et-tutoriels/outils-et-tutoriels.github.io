---
layout: post
title: "Créer un espace client séparé sans mélanger vos comptes personnels"
description: "Une méthode en cinq contrôles pour isoler un nouveau projet client, ses accès et ses outils dans un navigateur par projet."
date: 2026-12-19 01:42:41 +0000
categories: [outils, tutoriels]
tags: [navigateur, projet-client, comptes, productivite, melon]
canonical_url: ""
image: "/assets/img/posts/2026-12-19-creer-un-espace-client-separe-sans-melanger-vos-comptes-personnels/cover-bb210b1d7a9d.webp"
---

# Créer un espace client séparé sans mélanger vos comptes personnels

Lorsqu’un nouveau client arrive, ouvrir quelques onglets dans le navigateur habituel paraît plus rapide. C’est pourtant le moment où un compte personnel peut rester connecté, où un favori interne apparaît en partage d’écran ou où une commande part dans le mauvais dépôt. La réponse pratique est de créer un espace de projet dédié dès le début. Dans Melon, un *Space* réunit les onglets, données de site et outils d’un projet autour d’un dossier. Cela réduit les erreurs de contexte ; ce n’est ni une promesse de sécurité totale, ni un remplacement du gestionnaire de mots de passe, des droits d’accès ou des règles du client.

Ce guide vise les indépendants et petites équipes qui alternent plusieurs missions. Une organisation soumise à des exigences réglementaires doit aussi appliquer ses propres règles d’identité, d’appareil et de révocation.

![Objets de contrôle pour préparer un espace client séparé](/assets/img/posts/2026-12-19-creer-un-espace-client-separe-sans-melanger-vos-comptes-personnels/image-01-3bdcada74a4c.webp)

## La fiche de démarrage en cinq contrôles

Préparez cette fiche avant de recevoir un mot de passe. Elle rend la séparation répétable sans inscrire de secret :

| Contrôle | Décision | Erreur évitée |
| --- | --- | --- |
| Nom | Projet et couleur reconnaissables | Ouvrir le mauvais contexte |
| Dossier | Emplacement local ou serveur identifié | Lancer une commande au mauvais endroit |
| Identités | Domaines où employer le compte client | Confondre comptes personnel et professionnel |
| Onglets | Admin, aperçu, documentation, suivi | Accumuler des onglets sans rôle |
| Sortie | Accès à retirer, dossier à archiver | Laisser un accès ambigu |

La fiche indique où chercher ; vos identifiants et codes de récupération restent dans le gestionnaire de mots de passe.

## 1. Créez l’espace avant d’ouvrir les invitations

L’ordre a son importance. Créez d’abord l’espace, puis ouvrez les invitations et les liens d’administration *dans cet espace*. Le [dépôt officiel de Melon](https://github.com/ybouane/melon) présente les Spaces comme des projets avec leurs propres onglets, connexions et données de site. Il décrit aussi un terminal, un éditeur, Git et des agents qui peuvent suivre le dossier du projet.

Choisissez un dossier sans ambiguïté, par exemple `clients/atelier-bleu`, puis regardez le chemin du premier terminal. Si vous travaillez sur un serveur, c’est une décision distincte : une configuration SSH opérationnelle et des accès approuvés restent indispensables.

## 2. Commencez avec quatre vues, pas trente onglets

Pour une mission web, partez de l’administration, de l’aperçu public ou local, de la documentation métier et d’un tableau de suivi. Ajoutez dépôt, terminal et notes seulement lorsqu’ils servent une action précise. Cette limite force chaque vue à justifier sa présence.

Pour l’agencement quotidien de ces outils, notre méthode en [cinq fiches pour organiser navigateur, terminal et code par projet](https://outils-et-tutoriels.gitlab.io/guides/2026/12/09/organiser-navigateur-terminal-et-code-par-projet-une-methode-en-5-fich/) est un bon complément.

![Trois outils regroupés dans un même espace de projet](/assets/img/posts/2026-12-19-creer-un-espace-client-separe-sans-melanger-vos-comptes-personnels/image-02-ee126b174728.webp)

## 3. Considérez chaque connexion comme une identité distincte

L’intérêt d’un espace séparé n’est pas seulement esthétique. Melon indique que chaque Space conserve des cookies, sessions et données de site séparés. Connectez-vous donc au compte du client après avoir ouvert son espace, puis contrôlez le nom du compte dans les services sensibles : boutique, DNS, publicité, analytique ou hébergement.

Cette séparation ne remplace ni l’authentification à deux facteurs, ni les comptes individuels, ni la révocation des collaborateurs. Avant d’installer une extension, vérifiez aussi ses autorisations : être Chromium ne rend pas automatiquement une extension sûre. Si vous venez d’Arc, lisez également notre guide pour [retrouver ses repères sans reconstruire sa journée](https://outils-et-tutoriels.github.io/2026/12/17/migrer-d-arc-vers-un-navigateur-par-projet-sans-perdre-ses-reperes/).

## 4. Vérifiez le point de départ des outils qui agissent

Un espace devient utile quand ses outils ouvrent réellement le bon dossier. Avant une commande ou un agent, contrôlez :

1. le nom et la couleur correspondent au client ;
2. le chemin affiché est celui attendu ;
3. le dépôt Git et sa branche sont les bons ;
4. la page est un aperçu ou la production — vous savez laquelle.

Cette relecture de dix secondes n’annule pas le besoin de vérifier un diff, mais elle évite des erreurs très ordinaires. Si deux dépôts se ressemblent, ajoutez les garde-fous de notre méthode pour [ne pas mélanger comptes et terminaux](https://outils-et-tutoriels.gitlab.io/guides/2026/12/10/travailler-sur-deux-depots-sans-melanger-les-comptes-ni-les-terminaux/).

## 5. Prévoyez aussi la sortie

À la remise, notez le propriétaire des accès, les connexions à retirer, l’emplacement de la documentation et le sort du dossier local selon l’accord conclu. Contrôlez enfin les onglets épinglés et les sessions actives.

![Enveloppe et marqueurs de vérification pour finaliser un espace client](/assets/img/posts/2026-12-19-creer-un-espace-client-separe-sans-melanger-vos-comptes-personnels/image-03-a6b6e44ffd9a.webp)

Pour un projet qui combine boutique, aperçu local, dépôt et agents, cet [espace de lancement ecommerce en quatre voies](https://the-lean-ecommerce.github.io/2026/12/18/ecommerce-launch-workspace-keep-preview-admin-code-and-agents-together/) montre le même principe : chaque vue doit avoir un rôle visible, pas seulement une place à l’écran.

## Votre prochaine action

Créez le prochain espace client avant de cliquer sur sa prochaine invitation : un nom, un dossier, quatre onglets et une fiche de sortie. Vous pourrez ensuite [télécharger Melon pour Mac](https://melon.surf/download) si le modèle d’espace par projet convient à votre travail. Il est annoncé pour macOS sur Apple silicon ; vérifiez toujours la compatibilité actuelle avant de changer votre environnement.

La séparation ne rend pas un projet magique. Elle rend l’erreur de contexte moins probable — et c’est déjà un excellent début.
