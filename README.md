# La liste d'Antox ★

Ma liste de cadeaux d'anniversaire, version goth : crânes en photocopie, étoiles cloutées et spirales rouges.

**Voir le site :** https://antonintaquet23-hue.github.io/listeannivantox/

## Comment ça marche

1. Choisis un cadeau dans la liste, ou filtre par univers.
2. Clique sur « Je le prends » : il passe dans « Déjà pris ».
3. Tu as changé d'avis ? Clique sur « Remettre ».

> Les réservations sont gardées dans ton navigateur : les autres ne les voient pas. Préviens-moi, ou préviens les autres, pour éviter les doublons.

## Mes tailles

| Vêtements | Jean | Chaussures |
| --- | --- | --- |
| M | 32 | 45 (44,5 pour les Nike) |

## Modifier le site

Tout est dans `index.html`.

| Quoi | Où |
| --- | --- |
| Couleurs et polices | Le bloc `:root`, tout en haut |
| Cadeaux | La liste `CADEAUX` |
| Tailles | La section `TAILLES` |
| Images et textures | Tout en bas, à ne pas toucher |

Un cadeau, c'est une ligne :

```js
{id:'palo',u:'Goth',nom:'Palo santo',texte:'À brûler sans modération.'},
```

Options à ajouter dans la ligne, si besoin :

| Option | Effet |
| --- | --- |
| `prix:'35 €'` | Affiche le prix |
| `lien:'https://…'` | Ajoute « Voir en boutique » |
| `lienTexte:'Voir mon Pinterest'` | Change le texte du lien |
| `image:'photo.jpg'` | Remplace le dessin par une photo, à déposer à côté de `index.html` |
| `coeur:true` | Ajoute l'étiquette « Coup de cœur » |
| `large:true` | Affiche une carte double |

Le site se met à jour quelques minutes après chaque modification enregistrée.

## Technique

Une seule page en HTML, CSS et JavaScript, sans installation. Polices Jacquard 24 et Archivo, chargées depuis Google Fonts. Hébergement : GitHub Pages.
