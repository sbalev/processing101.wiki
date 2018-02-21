# Tableaux d'objets

Et oui ! Après tout cela nous n'avons pas encore répondu à la question que nous nous avons posée au début du cours précédent : comment faire un programme qui dessine 100 objets voiture.

L'une des caractéristiques les plus intéressantes lorsqu'on combine l'approche orienté objet et les tableaux est la simplicité avec laquelle on fait passer un programme de 10 objets à 100 ou même à 10000. En fait, si nous avons été soigneux, nous n'aurons pas à changer la classe `Voiture`. Une classe ne se soucie pas du nombre d'objets créés à partir d'elle. Donc en considérant que nous conservons le code de la classe `Voiture` tel quel, regardons comment nous pourrions étendre notre programme principal pour utiliser plus de voitures. Nous allons nous baser sur l'exemple 13.3. Utilisez le code suivant dans l'onglet principal,  :

```java
Voiture maVoiture;

void setup() {
  size(400, 400);
  maVoiture = new Voiture(100, height / 2, 1, color(255, 0, 0), 40);
}

void draw() {
  background(0);
  maVoiture.dessiner();
  maVoiture.bouger();
}
```

Et la classe `Voiture` dans un onglet approprié :

```java
class Voiture {
  // attributs
  float x, y;
  float vitesse;
  color couleur;
  float taille;

  // constructeurs
  Voiture() {
    x = 0;
    y = height / 2;
    vitesse = 1;
    couleur = color(255, 0, 0);
    taille = 50;
  }

  Voiture(float x, float y, float vitesse, color couleur, float taille) {
    this.x = x;
    this.y = y;
    this.vitesse = vitesse;
    this.couleur = couleur;
    this.taille = taille;
  }

  // méthodes
  void dessiner() {
    rectMode(CENTER);
    fill(couleur);
    rect(x, y, taille, taille / 2);
  }

  void bouger() {
    x = (x + vitesse) % width;
  }
}
```

Nous allons suivre trois étapes pour modifier le code ci-dessus afin d'utiliser les tableaux :

#### Avant

1. Déclarer la voiture :

    ```java
    Voiture maVoiture;
    ```

2. Initialiser la voiture :

    ```java
    maVoiture = new Voiture(0, height/2, 1, color(255, 0, 0), 30);
    ```

3. Activer la voiture en appelant des méthodes :

    ```java
    maVoiture.dessiner();
    maVoiture.bouger();
    ```

#### Après

1. Déclarer les voitures :

    ```java
    Voiture[] voitures = new Voiture[100];
    ```

2. Initialiser chaque voiture du tableau :

    ```java
    for (int i = 0; i < voitures.length; i++) {
      voitures[i] = new Voiture(0, i * 4, random(1, 5), color(i * 2), 8);
    }
    ```

3. Activer chaque voiture du tableau en appelant ses méthodes :

    ```java
    for (int i = 0; i < voitures.length; i++) {
      voitures[i].dessiner();
      voitures[i].bouger();
    }
    ```

Et voici l'exemple complet.

---

**Exemple 16.1.** 100 voitures.

```java
Voiture[] voitures = new Voiture[100];

void setup() {
  size(400, 400);
  for (int i = 0; i < voitures.length; i++) {
    voitures[i] = new Voiture(0, i * 4, random(1, 5), color(i * 2), 8);
  }
}

void draw() {
  background(255);
  for (int i = 0; i < voitures.length; i++) {
    voitures[i].dessiner();
    voitures[i].bouger();
  }
}
```

---

**Exercice 16.1.** Changez l'exemple précédent pour qu'il dessine et fasse bouger 200 voitures. Combien de changements avez-vous fait ?

---

# Objets interactifs

Quand nous avons appris à utiliser les variables (cours 4) et les conditionnelles (cours 6 et 7), nous avons programmé un mécanisme simple de *rollover* (exercice 7.4). Un rectangle apparaît dans une fenêtre et change de couleur quand la souris passe dessus. Le code suivant réutilise ce fonctionnement mais le transforme en objet `Bande`. Bien qu'il y ait 10 objets `Bande`, chacun répond individuellement à la souris avec sa propre méthode `rollover()` :

```java
void rollover(float mx, float my) {
  mouse = (mx > x && mx < x + w);
}
```

Cette méthode regarde si un point (`mx`,`my`) est contenu dans une bande verticale. Une variable booléenne `mouse` est donc réglée à vrai si le point est contenu dans la bande. Quand on crée un objet qui possède un comportement binaire, on utilise couramment des variables booléennes. Par exemple, une voiture peut être en route ou arrêtée, Chip peut être heureux ou triste, etc.

Cette variable `mouse` est utilisée dans une conditionnelle au sein d'une méthode d'affichage pour déterminer la couleur de la bande verticale :

```java
void dessiner() {
  if (mouse) {
    fill(255);
  } else {
    fill(255, 100);
  }
  noStroke();
  rect(x, 0, w, height);
}
```

Quand nous appellerons la fonction `rollover()`, nous passerons les coordonnées de la souris comme arguments :

```java
bandes[i].rollover(mouseX, mouseY);
```

Bien sûr, nous aurions directement pu utiliser `mouseX` et `mouseY` dans `rollover()` sans passer de paramètres. Mais nous aurons plus de flexibilité par la suite avec ces paramètres, car nous pourrions décider d'activer le rollover non pas quand la souris passe sur la bande, mais quand un autre objet passe. Ainsi notre code devient plus *réutilisable*.

Voici le code complet des « bandes interactives » :

---

**Exemple 16.2.** Bandes interactives

```java
Bande[] bandes = new Bande[10];

void setup() {
  size(200, 200);
  for (int i = 0; i < bandes.length; i++) {
    bandes[i] = new Bande();
  }
}

void draw() {
  background(100);
  for (int i = 0; i < bandes.length; i++) {
    bandes[i].bouger();
    bandes[i].rollover(mouseX, mouseY);
    bandes[i].afficher();
  }
}
```

```java
class Bande {
  float x;
  float v;
  float w;
  boolean mouse;

  Bande() {
    x = 0;
    v = random(1);
    w = random(10, 30);
    mouse = false;
  }

  void afficher() {
    if(mouse) {
      fill(255);
    } else {
      fill(255, 100);
    }
    noStroke();
    rectMode(CORNER);
    rect(x, 0, w, height);
  }

  void bouger() {
    x += v;
    if(x > width) x = -w;
  }

  void rollover(float mx, float my) {
    mouse = (mx > x && mx < x + w);
  }
}
```

---

**Exercice 16.2.** Organisez une rencontre entre une voiture et les bandes interactives. Au lieu de réagir à la souris, les bandes vont changer leur couleur quand le centre de la voiture est dedans. Comme nous avons pris le soin d'écrire un code réutilisable, vous n'avez pas à changer les classes `Bande` et `Voiture` et vous pouvez les utiliser telles quelles. Elle n'est pas belle la vie orientée objet ?

---

**Exercice 16.3.** Et pourquoi se limiter à une seule voiture ? Maintenant qu'on maîtrise les tableaux, rien n'est impossible ! Invitez plusieurs voitures à la fête.

---

**Exercice 16.4.** Écrivez une classe `Bouton` interrupteur. Un bouton doit savoir quand la souris est pressée dans la zone qui le représente et changer de couleur à ce moment. Créez des objets bouton de position, taille et couleur différents en utilisant un tableau de boutons. Avant de créer le code de l'onglet principal, esquissez la classe `Bouton`. Assumez que le bouton est éteint au démarrage. Voici un point de départ :

```java
class Bouton {
  float x;
  float y;
  float w;
  float h;
  boolean on;

  Bouton(float x, float y, float w, float h) {
    this.x = x;
    this.y = y;
    this.w = w;
    this.h = h;
    on = ___;
  }

  ___
  ___
  ___
  ...
}
```

---
