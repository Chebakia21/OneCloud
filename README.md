# OneCloud

**Un seul programme à installer : OneCloud.** Il installe OneClip, OneFile, OneMirror, OneStream et OneCleaner, les ouvre, et les tient à jour tout seul.

## ⬇️ [Télécharger OneCloud](https://raw.githubusercontent.com/Chebakia21/OneCloud/main/installer/OneCloud-Setup.exe)

Pour Windows 10 et 11 (64 bits).

1. Clique sur le lien ci-dessus : le fichier **OneCloud-Setup.exe** se télécharge.
2. Ouvre-le. Si Windows affiche « Windows a protégé votre ordinateur », clique sur **Informations complémentaires**, puis sur **Exécuter quand même** (OneCloud n'est pas signé par un éditeur connu, c'est normal).
3. OneCloud s'ouvre tout seul. Clique sur **Installer** à côté du logiciel que tu veux.

Ensuite, plus rien à faire : chaque nouvelle version arrive toute seule dans OneCloud.

## Ce que contient OneCloud

| Logiciel | À quoi il sert | Version | Mise à jour |
|---|---|---|---|
| **OneClip** | Montage vidéo et clips : timeline multipiste, moments forts, cadrage, sous-titres, export. | 0.12.3 | 16/12/2026 |
| **OneFile** | Convertisseur de fichiers : images, vidéos, sons, PDF et archives, par lots, 100 % en local. | 1.6.4 | 16/12/2026 |
| **OneMirror** | L’écran de ton téléphone Android sur le PC, en USB ou en Wi-Fi, avec le son : prêt pour OBS. | 1.5.4 | 16/12/2026 |
| **OneCleaner** | Où part la place sur ton PC, et les fichiers en double à ranger sans rien perdre (corbeille de Windows ; téléphone Android par câble). | 1.1.4 | 16/12/2026 |
| **OneCloud** | Installe et met à jour les logiciels One. | 1.8.5 | 16/12/2026 |

## Nouveautés

### OneClip 0.12.3

- Nouveau : des touches pour choisir l’outil du montage sans la souris : V = Sélection, C = Lame (couper), H = Main, Z = Zoom, R = Vitesse, T = Texte.
- Main : on fait glisser la timeline avec la souris. Zoom : un clic zoome, Maj + clic dézoome.
- Vitesse : on tire le bord d’un plan pour l’accélérer ou le ralentir, l’image et le son suivent. Texte : un clic sur la timeline pose un titre à cet endroit.
- Les touches ne font rien quand on est en train d’écrire dans une case. Déjà là : Suppr pour supprimer, Maj + Suppr pour supprimer et refermer le trou, Ctrl + K pour couper à la tête de lecture.

### OneFile 1.6.4

- Correction : les noms de fichiers réservés par Windows (par exemple « aux.v2 » ou « nul.txt ») sont maintenant corrigés avant l’enregistrement.
- Correction : un nom très long ne peut plus se terminer par un point, que Windows refuse.
- Un problème inattendu sur un fichier ne bloque plus tout le lot : les autres fichiers continuent d’être convertis.

### OneMirror 1.5.4

- Correction : OneMirror se ferme toujours complètement, même si l’arrêt de l’affichage rencontre un problème (plus de programme resté caché en arrière-plan).
- Correction : la détection des téléphones ne s’arrête plus pour de bon après une erreur d’adb : elle réessaie toute seule.

### OneCleaner 1.1.4

- Sécurité : un disque entier, le dossier « Utilisateurs » et le dossier d’un profil Windows ne peuvent plus être mis à la corbeille d’un coup (leurs sous-dossiers, comme Téléchargements, restent libres).
- Correction : si on relance une analyse pendant qu’une autre tourne, les résultats de l’ancienne ne se mélangent plus à ceux de la nouvelle.

### OneCloud 1.8.5

- OneStream n'est plus proposé dans OneCloud : le logiciel disparaît de la liste et du cloud (s'il est déjà installé sur ton PC, il reste là, il ne reçoit simplement plus de mises à jour).

## Comment ce dépôt est rangé

Pas besoin de télécharger quoi que ce soit ici à la main : OneCloud s'en occupe.

| Élément | Rôle |
|---|---|
| `installer/OneCloud-Setup.exe` | L'installateur de OneCloud (le lien « Télécharger OneCloud »). |
| `catalog.json` | La liste des logiciels et de leurs versions, lue par OneCloud. |
| `applications/oneclip` | Les fichiers de OneClip. |
| `applications/onefile` | Les fichiers de OneFile. |
| `applications/onemirror` | Les fichiers de OneMirror. |
| `applications/onestream` | Les fichiers de OneStream. |
| `applications/onecleaner` | Les fichiers de OneCleaner. |
| `applications/onecloud` | Les mises à jour de OneCloud lui-même. |

Le code des logiciels n'est pas ici : ce dépôt ne contient que les versions prêtes à installer.
