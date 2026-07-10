# Faire un jeu pour Gameboy en C sur GBDK

Il s’agit d’un atelier pour apprendre à programmer en [C](https://www.c-language.org/) avec le framework [GBDK](https://gbdk.org/) pour créer ses propres jeux sur Gameboy.

Il ne prétend pas être complet, juste de permettre d’appréhender le minimum vital pour développer un jeu : afficher des images et des sprites, les déplacer, prendre en compte les contrôles et gérer les interactions à l’écran. En cela il est construit selon le même plan que la plupart de nos ateliers :

- installation et code minimal pour tester
- afficher du texte
- afficher un sprite
- contrôler le déplacement d’un sprite
- gérer les collisions
- créer une tilemap
- jouer un son

> Note : GBDK permet de développer aussi pour Gameboy Color, Sega Master System, Game Gear, et Nintendo Entertainment System (NES), mais aussi des machines plus confidentielles : Analogue Pocket, Mega Duck et Cougar Boy.

## 0. Le C sur la Gameboy

Sur Gameboy, les contraintes hardwares sont très fortes : juste 8Ko de mémoire pour les opération courantes, pas de coprocesseur mathématique. On va donc mettre en œuvre un « style » de C très particulier (comme souvent dans un système embarqué de petite taille) :

* Cela fait que les datatypes et les structures de données que l’on va manipuler sont très simples : seulement des entiers signés ou non-signés de 8 bits (`INT8` et `UINT8`), pas de `float`, pas d’allocation dynamique de la mémoire (implique trop de cycles et de fragmentation). 
* Les pointeurs sont limités à quelques usages : passer des tableaux de tuiles ou des chaînes de caractères à certaines fonctions, accéder à des adresses mémoires spécifiques et fixes (certains registres). 
* Pas d’abstraction, pas de structures complexes. Tout se fait à partir de tableaux de taille fixe, pas d’arbres de décision, pas de graphe : l’IA va reposer seulement sur des machines à état. Pour le pathfinding c’est la map elle même qui va donner les directions à suivre ou celles-ci peuvent être précalculées dans une table stockée en ROM. 
* Enfin comme pour toute programmation de jeux dans un langage qui n’est pas orienté objet, on va gérer des « pools d’objets » en définissant les objets par un type `struct` et en les plaçant dans des tableaux de taille fixe. 

Il n’est donc pas nécessaire d’être un-e expert-e du C pour suivre cet atelier, néanmoins nous n’expliquerons pas les bases du langage, mieux vaut donc en être familier. Vous trouverez facilement des ressources pour apprendre les bases du C si vous voulez profiter de cet atelier pour découvrir le langage également, par exemple cet excellent cours sur le site [Zeste de Savoir](https://zestedesavoir.com/tutoriels/755/le-langage-c-1/) qui a pris la suite du Site du Zéro quand celui-ci est devenu OpenClassroom. 

## 1. Outils nécessaires

Dans ce domaine, on trouve pas mal d’outils sous Windows, mais il est tout de même possible de développer sous Linux. Nous détaillons donc les deux approches sur les deux systèmes.

### 1.1 Sous Windows :

* [Gameboy Development Kit](https://github.com/gbdk-2020/gbdk-2020) (GBDK) sur le repo gbdk-2020
* [Gameboy tile designer](https://github.com/gbdk-2020/GBTD_GBMB) (GBTD) sur le repo gbdk-2020, télécharger l’exécutable : https://www.devrs.com/gb/hmgd/gbtd.html
  Pour générer des tiles
* [Gameboy map builder](https://github.com/gbdk-2020/GBTD_GBMB) (GBMB) sur le repo gbdk-2020, télécharger l’exécutable : https://www.devrs.com/gb/hmgd/gbmb.html
  Pour générer des maps
* [Gameboy tile data generator](https://github.com/chrisantonellis/gbtdg) (GBTDG) sur le repo chrisantonellis 
  Pour convertir des images quelconques (taille 512x512, 128Ko max) en tiles au format gameboy, et obtenir le code exportable au format C GBDK, ou ASM (RGBDS). C’est du JS, décompresser le code et ouvrir le fichier `index.html`
* [img2gb](https://github.com/flozz/img2gb) de FLOZz’ qui fait la même chose, c’est en Python (3.10). [Un article qui décrit le processus](https://blog.flozz.fr/2018/11/19/developpement-gameboy-5-creer-des-tilesets/)
* [hUGETracker](https://github.com/SuperDisk/hUGETracker) et [la homepage](https://nickfa.ro/wiki/hUGETracker) du logiciel ([releases](https://github.com/SuperDisk/hUGETracker/releases), [doc](https://superdisk.github.io/hUGETracker/))
  Tracker pour composer et exporter les fichiers de son
* Un émulateur : [BGB](https://bgb.bircd.org/)
* Un autre émulateur de qualité : [Sameboy](https://sameboy.github.io/) (disponible également sous Linux)

### 1.2 Sous Linux :

* [Gameboy Development Kit](https://github.com/gbdk-2020/gbdk-2020) (GBDK) sur le repo gbdk-2020
* GBTD/GBMB et GBTDG n’existent pas sous Linux. Il faut soit les exécuter avec [Wine](https://www.winehq.org/). N’importe quel outil de dessin pour le pixelart (Asesprite – payant – est le plus populaire) fera l’affaire, à combiner avec `img2gb` décrit ci-dessous. Pour les map Tiled est la référence. Ce sont des outils non spécifique mais utilisés pour le développement de la plupart des jeux 2D.
* [img2gb](https://github.com/flozz/img2gb) de FLOZz’ en Python (3.10) donc parfait pour Linux. [Un article qui décrit le processus](https://blog.flozz.fr/2018/11/19/developpement-gameboy-5-creer-des-tilesets/)

> La procédure avec Wine :
>
> 1. Installer Wine depuis le dépôt Bookworm (sous Debian) qui propose la version 8.0 (version 11.0 sur le site WineHQ)
>    ```bash
>    sudo dpkg --add-architecture i386 # Active le support 32 bits (nécessaire pour la plupart des outils)
>    sudo apt update
>    sudo apt install wine wine64 wine32
>    ```
>
> 2. Il suffit ensuite de lancer les fichiers `.exe` voulu avec la commande `wine`, par exemple `wine GBTD.EXE` (car GBTD.EXE tourne en 32 bits). On peut faire suivre la commande d’un `&` pour que le programme se lance en arrière plan et ne bloque pas le prompt du terminal. On peut aussi se créer un script par programme pour les lancer proprement, par exemple `lancer_gbtd.sh` :
>
>    ```bash
>    #!/bin/bash
>    wine /<chemin_vers_gbtd>/GBTD.EXE > /dev/null 2>&1 &
>    ```
>
>    `> /dev/null 2>&1` sert à intercepter les messages de `wine` afin qu’ils n’encombrent pas le terminal. Le `&` final sert à lancer le programme en tâche de fond (pour ne pas bloquer le terminal).
>
>    Sans oublier de rendre ce script exécutable :
>
>    ```bash
>    chmod +x lancer_gbtd.sh
>    ```
>
> 3. Pour les exécutables 64 bits comme BGB (`bgb64.exe`) il faut utiliser la version 64 bits. Il faut pour cela définir des préfixes spécifiques, le plus simple est de créer un script de lancement. Créer un fichier `lancerbgb.sh` :
>    ```bash
>    #!/bin/bash
>    WINEARCH=win64 WINEPREFIX=~/.wine64 wine <chemin_vers_l’exe>/bgb64.exe
>    ```
>
>    Ensuite rendre le script exécutable : 
>    ```bash
>    chmod +x lancerbgb.sh
>    ```
>
>    Enfin on peut lancer bgb avec :
>    ```bash
>    ./lancerbgb.sh
>    ```
>    
>    Si d’aventure ça ne fonctionne plus, ne pas hésiter à effacer le fichier de configuration `.wine64` dans ce répertoire, et relancer pour le recréer.
>    
>    ```bash
>    rm -rf ~/.wine64
>    WINEARCH=win64 WINEPREFIX=~/.wine64 wineboot
>    WINEARCH=win64 WINEPREFIX=~/.wine64 wine /home/jean/Syncthing/DVP/GBDK/bgbw64-emulateur/bgb64.exe # pour vérifier
>    ```

### 1.3 Ressources

* Site [gbdk.org](https://gbdk.org/) [en anglais]
* **La doc de GBDK** le plus important !!! (un fichier `gbdk_manual.pdf` que vous trouverez dans l’archive `gbdk` que vous avez téléchargé) [en anglais]
* Wiki de [gbdev.gg8.se](https://gbdev.gg8.se/wiki/articles/Main_Page) [en anglais]
* [Une doc très complète sur la Gameboy](https://gbdev.io/pandocs/) par la Gameboy Development Community [en anglais]
* En français [une série d’articles sur le blog de FLOZz’](https://blog.flozz.fr/category/gameboy.html) pour expliquer les bases de GBDK, dont une série sur la création d’un casse-brique. Attention, les articles datent de 2018, c’est à dire à une époque où l’intégration avec SDCC (pour la cross-compilation) demandait de rebuild GBDK depuis les sources, ce n’est plus le cas actuellement avec GBDK-2020
* [Playllist Youtube en français par Eric Quaranta / Studio 40A](https://www.youtube.com/watch?v=2qE0U6EE7QI&list=PLUvvCAfoufvA_jswv71Us5Z5CYZmTZi8j) [en français]
* [Playlist Youtube par Gamingmonsters](https://www.youtube.com/watch?v=HIsWR_jLdwo&list=PLeEj4c2zF7PaFv5MPYhNAkBGrkx4iPGJo) [en anglais]
* Le livre [Gameboy Coding Adventure](https://nostarch.com/game-boy-coding-adventure) de [Maximilien Dagois](https://mdagois.github.io/portfolio.html) aux édition No Starch Press. C’est pour apprendre l’assembleur, mais le premier chapitre permet de bien comprendre l’architecture de la console :  [en anglais]

## 2. Installer GBDK

### 2.1 Sous Windows

Après avoir téléchargé la release pour Widows 64 sur le [repo gbdk-2020](https://github.com/gbdk-2020/gbdk-2020/releases), il suffira d’en indiquer le chemin lors de la compilation depuis notre projet. Certains, pour simplifier la gestion des chemins d’accès depuis tous les répertoires et sous-répertoire, le décompressent à la racine de C:/ dans un répertoire appelé `gbdk`.

### 2.2 Sous Linux

Il y a un peu plus d’étape pour faire les choses proprement :

1. Télécharger la dernière release sur le [repo gbdk-2020](https://github.com/gbdk-2020/gbdk-2020/releases), choisir l'archive `.tar.gz` correspondant à Linux. 
2. Décompresser dans `/opt` (ou votre répertoire de choix) : 
	```bash 
	sudo tar -xzf gbdk-linux64.tar.gz -C /opt/ 
	```
3. Ajouter le binaire au PATH dans votre `.bashrc` ou `.zshrc` : 
	```bash 
	export PATH=$PATH:/opt/gbdk/bin
	```
4. Vérifier l'installation : 
	```bash 
	which lcc # lcc n’a pas d’option --version ou --help, le seul vrai test sera de tenter une compilation
	```

5. Pour un émulateur il y a 3 options :

   a. Sous Debian on trouve les dépôt Bookworm l’émulateur `mGBA` qu’on peut donc installer simplement : `sudo apt install mgba-qt`

   b. La référence pour le développement est plutôt [SameBoy](https://sameboy.github.io/) qui offre des fonctionnalités de débogage similaires à ce qu’on peut trouver sur BGB (Windows). Malheureusement il n’est plus dans les dépôts Bookworm, il faut le compiler depuis les sources, c’est assez facile :

      i. Télécharger et  décompresser les sources [sur le dépôt GitHub](https://github.com/LIJI32/SameBoy)

      ii. Installer les dépendances : 
      ```bash
      sudo apt install libsdl2-dev libpng-dev libgdk-pixbuf-2.0-dev libopenal-dev
      ```
   
      iii. Lancer le build :
      ```bash
      sudo make install
      ```

   c. Enfin la dernière option est d’utiliser [BGB](https://bgb.bircd.org/) avec Wine (cf. note ci-dessus). Dans cet atelier on va utiliser BGB sur les deux système pour montrer nos exemples, pour rester homogène.

### 2.3 Test

On va juste créer un fichier avec le code minimal avec include de `gb.h`. 

1. Créer un répertoire (genre  `test`)
2. Créer un fichier `main.c` minimaliste :

	```C
	#include <gb/gb.h>
	#include <stdio.h>
	
	void main(void){
	    printf("Hello world!");
	}
	```

> Ici pour le test on va utiliser la bibliothèque standard `stdio.h` ,  mais c’est une très mauvaise pratique : ses fonctions saturent la mémoire graphique de la Gameboy en écrivant directement les chaînes de caractère dedans, ce qui prend beaucoup de place. On verra une meilleure alternative dans la section suivante.

2. Créer un fichier `make`  pour la compilation.
   **Sous Windows,**  créer un `make.bat` :

	```powershell
	C:\gbdk\bin\lcc -Wa-l -Wl-m -Wl-j -DUSE_SFR_FOR_REG -c -o main.o main.c
	C:\gbdk\bin\lcc -Wa-l -Wl-m -Wl-j -DUSE_SFR_FOR_REG -o main.gb main.o
	```
   > Note : USE_SFR_FOR_REG est un comportement par défaut sur les dernières versions de `lcc` et `sdcc`, on peut dans ce cas l’omettre
   
   Si vous utilisez `git bash` pour Windows, vous pouvez plutôt créer un `Makefile`, inspirez-vous de celui proposé dans la section Linux

​	**Sous Linux,** créer un `Makefile` :
```makefile
LCC = /opt/gbdk/bin/lcc
FLAGS = -Wa-l -Wl-m -Wl-j -DUSE_SFR_FOR_REG

all: main.gb

main.gb: main.o
	$(LCC) $(FLAGS) -o main.gb main.o

main.o: main.c
	$(LCC) $(FLAGS) -c -o main.o main.c

clean:
	rm -f *.o *.gb
```

3. Lancer la compilation avec `./make.bat` (Windows) ou `make` (Linux)

4. Envoyer le fichier `main.gb` à l’émulateur, et il devrait afficher « Hello World! »

<img src="./Images/HelloWorld.png" alt="Capture Hello World" style="zoom:33%;" />

Et si avec la fonction `debug` de bgb on inspecte la VRAM (cf. annexe A pour une description de l’architecture de la Gameboy) , on voit tout de suite la place que prennent juste ces deux mots sur la BG Map : 

<img src="./Images/VRAM-BGmap-saturation.png" alt="Saturation BG-Map" style="zoom:33%;" />



### 2.4 Template de base

Un modèle de base du code minimal pour un jeu sera :

```c
#include <gb/gb.h> // bibli gbdk
#include <stdlib.h> // fonctions utiles en C
#include <hUGEDriver.h> // pour la musique

void main(void){ // fonction principale
    
    while(1) { // boucle de jeu (infinie)  
        wait_vbl_done(); // gère le taux de rafraîchissement (taux par défaut)

        }
    }
}
```



Qu’est-ce donc que cette fonction `wait_vbl_done()` ? 

La Gameboy rafraîchit son écran 60 fois par seconde, et entre chaque frame il existe une courte fenêtre appelée **VBlank** (vertical blank) pendant laquelle le PPU (le processeur graphique) ne dessine pas. C'est le seul moment où il est safe de modifier la VRAM et l'OAM (la table des sprites) sans risquer des artefacts visuels ou des glitches. `wait_vbl_done()` bloque l'exécution jusqu'à ce que cette fenêtre VBlank commence, pour la synchronisation entre l’affichage et l’update de l’état du jeu. Il faut donc appeler cette fonction en début de boucle pour garantir que chaque modification graphique se fera au bon moment, et que le jeu tourne à un rythme stable de 60 FPS.

Voyons justement comment faire ces modifications graphique avec l’affichage de texte puis de sprites.

## 3. Afficher du texte

### 3.1 `<gbdk/console.h>`

Nous avons vu qu’utiliser la bibliothèque standard `stdio.h` pour afficher du texte n’était pas idéal en matière de gestion de mémoire. Nous allons donc voir ce que `GBDK` nous propose de mieux : la bibliothèque `<gbdk/console.h>`.

> Attention, dans les anciennes versions de GBDK, le *header* est dans le répertoire  `gb` : `<gb/console.h>` .

Cette bibliothèque permet d’utiliser le mode texte dont dispose la Gameboy, qui consiste en un écran divisé en 20×18 caractères, chacun repéré par des coordonnées :

* le premier caractère en haut à gauche de l’écran a pour coordonnées (0, 0)
* le dernier caractère en bas à droite de l’écran a pour coordonnées (19, 17)

La bibliothèque `<gbdk/console.h>` met à disposition les fonctions suivantes :

* `void gotoxy(UINT8 x, UINT8 y)` pour positionner le curseur aux coordonnées (x, y)
* `UINT8 posx(void)` pour obtenir la coordonnée x du curseur
* `UINT8 posy(void)` pour obtenir la coordonnée y du curseur
* `void setchar(char c)` pour afficher le caractère `c` à la position du curseur

Enfin `<gbdk/console.h>` a un effet sur la fonction `printf()` : `console.h` utilise `printf()` en interne, mais en gérant proprement le positionnement sans saturer la VRAM. Il faut donc inclure `<stdio.h>`.

* `printf()` est une fonction polyvalente, qui permet de formater une chaîne avec des variables (avec `%d`, `%s`, …) et avance le curseur automatiquement. On l’utilise dès qu’on veut afficher du texte dynamique :

  ```c
  gotoxy(0, 0);
  printf("Score: %d", score);  // affiche une valeur qui évolue au cours du jeu
  ```

* `setchar()` est une fonction bas niveau qui affiche un seul caractère à la position du curseur, sans déplacer le curseur. Elle permet donc :

  * de modifier l’affichage d’un caractère à la volée sans réécrire la chaîne complète

  * de ne pas prendre autant de cycles CPU que la fonction `printf()`

    ```c
    // Exemple : barre de vie avec setchar()
    void afficher_vie(UINT8 vie) {
        for (UINT8 i = 0; i < 10; i++) {
            gotoxy(i, 0);
            setchar(i < vie ? '#' : '.');
        }
    }
    ```

### 3.2 Exemples

#### 3.2.1 Exemple a : démo de toutes les fonctions de `console.h`

```c
#include <gb/gb.h>
#include <gbdk/console.h>
#include <stdio.h>

void main(void) {

    DISPLAY_ON;

    // Afficher un message en haut à gauche
    gotoxy(10, 10);
    printf("Bonjour GameBoy!");

    // Afficher la position actuelle du curseur
    UINT8 x = posx();
    UINT8 y = posy();
    gotoxy(0, 2);
    printf("Curseur: %d,%d", x, y);

    // Afficher un caractère seul au centre de l'écran
    gotoxy(9, 8);
    setchar('*');

    // Afficher un message en bas de l'écran
    gotoxy(0, 17);
    printf("Fin de l'ecran");

    while(1) {
        wait_vbl_done();
    }
}
```



![Capture texte exemple 1a](./Images/Texte-1a.png)

#### 3.2.2 Exemple b : afficher du texte caractère par caractère

```c
#include <gb/gb.h>
#include <gbdk/console.h>
#include <stdio.h>

void afficher_texte_lent(UINT8 x, UINT8 y, const char *texte) {
    UINT8 i = 0;
    while (texte[i] != '\0') {
        gotoxy(x + i, y);
        setchar(texte[i]);
        i++;
        // attendre quelques frames pour l'effet machine à écrire
        delay(80);
    }
}

void main(void) {

    DISPLAY_ON;

    afficher_texte_lent(0, 4, "Bienvenue aventurier");

    while(1) {
        wait_vbl_done();
    }
}
```

![Capture exemple texte b](./Images/Texte-1b.png)

Il ne reste plus qu’à voir comment synchroniser un son avec l’apparition de chaque caractère !

> Nous avons ici utilisé une fonction GBDK, `delay()` , qui attend un nombre de millisecondes. Une autre manière de faire est de compter des VBlanks plutôt qu'utiliser `delay()`, ce qui permet un contrôle plus précis calé sur le rafraîchissement écran, ce qui est bien plus propre dans une game loop. Le code de `afficher_texte_lent()` devient alors :
>
> ```c
> void afficher_texte_lent(UINT8 x, UINT8 y, const char *texte) {
>     UINT8 i = 0;
>     UINT8 frames = 0;
>     UINT8 delay = 6;  // 1 caractère toutes les 6 frames (~10 caractères/seconde)
> 
>     while (texte[i] != '\0') {
>         wait_vbl_done();
>         frames++;
> 
>         if (frames >= delay) {
>             gotoxy(x + i, y);
>             setchar(texte[i]);
>             i++;
>             frames = 0;
>         }
>     }
> }
> ```
>
> On voit ici comment compter les frames avec `wait_vbl_done()`, et on n’affiche un nouveau caractère que quand le compteur de *frames* atteint le plafond `delay` . À 60 images / secondes :
>
> - `delay = 2` => 30 caractères/s. (très rapide)
> - `delay = 6` => 10 caractères/s. (vitesse « normale »)
> - `delay = 12` => 5 caractères/s. (vitesse lente)

## 4. Afficher des sprites

Dessinons un sprite avec `gbtd`, et exportons-le en fichier « gbdk C files » `.c` (p. ex. `sprite.c`) :



<img src="./Images/GBTD01-creation.png" alt="Création sprite dans GBTD" style="zoom:33%;" />

<img src="./Images/GBTD02-export.png" alt="Export sprite GBTD" style="zoom:33%;" />

<img src="./Images/GBTD03-export2.png" alt="Export image dans GBTD suite" style="zoom:33%;" />

Vous pouvez aussi, si vous le souhaiter, modifier le Label.

On devrait voir apparaître deux fichiers dans notre répertoire : `Sprite.h` et `Sprite.c`.

On pourra alors inclure le fichiers contenant les sprites (dans notre cas, 1 seul sprite) avec `#include "Sprite.h"`. Et ne pas oublier de modifier le `make.bat` où l’on ajoute la mention à `Sprite.c`. On peut d’ailleurs le réécrire de manière un peu plus structurée :

```Powershell
@echo off
set LCC=C:\gbdk-win64\gbdk\bin\lcc
set FLAGS=-Wa-l -Wl-m -Wl-j -DUSE_SFR_FOR_REG

%LCC% %FLAGS% -c -o main.o main.c
%LCC% %FLAGS% -c -o Sprite.o Sprite.c
%LCC% %FLAGS% -o main.gb main.o Sprite.o
```

> Note : sous Windows, si on a installé `git bash` il n’est pas idiot de l’utiliser et de créer par la même occasion un Makefile (qui, chemins mis à part, sera très proche du Makefile sous Linux). Néanmoins pour des petits projets `make.bat` est amplement suffisant.

La fonction qu’on va utiliser pour charger l’ensemble des tuiles de notre fichier `Sprite.c` sera `set_sprite_data()`. On le fait avant de rentrer dans la boucle de jeu :

```c
#include <gb/gb.h>
#include <stdlib.h>
#include "Sprite.h" // parfois il faut mettre le chemin absolu complet : "C:\…\Sprite.h"

void main(void){
    
    set_sprite_data(0, 1,TileLabel); // arguments : numéro de tuile, nombre de tuile et enfin le label
        					// (on peut retrouver le label dans Sprite.c, qui est le nom de l’array 									// contenant les data)
        
    while(1) {
        wait_vbl_done();
        
    }
}

```

On a chargé toutes les tuiles. Mais il faut encore affecter les tuiles à notre sprite. Cela se fait grâce à la fonction `set_sprite_tiles()` qui prend deux arguments : le numéro qu’on affecte au sprite pour l’identifier, et quelle tuile lui est affectée. Ici ce sera notre premier sprite, auquel on affectera le n° 0 donc, mais on peut mettre le numéro que l’on veut en réalité (en faisant attention que le nombre total de sprite que la Gameboy peut gérer est de 40, on ne peut avoir un numéro >40), et on lui affecte la tuile n°0 de la collection qu’on a chargé. On aura donc :

```c
set_sprite_data(0, 1, TileLabel);
set_sprite_tile(0, 0); // on affecte la tuile n°0 au premier sprite (n°0 aussi)
```

> La Gameboy dispose d’une mémoire réservée, l’ OAM (cf. annexe A sur l’architecture de la Gameboy) qui est en fait une table avec 40 entrées qui correspondent directement au numéro du sprite. Cette table stocke différentes informations sur les sprites. C’est pour cela que pour pas trop alourdir on parlera ici « d’index OAM » plutôt que « numéro ou index dans la liste de sprite ».

Ensuite pour placer notre sprite sur l’écran, on utilise la fonction `move_sprite()` à laquelle il faut indiquer l’index OAM concerné, et la position en largeur et en hauteur (sachant que l’écran de la Gameboy fait 160x144).

```c
set_sprite_data(0, 1, TileLabel);
set_sprite_tile(0, 0);
move_sprite(0, 80, 72); // affiche le sprite n°0 au centre de l’écran
```

Enfin, il faut activer « l’allumage » des pixels avec des flags : `DISPLAY_ON` et `SHOW_PIXELS`. Notre bloc complet d’initialisation des sprites et graphisme est donc : 

```c
set_sprite_data(0, 1, TileLabel);
set_sprite_tile(0, 0);
move_sprite(0, 80, 72);
DISPLAY_ON;		// active l’affichage
SHOW_PIXELS;
```

## 5. Contrôler le déplacement des sprites

Dans cette section on va d’une part voir comment déplacer un sprite à l’écran, mais aussi voir comment on contrôle ce déplacement avec les boutons et croix directionnelle de la Gameboy.

### 5.1 Variables

Les coordonnées de notre sprite seront donc mis à jour en fonction des actions des contrôles de la Gameboy, il va nous falloir des variables. Les positions sont l’écran étant des entiers, on va utiliser le type `UINT8` (entier non-signé sur 8 bits) dont la valeur va de 0 à 255 :

```C
void main(void) { 
    UINT8 posX = 80;
	UINT8 posY = 72;	

	// …
	// et on modifie la commande move_sprite() en fonction
	move_sprite(0, posX, posY);
```

Pour faire bouger notre sprite, on peut simplement mettre à jour la position de notre sprite dans la boucle `while` et l’afficher avec la fonction `move_sprite()`:

```C
while(1) { 
    posX += 1;
	posY +=1;
	move_sprite(0, posX, posY);
    
    //…
```

Le sprite devrait alors se déplacer en diagonale. Vous remarquerez qu’il boucle : il disparaît en bas à gauche et réapparait après un certain temps en haut à droite. En réalité les variables (de type `UINT8`) seront incrémentées et quand elle vont dépasser 255 elles vont reboucler à 0. Comme l’écran de la Gameboy fait 160×144, dès que la position dépasse 160, il faut attendre le temps qu’elle soit incrémentée jusqu’à 255 puis 0 pour faire réapparaître le sprite à l’écran.

### 5.2 Contrôles

La fonction qui nous permet de détecter les appuis sur les contrôles de la Gameboy est la fonction `joypad()` . La logique est classique : on va stocker la valeur retournée par la fonction dans une variable `keys`, et ensuite on va la comparer à des constantes déjà définie pour identifier quelle touche a été enfoncée. Les constatntes sont  `J_A`, `J_B`, `J_START`, `J_SELECT` pour les boutons et `J_UP`, `J_DOWN`, `J_LEFT`  et `J_RIGHT` pour la direction.

Voilà le bout de code pour tester l’appui sur haut et la mise à jour de la position correspondante (on se rappelle que par convention l’axe des y est orienté vers le bas) :

```C
UINT8 keys = joypad();

if (keys & J_UP) posY--;
```

Vous pouvez facilement en déduire comment déplacer le sprite selon les directions entrées à la croix multidirectionnelle. Essayez par vous-même.

On peut aussi ajouter le fameux « *reset combo* » de la Gameboy (appuyer simultanément sur tous les boutons déclenchait un reset) en fin de boucle : appuyer sur les 4 boutons appellera la fonction `reset()`.

Voilà le code complet en cette fin de section :

```c
#include <gb/gb.h>
#include <stdlib.h>
#include "Sprite.h"

void main(void) {

    // initialisation du jeu
    UINT8 posX = 80;
    UINT8 posY = 72;

    set_sprite_data(0, 1, TileLabel);
    set_sprite_tile(0, 0);

    DISPLAY_ON;
    SHOW_SPRITES;

    // boucle de jeu
    while(1){
    	wait_vbl_done();

		UINT8 keys = joypad();

		if (keys & J_UP)    posY--;
		if (keys & J_DOWN)  posY++;
		if (keys & J_LEFT)  posX--;
		if (keys & J_RIGHT) posX++;

        move_sprite(0, posX, posY);
		
        // reset combo
		if ((keys & J_A) && (keys & J_B) && (keys & J_START) && (keys & J_SELECT)){
    		reset();
		}
    }
}
```

### 5.4 D’autres contrôles

Nous avons vu que la fonction `joypad()` permet de détecter l’appui sur un bouton. GBDK propose deux autres fonctions :

- `waitpad()`
- `waitpadup()`

La différence entre ces fonctions et la fonction `joypad()` est que ces fonctions « *wait* » bloquent l’exécution du jeu 

- tant que les boutons désignés n’ont pas été pressés pour `waitpad()`
  Par exemple `waitpad(J_A)` va attendre l’appui sur le bouton A
- tant tous les boutons n’ont pas été relâchés pour`waitpadup()` . 
  C’est une fonction nécessaire pour s’assurer d’un « reset/relâchement » des boutons quand on appelle `waitpad()` plusieurs fois à la suite par exemple.

C’est pratique par exemple pour les écrans de menu, mettre le jeu en pause, etc.

> On peut définir plusieurs boutons pour `waitpad()` qu’on devra indiquer sous la forme d’une combinaison logique. Si par exemple on veut débloquer un menu en appuyant sur A ou B, on écrira simplement `waitpad( J_A | J_B)`.
>
> `waitpad()` retourne une valeur qui indique quels boutons ont été pressés. On ne peut pas interpréter directement cette valeur, il faut la traiter par un masque correspondant au bouton recherché, par exemple si on veut savoir si c’est A qui a été pressé il faudra écrire : 
>
> ```c
> key = waitpad(J_A | J_B);
> if (key & J_A) {
>     // c’est A qui a été pressé
> }

## 6. Les sprites (mais des gros cette fois)

Il y a quelque chose d’assez spécifique sur les sprites Gameboy que nous avons passé sous silence jusqu’ici : nos 40 sprites sont limités à une taille de 8×8 ou 8×16. C’est petit, surtout sur un écran de Gameboy. Comment afficher des sprites plus grands ?

### 6.1 Metasprites

On va simplement assembler plusieurs petits sprites pour former un spirte plus gros, ce que l’on appelle un *meta-sprite*. Typiquement, 4 tuiles de 8×8 vont former un meta-sprite 16×16. Commençons donc à créer un sprite 16×16 dans `gbtd`, d’abord en réglant la taille de la grille à 16×16 (`View => Tile Size => 16×16`) :

![Capture dbtd grille 16×16](./Images/Capture-16x16.png)

On dessine notre sprite sur la grille 16×16, et quand on a finit, on refait `View => Tile Size => 8×8`, et notre sprite sera découpé en 4 tuiles 8×8 :

![Capture visage gbtd 16×16](./Images/Visage-16x16.png)

![Capture sprite gbtd 8×8](./Images/Visage-16x16-8x8.png)

On voit sur la capture d’écran ci-dessus que le sprite 16×16 a été « éclaté » en quatre sprites / tiles 8×8 (encadré en rouge). 

Enfin on exporte la *spritesheet* :

![Capture export gros sprites](./Images/Export-GrosSprites.png) 

> Attention, j’ai renommé dans cet exemple la *spritesheet* `BigSprite`. Faire aussi attention à la position des tuiles dans la liste (0 à 3 dans mon exemple).

Si on reprend le code précédent pour afficher le sprite :

```c
#include <gb/gb.h>
#include <stdlib.h>
#include "Sprite.h"

void main(void) {

    // initialisation du jeu
    UINT8 posX = 80;
    UINT8 posY = 72;

    set_sprite_data(0, 1, BigSprite); // attention j’ai changé le nom de la spritesheet
    set_sprite_tile(0, 0); // vérifier le numéro du sprite dans la liste exportée

    DISPLAY_ON;
    SHOW_SPRITES;

    // boucle de jeu
    while(1){
    	wait_vbl_done();

		UINT8 keys = joypad();

		if (keys & J_UP)    posY--;
		if (keys & J_DOWN)  posY++;
		if (keys & J_LEFT)  posX--;
		if (keys & J_RIGHT) posX++;

        move_sprite(0, posX, posY);
		
        // reset combo
		if ((keys & J_A) && (keys & J_B) && (keys & J_START) && (keys & J_SELECT)){
    		reset();
		}
    }
}
```

On se retrouve avec un sprite incomplet (seulement la partie en haut gauche, à la position 0 dans la liste) :

![Capture gros sprite partiel](./Images/GrosSprite-incomplet.png)



Le problème vient peut-être de cette ligne :

```c
    set_sprite_data(0, 1, BigSprite);
```

En effet si sous BGB on fait « clic droit => Other => VRAM Viewer on peut avoir un aperçu de la VRAM, avec notre tuile à la première position (je l’ai cernée de rouge)

![Contenue VRAM 4 tuiles](./Images/VRAM-1tuile.png)

Où l’on ne charge qu’une tuile. Remplaçons-la par :

```c
set_sprite_data(0, 4, BigSprite);
```

![Capture gros sprite partiel 2](./Images/GrosSprite-incomplet2.png)

Ça n’a pas l’air de changer grand chose, mais si on inspecte la VRAM cette fois, on constate que les 4 tuiles y figurent bien cette fois :

![Contenu VRAM 4 tuiles](./Images/VRAM-4tuiles.png)

Mais encore faut-il que notre programme indique comment les afficher, pour le moment on n’a chargé que les tuiles en VRAM. En fait notre gros sprite sera composé de 4 sprites plus petits. Il va falloir :

* charger ces 4 sprites
* les afficher et les déplacer de manière coordonnées pour donner l’impression qu’il n‘y a qu’un seul sprite

Chargeons les sprites. Auparavant il faut bien visualiser dans quel ordre notre liste de sprite est constituée et quels sont les numéro qu’on va leur donner (leur index dans la liste). Pour cela il faut regarder quel numéro leur est affecté dans gbtd. Ce schéma va nous aider :

![Schéma découpe gros sprite](./Images/GrosSprite-decoupe.png)

On a donc :

* sprite 0 : haut/gauche
* sprite 1 : bas/gauche
* sprite 2 : haut/droit
* sprite 3 : bas/droit

```C
set_sprite_data(0, 4, BigSprite); // On charge les 4 tuile en VRAM en commençant à la position 0
set_sprite_tile(0, 0); // on affecte la tuile à la position 0 au sprite à l’index 0 dans la liste des sprites
set_sprite_tile(1, 1); // on affecte la tuile à la position 1 au sprite à l’index 1 dans la liste des sprites
set_sprite_tile(2, 2); // on affecte la tuile à la position 2 au sprite à l’index 2 dans la liste des sprites
set_sprite_tile(3, 3); // on affecte la tuile à la position 3 au sprite à l’index 3 dans la liste des sprites
```

> **Attention** de ne pas confondre la position de la tuile et la position du sprite dans la liste, ici on a une correspondance exacte entre ces index, mais ces valeurs peuvent être différentes (p. ex. la tuile 5 pour le sprite 0)

Maintenant que les tuiles sont chargées et affectées à des sprites, il ne reste plus qu’à indiquer où les afficher les déplacer :

```c
move_sprite(0, posX, posY); // on affiche/déplace le sprite 0 à la position X,Y
move_sprite(1, posX, posY+8); // on affiche/déplace le sprite 1 avec un offset +0 +8
move_sprite(2, posX+8, posY); // on affiche/déplace le sprite 2 avec un offset +8 +0
move_sprite(3, posX+8, posY+8); // on affiche/déplace le sprite 3 avec un offset +8 +8
```

> * On peut bien sûr faire un `#define OFFSET` pour alléger l’écriture
> * Limitations : pas plus de 40 sprites simultanés, et pas plus de 10 sprites sur une ligne (sinon ça clignote)

Voilà le code complet :

```c
#include <gb/gb.h>
#include <stdlib.h>
#include "Sprite.h"

#define OFFSET	8

void main(void) {

    // initialisation du jeu
    UINT8 posX = 80;
    UINT8 posY = 72;

    set_sprite_data(0, 4, BigSprite); 
    set_sprite_tile(0, 0);
	set_sprite_tile(1, 1);
	set_sprite_tile(2, 2);
	set_sprite_tile(3, 3);

    DISPLAY_ON;
    SHOW_SPRITES;

    // boucle de jeu
    while(1){
    	wait_vbl_done();

		UINT8 keys = joypad();

		if (keys & J_UP)    posY--;
		if (keys & J_DOWN)  posY++;
		if (keys & J_LEFT)  posX--;
		if (keys & J_RIGHT) posX++;

        move_sprite(0, posX, posY);
        move_sprite(1, posX, posY+OFFSET);
		move_sprite(2, posX+OFFSET, posY);
		move_sprite(3, posX+OFFSET, posY+OFFSET);
		
        // reset combo
		if ((keys & J_A) && (keys & J_B) && (keys & J_START) && (keys & J_SELECT)){
    		reset();
		}
    }
}
```

### 6.2 Tableau d’offset

Tout bon programmeur jugera immédiatement que répéter 4 fois un appel à la fonction `move_sprite()`est inadmissible. On peut très bien définir pour chaque sprite composé qu’on crée une table d’offset qu’on pourra parcourir avec une boucle pour déplacer tous les sous-sprites :

```c
#define OFFSET 8

// offsets X et Y pour chaque sous-sprite
const UINT8 offsets[4][2] = {
    {0,      0     },  // sprite 0 : haut/gauche
    {0,      OFFSET},  // sprite 1 : bas/gauche
    {OFFSET, 0     },  // sprite 2 : haut/droit
    {OFFSET, OFFSET}   // sprite 3 : bas/droit
};

//…

// dans la boucle while, pour remplacer les 4 appels à move_sprite() :
for (UINT8 i = 0; i < 4; i++) {
    move_sprite(i, posX + offsets[i][0], posY + offsets[i][1]);
}
```

C’est une approche bien plus professionnelle, mais en réalité, GBDK propose directement des fonctions qui permettent de gérer ces sprites composés que l’on  va appeler *metasprites*. 

### 6.3 Le *header* `gbdk/metasprites.h`

Maintenant que nous avons compris le principe de gestions des « gros sprites composés » ou metasprites, nous pouvons passer en revue une série de fonctions spécialement dédiées à la gestion de ces metasprites dans GBDK.

#### 6.3.1 Définition des metasprites avec `metasprite_t`

On va commencer par définir ces metasprites. Cela se fait grâce à une table qui décrit la composition d’un metasprite grâce à des `struct` qui contiennent :

* les offsets `dy` et `dx` 

  > **Attention**, deux gros pièges :
  >
  > *  c’est contre-intuitif, mais **dy vient en premier** (première colonne), puis `dx` (seconde colonne)
  > * les offsets ne sont plus par rapport au premier sprite, mais au sprite précédent

* offset `dtile`  relatif à la tuile de base/d’origine

* un drapeau `props` qui indique certaines propriétés sur lesquelles nous reviendront

* enfin il est impératif d’indiquer qu’on arrive au terme de la définition du metasprite avec `{metasprite_end}` sous peine d’un comportement indéfini.

```c
#include <gb/gb.h>
#include <gbdk/metasprites.h>
#include "Sprite.h"

#define OFFSET	8

// Définition du metasprite 16x16 composé de 4 tuiles 8x8
// FORMAT : dy, dx, dtile, props
const metasprite_t MonSprite[] = {
    {0,    	  0,      0, 0},  // haut/gauche  : position de base, pas d’offset
    {OFFSET,  0,      1, 0},  // bas/gauche   : avancer selon la verticale (bas) par rapport au précédent, reste à gauche
    {-OFFSET, OFFSET, 2, 0},  // haut/droite  : reculer selon la verticale (haut), avancer selon l’horizontale (droite)
    {OFFSET,  0,      3, 0},  // bas/droite   : avancer selon la verticale (bas), reste à droite
    {metasprite_end}          // terminateur obligatoire
};
```

#### 6.3.2 `move_metasprite_ex()`

Pour afficher/déplacer un metasprite on va utiliser un seul appel à une fonction `move_metasprite_ex(metasprite, base_tile, base_prop, base_sprite, x, y);)` dont voici le détail des arguments :

* `metasprite` : le tableau de structs (définition du metasprite)
* `base_tile` : 1ère tuile du metasprite en VRAM (origine)
* `base_prop` : flag de propriétés du sprite de base
* `base_sprite` : index OAM du premier sprite du metasprite (origine)

> La fonction `move_meta_sprite_ex()` a remplacée la fonction originale `move_metasprite()` qui avait un argument de moins (pas de `base_prop`)

On se retrouve donc avec le code complet plus léger suivant :

```c
#include <gb/gb.h>
#include <gbdk/metasprites.h>
#include "Sprite.h"

#define OFFSET	8

const metasprite_t MonSprite[] = {
    {0,       0,      0, 0},  // haut/gauche : position de base
    {OFFSET,  0,      1, 0},  // bas/gauche  : +8Y par rapport au précédent
    {-OFFSET, OFFSET, 2, 0},  // haut/droit  : -8Y +8X par rapport au précédent
    {OFFSET,  0,      3, 0},  // bas/droit   : +8Y par rapport au précédent
    {metasprite_end}
};

void main(void) {

    UINT8 posX = 80;
    UINT8 posY = 72;

    set_sprite_data(0, 4, BigSprite);
    DISPLAY_ON;
    SHOW_SPRITES;

    while(1) {
        wait_vbl_done();

        UINT8 keys = joypad();

        if (keys & J_UP)    posY--;
        if (keys & J_DOWN)  posY++;
        if (keys & J_LEFT)  posX--;
        if (keys & J_RIGHT) posX++;

        // un seul appel remplace les 4 move_sprite()
        move_metasprite_ex(MonSprite, 0, 0, 0, posX, posY);

        if ((keys & J_A) && (keys & J_B) && (keys & J_START) && (keys & J_SELECT)){
            reset();
        }
    }
}
```

#### 6.3.3 Autres fonctions

GBDK propose quatre fonctions pour déplacer un metasprite : 

* `move_metasprite_ex()` (la version moderne)
* `move_metasprite_flipx()` pour un miroir horizontal
* `move_metasprite_flipy()` pour un miroir vertical 
* `move_metasprite_flipxy()` pour les deux à la fois
  Ces variantes sont très utiles pour les animations de personnage : un seul sprite suffit alors pour les dessins orientés  vers la gauche et vers la droite. Ce sont des version moderne des fonctions `move_metasprite_vflip()`, `move_metasprite_hflip()` et `move_metasprite_hvflip()` qui sont encore présente pour la rétrocompatibilité du code.
* `hide_metasprite()` pour cacher un sprite
* `hide_sprites_range()` pour chacher des sprites selon un intervalle d’index OAM

### 6.4 Les modes 8×8 et 8×16

En réalité la Gameboy dispose de deux modes pour la taille des sprites. Jusqu’ici nous avons manipulé des sprites 8×8, mais nous avions évoqué la possibilité d’avoir des sprites de taille 8×16. Ça n’a rien à voir avec les metasprites : il s’agit d’un mode alternatif de gestion des sprites, où chaque sprite prend deux tuiles empilées verticalement.

En mode 8×16, une seule entrée OAM affiche automatiquement deux tuiles d’un coup (la tuile N en haut, la tuile N+1 en bas). Ça permet d'économiser des entrées OAM pour des personnages plus grands.

Pour activer ce mode :

```c
SPRITES_8x16;  // active le mode 8×16
// ou
SPRITES_8x8;   // revient au mode 8×8 (défaut)
```

**Attention** ce mode a des contraintes :

- c'est un réglage **global** : tous les sprites passent en 8×16, on ne peut pas mixer les deux tailles
- les paires de tuiles sont toujours gérées comme un tout : si on assigne la tuile 2 à un sprite, il affiche automatiquement les tuiles 2 et 3, tout le temps
- le flip vertical en mode 8×16 retourne aussi l'ordre des deux tuiles, on n’a pas de contrôle fin, mais ce peut être très utile pour les animations

En pratique, pour des sprites 16×16 ou plus grands, la technique du metasprite reste plus flexible que le mode 8×16, ce dernier est surtout utile pour des personnages étroits type platformer (on voit bien ce que ça peut donner avec Mario). 

## 7. Les collisions

Il n‘y a pas grand chose de particulier à expliquer en matière de collision, si ce n’est les techniques communes de programmation pour gérer ces évènements.  La seule chose spécifique à la Gameboy concerne les collisions avec les bords de l’écran est la différence de taille entre l’étendu de la mémoire vidéo (VRAM) et la zone réellement affichable à l’écran.

### 7.1 Collision avec les bords de l’écran

L’écran LCD est une matrice de dimension 160 × 144 pixels, et la VRAM couvre une surface de 256 × 256 (BG Map), mais les sprites ont un espace d’adressage plus limité de 168 × 160 plus grand que la matrice LCD. Plus précisément, il y a :

* une bande de 8 pixels de large cachée à gauche de l’écran (un pixel activé dans la VRAM dans cette bande n’apparaîtra pas à l’écran)
* une bande de 16 pixels de haut cachée en haut de l’écran

Ainsi le pixel de coordonnée (0, 0) n’apparaît pas à l’écran, et le premier pixel en haut à gauche de l’écran a pour coordonnées (8, 16) avec un offset de 8 pixels à gauche et 16 pixels en haut. Voici un schéma qui permet de mieux visualiser :

![Schema écran LCD vs VRAM](./Images/Ecran-vs-VRAM.png)

Ces zones permettent d’une part de faire apparaître progressivement des sprites depuis la gauche et le haut de l’écran, mais aussi de les cacher tout en les maintenant en mémoire vidéo pour un coup minimum (sans faire appel à des instructions spécifiques ou complexes).

Il faut également pour programmer les collisions avec le bord de l’écran la taille du sprite complet (dans le cas d’un metasprite), le point d’origine du sprite étant toujours le coin haut/gauche de la tuile de base (premier sous-sprite). C’est une bonne pratique de définir des constantes correspondantes ou des directives  `#define` :

```c
#include <gb/gb.h>
#include <gbdk/metasprites.h>
#include "Sprite.h"

#define SPRITE_OFFSET	8
#define SPRITE_SIZE 	16
#define SCREEN_YOFFSET	16
#define SCREEN_XOFFSET	8
#define SCREEN_WIDTH	160
#define SCREEN_HEIGHT	144

#define X_MAX  (UINT8)(SCREEN_WIDTH + SCREEN_XOFFSET - SPRITE_SIZE)   // 152
#define Y_MAX  (UINT8)(SCREEN_HEIGHT + SCREEN_YOFFSET - SPRITE_SIZE)  // 144

const metasprite_t MonSprite[] = {
    {0,       0,      0, 0},  // haut/gauche : position de base
    {SPRITE_OFFSET,  0,      1, 0},  // bas/gauche  : +8Y par rapport au précédent
    {-SPRITE_OFFSET, SPRITE_OFFSET, 2, 0},  // haut/droit  : -8Y +8X par rapport au précédent
    {SPRITE_OFFSET,  0,      3, 0},  // bas/droit   : +8Y par rapport au précédent
    {metasprite_end}
};

void main(void) {

    UINT8 posX = 80;
    UINT8 posY = 72;

    set_sprite_data(0, 4, BigSprite);
    DISPLAY_ON;
    SHOW_SPRITES;

    while(1) {
        wait_vbl_done();

        UINT8 keys = joypad();

        if (keys & J_UP){
            if (posY > SCREEN_YOFFSET){
            posY--;
        } else {
            posY = SCREEN_YOFFSET; 
            }
        }
        if (keys & J_DOWN){
            if (posY < Y_MAX){
            	posY++;    
            } else {
                posY = Y_MAX;
            }
        }
        if (keys & J_LEFT){
            if (posX > SCREEN_XOFFSET){
                posX--;
            } else {
                posX = SCREEN_XOFFSET;
            }
        }  
        if (keys & J_RIGHT){
            if (posX < X_MAX) {
                posX++;
            } else {
                posX = X_MAX;
            }
        } 
        
        // un seul appel remplace les 4 move_sprite()
        move_metasprite_ex(MonSprite, 0, 0, 0, posX, posY);

        if ((keys & J_A) && (keys & J_B) && (keys & J_START) && (keys & J_SELECT)){
            reset();
        }
    }
}
```

> Techniquement on pourrait remplacer les  if / else par des opérateurs ternaires, par exemple : 
> ```c
> if (keys & J_RIGHT){
>     posX = (posX < X_MAX) ? posX + 1 : X_MAX;
> }
> ```
>
> Mais personnellement je n’aime pas cette façon d’écrire que je trouve pas toujours lisible, mais ça se discute dans ce cas

### 7.2 Collision entre sprites

La Gameboy ayant de faible ressources, nous allons utiliser des méthodes de détection de collision économiques en calculs. Il y a essentiellement deux méthodes qui font le job : 

- la méthode AABB qui permet de détecter si deux rectangles orientés de la même manières (bords parallèles) se recouvrent en testant juste 4 conditions. C’est parfait dans notre cas vu que l‘affichage de la Gameboy est constitués de tuiles positionnées selon la même orientation sur une grille.
- la méthode des « hot spots », guère plus complexe : on regarde si des pixels particuliers de notre sprite (par exemple les coins, le milieu, les angles saillants… la pertinence dépend de la forme du sprite) entrent en contact avec ou pénètrent des tuiles d’autres sprites. Nous utilisons cette technique dans la section 8.6 ci-dessous. C’est une technique à utiliser si la forme de nos sprites n’est pas rectangulaire ou si les sprites sont plus petits que la taille minimum de 8×8 pixels fixée par le GPU pour les sprites hardware (dans ce cas on affiche un sprite 8×8 mais avec des pixels transparents à l’extérieur et des des hot spots à l’intérieur pour simuler une taille plus petite). Ça va être typiquement le cas pour des projectiles, etc.

#### 7.2.1 Méthode AABB 

AABB est une abréviation (acronyme) pour « *Axis-Aligned Bounding Box* ». Ce nom désigne le fait que cette technique s’applique à des rectangles alignés avec les axes (dont les côtés leurs sont parallèles), en sélectionnant des rectangles qui englobent les sprites. Ces deux points correspondent parfaitement à la manière dont sont mis en œuvre les sprites sur Gameboy.

Des schémas nous aiderons à comprendre la logique derrière cette méthode, car elle est un peu complexe à exprimer par écrit, alors que visuellement elle est assez facile à appréhender :

![Schéma 1 collision AABB axe X](./Images/Collision-AABB-1.png)

Imaginons deux sprites représentés par des rectangles A et R. Si A se dirige vers R par la gauche :

+ tant que A et R ne sont pas en contact (c’est-à-dire qu’ils ne se chevauchent pas), on constate que tous les sommets de A ont une position X inférieure à la position X des sommets les plus à gauche de R

+ dès que la position X des sommets à droite de A est *supérieure* à la position X des sommets à gauche de R **et** tant que la position X des sommets à gauche de A est *inférieure* à la positions X des sommets à droite de R, il y a chevauchement, donc collision. Dès que la position X des sommets à gauche de A devient *supérieure* à la position X des sommets à droite de R, cela signifie que A se retrouve à droite de R. 
  On peut tenir le même raisonnement, mais en « miroir » si A se dirige vers R par la droite.

+ Il  a une petite subtilité : ce que l’on vient de dire n’est valide que si l’on prend en compte une condition similaire selon l’axe des Y :

  ![Schéma 3 collision AABB axe Y](./Images/Collision-AABB-2.png)

  Si A est complètement au dessus ou au dessous de R, les positions X peuvent se chevaucher, il n‘y aura pas collision pour autant. Si on regarde le schéma ci-dessus, il faut aussi que la position Y des sommets les plus « hauts » de A soit supérieure à la position Y des sommets les plus « bas » de R (n’oubliez pas que l’axe des Y pointe vers le bas dans l’affichage des jeux vidéos, d’où les guillemets), alors que les sommets les plus « bas » de A restent inférieurs aux sommets les plus « hauts » de R. C’est, ici aussi, la même chose en miroir si A est « au dessus » de R.

  On vient de formuler 4 conditions, respectivement 2 selon chaque axe, pour détecter une collision, qu’il faut adapter « en miroir » en fonction de la position relative des deux sprites (à droite, à gauche, au dessus, en dessous). Vous pouvez vérifier cela en refaisant le raisonnement sur le schéma suivant, qui présente les 4 cas de figure avec 4 rectangles A, B, C et D :

  ![Schéma 3 collision AABB](./Images/Collision-AABB-3.png)

  

  En fait on peut mathématiquement exprimer ces conditions de manière plus simple sans avoir à faire de telles adaptations. Quand on dit « à droite »,  « à gauche », « en haut » ou « en bas », mathématiquement  on peut exprimer ces positions relatives avec les fonctions minimum et maximum et les opérateurs de comparaison (cf. schéma ci-dessous) :

  - xMinA ≤ xMaxB (côté gauche de A à gauche du côté droit de B, à l’inverse si XMinA > xMaxB ça veut dire que A est complètement à droite de B)

  - xMaxA ≥ xMinB (côté droit de A à droite du côté gauche de B, à l’inverse si xMaxA < xMinB ça veut dire que A est complètement à gauche de B)

  - yMinA ≤ yMaxB (côté du bas de A en dessous du côté du haut de B, à l’inverse si yMinA > yMaxB ça veut dire que A est complètement au dessus de B)

  - yMaxA ≥ yMinB (côté du haut de A au dessus du côté du bas de B, à l’inverse si yMaxA < yMinB ça veut dire que A est complètement au dessous de B)

    > J’ai rajouté ci-dessus les conditions pour déterminer si A est complètement à gauche, à droite, au dessus et en dessous de R car cette méthode est pour certains (en tout cas c’est le cas pour moi) plus facile à comprendre si on raisonne par l’absurde : si le rectangle n’est ni à gauche, ni à droite, etc. de R, alors c’est qu’il y a collision entre A et R. C’est une autre manière d’interpréter ces conditions.

  ![Schéma 4 collision AABB expression mathématique](./Images/Collision-AABB-4.png)

  Si ces 4 conditions sont réunies, alors il y a recouvrement c’est à dire collision. 

Cette méthode est particulièrement économique en calcul quand il y a peu de sprites simultanés, et parfaite dans le contexte de la Gameboy : elle repose simplement sur des comparaisons directes d’entiers et au pire des additions (si on connaît juste le point d’origine du sprite – qui sera par définition xMin et yMin –, il faut ajouter à chaque fois la taille du sprite pour obtenir xMax et yMax). Par contre, si le nombre de sprites devient grand, il ne faut pas oublier que l’on teste 4 conditions par sprite (vs. tous les autres sprite), la combinatoire fait vite exploser le nombre d’opérations nécessaires.

### 7.2 Implémentation

Nous pouvons créer une fonction qui s’avère très simple pour détecter les collisions selon le principe AABB :

```c
UINT8 collision(UINT8 ax, UINT8 ay, UINT8 bx, UINT8 by) {
    return (ax < bx + SPRITE_SIZE) &&
           (ax + SPRITE_SIZE > bx) &&
           (ay < by + SPRITE_SIZE) &&
           (ay + SPRITE_SIZE > by);
}
```

Cette fonction retourne 1 si les conditions de collision sont vérifiées. Ici  `ax`, `ay`, `bx` et `by` sont les coordonnées d’origine des tuiles des sprites (donc le pixel en haut à droite) qui corresponde à `xMinA`, `yMinA`, etc. Pour obtenir `xMaxA`, etc. il suffit de leur ajouter la taille du sprite (16). Cette fonction ne traite donc correctement que des sprites de taille égale `SPRITE_SIZE`. Pour des sprites de taille différentes il faudrait 2 argument en plus (si les sprites sont carrés) à savoir les tailles des deux sprites, ou 4 s’ils sont rectangulaires (largeur et hauteur pour chaque sprite).

Voici un code complet pour la collision de deux sprites (l’un contrôlé par le joueur et l’autre qui se déplace automatiquement). Dès que le sprite du joueur rentre en collision avec le sprite contrôlé par la Gameboy, ce dernier change la direction de ses déplacements.

```c
#include <gb/gb.h>
#include <gbdk/metasprites.h>
#include "Sprite.h"

#define SPRITE_OFFSET	8
#define SPRITE_SIZE 	16
#define SCREEN_YOFFSET	16
#define SCREEN_XOFFSET	8
#define SCREEN_WIDTH	160
#define SCREEN_HEIGHT	144

#define X_MAX  (UINT8)(SCREEN_WIDTH + SCREEN_XOFFSET - SPRITE_SIZE)   // 152
#define Y_MAX  (UINT8)(SCREEN_HEIGHT + SCREEN_YOFFSET - SPRITE_SIZE)  // 144

// Vitesse de l'ennemi : 1 pixel toutes les 10 frames
#define ENNEMI_VITESSE  10

const metasprite_t MonSprite[] = {
    {0,       0,      0, 0},  // haut/gauche : position de base
    {SPRITE_OFFSET,  0,      1, 0},  // bas/gauche  : +8Y par rapport au précédent
    {-SPRITE_OFFSET, SPRITE_OFFSET, 2, 0},  // haut/droit  : -8Y +8X par rapport au précédent
    {SPRITE_OFFSET,  0,      3, 0},  // bas/droit   : +8Y par rapport au précédent
    {metasprite_end}
};

// Détection de collision AABB entre deux sprites de même taille
UINT8 collision(UINT8 ax, UINT8 ay, UINT8 bx, UINT8 by) {
    return (ax < bx + SPRITE_SIZE) &&
           (ax + SPRITE_SIZE > bx) &&
           (ay < by + SPRITE_SIZE) &&
           (ay + SPRITE_SIZE > by);
}

void main(void) {

    // Position du joueur
    UINT8 joueurX = 80;
    UINT8 joueurY = 72;

    // Position de l'ennemi
    UINT8 ennemiX = 20;
    UINT8 ennemiY = 20;

    // Direction de l'ennemi : 1 = droite/bas, -1 = gauche/haut
    INT8 dirX = 1;
    INT8 dirY = 1;

    // Compteur de frames pour cadencer le déplacement de l'ennemi
    UINT8 frame = 0;

    set_sprite_data(0, 4, BigSprite);

    // L'ennemi utilise les mêmes tuiles, sprite OAM 4 à 7
    DISPLAY_ON;
    SHOW_SPRITES;

    while(1) {
        wait_vbl_done();

        UINT8 keys = joypad();

        // --- Déplacement joueur ---
        if (keys & J_UP    && joueurY > SCREEN_YOFFSET) joueurY--;
        if (keys & J_DOWN  && joueurY < Y_MAX)          joueurY++;
        if (keys & J_LEFT  && joueurX > SCREEN_XOFFSET) joueurX--;
        if (keys & J_RIGHT && joueurX < X_MAX)          joueurX++;

        // --- Déplacement ennemi (1 pixel toutes les ENNEMI_VITESSE frames) ---
        frame++;
        if (frame >= ENNEMI_VITESSE) {
            frame = 0;

            ennemiX += dirX;
            ennemiY += dirY;

            // Rebond sur les bords
            if (ennemiX <= SCREEN_XOFFSET || ennemiX >= X_MAX) dirX = -dirX;
            if (ennemiY <= SCREEN_YOFFSET || ennemiY >= Y_MAX) dirY = -dirY;
        }

        // --- Détection de collision ---
        // si collision on change le sens de déplacement du sprite
        if (collision(joueurX, joueurY, ennemiX, ennemiY)) {
            dirX *= -1;
            dirY *= -1;
        }

        // --- Affichage ---
        // Joueur : sprites OAM 0 à 3
        move_metasprite_ex(MonSprite, 0, 0, 0, joueurX, joueurY);
        // Ennemi : sprites OAM 4 à 7
        move_metasprite_ex(MonSprite, 0, 0, 4, ennemiX, ennemiY);

        if ((keys & J_A) && (keys & J_B) && (keys & J_START) && (keys & J_SELECT)){
            reset();
        }
    }
}
```

Quelques remarques sur ce code :

**Le compteur de frames** : plutôt que d’utiliser  `delay()` pour contrôler la vitesse du sprite ennemi, on compte les VBlanks pour cadencer ses déplacements.  `ENNEMI_VITESSE = 10` signifie 1 déplacement d’un pixel toutes les 10 frames, soit 6 fois par seconde à 60 FPS.

**Les indices OAM** : le joueur occupe les slots 0 à 3, l'ennemi les slots 4 à 7 (il ne faut pas qu'ils se chevauchent, comme évoqué dans la section metasprites).

**Limitation**s : 

- ici les deux sprites partagent les mêmes tuiles graphiques (`base_tile = 0` pour les deux). Dans un vrai jeu l'ennemi aurait ses propres tuiles chargées à un index différent en VRAM, et `base_tile` serait différent.
- de plus on voit dans cette dépo que les sprites peuvent se recouvrir, ce qui déclenche le changement de direction de l’ennemi. Dans un vrai jeu ce comportement est bizarre : les sprites devraient s’entrechoquer mais jamais se recouvrir. Vous pouvez chercher comment implémenter ce comportement plus conforme.

## 8. Tilemap

C’est bien beau d’avoir des sprites, encore faut-il les faire exister dans un environnement. Dans cette section nous allons voir comment nous pouvons mettre en œuvre la fameuse technique de la *tilemap* sur Gameboy avec GBDK. Tout d’abord il va falloir définir des tuiles (*tiles*) et une carte (*map*). Pour cela nous allons retrouver **GBTD** et découvrir **GBMD**.

### 8.1 Dessin des tuiles sous GBTD

Lançons GBTD et créons deux types de tuiles : des dalles pour le sol et des briques pour les murs, puis on les exporte dans un fichier Tiles.c.

On dessine :

![Dessin dalles](./Images/Tile-Dalle.png)

![Dessin mur](./Images/Tile-Mur.png)

On exporte :

![Capture export tiles](./Images/Tile-Export.png)

Il faut aussi sauvegarder le tileset dans un fichier `.gbr` pour pouvoir ensuite l’importer dans GBMD, => save as `Tiles.gbr`

### 8.2 Création de la map sous GBMD

![Capture GBMD](./Images/GBMD-01.png)

Tout d’abord il faut créer une map de la bonne taille. Dans cette section nous allons nous limiter à la taille d’un écran (pas de scrolling). La taille va s’exprimer en nombre de tuiles : notre écran fait 160 pixels de large, avec des tuiles de 8 × 8 pixels on va donc se retrouver avec une largeur de 20 tuiles et 144 pixels de hauteur correspondrons à 18 tuiles.

Allons dans File => Map properties et rentrons ces valeurs dans les champs dédiés, sans oublier d’indiquer le fichier `Tiles.gbr` (notre tileset) :

![Capture Map properties](./Images/GBMD-02-Map-Properties.png)

![Capture chargement tiles](./Images/GBMD-03-Tiles.png)

On obtient donc une grille de la taille désirée et on constate qu’elle est préremplie par la tuile stockée à l’emplacement 0 (c’est pour cela que certaines personnes laisse l’emplacement 0 vide dans GBTD).

Créons notre map en sélectionnant avec le crayon les zones où on veut des murs (en ayant aussi sélectionné la tuile « mur »). **Attention** sous GBMB on clique avec le bouton droit ! GBMB est adapté au développement sur Gameboy, mais il est loin d’avoir toutes les fonctionnalités de Tiled.

![Capture création map](./Images/GBMD-04-Map.png)

### 8.3 Export de la map

La procédure ressemble à celle pour GBTD : File => Export to … 

* On sélectionne le répertoire et le nom de fichier
* Dans le menu déroulant `Type` on sélectionne `GBDK .c`
* On indique le `Label` qu’on souhaite définir (dans cet atelier on  va utiliser`Tilemap` ) mais vous pouvez mettre ce que vous voulez

![Capture export GBMD](./Images/GBMD-05-Export.png)

Ensuite dans l’onglet `Location Format`:

* Sélectionner `1 plane (8 bits)` dans le menu déroulant `Plane count`(à droite, deuxième en bas)
* Sélection `[Tile number]` dans le menu déroulant  `Property` à gauche (ligne 1)

Vous pouvez enfin valider avec le bouton `OK` et votre tilemap sera exportée !

![Capture export tilmap : location format](./Images/GBMD-05-Location-Format.png)

Vous devriez donc avoir les fichiers suivants dans le répertoire de l’atelier (rien ne vous interdit aussi de sauvegarder aussi votre map dans un fichier `Tilemap.gbm`, bien au contraire) :

* Tilemap.c
* Tilemap.h
* Tiles.c
* Tiles.gbr
* Tiles.h

Si on inspecte le fichier `Tilemap.c` on devrait voir quelque chose comme ça :

```c
/*

 TILEMAP.C

 Map Source File.

 Info:
   Section       : 
   Bank          : 0
   Map size      : 20 x 18
   Tile set      : Z:\home\jean\Syncthing\DVP\GBDK\06_Tilemap\Tiles.gbr
   Plane count   : 1 plane (8 bits)
   Plane order   : Tiles are continues
   Tile offset   : 0
   Split data    : No

 This file was generated by GBMB v1.8

*/

#define TilemapWidth 20
#define TilemapHeight 18
#define TilemapBank 0

unsigned char Tilemap[] =
{
  0x00,0x01,0x01,0x01,0x01,0x01,0x01,0x01,0x01,0x01,
  0x01,0x01,0x01,0x01,0x01,0x01,0x01,0x01,0x01,0x01,
  0x00,0x01,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,
 //…
```

On reconnaît des directives pour déclarer la largeur et la hauteur de la map, son label utiliser pour le nom du tableau qui représente la map, avec `0x00` qui représente la tuile `0` (dalle), et `0x01` la tuile `1` (mur).

### 8.4 Importer la tilemap dans notre code

Pour ce faire, on va suivre la même logique que pour les sprites :

1. Ajouter les headers
2. Charger les données/tiles de la map (on charge les pixels des tuiles dans la VRAM)

   > Analogie : on charge les différentes lettres de l’alphabet
   >
   > Ici on charge les tuiles qu’on va utiliser pour créer les cartes/maps
3. Charger la map (on place les index des tuiles sur la map)

   > Analogie : on indique comment on organiser les lettres précédemment chargées pour écrire des mots.
   >
   > Ici on va donc charger les cartes/maps en indiquant où doivent se trouver telle ou telle tuile

#### 8.4.1 Headers

La première chose à faire est donc de rajouter les headers qui vont bien (et ne pas oublier de mettre à jour le `Makefile`) :

```c
#include <gb/gb.h>
#include <gbdk/metasprites.h>
#include "Sprite.h"
#include "Tiles.h"
#include "Tilemap.h"
```

> Penser à mettre à jour le `make.bat` ou le `Makefile` pour intégrer les nouveaux fichiers.

#### 8.4.2 Charger les tuiles

Ensuite, on va charger les données des tuiles avec la fonction `set_bkg_data()` qui, selon la doc, prend les arguments suivants :

- l’index de la première tuile à charger
- le nombre de tuiles à charger
- un pointeur vers la table contenant les données (le label qu’on a choisit à l’export dans GBMD, dans notre fichier `Tiles.c`)

Ainsi on va écrire la ligne (par exemple juste après la ligne `set_sprite_data()`:

```c
set_bkg_data(0, 2, Tiles);
```

Si on compile et qu’on lance le jeu, ça ne change rien à l’affichage (on a juste chargé les données, on n’en fait rien) :

<img src="./Images/Tilemap-00.png" alt="Capture affichage tuiles chargées" style="zoom:33%;" />

Mais en inspectant la VRAM, on peut constater que nos tuiles sont chargées dans une zone spécifique de celle-ci :

<img src="./Images/Tilemap-VRAM-01.png" alt="VRAM tuiles bkg chargées" style="zoom:50%;" />

On distingue en haut une zone dédiée aux tuile des sprites et, plus bas, une zone dédiée au tuiles de la map.

En réalité la VRAM n’est pas différente de la RAM normale, on a affaire à de la mémoire partagée, c’est juste le PPU (cf. annexe A ci-dessous) qui l’interprète d’une manière spécifique : à une adresse donnée il va chercher une info donnée (tuile des sprites, tuile des maps, carte…). La VRAM est structurée ainsi :

* une suite de 384 tuiles de 16 octets chacune

* on regroupes ces 384 tuiles en 3 blocs de 128 tuiles :

  * le premier bloc est réservé aux tuiles des sprites
  * le troisième bloc est réservé aux tuiles des maps
  * le second bloc est utilisable pour les tuiles des sprites ou des maps, si on a déjà rempli les deux autres blocs

* sur la capture du VRAM viewer de BGB ci-dessus on distingue que la grille est divisée en 2 colonnes : c’est parce que la Gameboy color divise sa VRAM en deux banques de même taille. Sur la Gameboy classique il n‘y a que l’équivalent de la première banque, l’autre n’existe pas, donc sur l’inspecteur de VRAM de BGB, la partie droite de la grille sera toujours vide.

  > Si on connait la taille de chaque tuile (16 octets) et leur nombre, on peut déduire l’index d’une tuile (son id) depuis son adresse (et vice-versa).
  >
  > [Une explication détaillée de l’organisation de la VRAM .](https://gbdev.io/pandocs/Tile_Data.html#vram-tile-data) (en anglais) 

* ensuite deux blocs pour chacun une carte de 32 × 32 = 1024 octets

  > On peut ici aussi déduire les coordonnées (cette fois-ci X et Y et non juste un index) d’une tuile sur la map à partir de son adresse en mémoire, et vice-versa. Ceci permet à une fonction de GBDK de retrouver la nature d’une tuile à partir de ses coordonnées, ce qui nous sera très utile pour les collisions, ce que l’on verra en détail à la section 8.6.
  > [Cette page de la doc Game Boy Development community déjà citée](https://gbdev.io/pandocs/Memory_Map.html) dispose d’un outil interactif qui permet d’afficher la correspondance Adresse / ID /  coordonnées X,Y d’un élément de la map.

Avec BGB on peut inspecter ces différentes zones de la VRAM avec l’outil viewer (onglets `BG map` et `Tiles`)

#### 8.4.3 Charger la carte

Une fois les données des tuiles chargées dans la VRAM, il faut ensuite charger comment ces tuiles sont disposées pour créer une carte/map. Pour cela on utilise la fonction `set_bkg_tiles()` (le nom de la fonction qui fait référence aux `tiles` peut porter à confusion) avec les arguments suivants :

+ la position x de départ du décor (de 0 à 31)
+ la position y de départ du décor (de 0 à 31)
+ la largeur du décor (de 1 à 32)
+ la hauteur du décor (de 1 à 32)
+ pointeur vers la table contenant les données qui indique comment organiser les tuiles sur la map (dans notre fichier `Tilemap.c`)

```c
set_bkg_tiles(0, 0, 20, 18, Tilemap); // on remplit un écran de taille 20×18
```

Si on compile et qu’on exécute dans BGB, on constate que la map a été chargée dans la VRAM (VRAM viewer -> onglet BG map) :

![Capture VRAM map](./Images/VRAM-Map.png)

Mais elle ne s’affiche toujours pas à l’écran. Il faut rajouter le flag `SHOW_BKG;` dans notre boucle  `while`. La carte s’affiche donc (mais on n’a pas codé les collisions avec les éléments du décor) :

![Capture jeu avec map](./Images/Capture-Map.png)

### 8.5 Le code complet :

```c
#include <gb/gb.h>
#include <gbdk/metasprites.h>
#include "Sprite.h"
#include "Tiles.h"
#include "Tilemap.h"

#define SPRITE_OFFSET	8
#define SPRITE_SIZE 	16
#define SCREEN_YOFFSET	16
#define SCREEN_XOFFSET	8
#define SCREEN_WIDTH	160
#define SCREEN_HEIGHT	144

#define X_MAX  (UINT8)(SCREEN_WIDTH + SCREEN_XOFFSET - SPRITE_SIZE)   // 152
#define Y_MAX  (UINT8)(SCREEN_HEIGHT + SCREEN_YOFFSET - SPRITE_SIZE)  // 144

const metasprite_t MonSprite[] = {
    {0,       0,      0, 0},  // haut/gauche : position de base
    {SPRITE_OFFSET,  0,      1, 0},  // bas/gauche  : +8Y par rapport au précédent
    {-SPRITE_OFFSET, SPRITE_OFFSET, 2, 0},  // haut/droit  : -8Y +8X par rapport au précédent
    {SPRITE_OFFSET,  0,      3, 0},  // bas/droit   : +8Y par rapport au précédent
    {metasprite_end}
};

void main(void) {

    UINT8 posX = 80;
    UINT8 posY = 72;

    set_sprite_data(0, 4, BigSprite);

    set_bkg_data(0, 2, Tiles);
    set_bkg_tiles(0, 0, 20, 18, Tilemap);

    DISPLAY_ON;
    SHOW_SPRITES;
    SHOW_BKG;

    while(1) {
        wait_vbl_done();

        UINT8 keys = joypad();

        if (keys & J_UP){
            if (posY > SCREEN_YOFFSET){
            posY--;
        } else {
            posY = SCREEN_YOFFSET; 
            }
        }
        if (keys & J_DOWN){
            if (posY < Y_MAX){
            	posY++;    
            } else {
                posY = Y_MAX;
            }
        }
        if (keys & J_LEFT){
            if (posX > SCREEN_XOFFSET){
                posX--;
            } else {
                posX = SCREEN_XOFFSET;
            }
        }  
        if (keys & J_RIGHT){
            if (posX < X_MAX) {
                posX++;
            } else {
                posX = X_MAX;
            }
        } 
        
        move_metasprite_ex(MonSprite, 0, 0, 0, posX, posY);

        if ((keys & J_A) && (keys & J_B) && (keys & J_START) && (keys & J_SELECT)){
            reset();
        }
    }
}
```

### 8.6 Coder les collisions avec le décor

GBDK nous propose une fonction `get_bkg_tile_xy()` qui nous permet de connaître la nature de la tuile positionnée à des coordonnées données. Il suffit donc de vérifier avant de déplacer un sprite si la tuile d’arrivée permet le mouvement (si c’est un mur ou non) et donc de le valider (et l’exécuter) ou pas.

> On appelle ces pixels du sprite dont on va tester la position des « hot spots » (points chauds).

On  va donc dans un premier temps créer une fonction qui va servir à faire cette vérification. Dans un second temps on utilisera cette fonction pour tester dans la boucle de jeu si on bloque le mouvement désiré par le joueur ou pas.

#### 8.6.1 Tester les tuiles

Créons une fonction `is_wall()` qui prend en argument les coordonnées d’un pixel dont on veut tester la position (sur un mur ou pas). La fonction retournera 1 (on rappelle qu’en C le type booléen n’existe pas) si le pixel est sur une tuile de type « mur », et 0 si non. Les tuiles ayant une taille de 8 pixels, on  va considérer que les coordonnées s’expriment en « taille de tuile », donc en divisant les coordonnées en pixel par huit. 

On  va là aborder la première astuce d’optimisation matérielle.

Diviser par 8, c’est diviser par 2, puis par 2 puis enfin encore par 2 (2³ = 8). Or, en binaire, diviser par 2 revient à décaler les bits vers la droite :

| Binaire | Décimal |
| ------- | ------- |
| 000     | 0       |
| 001     | 1       |
| 010     | 2       |
| 011     | 3       |
| 100     | 4       |
| 101     | 5       |
| 110     | 6       |

On  voit sur le tableau que diviser 4 (binaire : **1**00) par 2 revient à décaler le 1 d’un cran vers la droite ( binaire : 0**1**0 = 2).  De même diviser 2 (binaire : 0**1**0) par 2 donne 1 (binaire : 00**1**) donc équivaut aussi à décaler d’un cran le 1 vers la droite. On peut observer la même chose avec 6 (**11**0) et 3 (0**11**). 

Diviser par huit revient à diviser 3 fois par 2 (soit 2³), donc à décaler 3 fois les bits vers la droite. Pour ce genre d’opération on dispose en C de l’opérateur `>>` qui décale d’un bit vers la droite.

> Pourquoi s’embêter à procéder de la sorte ? Le CPU de la Gameboy n’est en fait pas très doué pour les divisions, qui prennent beaucoup de cycles de calcul, alors que le décalage bit à bit prend un cycle à chaque fois, soit 3 cycles pour  `>> 3` . N’oublions pas que le CPU est cadencé à 4 Mhz, bien loin des GHz de nos CPU modernes.
> On va donc toujours privilégier les puissances de 2 pour exprimer les dimensions qu’on manipule (tableaux, tuiles, etc.), afin de profiter au maximum de cette astuce.

Notre fonction est simple à écrire : on va diviser par huit les coordonnées du pixel qu’on teste (pour obtenir les coordonnées en « tuiles »), on envoie ces coordonnées à la fonction `get_bkg_tile_xy()` qui nous retourne le type de tuile (sous forme d’index), et on teste ensuite cet index pour voir s’il correspond à celui de notre tuile mur (ici 1).

Il ne faut aussi pas oublier l’offset d’écran (cf. section 7 ci-dessus).

```c
// Fonction utilitaire : renvoie 1 si la tuile à (px, py) en pixels est un mur
UINT8 is_wall(UINT8 px, UINT8 py) {
    // convertir pixels → coordonnées tuiles
    // (soustraire les offsets écran avant de diviser)
    UINT8 tx = (px - SCREEN_XOFFSET) >> 3;  // division par 8
    UINT8 ty = (py - SCREEN_YOFFSET) >> 3;
    return get_bkg_tile_xy(tx, ty) == 1;     // 1 = tuile mur
}
```

#### 8.6.2 Valider les déplacements

Maintenant qu’on sait déterminer sur quelle tuile se trouve notre pixel, on va tester à chaque déplacement demandé par le joueur si les coins de notre sprite tombent sur un mur ou pas. Comme le montre le schéma suivant, on va privilégier le test des coins pour éviter de se retrouver dans une situation où un coin du sprite passe par dessus un élément de décor :

![Illsutration hot spots aux coins](./Images/HotSpots.png)

On va donc devoir tester deux pixels dans chaque directions, ce qui correspond à 4 hot spots par pixels (les 4 coins), ce qui ne pose pas de difficultés particulière algorithmiquement parlant maintenant qu’on dispose d’une fonction `is_wall()`.

```c
// Déplacement vers le haut : tester les deux coins du bord supérieur
if (keys & J_UP) {
    if (posY > SCREEN_YOFFSET) {
        UINT8 nextY = posY - 1;
        if (!est_mur(posX,              nextY) &&
            !est_mur(posX + SPRITE_SIZE - 1, nextY)) {
            posY = nextY; // si c’est bon on met à jour la position
        }
    }
}

// Déplacement vers le bas : tester les deux coins du bord inférieur
if (keys & J_DOWN) {
    if (posY < Y_MAX) {
        UINT8 nextY = posY + 1;
        if (!est_mur(posX,              nextY + SPRITE_SIZE - 1) &&
            !est_mur(posX + SPRITE_SIZE - 1, nextY + SPRITE_SIZE - 1)) {
            posY = nextY; // si c’est bon on met à jour la position
        }
    }
}

// Déplacement vers la gauche : tester les deux coins du bord gauche
if (keys & J_LEFT) {
    if (posX > SCREEN_XOFFSET) {
        UINT8 nextX = posX - 1;
        if (!est_mur(nextX, posY) &&
            !est_mur(nextX, posY + SPRITE_SIZE - 1)) {
            posX = nextX; // si c’est bon on met à jour la position
        }
    }
}

// Déplacement vers la droite : tester les deux coins du bord droit
if (keys & J_RIGHT) {
    if (posX < X_MAX) {
        UINT8 nextX = posX + 1;
        if (!est_mur(nextX + SPRITE_SIZE - 1, posY) &&
            !est_mur(nextX + SPRITE_SIZE - 1, posY + SPRITE_SIZE - 1)) {
            posX = nextX; // si c’est bon on met à jour la position
        }
    }
}
```

En fait nous n’avons pas entièrement résolu le problème : notre metasprite étant deux fois plus grand (16px) qu’une tuile d’un mur (8px), une tuile peut parfaitement passer entre les deux coins d’un sprite :

![Schéma grand sprite vs. mur étroit](./Images/Grand-sprite-mur-etroit.png)

Cela illustre bien le fait qu’il est beaucoup plus facile de gérer des collisions entre des sprites et des tuiles de même taille.

Pour gérer cela on a plusieurs possibilités :

- soit on teste tous les pixels d’un bord pour voir s’il  y a collision avec au moins l’un d’entre eux : ça oblige à passer par des boucles et ça fait beaucoup de calcul, mais c’est le plus précis et le plus complet (même face à des situations imprévues)
- soit on sait que le sprite fait 16 pixels et les tuiles 8, dans ce cas on peut se contenter de faire 3 tests (un sur chaque coin et un au milieu - ça fait trois pixels espacés de 8), mais dans ce cas il faut être sûr qu’on ne tombera pas sur d’autres situations (mais c’est peut probable, les tailles étant fixées et connues lors de la conception et la compilation). C’est nettement avantageux en terme de temps de calcul

```c
if (keys & J_UP) {
    if (posY > SCREEN_YOFFSET) {
        UINT8 nextY = posY - 1;
        if (!is_wall(posX,          nextY) &&
            !is_wall(posX + 8,      nextY) &&
            !is_wall(posX + SPRITE_SIZE - 1, nextY))
            posY = nextY;
    }
}
// idem pour les autres directions
```



## 9. Le son

Le son sur Game Boy repose sur l'**APU** (*Audio Processing Unit*) qui dispose de 4 canaux : 2 générateurs d'onde carrée, 1 générateur d'onde programmable, et 1 générateur de bruit blanc. 

GBDK ne propose pas de support natif pour la musique, on va passer par des drivers tiers comme hUGEDriver. Pour les bruitages, on accède directement aux registres de l'APU.

### 9.1 Les bruitages (effets sonores)

Le son se produit en modifiant la valeur de 4 à 5 registres spécifiques. Le résultat sonore dépend des valeurs qu'on écrit dans ces registres. Chaque canal dispose de ses propres registres et produit son propre type de son. GBDK expose ces registres via des macros. Certains registres servent à l’activation de l’APU, l’activation des canaux/sorties, régler le volume, jouer le son, etc.

Si on veut jouer des bruitages, on va d'abord activer le son en initialisant les registres maîtres :

```c
NR52_REG = 0x80;  // activer l'APU
NR51_REG = 0xFF;  // activer tous les canaux sur les deux sorties (gauche/droite)
NR50_REG = 0x77;  // volume max sur les deux sorties
```

Ensuite, pour jouer un son sur le canal 1 par exemple (onde carrée), on écrit dans les registres `NR10` à `NR14` :

```c
// Exemple : son de saut
NR10_REG = 0x00;  // pas de sweep
NR11_REG = 0x81;  // forme d'onde + durée
NR12_REG = 0x43;  // enveloppe volume
NR13_REG = 0x73;  // fréquence (octet bas)
NR14_REG = 0x86;  // fréquence (octet haut) + déclenchement
```

Le son est joué immédiatement. Ainsi, si on doit rejouer un son à des moments précis, il vaut mieux créer une fonction spécifique qui met à jour les registres correspondants.

On voit pour que jouer un son donné, il faut régler la bonne valeur de registre. Comment connaît-on les valeurs qu’on doit entrer pour obtenir un son donné ?

La meilleure façon de trouver ces valeurs de registre est d'utiliser le fichier `Sound.gb` (que l’on peut compiler à partir des exemples fournis avec GBDK), qui permet de tester les valeurs de chaque registre en temps réel sur l'émulateur (cela reste fastidieux).

Dans la boucle de jeu, on joue le son à la détection de l'événement qui doit le déclencher.

À titre d’exemple, nous reprenons le code de la section 3.2.2 où on affichait un texte caractère par caractère, auquel nous rajoutons un son bref et aigu à chaque affichage d’un  caractère (sauf l’espace). Pour cela, nous créons une fonction `jouer_bip()`, et initialiser l’APU une fois au début de la fonction `main()` :

```c
#include <gb/gb.h>
#include <gbdk/console.h>
#include <stdio.h>

void jouer_bip(void) {
    NR52_REG = 0x80;  // APU activé
    NR51_REG = 0xFF;  // tous canaux actifs
    NR50_REG = 0x77;  // volume max
    // Son court et aigu sur le canal 1
    NR10_REG = 0x00;  // pas de sweep
    NR11_REG = 0x81;  // onde carrée, durée courte
    NR12_REG = 0xF1;  // volume max, enveloppe descendante rapide
    NR13_REG = 0xAA;  // fréquence (octet bas)
    NR14_REG = 0x87;  // fréquence (octet haut) + déclenchement
}

void afficher_texte_lent(UINT8 x, UINT8 y, const char *texte) {
    UINT8 i = 0;
    UINT8 frames = 0;
    UINT8 delai = 12;

    while (texte[i] != '\0') {
        wait_vbl_done();
        frames++;

        if (frames >= delai) {
            gotoxy(x + i, y);
            setchar(texte[i]);
            if (texte[i] != ' ') jouer_bip();  // bruitage synchronisé avec l'affichage
            i++;
            frames = 0;
        }
    }
}

void main(void) {
    // Initialisation APU une seule fois au démarrage
    NR52_REG = 0x80;
    NR51_REG = 0xFF;
    NR50_REG = 0x77;

    DISPLAY_ON;
    afficher_texte_lent(0, 4, "Bienvenue aventurier");

    while(1) {
        wait_vbl_done();
    }
}

```

> Pour les effets sonores, une alternative plus confortable à utiliser est le driver **[CBT-FX](https://github.com/coffeevalenbat/CBT-FX/tree/main)** qui permet de créer ses effets sonores dans l'éditeur **[FX Hammer](https://github.com/coffeevalenbat/CBT-FX/blob/main/FX-Hammer-Guide.md)** (qui tourne sur Gameboy) et de les exporter en C pour GBDK avec une démarche similaire à GBTD pour les sprites.

### 9.2 La musique avec hUGEDriver

Nous avons déjà évoqué [hUGEDriver](https://github.com/SuperDisk/hUGEDriver). C’est un driver audio qui fonctionne avec GBDK. On exporte sa musique au format "GBDK .c" depuis [hUGETracker](https://nickfa.ro/wiki/hUGETracker) (un tracker associé, comme son nom l’indique), on choisit un label de manière similaire à ce qu’on a fait pour les tuiles et les cartes et on place le fichier `.c` exporté dans le projet GBDK.

#### 9.2.1 Installation de hUGEDriver

Pour pouvoir utiliser hUGEdriver dans notre code il va nous falloir :

1. Télécharger la dernière release de hUGEDriver sur le [repo GitHub](https://github.com/SuperDisk/hUGEDriver/releases/latest)

2. Décompresser l’archive, qui doit contenir 3 dossiers :

   - `rgbds` : contient le driver `.asm` en assembleur 
   -  `gbdk` : contient le driver `.lib`  pour gbdk (en C), déjà compilé
   - `include` : contient les headers `.inc` pour l’assembleur ou `.h` pour le C

3. Copier le header et le driver dans un sous-répertoire  `libs` dans notre répertoire projet

   ```bash
   cd mon_projet
   mkdir libs
   cp ../hUGEDriver/include/hUGEDriver.h libs/
   cp ../hUGEDriver/gbdk/hUGEDriver.lib libs/
   ```

   La structure du projet doit ressembler à ceci :

   ```
   mon_projet/
   ├── libs/
   │   ├── hUGEDriver.h
   │   └── hUGEDriver.lib
   ├── main.c
   ├── ma_musique.c
   ├── ma_musique.h
   └── Makefile
   ```

4. Modifier le `Makefile` (ou le `make.bat`) :

```makefile
LCC   = /opt/gbdk/bin/lcc
FLAGS = -Wa-l -Wl-m -Wl-j -DUSE_SFR_FOR_REG -Ilibs

all: main.gb

main.gb: main.o ma_musique.o
	$(LCC) $(FLAGS) -o main.gb main.o ma_musique.o -Wl-llibs/hUGEDriver.lib

main.o: main.c
	$(LCC) $(FLAGS) -c -o main.o main.c

ma_musique.o: ma_musique.c
	$(LCC) $(FLAGS) -c -o ma_musique.o ma_musique.c

clean:
	rm -f *.o *.gb
```

> Le flag `-Ilibs` indique au compilateur de regarder dans le répertoire `libs` pour chercher le header, etc. (inutile donc d’indiquer ce chemin dans le code source : `#include "hUGEDriver.h"` suffit) 

#### 9.2.2 Récupérer des assets libres

Le repo de hUGEDriver contient un répertoire exemple (`gbdk_example`)avec un extrait de morceau déjà compilé pour GBDK (fichier `song_sample.c`). 

Le repo hUGETracker contient également un ensemble de chansons d'exemple au format `.uge` (il faut donc les exporter ensuite en fichiers `.c`)

#### 9.2.3 Intégration dans le code

Il faut inclure `hUGEDriver.h`, déclarer le descripteur de chanson avec `extern const hUGESong_t`, appeler `hUGE_init()` pour initialiser la musique, et appeler `hUGE_dosound()` dans la boucle principale ou dans une interruption VBlank.

Si on inspecte le fichier `sample_song.c` donné en exemple avec hUGEDriver, on trouve (à la fin) la ligne 

```c
const hUGESong_t sample_song = {2, &order_cnt, order1, order2, order3,order4, duty_instruments, wave_instruments, noise_instruments, NULL, waves};
```

Le pointeur à indiquer comme `hUGESong_t` est donc `sample_song` :

```c
#include <gb/gb.h>
#include "hUGEDriver.h"

// Déclarer le descripteur exporté par hUGETracker
extern const hUGESong_t sample_song;

void main(void) {

    // Activer le son
    NR52_REG = 0x80;
    NR51_REG = 0xFF;
    NR50_REG = 0x77;

    // Initialiser et lancer la musique
    hUGE_init(&sample_song);

    DISPLAY_ON;

    while(1) {
        wait_vbl_done();

        // Mettre à jour le driver à chaque frame
        hUGE_dosound();

        // ... suite du code du jeu
    }
}
```

> **Note** : hUGEDriver utilise les 4 canaux de l'APU pour la musique. Si on veut jouer des bruitages en même temps, il faut **muter temporairement** les canaux utilisés par le bruitage pour éviter les conflits, puis les rendre à hUGEDriver. hUGEDriver expose `hUGE_mute_channel()` à cet effet. [GitHub](https://github.com/SuperDisk/hUGEDriver/blob/master/hUGEDriver.asm)

#### 9.2.4 Contrôler la musique

hUGEDriver est volontairement minimaliste et bas niveau. Il propose une API pour quelques fonctions seulement, pour certaines actions il faut taper directement dans les registres de l’APU (comme pour les effets sonores), et pour d’autres composer ses propres fonctions. Ainsi :

##### Fonctions dipsonibles

+ `hUGE_init(&ma_musique);`  : initialiser et lancer un morceau
+ `hUGE_dosound();` : avancer le driver « d'une frame » (à appeler chaque VBlank) dans le morceau (si on l’appelle à chaque exécution d’une boucle ça joue le morceau « frame » après « frame »)
+ `hUGE_mute_channel(ch, mute);` muter/démuter un canal
+ ` hUGE_set_position(pattern);`  : sauter à un pattern précis dans le morceau
+ `hUGE_reset_wave();` : forcer le rechargement de la waveform du canal 3

##### Faire une pause dans le morceau

Ce n’est pas une fonction native. On peut se créer un bout de code qui va éteindre tous les canaux et arrêter de jouer le morceau avec `hUGE_dosound()`. Pour reprendre il suffit de recommencer à exécuter `hUGE_dosound()`.

```c
if (en_pause) {
    hUGE_mute_channel(HT_CH1, HT_CH_MUTE);
    hUGE_mute_channel(HT_CH2, HT_CH_MUTE);
    hUGE_mute_channel(HT_CH3, HT_CH_MUTE);
    hUGE_mute_channel(HT_CH4, HT_CH_MUTE);
} else {
    hUGE_dosound();
}
```

##### Arrêter de jouer un morceau

Idem, pour arrêter de jouer un morceau il suffit de ne plus appeler `hUGE_dosound()`.  On peut couper le son avec `NR52_REG = 0x00`. Pour reprendre le morceau depuis le début, refaire une initialisation avec `hUGE_init()` .

##### Gérer le volume

Pour cela on modifie directement `NR50_REG`, on indique une valeur de 0 (rien) à 7 (maximum) pour chaque sortie (gauche/droite) :

```c
NR50_REG = 0x77;  // volume max
NR50_REG = 0x44;  // volume moyen
NR50_REG = 0x11;  // volume bas
NR50_REG = 0x07; // volume max à droite, rien à gauche
```

##### Changer de morceau

Il suffit d’initialiser avec le morceau voulu :

```c
extern const hUGESong_t chanson_menu;
extern const hUGESong_t chanson_jeu;

hUGE_init(&chanson_menu);   // musique du menu
// ...
hUGE_init(&chanson_jeu);    // musique en jeu
```

## 10. Pour aller plus loin

* **Les scrollings** : nous n’avons pas abordé la manière de gérer un scrolling, et notamment des scrolling multi-directionnels. Essayez d’en implémenter un en vous renseignant sur les couches *background* et *window* (sur [le blog de FLOZz](https://blog.flozz.fr/category/gameboy.html) par exemple, cité dans les ressources). Ces couches peuvent être utiles aussi pour créer des effets graphiques (particules, explosions…) sans avoir à utiliser de sprites, ce qui est pratique dans un environnement à faible ressources.
* **Gérer les faibles ressources** : vu le peu de ressources dont dispose la Gameboy, toutes les interactions avec le jeu passeront par **des machines à état** ou encore les calculs complexes reposeront sur **des données précalculées** (via une [table de correspondance ou *lookup table* – LUT]()) . On ne peut pas mettre en œuvre des algorithmes trop complexes, faites donc des recherches sur ces concepts et familiarisez-vous avec. Explorer la possibilité d’écrire quelques routines en assembleur est également un moyen de gérer les ressources limités de la console.
* **Manipuler les palettes** : sur les consoles 8 et 16 bits une manière très efficace et peu couteuse en ressource de créer des effets graphiques est de modifier la palettes d’une image. Même si la Gameboy ne dispose que de 4 niveaux de gris, on peut toujours modifier l’ordre au sein de cette palette limitée pour créer des effets de fondu, de flash, etc. Je cite ici encore [FLOZz](https://blog.flozz.fr/category/gameboy.html) comme source pour explorer cet aspect du développement sur Gameboy.
* **Lire la doc de l’API de GBDK** : nous sommes loin d’avoir présenté toutes les fonctions utiles de GBDK. Parcourez la doc afin d’en avoir au moins un panorama complet (= avoir une idée globale de ce qu’elle rend possible de faire)
* **Explorer les exemples GBDK** : dans le répertoire `gbdk` (`/opt/gbdk` sous Linux), on trouve un répertoire `examples/gb/` une trentaine d’exemples qui vont de l’utilitaire (comme Sound déjà cité) au mini-jeu (un Pong par exemple)

## Annexe A : Architecture de la Gameboy

Voici un schéma de l’architecture de la Gameboy, pour avoir une idée de comment ses composantes interagissent. Ces composantes sont listées et décrites rapidement dans les sections qui suivent.

![Schéma architecture Gameboy](./Images/Architecture-Gameboy.png)

### Processeurs

La Gameboy dispose de deux composants qui traitent activement l’information :

+ le **CPU** (le processeur) qui exécute les instructions de notre programme, c’est un Sharp SM83, un dérivé du Zilog Z80 un processeur 8 bits économique (lui même très proche de l’Intel 8080, mais avec des registres différents que reprend justement le SM83) et utilisé dans une multitude de machine des années 80 (TRS-80, Sinclair ZX80/ZX Spectrum, MSX, Amstrad CPC, PC-88, Sega Master System ou calculatrices TI…). Des consoles plus puissantes comme la NeoGeo ou la MegaDrive l’utilisait en tant que co-processeur sonore. Aujourd’hui des microcontrôleur en sont dérivés, car de par son ancienneté (commercialisé à partir de 1976) il dispose d’une importante bibliothèque dédiée, mais également car il est facilement interfaçable avec des écrans LCD et des claviers matriciels.
+ le **PPU** : *Picture Processing Unit*, en charge d’afficher les images sur l’écran LCD. Il n’exécute pas le code du jeu, mais traite ce que le code place dans la VRAM et l’OAM (cf. ci-dessous)
+ l’**APU** : *Audio Processing Unit*, qui elle gère le son, disposant de 4 canaux constitués de 2 générateurs d’onde, 1 générateur programmable et un générateur de bruit blanc

### Mémoires

En matière de mémoire, il y a plusieurs types de mémoires (ROM, RAM, vidéo, etc…) et celles-ci sont compartimentées en fonction de l’information qu’elles sont chargées de stocker ou traiter, et d’autres caractéristiques (rapidité, taille) 

#### Au niveau de la Gameboy

* **WRAM** : *Working Random Access Memory*, 8192 octets. RAM typique, utilisée pour stocker des variables (variables liées à l’état du jeu, comme le nombre de vie, etc.)
* **HRAM** : *High Random Access Memory*, 127 octets. C’est une mémoire très rapide (mais très limitée), auquel on accède grâce à un jeu d’instruction spécial, qui prend très peu de place sur la ROM. Adaptée pour les variables auxquelles on accède très souvent, ou qui ont un rôle de variable intermédiaire ou tampon. En gros c’est l’équivalent d’un cache sur nos CPU modernes.
* **VRAM** : *Video Random Access Memory*, 8192 octets. C'est la mémoire graphique dans laquelle sont stockés les tuiles (8×8 pixels) utilisés pour construire les arrière-plans et les sprites affichés à l'écran.
* **OAM** : *Object Attribute Memory*, 160 octets, c'est la mémoire qui décrit les 40 sprites affichables simultanément. Elle stocke leur position à l'écran, le numéro de tile associé, et leurs attributs (priorité d'affichage, miroir horizontal/vertical).
* **BROM** : *Boostrap Read Only Memory*, 256 octets. Son rôle est de démarrer la console.

#### Au niveau des cartouches

* **ROM** : contient toutes les instructions (code) et les assets (graphisme, son, carte…) d’un jeu, « figés » (gravée une fois pour toute et non modifiable)
* **MBC** : une ROM typique contient 32Ko (comme Tétris), mais des jeux peuvent requérir plus de place (monde plus vaste, plus de graphisme…). Pour accéder aux plages de données étendues de la ROM, il faut un MBC (*Memory Bank Controller*)
* **ERAM** : pas toujours présente, elle permet de stocker des données (sauvegardes, etc.). Cette mémoire est volatile dans le sens où aussitôt où elle n’est plus alimentée en électricité, les informations disparaissent. Elle est donc alimentée par une pile bouton.

### Registres

* **Registres I/O** : une série de registres permettent au CPU d’échanger des données avec les périphériques d’entrée (boutons, horloge…) et de sortie (écran, haut-parleur, port série…). Sur Game Boy il n'y a pas de bus I/O dédié (à la différence des Z80 « classiques » ), ces registres sont accessibles comme de la mémoire ordinaire (adresses `0xFF00–0xFF7F`, soit 128 adresses, sachant qu’un bon nombre sont inutilisées ou réservées).
* **Registre d’interruption IE ** : *Interrupt Enable*, registre 8 bits (comme tous les registres du Z80) où chaque bit active ou désactive un type d'interruption. Une interruption est un signal matériel qui suspend temporairement le programme en cours pour exécuter une routine dédiée. Par exemple *VBlank* déclenche une interruption 60 fois par seconde pour signaler que l'écran est prêt à être mis à jour.

​	
