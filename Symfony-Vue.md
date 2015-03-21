# Réalisation des vues

## Le moteur de template Twig

* [documentation](http://twig.sensiolabs.org/doc/templates.html)

## Convention du projet

### les layouts

Les layouts sont l'agencement et le plan de la disposition d'un ensemble de vue.

* Il y a par convention un layout général -> Incipio/app/resources/view/layout.twig.html.

* Un layout par Bundle -> ../LeBundle/resources/view/layout.twig.html

Pour hériter du layout du Bundle chaque vue commence par cette ligne de code :

`{% extends "----Bundle::layout.html.twig" %}`

Les layouts du bundle eux commence par la ligne de code :

`{% extends "::layout.html.twig" %}`

### les blocks

## Gestion des paramètres

## Assets (css, js, etc)

# Formation

##Html/CSS

##Boostrap