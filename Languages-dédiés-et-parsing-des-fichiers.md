# Présentation:
 Dans la  partie génération de code du projet, on est amené à parser le contrat produit de la 1 ère partie. pour cela on a introduit quelques notions.
- DSL(Domain Specific Language) Language dédié : est un language spécifique à un domaine
il permet de cerner le language d'un domaine, pour mieux le présenter et le manipuler.
# Exemples: 
- HTML (language qui utilise des balise pour donner une structuration web bien définie).
-SQL : intéroger une base de données tout en utilisant des requetes structurées.
-R : est un language dédie au domaine de la statistique et analyse des données.
#AST( Abstract Syntax Tree) :
 cette notion ilusstre la manière avec la quelle la DSL ou (language)  sera parcouru.
#exemple de AST:
while b ≠ 0
     if a > b
            a := a − b
     else
            b := b − a
return a
# outils de parsing