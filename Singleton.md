# Singleton

## C'est quoi ?
Singleton est un modèle de conception qui garantit qu'une classe ne possède qu'une seule instance et fournit un point d'accès global à cette instance.
### Objectif
- Assurer l'unicité d'une instance dans le contexte de l'application.
- Contrôler l'accès global à une ressource partagée.
### Caractéristiques principales
- Constructeur privé : Empêche l'instanciation directe depuis l'extérieur de la classe.
- Instance statique : Stocke l'unique instance.
- Méthode d'accès : Fournit un moyen contrôlé d'accéder à l'instance.

## Comment ça marche ?

## Exemple d'intégration en JAVA

'''java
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
'''

### Vidéo :

## Quel son les avantages/inconvénients ?

## En conclusion

## Sources
//desscription Singleton
//Structure : Titre/intro, Description, explication du fonctionnement, exemple/code, limite/Avantages et inconvénients, conclusion, sources