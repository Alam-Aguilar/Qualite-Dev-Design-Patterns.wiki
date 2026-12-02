
# Patron de conception Objet composite

> **Catégorie :** Structure.

## Table des matières

- [1. Définition](#1-définition)
- [2. Exposition du problème](#2-exposition-du-problème)
- [3. Solution](#3-solution)
- [4. Structure générique / UML](#4-structure-générique--uml)
- [5. Où l'appliquer](#5-où-lappliquer)
- [6. Exemple précis d'implémentation](#6-exemple-précis-dimplémentation)
  - [6.1 Pseudo-code](#61-pseudo-code)
  - [6.2 Implémentation en Java](#62-implémentation-en-java)
- [7. Avantages et inconvénients](#7-avantages-et-inconvénients)
- [8. Sources](#8-sources)

---

## 1. Définition: 

Composite est un patron de conception structurel qui permet d’agencer les objets dans des arborescences afin de pouvoir traiter celles-ci comme des objets individuels.

## 2. Exposition du problème

Prenons les deux objets suivants : Produits et Boites. Une boîte peut contenir plusieurs produits ainsi qu’un certain nombre de boîtes plus petites. Ces petites boîtes peuvent également contenir quelques produits ou même d’autres boîtes encore plus petites, et ainsi de suite.

## 3. Solution

Le principe de l’objet composite suggère que de par une interface commune içi Component qui a la méthode execute() pour : 

- La Leaf : execute seulement.  
- Le Composite : utilise la récursivité pour parcourir les enfants et appelle execute a chaque enfant et reparcourt si c’est encore un Composite.

Comme ça, pas besoin de savoir ce qu'il y a dans le Composite, le calcul de execute() se balade dans toute l’arborescence.

## 4. Structure Générique / UML

<img width="469" height="637" alt="image" src="https://github.com/user-attachments/assets/5c9fa633-27e9-4f58-8cf2-ac8885b9bfb9" />


## 5. Où l’appliquer

Le modèle des objets composites est appliqué si : 

- On veut savoir le nombre de fichiers dans une arborescence (dossier/fichier) autres exemples possibles.  
- Quand on veut déléguer tout le travail aux enfants  
- Quand on gère de la même façon la Leaf et le Composite

## 6. Exemple précis d'implémentation : Implémentation en Java

```
public interface Component {  
    int getFichier();  
    void afficher(String indentation);  
}

public class Leaf implements Component {  
    private String nom;  
    private int nbfichier;

    public Leaf(String nom, int nbfichier) {  
        this.nbfichier \= nbfichier;  
        this.nom \= nom;  
    }

    @Override  
    public int getFichier() {  
        return nbfichier;  
    }

    @Override  
    public void afficher(String indentation) {  
        System.out.println(indentation \+ nom \+ " : nombre de fichier : " \+ nbfichier);  
    }  
}

import java.util.ArrayList;  
import java.util.List;

public class Composite implements Component {  
    private String nom;  
    private List\<Component\> enfants \= new ArrayList\<\>();

    public void ajouter(Component c) { enfants.add(c); }  
    public void retirer(Component c) { enfants.remove(c); }

     public Composite(String nom) {  
        this.nom \= nom;  
    }

    @Override  
    public int getFichier() {  
        int nbfichier \= 0;  
        for (Component c : enfants) {  
            nbfichier \+= c.getFichier(); // fichier ou dossier (on ne sais pas lequel)  
        }  
        return nbfichier;  
    }

    @Override  
    public void afficher(String indentation) {  
        System.out.println(indentation \+ "Dossier : " \+ nom \+ "(total : " \+ getFichier() \+ ")");  
        for (Component c : enfants) {  
            c.afficher(indentation \+ "    ");  
        }  
    }  
}

public class Main {  
    public static void main(String\[\] args) {

        Leaf notes   \= new Leaf("Notes", 3);  
        Leaf cours   \= new Leaf("Cours", 5);  
        Leaf code    \= new Leaf("Code", 10);  
        Leaf rapport \= new Leaf("Rapport", 2);  
        Leaf images  \= new Leaf("Images", 12);  
        Leaf musique \= new Leaf("Musique", 8);

        Composite projets \= new Composite("Projets");  
        projets.ajouter(code);  
        projets.ajouter(rapport);  
        Composite documents \= new Composite("Documents");  
        documents.ajouter(cours);  
        documents.ajouter(projets);       // dossier dans un dossier  
        Composite medias \= new Composite("Medias");  
        medias.ajouter(images);  
        medias.ajouter(musique);

        Composite racine \= new Composite("Racine");  
        racine.ajouter(notes);  
        racine.ajouter(documents);  
        racine.ajouter(medias);

        racine.afficher("");  
        System.out.println("Nombre total de fichiers : " \+ racine.getFichier());  
    }  
}
```

## 7. Avantages et Inconvénients 

| Avantages | Inconvénients |
| ----- | ----- |
|  Vous pouvez travailler dans des structures arborescentes complexes plus facilement en utilisant les avantages du polymorphisme et de la récursivité. *Principe ouvert/fermé*. Vous pouvez introduire de nouveaux types d’éléments dans l’application qui pourront directement être intégrés dans l’arborescence, sans avoir à réécrire l’existant.   |  Vous rencontrerez parfois des difficultés pour définir une interface commune à certaines classes dont les fonctionnalités sont trop différentes. Dans certains scénarios, vous devez créer une interface composant bien trop générique, rendant le fonctionnement difficile à comprendre.  |

## 8. Sources

1. [Refactoring Guru - Composite](https://refactoring.guru/fr/design-patterns/composite)



---

[← Retour à l'accueil du Wiki](Home) | [← Page précédente : Stratégie](Strategie)
