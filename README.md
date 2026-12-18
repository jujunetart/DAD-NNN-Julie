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

![Matérielle](img/17.jpeg)

deuxième créer un circuit ouvert ferme 

![Matérielle](img/18.jpeg)


Pour demain : 

-> Ajout de la texture de fond pour complété l'animation


