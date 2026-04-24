# FONTION

Application web educative moderne pour tracer, analyser et comprendre des fonctions mathematiques dans un repere cartesien.

## Ce que fait l application

FONTION est pensee pour les eleves. On peut y :

- saisir une fonction avec une notation naturelle de cahier (`x²`, `2x`, `sin x`, `√x`, `|x|`, `e^x`, `f(x)=...`)
- visualiser le graphe dans un repere propre avec axes visibles, graduations, zoom et deplacement
- identifier automatiquement le type de fonction
- decomposer les expressions composees sans pretendre tout classer parfaitement
- afficher le domaine, les restrictions, les asymptotes, les zeros et l ordonnee a l origine
- expliquer pas a pas comment on trouve l ensemble de definition
- s entrainer avec des exercices par niveau, indices, et corrections cachees par defaut

## Experience eleve

L interface cherche volontairement a ressembler a un carnet de maths plutot qu a un outil de programmation :

- un champ principal de saisie
- des exemples cliquables
- un clavier mathematique
- une previsualisation naturelle de l expression
- un panneau pedagogique pour le domaine
- une zone d exercices avec correction masquee tant que l eleve ne la demande pas

## Stack technique

- React 19
- TypeScript
- Vite
- Tailwind CSS v4
- math.js
- SVG maison pour le rendu du graphe

Le graphe est rendu en SVG natif plutot qu avec une bibliotheque de charting generique. Cela facilite la gestion des axes mathematiques, des discontinuites, des asymptotes, du zoom, du pan et de l export PNG.

## Fonctionnalites principales

- Saisie naturelle :
  - `x² -> x^2`
  - `x³ -> x^3`
  - `2x -> 2*x`
  - `x(x+1) -> x*(x+1)`
  - `√x -> sqrt(x)`
  - `sin x -> sin(x)`
  - `f(x)=... -> ...`
  - support de `²`, `³`, `√`, `π`, `|x|`
- Classification automatique :
  - classification honnete avec fallback compose / general quand necessaire
  - decomposition recursive des fonctions imbriquees
  - lineaire / affine
  - quadratique
  - cubique
  - polynomiale
  - rationnelle
  - puissance
  - racine
  - valeur absolue
  - exponentielle
  - logarithmique
  - trigonometrique
  - trigonometrique reciproque
  - hyperbolique
  - composee
  - par morceaux
  - generale
- Analyse mathematique :
  - domaine
  - restrictions
  - discontinuities
  - asymptotes
  - zeros
  - ordonnee a l origine
  - symetrie
  - periodicite simple
  - derivee symbolique
- Explication pas a pas du domaine :
  - identification de la famille
  - choix de la regle
  - resolution de la restriction
  - conclusion finale
- Exercices :
  - generation dynamique et continue
  - niveaux facile / moyen / difficile
  - verification de reponse
  - indice
  - etapes
  - correction complete masquee par defaut
- UI :
  - bilingue FR / EN
  - responsive
  - mode sombre
  - historique recent
  - export PNG du graphe

## Installation

```bash
npm install
```

## Lancer en developpement

```bash
npm run dev
```

## Construire pour la production

```bash
npm run build
```

## Verifier le lint

```bash
npm run lint
```

## Structure du projet

```text
src/
  components/
    ControlPanel.tsx
    DomainStepsPanel.tsx
    ExercisesPanel.tsx
    GraphPanel.tsx
    InfoPanel.tsx
    MathKeypad.tsx
  data/
    examples.ts
    exercises.ts
  hooks/
    useLocalStorage.ts
    useMeasure.ts
  i18n/
    translations.ts
  lib/
    cn.ts
    math/
      analyze.ts
      classify.ts
      display.ts
      domain.ts
      domainSteps.ts
      graph.ts
      math.ts
      messages.ts
      parser.ts
  types/
    math.ts
  App.tsx
  index.css
  main.tsx
```

## Notes d implementation

- `parser.ts` transforme la saisie naturelle en expression calculable par `math.js`.
- `classify.ts` identifie les grandes familles, detecte les compositions, decompose les expressions et applique un fallback prudent.
- `domain.ts` calcule les restrictions, asymptotes et ensembles de definition simples.
- `domainSteps.ts` genere une explication pedagogique en plusieurs etapes.
- `graph.ts` echantillonne la courbe proprement et evite de relier les points a travers les asymptotes.
- `display.ts` centralise l affichage mathematique lisible pour les eleves.
- `exercises.ts` genere des exercices a partir de modeles, de coefficients aleatoires et de corrections calculees dynamiquement.

## Exemples de saisie

```text
x² - 4
f(x) = x² - 4
2x + 3
√x
√(x+1)
sin x
cos x
tan x
1/(x-2)
ln(x)
e^x
x³ + 2x² - x + 1
```

## Verification effectuee

- `npm run build`
- `npm run lint`
