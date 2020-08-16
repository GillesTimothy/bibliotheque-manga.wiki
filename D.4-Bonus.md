D.4 Bonus

1. Client réel

Le projet à été supervisé par un client réel et moi même. Le client est un jeune de 15 ans passionné de manga qui possède un collection de plus de 300 manga. Il m'a demandé de lui réaliser une application qui lui servira à gérer sa bibliothèque de manga. J'ai des lors essayer d'intégrer ce sujet à mon projet de programmation java. Comme java est souvent utilisé pour des application de gestion j'ai decidé de me mettre dans la réalisation de cette application de gestion de bibliothèque manga.

Nous avons réalisé à deux les besoins client avec les différentes user story.

Nous n'avons pas eu beaucoup de contact aucours de la production de l'application. Il m'a envoyer toutes les nformation sur sa collection pour que je puisse déjà les mettres dans la base de données pour que la démonstration soit la plus proche de la réalité possible. 

Il est satisfait du résultat obtenu.

2. Base de données

Pour se projet j'ai décider de mettre en place une base de données mysql en local pour pouvoir y stocké les information concernant la collection. La base de données est assez simple et ne se constitue que d'une seule table "manga"

Je suis passé par wampserveur pour sa simplicité d'utilisation.

![1](https://cdn.discordapp.com/attachments/651092964528881684/743094267488239703/mode2.PNG)

![2](https://cdn.discordapp.com/attachments/651092964528881684/743094268796731502/Capture_decran_116.png)

Création de la base de données depuis la console : 

`create database collection;`

`use collection;`

création d'une table utilisateur qui pourrais être utilisé dans une amélioration de l'application.

`Create Table utilisateur (id INT, Nom VARCHAR(50), Prenom VARCHAR(50), Pseud VARCHAR(50), Mdp varchar(20));`

`Create Table manga (id INT, Titre VARCHAR(50), Auteur VARCHAR(50), NbrTome INT, Status VARCHAR(20));`

`show tables;`

`describe manga;`

J'ai défini les primary key depuis l'interface phpMyAdmin.

Wampserveur propose également d’accéder a la base de  données depuis l'interface phpmyadmin. Permet d'avoir une meilleur vue sur votre base de données, de la modifier, de définir vos clés primaires etc..

![3](https://cdn.discordapp.com/attachments/651092964528881684/743096333560315914/Capture_decran_117.png)

3. Executable .jar

Création d'un exécutable .jar pour le lancement de l'application sans passé par l'éditeur de texte eclypse ou autre. Il suffira de cliquer sur cet exécutable pour lancer l'application directement depuis votre bureau.

![exec1](https://cdn.discordapp.com/attachments/651092964528881684/743096023936925809/Capture_decran_120.png)

![exec](https://cdn.discordapp.com/attachments/651092964528881684/743094511865167872/iconeBureau.PNG)

/!\ il faut vérifier que le service base de données est lancé.

![5](https://cdn.discordapp.com/attachments/651092964528881684/743094269165699092/Capture_decran_118.png)

![6](https://cdn.discordapp.com/attachments/651092964528881684/743094275587309648/Capture_decran_119.png)