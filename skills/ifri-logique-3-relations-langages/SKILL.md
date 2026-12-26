---
name: ifri-logique-3-relations-langages
description: "Résoudre et corriger la partie 3 de Logique L1 IFRI : relations binaires, graphes, matrices, composition, diagramme de Hasse, langages, quotients, arbres et algorithme de Sardinas-Patterson. À utiliser dès qu'on demande si un langage est un code ou d'étudier une relation."
---

# Logique — Partie 3 : relations, langages et codes

## Résumé
Exercices très répétitifs d'une année à l'autre : relations d'un côté, langages et codes de l'autre.

## Quand utiliser
- Relations sur un ensemble fini (villes, départements)
- Quotient de langages, test de code

## Format officiel & barème observés sur les annales
- Durée de référence : 40 min à 1h.
- 2023 (40 min) : questionnaire 6, langages 6, relations 8.
- 2024-2025 combiné (60 min, sur 20) : relations 8 pts (4 x 2), langages 8 pts (arbre 2, code 2, quotients 4), questionnaire 4.

## Notions & exercices récurrents
- Réflexivité, symétrie, antisymétrie, transitivité ; ordre et équivalence.
- Union, intersection, composition ; chemins et plus court chemin.
- Diagramme de Hasse (relation d'ordre seulement).
- Représentation d'un langage en arbre, profondeur.
- Sardinas-Patterson : U1 = L^-1 L sans le mot vide ; U(n+1) = L^-1 Un union Un^-1 L. L est un code si et seulement si aucun Un ne contient le mot vide ; arrêt à la première répétition.

## Protocole de guidage / correction
1. Annoncer la convention de composition du cours avant de calculer.
2. Vérifier chaque propriété avec une preuve ou un contre-exemple.
3. Quotient L^-1 M : tous les w tels que u w appartient à M, avec u dans L.
4. Écrire chaque ensemble Un jusqu'à conclusion.
5. Si L n'est pas un code, donner un mot à deux factorisations.

## Pièges critiques
- Inverser l'ordre dans R o S.
- Tracer un Hasse sans vérifier que la relation est un ordre.
- Oublier le mot vide dans un quotient.
- Croire que non préfixe signifie non code.
