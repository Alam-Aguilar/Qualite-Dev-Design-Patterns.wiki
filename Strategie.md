
# Patron de conception Stratégie (Strategy Pattern)

> **Catégorie :** Patron comportemental (Behavioral Design Pattern)

## Table des matières

- [1. Définition](#1-définition)
- [2. Exposition du problème](#2-exposition-du-problème)
- [3. Solution](#3-solution)
- [4. Structure générique / UML](#4-structure-générique--uml)
- [5. Où l'appliquer](#5-où-lappliquer)
- [6. Exemple précis d'implémentation en Java](#6-exemple-précis-dimplémentation)
- [7. Avantages et inconvénients](#7-avantages-et-inconvénients)
- [8. Sources](#8-sources)

---

## 1. Définition

Le patron **Stratégie** (Strategy Pattern en anglais, également appelé Policy Pattern) est un patron de conception logiciel **comportemental** qui permet de sélectionner un algorithme lors de l’exécution (runtime). Il permet de définir une famille d’algorithmes, de placer chacun d’eux dans une classe distincte et de rendre leurs objets interchangeables.
Selon le patron de conception « Stratégie », les comportements d’une classe ne devraient pas être hérités, mais plutôt encapsulés au moyen d’interfaces. Cette approche est compatible avec le **principe ouvert/fermé** (Open-Closed Principle, OCP), qui stipule que les classes doivent être ouvertes à l’extension, mais fermées à la modification.
Dans le patron de conception « Stratégie », les comportements sont définis sous forme d’interfaces distinctes et de classes spécifiques qui implémentent ces interfaces. Cela permet un meilleur **découplage entre le comportement et la classe qui l'utilise**. Le comportement peut ainsi être modifié sans compromettre les classes qui l'utilisent. Ces dernières peuvent également passer d'un comportement à un autre en changeant simplement l'implémentation utilisée, sans nécessiter de modifications majeures du code.


[Retour à la table des matières](#table-des-matières)

## 2. Exposition du problème

De nombreuses applications nécessitent de proposer plusieurs comportements ou algorithmes pour réaliser une même opération, selon le contexte ou les besoins de l'utilisateur. Une approche classique consiste à regrouper ces différents comportements au sein d'une même classe, à l'aide de conditions, ou à les implémenter directement dans des sous-classes. Cependant, à mesure que le nombre de comportements possibles augmente, cette organisation entraîne une complexification du code, une multiplication des modifications à effectuer et des difficultés de maintenance. Elle peut également engendrer une duplication du code et rendre l'ajout de nouvelles fonctionnalités plus risqué.

### Exemple classique 1 : Application de navigation

Une application de navigation propose initialement un calcul d'itinéraires en voiture, puis évolue pour intégrer de nouveaux modes de déplacement : marche, transports en commun, vélo, etc. Chaque mode nécessitant un algorithme de calcul différent, la classe principale de navigation s'enrichit progressivement de nouvelles conditions et de nouveaux traitements. Elle devient alors volumineuse, difficile à maintenir et fortement couplée aux différents algorithmes. La moindre modification ou l'ajout d'un nouveau mode de déplacement risque ainsi d'affecter du code existant, tout en compliquant le travail collaboratif.

### Exemple classique 2 : Comportements d'une voiture

Dans une application modélisant différents modèles de voitures, les comportements d'accélération et de freinage peuvent varier selon le modèle. Une approche consiste à implémenter ces comportements directement dans chaque sous-classe représentant un modèle de voiture. Cependant, cette organisation entraîne une duplication du code et oblige à redéfinir ces comportements pour chaque nouveau modèle. La gestion des comportements devient alors de plus en plus complexe à mesure que le nombre de modèles augmente, tandis que leur identification et leur modification nécessitent d'examiner plusieurs classes.

[Retour à la table des matières](#table-des-matières)

## 3. Solution

Le principe de la stratégie suggère qu’un programme qui exécute une seule chose de manière spécifique mais de plusieurs façons différentes peut être séparé en plusieurs petits algorithmes, appelés ‘stratégies’, tous liés à une stratégie mère dont elles héritent.

La classe mère agit comme une interface : une classe de stratégie générique dont les classes filles héritent et dont les méthodes peuvent être réécrites pour donner un résultat cohérent avec l’objectif de la stratégie.

Le programme original est lui appelé ‘contexte’, il doit pouvoir stocker une des stratégies et l’exécuter sans avoir à connaître précisément de quelle stratégie il s’agit, du fait que chaque stratégie est encapsulée dans l’interface mère générique. Le contexte est ainsi indépendant des stratégies utilisées et une modification, un ajout ou une suppression d’une d’entre elles n’impacte ni les autres stratégies, ni le contexte.

[Retour à la table des matières](#table-des-matières)

## 4. Structure générique / UML

- Le contexte conserve une référence vers l’une des stratégies concrètes et communique avec cet objet uniquement par l’intermédiaire de l’interface de stratégie.
- L’interface de **stratégie** est commune à toutes les stratégies concrètes. Elle déclare une méthode que le contexte utilise pour exécuter une stratégie.
- Les **stratégies concrètes** implémentent différentes variantes d’un algorithme utilisé par le contexte.
- Le **contexte** appelle la méthode d’exécution sur l’objet de stratégie associé chaque fois qu’il doit exécuter l’algorithme. Le contexte ignore quel type de stratégie il utilise, ainsi que la manière dont l’algorithme est exécuté.
- Le **client** crée un objet de stratégie spécifique et le transmet au contexte. Le contexte propose une méthode de définition (« setter ») qui permet aux clients de remplacer la stratégie associée au contexte, et ce, au moment de l’exécution. 

### Exemple de diagramme de classes UML:

<img width="659" height="543" alt="image" src="https://github.com/user-attachments/assets/145f7b1f-fa0a-40cb-b99a-4c96c5a3b373" />

![Diagramme de classes du patron Stratégie](images/strategie-class-diagram.png)

### Exemple diagramme de séquence pour les mêmes classes :
<img width="669" height="564" alt="image" src="https://github.com/user-attachments/assets/dff6a4ca-2abd-4929-88d7-d015d5a38c80" />


![Diagramme de séquence du patron Stratégie](images/strategie-sequence-diagram.png)

### Exemple de diagramme de classes UML:
<img width="513" height="384" alt="image" src="https://github.com/user-attachments/assets/d3bfdd1d-93b2-4394-a786-8f8cc0cf736e" />


### Exemple diagramme de séquence pour les mêmes classes :
<img width="549" height="428" alt="image" src="https://github.com/user-attachments/assets/93693da7-d655-4cd4-be97-7026964e8e7a" />


### Rôle des différents éléments dans les exemples classiques dans l’exposition du problème :

| **Élément UML**          | **Application de navigation**                                       | **Modèles de voitures**                                                                     |
|--------------------------|---------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| **Client**               | Utilisateur de l'application                                        | Code utilisant les différents modèles de voitures                                          |
| **Context**              | Classe principale de navigation                                     | Classe `Car`                                                                                |
| **Strategy (interface)** | Interface commune des algorithmes de calcul d'itinéraires           | Interface définissant `accelerate()` et `brake()`                                           |
| **ConcreteStrategies**   | Algorithmes de calcul : voiture, marche, vélo, transports en commun | Différentes implémentations des comportements d'accélération et de freinage selon le modèle |

[Retour à la table des matières](#table-des-matières)

## 5. Où l'appliquer

Le modèle Stratégie est à appliquer si:
- Votre programme utilise plusieurs variante d’un même algorithme
- Votre programme bascule régulièrement entre ces différentes variantes
- Vous souhaitez isoler les algorithmes et leur contrôleur

[Retour à la table des matières](#table-des-matières)

## 6. Exemple précis d'implémentation 
### Implémentation en Java

Voici un exemple d’implémentation du modèle Stratégie en Java. Le programme permet de prendre en entrée deux nombres binaires et d’effectuer différentes opérations, ces 3 paramètres donnés par l’utilisateur à travers l’entrée standard.
En Java, La stratégie mère est représentée par une interface qui est implementée par les classes filles, le contexte stocke dans un champ de type Stratégie la stratégie concrète saisie par l’utilisateur.

```java
interface Strategie{
   String execute(String a, String b);
}


public class StrategieConcreteOR implements Strategie{

   @Override
   public String execute(String a, String b) {
       if(a.length() != b.length()) System.err.println("Les paramètres doivent être de même taille");
       if(!a.matches("^[01]+")) System.err.println("Le paramètre 'a' doit contenir uniquement des 0 et des 1");
       if(!b.matches("^[01]+")) System.err.println("Le paramètre 'b' doit contenir uniquement des 0 et des 1");

       StringBuilder res = new StringBuilder();
       for (int i =0; i<a.length(); i++){
           if (a.charAt(i) == '1' || b.charAt(i) == '1') res.append('1');
           else res.append('0');
       }
       return res.toString();
   }
}


public class StrategieConcreteAND implements Strategie{

   @Override
   public String execute(String a, String b) {
       if(a.length() != b.length()) System.err.println("Les paramètres doivent être de même taille");
       if(!a.matches("^[01]+")) System.err.println("Le paramètre 'a' doit contenir uniquement des 0 et des 1");
       if(!b.matches("^[01]+")) System.err.println("Le paramètre 'b' doit contenir uniquement des 0 et des 1");

       StringBuilder res = new StringBuilder();
       for (int i =0; i<a.length(); i++){
           if (a.charAt(i) == b.charAt(i)) res.append(a.charAt(i));
           else res.append('0');
       }
       return res.toString();
   }
}


public class StrategieConcreteXOR implements Strategie{

   @Override
   public String execute(String a, String b) {
       if(a.length() != b.length()) System.err.println("Les paramètres doivent être de même taille");
       if(!a.matches("^[01]+")) System.err.println("Le paramètre 'a' doit contenir uniquement des 0 et des 1");
       if(!b.matches("^[01]+")) System.err.println("Le paramètre 'b' doit contenir uniquement des 0 et des 1");

       StringBuilder res = new StringBuilder();
       for (int i =0; i<a.length(); i++){
           if (a.charAt(i) == '1' && b.charAt(i) == '0') res.append('1');
           else if (a.charAt(i) == '0' && b.charAt(i) == '1') res.append('1');
           else res.append('0');
       }
       return res.toString();
   }
}


public class Contexte {
   private Strategie strategie;

   void setStrategie(Strategie strategie){
       this.strategie = strategie;
   }

   String executerStrategie(String a, String b){
       return strategie.execute(a,b);
   }
}


import java.util.Scanner;

public class Main {
   public static void main(String[] args){
       Contexte contexte = new Contexte();

       Scanner scanner = new Scanner(System.in);

       System.out.println("Saisissez a: ");
       String a = scanner.next();

       System.out.println("Saisissez b: ");
       String b = scanner.next();

       System.out.println("Saisissez l'action (OR/AND/XOR): ");
       String action = scanner.next();

       switch (action){
           case "OR": contexte.setStrategie(new StrategieConcreteOR()); break;
           case "AND": contexte.setStrategie(new StrategieConcreteAND()); break;
           case "XOR": contexte.setStrategie(new StrategieConcreteXOR()); break;
           default: System.err.println("Action inconnue"); break;
       }

       System.out.println(contexte.executerStrategie(a,b));
   }
}

```

[Retour à la table des matières](#table-des-matières)

## 7. Avantages et inconvénients

| **Avantages** | **Inconvénients** |
| ------------- | ----------------- |
| Possible remplacer les algorithmes utilisés au sein d’un objet lors de l’exécution. | Si on ne dispose que de quelques algorithmes qui évoluent rarement, il n’y a aucune raison valable de complexifier inutilement le programme en ajoutant les classes et interfaces qu’implique ce patron de conception. |
| Permet d'isoler les détails d’implémentation d’un algorithme du code qui l’utilise. | Les *clients* doivent connaître les différences entre les différentes stratégies pour être en mesure de choisir celle qui convient. |
| Permet de remplacer l’héritage par la composition. | De nombreux langages de programmation modernes prennent en charge les types fonctionnels, ce qui permet de définir différentes versions d’un algorithme sous forme de fonctions anonymes. C’est possible alors d’utiliser ces fonctions exactement comme on aurait utilisé des objets « stratégie », sans pour autant alourdir le code avec des classes et des interfaces supplémentaires. |
| Principe « ouvert/fermé » (Open/Closed Principle de SOLID) : possibilité d'introduire de nouvelles stratégies sans avoir à modifier le contexte. | |

[Retour à la table des matières](#table-des-matières)

## 8. Sources

1. [Strategy – Refactoring Guru](https://refactoring.guru/design-patterns/strategy)
2. [Strategy Pattern – Wikipedia](https://en.wikipedia.org/wiki/Strategy_pattern)
3. [Strategy Design Pattern – GeeksforGeeks](https://www.geeksforgeeks.org/system-design/strategy-pattern-set-1/)
4. [Algorithmique avancée – Mickaël Martin-Nevot (PDF)](https://www.mickael-martin-nevot.com/univ-amu/iut/but-informatique/qualite-de-developpement/?:s45-cm4-1-algorithmique-avancee.pdf)


[← Retour à l'accueil du Wiki](Home) | [Page suivante : Objet composant →](Objet-composant)
