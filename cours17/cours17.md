# Références

Nous avons menti en vous disant que les objets et les tableaux sont des variables comme les autres. Enfin, nous n'avons pas dit toute la vérité. Cet « oubli » nous a permis de nous concentrer sur l'essentiel, mais maintenant il est temps d'expliquer tous les détails techniques. Contrairement aux variables de type primitif, les objets et les tableaux sont des *références*. Ils ne contiennent pas directement une valeur, mais *l'adresse* d'une zone de mémoire qui à son tour contient les valeurs. L'opérateur `new` alloue une zone de taille nécessaire pour stocker un objet ou un tableau et renvoie l'adresse de cette zone que nous plaçons dans une variable.

```java
int x = 3;
int[] tab = new int[3];
tab[0] = 2; tab[1] = 5; tab[2] = 3;
Ball ball = new Ball(0, 0, 20);
```

![Variables de type primitif et références](cours17/vars_and_refs.png)

Cela peut vous sembler un détail sans importance, mais si vous l'ignorez, vous pouvez avoir des mauvaises surprises.

Commençons par une manipulation simple de variables de type primitif :

```java
int x;
int y;

x = 2;
y = x;
y++;

println(x, y);
```

Sans surprise, `x` vaut 2 et `y` vaut 3.

![Affectation avec types primitifs](cours17/affectation_int.png)

Tentons maintenant une manipulation équivalente avec des tableaux.

```java
int[] tx, ty;

tx = new int[3];
tx[0] = 1; tx[1] = 2; tx[2] = 3;
ty = tx;
for (int i = 0; i < ty.length; i++) {
  ty[i]++;
}

println(tx);
println(ty);
```

Sans surprise, les valeurs dans `ty` changent, mais aussi celles dans `tx`, ce qui pourrait nous paraître étrange au début. L'affectation `ty = tx` fait exactement ce qu'elle est censé faire : elle recopie dans `ty` le contenu de `tx`. Sauf que ce contenu n'est pas le tableau lui-même mais une référence (l'adresse du tableau). Ainsi il n'y a pas de nouveau tableau crée et les deux variables « pointent » vers le même tableau.

![Affectation avec des tableaux](cours17/affectation_tab.png)

Si notre but est de recopier un tableau dans un autre, voici comment il faut s'y prendre :

```java
ty = new int[tx.length];
for (int i = 0; i < tx.length; i++) {
  ty[i] = tx[i];
}
```

Maintenant nous avons deux tableaux différents qui contiennent les mêmes valeurs. Si on modifie l'un des deux
```java
for (int i = 0; i < ty.length; i++) {
  ty[i]++;
}
```
l'autre ne change pas.

![Copie de tableaux](cours17/copy_tab.png)

La même chose se passe avec les objets :

```java
Ball b1, b2;

void setup() {
  size(200, 200);
  b1 = new Ball(0, 100);
  b2 = b1;
}

void draw() {
  background(255);
  b2.bouger();
  b1.dessiner();
  b2.dessiner();
}

class Ball {
  int x, y;

  Ball(int x, int y) {
    this.x = x;
    this.y = y;
  }

  void bouger() {
    x = (x + 1) % width;
  }

  void dessiner() {
    ellipse(x, y, 20, 20);
  }
}
```

On peut s'attendre de voir 2 balles, une immobile et une qui bouge, mais en réalité les deux variables pointent vers le même objet qu'on bouge une fois et on dessine deux fois dans `draw()`.

![Affectation avec objets](cours17/affectation_obj.png)

---

**Exercice 17.1** Prédisez le résultat de l'exécution de chaque morceau de code. Testez votre prédiction et expliquez le résultat.

*Rappel* : Les arguments d'une fonction sont des variables locales qu'on initialise avec les paramètres passées dans l'appel.

```java
void modifInt(int arg) {
  arg++;
}

void setup() {
  int x = 10;
  modifInt(x);
  println(x);
}
```

```java
void modifTab(int[] arg) {
  for (int i = 0; i < arg.length; i++) {
    arg[i]++;
  }
}

void setup() {
  int[] tab = {1, 2, 3};
  modifTab(tab);
  println(tab);
}
```

```java
void modifObj(Ball arg) {
  arg.bouger();
}

void setup() {
  Ball b = new Ball(0, 50);
  b.dessiner();
  for (int i = 0; i < 50; i++) {
    modifObj(b);
  }
  b.dessiner();
}
```

```java
void modifTab(int[] arg) {
  arg = new int[3];
  for (int i = 0; i < 3; i++) {
    arg[i] = 1;
  }
}

void setup() {
  int[] tab = {1, 2, 3};
  modifTab(tab);
  println(tab);
}
```

---

**Exercice 17.2** Dessinez un schéma (avec papier et crayon) permettant de visualiser un tableau d'objets dans la mémoire.

```java
Ball[] balls = new Ball[3];
for (int i = 0; i < 3; i++) {
  balls[i] = new Ball(10 * i, 10 * i);
}
```

---

![Pointers](cours17/pointers.png)

<small>Source [xkcd](https://xkcd.com/138/)</small>


# Fonctions *Processing* sur les tableaux

Nous avons encore menti. Enfin, en quelque sorte. Il est définitivement vrai que lorsqu'un tableau est créé, sa taille ne peut plus varier. Nous avons indiqué à *Processing* combien nous avions besoin de mémoire, et il a alloué cette taille précisément. Cependant, rien ne nous empêche, si on a besoin de plus de place par exemple, de recréer un autre tableau, de copier l'ancien dedans, et d'utiliser les nouvelles cases pour y stocker plus de valeurs.

```java
int[] scores = new int[2];
...
// un nouveau joueur arrive
int n = scores.length;
int[]  nouveauxScores = new int[n + 1];
for (int i = 0; i < n; i++) {
  nouveauxScores[i] = scores[i];
}
nouveauxScores[n] = 0;
scores = nouveauxScores;
```

Avec nos nouvelles connaissances sur les références, il n'est pas difficile de comprendre ce qu'il se passe. La dernière ligne est la plus importante. C'est elle qui nous permet de continuer à utiliser la même variable pour stocker les scores.

*Processing* nous offre de nombreuses fonctions permettant de manipuler les tableaux et leur taille : `shorten()` (raccourcir), `concat()` (joindre deux tableaux), `append()` (ajouter à un tableau), `splice()` (découper des tableaux), `expand()` (agrandir). Ces fonctions nous évitent d'écrire plusieurs lignes de code à chaque fois qu'on veut faire ce genre de manipulation. Par exemple le code ci-dessus peut être remplacé par :

```java
scores = append(scores, 0);
```

Utilisez ces fonctions, mais n'oubliez pas que derrière chaque appel se cache une ré-allocation et copie des éléments, opérations qui peuvent coûter cher sur des tableaux de grande taille.

Il existe aussi des fonctions pour changer l'ordre des éléments stockés dans les tableaux : `sort()` pour réaliser des tris et `reverse()` pour inverser l'ordre par exemple. Nous vous laissons regarder les détails de ces opérations dans la documentation.

Ici nous allons voir un exemple simple d'utilisation de `append()` pour agrandir un tableau. Cet exemple commence avec un tableau d'un unique objet. Chaque fois que la souris est pressée, un nouvel objet est créé et ajouté à la fin du tableau.

---

**Exemple 17.1** Redimensionner un tableau avec `append()`.

```java
Balle[] balles = new Balle[1];

void setup() {
  size(200, 200);
  frameRate(30);
  balles[0] = new Balle(50, 0, 10);
}

void draw() {
  background(100);
  for (int i = 0; i < balles.length; i++) {
    balles[i].bouger();
    balles[i].dessiner();
  }
}

void mousePressed() {
  Balle b = new Balle(mouseX, mouseY, 10);
  balles = (Balle[]) append(balles, b);
  // Voici la fonction append() qui ajoute un élément (ici b) à la fin d'un tableau donné
  // (ici balles). Il faut faire très attention à remplacer l'ancien tableau (qui n'a pas
  // changé de taille) par le nouveau créé par append() et renvoyé en résultat, ce qui
  // explique le signe = utilisé. De plus si les éléments du tableau sont des objets,
  // il faut re-préciser le type du tableau avec une projection (plus souvent appelée "cast"),
  // en plaçant ce type entre parenthèses après le signe =.
}
```

```java
float gravite = 0.1;

class Balle {
  float x;
  float y;
  float v;
  float w;

  Balle(float x, float y, float w) {
    this.x = x;
    this.y = y;
    this.w = w;
    v = 0;
  }

  void bouger() {
    // Ajoute la gravite à la vitesse.
    v += gravite;
    // Ajouter la vitesse à la position
    y += v;
    if (y > height) {
      v = v * -0.95;
      y = height;
    }
  }

  void dessiner() {
    fill(255);
    noStroke();
    ellipse(x, y, w, w);
  }
}
```

Un autre moyen d'avoir un tableau « redimensionnable » consiste à utiliser un objet spécial nommé `ArrayList`, mais nous en parlerons par la suite.


# Les mille et un Chips

**Exercice 17.3.** Il est temps de multiplier les Chips ou plutôt vos propres créatures ! Voici quelques idées :

  * Réalisez une classe qui permet de dessiner vos créatures. Elle doit être paramétrable, de façon à produire des objets d'une taille donnée, à une position donnée, avec une couleur principale distincte. Chaque créature pourrait éventuellement être composée de plusieurs parties (pensez aux serpents ou aux LEDs de Chip).
  * Dans un programme principal instanciez au moins <a title="En binaire !">1001</a> objets de petite taille que vous placerez à des positions aléatoires.
  * Animez vos créatures. Ajoutez à votre classe des attributs (par exemple vitesse, direction, accélération etc.) et des méthodes (par exemple se déplacer en ligne droite, accélérer, ralentir, rebondir du bord de la fenêtre ou passer de l'autre coté, se déplacer vers une position donnée etc.). Que ça bouge !
  * Faites réagir vos créatures à la souris, faites-les interagir entre elles et créer un mouvement collectif.

*Devoir à rendre sur [Euréka](https://eureka.univ-lehavre.fr/mod/assignment/view.php?id=53257)*
