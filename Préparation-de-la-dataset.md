# Préparation du dataset 

* Test: dossier comportant 20 % du dataset.
* Train: dossier comportant 80 % du dataset. 

Le dataset comporte des interfaces utilisateurs mobile(iphoneX) crée a l'aide de Balsamiq en format png.

* [Balsamiq](https://balsamiq.com/): outil permettant de créer des Mockups.

Exemple: 

![](https://github.com/skokaina/ImageCode/blob/develop/Assets/New%20Mockup%201_3widgets.png?raw=true)

## Annotation des images
à l'aide de l'outil VGG Image Annotation, on va définir:
* les régions: les widgets
* les description textuelle de ces widgets 

* [VGG Image Annotation](http://www.robots.ox.ac.uk/~vgg/software/via/): outil utilisé pour définir les régions dans une image et créer des description textuelle de ces régions.

Exemple:
![](https://github.com/skokaina/ImageCode/blob/develop/Assets/example_via_widget.png)

## Extraction du fichier json
une fois toutes les images sont libellées, on passe a l extraction du fichier json de ces images.
ce fichier, va contenir les informations suivantes: 
* filename: nom du fichier(exemple:New Mockup 1_3widgets.png)
* file_size: sa taille
* file_attributes: attributs du fichier 
* region_count: nombre de region(les widgets quand voulait éttiqueter)
* region_id: l'identifiant de la widget 
* region_shape_attributes: la position et les dimension de la region
* region_attributes: description de la region

Exemple:
''' json
kfnlfnl
'''
[https://github.com/skokaina/ImageCode/blob/develop/Assets/via_region_test.json](https://github.com/skokaina/ImageCode/blob/develop/Assets/via_region_test.json)