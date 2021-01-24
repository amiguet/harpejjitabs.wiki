## 25 janvier 2021
J’ai beaucoup optimisé le Service Worker pour modifier la façon dont il gère les fichiers en caches. J’ai aussi corrigé un peu problème de performance qui pouvait ralentir le scroll sur mobile.
J’ai avancé sur le rapport

## 19 janvier 2021
J’ai rajouté une page d’information permettant d’afficher une courte description ainsi que les crédits. Cette page est disponible depuis la barre d’outil.
J’ai aussi rajouté un petit bouton permettant de quitter plus facilement le mode recadrage.

## 12 janvier 2021
J’ai avancé le rapport et j’ai fait en sorte que l’on puisse déplacer un groupe de marques sélectionnées.
Le déplacement n’était pas une tâche facile, mais en décomposant le problème en plusieurs petites parties indépendantes, la réalisation ne m’a pas posé trop de problème 
J’ai aussi corrigé 1 bug qui affichait les notes aux mauvais endroit lorsque l’on sélectionnait l’Harpejji U16 todo
J’ai rajouté la fonctionnalité qui permet d’afficher la taille de l’harpejji en haut à droite

## 15 décembre 2020
J'ai fait pleins d'optimisations invisible, mais qui prennent beaucoup de temps, pour enfin  obtenir un score de 100 en performance, 100 en accessibilité, 100 en best practice, 100 en SEO et 100 en PWA selon Google Lighthouse. J'ai aussi configurer un service worker en utilisant les librairies Google Workbox.

## 8 décembre 2020
J'ai commencé l'aspect Progressive Web App.

J'ai créer un "logo", que j'ai dû exporter dans toutes les tailles et formats différents.

J'ai encore améliorer le système d'exportation.
|        | Premier SVG                | Ancien SVG               | Nouveau SVG              |
|--------|----------------------------|--------------------------|--------------------------|
| Taille | 118'292 bytes / caractères | 7'126 bytes / caractères | 5038 bytes / caractères  |

## 1 décembre 2020
J'ai corrigé pleins de bugs:
* Il y'avait quelques bugs aux niveaux des shortcuts, notamment des conflits par exemple ctrl+s et s ne pouvaient pas coexister. J'ai modifier un peu la structure pour que ça fonctionne
* J'ai rajouter le raccourci ctrl+n, il fonctionne sur Mac OS, mais pas sûr pour les autres OS
* Le titre est aussi ré-initialisé lorsque l'on crée un nouveau document
* Le format de l'harpejji est sauvegardé
* Une demande de confirmation est demandé lorsque l'on crée un nouveau document uniquement lorsqu'il y'a des données modifié non sauvegardé
* J'ai modifié le design qui permettait de choisir la vitesse de lecture

## 24 novembre 2020
J'ai un peu retravaillé mon module de shortcuts pour qu'il puisse aussi prendre des shortcuts avec la touche ctrl ou cmd, selon le shortcut.

J'ai modifié l'algorithme qui détermine la note selon sa position sur la tablature. Maintenant ça fonctionne avec les 3 tailles différentes, et il est à peine plus optimisé.

J'ai fait en sorte que l'on puisse choisir la taille de l'harpejji lorsque l'on créé un nouveau document

## 17 novembre 2020
J'ai refactorisé la fonction CursorPoint, pour qu'elle soit centralisé, et beaucoup plus simple à utilisé. Cette fonction permet de transformer la position réelle de la souris, en coordonnée transformée du tag `<g>` choisi. Cette opération n'est pas si triviale car aucune fonction de base ne permet de le faire, et un tag `<g>` subit les transformations de tout ses parents.

J'ai aussi corrigé quelques bugs:
* Les marques réinitialisent leurs couleurs/text/design lorsqu'elle sont supprimée
* Le design des marques est serialisé et sauvegardé
* Bug ou des shortcuts se déclenchaient lorsque l'on éditait le titre
* Rajout de nouveaux shortcuts

## 10 novembre 2020
J'ai refactoriser l'exportation en SVG. Elle est maintenant bien plus propre. Avant j'appliquais les transformation (scale et translate) directement sur le SVG, l'enregistrait puis remettait les anciennes transformations. Je devais aussi être sûr qu'il n'y ai aucun text field actif sur le svg, et donc devait attendre minimum 200 ms le temps que l'animation les enlève...
Maintenant je fais une copie du SVG dans une iFrame temporaire, ce qui me permet de travailler librement dessus. je peux par exemple complètement enlever le champ titre et adapter la taille du svg si celui-ci est vide, je peux aussi enlever plein de données vue.js inutile pour le svg, ainsi que pleins de tag svg invisible.

Pour comparaison, pour la même tablature:
|        | Ancien SVG                 | Nouveau SVG              |
|--------|----------------------------|--------------------------|
| Taille | 118'292 bytes / caractères | 7'126 bytes / caractères |

C'est quasiment invisible pour l'utilisateur, mais c'est quand même une grosse amélioration.

J'ai aussi créer un nouveau module permettant de rajouter des raccourcis clavier.
Pour l'instant il n'y a que 3 raccourcis (R pour reframe, M pour mute, P pour play)

## 3 novembre 2020
J'ai rajouter le fait de pouvoir sélectionner plusieurs notes, puis de pouvoir toutes les modifier / supprimer d'un coup.

J'ai aussi recréer plusieurs des designs proposés en SVG. C'est pas aussi facile que ça en a l'air de le faire à la main, mais j'ai fini par réussir. (ça donne un code comme: `m -10 -10 a 1 1 1 0 1 20 10 q -4 8 -30 10 q 4 -7 10 -20 z`, ce qui rends le design de la goute allongé)

J'ai aussi intégré le prototype du design à la tablature, puis modifié le menu contextuel pour pouvoir choisir gauche neutre droite.

## 27 octobre 2020
J'ai ajouter la library audiosynth.js pour pouvoir jouer les notes et accords de l'harpejji.
Mais je me suis assez vite rendu compte que cette library était assez limité et comportait quelques bugs. Notamment sur Safari ou iOS, sans parler de la saturation du son lorsqu'un accord est joué.

J'ai donc décidé de recommencer et de prendre la library Tone.js, qui a l'air bien plus complète.
Le son par défaut est un son de synthétiseur pas très naturel, on peut modifier toute sorte d'option pour transformer en un son plus harmonieux, mais j'ai décider d'utilisé la features `sampler` qui permet, avec seulement quelques notes d'un instrument, de générer toutes les notes de l'instrument. J'ai donc télécharger les notes d'un harpe en mp3 libre de droit. (C'est l'instrument le plus proche que j'ai trouvé de l'Harpejji).

J'ai donc 23 fichier mp3, correspondant à 23 notes d'harpes différentes, et qui pèsent 4.8MB, et qui permettent de jouer les 60 notes différentes de l'Harpejji K24.
Ça fonctionne très bien, mais c'est très lourds à charger.
Avec bien moins de notes, on arrive a obtenir un résultat quasi identique, et bien moins lourds.
Il faudra donc faire des tests pour déterminer quels fichiers mp3 éliminer sans pour autant trop baisser la qualité du son.

J'ai aussi fait en sorte que l'on puisse jouer les accords en "Arpeggiate".

## 20 octobre 2020
J'ai commencé par faire en sorte que l'on puisse choisir la couleur du titre, ainsi que de pouvoir le supprimer grâce au menu contextuel.

J'ai ensuite dû changer le format de sauvegarde pour pouvoir aussi enregistré la couleur du titre. Le problème, c'est ensuite de pouvoir charger les anciens formats, comme les nouveaux.
Heureusement, j'avais pensé à mettre la version de la sauvegarde dans le fichier de sauvegarde. J'ai ensuite créer une nouvelle classe qui s'occupe de charger les fichiers, selon la version de sauvegarde. Donc même si dans le futur, je change complètement le format de sauvegarde, tous les fichiers seront toujours compatible peu importe si ils ont été enregistré avec une ancienne version du programme ou pas.

Je me suis ensuite renseigné comment fonctionnait [vue material](https://vuematerial.io/) et [font awesome](https://fontawesome.com/) avec vue.
L'avantage d'utiliser ces library avec Vue, à la place de simplement intégrer le fichier js et css dans le projet, c'est que ça permet d'importer uniquement les modules de ces library qu'on utilise. Par exemple, à la place de charger les 1600 icons ou les 35 components material à chaque fois que l'utilisateur recharge la page. Ça charge uniquement les 6 icons et les 2 components qui sont utilisés.

J'ai mis plus de temps que ce que je pensais d'intégrer le md-drawer (menu burger). Notamment  à cause d'une ligne css `transform: translate3d(0, 68, 0)` qui décalait le drawer vers le bas. J'ai mis *beaucoup* de temps à trouver que c'était ça. J'ai aussi pas mal de petits problèmes de css à cause du css material qui overridait ce que j'avais déjà fait.

Pour finir, ça marche plutôt bien, j'ai même fait un mode mobile qui affiche uniquement le burger et pas tout le menu.

## 13 octobre 2020
J'ai de-nouveau fixer quelques bugs:
* Il n'y a plus de problème de drag du reframer
* La police de caractère ne dépend plus du navigateur
* On peut maintenant reframe sur mobile
    * J'ai agrandi le coins du reframing pour qu'ils soient plus accessible pour mobile
    * J'ai perdu du temps inutilement parce que le trigger de l'évènement mousedown ne fonctionnait que 70% des fois.
        * C'était juste parce qu'il y'avait un élément SVG qui couvrait un peu la zone de trigger..
* J'ai fixer un bug sur Safari qui faisait que les animations ne fonctionnaient pas
    * Il fallait mettre le transform pas en tant qu'attribut de l'élément, mais dans le style de l'élément.
* Le fait que les marques étaient supprimés si elle n'était plus dans le cadre
* Le fait que le marqueur du do ne soit plus visible si il y'a une marque par dessus

### Objectifs pour la semaine prochaine:
* Plus de gestion de projet (Board github, issues, etc)
* Commencer le rapport
* Créer une vrai interface


## 06 octobre 2020
J'ai régler quelques bugs:
* Bug lors de l'exportation lorsqu'on était entrain d'éditer une marque
* On ne peut plus déplacer le resizer hors de la tablature, ni faire une tablature négative
* Lorsqu'on déplace le resizer, le curseur de la souris change
* Je me suis rendu compte en faisant ça, qu'il fallait probablement que je change la façon de faire le drag&drop du resizer pour que ça fonctionne aussi pour mobile (voir [setCapture](https://developer.mozilla.org/en-US/docs/Web/API/Element/setCapture))

J'ai ensuite créer un petit menu contextuel, qui apparait lorsque l'on modifie une marque. Il permet de changer la couleur, ainsi que de supprimer une marque. Il est déjà fonctionnel.

![image](uploads/b9f41fec528600d64e0c94e51bc39916/image.png)

J'aime beaucoup ce design, et il fonctionne très bien sur desktop et sur mobile.
Sur mobile, les boutons pour choisir la couleur sont peut-être un peu trop petit.

## 29 septembre 2020
J'ai transférer et fusionner le projet sur le nouveau GitHub (https://github.com/amiguet/harpejjitabs).
J'ai ensuite essayé de configurer GitHub Pages, mais je n'ai pas pu finaliser par manque de droits.

J'ai améliorer le fait de pouvoir sélectionner la zone de l'Harpejji. Il y'a une animation lorsque l'on passe du mode Editing à non Editing. On peut aussi déplacer l'entièreté de la zone avec la souris (et pas seulement les coins)

J'ai finalisé l'exportation en svg et en png, et ai réglé quelques petits bugs, qui faisaient que ça ne fonctionnait pas sur tous les navigateurs.

J'ai ensuite réfléchi à une manière de pouvoir exporter une tablature en fichier, et j'ai choisis de choisir le JSON comme format d'exportation, qui était sûrement de loin le plus simple, même si pas le plus "compact". Mais vu qu'il y'a très peu de données à exporter, même en JSON, le fichier est très léger. J'ai ensuite coder le reste qui permet de pouvoir l'enregistré dans un fichier, et de pouvoir le téléchargé.

J'ai ensuite fait l'importation, qui n'était pas trop compliqué et qui ne m'a pas posé trop de problème.

### Objectifs pour la semaine prochaine:
Contacter Mr Amiguet pour établir les prochains objectifs
Pouvoir choisir la couleurs des marques
Fixer quelques bugs
Créer un readme pour ce projet


## 22 septembre 2020
J'ai créer un composant `title` pour pouvoir affiché et modifier facilement le titre du diagramme.
Lorsque l'on clique sur le titre, un textbox apparait, puis disparait lorsque l'édition est terminé.

J'ai créer un composant `finger` qui permet d'afficher un cercle sur une note, et de pouvoir le modifier. J'ai repris un peu le même code de Title qui permet d'éditer la valeur lorsque l'on clique dessus. C'est temporaire, mais pour l'instant, si on clique sur le texte d'un cercle, ça l'édite, et si on clique en dehors du texte, ou sur la note du cercle, ça enlève le cercle.

<img src="uploads/d4a8b6ce65b89b6693ee0594ece74015/image.png" height="300" align="center">

J'ai aussi fait en sorte que le diagramme zoom automatiquement pour prendre une taille optimale. Selon n'importe quel taille d'écran, le diagramme reste lisible, et entier.

J'ai ajouté un header un peu temporaire en haut de la page

<img src="uploads/67db2dfa9998f41053badb4852fd6f0b/image.png" height="100">

Puis j'ai implémenté le fait de pouvoir télécharger en format SVG. Je n'ai pas trop eu de problème pour cela, je dois juste réinitialisé le transform (translate et scale) du svg, puis le remettre après l'exportation. Ça fonctionne bien (sur Google Chrome en tout cas).

J'ai ensuite essayé de faire la même chose, mais pour le format PNG. Pour cela, je dois aussi l'exporter en SVG, récupérer le lien d'exportation, le charger dans une balise image, puis ensuite l'afficher dans un canvas, pour finalement pouvoir l'exporter en png. J'ai eu beaucoup plus de problème pour ce code, dont un que je n'ai toujours pas réussis à résoudre, c'est la qualité de l'image dans le canvas. J'ai presque tout essayé comme par exemple upscaler le svg pour ensuite le downscaller, changer les paramètre d'affichage du canvas, modification de la taille du canvas. Mais le problème persiste toujours:

![image](uploads/dcc74b22d3489475f70a34d835379dd3/image.png)*svg vs png*

Une des solutions serait d'upscaller l'image 3 à 4 fois plus grande, mais l'utilisateur aura une image inutilement grande. Si je ne trouve pas d'autre solutions, je vais sûrement devoir utiliser une library externe.

### Objectifs pour la semaine prochaine:
Analyse: réflechir aux autres objectifs à faire
conception: format de serialisation et maquette des différentes views


## 15 septembre 2020
J'ai commencé par créer un projet Vue.js grâce à vue/cli. Ça génère un template Hello World qui permet d'avoir une base pour commencer. J'ai ensuite créer ce git, et ajouté le projet sur celui-ci.

J'ai ensuite créé une grille avec les cordes et les frets en SVG.

Puis j'ai créé un composant `Key` qui permettra d'afficher les notes.

Pour pouvoir utilisé les mêmes constantes entre plusieurs composants, j'ai utilisé le plugin vuex, qui permet de créer des `store` partagé entre plusieurs composants vue.js. Maintenant, si je change la constante qui défini la longueur entre 2 cordes, ça change pour tout le projet.

J'ai fait un petit algorithme qui permet de savoir si une note est noir ou blanche, selon sa position.
```js
isBlack() {
    if (this.y % 2) {
        return mod(Math.floor((this.x - 1 - (this.y - 1) / 2) / 3), 2);
    } else {
        return mod(this.x - 1 - this.y / 2, 6) <= 1;
    }
},
isDo() {
    return this.y % 2 && mod(this.x - 1 - (this.y - 1) / 2, 6) === 0;
}
```
![image](uploads/df07f2629e1801cb67334201132d9923/image.png)