## Définition
Singleton est un modèle de conception (design patterns) qui fait partie des patrons de création, il garantit que la classe ne possède qu'une seule instance et fournit un point d'accès unique à cette instance.
### Objectif
- Assurer l'unicité d'une instance dans le contexte de l'application.
- Contrôler l'accès global à une ressource partagée.

## Fonctionnement
Il aide à gérer la création des instances de classes en assurant de crée une seul instance de classe en programme orientée objet.
### Caractéristiques principales
- Le constructeur privé empêche l'instanciation directe depuis l'extérieur de la classe
- Renvoi toujours la même instance
- La méthode d'accès fournit un moyen contrôlé d'accéder à l'instance

###Cas d'utilisation :
- Gestion de configurations globales
- Connexions à une base de données
- Gestionnaire de logs
- Configuration d'une application
### Vidéo :
[Singleton en PHP](https://www.youtube.com/watch?v=b3J0-gSWrw0)\
[Singleton en JAVA](https://www.youtube.com/watch?v=tSZn4wkBIu8)

## Exemple d'intégration en JAVA
```java
public class Singleton {
    // Instance unique
    private static Singleton singleton;

    // Constructeur privé pour controler la création d'instance
    private Singleton() {}

    // Méthode pour accéder à l'instance unique
    public static Singleton getInstance() {
        //si l'instance n'existe pas alors en crée une sinon retourner celle qui existe déjà
        if (singleton == null) {
            singleton = new Singleton();
        }
        return instance;
    }
}
```

## Diagramme de classe 
![Image diagramme de classe de la classe singleton](https://upload.wikimedia.org/wikipedia/commons/thumb/f/fb/Singleton_UML_class_diagram.svg/375px-Singleton_UML_class_diagram.svg.png)

## Avantages / Inconvénients
### Avantages
- écrit rapidement et facilement
- création de classe contrôlé
- éviter de créer plusieurs instances d'une classe est trop coûteux en ressources
### Inconvénients
- si plusieurs threads tentent d’accéder en même temps à une instance non initialisé de singleton, cela peut créer plusieurs fois la même instance ce qui est contraire au principe de singleton

## En conclusion


## Sources
- https://fr.wikipedia.org/wiki/Singleton_(patron_de_conception)
- https://www.ionos.fr/digitalguide/sites-internet/developpement-web/quest-ce-que-le-singleton-pattern/
- https://refactoring.guru/fr/design-patterns/sing

//Structure : Titre/intro, Description, explication du fonctionnement, exemple/code, limite/Avantages et inconvénients, conclusion, sources