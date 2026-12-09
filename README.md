# Mathématique — Analyse (L1)

Ce dépôt regroupe les démonstrations détaillées des théorèmes fondamentaux abordés au cours de la licence de mathématiques. L'objectif est de formaliser rigoureusement les preuves vues en cours et en travaux dirigés, de travailler la rédaction en LaTeX et de maintenir une base claire pour les révisions.

## Sommaire des démonstrations

### Analyse réelle (L1)

- **Théorème fondamental de l'analyse** : dérivabilité de l'intégrale à borne supérieure variable et calcul via les primitives.
- **Théorème des bornes atteintes (Weierstrass)** : compacité séquentielle sur un segment via Bolzano-Weierstrass.
- **Condition nécessaire d'extremum local** : annulation de la dérivée pour un extremum intérieur.
- **Théorème de Rolle** : existence d'un point à dérivée nulle entre deux points de même valeur.
- **Théorème des accroissements finis (TAF)** : égalité des accroissements finis et application à la monotonie.
- **Formule de Taylor-Lagrange** : approximation polynomiale et forme explicite du reste.
- **Théorème des valeurs intermédiaires** : toute valeur comprise entre $f(a)$ et $f(b)$ est atteinte par une fonction continue sur $[a, b]$ (preuve par dichotomie).
- **Théorème de Heine** : toute fonction continue sur un segment est uniformément continue (preuve par l'absurde et Bolzano-Weierstrass).
- **Inégalité des accroissements finis** : si $|f'| \le M$ sur $]a, b[$, alors $|f(b) - f(a)| \le M(b - a)$ ; corollaires : dérivée nulle $\Rightarrow$ fonction constante, dérivée positive $\Rightarrow$ fonction croissante.

### Algèbre linéaire (L1-L2)

- Théorème du rang pour les applications linéaires en dimension finie.
- Formule de Grassmann.
- Propriétés fondamentales des projecteurs et sous-espaces vectoriels supplémentaires.

### Arithmétique et structures

- Théorème de Bézout et lemme de Gauss.
- Théorème fondamental de l'arithmétique (existence et unicité de la décomposition en facteurs premiers).

## Fichiers

- `theoreme-analyse.tex` : source LaTeX de toutes les démonstrations d'analyse ci-dessus.
- `different theoreme approche en premiere annee.pdf` : version PDF compilée du document.
- `README.md` : description et index du projet.

## Compilation du PDF

Le PDF est compilé automatiquement par une GitHub Action (`.github/workflows/build-latex.yml`) à chaque modification de `theoreme-analyse.tex` : elle compile le document avec LaTeX et met à jour le PDF dans le dépôt. En local, compiler avec `pdflatex` (deux passages pour la table des matières) :

```sh
pdflatex theoreme-analyse.tex
pdflatex theoreme-analyse.tex
```
