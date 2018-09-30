# Présentation:
 Dans la  partie génération de code du projet, on est amené à parser le contrat produit de la 1 ère partie. pour cela on a introduit quelques notions.
- DSL(Domain Specific Language) Language dédié : est un language spécifique à un domaine
il permet de cerner le language d'un domaine, pour mieux le présenter et le manipuler.
# Exemples: 
- HTML:  (language qui utilise des balise pour donner une structuration web bien définie).
- SQL: intéroger une base de données tout en utilisant des requetes structurées.
- R: est un language dédie au domaine de la statistique et analyse des données.
# AST( Abstract Syntax Tree):
 Cette notion ilusstre la manière avec la quelle la DSL ou (language)  sera parcouru.
# Exemple de AST:
```
while b ≠ 0
     if a > b
            a := a − b
     else
            b := b − a
return a
```
L'mage illustre le parcour de cet algorithme.
![](https://github.com/marocraft/ImageCode/blob/master/ast_tree.png)
# outils de parsing:
Ils existent des outils pour faire de parsing pour un fichier (yaml ou json ...) :
- ANTLR (Another Tool for Language Recognition): est un outils de traitement d'un text structuré, cela fait grâce
à l'utilisation du grammaine d'un language ou  d'une structure(grammaine :la manière avec laquelle un language ou une structure a été conçu).  exemple de ANTLR avec java  https://www.baeldung.com/java-antlr
- Kwalify : est un outils de validation de la structure yaml et json pendant le parsing. Aussi il génère des classes java ou ruby à partir du fichier en entrée. Ainsi il produit un ensemble des méthodes pour faire du traitement. (http://www.kuwata-lab.com/kwalify/users-guide.04.html)