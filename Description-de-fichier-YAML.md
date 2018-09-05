## Contexte: 
  Dans ce projet pour faire présenter l'ensemble des données en entrée au générateur de code, nous avons choisi un format de fichier YAML.
YAML est un format de représentation des données dans un fichier de l'extension .yml . Un fichier YAML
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
* Window : c'est un composant graphique qui contient l'ensemble des autres composants à l'intérieur, il peut occuper une partie de l'écran comme il peut occuper la totalité.
* Button : est l'élément graphique qui peut être trouver sur un écran pour lancer une action.
* Input  : est un élément graphique qui nous  permet de saisir un champ texte simple. 
## Format de fichier:
 Le fichier YAML de l'image précedente peut être présenté comme suit: 

```
---
-Window:
  name: Window
  width: 600px
  height: 1000px
  Button:
    name: Button
    width: 300px
    height: 100px
  Input:
    name: Button
    width: 400px
    height: 110px
```

