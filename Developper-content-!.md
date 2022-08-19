# Créer des applications pour Selaria !
Dans cette catégorie je vais vous apprendre a créer des applications ! Pour commencer , créez un fichier nommé : `NomDeVotreApplication.html` dans de dossier Apps !
> Remarque : Les fichiers de code comme le script JS ou le style CSS doivent être mis dans le dossier `ressources\Software`` !
## Code de base
Ici est présent le code à mettre sur votre application pour pouvoir commencer à développer dans de meilleures conditions :
```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script src="../ressources/System/Software/MessageHandlerSoftware.js"></script>
    <script src="../ressources/System/API/FileSystemAPI.js"></script>
    <link rel="stylesheet" href="../apps UI/ui.css">
</head>
<body>
</body>
<script>
</script>
</html>
```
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
> Remarque : Votre UUID se trouve dans la variable SoftwareUUID !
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
# Accéder au système de fichiers de Selaria !
## Par l'API simplifié !

* Important : L'API utilisé ne prend pas en charge les liens relatifs !

### Initialisation !

Dans le fichier HTML : `<script src="../ressources/System/API/FileSystemAPI.js"></script>`

Dans le script JS : `var FileSystem = new Sfs("Selaria");` !
> Remarque : Vous pouvez changer la valeur "Selaria" pour créer un nouveau système de fichier !

### Manipulation des fichiers !

Créer un fichier ( Nommé "Test.json" ) : `FileSystem.CreateFile("Test.json");` !

Lire un fichier ( Nommé "Test.json" ) : `FileSystem.ReadFile("Test.json");` !
> Remarque : Exemple : Pour afficher le fichier dans la console : `console.log(FileSystem.ReadFile("Test.json"));`

Pour écrire (`{'Test !' : true}`) dans un fichier ( Nommé "Test.json" ) : `FileSystem.WriteFile("Test.json", "{'Test !' : true}");`

### Manipulation des dossiers !

Créer un dossier ( Nommé "Test" ) : `FileSystem.CreateFolder("Test");`

Supprimer un dossier ( Nommé "Test" ) : `FileSystem.DeleteFolder("Test");` 

Lire le contenu d'un dossier ( Nommé "Test" ) : `FileSystem.ListFolder("Test");`
> Remarque : Exemple : Pour afficher le contenu dans la console : `console.log(FileSystem.ListFolder("Test"));`

### Extraire des informations !

Afficher les informations d'un dossier ou d'un fichier ( Nommé "Test" ) : `FileSystem.Informations("Test");`
> Remarque : Exemple : Pour afficher les informations dans la console : `console.log(FileSystem.Informations("Test"));`