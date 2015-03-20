# Documentation développeur

## Tutoriels pour comprendre git/github

* Formation Git : http://www.grafikart.fr/formations/git

* Git : http://www.grafikart.fr/tutoriels/divers/git-github-131

* Github : http://www.grafikart.fr/tutoriels/divers/git-workflow-478

## Logiciel pour gérer le versionning

* Github:windows :  http://www.grafikart.fr/tutoriels/divers/github-windows-307

* SourceTree : http://www.grafikart.fr/formations/git/source-tree

## Workflow classique

![workflow](http://img15.hostingpics.net/pics/624764workflow.png)

### création de la branche dev

* vous pouvez utiliser le site ou le client github
* Utiliser les lignes de commandes

1. création de la branche : `git branch dev`
2. se placer sur la branche : `git checkout dev`

### mettre à jours votre branche master

1. voire la liste des remote : `git remote`
2. Si vous n'avez pas upstream : `git remote add upstream https://github.com/Emagine-JE/Incipio`
3. vérifier les mises à jours : `git fetch upstream`
4. effectuer les mises à jours : `git merge upstream/master`

## Workflow avancé