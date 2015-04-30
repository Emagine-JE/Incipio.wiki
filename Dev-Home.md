# Documentation développeur

* [Contribuer au projet -> Workflow & versioning](../wiki/Workflow-versioning)
* [Comprendre le Framework -> Symfony2](../wiki/symfony)
* [Comprendre la structure du projet](../wiki/Structure-d'Incipio)

### Logiciel requis 

* Git                            : [Git](http://git-scm.com/)
* Serveur php                    : [XAMPP](https://www.apachefriends.org/fr/index.html) 
* Gestionaire de Dépendance php  : [Composer](https://getcomposer.org/)

Facultatif : 
* Client github                  : [Github:windows](https://windows.github.com/)
* Client SQL                     : [Heidisql](http://www.heidisql.com/)
* Environnement de dev           : [SublimeText](http://www.sublimetext.com/3) ou [Eclipse avec plugin symfony](https://eclipse.org/home/index.php)

### Installation

1. Forker le projet Emagine-JE/Incipio
2. Télécharger en local le projet (via les client github:windows)

     + -> clone ->Incipio

3. Se placer dans avec la console dans le dossier Incipio

     `cd c:\xampp\htdocs\incipio`

4. Lancer le gestionnaire de dépendance

     `composer update`

     composer va dans un premier temps installer les dépendances, puis vous demander des pré-configurations vous   pouvez appuyer sur entre pour tous normalement. Vous pourrez les modifier dans le fichier  app/confif/parameter.yml

5. lancer la création de la bdd

     `php app\console doctrine:database:create`

6. lancer le génération de bdd

     `php app\console doctrine:schema:create`

7. lancer le remplisage de la bdd

     `php app\console doctrine:fixtures:load`

8.vous pouvez maintenant utiliser Incipio

deux solutions s'offrent à vous : 
* Aller sur localhost/Incipio/web/app_dev.php (pour être dans l'environnement de dev)
* Utiliser un vhost qui pointe directement sur cette adresse 

## Étapes suivantes

* [Contribuer au projet -> Workflow & versioning](../wiki/Workflow-versioning)