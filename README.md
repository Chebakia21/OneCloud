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
| **OneClip** | Montage vidéo et clips : timeline multipiste, moments forts, cadrage, sous-titres, export. | 0.17.0 | 22/12/2026 |
| **OneFile** | Convertisseur de fichiers : images, vidéos, sons, PDF et archives, par lots, 100 % en local. | 1.9.0 | 17/12/2026 |
| **OneMirror** | L’écran de ton téléphone Android sur le PC, en USB ou en Wi-Fi, avec le son : prêt pour OBS. | 1.6.0 | 17/12/2026 |
| **OneCleaner** | Où part la place, les fichiers en double, et la récupération des fichiers supprimés (PC, carte SD, téléphone Android par câble). | 1.3.0 | 23/12/2026 |
| **OneCloud** | Installe et met à jour les logiciels One. | 1.8.6 | 22/12/2026 |

## Nouveautés

### OneClip 0.17.0

- Sous-titres refaits, dans Clips et dans le Montage, avec deux modes. Automatique : tu choisis un style, OneClip règle la place, la taille, le rythme et les mots forts. Personnalisé : tout se règle, de la police jusqu’à chaque mot.
- Attrape le texte directement dans l’image et glisse-le où tu veux, sous-titres et titres. Il s’aimante au centre.
- Clique un mot pour le corriger, changer sa couleur ou sa taille, le mettre en avant ou le cacher. « Corriger partout et retenir ce mot » : OneClip l’écrira bien dans toutes tes prochaines vidéos (pseudos, noms de jeux).
- Nouveaux réglages : ta propre police, l’inclinaison, la largeur, l’espace entre les lignes et la vitesse des animations.
- L’écoute de la voix peut être Rapide ou Précise, au choix, partout où tu sous-titres.
- Le bouton « Monter » d’un clip emporte maintenant ses sous-titres dans le Montage.
- Corrections : les sous-titres restent calés quand tu changes la vitesse d’un plan, corriger un mot ne décale plus les autres, et les phrases sont coupées aux bons endroits.

### OneFile 1.9.0

- Nouveau : « Lire le texte » sur une image (capture d’écran, photo de document) : le texte est enregistré dans un fichier .txt, en français et en anglais, sans rien envoyer sur Internet.
- Nouveau : les photos RAW (CR2, NEF, ARW, DNG…) s’ouvrent et se convertissent en JPG, PNG, WebP… à partir de l’aperçu que l’appareil y range.

### OneMirror 1.6.0

- Nouveau : un bouton « Envoyer » pour envoyer des fichiers du PC vers le téléphone. Ils arrivent dans Téléchargements › OneMirror.

### OneCleaner 1.3.0

- Nouvelle page « Récupérer » : retrouve les photos, vidéos, sons, documents et archives supprimés, gratuitement.
- Téléphone par câble, sans rootage : corbeilles de la Galerie et d’Android, copies cachées de WhatsApp et images gardées par les applis.
- Carte SD, clé USB et disque dur : fichiers effacés pour de bon, et même après un formatage avec la recherche complète.
- Corbeille de Windows : tout ce qu’elle contient, avec le vrai nom et la date de suppression.
- Filtre par type, taille en Mo, dates, état et endroit, et tri par date, taille ou nom dans les deux sens.
- Correction : les doublons du téléphone ne tiennent plus compte de sa corbeille, qui se vide seule après 30 jours.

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
