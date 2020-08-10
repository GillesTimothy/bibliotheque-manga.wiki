# A.5 Architecture MVC

Au cours de ce projet je n'ai pas réussit à implémenter l'architecture MVC à mon projet. J'ai tout de même essayé de structurer au mieux mes classes en fonction des packages modele-vue-controleur.

model -> communication avec la source de données

vue -> affichage, interface

controleur -> donne directive

j'ai ajouter un package exec qui reprend la méhode main() pour lacer l’application et un package image.

![1](https://cdn.discordapp.com/attachments/651092964528881684/742367146264494100/mvc1.PNG)

![2](https://cdn.discordapp.com/attachments/651092964528881684/742367144724922428/mvc2.PNG)

Mes différentes méthodes que j'ai utilisées dépendes directement de l'interface graphique. Je n'ai pas travaillé en console pour se projet. Et j'ai eu du mal a adapter mon code a une architecture mvc.

![3](https://cdn.discordapp.com/attachments/651092964528881684/742370183557021746/mvc3.PNG)

![4](https://cdn.discordapp.com/attachments/651092964528881684/742370184878096454/mvc4.PNG)

Par exemple la classe principale de mon application " gestionCollection " se trouve dans le package vue et elle comprend : 

* des attributs classique ainsi que les attributs de mon interface graphique.
* les méthodes qui sont directement lier a des évents sur l'interface graphique.





