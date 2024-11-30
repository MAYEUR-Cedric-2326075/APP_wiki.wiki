## Définition
Singleton est un modèle de conception (design patterns) qui garantit que la classe ne possède qu'une seule instance et fournit un point d'accès unique à cette instance.
### Objectif
- Assurer l'unicité d'une instance dans le contexte de l'application.
- Contrôler l'accès global à une ressource partagée.
### Caractéristiques principales
- Constructeur privé : Empêche l'instanciation directe depuis l'extérieur de la classe.
- Instance statique : Stocke l'unique instance.
- Méthode d'accès : Fournit un moyen contrôlé d'accéder à l'instance.

## Comment ça marche ?
Il aide à gérer la création des instances de classes en assurant de crée une seul instance de classe.
###Cas d'utilisation :
- Gestion de configurations globales.
- Connexions à une base de données.
- Gestionnaire de logs.
### Vidéo :
<a href="https://www.youtube.com/watch?v=b3J0-gSWrw0" target="_blank" rel="noopener noreferrer">Singleton en PHP</a>
[Singleton en PHP](https://www.youtube.com/watch?v=b3J0-gSWrw0)
[]()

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
## Quel son les avantages/inconvénients ?

## En conclusion

## Sources
- https://fr.wikipedia.org/wiki/Singleton_(patron_de_conception)

//Structure : Titre/intro, Description, explication du fonctionnement, exemple/code, limite/Avantages et inconvénients, conclusion, sources