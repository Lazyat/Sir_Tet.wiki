# Commandes Git - Sir Tet

## Fixer le pseudo
**`git config --global user.name "pseudo"`**

## Fixer l'email
**`git config --global user.email "email@example.com"`**

## Telecharger le projet avec son historique entier
**`git clone [https://github.com/Lazyat/Sir_Tet.git]`**

## Lister tous les fichiers nouveaux ou modifiées et non 'commitées'
**`git status`**

## Preparer un fichier pour le commit
**`git add [fichier]`**

## Preparer tous les fichiers pour le commit
**`git add -A`** OU **`git add *`** OU **`git add .`**

## Faire un commit permanent
**`git commit -m "message decriptif"`**

## Lister toutes les branches
**`git branch`**

## Créer nouvelle branche
**`git branch [nom_de_branche]`** OU **`git checkout -b [nom_de_branche]`**

## Changer de branche
**`git checkout [nom_de_branche]`**

## Combiner la branche specifiée avec la branche dans celle où on se trouve
### On se place dans la branche master et on fait le merge d'une autre branche
**`git merge [branche]`**

## Effacer la branche
**`git branch -d [branche]`**

## Voir l'historique
**`git log`**

## Telecharger tout l'historique du depot
**`git fetch [lien_depot]`**

## Telecharger les changements
**`git pull`**
