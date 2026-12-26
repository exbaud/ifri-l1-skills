---
name: ifri-logique-1-numeration
description: "Résoudre et corriger les exercices de la partie 1 de Logique L1 IFRI : conversions de bases, opérations en base b, BCD, complément à 2, IEEE 754, ASCII, algèbre de Boole, tables de vérité, Karnaugh et logigrammes. À utiliser dès qu'un sujet parle de numération, codage des données ou circuits logiques."
---

# Logique — Partie 1 : numération, Boole, codage

## Résumé
Partie mécanique : appliquer une méthode, montrer les étapes, vérifier par la conversion inverse.

## Quand utiliser
- Conversions, codage d'entiers, réels ou caractères
- Simplification booléenne, Karnaugh, décodeur

## Format officiel & barème observés sur les annales
- Durée de référence : 45 min à 1h.
- Partie 1 de 2023-2024 : 40 min (décodeur BCD vers 7 segments, tableau de conversions, mot de 4 octets à interpréter).
- Examen de Numération 2021 : 2h ; Algèbre de Boole 2021 : 2h.
- L'examen combiné 2024-2025 (60 min) ne contient pas d'exercice de numération.

## Notions & exercices récurrents
- Bases 2, 7, 8, 9, 10, 16 et BCD ; opérations en base 3, 7, 11, 15.
- Entiers signés sur n bits en complément à 2 : de -2^(n-1) à 2^(n-1)-1.
- IEEE 754 simple : 1 signe, 8 exposant (biais 127), 23 mantisse.
- Un même mot hexadécimal lu comme entier, complément à 2, flottant ou ASCII.
- Table de vérité, forme canonique, Karnaugh avec états indéterminés X.

## Protocole de guidage / correction
1. Écrire la largeur (nombre de bits) et le codage utilisé.
2. Complément à 2 : valeur absolue en binaire, compléter à n bits, inverser, ajouter 1.
3. IEEE : signe, binaire, normaliser 1,f x 2^p, e = p + 127, puis hexadécimal par quartets.
4. Karnaugh : code Gray (00, 01, 11, 10), groupes de taille puissance de 2.
5. Contrôler avec la conversion retour ; signaler la première étape fausse.

## Pièges critiques
- Oublier les zéros de tête avant d'inverser les bits.
- Coder le 1 implicite dans la mantisse.
- La formule avec (e-127) ne vaut pas pour e=0 ou e=255.
- Ranger les lignes de Karnaugh en ordre binaire au lieu de Gray.
- Dans une base b, la retenue vaut b et pas 10.
