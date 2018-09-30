## Schema JSON: 
- Le schéma JSON sert à structurer un ensemble de fichier JSON, qu'ils sont les mêmes propriétés. cela nous permet de vérifier la validité de ses fichiers avant de les parcourir.
- Pour le projet ImageCode, il faut respecter la description des fichiers JSON suivante:
```
{
	"definitions": {
		"container": {
			"title": "container",
			"description": "container",
			"type": "object",
			"properties": {
		"name": {
			"type": "string"
		},
		"type": {
			"type": "string"
		},
		"confidence": {
			"type": "number"
		},
		"x": {
			"type": "integer"
		},
		"y": {
			"type": "integer"
		},
		"width": {
			"type": "integer"
		},
		"height": {
			"type": "integer"
		},
				"children": {
					"type": "array",
					"items": {
						"$ref": "#/definitions/container"
					}
				}
			}
		}
	},
	"$ref": "#/definitions/container"
}
```
## Exemple de données:
- Voici un exemple de fichier JSON qui respecte le schéma précedente:
```
{
	"name": "window",
	"type": "container",
	"confidence": 0.97,
	"x": 0,
	"y": 0,
	"width": 360,
	"height": 780,
	"children": [
		{
			"name": "ok",
			"type": "button",
			"confidence": 0.97,
			"x": 20,
			"y": 100,
			"width": 200,
			"height": 50
		},
		{
			"name": "check",
			"type": "checkbox",
			"confidence": 0.87,
			"x": 4,
			"y": 10,
			"width": 100,
			"height": 100
		},
		
		{
			"name": "window",
			"type": "container",
			"confidence": 0.74,
			"x": 200,
			"y": 300,
			"width": 1000,
			"height": 500,
			"children": 
	[
  	{
  		"name": "create",
  		"type": "button",
  		"confidence": 0.97,
  		"x": 20,
  		"y": 100,
  		"width": 200,
  		"height": 50
  	},
  	{
  	  	"name": "check",
  		"type": "checkbox",
  		"confidence": 0.87,
  		"x": 4,
  		"y": 10,
  		"width": 100,
  		"height": 100
  	},
  	{
  	  	"name": "window",
  		"type": "container",
  		"confidence": 0.74,
  		"x": 200,
  		"y": 300,
  		"width": 1000,
  		"height": 500,
  		"children": [{
		  	  	"name": "choise",
		  		"type": "radio-button",
		  		"confidence": 0.43,
		  		"x": 4,
		  		"y": 10,
		  		"width": 50,
		  		"height": 50
		  	}
  		]
},
{
  	  	"name": "window",
  		"type": "container",
  		"confidence": 0.74,
  		"x": 200,
  		"y": 300,
  		"width": 1000,
  		"height": 500,
  		"children": [{
		  	  	"name": "choise",
		  		"type": "radio-button",
		  		"confidence": 0.43,
		  		"x": 4,
		  		"y": 10,
		  		"width": 50,
		  		"height": 50
		  	}
  		]
}
]
}
]

}

```
## Visualisation:
- Pour une visualisation plus claire, on peut utiliser certains outils , qui nous montre l'arboresente du fichier JSON.
- Comme (http://jsonviewer.stack.hu).
![](https://github.com/marocraft/ImageCode/blob/master/JSON_Tree.PNG)
