## Définition
Stratégie est un modèle de conception (design pattern) comportemental. Son but est de permettre à une même méthode d'adopter un comportement différent d'une classe à l'autre au travers d'interfaces. Pour que le comportement puisse changer, il faut qu'il dépende d'un contexte.

### Objectif
- assurer une certaine flexibilité au code ;
- gérer les interfaces ;
- concevoir de manière modulaire et évolutive.

## Fonctionnement
Il aide à la gestion d'interfaces de sorte à rendre le code flexible et évolutif.
### Caractéristiques principales
- la classe principale a plusieurs classes filles ;
- le résultat obtenu varie très légèrement d'une classe à l'autre.
### Cas d'utilisation
- pour remplacer dynamiquement des algorithmes ou des comportements à l'exécution ;
- lorsque plusieurs classes partagent des comportements similaires avec de légères variations ;
- pour éliminer des blocs de conditions complexes (comme des chaînes de `if...else...` ou `switch case`).
## Exemple d'intégration en Java : 
classe principale : 
```java
public abstract class Canard {
	ComportementVol comportementVol;
	ComportementCancan comportementCancan;

	public Canard() {
	}

	public abstract void afficher();

	public void effectuerVol() {
		comportementVol.voler();
	}

	public void effectuerCancan() {
		comportementCancan.cancaner();
	}

	public void nager() {
		System.out.println("Tous les canards flottent, même les leurres!");
	}

	public void setComportementVol(ComportementVol comportementVol) {
		this.comportementVol = comportementVol;
	}

	public void setComportementCancan(ComportementCancan comportementCancan) {
		this.comportementCancan = comportementCancan;
	}
}
```
classes filles : 
```java
public class Colvert extends Canard {
    public Colvert() {
		comportementVol = new VolerAvecDesAiles();
		comportementCancan = new Cancan();
	}

	public void afficher() {
		System.out.println("Je suis un vrai colvert");
	}
}

public class PrototypeCanard extends Canard {
    public PrototypeCanard() {
        comportementVol = new NePasVoler();
        comportementCancan = new Cancan();
    }
    public void afficher() {
        System.out.println("Je suis un prototype de canard");
    }
}
```
les interfaces nécessaires : 
```java
public interface ComportementVol {
	public void voler();
}

public interface ComportementCancan {
  public void cancaner() ;
}
```
classes implémentant les interfaces : 
```java
public class VolerAvecDesAiles implements ComportementVol {
	public void voler() {
		System.out.println("Je vole !!");
	}
}

public class NePasVoler implements ComportementVol {
	public void voler() {
		System.out.println("Je ne sais pas voler");
	}
}

public class Cancan implements ComportementCancan {
	public void cancaner() {
		System.out.println("Cancan");
	}
}
```
## Diagramme de classe : 
![image](https://github.com/user-attachments/assets/de801844-be2a-4aed-b562-6905f5ab8a8e)
## Avantages/Inconvénients
### Avantages
- flexibilité ;
- évolutivité.
### Inconvénients
- Multiplication des classes : chaque stratégie nécessite une classe dédiée, ce qui peut faire augmenter la complexité ;
- Dépendance externe : le changement dynamique de stratégie peut nécessiter un gestionnaire externe.
## Conclusion
Le modèle Stratégie incarne une approche modulaire et extensible pour gérer des algorithmes ou des comportements interchangeables. Bien qu’il puisse introduire une complexité initiale, ses avantages en termes de maintenabilité et d'évolutivité en font un choix idéal dans des projets de grande envergure ou à long terme. Pour tirer le meilleur parti de ce modèle, il est essentiel de bien identifier les cas où des comportements variables sont nécessaires.

## Sources : 
- https://fr.wikipedia.org/wiki/Stratégie_(patron_de_conception)
- https://refactoring.guru/fr/design-patterns/strategy