# Mathématique — Analyse

Démonstrations détaillées des théorèmes d'analyse réelle de première année de licence, rédigées en LaTeX et en français. Chaque preuve est rédigée rigoureusement, dans le but de formaliser les résultats vus en cours et en travaux dirigés et de disposer d'une base claire pour les révisions.

## Sommaire

### Théorème fondamental de l'analyse

- Dérivabilité de l'intégrale à borne supérieure variable : toute primitive d'une fonction continue.
- Calcul d'une intégrale via les primitives : $\int_a^b f(t)\,dt = G(b) - G(a)$.

### Piliers de l'analyse réelle en L1

- Théorème des bornes atteintes (Weierstrass) : une fonction continue sur un segment est bornée et atteint ses bornes.
- Condition nécessaire d'extremum local : la dérivée s'annule en un extremum intérieur.
- Théorème de Rolle : existence d'un point à dérivée nulle entre deux points de même valeur.
- Théorème des accroissements finis : $f(b) - f(a) = f'(c)(b - a)$ pour un $c \in {]a, b[}$.
- Formule de Taylor-Lagrange : approximation polynomiale et forme explicite du reste.

### Continuité sur un segment et accroissements finis

- Théorème des valeurs intermédiaires : toute valeur comprise entre $f(a)$ et $f(b)$ est atteinte par une fonction continue sur $[a, b]$ (preuve par dichotomie).
- Théorème de Heine : toute fonction continue sur un segment est uniformément continue (preuve par l'absurde et Bolzano-Weierstrass).
- Inégalité des accroissements finis : si $|f'| \le M$ sur $]a, b[$, alors $|f(b) - f(a)| \le M(b - a)$ ; corollaires : dérivée nulle $\Rightarrow$ fonction constante, dérivée positive $\Rightarrow$ fonction croissante.

## Fichiers

- `theoreme-analyse.tex` : source LaTeX de toutes les démonstrations ci-dessus.
- `different theoreme approche en premiere annee.pdf` : version PDF compilée du document.
- `README.md` : présentation du dépôt.

## Compiler le document

Avec une installation LaTeX complète, deux passages sont nécessaires pour la table des matières :

```sh
pdflatex theoreme-analyse.tex
pdflatex theoreme-analyse.tex
```

Le PDF produit est `theoreme-analyse.pdf` ; il correspond au fichier `different theoreme approche en premiere annee.pdf` du dépôt.

## Voir aussi

L'intégrale de Gauss en 3D, avec sa démonstration en LaTeX, sa preuve formelle en Lean et sa vérification numérique en C, fait l'objet d'un dépôt séparé : [ising3D/gauss-3d](https://github.com/ising3D/gauss-3d).
