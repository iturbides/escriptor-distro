# Escriptor — Manuel d'utilisation

Version du manuel : 1 · décembre 2026 · Langue : français

Escriptor est un éditeur de texte Markdown minimaliste pour écrire sans distraction. Il fonctionne sous Linux et macOS. Ce manuel décrit tout ce que fait l'application.

Sur Mac, le symbole **⌘** désigne la touche Command.

---

## Sommaire

1. [Qu'est-ce qu'Escriptor](#1-quest-ce-quescriptor)
2. [Premiers pas](#2-premiers-pas)
3. [La fenêtre](#3-la-fenêtre)
4. [Documents et onglets](#4-documents-et-onglets)
5. [Enregistrement et sécurité de vos textes](#5-enregistrement-et-sécurité-de-vos-textes)
6. [Écrire en Markdown](#6-écrire-en-markdown)
7. [La barre latérale](#7-la-barre-latérale)
8. [Collections](#8-collections)
9. [Étiquettes](#9-étiquettes)
10. [iTags : les étiquettes intelligentes](#10-itags--les-étiquettes-intelligentes)
11. [Rechercher dans vos documents](#11-rechercher-dans-vos-documents)
12. [Renommer des fichiers](#12-renommer-des-fichiers)
13. [Correcteur orthographique](#13-correcteur-orthographique)
14. [Mode Révision](#14-mode-révision)
15. [Mode lecture](#15-mode-lecture)
16. [Apparence : thèmes, zoom et plein écran](#16-apparence--thèmes-zoom-et-plein-écran)
17. [Raccourcis clavier](#17-raccourcis-clavier)
18. [Limites et bonnes choses à savoir](#18-limites-et-bonnes-choses-à-savoir)
19. [Résolution de problèmes](#19-résolution-de-problèmes)

---

## 1. Qu'est-ce qu'Escriptor

Escriptor enregistre vos textes sous forme de fichiers Markdown ordinaires (`.md`) sur votre disque. Il n'y a ni base de données ni format propriétaire : vous pouvez les ouvrir avec n'importe quel autre éditeur, les copier, les synchroniser avec votre cloud ou les conserver dans un système de gestion de versions.

Ce qui le distingue :

- **Collections** : elles regroupent des dossiers et des fichiers sans les déplacer ni les copier. Un même fichier peut figurer dans plusieurs collections.
- **Étiquettes dans le texte** : vous écrivez `#roman` et c'est tout. Aucun panneau à part à entretenir.
- **iTags** : des étiquettes dotées de super-pouvoirs. Elles marquent des priorités et tiennent le compte des mots, avec des objectifs et une barre de progression.
- **Mode Révision** : il vous montre une seule phrase à la fois pour que vous releviez le texte calmement.
- **Mode lecture** : le même document mis en forme, pour le lire confortablement.
- **Enregistrement fiable** : enregistrement automatique avec protection contre les conflits et récupération après une fermeture inattendue.

## 2. Premiers pas

### Installer et ouvrir (Linux, AppImage)

1. Téléchargez le fichier `Escriptor-….AppImage`.
2. Donnez-lui le droit d'exécution : clic droit › Propriétés › Permissions › « Autoriser l'exécution », ou dans un terminal `chmod +x Escriptor-*.AppImage`.
3. Double-cliquez pour l'ouvrir.

S'il ne s'ouvre pas, consultez la section [Résolution de problèmes](#19-résolution-de-problèmes).

### Installer et ouvrir (macOS)

1. Téléchargez le fichier correspondant à votre Mac : `…-mac-arm64.dmg` (puce Apple, M1 ou ultérieure) ou `…-mac-x64.dmg` (Intel).
2. Double-cliquez sur le `.dmg` et faites glisser **Escriptor** sur le dossier **Applications**. Éjectez ensuite le disque « Escriptor » et ouvrez l’application depuis Applications.
3. La première fois, macOS la bloque car elle n’est pas certifiée par Apple : ouvrez-la, fermez l’avertissement et, dans **Réglages Système › Confidentialité et sécurité**, cliquez sur **Ouvrir quand même**.

### Le manuel dans l'application

La première fois que vous ouvrez Escriptor, ce manuel s'ouvre dans un onglet, dans la langue de l'interface. C'est une **copie non enregistrée** : vous pouvez y écrire pour essayer, rien n'est enregistré. Il apparaît sous « Sans collection » comme tout document ouvert sans collection ; en fermant l'onglet, il disparaît et ne se rouvre pas tout seul.

Pour le rouvrir, **Aide › Manuel d'utilisation** (**F1**). C'est toujours la version d'origine qui s'ouvre. **Aide › Guide Markdown** propose un bref guide de la syntaxe Markdown, **Aide › Licence d'utilisation** le texte des conditions d'utilisation, et **Aide › Licences tierces** les mentions des logiciels libres et des dictionnaires inclus dans Escriptor (en anglais).

### Licence et essai gratuit

Escriptor se paie une seule fois. Pendant les **14 premiers jours**, il fonctionne exactement comme avec une licence : pas d'avertissements, pas de marques, pas de limites. Passé ce délai, sans licence vous pouvez continuer à **ouvrir, lire et rechercher** dans vos documents, mais pas écrire, coller ni créer de nouveaux documents, et la barre d'état affiche « Lecture seule ». Vos fichiers ne sont jamais touchés.

Pour activer votre licence : **Aide › Saisir la licence…**, collez la clé que nous vous avons envoyée (elle commence par `ESCR1-`) et appuyez sur **Activer**. Aucune connexion à internet n'est nécessaire, ni maintenant ni plus tard. **Aide › À propos d'Escriptor** affiche votre nom, la version et la date jusqu'à laquelle les mises à jour sont incluses.

La licence comprend **12 mois de mises à jour** à partir de l'achat. Toute version publiée pendant cette période, ainsi que celle que vous avez déjà installée, fonctionnera **pour toujours** ; les versions ultérieures nécessitent de renouveler la licence. Si vous installez une version que votre licence ne couvre pas, Escriptor vous le dit et reste en lecture seule jusqu'à ce que vous renouveliez ou utilisiez une version antérieure.

### Votre premier document

1. En ouvrant l'application sans document, vous verrez « Aucun document ouvert ». Appuyez sur **Nouveau** (Ctrl/⌘+N).
2. Écrivez. Le document s'appelle « Sans titre » et affiche la marque « Non enregistré ».
3. Enregistrez-le avec **Ctrl/⌘+S** : la boîte de dialogue s'ouvre pour choisir le dossier et le nom (elle propose « Sans titre.md »).
4. À partir de là, le document s'enregistre tout seul pendant que vous écrivez.

## 3. La fenêtre

De haut en bas :

- **Barre de menus** : Fichier, Édition, Affichage, Aide.
- **Onglets** : un par document ouvert.
- **Barre latérale** (à gauche) : recherche, « Sans collection », « Collections » et « Étiquettes ». À son pied, toujours visible : la **roue dentée** des [réglages](#réglages) et les trois icônes du **thème** (système, clair, sombre).
- **Éditeur** (au centre) : votre texte, dans une colonne de lecture confortable.
- **Barre d'état** (en bas), de gauche à droite :
  - **Icône de la barre latérale** : masque ou affiche la barre latérale (au survol, elle indique laquelle des deux actions elle fait).
  - **Enregistré / Non enregistré** : l'état du document.
  - **Œil** : active le Mode Révision.
  - **Interrupteur avec un livre** : active le [Mode lecture](#15-mode-lecture).
  - **Icône du rideau** : [baisse le rideau](#baisser-le-rideau).
  - **Barre de progression** (seulement si le document porte un objectif `@words`) : voir [iTags](#10-itags--les-étiquettes-intelligentes).
  - **Décompte** : mots, caractères et minutes de lecture ; **Ln/Col** : la position du curseur.
  - **Langue du correcteur** (cliquez pour la changer).

## 4. Documents et onglets

### Créer, ouvrir et fermer

| Action | Comment |
|---|---|
| Nouveau document | Fichier › Nouveau, ou **Ctrl/⌘+N** |
| Ouvrir des fichiers | Fichier › Ouvrir…, ou **Ctrl/⌘+O**. Vous pouvez en choisir plusieurs à la fois |
| Enregistrer | **Ctrl/⌘+S** |
| Enregistrer sous… | **Ctrl/⌘+Maj+S** |
| Fermer l'onglet | **Ctrl/⌘+W**, la « × » de l'onglet ou un clic avec la molette de la souris |
| Onglet suivant / précédent | **Ctrl+Page suiv. (Mac: Ctrl+Fn+↓)** / **Ctrl+Page préc. (Mac: Ctrl+Fn+↑)** |

Vous pouvez ouvrir des fichiers avec les extensions `.md`, `.markdown`, `.mdown` et `.txt`.

En fermant un onglet :

- S'il s'agit d'un fichier déjà enregistré, les modifications en attente **s'enregistrent toutes seules** et l'onglet se ferme.
- S'il s'agit d'un document **nouveau et non enregistré** (ou s'il y a un conflit, une erreur d'enregistrement, ou si le fichier n'est plus à sa place ou est en lecture seule), Escriptor demande si vous voulez **enregistrer**, **ne pas enregistrer** ou annuler.

À la fermeture de l'application, il se passe la même chose pour chaque document. Si vous choisissez « Ne pas enregistrer », le brouillon est aussi supprimé.

Escriptor ouvre **une seule fenêtre** : si vous ouvrez un fichier depuis le gestionnaire de fichiers (ou avec `Escriptor fichier.md` dans un terminal) alors qu'il est déjà ouvert, le fichier est ajouté à la fenêtre existante.

### Les onglets

- Un onglet avec un **point** à la place de la « × » contient des modifications non enregistrées.
- Survolez un onglet pour voir le chemin complet du fichier.
- Quand vous rouvrez Escriptor, **les onglets reviennent**, avec celui qui était actif. Les fichiers qui n'existent plus sont ignorés sans avertissement.
- Quand la barre latérale est fermée, les onglets **s’estompent pendant la saisie** (au bout d’environ huit lettres) et le texte occupe toute la page. **Ils reviennent quand vous déplacez la souris vers le haut** (le cinquième supérieur) ou ouvrez la barre latérale, et apparaissent un instant quand vous changez de document au clavier. S’il y a un avertissement au-dessus du texte, ils restent. Vous pouvez désactiver cela dans les [réglages](#réglages).

## 5. Enregistrement et sécurité de vos textes

### Enregistrement automatique

- Un document déjà enregistré dans un fichier est **enregistré automatiquement 2 secondes après que vous avez cessé d'écrire** (et au plus toutes les 10 secondes si vous écrivez sans arrêt). Il l'est aussi quand vous changez d'onglet et quand vous quittez la fenêtre.
- Un document nouveau, sans fichier, **n'est pas enregistré automatiquement** : tant que vous ne l'enregistrez pas avec Ctrl/⌘+S, il n'est conservé que comme brouillon.
- Les écritures sont **atomiques** : un fichier temporaire est écrit puis substitué à la fin, de sorte qu'une coupure de courant ne laisse pas un fichier à moitié écrit.

### Brouillons et récupération

Pendant que vous écrivez, Escriptor conserve des brouillons de sécurité des documents ouverts. Si l'application se ferme de manière inattendue (plantage, coupure de courant…), à la réouverture elle récupère les documents et vous prévient : « N documents de la session précédente ont été récupérés ».

### Si le fichier change en dehors d'Escriptor

Chaque fois que vous revenez à la fenêtre, Escriptor vérifie si les fichiers ouverts ont changé sur le disque. Si vous n'avez pas de modifications non enregistrées, **ils se rechargent tout seuls** avec la nouvelle version.

Si vous aviez des modifications non enregistrées — ou si le fichier change juste pendant que vous écrivez —, un avertissement apparaît au-dessus du texte :

> Ce fichier a été modifié sur le disque pendant que vous l'éditiez. L'enregistrement automatique est suspendu.

Vous avez deux boutons :

- **Recharger depuis le disque** : abandonne vos modifications non enregistrées et charge la version du disque (il vous demande confirmation).
- **Conserver mes modifications** : garde ce que vous avez écrit et, à l'enregistrement, vous demande si vous voulez écraser ce qui a changé à l'extérieur.

Une modification externe n'est jamais écrasée sans votre confirmation.

### Si le fichier disparaît pendant qu'il est ouvert

Si vous supprimez, déplacez ou renommez un fichier ouvert **en dehors d'Escriptor** (ou si vous débranchez le disque où il se trouve), un avertissement apparaît quand vous revenez à la fenêtre :

> Ce fichier n'est plus à sa place (supprimé, déplacé ou renommé). Le texte est toujours ici.

L'enregistrement automatique s'arrête : Escriptor **ne recrée pas le fichier de lui-même**. Votre texte reste dans l'onglet et dans un brouillon. C'est vous qui décidez :

- **Le recréer** (ou Ctrl/⌘+S) : l'enregistre à nouveau là où il était. Utile s'il a été supprimé par erreur.
- **Enregistrer sous…** : l'enregistre où vous voulez.
- **Si vous l'avez déplacé et n'avez rien écrit depuis** : fermez l'onglet, choisissez « Ne pas enregistrer » et ouvrez le fichier depuis son nouveau dossier.
- **Si vous l'avez déplacé et avez écrit quelque chose depuis** : utilisez « Enregistrer sous… », choisissez le fichier dans son nouveau dossier et acceptez de le remplacer.

Si le fichier revient à sa place, l'avertissement disparaît tout seul. Escriptor ne sait pas où un fichier a été déplacé et n'essaie pas de le deviner ; si vous le renommez **depuis Escriptor**, l'onglet le suit.

### Fichiers en lecture seule

Escriptor **ne modifie jamais un fichier en lecture seule**. Vous pouvez l'ouvrir et le lire comme n'importe quel autre ; si vous y écrivez, un avertissement apparaît et vos modifications sont conservées dans un brouillon. Avec **Enregistrer sous…** (ou Ctrl/⌘+S), vous les enregistrez dans un autre fichier. Si vous lui donnez le droit d'écriture, il est enregistré normalement à votre retour dans Escriptor.

### S'il est impossible d'enregistrer

Si l'enregistrement échoue (disque plein, droits d'accès…), un avertissement apparaît avec le motif et le bouton **Réessayer**. Vos modifications restent à l'écran et dans le brouillon.

### Comment les fichiers sont enregistrés

- Quand vous enregistrez un nouveau document ou utilisez **Enregistrer sous…**, `.md` est ajouté si vous ne saisissez pas l'extension, même si le nom contient un point (`Chapitre 1. La mer` est enregistré comme `Chapitre 1. La mer.md`).
- Si, avec **Enregistrer sous…**, vous choisissez un fichier **ouvert dans un autre onglet**, cet onglet se ferme et seul reste celui que vous avez enregistré. S'il contenait des modifications non enregistrées, rien n'est enregistré et Escriptor vous prévient pour que vous décidiez d'abord quoi en faire.
- Toujours en **UTF-8**. Si vous ouvrez un fichier qui n'est pas en UTF-8, Escriptor refuse de l'ouvrir (pour ne pas l'abîmer) et vous le dit.
- Le **format du fichier est respecté** : s'il avait une marque BOM ou des sauts de ligne Windows (CRLF), ils sont conservés à l'enregistrement.
- Limite de taille : **20 Mo** par fichier.

## 6. Écrire en Markdown

Escriptor met la syntaxe en évidence pendant que vous écrivez, sans la cacher. Les symboles (`#`, `*`, `>`, `-`, les crochets des liens…) apparaissent dans un ton très atténué, pour que le texte ressorte :

| Vous écrivez | Résultat |
|---|---|
| `# Titre`, `## Sous-titre`, … | Titres de taille décroissante |
| `**gras**` | Gras |
| `*italique*` ou `_italique_` | Italique |
| `~~barré~~` | Texte barré |
| `` `code` `` | Code en ligne |
| ```` ``` ```` sur sa propre ligne | Bloc de code (avec des couleurs selon le langage) |
| `> citation` | Citation |
| `- élément` ou `1. élément` | Listes |
| `[texte](adresse)` | Lien |
| `---` | Ligne de séparation |

### Mettre en forme sans connaître la syntaxe

Escriptor **insère** le balisage dans le texte (il ne le cache jamais), de deux manières :

- **Raccourcis** : **Ctrl/⌘+B** gras, **Ctrl/⌘+I** italique, **Ctrl/⌘+K** lien. Sans texte sélectionné, ils placent la paire de marques avec le curseur au milieu. Avec le lien, la destination reste sélectionnée pour que vous l'écriviez.
- **Barre de mise en forme** : elle apparaît au-dessus du texte sélectionné.
  - Au **clavier** : sélectionnez avec **Maj+flèches** ; la barre apparaît après une courte pause.
  - À la **souris** : sélectionnez en maintenant **Ctrl/⌘** enfoncée. Une sélection normale à la souris ne l'affiche pas ; ainsi elle ne gêne pas quand vous copiez ou supprimez. (Maj+clic permet d'étendre la sélection.)
  - Boutons : **H1 H2 H3**, **gras**, *italique*, lien, citation, liste et liste numérotée. Le bouton « … » ajoute les titres 4 à 6, le barré, le code et la liste de tâches.
  - Chaque bouton **bascule** : si la mise en forme est déjà appliquée, il la retire. Avec une sélection de plusieurs lignes, les listes, citations et titres s'appliquent à toutes (les lignes vides sont ignorées).
  - La barre reste pendant que vous enchaînez les mises en forme ; elle disparaît quand vous écrivez, cliquez ailleurs, appuyez sur **Échap** ou faites défiler le texte. Elle n'apparaît pas en Mode Révision. Dans le thème sombre, elle est sombre.

- La touche **Tab** indente ; **Maj+Tab** supprime l'indentation.
- Les lignes longues s'ajustent visuellement à la largeur de la fenêtre ; aucun saut de ligne n'est inséré.
- **Annuler** : Ctrl/⌘+Z · **Rétablir** : Ctrl+Y ou Ctrl+Maj+Z (Mac: ⌘+Maj+Z). Chaque document a son propre historique, conservé quand vous changez d'onglet.

## 7. La barre latérale

Elle comporte quatre zones :

1. **Recherche** (en haut) : voir [Rechercher dans vos documents](#11-rechercher-dans-vos-documents).
2. **Sans collection** : les documents ouverts qui n'appartiennent à aucune collection, y compris les nouveaux non enregistrés (en italique et en couleur) et ceux enregistrés en dehors des collections. Elle est toujours visible.
3. **Collections** : vos collections, avec leurs dossiers et leurs fichiers.
4. **Étiquettes** : les étiquettes de tous vos documents.

Chaque zone se replie et se déplie en appuyant sur son titre.

- **Afficher ou masquer la barre latérale** : **Ctrl/⌘+\\** ou **Ctrl/⌘+Maj+B** (ou l'icône de la barre latérale, en bas à gauche de la barre d'état). Ctrl/⌘+Maj+B fonctionne de la même façon avec n'importe quelle disposition de clavier.
- **Languette** : quand la barre latérale est masquée, une petite languette avec des points reste sur le bord gauche, centrée verticalement. Un clic ouvre la barre et la languette disparaît.
- **Fenêtres étroites** : si la fenêtre devient si petite qu'il resterait moins d'environ 560 px pour le texte (avec la largeur par défaut, environ 820 px de fenêtre), la barre latérale **se masque toute seule** pour laisser de la place à l'écriture et **réapparaît toute seule** quand vous élargissez la fenêtre. Si vous l'avez fermée à la main, elle reste fermée : ouvrez-la avec la languette, l'icône de la barre d'état ou le raccourci.
- Dans une fenêtre étroite, la barre s'ouvre **par-dessus le texte**, avec une ombre, sans le déplacer. Elle se ferme quand vous ouvrez un autre document, cliquez dans le texte ou appuyez sur **Échap** (elle ne se ferme pas pendant que vous utilisez la recherche, un champ de renommage ou un menu). Si vous élargissez la fenêtre alors qu'elle est ouverte, elle reste comme une barre normale.
- **Changer sa largeur** : faites glisser le bord droit (entre 200 et 480 pixels). Avec le bord sélectionné, vous pouvez aussi utiliser les flèches gauche et droite. La largeur est mémorisée.
- Dans la barre latérale, les fichiers déjà ouverts dans un onglet sont affichés en **gras**.

## 8. Collections

Une **collection** est une liste de dossiers et de fichiers de votre disque. Elle **ne déplace ni ne copie rien** : c'est seulement une manière de les regrouper. Un même fichier peut figurer dans plusieurs collections. Les collections sont enregistrées sur votre ordinateur (elles ne se synchronisent pas entre machines).

### Créer une collection

Appuyez sur le **« + »** à côté de « Collections », écrivez le nom et appuyez sur Entrée.

### Ajouter du contenu

Clic droit sur la collection :

- **Ajouter des fichiers…** : choisissez un ou plusieurs fichiers.
- **Ajouter un dossier…** : ajoute un dossier entier. Ses sous-dossiers sont affichés sous forme d'arbre, avec tous les fichiers texte qu'il contient. Si de nouveaux fichiers apparaissent ensuite dans le dossier, ils se voient dans la collection.
- **Ajouter le document actuel** : ajoute le fichier de l'onglet actif (seulement s'il est enregistré).
- **Renommer** : change le nom de la collection (uniquement de la collection, pas d'un dossier).
- **Supprimer la collection** : supprime **seulement la liste** ; vos fichiers et dossiers ne sont pas touchés. Il demande confirmation.

### Travailler avec les fichiers d'une collection

- **Clic** sur un fichier : l'ouvre (ou l'active s'il était déjà ouvert).
- **Clic droit** sur un fichier : **Ouvrir**, **Renommer** et **Retirer de la collection** (pour un fichier qui arrive via un dossier, l'option est **Retirer le dossier « X » de la collection**).
- Si un fichier ou un dossier de la collection n'existe plus sur le disque, il est affiché avec la marque **« introuvable »** ; vous pouvez le retirer de la collection.
- Lorsque les dossiers sont repliés, l'**icône d'un dossier prend un vert doux** s'il contient un document ouvert dans un onglet ; un vert encore plus pâle si ce document se trouve dans un sous-dossier replié. Vous savez ainsi où se trouve chaque document même dossiers fermés.
- Une collection affiche au maximum les **2000 premiers fichiers** ; s'il y en a davantage, elle l'indique.

## 9. Étiquettes

Une **étiquette** est un mot précédé de `#` dans votre texte : `#roman`, `#idées`, `#Café`. Elles s'affichent en violet et apparaissent dans le panneau **Étiquettes** de la barre latérale. Il n'y a pas à les créer ailleurs.

### Ce qui est considéré comme une étiquette

- Elle commence par `#` en début de ligne ou après une espace, suivi d'une **lettre** : `#roman` oui ; `# Titre` (un titre), `#123` et `a#b` non.
- Elle peut contenir des lettres (avec accents et cédille), des chiffres, `_`, `-` et le point médian catalan (`#novel·la`) ; elle ne peut pas se terminer par `-` ni par `·`.
- **La casse est ignorée** : `#Roman` et `#roman` sont la même étiquette.
- Celles qui se trouvent dans des blocs de code, du code en ligne ou le bloc de métadonnées au début du fichier (entre des lignes `---`) **ne comptent pas**.
- Une étiquette peut porter un suffixe avec `@` (voir [iTags](#10-itags--les-étiquettes-intelligentes)) : `#roman@1` est l'étiquette « roman ».

### Le panneau des étiquettes

- Chaque étiquette est suivie du **nombre de documents** qui l'utilisent. Elles s'affichent en gris pour ne pas distraire ; au survol, elles passent au violet. Celles qui ont une priorité sont encadrées de sa couleur.
- Ordre : d'abord celles qui ont une priorité (1, 2, 3) ; puis les plus utilisées ; à égalité, l'ordre alphabétique.
- **Clic** sur une étiquette : liste en dessous les documents qui la portent (ouverts et ceux des collections). Cliquez sur l'un d'eux pour l'ouvrir. Cliquez de nouveau sur l'étiquette pour fermer la liste.
- Par défaut, les étiquettes sont **globales** : vous les voyez toutes, quelle que soit la collection où vous vous trouvez. Une ligne sous le titre du panneau indique ce qui est affiché. Avec l’**interrupteur** de l’en-tête « Étiquettes » (à droite du titre), vous pouvez alterner entre voir toutes les étiquettes et voir seulement celles des collections actives et les priorités ; l’état est mémorisé entre les sessions. Désactivé, seules les étiquettes des **collections actives** (celles qui ont un document ouvert) et celles qui ont une priorité (`@1` à `@3`), toujours visibles, sont affichées. Les nombres comptent toujours tous les documents, et un clic sur une étiquette liste **toujours tous** les documents qui la portent, de n’importe quelle collection.
- Les étiquettes d'un document ouvert se mettent à jour une demi-seconde après que vous avez cessé d'écrire, sans besoin d'enregistrer.

## 10. iTags : les étiquettes intelligentes

Une **iTag** est une étiquette avec un suffixe : `#étiquette@fonction`. Le `@` est collé à l'étiquette, sans espaces. Le fichier reste du texte brut : dans un autre éditeur, il apparaît comme du texte normal. Règle générale : **un suffixe par occurrence** de l'étiquette. Le suffixe ne distingue pas majuscules et minuscules.

### 10.1 Priorités : `@1`, `@2`, `@3`

Elles marquent l'importance d'un document au sein d'une étiquette : **1** haute, **2** moyenne, **3** basse.

```
Chapitre urgent #roman@1
Chapitre pour plus tard #roman@3
```

- La priorité est **celle du document** (de cette occurrence). Un chapitre peut être `#roman@1` et un autre `#roman`.
- Dans le panneau des étiquettes apparaît un **badge rond avec le numéro**, de couleur corail (1), ambre (2) ou bleu-gris (3). Le numéro fait que cela ne dépend pas de la seule couleur.
- Les étiquettes avec priorité sont placées **en premier**. La priorité d'une étiquette est la meilleure de ses occurrences.
- Quand vous ouvrez une étiquette, ses documents sont triés par priorité (1, 2, 3) et ceux qui n'en déclarent pas vont à la fin.
- Si une étiquette apparaît plusieurs fois dans un document avec des priorités différentes, la plus haute l'emporte.

### 10.2 Objectifs de mots : `@words`

Elle sert à fixer le nombre de mots que doit avoir un document et à voir l'avancement dans une **barre de progression** de la barre d'état.

| Vous écrivez | Signification | Considéré comme atteint |
|---|---|---|
| `#article@words/600` | **Objectif** : atteindre 600 mots | De 600 à 630 (marge de 5 % au-dessus) |
| `#article@words/2000+` | **Minimum** : au moins 2000, sans plafond | À partir de 2000 |
| `#resume@words/300-` | **Plafond** : 300 au maximum | Du début jusqu'à 300 |
| `#note@words/550-650` | **Fourchette** : entre 550 et 650 | De 550 à 650 |

Le nombre est libre (100, 600, 5000…). Il s'écrit sans séparateur de milliers.

**La barre de progression**

- Elle apparaît dans la barre d'état, **juste là où se termine la barre latérale**, avec le nom de l'étiquette à son extrémité gauche et le **pourcentage accompli** à l'intérieur.
- **Grise** tant que vous n'atteignez pas l'objectif (même à 99 %) ; **verte** une fois atteint.
- Si vous dépassez, la barre verte reste à 100 % et l'**excédent** grandit à sa droite, en gris, avec le texte « **N mots en trop** ».
- Avec un **plafond** (`/300-`), la barre est verte dès le début (rester sous la limite est correct) et seul l'excédent est gris.
- Survolez-la pour voir le détail (étiquette, mots, objectif). Un **clic** sur la barre ouvre cette étiquette dans le panneau latéral.
- Si la fenêtre est étroite, la barre rétrécit et le temps de lecture et les caractères sont masqués en premier.
- Le document actif est compté instantanément, sans enregistrer.

**Règles**

- Dans chaque document, **seule la première** iTag `@words` compte, en lisant de haut en bas. Les autres sont ignorées et apparaissent **en gris atténué** dans l'éditeur ; en les survolant, un avertissement l'explique.
- Un objectif qui n'est pas compris (`@words/0`, `@words/abc`, `@words/650-550`…) ne donne pas de barre et ne produit aucune erreur.
- Les mots sont comptés de la même manière que dans la barre d'état.

### 10.3 Additionner plusieurs fichiers : le total de l'étiquette

Si vous écrivez un roman par chapitres, vous pouvez fixer **un seul objectif pour tous**. La règle est **l'adhésion** : seuls s'additionnent les fichiers qui portent `@words` avec l'étiquette.

Exemple (les trois fichiers sont dans la même collection) :

- Chapitre 1 : `#roman@words/80000` — déclare l'objectif et s'additionne.
- Chapitre 2 : `#roman@words` — se joint à la somme et utilise l'objectif du chapitre 1.
- Chapitre 3 : `#roman` — ne s'additionne **pas**, car il n'a pas de `@words`.

Résultat : dans les chapitres 1 et 2, la barre affiche le pourcentage de **la somme des deux** par rapport à 80 000 mots. Le chapitre 3 ne compte pas, même si vous écrivez beaucoup.

Règles du total :

- On additionne les fichiers de **la même collection**. Un document qui n'appartient à aucune collection ne compte que pour lui-même.
- Si un fichier est dans plusieurs collections, on utilise la première qui le contient.
- Si deux fichiers déclarent des chiffres différents pour la même étiquette, c'est celui du document que vous avez ouvert qui l'emporte ; si celui-ci n'a pas de chiffre, celui du premier par ordre de nom.
- Un fichier ne participe qu'à l'étiquette de son premier `@words`.

**Le détail dans le panneau des étiquettes.** Quand vous appuyez sur une étiquette, les documents qui s'additionnent affichent à droite **leurs mots**, et le **Total** apparaît en dessous (ou **Total dans « collection »**, si l'étiquette s'additionne dans plusieurs collections, avec une ligne par collection). Les documents de l'étiquette qui ne portent pas `@words` apparaissent dans la liste sans chiffre et n'entrent pas dans le total.

## 11. Rechercher dans vos documents

Appuyez sur **Ctrl/⌘+Maj+F** (ou Édition › Rechercher dans les documents) pour amener le curseur dans le champ de recherche de la barre latérale. Si la barre était masquée, elle s'affiche.

- Tant qu'il y a du texte dans le champ, les **résultats remplacent** les zones de la barre latérale ; quand vous l'effacez ou appuyez sur **Échap**, elles reviennent.
- Deux groupes : **Par nom** et **Dans le contenu**, chacun avec son nombre de résultats. Chaque résultat affiche le nom du fichier, la collection à laquelle il appartient et, si le contenu correspond, un extrait avec la correspondance en évidence.
- Sous le champ, on indique combien de fichiers correspondent.
- **Entrée** ouvre le résultat sélectionné ; **↑ ↓** déplacent la sélection ; on peut aussi cliquer. En ouvrant un résultat de contenu, l'éditeur **saute à la première correspondance et la met en évidence** jusqu'à ce que vous déplaciez le curseur ou éditiez.
- Elle **ne distingue ni accents ni majuscules** (`ecole` trouve « École »), mais **la ñ et la ç sont des lettres distinctes** (`facon` ne trouve pas « façon »).
- Il faut **au moins 2 lettres**.
- Une recherche de plusieurs mots est prise comme une **phrase littérale** (les mots doivent apparaître à la suite).
- Elle cherche dans les fichiers des collections et dans les **documents ouverts avec leur texte actuel**, même s'ils ne sont pas enregistrés (ceux-ci apparaissent sous « Sans collection »).
- **300 résultats** au maximum sont affichés.

### Rechercher et remplacer dans le document

Avec **Ctrl/⌘+F** (Édition › Rechercher dans le document…) un panneau flottant apparaît en haut à droite du texte ; avec **Ctrl+H (Mac: Option+⌘+F)** (Édition › Remplacer dans le document…) il apparaît avec le champ de remplacement. Si du texte était sélectionné, il est déjà saisi dans le champ.

- Toutes les occurrences sont surlignées et le compteur affiche « 2 sur 3 ». **Entrée** va à la suivante et **Maj+Entrée** à la précédente ; **Échap** ferme le panneau et laisse le curseur dans le texte.
- Trois interrupteurs : **Aa** respecte la casse (désactivé par défaut), **ab** mot entier et **.\*** expression régulière. Les accents comptent toujours : « solo » ne trouve pas « sólo ».
- **Remplacer** change l'occurrence sélectionnée et passe à la suivante ; **Tout** les change toutes d'un coup, et un seul **Ctrl/⌘+Z** l'annule. Ensuite, le panneau indique combien ont été remplacées (« 3 occurrences remplacées »). Avec une expression régulière vous pouvez utiliser `$1`, `$2`… dans le texte de remplacement.
- Il n'agit que sur le document ouvert. Pour chercher dans tous vos documents, utilisez la recherche de la barre latérale (**Ctrl/⌘+Maj+F**) ; il n'y a pas de remplacement en masse entre fichiers.

## 12. Renommer des fichiers

Vous pouvez renommer un fichier enregistré de plusieurs manières :

- **Double-clic** sur son onglet.
- **F2** ou Fichier › Renommer… (sur le document actif).
- Clic droit › **Renommer** sur un fichier d'une collection ou de « Sans collection ».

Lors du renommage :

- Seul le **nom** est modifié ; l'**extension** est conservée.
- Il **n'écrase jamais** un autre fichier : s'il en existe déjà un portant ce nom, il vous prévient.
- Un nom ne peut pas être vide, ni contenir `/ \ : * ? " < > |`, ni se terminer par un point ; les noms réservés de Windows (`CON`, `NUL`…) et ceux de plus de 255 octets ne sont pas valides non plus.
- Si vous avez des modifications en attente, elles sont enregistrées avant le renommage. S'il y a un conflit avec le fichier sur le disque (voir la section 5), il vous demande de le résoudre d'abord.
- Les **collections, la session et les brouillons** se mettent à jour d'eux-mêmes pour continuer à pointer vers le fichier.
- Un document **non enregistré** ne peut pas être renommé : il reçoit son nom à l'enregistrement.
- **Échap** annule.

## 13. Correcteur orthographique

- Il souligne les mots mal orthographiés pendant que vous écrivez.
- Langues disponibles : **espagnol**, **anglais**, **catalan** et **français**. Par défaut, le correcteur utilise la langue de l'interface. Elle se choisit dans la barre d'état (clic sur le nom de la langue), par document, et Escriptor s'en souvient pour chaque fichier. « Sans correcteur » le désactive.
- **Autres langues (allemand, italien, portugais…) : installer un dictionnaire.** Dans le sélecteur de langue du correcteur, choisissez **Installer un dictionnaire…** et sélectionnez un fichier `.dic` (le `.aff` du même nom doit se trouver dans le même dossier ; vous pouvez aussi choisir les deux à la fois). Escriptor le valide, le copie dans son dossier de données et le rend disponible dans le sélecteur sous le nom de la langue. Pour le retirer, choisissez **Retirer « … »** dans le même menu (le fichier d'origine n'est pas touché).
  - Les dictionnaires **Hunspell** de LibreOffice et de projets similaires conviennent (par exemple ceux du dépôt `wooorm/dictionaries` ou ceux des extensions de LibreOffice, en décompressant le `.oxt`). Le `.aff` doit déclarer `SET UTF-8`.
  - Chaque dictionnaire a sa propre **licence**, dont la responsabilité revient à celui qui l'installe ; Escriptor n'en inclut aucun en dehors de ceux de l'espagnol, de l'anglais, du catalan et du français.
  - Pour l'instant, il faut décompresser à la main les `.zip` et `.oxt` et choisir le `.dic` et le `.aff`.
- **Clic droit** sur un mot souligné : suggestions de correction, **Ajouter au dictionnaire** (pour qu'il ne soit plus signalé) et **Ignorer**.

## 14. Mode Révision

Conçu pour **corriger** un texte, pas pour l'écrire. Il atténue tout sauf **la phrase** où se trouve le curseur, et le curseur devient **rouge** pour vous rappeler que vous êtes en train de réviser. Le texte ne change pas.

**L'activer** : l'icône de l'**œil** dans la barre d'état, **Ctrl/⌘+Maj+E** ou Affichage › Mode Révision. Il n'est pas mémorisé quand vous rouvrez l'application.

- Tout le texte est atténué sauf la phrase que touche le curseur ; si le curseur n'est dans aucune, tout est atténué. Le texte **sélectionné** n'est pas atténué.
- Le correcteur orthographique reste actif.

**Ce qu'est une phrase** (pour le Mode Révision)

- Un **vrai saut de ligne** (Entrée) termine toujours une phrase ; le retour à la ligne visuel ne compte pas.
- Un **point** termine la phrase, sauf si ce qui suit est un caractère qui n'est pas une espace (comme dans `3.5`).
- Une **virgule ne termine jamais** la phrase : ainsi, une virgule mise par erreur à la place d'un point saute aux yeux.
- Après `…`, `...`, `?`, `!` et un point à l'intérieur de guillemets, on regarde ce qui suit (en sautant les espaces et les signes d'ouverture comme `¿ ¡ « " “ ( —`) : si c'est une **minuscule**, la phrase continue ; si c'est une **majuscule**, un chiffre ou la fin du texte, elle se termine.
- Les **abréviations** les plus courantes en espagnol, catalan et anglais (`Sr.`, `Sra.`, `Dr.`, `Dra.`, `Prof.`, `Mr.`, `Mrs.`, `Ms.`, `Ph.D.`, `e.g.`, `i.e.`, `p. ej.`, `pág.`, `núm.`, `Fig.`…) ne terminent pas la phrase quand ce qui suit commence par une majuscule (`Mr. Smith`). Avec une minuscule ensuite, le point la termine bien.
- `etc.`, `a. m.`, `Inc.`, `Ltd.`, `no.` et `est.` ne sont pas traités comme des abréviations, car ils clôturent souvent une phrase ou sont des mots normaux. Les initiales isolées (`J. R. R. Tolkien`) ne sont pas encore reconnues non plus.

## 15. Mode lecture

Pour **lire** un document (le manuel, un chapitre terminé, vos notes) avec le Markdown déjà mis en forme : titres, gras, listes, tableaux, citations et liens tels qu'ils apparaîtront, sans les signes `#`, `**`, etc.

**L'activer et le désactiver** : l'**interrupteur avec le livre** de la barre d'état (juste après l'œil), **Ctrl/⌘+Maj+L** ou Affichage › Mode lecture. C'est la même fenêtre : le texte se transforme avec un doux fondu et, en appuyant de nouveau, vous revenez à l'éditeur. **Échap** en sort aussi.

- Il fonctionne en plein écran avec le raccourci (si la barre d'état n'est pas visible, il n'y a pas d'interrupteur, mais **Ctrl/⌘+Maj+L** reste valable).
- **Chaque document garde son état** tant qu'il est ouvert. En fermant l'application ou le document, il n'est pas mémorisé : ils démarrent toujours en mode édition.
- En entrant, la lecture vous amène là où était votre curseur ; en sortant, l'éditeur revient là où vous en étiez de votre lecture (sans déplacer le curseur).
- L'**œil** (Mode Révision) est atténué et sans effet pendant que vous lisez ; en revenant à l'édition, tout est comme avant.
- Une recherche de contenu qui saute à une correspondance vous fait sortir de la lecture de ce document, pour vous amener au texte.

**Ce que l'on voit**
- Titres, emphase, barré, listes, cases de tâches (`- [ ]`, `- [x]`, en lecture seule), citations, tableaux, lignes horizontales et code (en gris, sans couleurs de syntaxe).
- Les **étiquettes** (`#roman`, `#roman@words/600`) s'affichent en violet, comme dans l'éditeur. Le bloc de métadonnées du début (`---` … `---`) n'est pas affiché.
- **En-tête de données ou séparateur de scène ?** Si le fichier commence par `---`, ce qui précède le `---` suivant n'est traité comme métadonnées que si **toutes** ses lignes y ressemblent (`titre: La maison`, listes, commentaires ou lignes en retrait), comme dans les en-têtes d'Obsidian, Hugo, Jekyll ou Astro. S'il y a une seule ligne de texte ordinaire, c'est un séparateur et tout est affiché. Si une scène était prise pour des données (par exemple, une pièce de théâtre où chaque ligne est `Jean: Bonjour`), laissez une ligne vide après le premier `---`. L'éditeur affiche toujours tout, et votre fichier ne change jamais.
- Les **liens** `http`, `https` et `mailto` s'ouvrent dans votre navigateur ou votre programme de messagerie ; les liens vers un titre (`#section`, comme dans le sommaire de ce manuel) vous y font défiler. Tout autre lien est ignoré.
- Les **images ne sont pas chargées** : à leur place apparaît le texte alternatif.
- Les **sauts de ligne** sortent tels que vous les avez écrits : une Entrée est un saut de ligne et les lignes vides en plus sont conservées (la distance que vous laissez est celle que vous voyez). Avec le réglage « Respecter les sauts de ligne » désactivé, le Markdown standard s'applique : une seule Entrée joint les lignes et une seule ligne vide sépare les paragraphes.
- Le HTML écrit dans le texte n'est pas interprété : il est affiché comme du texte.
- La lecture utilise la même typographie et la même largeur de colonne que l'éditeur.

### Surligner du texte

Comme souligner sur papier : sélectionnez une phrase, faites un clic droit et choisissez **Surligner ›** ; cinq pastilles de couleur apparaissent (jaune, vert, bleu, rose et violet). Cela sert à garder sous les yeux ce que vous laissez en suspens pendant que vous travaillez.

- Pour **retirer** un surlignage ou changer sa couleur, faites un clic droit sur le texte surligné : **Retirer le surlignage** apparaît, et **Surligner ›** permet de choisir une autre couleur. Vous pouvez aussi sélectionner un passage et le surligner ou lui retirer son surlignage.
- Les surlignages sont **purement visuels** : ils ne sont pas écrits dans votre fichier, ne le comptent pas comme modifié et n'apparaissent ni à l'impression, ni à l'exportation, ni en mode lecture. N'importe quel programme ouvre votre `.md` exactement comme avant.
- Ils sont enregistrés dans Escriptor, **sur cet ordinateur**, liés au document. Ils sont toujours là après fermeture et réouverture (aussi dans un nouveau document non enregistré, et si vous l'enregistrez ou le renommez depuis Escriptor). Avec **Enregistrer sous…**, la copie reçoit les mêmes surlignages et l'original garde les siens. Ils **ne voyagent pas avec le fichier** : si vous copiez le `.md` sur un autre ordinateur, ils n'y seront pas.
- Ils suivent le texte pendant que vous écrivez. Si vous écrivez à l'intérieur d'un surlignage, il s'agrandit ; si vous écrivez juste à son début ou à sa fin, non. Si vous supprimez tout le texte surligné, le surlignage disparaît avec lui. Avec Ctrl/⌘+Z vous pouvez annuler un surlignage ou le retrouver.
- Si vous modifiez le fichier avec **un autre programme**, à l'ouverture un surlignage n'est affiché que si sa phrase est toujours exactement la même ; si elle a changé, ce surlignage est écarté.
- Retirer un surlignage le supprime complètement : aucun historique n'est conservé. Si vous en avez de nouveau besoin, remettez-le.

### Exporter et imprimer

Avec **Fichier › Exporter › En PDF…**, **En HTML…** ou **En Word (.docx)…** (et **Fichier › Imprimer…**, Ctrl/⌘+P), vous pouvez sortir votre texte d'Escriptor pour l'envoyer, l'imprimer ou le publier. Cela fonctionne de la même façon depuis l'éditeur ou le mode lecture, avec des documents enregistrés ou nouveaux, et ne modifie jamais votre fichier.

- Le résultat est construit à partir du texte, pas de ce que vous voyez à l'écran : il est toujours **clair, sur fond blanc**, avec une typographie de lecture, des marges confortables et le format A4 pour le PDF. Le HTML est un fichier unique qui s'ouvre dans n'importe quel navigateur.
- Le nom proposé est celui du document (`Rapport.pdf`) et le dossier est celui du document (ou Documents s'il n'est pas encore enregistré). Inutile de saisir l'extension : elle est ajoutée automatiquement. Si un fichier porte déjà ce nom, une confirmation vous est demandée avant de le remplacer.
- Le bloc de métadonnées du début (`---` … `---`) n'est pas inclus.
- Le **Word (.docx)** utilise de vrais styles Word (Titre 1…6, Normal, Citation, Code), de vraies listes à puces et numérotées, des tableaux et les images incluses : vous pouvez continuer à le modifier et changer son aspect depuis Word ou LibreOffice. Il est en A4, en Calibri. Les images que Word n'accepte pas (SVG, WebP) apparaissent sous la forme de leur texte alternatif.
- Les **images** qui se trouvent sur votre ordinateur (`![Phare](img/phare.png)`, chemin relatif au dossier du document) sont intégrées au fichier. Les images d'internet ne sont pas téléchargées : leur texte alternatif apparaît à la place.
- **Étiquettes** : les lignes composées uniquement d'étiquettes (`#roman #idées`) ne sortent pas, et la partie `@…` des iTags est retirée (`#roman@words/600` sort comme `#roman`). Une étiquette écrite dans une phrase reste du texte normal, et le code (en ligne ou en blocs) n'est jamais modifié.
- Les **sauts de ligne** sont traités comme en mode lecture (voir le réglage « Respecter les sauts de ligne »). Dans Word, chaque Entrée est un paragraphe et chaque ligne vide en plus, un paragraphe vide.

## 16. Apparence : thèmes, zoom et plein écran

- **Thème** : clair, sombre ou celui du **système** (par défaut). Il se choisit avec les trois icônes au bas de la barre latérale, à côté de la roue dentée (ou Affichage › Changer de thème, qui fonctionne aussi barre masquée). Il est mémorisé.
- **Zoom** : Affichage › Zoom avant / Zoom arrière / Taille réelle (Ctrl/⌘++, Ctrl/⌘+−, Ctrl/⌘+0). Le zoom avant fonctionne avec la touche « + » telle que votre clavier la produit : sur un clavier espagnol, Ctrl/⌘++ suffit (sans Maj) ; sur un clavier américain, Ctrl/⌘+= ou Ctrl/⌘+Maj+=. Le « + » du pavé numérique fonctionne aussi.
- **Plein écran** : **F11** ou Affichage › Plein écran (Mac: **Ctrl+⌘+F** ou Affichage › Plein écran).
- **Langue de l'interface** : espagnol, anglais, catalan ou français. Par défaut, elle suit celle du système d'exploitation ; elle se change dans **Affichage › Langue de l'interface** et s'applique la prochaine fois que vous ouvrez Escriptor (elle ne recharge pas immédiatement afin de ne pas risquer ce que vous êtes en train d'écrire).

### Réglages

Ouvrez les réglages avec la **roue dentée** en bas de la barre latérale (visible seulement quand la barre est ouverte), avec **Affichage › Réglages…** ou avec **Ctrl/⌘+,**. Fermez-les avec **Échap** ou la ✕. Les changements s’appliquent immédiatement ; il n’y a pas de bouton d’enregistrement.

- **Enregistrement automatique** : activé par défaut. Désactivé, les documents ne sont enregistrés que sur votre ordre (Ctrl/⌘+S) ; en fermant un onglet modifié, Escriptor vous demande quoi faire. Les brouillons continuent de protéger votre texte après une fermeture inattendue. En le réactivant, les modifications en attente sont enregistrées.
- **Restaurer les onglets à l’ouverture** : activé par défaut. Désactivé, Escriptor démarre sans onglets (la récupération après une fermeture inattendue fonctionne toujours).
- **Masquage automatique des barres latérales** : désactivé par défaut. Activé, la barre latérale et ce panneau de réglages se masquent seuls pour ne jamais prendre de place quand vous écrivez. La barre latérale flotte **au-dessus** du texte quand vous l'ouvrez (sans le déplacer). Tout ce qui est ouvert se masque : quand vous **tapez** ou **cliquez** dans le texte (même si vous l'avez ouvert exprès), ou après 3, 5 ou 10 secondes (à votre choix) pointeur hors des barres. Tant que le pointeur est sur une barre, elle reste ouverte ; elle ne se masque pas non plus pendant que vous utilisez la recherche, un champ de nom ou un menu. La barre latérale s'ouvre en approchant le pointeur du **bord gauche**, avec la languette, l'icône ou Ctrl/⌘+Maj+B (le panneau, avec la roue dentée ou Ctrl/⌘+,). Si vous fermez la barre à la main, le bord ne la rouvre pas avant que vous l'ouvriez de nouveau.
- **Masquer les onglets pendant la saisie** : activé par défaut. Quand la barre latérale est fermée, les onglets s’estompent pendant que vous écrivez ([plus de détails](#les-onglets)). Désactivé, ils sont toujours visibles.
- **Interligne** : quatre options, la normale et trois avec +0,25, +0,5 et +0,75 d’espacement.
- **Police** : « Roboto Mono » (par défaut) ou « Source Sans 3 ». Les deux sont incluses dans l’application, donc tout le monde voit exactement la même chose sur n’importe quel ordinateur. Elle ne change que la police de l’éditeur et du mode lecture ; les exports ne changent pas.
- **Épaisseur de la police** : « Normale » (par défaut) ou « Fine ». Avec « Fine », le texte paraît plus léger ; les titres et le gras restent marqués. Elle ne change que l’éditeur et le mode lecture ; les exports ne changent pas.
- **Taille du texte** : A− et A+ ne changent que la police de l’éditeur et de la lecture ; l’icône centrale revient à la taille d’origine.
- **Défilement machine à écrire** : activé par défaut. Quand vous tapez (ou descendez avec la flèche bas), dès que la ligne atteint environ 60 % de la hauteur de l’éditeur en partant du haut, le texte commence à monter pour que la ligne reste là au lieu de descendre jusqu’au bord. Si vous remontez le curseur, il atteint le haut normalement ; la molette de la souris, le clic, la recherche et le mode lecture ne sont pas concernés. Désactivez-le si vous préférez que le texte ne bouge que lorsque le curseur atteint le bord.
- **Respecter les sauts de ligne** : activé par défaut. En mode lecture et à l'export (PDF, HTML, Word et impression), chaque Entrée est un saut de ligne et les lignes vides en plus sont conservées (jusqu'à 10 de suite) : une ligne vide est la séparation normale entre paragraphes et chaque ligne vide de plus ajoute une ligne vide. Cela ne change pas votre fichier. Désactivé, le Markdown standard s'applique : une seule Entrée joint les lignes et les lignes vides consécutives comptent pour une. Le code, les listes, les citations et les titres ne changent pas.
- **Largeur du texte** (colonne de l’éditeur) : **Réduite** (620 px), **Normale** (780 px, par défaut), **Étendue** (960 px) ou **Complète** (90 % de l’espace à côté de la barre latérale, centrée). La barre latérale se masque seule dans les fenêtres étroites selon la largeur choisie.
- **Rétablir les valeurs par défaut** : remet tous les réglages aux valeurs d’origine.

**Zoom et taille du texte ne sont pas la même chose** : le zoom (Ctrl/⌘++, Ctrl/⌘+−) agrandit toute l’application, comme se rapprocher de l’écran ; la taille du texte ne change que la police de l’éditeur.

### Baisser le rideau

Pour quand vous vous levez un instant (chercher un café, aller au comptoir d'un café) et que vous ne voulez pas que l'on jette un œil à votre texte. **Baisser le rideau** couvre toute la fenêtre, barre latérale, onglets et barre d'état compris, et ne laisse que le logo d'Escriptor.

- **Le baisser** : Affichage › Baisser le rideau, **Ctrl/⌘+Maj+T** ou l'icône du rideau dans la barre d'état. La première fois, il vous demande de choisir **quatre chiffres**, que vous saisissez deux fois pour éviter les erreurs.
- **Le lever** : cliquez sur le logo et saisissez les quatre chiffres. Si vous vous trompez, les cercles tremblent et se vident ; après trois échecs de suite, il y a une pause de quelques secondes. **Échap** revient à l'écran précédent.
- **Changer les chiffres** : Réglages › Rideau › Modifier… (inutile de se souvenir des anciens, cela fonctionne aussi si vous les avez oubliés).
- **Votre texte est en sécurité** : baisser le rideau ne ferme rien et n'arrête pas l'enregistrement. Les documents enregistrés continuent de s'enregistrer automatiquement et les brouillons d'être protégés. Quand vous le levez, tout est comme vous l'aviez laissé, avec le curseur à sa place. Tant qu'il est baissé, le titre de la fenêtre n'affiche pas non plus le nom du document.
- **Si vous oubliez les chiffres** : fermez Escriptor et rouvrez-le. Le rideau ne survit pas à un redémarrage : il démarre sans lui et votre texte est intact. Ensuite, dans Réglages › Rideau › Modifier…, vous pouvez en choisir de nouveaux sans avoir besoin des anciens.
- **Ce que c'est et ce que ce n'est pas** : un rideau est un voile contre les regards indiscrets (la table d'à côté, la personne qui passe derrière vous, les enfants à la maison). Les chiffres servent à ce qu'un contact accidentel ne le lève pas. **Ce n'est pas un verrou et il ne chiffre pas vos fichiers** : quiconque a accès à votre ordinateur peut ouvrir vos textes avec un autre programme ou fermer et rouvrir Escriptor. Pour vous en protéger, utilisez un compte protégé par mot de passe et le verrouillage d'écran de votre système, ou chiffrez votre disque.

## 17. Raccourcis clavier

| Raccourci | Action |
|---|---|
| Ctrl/⌘+N | Nouveau document |
| Ctrl/⌘+O | Ouvrir des fichiers |
| Ctrl/⌘+S | Enregistrer |
| Ctrl/⌘+Maj+S | Enregistrer sous… |
| F2 | Renommer le fichier |
| Ctrl/⌘+W | Fermer l'onglet |
| Ctrl+Page suiv. / Ctrl+Page préc. (Mac: Ctrl+Fn+↓ / Ctrl+Fn+↑) | Onglet suivant / précédent |
| Ctrl/⌘+Maj+F | Rechercher dans les documents |
| Ctrl/⌘+F | Rechercher dans le document |
| Ctrl+H (Mac: Option+⌘+F) | Rechercher et remplacer dans le document |
| Ctrl/⌘+\\ ou Ctrl/⌘+Maj+B | Afficher ou masquer la barre latérale |
| Ctrl/⌘+, | Ouvrir les réglages |
| Ctrl/⌘+B / Ctrl/⌘+I / Ctrl/⌘+K | Gras / italique / lien |
| Ctrl/⌘+Maj+E | Mode Révision |
| Ctrl/⌘+Maj+L | Mode lecture |
| Ctrl/⌘+Maj+T | Baisser le rideau |
| Ctrl/⌘+P | Imprimer |
| F1 | Ouvrir le manuel d'utilisation |
| F11 (Mac: Ctrl+⌘+F) | Plein écran |
| Ctrl/⌘++ / Ctrl/⌘+− / Ctrl/⌘+0 | Zoom avant / zoom arrière / taille réelle |
| Ctrl/⌘+Z | Annuler |
| Ctrl+Y ou Ctrl+Maj+Z (Mac: ⌘+Maj+Z) | Rétablir |
| Tab / Maj+Tab | Indenter / supprimer l'indentation |
| Échap | Annuler une zone de texte, effacer la recherche, fermer un menu |

## 18. Limites et bonnes choses à savoir

| Sujet | Limite |
|---|---|
| Taille d'un fichier | 20 Mo |
| Encodage | UTF-8 uniquement |
| Fichiers affichés par collection | 2000 |
| Résultats de la recherche | 300 |
| Minimum pour rechercher | 2 lettres |
| Largeur de la barre latérale | 200–480 px |
| Étiquettes | Jusqu'à 64 caractères |
| Extensions ouvertes | `.md`, `.markdown`, `.mdown`, `.txt` |

Où Escriptor conserve vos données d'utilisateur (collections, session, brouillons, préférences) :

- **Linux** : `~/.config/Escriptor/`
- **macOS** : `~/Library/Application Support/Escriptor/`

Vos textes n'y sont **jamais** enregistrés : ils se trouvent là où vous les enregistrez.

## 19. Résolution de problèmes

**L'AppImage ne s'ouvre pas.** Vérifiez qu'elle a le droit d'exécution. Si le système demande « FUSE » : installez `fuse-libs` (Fedora) ou `libfuse2` (Debian/Ubuntu) ; ou lancez-la avec `./Escriptor-….AppImage --appimage-extract-and-run`.

**macOS indique que l’application est endommagée.** Si vous l’avez téléchargée sur le site officiel, exécutez `xattr -cr /Applications/Escriptor.app` dans le Terminal puis rouvrez-la.

**« Il n'est pas encodé en UTF-8, il n'est donc pas ouvert pour ne pas l'abîmer. »** Le fichier utilise un autre encodage (par exemple Latin-1). Convertissez-le en UTF-8 avec un autre programme et rouvrez-le.

**« Ce fichier a été modifié sur le disque pendant que vous l'éditiez. »** Une autre application l'a modifié. Choisissez entre **Recharger depuis le disque** ou **Conserver mes modifications** (section 5).

**Un fichier de la collection est introuvable (« introuvable »).** Il a été déplacé ou supprimé. Retirez-le de la collection ou remettez-le à sa place.

**Je ne vois pas la barre de progression.** Vérifiez que : le document contient `#étiquette@words/N` avec un chiffre valide (ou `@words` sans chiffre, et un autre fichier de la collection déclare le chiffre) ; c'est la **première** `@words` du document ; et l'étiquette ne se trouve pas dans un bloc de code.

**Un fichier ne s'additionne pas au total d'une étiquette.** Il doit porter `#étiquette@words`, appartenir à la même collection et être enregistré (les documents non enregistrés ne comptent que pour eux-mêmes).

**La recherche ne trouve pas quelque chose que je sais être là.** Rappelez-vous : minimum 2 lettres, `ñ` et `ç` sont des lettres distinctes, et plusieurs mots sont recherchés comme une phrase à la suite. Elle cherche dans les collections et dans les documents ouverts, pas dans les dossiers qui ne sont dans aucune collection.

## Version bêta

La version bêta est gratuite et complète, sans clé. Chaque version fonctionne **six mois** à partir de sa publication ; les deux dernières semaines, la barre d’état l’indique. Une fois expirée, vous pouvez ouvrir et lire vos documents, mais pas écrire : téléchargez la version la plus récente. Pour signaler un problème ou une idée, utilisez **Aide › Envoyer des commentaires…**, qui prépare un message dans votre logiciel de courrier.
