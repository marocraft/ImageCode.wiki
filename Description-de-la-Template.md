# Qu'est-ce qu'un template ?

Le template est en fait l'architecture du design d'une page.
Pour notre cas, on parle de l'interface utilisateur.
Un template est donc l'habillage de l'interface utilisateur. 
C'est le template qui va définir la position des éléments de votre page.

Appliqué à notre IC Engine, un Template ou thème ou encore squelette de code, c'est un moyen 
de séparer le contenu rédactionnel (contenu textuel) de la forme (la manière dont il est présenté). 
Un Template fait donc office de gabarit (modèle) où seuls certains éléments sont 
modifiables (le contenu texte, les images, les couleurs et le fond).
on pourra soit écrire tout le code pour chaque composants séparément, 
ou utiliser un template pour chaque section majeure de notre interface utilisateur, 
ainsi lorsque vous créez une UI, il ne vous restera plus qu'à "remplir les blancs".
### Pour le container ça correspond a une view en react native:
```javascript
    <View>
        <View style={{width: 50, height: 50, backgroundColor: 'blue'}} />
    </View>
```
### Pour le button ça va correspondre à un button en react native:
```javascript
	<Button
            style={{Width: 50, height: 50}}
            title="name"
        </Button>
```
### Pour le checkbox,ça correspond a un component avec le même nom:
```javascript
        <CheckBox
            style={{Width: 50, height: 50}}
  	    title='name'
       	    checked={this.state.checked}
	<CheckBox/>
```
### Pour le radio button, quand a lui il correspond au bout de code suivant:
```javascript
        <RadioButton style={{Width: 50, height: 50}}>
                 <Text>name du radio button</Text>
        </RadioButton>
```



