# Projet : hacker une machine à écrire

### 23/11 Idée du projet

Ce projet, en groupe avec Sonia Likafia, forme une continuité de notre cours d'archéologie des médias, où nous avons découvert la machine à écrire ainsi que le pré-ASCII.

De là est née l'idée de **hacker une machine à écrire** à l’aide d’un dispositif électronique connecté à un Arduino qui lit chaque frappe effectuée sur la machine, puis **transfère les données vers un serveur**.



##### Qu'est-ce que le hacking ?

Le terme *hack* se popularise en 1959 au MIT, parmi les passionnés d'électronique de Tech. Aujourd'hui, il désigne le plus souvent une pratique malveillante. À l'époque, la définition proposée par Peter R. Samson n'avait aucune connotation illégale. Le hack y était  quelque chose fait à
des fins non-constructives un projet peu rigoureux un amplificateur d’entropie produire ou essayer de produire une bidouille.

Le hacking devrait donc être compris comme l'activité de **bidouilleurs qui détournent l'usage classique d'outils afin de créer de nouvelles possibilités**. C'est exactement ce que nous faisons avec la machine à écrire.

Plusieurs termes ont été créés pour distinguer les philosophies du hacking :

- **White hat** : hacker éthique, qui agit avec autorisation souvent pour tester et renforcer la sécurité des systèmes.  

- **Black hat** : hacker qui agit à des fins malveillantes, de manière illégale.  

- **Grey hat** : entre les deux, il agit sans autorisation mais sans intention malveillante et signale souvent les failles qu'il découvre.  



##### L'histoire de la machine à écrire

Si on retrace son histoire, on se rend compte que la machine à écrire à d’abord été pensée pour le poinçonnage de caractères à destination des personnes aveugles. Cette machine, créée par Pierre-François-Victor Foucault en 1841 s’appelait un raphigraphe et permettait donc d’écrire à la machine le braille.

C’est bien plus tard en 1865 que fut inventée la boule à écrire de Hasen, la première machine à écrie commercialisées. Et environ 10 ans plus tard c’est autour de la machine de Sholes et Glidden d’apporter sa pierre à l’édifice car c’est elle qui marque véritablement le début de l’ère moderne de la machine à écrire.

A travers elle, les créateurs on réussi a rendre la frappe mécanique suffisamment pratique pour être commercialisée à plus grande échelle et à même introduit une disposition de clavier qui est toujours présente sur nos ordinateur.

#### Fonctionnement technique

À voir -> modèle de machine, capteurs utilisés, branchement à l'Arduino, protocole d'envoi vers le serveur.

![Premier croquis](img/1.jpg)


### 24/11 : mise en forme des données récupérées

#### Affichage

(Vidéos du fake it)

- Affichage d'un bloc de texte par écran
- Affichage de la date et de l'heure
- Nom et prénom ou pseudo (à voir)
- Envoi du bloc de texte avec un double retour à la ligne
- Longueur du texte adaptée à la taille de l'écran
- Chaque bloc reste affiché 30 secondes
- Les blocs s'affichent de manière aléatoire, sans ordre
- Défilement

###### Typographie

- [ Server Mono ](https://servermono.com)
- [ Space Mono ]([Space Mono - Google Fonts](https://fonts.google.com/specimen/Space+Mono?query=space+mono&selection.family=Space+Mono&preview.script=Latn))
- Sur fond blanc

###### Quelques références

[Albertine Meunier]([Textes critiques My Google Search History](https://albertinemeunier.net/textes-critiques-my-google-search-history-par-claude-ai)) 
![Albertine Meunier](img/2.jpg)
[Vegard Gamnes et Gaute Gamnes](https://makezine.com/projects/hack-a-typewriter-to-tweet-what-you-type/) 
![Vegard Gamnes et Gaute Gamnes](img/3.jpg)

georges orwell
![georges orwell](img/4.jpg)

[Clickclickclick.click]([Click](https://clickclickclick.click/#7388e2856c3823df2bb5eae4b68d32cd)) 
![Clickclickclick.click](img/5.png)



### 25/11 : Machine à écrire/Site web

![Olympia](img/6.jpeg)

Modèle : Olympia SM9
Année : 1960-70
Défaut notable : Bobine à changer / réactivé avec du spray graissant (WD-40)
Etat : Très bon



Trouvé sur Leboncoin pour 20e, Ingré

Pensé à la nettoyer

###### 

###### Maquette du site

Premiere version du site web fait sur indesign. On a imaginé une disposition avec un texte centré en corps 16, le nom prénon de l'auteur ainsi que le jour et la date d'écriture. On se demande encore si on impose le format nom prénom ou si on ouvre ça plus largement au pseudonyme. 



![Maquette](img/7.jpg)

(index maquette)

On a fait un premier test de la page web, avec une transition simple qui fait disparaitre le texte vers le haut et apparaitre le suivant depuis le bas, de la même façon qu'on scroll sur les réseaux. C'etais cette idée là du réseau social qui nous interessais pour le visuel de la page. 



[Maquette vidéo](img/maquette.mp4)

[Maquette vidéo 2](img/maquette_V2.mp4)

(à ajouter)



Après reflexion, j'ai eu envie d'appuyer d'avantage cette idée de surveillance avec un detail en plus, un icon d'oeil avec un forte référence à 1984 d'Orwell.



J'ai cherché des références visuelles sur Pinterest qui allai pouvoir guidé le style graphique de l'icon et plus largement de l'ambiance de la page web.

-> Les référence qui m'ont inspirés :

![reference](img/8.jpg)

En m'inspirant de ces références, j'ai travaillé cette version sur Procreate qui se raproche de ce que je souhaite


-> résultat : 

![Résultat dessin](img/9.jpg)

Après la validation commune de l'oeil, je me suis lancé sur Procreate Dream pour en réaliser son animation. On veux que l'oeil parcours le texte du regard avec un fond texturé pour accentuer l'ambiance peusante.

J'ai réaliser différentes versions du fond :

version 1

![V1](img/10.jpg)

version 2

![V2](img/11.jpg)

version 3 

![V3](img/12.jpg)



### 27/11 : Animation 1/

J'ai commencé la prise en main du logiciel procrate dream (logiciel d'animation sur Ipad)


-> Suivi de progression, pour garde en mémoire les fonctionnalités qui me seront utile 

![Tuto](img/13.jpg)

Rendu (gif) de la prise en main. 

On hésite encore à faire 3 parcours différents du regard de l'oeil, à voir avec le temps qu'il nous reste. 

![Gif test](img/14.GIF)



### 30/11 : Animation 2/

Aujourd'hui j'ai avancé l'animation en travaillant directement sur le visuel de l'oeil définitif.

Keypoint de l'animation :



![Keypoint](img/15.jpg)



![Animaton oeil](img/16.gif)

Résultat de ma journée de travail

### 1/12 : Expérimentation circuit

listing d'emprunt de matérielle

1. chiffonette
  
2. produit lavant dégraissant
  
3. plusieurs leds
  
4. cable jumper
  
5. carte arduino
  
6. résistances
  
7. breadboard

![Matérielle](img/16.jpg)

on a commencé par faire des circuit très simple pour apprendre à bidouiller

premier circuit test était allumer une led de manière constante

![circuit1](img/17.jpeg)

deuxième créer un circuit ouvert ferme 

![circuit2](img/18.jpeg)


Après ça, je n'ai pas pu continuer mes tests sur des circuits à cause de mon rendez-vous tutorat, mais ces premiers tests ont pu me montrer les bases des connectique qu'on pourra ensuite réadapter en utilisant un Arduino, notamment pour le circuit ouvert/fermé, car ce principe sera repris avec le marteau de la machine à écrire qui, quand il s'abaissera, fermera le circuit et enverra un signal à l'Arduino. C'est comme ça que nous pensons notre circuit.

### 2/12 : Oral/Nettoyage

Nous sommes passés à l'oral pour présenter notre GitHub, ce qui nous a pris la moitié de la journée. Après ça, nous avons nettoyé la machine à écrire, car elle avait de la moisissure et d'autres saletés à certains endroits.

### 4/12 : Schema/Prototypage

J'ai fait quelques schémas des circuits pour me réapproprier leur fonctionnement et mieux les comprendre. Je me suis demandé si la pièce en 3D devrait être plus grande afin d'intégrer l'Arduino et de cacher au mieux le dispositif, mais je suis revenu sur mon idée, car la machine offre très peu de place à l'arrière et les câbles risquent d'être trop encombrants. Il faudra plus tard penser à un dispositif pour cacher l'Arduino à l'arrière et non pas en dessous, sûrement avec un coffrage.

![Schema](img/19.jpg)

Nous avons aussi repris le deuxième circuit pour le tester directement sur la machine à écrire.
![CircuitMachine à écrire](img/20.jpg)
![Circuit Machine à écrire 2](img/21.jpg)
![Circuit Machine à écrire](img/5.MOV)

Après ça, on est allés voir Stéphane, le chef de l'atelier de prototypage, qui nous a conseillés pour l'impression 3D. C'était la première fois qu'on faisait de l'impression 3D. Il nous a expliqué plusieurs choses

- Fichier au format `.STL`
  
- Filament PLA
  
- Imprimante : Elegoo Neptune 4 Pro
  
- Logiciel : OrcaSlicer
  
- Épaisseur de 3 à 4 mm
  
- Au niveau des aimants, prévoir 5 à 6 mm
  
- Pour insérer une pièce, prévoir 0,2 mm de marge supplémentaire
  
- Il est possible de mettre l'impression en pause pour insérer notre aimant et le coincer à l'intérieur de la pièce

![Schema Stéphane](img/22.jpg)
![Schema Stéphane 2](img/23.jpg)

### 7/12 : Modélisation/Circuit final

Sonia a commencé la modélisation sur Blender de la pièce qui sera placée sous la machine à écrire. Pendant ce temps, Robin m'a envoyé sa conversation avec Claude, dans laquelle se trouvait le schéma du circuit à suivre pour faire fonctionner plusieurs touches sur un seul pin. Le principe est de tout connecter à un GND, qui sera lui-même relié au pin A0. Chaque bouton aura une résistance différente, ce qui permettra de les différencier à la sortie. Ici, il s'agit d'une résistance de 120 Ω, suivie d'une autre de 470

![Schema Résistance Claude ](img/24.jpeg)

J'ai dû vérifier que les résistances que j'avais étaient bien des 120 Ω. Pour ça j'ai utilisé un site internet qui calcule la valeur en Ω en fonction des couleurs présentes sur la résistance. Pour être sûr du résultat, parce qu'il est parfois compliqué de différencier certaines couleurs, j'ai également utilisé un multimètre

![Résistance calculateur](img/25.png)
![Multimètre 1](img/26.jpeg)
On peut voir qu'elle ne fait pas 120 mais environ 100 Ω
![Multimètre 2](img/27.jpeg)

![Croquis meusure](img/28.jpeg)
![Croquis meusure 2](img/29.jpeg)
Ici, avec Sonia, nous avons réfléchi à une déclinaison de la pièce 3D pour pouvoir la connecter au bouton Shift de la machine, ça pourrait être intéressant pour vraiment récupérer le signal de toutes les touches du clavier. La touche Maj fonctionne un peu différemment en gros il faut la maintenir bien enfoncée pour que les marteaux se lèvent et que les majuscules des lettres soient frappées sur le papier. Nous avons donc pensé qu'au bout de l'extension, il y aurait une soudure qui ferai contact. Tant que ce contact est maintenu, la fonction uppercase est activée.

en fin de journée Robin nous a aidé pour les connectique :
![Circuit Robin](img/30.jpeg)
![Code Claude](img/31.png)
(code généré par Claude)

### 8/12 : (Erreur) Impression

Sonia a proposé une première version du modèle 3D, sauf que le model avait des erreurs. J'ai donc décidé de reprendre à zéro et de faire une version de mon côté, en utilisant les mesures qu'elle avait prises. N'étant pas parfaitement à l'aise sur Blender, surtout pour prendre des précises, ça m'a pris énormément de temps. La forme présentait également quelques problèmes nous avait des faces à l'intérieur, ce qui nous a causé des problèmes de forme au de l'import dans le slicer.

Par la suite on a aussi décidé de faire des encoches pour faciliter la mise en place du scotch de cuivre, qui sera directement en face des marteaux. Mais quand Sonia a pris les mesures, on s'est rendu compte que les tiges en métal n'étaient pas toutes à la même distance.

Robin nous a conseillé de modéliser les encoches à partir d'une photo prise de face, avec une règle pour nous donner l'échelle.

Cela paraissait être une très bonne idée pour nous faire gagner du temps, mais cela a finalement causé plus de problèmes. Nous avons calé le modèle par rapport à la photo, mais lors de l'impression, nous nous sommes rendu compte qu'aucune mesure n'était bonne. Nous avons perdu beaucoup de temps à attendre que l'impression se termine pour nous en rendre compte, puis à repartir sur une ancienne sauvegarde où les mesures étaient encore bonnes afin de refaire les encoches, etc.
![Blender](img/32.png)
![Blender](img/33.png)
![Blender](img/34.png)
![Blender](img/35.png)
![Impression raté](img/36.jpeg)
(problème de model 3D face à l'interieur et de taille)

trop tard pour imprimer d'autre model

### 9/12 : Impression/Soudure

aujourd'hui on a pris rendez vous avec Théo qui nous a faut les préreglage sur Orcaslicer cette fois-ci l'impression n'avait pas d'erreur on a quand meme poncer un peut la piece pour etre sur que les tiges metalique fasse contacte
![OrcaSlicer](img/37.png)
![Impression](img/38.jpeg)
![Final 1](img/39.jpeg)
![Final 2](img/40.jpeg)

On a découpé le scotch de cuivre à la bonne largeur pour la pièce 3D, afin d'éviter les faux contacts entre deux tiges de métal. Sur la machine à écrire, on a découpé du scotch isolant pour isoler les tiges conductrices, puis par-dessus placé notre scotch cuivre.

Ensuite, on est passés à la soudure. Dabord, je me suis chargée de couper les câbles, de dénuder les deux extrémités, puis de les torsader. Sonia s'est ensuite occupée de mettre de l'étain sur les parties dénudées et de les souder la moitié des câbles à la machine et l'autre à la pièce imprimée en 3D. On a dû répéter cette opération 84 fois.
![Dénudé](img/41.jpeg)
![Soudure Machine](img/42.jpeg)
![Soudure Impression](img/43.jpeg)
![Soudure](img/1.MOV)

### 11/12 : Installation

![Croquis installation](img/44.JPG)
![Installation](img/45.jpeg)
![Installation](img/46.jpeg)
![Installation](img/47.jpeg)
![Close up](img/2.MOV)
![Machine à écrire](img/3.MOV)
![Site qui retranscrit](img/4.MOV)

Pour la suite du projet, nous aimerions nous concentrer sur les informations que nous pourrions extraire à partir de ce que les gens écriraient.

On veut se pencher sur la création d'un manuel d'utilisation pour la machine à écrire, donner des indication sur ce que les gens pourraient écrire exemple ->

> nom prénom en haut de page sauter une ligne et écrivez le plus de secret personnel vous pourrez repartir avec la feuille ceci restera entre la machine à écrire et vous

(créer un jeu de confiance dans l'installation et dans le manuel) ça perttra de clarifié les information qu'on veut extraire

Nous avons également le reste des touches à connecter et, enfin, un coffrage à réaliser pour cacher l'Arduino.
