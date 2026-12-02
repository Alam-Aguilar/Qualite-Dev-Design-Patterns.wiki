
# Patron de conception Stratégie (Strategy Pattern)

> **Catégorie :** Patron comportemental (Behavioral Design Pattern)

## Table des matières

- [1. Définition](#1-définition)
- [2. Exposition du problème](#2-exposition-du-problème)
- [3. Solution](#3-solution)
- [4. Structure générique / UML](#4-structure-générique--uml)
- [5. Où l'appliquer](#5-où-lappliquer)
- [6. Exemple précis d'implémentation](#6-exemple-précis-dimplémentation)
  - [6.1 Implémentation en Java](#61-implémentation-en-java)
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

<!-- Présenter les situations dans lesquelles le patron Stratégie est pertinent -->

[Retour à la table des matières](#table-des-matières)

## 6. Exemple précis d'implémentation

### 6.1 Implémentation en Java

<!-- Insérer le code Java -->

```java
// Insérer le code Java ici
```

[Retour à la table des matières](#table-des-matières)

## 7. Avantages et inconvénients

### Avantages

- <!-- Avantage 1 -->
- <!-- Avantage 2 -->
- <!-- Avantage 3 -->

### Inconvénients

- <!-- Inconvénient 1 -->
- <!-- Inconvénient 2 -->
- <!-- Inconvénient 3 -->

[Retour à la table des matières](#table-des-matières)

## 8. Sources

1. [Titre de la source](https://exemple.com)
2. [Documentation officielle](https://exemple.com)
3. [Autre référence](https://exemple.com)

---

[← Retour à l'accueil du Wiki](Home) | [Page suivante : Objet composant →](Objet-composant)
