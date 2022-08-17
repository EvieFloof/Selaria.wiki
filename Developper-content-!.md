# Parler avec l'API de Selaria !
## Envoyer et recevoir les requêtes !
Selaria utilise le système de message de Javascript pour discuter avec les applications !
Donc il est simple de créer une passerelle entre l'application et le système avec ce code :
**Recevoir les requêtes !**
```Javascript
window.onmessage = (event) => {
   var Content = JSON.parse(event.data)
   /// Votre code ici !
}
```
**Envoyer des requêtes !**
```Javascript
parent.postMessage(`
"Action": "Action à faire !",
"Software": "Nom de votre logiciel !",
"UUID": "UUID de l'application !",
`)
```
Et voilà , c'est aussi simple !
## Les différentes actions et requêtes possibles !
| Actions | Arguments requis         | Description                     
|---------|--------------------------|---------------------------------
| Dialog  | Title, Text, Cancellable | Affiche un dialogue sur l'écran 
## Statut après exécution !
Selaria envoie des statuts après l'exécution du code de cette manière : `{'Statut':0,'Type':0}`
Les nombre affichés ont différentes significations dont :
### Statuts
```
0 | Erreur lors de l'éxecution !
1 | Exécution terminée sans problèmes !
```
### Type d'erreurs
```
0 | Erreur inconnue !
1 | Autorisation de l'utilisateur non accordée !
2 |
3 | Autorisation du système non accordée !
```