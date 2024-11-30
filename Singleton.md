# Singleton

## C'est quoi ?
Singleton est un modèle de conception (design patterns) qui garantit que la classe ne possède qu'une seule instance et fournit un point d'accès unique à cette instance.
Il aide à gérer la création des instances de classes.
### Objectif
- Assurer l'unicité d'une instance dans le contexte de l'application.
- Contrôler l'accès global à une ressource partagée.
### Caractéristiques principales
- Constructeur privé : Empêche l'instanciation directe depuis l'extérieur de la classe.
- Instance statique : Stocke l'unique instance.
- Méthode d'accès : Fournit un moyen contrôlé d'accéder à l'instance.

## Comment ça marche ?

### Vidéo :

## Exemple d'intégration en JAVA

```java
public class Singleton {
    // Instance unique
    private static Singleton instance;

    // Constructeur privé
    private Singleton() {}

    // Méthode pour accéder à l'instance unique
    public static Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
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
//desscription Singleton
//Structure : Titre/intro, Description, explication du fonctionnement, exemple/code, limite/Avantages et inconvénients, conclusion, sources