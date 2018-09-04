## Contexte: 
  Dans notre projet pour faire présenter l'ensemble des données en entrée au générateur de code, nous avons choisi un format de fichier YAML.
YAML est un format de reprsentation des données dans un fichier de l'extension .yml . Un fichier YAML
 * a une clé qui determine la valeur associé à cette clé (clé --> valeur).
 * commence par "---"
 * une liste de valeur commence par "-"
###  exemple:

Pour une personne qui à un nom, prénom , email et téléphone, on peut le présenter comme suit.

```
---
    nom: nom
    prénom: prénom
    email : 
        - personne@email1.com 
        - personne@email2.com 
        - personne@email3.com 
    téléphone : 06********
```
## Structure des éléments:
le fichier en question représente la forme et les caractéristiques des éléments graphique, ces éléments sont présentées sous forme de  la hérarchie suivante.
c'est-à-dire un objet window peut contenir dans un premier temps deux élément un objet de type button et un autre de type input.


![](https://github.com/skokaina/ImageCode/blob/develop/Assets/Window.png)
## Format de fichier:

