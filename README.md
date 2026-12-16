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
| **OneClip** | Montage vidéo et clips : timeline multipiste, moments forts, cadrage, sous-titres, export. | 0.12.2 | 16/12/2026 |
| **OneFile** | Convertisseur de fichiers : images, vidéos, sons, PDF et archives, par lots, 100 % en local. | 1.6.4 | 16/12/2026 |
| **OneMirror** | L’écran de ton téléphone Android sur le PC, en USB ou en Wi-Fi, avec le son : prêt pour OBS. | 1.5.4 | 16/12/2026 |
| **OneStream** | ChebakiaBot dans le chat Twitch : commandes, rappels et heures de prière à la minute. | 1.1.3 | 14/12/2026 |
| **OneCleaner** | Où part la place sur ton PC, et les fichiers en double à ranger sans rien perdre (corbeille de Windows ; téléphone Android par câble). | 1.1.4 | 16/12/2026 |
| **OneCloud** | Installe et met à jour les logiciels One. | 1.8.4 | 16/12/2026 |

## Nouveautés

### OneClip 0.12.2

- Correction : en supprimant plusieurs plans d’un coup avec « supprimer et refermer le trou », la suite ne recule plus trop loin (elle ne passe plus avant le début de la timeline).
- Correction : lancer OneClip une deuxième fois n’ouvre plus de fenêtre en trop : la première reprend la main.
- Correction : une adresse interne mal formée ne provoque plus d’erreur.

### OneFile 1.6.4

- Correction : les noms de fichiers réservés par Windows (par exemple « aux.v2 » ou « nul.txt ») sont maintenant corrigés avant l’enregistrement.
- Correction : un nom très long ne peut plus se terminer par un point, que Windows refuse.
- Un problème inattendu sur un fichier ne bloque plus tout le lot : les autres fichiers continuent d’être convertis.

### OneMirror 1.5.4

- Correction : OneMirror se ferme toujours complètement, même si l’arrêt de l’affichage rencontre un problème (plus de programme resté caché en arrière-plan).
- Correction : la détection des téléphones ne s’arrête plus pour de bon après une erreur d’adb : elle réessaie toute seule.

### OneStream 1.1.3

- Correction : les boutons réduire, agrandir et fermer de la fenêtre répondent de nouveau au clic.

### OneCleaner 1.1.4

- Sécurité : un disque entier, le dossier « Utilisateurs » et le dossier d’un profil Windows ne peuvent plus être mis à la corbeille d’un coup (leurs sous-dossiers, comme Téléchargements, restent libres).
- Correction : si on relance une analyse pendant qu’une autre tourne, les résultats de l’ancienne ne se mélangent plus à ceux de la nouvelle.

### OneCloud 1.8.4

- Correction : si le disque est plein pendant un téléchargement, OneCloud le dit clairement au lieu de se fermer d’un coup.
- Correction : « Rechercher des mises à jour » installe bien les nouveautés même quand une vérification automatique était déjà en cours.
- OneCloud ne plante plus si son fichier de suivi des installations est abîmé.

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
