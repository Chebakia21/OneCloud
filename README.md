# OneCloud

# ⬇️ [**TÉLÉCHARGER ONECLOUD**](https://raw.githubusercontent.com/Chebakia21/OneCloud/main/installer/OneCloud-Setup.exe)

*Pour Windows 10 et 11 · gratuit · environ 97 Mo*

**OneCloud est le seul programme à installer.** Il installe OneClip, OneFile, OneMirror et OneCleaner en un clic, les ouvre, et les tient à jour tout seul.

## En 3 clics

1. **Clique sur le gros bouton « TÉLÉCHARGER ONECLOUD »** ci-dessus : le fichier `OneCloud-Setup.exe` arrive dans tes Téléchargements.
2. **Ouvre-le.** Si Windows affiche « Windows a protégé votre ordinateur », clique sur *Informations complémentaires*, puis sur *Exécuter quand même* (c'est normal : OneCloud n'est pas signé par un éditeur connu).
3. **Clique sur « Installer »** à côté du logiciel que tu veux.

C'est tout : ensuite chaque nouvelle version arrive toute seule.

## Ce que contient OneCloud

| Logiciel | À quoi il sert | Version | Mise à jour |
|---|---|---|---|
| **OneClip** | Montage vidéo et clips : timeline multipiste, moments forts, cadrage, sous-titres, export. | 0.16.1 | 22/12/2026 |
| **OneFile** | Convertisseur de fichiers : images, vidéos, sons, PDF et archives, par lots, 100 % en local. | 1.9.0 | 17/12/2026 |
| **OneMirror** | L’écran de ton téléphone Android sur le PC, en USB ou en Wi-Fi, avec le son : prêt pour OBS. | 1.6.0 | 17/12/2026 |
| **OneCleaner** | Où part la place sur ton PC, et les fichiers en double à ranger sans rien perdre (corbeille de Windows ; téléphone Android par câble). | 1.1.4 | 16/12/2026 |
| **OneCloud** | Installe et met à jour les logiciels One. | 1.8.6 | 22/12/2026 |

## Nouveautés

### OneClip 0.16.1

- Les outils du Montage sont maintenant dans une barre verticale à gauche de la timeline, comme dans Premiere Pro : Sélection, Lame, Décaler, Vitesse, Main, Zoom et Texte. Raccord, Contenu et Glisser sont sous les trois points.
- Passe la souris sur un outil : son nom, ce qu’il fait et sa touche s’affichent. Les touches n’ont pas changé.
- Correction : les menus étaient transparents et se mélangeaient avec ce qu’il y avait derrière. Ils sont maintenant bien lisibles.

### OneFile 1.9.0

- Nouveau : « Lire le texte » sur une image (capture d’écran, photo de document) : le texte est enregistré dans un fichier .txt, en français et en anglais, sans rien envoyer sur Internet.
- Nouveau : les photos RAW (CR2, NEF, ARW, DNG…) s’ouvrent et se convertissent en JPG, PNG, WebP… à partir de l’aperçu que l’appareil y range.

### OneMirror 1.6.0

- Nouveau : un bouton « Envoyer » pour envoyer des fichiers du PC vers le téléphone. Ils arrivent dans Téléchargements › OneMirror.

### OneCleaner 1.1.4

- Sécurité : un disque entier, le dossier « Utilisateurs » et le dossier d’un profil Windows ne peuvent plus être mis à la corbeille d’un coup (leurs sous-dossiers, comme Téléchargements, restent libres).
- Correction : si on relance une analyse pendant qu’une autre tourne, les résultats de l’ancienne ne se mélangent plus à ceux de la nouvelle.

### OneCloud 1.8.6

- OneCloud se met à jour tout seul dès l'ouverture : la nouvelle version s'affiche tout de suite, sans cliquer sur « Redémarrer ».
- Installer OneCloud sur un nouveau PC donne directement la dernière version, avec la nouvelle interface.
- Correction : ouvrir OneCloud une deuxième fois pendant une mise à jour pouvait la faire ignorer au démarrage suivant.

## Comment ce dépôt est rangé

Pas besoin de télécharger quoi que ce soit ici à la main : OneCloud s'en occupe.

| Élément | Rôle |
|---|---|
| `installer/OneCloud-Setup.exe` | L'installateur de OneCloud (le lien « Télécharger OneCloud »). |
| `catalog.json` | La liste des logiciels et de leurs versions, lue par OneCloud. |
| `applications/oneclip` | Les fichiers de OneClip. |
| `applications/onefile` | Les fichiers de OneFile. |
| `applications/onemirror` | Les fichiers de OneMirror. |
| `applications/onecleaner` | Les fichiers de OneCleaner. |
| `applications/onecloud` | Les mises à jour de OneCloud lui-même. |

Le code des logiciels n'est pas ici : ce dépôt ne contient que les versions prêtes à installer.
