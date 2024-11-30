## Définition
Singleton est un modèle de conception (design patterns) qui fait partie des patrons de création, il garantit que la classe ne possède qu'une seule instance et fournit un point d'accès unique à cette instance.
### Objectif
- Assurer l'unicité d'une instance dans le contexte de l'application.
- Contrôler l'accès global à une ressource partagée.

## Fonctionnement
Il aide à gérer la création des instances de classes en assurant de créer une seule instance de classe en programme orientée objet.
### Caractéristiques principales
- Le constructeur privé empêche l'instanciation directe depuis l'extérieur de la classe
- Renvoi toujours la même instance
- La méthode d'accès fournit un moyen contrôlé d'accéder à l'instance

### Cas d'utilisation :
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
- L'objet de singleton est créé uniquement lors de son première appel
- Création de classe contrôlée
- Eviter de créer plusieurs instances d'une classe est trop coûteux en ressources
### Inconvénients
- Si plusieurs threads tentent d’accéder en même temps à une instance non initialisé de singleton, cela peut créer plusieurs fois la même instance ce qui est contraire au principe de singleton : cela peut être évité en s’assurant que la fonction getInstance ne peut être exécutée que par un seul processus à la fois
- Les tests unitaires deviennent plus complexes, car il est difficile de simuler ou de réinitialiser l’état d’un Singleton

## En conclusion
Le modèle de conception singleton est utile pour vérifier et empêcher la création de nombreuses instance si cela n'est pas nécessaire, néanmoins, il possède des limites :
- Dans les environnements multi-thread, une mauvaise implémentation peut causer des problèmes de synchronisation.
- Peut compromettre la testabilité du code en introduisant une dépendance globale.
- Un usage excessif peut violer les principes de responsabilité unique.

## Sources
- https://fr.wikipedia.org/wiki/Singleton_(patron_de_conception)
- http://perso-laris.univ-angers.fr/~delanoue/polytech/design_pattern/support/bates_design-patterns-tete-la-premiere.pdf
- https://www.ionos.fr/digitalguide/sites-internet/developpement-web/quest-ce-que-le-singleton-pattern/
- https://refactoring.guru/fr/design-patterns/sing
- https://medium.com/@faroukymedia/les-limites-du-pattern-singleton-pourquoi-%C3%A9viter-cette-approche-de-conception-cf12fee9b6c6

