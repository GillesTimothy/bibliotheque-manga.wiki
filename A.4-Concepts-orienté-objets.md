A.4 Concepts orienté-objets

* héritage

Dans mon application, la classe statistiqueNote va hériter de la classe statistique.

1. la classe statistique va mettre en place l'interface graphique d'une fenêtre qui apparaît quand on clique sur le bouton statistique sur l'écran principal.

les attributs de la classe sont "protected" -> ils ne sont accessibles que par la classe elle-même et d'éventuel classe héritière.

![1](https://cdn.discordapp.com/attachments/651092964528881684/742375421915693066/Capture_decran_109.png)

2. La classe statistiqueNote va alors hériter de tous les attributs et méthodes de cette classe.

3. La classe statistiqueNote va alors définir les valeurs des champs Label et va interagir avec la base de données pour afficher la statistique demandée. (par exemple le nombre de manga "enCours"

![123](https://cdn.discordapp.com/attachments/651092964528881684/742387850753998919/stat23.PNG)

Faire de l'héritage sur cette classe permet de récupérer la fenêtre qui s'ouvre et de simplement changer les valeurs qu'elle affiche avec la classe fille.

* Interface implémentée : 

![zerthgf](https://cdn.discordapp.com/attachments/651092964528881684/742776212035993700/interface.PNG)

![54](https://cdn.discordapp.com/attachments/651092964528881684/744665765717868615/impl.PNG)

ma classe gestionCollection implémente directement des interfaces via les méthodes "MouseClicked" "ActionPerformed" etc en plaçant en paramètre : "java.awt.event.ActionEvent evt"

![76543](https://cdn.discordapp.com/attachments/651092964528881684/744666393890521098/implll.PNG)
