---
name: ifri-langage-c
description: "Réviser et corriger le Langage C de L1 IFRI : QCM sur syntaxe et sorties de programmes, tableaux, chaînes, printf et scanf, boucles, switch, fonctions, matrices, motifs d'étoiles. À utiliser pour tout TP, devoir, examen ou débogage de code C de niveau L1."
---

# Langage C

## Résumé
Deux compétences : prédire exactement la sortie d'un code, écrire un programme court qui compile.

## Quand utiliser
- QCM de sortie, TP1 et TP2
- Écriture et débogage de programmes

## Format officiel & barème observés sur les annales
- Durée de référence : 1h30 à 2h ; aucun support.
- Examen final 2026 (1h30) : QCM de 10 questions puis un programme (triangle d'étoiles pour n > 1).
- Devoir 2023-2024 (2h) : QCM de 20 questions puis un programme (compter les chiffres d'un nombre).
- Points non indiqués sur les sujets lus.

## Notions & exercices récurrents
- Déclaration et initialisation de tableaux et de chaînes.
- scanf, printf, parcours jusqu'à '\0'.
- Pair/impair, premier, équations, conversion de secondes, moyenne pondérée.
- Somme et produit de matrices, mot de passe, switch.
- Factorielle, arrangement, combinaison par fonctions.
- enum, union, sizeof, court-circuit, ++ préfixé et suffixé.

## Protocole de guidage / correction
1. Faire prédire la sortie avant de donner la réponse.
2. Suivre l'évaluation : priorité, court-circuit, effets de bord.
3. Relire : déclaration, initialisation, bornes, formats, &.
4. Proposer des tests (cas normal, limite, invalide).
5. Compiler avec gcc -Wall -Wextra f.c -o f ; -Wall et -Wextra activent les avertissements, -o nomme l'exécutable ; lancer avec ./f.

## Pièges critiques
- x++ et --x sur la même variable dans une expression : comportement indéfini.
- a && b || c : && passe avant ||.
- 10/4 vaut 2.
- scanf("%s", tab) sans & ; limiter la taille (%49s).
- sizeof d'un pointeur dépend de l'architecture.
- Comparer des chaînes avec strcmp, pas ==.
