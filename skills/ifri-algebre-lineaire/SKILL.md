---
name: ifri-algebre-lineaire
description: "Résoudre et corriger les exercices d'algèbre linéaire L1 IFRI : produit matriciel, déterminant, inverse, rang, décomposition LU, pivot de Gauss, Cramer, systèmes à paramètre, familles libres et bases. À utiliser pour tout calcul matriciel ou sujet blanc d'algèbre."
---

# Algèbre linéaire — matrices, systèmes, espaces vectoriels

## Résumé
Périmètre noté dans le guide de révision : chapitres 1 à 3. Applications linéaires, diagonalisation et euclidiens y sont hors composition.

## Quand utiliser
- Calcul matriciel, systèmes, discussion selon m
- Espaces et sous-espaces vectoriels

## Format officiel & barème observés sur les annales
- Durée de référence : 1h à 2h.
- Calcul matriciel 2023-2024 (1h) : opérations possibles et LU, système à paramètre m, relation M² = aM + bI et inverse.
- 2022-2023 (2h) : système (Cramer, LU), application linéaire, problème de parts de marché avec M^n.
- 2020-2021 (2h) : polynôme de matrice, forme échelonnée réduite, suite récurrente.
- Barème non indiqué sur les sujets lus.

## Notions & exercices récurrents
- Compatibilité des tailles pour les produits.
- Déterminant 2x2 et 3x3, comatrice, inverse.
- Échelonnement, rang, LU.
- Inverse à partir d'une relation polynomiale.
- Liberté, génération, base, matrice de passage.

## Protocole de guidage / correction
1. Vérifier les dimensions avant tout calcul.
2. Noter chaque opération sur les lignes (L2 <- L2 - 2 L1).
3. Paramètre : calculer det, traiter à part chaque valeur qui l'annule.
4. Contrôler : A x A^-1 = I, ou réinjecter la solution.

## Pièges critiques
- Supposer AB = BA.
- Utiliser Cramer quand det = 0.
- Oublier la transposée de la comatrice.
- det différent de 0 comme test de liberté exige n vecteurs en dimension n.
