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
| **OneClip** | Montage vidéo et clips : timeline multipiste, moments forts, cadrage, sous-titres, export. | 0.12.1 | 13/12/2026 |
| **OneFile** | Convertisseur de fichiers : images, vidéos, sons, PDF et archives, par lots, 100 % en local. | 1.6.2 | 14/12/2026 |
| **OneMirror** | L’écran de ton téléphone Android sur le PC, en USB ou en Wi-Fi, avec le son : prêt pour OBS. | 1.5.2 | 14/12/2026 |
| **OneStream** | ChebakiaBot dans le chat Twitch : commandes, rappels et heures de prière à la minute. | 1.1.2 | 14/12/2026 |
| **OneCleaner** | Où part la place sur ton PC, et les fichiers en double à ranger sans rien perdre (corbeille de Windows ; téléphone Android par câble). | 1.1.2 | 14/12/2026 |
| **OneCloud** | Installe et met à jour les logiciels One. | 1.8.2 | 14/12/2026 |

## Nouveautés

### OneClip 0.12.1

- Corrigé : les vidéos exportées ne se lisaient pas sous Windows. Le son et l’image utilisent maintenant les mêmes encodeurs sur tous les PC, ceux qui sont vérifiés.
- À la fin de chaque export, OneClip relit vraiment le fichier (première et dernière image, et le son) et prévient s’il y a un problème.

### OneFile 1.6.2

- Les boutons réduire, agrandir et fermer de la fenêtre sont plus discrets : au survol, un petit fond arrondi léger apparaît (rouge pour fermer) au lieu d'un grand rectangle gris.

### OneMirror 1.5.2

- Les boutons réduire, agrandir et fermer de la fenêtre sont plus discrets : au survol, un petit fond arrondi léger apparaît (rouge pour fermer) au lieu d'un grand rectangle gris.

### OneStream 1.1.2

- Les boutons réduire, agrandir et fermer de la fenêtre sont plus discrets : au survol, un petit fond arrondi léger apparaît (rouge pour fermer) au lieu d'un grand rectangle gris.

### OneCleaner 1.1.2

- Les boutons réduire, agrandir et fermer de la fenêtre sont plus discrets : au survol, un petit fond arrondi léger apparaît (rouge pour fermer) au lieu d'un grand rectangle gris.

### OneCloud 1.8.2

- Les boutons réduire, agrandir et fermer de la fenêtre sont maintenant plus discrets : au survol, un petit fond arrondi léger apparaît (rouge pour fermer) au lieu d'un grand rectangle gris.
- Ces boutons sont de nouveau bien visibles : leur couleur s'adapte au décor de chaque logiciel.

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
