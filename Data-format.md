# Board
le tableau de bord contient toutes les zones (area) du champs de bataille, elles ne sont pas forcement ordonnées sauf lors de l’initialisation, c'est a dire que l'on peut très bien supprimer une zone quelconque du tableau et l'ajouter au début ou à la fin sans que ceci ne pose problème au système d'accès aux informations
```
board: [ tableau d'area ],
```

# Area
* id === coordonné sur board (de A1 à A10 ... H1 à H10) --> on peut ainsi lier facilement une coordonnée d'un bateau à une zone
* isTouch === on pourra savoir si la zone est touché ou non
* isBusy === on sait s'il y a un bateau ou non
* whoIsThere === id du bateau qui est dans cette zone --> on peut ainsi lier la couleur du bateau pour la zone
```
 area = { 
            id : 'H1',
            isTouch : false,
            isBusy : false,
            whoIsThere : null,
          }
```

# Ship
* id === incrémente pour chaque bateau. id est unique comme le type dans notre cas, mais on pourrait imaginer que l'on pourrait avoir plusieurs submarins
* isPlaced === est-ce qu'il est placé sur le champs de bataille 
* isVertical === est-ce qu'il est placé à la verticale
* type === class submarin ou destroyer, c'est pour avoir un nom plus agréable pour le joueur à afficher
* length === sa longeur sur le champ de bataille
* coord === tableau de coordonnées
* img === chemin du fichier image
* color === couleur sur le champ de bataille
```
      {
        id : 1,
        isPlaced : false,
        isVertical : false,
        type : "carrier",
        length : 5,
        coord : ['H1', 'H2', 'H3', 'H4', 'H5'],
        img : "ships/carrier/Carrier.png",
        color : "Coral",
      }
```
 # Ships
un tableau de ships
```
 ships : [
      {
        id : 1,
        isPlaced : false,
        isVertical : false,
        type : "carrier",
        length : 5,
        coord : [],
        img : "ships/carrier/Carrier.png",
        color : "Coral",
      },
      {
        id : 2,
        isPlaced : false,
        isVertical : false,
        type : "battleship ",
        length : 4,
        coord : [],
        img : "ships/battleship/Battleship.png",
        color : "Sienna",
      },
      {
        id : 3,
        isPlaced : false,
        isVertical : false,
        type : "destroyer ",
        length : 3,
        coord : [],
        img : "ships/destroyer/Destroyer.png",
        color : "Peru",
      },
      {
        id : 4,
        isPlaced : false,
        isVertical : false,
        type : "submarine",
        length : 3,
        coord : [],
        img : "ships/submarine/Submarine.png",
        color : "MediumAquaMarine",
      },
      {
        id : 5,
        isPlaced : false,
        isVertical : false,
        type : "patrolboat",
        length : 2,
        coord : [],
        img : "ships/patrolBoat/PatrolBoat.png",
        color : "DarkOrchid",
      },
    ]
```
